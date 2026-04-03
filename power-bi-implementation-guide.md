# Power BI Implementation Guide

Generated: 2026-04-03
Data Source: BP_Final_Table.parquet (357,691 rows, 56 columns)

---

## 1. Data Model Overview

### Star Schema Design

```
                    ┌─────────────┐
                    │   DimDate   │
                    └──────┬──────┘
                           │
┌──────────┐    ┌──────────┴──────────┐    ┌──────────┐
│  DimLBU  │────│                     │────│DimScenario│
└──────────┘    │   FactFinancials    │    └──────────┘
                │                     │
┌──────────┐    │  USD_AMOUNT_M       │    ┌──────────┐
│DimFunction│────│  (Main measure)     │────│DimExpense│
└──────────┘    │                     │    └──────────┘
                └──────────┬──────────┘
                           │
                    ┌──────┴──────┐
                    │ DimProject  │
                    └─────────────┘
```

### Fact Table: FactFinancials

| Column | Type | Description |
|--------|------|-------------|
| DateKey | Integer | FK to DimDate (YYYYMM format) |
| LBUKey | Integer | FK to DimLBU |
| FunctionKey | Integer | FK to DimFunction |
| ScenarioKey | Integer | FK to DimScenario |
| ProjectKey | Integer | FK to DimProject (0 = N/A) |
| ExpenseKey | Integer | FK to DimExpense |
| KPI | Text | Expenses, Gross Expenses, APE, NBP, WRP Year 1, etc. |
| USD_AMOUNT_M | Decimal | Amount in USD millions |
| LOCAL_AMOUNT_M | Decimal | Amount in local currency |
| LOCAL_CURRENCY_NAME | Text | Currency code |

---

## 2. Power Query Transformations

### Step 2.1: Load Source Data

```powerquery
let
    Source = Parquet.Document(File.Contents("BP_Final_Table.parquet"))
in
    Source
```

### Step 2.2: Create DimDate

```powerquery
let
    Source = Table.Distinct(Table.SelectColumns(FactFinancials, {"ACCOUNTING_YEAR", "ACCOUNTING_QUARTER", "ACCOUNTING_MONTH"})),

    // Add proper Date column (first of month)
    AddDate = Table.AddColumn(Source, "Date", each Date.FromText(Text.From([ACCOUNTING_YEAR]) & "-" & Text.PadStart([ACCOUNTING_MONTH], 2, "0") & "-01")),

    // Add DateKey (YYYYMM format for FK)
    AddDateKey = Table.AddColumn(AddDate, "DateKey", each Number.From(Text.From([ACCOUNTING_YEAR]) & Text.PadStart([ACCOUNTING_MONTH], 2, "0"))),

    // Add Year-Month label
    AddYearMonth = Table.AddColumn(AddDateKey, "YearMonth", each Date.ToText([Date], "MMM yyyy")),

    // Add YTD flag for current period
    AddIsYTD = Table.AddColumn(AddYearMonth, "IsCurrentYTD", each [ACCOUNTING_YEAR] = "2025"),

    // Sort and clean
    Sorted = Table.Sort(AddIsYTD, {{"Date", Order.Ascending}}),
    Final = Table.SelectColumns(Sorted, {"DateKey", "Date", "YearMonth", "ACCOUNTING_YEAR", "ACCOUNTING_QUARTER", "ACCOUNTING_MONTH", "IsCurrentYTD"})
in
    Final
```

### Step 2.3: Create DimLBU

```powerquery
let
    Source = Table.Distinct(Table.SelectColumns(FactFinancials, {"LBU", "LBU_NAME", "LBU L1", "REGION", "REGION_CEO", "REPORTING_GROUP"})),

    // Add surrogate key
    AddKey = Table.AddIndexColumn(Source, "LBUKey", 1, 1),

    // Clean up column names
    Renamed = Table.RenameColumns(AddKey, {
        {"LBU", "LBUCd"},
        {"LBU_NAME", "LBUName"},
        {"LBU L1", "LBULevel1"},
        {"REGION", "Region"},
        {"REGION_CEO", "RegionCEO"},
        {"REPORTING_GROUP", "ReportingGroup"}
    }),

    Final = Table.SelectColumns(Renamed, {"LBUKey", "LBUCd", "LBUName", "LBULevel1", "Region", "RegionCEO", "ReportingGroup"})
in
    Final
```

### Step 2.4: Create DimFunction

