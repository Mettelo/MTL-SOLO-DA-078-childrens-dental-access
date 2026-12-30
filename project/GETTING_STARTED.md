# Getting started — guided walkthrough

## Day 1: establish your workspace and decision
Read the [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create a delivery repository and clone it using GitHub Desktop or `git clone <your-delivery-repo-url>`. Copy the master templates without overwriting your existing work. Write one sentence answering what decision your analyst will support.

**Official dataset:** [NHSBSA Dental Statistics England 2025/26](https://opendata.nhsbsa.net/dataset/dental-official-statistics)

Download 'Patients seen geographical aggregations - patient location' CSV; use corrected annual summary tables from https://www.nhsbsa.nhs.uk/statistical-collections/dental-england/dental-statistics-england-202526 . If the CSV does not publish a comparable population percentage, use the published patient-location summary rate or obtain matching official ONS population denominator; do not fabricate it.

**Required scope:** Yorkshire and the Humber LAs, children, 12 months ending March 2026 vs March 2025; same patient-location geography. If comparable population denominators unavailable, report counts and changes only, no cross-area coverage rank.

**Fields to locate:** period ending; geography type; LA code/name; patient age group; patients seen; population/percentage when officially available; disclosure flag. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

Save the files locally in `data/raw/`. Open a small preview first; do not try to load a huge file into a spreadsheet. Record filename, URL, release, date acquired, original column headings, unit, and licence in [source manifest](../data/metadata/SOURCE_MANIFEST.md). If a source is revised, select the specified edition or document the replacement and compare scope before continuing.

## Days 2–3: profile and prepare
Use Excel/LibreOffice or Python. Read publisher notes, inspect rows, identify header/footer and total rows (for published tables), create a field mapping for period ending; geography type; LA code/name; patient age group; patients seen; population/percentage when officially available; disclosure flag. Record the row grain and choose exactly the stated cohort. Keep the raw source unchanged and separate from your cleaned working table. Create a quality table with original, eligible, excluded and missing counts; for published tables count source cells/rows, not respondents.

## Days 4–5: compute your metrics
1. Filter to LA geography, child group, March end dates and same patient-location basis. Keep suppressed counts null. Match comparable child population age and geography only if necessary.
2. Verify 12-month windows and avoid summing overlapping rolling counts. If rates unavailable, compare time change within authority, not raw counts as access ranking..

Pause and calculate one metric manually before charting. Illustrative: 5,000 children seen / 10,000 resident children =50% recorded NHS reach; not proof that remaining children lack access. Work from the actual data rather than the example.

## Day 6: build the charts
Coverage rates with comparable denominator plus change chart; fallback labelled counts-only time comparison. Export the table to `outputs/dental_reach.csv` with columns la_code,area,period_end,patients_seen,population,reach_pct,prior_reach_pct,change_pp,quality_flag. Provide titles, units, dates, denominator and labels; avoid visual ranking of suppressed/unsupported cells. A dashboard is optional; a clearly labelled editable analytical report is sufficient.

## Day 7: validate
1. No mixed child/adult periods.
2. unique LA-period.
3. denominator consistent.
4. rate only with verified population.
5. suppressions retained.
6. five source cells checked..

Complete [validation log](../docs/03-validation/test_results.csv) with actual and expected results. Re-run your calculations starting from the acquired files. If a required source is blocked, preserve the error and notify the reviewer rather than switching datasets without agreement.

## Days 8–10: communicate and submit
Three evidence requests/referral priorities where rates supported; distinguish recorded NHS use from unmet need, private care, access barriers and clinical advice.

For each finding state measure, period, comparison, source row/table, caveat and next step. Finish the [submission template](../submission/FINAL_SUBMISSION.md) and tag your final work. Ask a reviewer to reproduce one result from the instructions.

## Troubleshooting
- Blank or suppressed values are not zero: leave null and report exclusions.
- If a workbook has merged headings, inspect the table notes, then select the actual header row; do not import summary totals as detail.
- If totals disagree, check dimensions, duplicate keys, units, missingness and publisher rounding before presenting a result.
- If required denominators are unavailable, use the bounded fallback in the brief, and describe conclusions that are not supported.
- For Excel alternatives use [LibreOffice Calc](https://www.libreoffice.org/discover/calc/); for Python use [pandas IO](https://pandas.pydata.org/docs/user_guide/io.html), for SQL see [DuckDB import](https://duckdb.org/docs/stable/data/overview).