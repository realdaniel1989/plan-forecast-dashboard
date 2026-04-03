# TODOS — Plan & Forecast Dashboard

## Open

### [TODO-1] Get revenue actuals file from Finance
**What:** Obtain monthly APE, NBP, WRP actuals data from Finance (or ERP system) in the same format as the cost data (LBU-level, monthly grain, USD amounts).

**Why:** The main parquet file (`BP_Final_Table.parquet`) contains zero APE/NBP/WRP rows in the 'Actual' CLASS. The primary KPIs on the Executive Summary page — SDC/APE ratio, SRE/APE ratio, MRE/WRP ratio — are blank without this. Phase 1 cannot deliver its core promise without it.

**Pros:** Unlocks all Phase 1 ratio cards. Allows the exec sponsor to answer "are we in trouble?" on first view.

**Cons:** Dependency on Finance team delivery timeline. May require agreeing on a column format.

**Context:** The design doc assumes revenue actuals exist in the parquet. They do not — only plan-year revenue (BP 26-28 and BP 25-27 classes) and a small amount from '12+0 Actuals' (excluded per modeling decision). A separate file or query is needed. Confirm with Finance whether this is a standard monthly export from the GL or ERP.

**Depends on / blocked by:** Finance team delivery. Blocks: Phase 1 Executive Summary ratio row.

---

## Completed

_(none yet)_