```powerquery
let
    Source = Table.Distinct(Table.SelectColumns(FactFinancials, {"FUNCTION", "SUB_FUNCTION", "FUNCTION_LVL_1", "FUNCTION_LVL_2", "FUNCTION_LVL_3"})),

    // Add surrogate key
    AddKey = Table.AddIndexColumn(Source, "FunctionKey", 1, 1),

    // Replace empty strings with "N/A"
    ReplaceBlanks = Table.TransformColumns(AddKey, {
        {"FUNCTION", each if Text.Trim(_) = "" or _ = null then "N/A" else _},
        {"SUB_FUNCTION", each if Text.Trim(_) = "" or _ = null then "N/A" else _},
        {"FUNCTION_LVL_1", each if Text.Trim(_) = "" or _ = null then "N/A" else _},
        {"FUNCTION_LVL_2", each if Text.Trim(_) = "" or _ = null then "N/A" else _},
        {"FUNCTION_LVL_3", each if Text.Trim(_) = "" or _ = null then "N/A" else _}
    }),

    // Rename columns
    Renamed = Table.RenameColumns(ReplaceBlanks, {
        {"FUNCTION", "FunctionName"},
        {"SUB_FUNCTION", "SubFunction"},
        {"FUNCTION_LVL_1", "FunctionLevel1"},
        {"FUNCTION_LVL_2", "FunctionLevel2"},
        {"FUNCTION_LVL_3", "FunctionLevel3"}
    }),

    Final = Table.SelectColumns(Renamed, {"FunctionKey", "FunctionName", "SubFunction", "FunctionLevel1", "FunctionLevel2", "FunctionLevel3"})
in
    Final
```

### Step 2.5: Create DimScenario

```powerquery
let
    Source = Table.Distinct(Table.SelectColumns(FactFinancials, {"CLASS"})),

    // Add surrogate key
    AddKey = Table.AddIndexColumn(Source, "ScenarioKey", 1, 1),

    // Classify scenario type
    AddType = Table.AddColumn(AddKey, "ScenarioType", each
        if Text.Contains([CLASS], "Actual") then "Actuals"
        else if Text.Contains([CLASS], "BP") then "Plan"
        else if Text.Contains([CLASS], "Forecast") then "Forecast"
        else "Other"
    ),

    // Rename for clarity
    Renamed = Table.RenameColumns(AddType, {{"CLASS", "ScenarioName"}}),

    Final = Table.SelectColumns(Renamed, {"ScenarioKey", "ScenarioName", "ScenarioType"})
in
    Final
```

### Step 2.6: Create DimProject

```powerquery
let
    Source = Table.Distinct(Table.SelectColumns(FactFinancials, {"PROJECT_NAME", "PROJECT_CODE", "PROJECT_CATEGORY", "PROJECT_COST_TYPE"})),

    // Add surrogate key (0 = N/A for projects without project data)
    AddKey = Table.AddIndexColumn(Source, "ProjectKey", 1, 1),

    // Replace empty with "N/A"
    ReplaceBlanks = Table.TransformColumns(AddKey, {
        {"PROJECT_NAME", each if Text.Trim(_) = "" or _ = null then "N/A" else _},
        {"PROJECT_CODE", each if Text.Trim(_) = "" or _ = null then "N/A" else _},
        {"PROJECT_CATEGORY", each if Text.Trim(_) = "" or _ = null then "N/A" else _},
        {"PROJECT_COST_TYPE", each if Text.Trim(_) = "" or _ = null then "N/A" else _}
    }),

    Renamed = Table.RenameColumns(ReplaceBlanks, {
        {"PROJECT_NAME", "ProjectName"},
        {"PROJECT_CODE", "ProjectCode"},
        {"PROJECT_CATEGORY", "ProjectCategory"},
        {"PROJECT_COST_TYPE", "ProjectCostType"}
    }),

    Final = Table.SelectColumns(Renamed, {"ProjectKey", "ProjectName", "ProjectCode", "ProjectCategory", "ProjectCostType"})
in
    Final
```

### Step 2.7: Create DimExpense

