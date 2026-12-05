# UNESCO UIS Education Statistics Validation & Review (2025–2026)

A ready-to-use repository for education data teams comparing **G7 countries** against **Angola (AGO)** and **DR Congo (COD)** using UNESCO Institute for Statistics (UIS) dynamic templates.

## Folder Structure
- `data/raw/uis_template_2025_2026.csv` — Input UIS dynamic template data for 2025–2026.
- `R/run_validation.R` — Automated R pipeline that checks data quality and generates Excel & Markdown reports.
- `output/UNESCO_UIS_2025_2026_Validation_Template.xlsx` — Color-coded Excel workbook with 4 tabs (`Validated_Template`, `Validation_Flags`, `G7_vs_AGO_COD`, `Country_Metadata`).
- `output/UNESCO_Indicator_Review_2025_2026.md` — Plain-language briefing report.
- `.github/workflows/validate_uis.yml` — GitHub Actions workflow to run the check automatically on every update.
