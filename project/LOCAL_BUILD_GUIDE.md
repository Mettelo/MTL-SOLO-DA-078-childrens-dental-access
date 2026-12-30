# Local build guide

Recommended route: Excel/LibreOffice or Python.

### Spreadsheet route (where suitable)
Download source; open in Excel or free LibreOffice Calc; make separate Raw, Mapping, Clean, Metrics and Checks tabs; filter the approved cohort; use named ranges/pivots or SUMIFS/COUNTIFS, calculated columns and explicit denominators. Save editable workbook to analysis/. Export CSV and PDF. For Parquet or large sources, use SQL first and import only the aggregate CSV.

### Python route
Install Python 3.11+ if needed; create virtual environment `python -m venv .venv`; activate on Windows `.venv\Scripts\activate` or macOS/Linux `source .venv/bin/activate`; `python -m pip install pandas openpyxl odfpy pyarrow matplotlib duckdb jupyter`. Use `pandas.read_excel(..., sheet_name=..., header=...)` (inspect header first) or `read_csv`, or DuckDB read_parquet. Record installed versions. Save notebook or script with relative file paths and execution order; avoid loading unnecessarily large inputs.

### SQL route
Use free DuckDB locally (CLI or Python package). Import appropriate CSV/Parquet with verified types; for XLSX/ODS export the selected table to CSV first while preserving the original. WHERE-filter scope before aggregating; use NULLIF for zero denominators. Export comparable grain to CSV. See https://duckdb.org/docs/stable/data/overview .

### Required steps
1. Filter to LA geography, child group, March end dates and same patient-location basis. Keep suppressed counts null. Match comparable child population age and geography only if necessary.
2. Verify 12-month windows and avoid summing overlapping rolling counts. If rates unavailable, compare time change within authority, not raw counts as access ranking..

### Reproduce
Record exact command or workbook refresh sequence, source filenames, selected sheet/headers, environment, expected output paths and reconciled row count. A second person should be able to regenerate `outputs/dental_reach.csv` without guessing.