```powerquery
let
    Source = Table.Distinct(Table.SelectColumns(FactFinancials, {"EXPENSE_NATURE", "EXPENSE_L0", "EXPENSE_L1", "EXPENSE_L2", "EXPENSE_GROUP"})),

    // Add surrogate key
    AddKey = Table.AddIndexColumn(Source, "ExpenseKey", 1, 1),

    // Replace empty with "N/A"
    ReplaceBlanks = Table.TransformColumns(AddKey, {
        {"EXPENSE_NATURE", each if Text.Trim(_) = "" or _ = null then "N/A" else _},
        {"EXPENSE_L0", each if Text.Trim(_) = "" or _ = null then "N/A" else _},
        {"EXPENSE_L1", each if Text.Trim(_) = "" or _ = null then "N/A" else _},
        {"EXPENSE_L2", each if Text.Trim(_) = "" or _ = null then "N/A" else _},
        {"EXPENSE_GROUP", each if Text.Trim(_) = "" or _ = null then "N/A" else _}
    }),

    Renamed = Table.RenameColumns(ReplaceBlanks, {
        {"EXPENSE_NATURE", "ExpenseNature"},
        {"EXPENSE_L0", "ExpenseLevel0"},
        {"EXPENSE_L1", "ExpenseLevel1"},
        {"EXPENSE_L2", "ExpenseLevel2"},
        {"EXPENSE_GROUP", "ExpenseGroup"}
    }),

    Final = Table.SelectColumns(Renamed, {"ExpenseKey", "ExpenseNature", "ExpenseLevel0", "ExpenseLevel1", "ExpenseLevel2", "ExpenseGroup"})
in
    Final
```

### Step 2.8: Create FactFinancials

```powerquery
let
    Source = Parquet.Document(File.Contents("BP_Final_Table.parquet")),

    // Create DateKey
    AddDateKey = Table.AddColumn(Source, "DateKey", each Number.From(Text.From([ACCOUNTING_YEAR]) & Text.PadStart([ACCOUNTING_MONTH], 2, "0"))),

    // Merge to get foreign keys
    MergeLBU = Table.NestedJoin(AddDateKey, {"LBU"}, DimLBU, {"LBUCd"}, "DimLBU", JoinKind.LeftOuter),
    AddLBUKey = Table.ExpandTableColumn(MergeLBU, "DimLBU", {"LBUKey"}, {"LBUKey"}),

    MergeFunction = Table.NestedJoin(AddLBUKey, {"FUNCTION"}, DimFunction, {"FunctionName"}, "DimFunction", JoinKind.LeftOuter),
    AddFunctionKey = Table.ExpandTableColumn(MergeFunction, "DimFunction", {"FunctionKey"}, {"FunctionKey"}),

    MergeScenario = Table.NestedJoin(AddFunctionKey, {"CLASS"}, DimScenario, {"ScenarioName"}, "DimScenario", JoinKind.LeftOuter),
    AddScenarioKey = Table.ExpandTableColumn(MergeScenario, "DimScenario", {"ScenarioKey"}, {"ScenarioKey"}),

    MergeProject = Table.NestedJoin(AddScenarioKey, {"PROJECT_NAME"}, DimProject, {"ProjectName"}, "DimProject", JoinKind.LeftOuter),
    AddProjectKey = Table.ExpandTableColumn(MergeProject, "DimProject", {"ProjectKey"}, {"ProjectKey"}),

    MergeExpense = Table.NestedJoin(AddProjectKey, {"EXPENSE_NATURE", "EXPENSE_L0", "EXPENSE_L1", "EXPENSE_L2"}, DimExpense, {"ExpenseNature", "ExpenseLevel0", "ExpenseLevel1", "ExpenseLevel2"}, "DimExpense", JoinKind.LeftOuter),
    AddExpenseKey = Table.ExpandTableColumn(MergeExpense, "DimExpense", {"ExpenseKey"}, {"ExpenseKey"}),

    // Select final columns
    Final = Table.SelectColumns(AddExpenseKey, {
        "DateKey", "LBUKey", "FunctionKey", "ScenarioKey", "ProjectKey", "ExpenseKey",
        "KPI", "USD_AMOUNT_M", "LOCAL_AMOUNT_M", "LOCAL_CURRENCY_NAME"
    })
in
    Final
```

---

## 3. DAX Measures

### 3.1 Base Measures

```dax
// Base amount measure
Total Amount = SUM(FactFinancials[USD_AMOUNT_M])
```

### 3.2 Cost Measures

