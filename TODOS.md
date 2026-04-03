# TODOS — Plan & Forecast Dashboard

## Open

### [TODO-1] Get revenue actuals file from Finance
**Priority:** P0
**What:** Obtain monthly APE, NBP, WRP actuals data from Finance (or ERP system) in the same format as the cost data (LBU-level, monthly grain, USD amounts).

**Why:** The main parquet file (`BP_Final_Table.parquet`) contains zero APE/NBP/WRP rows in the 'Actual' CLASS. The primary KPIs on the Executive Summary page — SDC/APE ratio, SRE/APE ratio, MRE/WRP ratio — are blank without this. Phase 1 cannot deliver its core promise without it.

**Pros:** Unlocks all Phase 1 ratio cards. Allows the exec sponsor to answer "are we in trouble?" on first view.

**Cons:** Dependency on Finance team delivery timeline. May require agreeing on a column format.

**Context:** The design doc assumes revenue actuals exist in the parquet. They do not — only plan-year revenue (BP 26-28 and BP 25-27 classes) and a small amount from '12+0 Actuals' (excluded per modeling decision). A separate file or query is needed. Confirm with Finance whether this is a standard monthly export from the GL or ERP.

**Depends on / blocked by:** Finance team delivery. Blocks: Phase 1 Executive Summary ratio row.

---

### [TODO-2] Create Power BI Desktop file and load model
**Priority:** P0
**What:** Create `PlanForecastDashboard.pbix` and implement the dimensional model using `power-bi-implementation-guide.md`.

**Why:** The implementation guide provides all Power Query code and DAX measures. This is the actual build step.

**Steps:**
1. Create new PBIX file
2. Load BP_Final_Table.parquet
3. Create dimension tables using Power Query code
4. Create FactFinancials with FK merges
5. Mark DimDate as date table
6. Add relationships
7. Add DAX measures
8. Create What-If parameters

---

### [TODO-3] Build Executive Summary page
**Priority:** P1
**What:** Create the first dashboard page with KPI cards, trend charts, and variance waterfall.

**Depends on:** TODO-2

---

### [TODO-4] Get cost forecast data from Finance
**Priority:** P1
**What:** Obtain cost forecast figures for Full Year Outlook table.

**Why:** Full Year Outlook is incomplete without forward-looking cost projections.

**Depends on / blocked by:** Finance team delivery.

---

## Completed

### [DONE-1] Analyze parquet data schema
**Completed:** v0.1.0.0 (2026-04-03)
**What:** Documented all 56 columns, 357,691 rows, and unique values for each dimension in `power-bi-implementation-guide.md`.

---

### [DONE-2] Create dimensional model design
**Completed:** v0.1.0.0 (2026-04-03)
**What:** Designed star schema with 6 dimensions (DimDate, DimLBU, DimFunction, DimScenario, DimProject, DimExpense) and FactFinancials fact table. Full Power Query and DAX code provided.
