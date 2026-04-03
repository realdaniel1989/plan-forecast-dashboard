## Skill routing

When the user's request matches an available skill, ALWAYS invoke it using the Skill
tool as your FIRST action. Do NOT answer directly, do NOT use other tools first.
The skill has specialized workflows that produce better results than ad-hoc answers.

Key routing rules:
- Product ideas, "is this worth building", brainstorming → invoke office-hours
- Bugs, errors, "why is this broken", 500 errors → invoke investigate
- Ship, deploy, push, create PR → invoke ship
- QA, test the site, find bugs → invoke qa
- Code review, check my diff → invoke review
- Update docs after shipping → invoke document-release
- Weekly retro → invoke retro
- Design system, brand → invoke design-consultation
- Visual audit, design polish → invoke design-review
- Architecture review → invoke plan-eng-review
- Save progress, checkpoint, resume → invoke checkpoint
- Code quality, health check → invoke health

## Project Context

**Project:** Insurance Plan & Forecast Dashboard (Power BI)
**Sponsor:** Named exec sponsor (TBD)
**Status:** Design complete, implementation pending

### Key Decisions
- **Ratio approach:** Use plan revenue as denominator ("Cost vs Plan Revenue"). Swap to actuals when Finance delivers.
- **Period comparison:** Two pages (2026 YTD, 2025 Comparison) with bookmark navigation.
- **Scenario Sandbox:** SDC/SRE scale with APE % change; MRE fixed.
- **Data validation:** Trust data source — no validation layer.

### CEO Plan
See `ceo-plan-2026-04-03.md` for full scope decisions and DAX patterns.

### Critical Path
1. Build dimensional model in Power BI Desktop
2. Load parquet → Power Query transforms → FactFinancials
3. Create DAX measures (see CEO plan)
4. Build Executive Summary page
5. Publish to Dev workspace → Sponsor review → Prod

### Data Gaps
- Revenue actuals (APE/NBP/WRP) — blocked on Finance
- Cost forecast — blocked on Finance
- TEV definition — blocked on Sponsor