```dax
// Total Cost - Actuals
Total Cost Actual =
CALCULATE(
    [Total Amount],
    DimScenario[ScenarioType] = "Actuals",
    FactFinancials[KPI] IN {"Expenses", "Gross Expenses"}
)

// Total Cost - Plan
Total Cost Plan =
CALCULATE(
    [Total Amount],
    DimScenario[ScenarioType] = "Plan",
    FactFinancials[KPI] IN {"Expenses", "Gross Expenses"}
)

// Cost Variance
Cost Variance = [Total Cost Actual] - [Total Cost Plan]

// Cost Variance %
Cost Variance % =
DIVIDE(
    [Cost Variance],
    [Total Cost Plan],
    0
)

// Variance formatting (positive = unfavorable, shown as red)
Cost Variance Format =
VAR Variance = [Cost Variance]
RETURN
    IF(
        Variance > 0,
        UNICHAR(9650) & " " & FORMAT(Variance, "#,##0.0"),  // Red triangle up
        IF(
            Variance < 0,
            UNICHAR(9660) & " " & FORMAT(ABS(Variance), "#,##0.0"),  // Green triangle down
            FORMAT(0, "#,##0.0")
        )
    )
```

### 3.3 Expense Nature Breakdown (SDC/SRE/MRE)

```dax
// SDC - Sales Direct Costs
SDC Actual =
CALCULATE(
    [Total Cost Actual],
    DimExpense[ExpenseNature] = "SDC"
)

// SRE - Sales Related Expenses
SRE Actual =
CALCULATE(
    [Total Cost Actual],
    DimExpense[ExpenseNature] = "SRE"
)

// MRE - Management Related Expenses
MRE Actual =
CALCULATE(
    [Total Cost Actual],
    DimExpense[ExpenseNature] = "MRE"
)

// Plan equivalents
SDC Plan =
CALCULATE(
    [Total Cost Plan],
    DimExpense[ExpenseNature] = "SDC"
)

SRE Plan =
CALCULATE(
    [Total Cost Plan],
    DimExpense[ExpenseNature] = "SRE"
)

MRE Plan =
CALCULATE(
    [Total Cost Plan],
    DimExpense[ExpenseNature] = "MRE"
)
```

### 3.4 Time Intelligence (Period Comparison)

```dax
// Current YTD Cost Actual
Cost Actual YTD =
CALCULATE(
    [Total Cost Actual],
    DATESYTD(DimDate[Date])
)

// Prior Year YTD Cost Actual
Cost Actual PY YTD =
CALCULATE(
    [Total Cost Actual],
    DATESYTD(SAMEPERIODLASTYEAR(DimDate[Date]))
)

// Current YTD Cost Plan
Cost Plan YTD =
CALCULATE(
    [Total Cost Plan],
    DATESYTD(DimDate[Date])
)

// Prior Year YTD Cost Plan
Cost Plan PY YTD =
CALCULATE(
    [Total Cost Plan],
    DATESYTD(SAMEPERIODLASTYEAR(DimDate[Date]))
)

// YoY Variance
Cost YoY Variance = [Cost Actual YTD] - [Cost Actual PY YTD]
Cost YoY Variance % =
DIVIDE(
    [Cost YoY Variance],
    [Cost Actual PY YTD],
    0
)
```

### 3.5 Revenue Measures (from KPI column)

```dax
// APE - Annual Premium Equivalent (Plan)
APE Plan Amount =
CALCULATE(
    [Total Amount],
    DimScenario[ScenarioType] = "Plan",
    FactFinancials[KPI] = "APE"
)

// WRP - Written Risk Premium (Plan)
WRP Plan Amount =
CALCULATE(
    [Total Amount],
    DimScenario[ScenarioType] = "Plan",
    FactFinancials[KPI] IN {"WRP Year 1", "WRP Year 2 and onwards"}
)

// NBP - New Business Profit (Plan)
NBP Plan Amount =
CALCULATE(
    [Total Amount],
    DimScenario[ScenarioType] = "Plan",
    FactFinancials[KPI] = "NBP"
)

// Revenue Actuals (BLOCKED - placeholder until Finance delivers data)
APE Actual Amount =
CALCULATE(
    [Total Amount],
    DimScenario[ScenarioType] = "Actuals",
    FactFinancials[KPI] = "APE"
)
// Note: Returns BLANK() if no actuals data exists
```

### 3.6 Ratio Measures (with fallback to Plan)

```dax
// SDC Ratio (Actuals / APE) - uses Plan APE as fallback
SDC Ratio =
VAR Denominator = IF(ISBLANK([APE Actual Amount]), [APE Plan Amount], [APE Actual Amount])
RETURN
    DIVIDE([SDC Actual], Denominator, 0)

// SRE Ratio
SRE Ratio =
VAR Denominator = IF(ISBLANK([APE Actual Amount]), [APE Plan Amount], [APE Actual Amount])
RETURN
    DIVIDE([SRE Actual], Denominator, 0)

// MRE Ratio (uses WRP as denominator)
MRE Ratio =
VAR Denominator = IF(ISBLANK([WRP Actual Amount]), [WRP Plan Amount], [WRP Actual Amount])
RETURN
    DIVIDE([MRE Actual], Denominator, 0)

// Total Cost / WRP Ratio (for LBU scatter plot)
Cost per WRP Plan Ratio =
DIVIDE(
    [Total Cost Actual],
    [WRP Plan Amount],
    BLANK()
)
```

### 3.7 Scenario Sandbox Measures

```dax
// What-If Parameters (create in Power BI Modeling tab)
// Parameter: Revenue Change % (Type: Decimal, Min: -0.5, Max: 0.5, Increment: 0.05)
// Parameter: Cost Change % (Type: Decimal, Min: -0.3, Max: 0.3, Increment: 0.05)

// Scenario APE (scales with revenue change)
APE Scenario = [APE Plan Amount] * (1 + SELECTEDVALUE('WhatIf'[Revenue Change %], 0))

// Scenario Costs (SDC/SRE scale with APE, MRE fixed)
SDC Scenario = [SDC Plan] * (1 + SELECTEDVALUE('WhatIf'[Revenue Change %], 0))
SRE Scenario = [SRE Plan] * (1 + SELECTEDVALUE('WhatIf'[Revenue Change %], 0))
MRE Scenario = [MRE Plan]  // Fixed - does not scale

Total Cost Scenario = [SDC Scenario] + [SRE Scenario] + [MRE Scenario]

// Scenario Ratio
SDC Ratio Scenario =
DIVIDE([SDC Scenario], [APE Scenario], 0)
```

---

## 4. Date Table Configuration

**Critical:** Mark DimDate as a date table for time intelligence to work.

1. Go to **Model** view
2. Select **DimDate** table
3. Right-click → **Mark as date table**
4. Select **Date** column

This enables DAX functions like `DATESYTD`, `SAMEPERIODLASTYEAR`, etc.

---

## 5. Relationships

| From Table | From Column | To Table | To Column | Cardinality | Cross Filter |
|------------|-------------|----------|-----------|-------------|--------------|
| FactFinancials | DateKey | DimDate | DateKey | Many-to-One | Single |
| FactFinancials | LBUKey | DimLBU | LBUKey | Many-to-One | Single |
| FactFinancials | FunctionKey | DimFunction | FunctionKey | Many-to-One | Single |
| FactFinancials | ScenarioKey | DimScenario | ScenarioKey | Many-to-One | Single |
| FactFinancials | ProjectKey | DimProject | ProjectKey | Many-to-One | Single |
| FactFinancials | ExpenseKey | DimExpense | ExpenseKey | Many-to-One | Single |

**Note:** Set all relationships to **Single** cross-filter direction for performance.

---

## 6. Page Structure

### Page 1: Executive Summary

**Visuals:**
1. **KPI Cards (top row):**
   - Total Cost Actual
   - Cost Variance
   - Cost Variance % (with conditional formatting)

2. **Expense Nature Cards (second row):**
   - SDC Actual vs Plan
   - SRE Actual vs Plan
   - MRE Actual vs Plan

3. **Monthly Trend Chart:**
   - X-axis: DimDate[YearMonth]
   - Y-axis: Total Cost Actual, Total Cost Plan
   - Type: Line and clustered column chart

4. **Variance Waterfall:**
   - Categories: DimLBU[LBUName]
   - Values: Cost Variance

5. **Full Year Outlook Table:**
   - Rows: DimExpense[ExpenseNature]
   - Columns: Q1, Q2, Q3, Q4, Full Year
   - Values: Total Cost Plan

**Period Toggle:**
- Add disconnected table `DimPeriodView` with values "2026 YTD" and "2025 YTD"
- Add bookmark for each period view
- Add button with bookmark action

### Page 2: Cost Shape by Function

**Visuals:**
1. **Bar Chart:**
   - Y-axis: DimFunction[FunctionName]
   - X-axis: Total Cost Actual, Total Cost Plan
   - Type: Clustered bar chart

2. **Trend Lines (12-month):**
   - X-axis: DimDate[YearMonth]
   - Y-axis: Total Cost Actual
   - Legend: DimFunction[FunctionName]
   - Type: Line chart

3. **Drill-through setup:**
   - Add drill-through page for Project Detail
   - Add DimFunction[FunctionName] to drill-through filters

### Page 3: Cost Shape by LBU

**Visuals:**
1. **Bar Chart:**
   - Y-axis: DimLBU[LBUName]
   - X-axis: Total Cost Actual, Total Cost Plan

2. **Peer Comparison Scatter:**
   - X-axis: WRP Plan Amount
   - Y-axis: Cost per WRP Plan Ratio
   - Details: DimLBU[LBUName]
   - Add median lines (horizontal and vertical)

3. **Drill-through to Function detail**

### Page 4: Scenario Sandbox

**Visuals:**
1. **What-If Sliders:**
   - Revenue Change % (-50% to +50%)
   - Cost Change % (-30% to +30%)

2. **Impact Cards:**
   - Total Cost Scenario
   - SDC Scenario
   - SRE Scenario
   - MRE Scenario

3. **Sensitivity Table:**
   - Rows: DimLBU[LBUName]
   - Columns: Base, Scenario, Variance

---

## 7. Drill-Through Configuration

### Project Detail Page

1. Create new page: "Project Detail"
2. Add to drill-through: DimFunction[FunctionName], DimLBU[LBUName]
3. Add visuals:
   - Table with PROJECT_NAME, USD_AMOUNT_M, Variance
   - Bar chart by PROJECT_CATEGORY
4. Add back button (Button → Action → Back)

### Function Detail Page

1. Create new page: "Function Detail"
2. Add to drill-through: DimLBU[LBUName]
3. Add visuals:
   - Bar chart by Function with Actual vs Plan
   - Trend line

---

## 8. Conditional Formatting

### Variance Colors

1. Select KPI card
2. Go to **Format** → **Cell elements** → **Background color**
3. Add rule:
   - If value > 0 → Red (#FF6B6B)
   - If value < 0 → Green (#4CAF50)
   - If value = 0 → Gray

### Variance Arrows

Use Unicode characters in measure:
- ▲ (triangle up) = UNICHAR(9650)
- ▼ (triangle down) = UNICHAR(9660)

---

## 9. Implementation Checklist

- [ ] Load parquet file to Power BI Desktop
- [ ] Create DimDate table with Power Query
- [ ] Create DimLBU table
- [ ] Create DimFunction table
- [ ] Create DimScenario table
- [ ] Create DimProject table
- [ ] Create DimExpense table
- [ ] Create FactFinancials with FK merges
- [ ] Mark DimDate as date table
- [ ] Create relationships (all Many-to-One, Single direction)
- [ ] Add DAX measures
- [ ] Create What-If parameters
- [ ] Build Executive Summary page
- [ ] Build Cost Shape by Function page
- [ ] Build Cost Shape by LBU page
- [ ] Build Scenario Sandbox page
- [ ] Configure drill-through pages
- [ ] Add conditional formatting
- [ ] Test all visuals with sample data
- [ ] Publish to Dev workspace

---

## 10. Data Validation

After loading, verify:

```dax
// Check row counts
Row Count = COUNTROWS(FactFinancials)
// Expected: 357,691

// Check distinct values
LBU Count = DISTINCTCOUNT(DimLBU[LBUKey])
// Expected: 22

Function Count = DISTINCTCOUNT(DimFunction[FunctionKey])
// Expected: 20

// Check for orphan rows
Orphan LBU =
CALCULATE(
    COUNTROWS(FactFinancials),
    ISBLANK(FactFinancials[LBUKey])
)
// Expected: 0
```

---

## 11. Known Limitations

1. **Revenue Actuals Blocked:** APE/NBP/WRP actuals not available until Finance delivers
2. **TEV Definition TBD:** Phase 6 blocked on sponsor clarification
3. **North Star Data TBD:** Phase 5 blocked on project data from Strategy

---

## 12. File Structure

```
Plan and Forecast Dashboard/
├── BP_Final_Table.parquet       # Source data
├── PlanForecastDashboard.pbix   # Power BI file (create this)
├── CLAUDE.md                     # Project instructions
├── ceo-plan-2026-04-03.md        # CEO plan with decisions
└── power-bi-implementation-guide.md  # This file
```
