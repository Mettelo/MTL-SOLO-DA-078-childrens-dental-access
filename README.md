# Children's NHS Dental Access Analysis

**MTL-SOLO-DA-078 · Mettelo Solo Project · Data Analytics · Beginner–Intermediate · 7–10 days (15–25 hours) · One participant**

## 1. What you are building

A regional dental planning team needs to know where recorded NHS dental reach among children is relatively low, without treating dental attendance as unmet need.

**Decision owner:** NHS dental service planning analyst at a fictional organisation.

**Commissioned decision:** Which three local authorities warrant further service-planning investigation based on recorded NHS dental reach among children?

This is a simulated professional engagement using public data, not a real client commission. No paid tools, AI model or team is required. You are responsible for analysis, validation and recommendations; no production deployment.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [Patient-location patients seen CSV](https://opendata.nhsbsa.net/dataset/b892adea-e113-4169-b189-055e7663b1db/resource/626c970d-5016-437f-b02b-311645eca03a/download/sdc_geo_dental_patients_seen_patient_location_201920_202627.csv)
- [Specific CSV resource preview and download](https://opendata.nhsbsa.net/dataset/dental-official-statistics/resource/626c970d-5016-437f-b02b-311645eca03a)



**Official dataset:** [NHSBSA Dental Statistics England 2025/26](https://opendata.nhsbsa.net/dataset/dental-official-statistics)

Download 'Patients seen geographical aggregations - patient location' CSV; use corrected annual summary tables from https://www.nhsbsa.nhs.uk/statistical-collections/dental-england/dental-statistics-england-202526 . If the CSV does not publish a comparable population percentage, use the published patient-location summary rate or obtain matching official ONS population denominator; do not fabricate it.

**Required scope:** Yorkshire and the Humber LAs, children, 12 months ending March 2026 vs March 2025; same patient-location geography. If comparable population denominators unavailable, report counts and changes only, no cross-area coverage rank.

**Fields to locate:** period ending; geography type; LA code/name; patient age group; patients seen; population/percentage when officially available; disclosure flag. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

**Licence and attribution:** NHSBSA OGL 3.0 as stated on portal; cite release and patient-location view. Use aggregate data only. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

Read [data guidance](data/README.md) and [Getting started](project/GETTING_STARTED.md). Raw files are not included in this master repository.

## 3. Questions your work must answer

1. Which areas have lower recorded reach?
2. Which changed on equivalent periods?
3. What other evidence would be needed to interpret service barriers?

## 4. How to complete it

1. Filter to LA geography, child group, March end dates and same patient-location basis. Keep suppressed counts null. Match comparable child population age and geography only if necessary.
2. Verify 12-month windows and avoid summing overlapping rolling counts. If rates unavailable, compare time change within authority, not raw counts as access ranking..

**First checkpoint:** A populated source manifest, a small filtered preview with field mapping and a manually calculated metric from the approved data. Tools: Excel/LibreOffice or Python. See [local setup](project/LOCAL_BUILD_GUIDE.md).

## 5. What you must submit

| ID | Artifact | Required evidence |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` | Exact files, source dates, scope, unit, cohort inclusion/exclusion, field mapping, licence, business question and stakeholder. |
| D2 | `analysis/analysis.sql`, `analysis/analysis.ipynb` or `analysis/analysis.xlsx` | Editable, repeatable preparation and calculation; retain raw data unmodified; document excluded and missing records. |
| D3 | `outputs/dental_reach.csv`, `outputs/data_quality.csv`, `outputs/report.pdf` or editable report | Summary columns: la_code,area,period_end,patients_seen,population,reach_pct,prior_reach_pct,change_pp,quality_flag. Quality table: check, input count, retained count, excluded/missing count, reason, unit. Coverage rates with comparable denominator plus change chart; fallback labelled counts-only time comparison. |
| D4 | `docs/03-validation/test_results.csv` | All 6 scenario-specific tests recorded with actual/expected, evidence and disposition. At least five traceable source spot checks; resolve material failures or explicitly block affected conclusions. |
| D5 | `docs/04-handover/recommendation.md` | Three evidence requests/referral priorities where rates supported; distinguish recorded NHS use from unmet need, private care, access barriers and clinical advice. Each recommendation links to a figure/table, scope, proposed next step, owner and measure to evaluate. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Exact commit/tag, artifact links, reproduction instructions, limitations, assistance disclosure. |

## 6. How you know you have finished

- reach (%) = child patients seen in preceding 12 months / matching child population ×100 where denominator exists
- change pp
- count change
- denominator coverage

- No mixed child/adult periods.
- unique LA-period.
- denominator consistent.
- rate only with verified population.
- suppressions retained.
- five source cells checked..

**Example (invented solely to demonstrate calculation):** Illustrative: 5,000 children seen / 10,000 resident children =50% recorded NHS reach; not proof that remaining children lack access.

Success means transparent, reproducible evidence, not a predetermined finding or achieved operational benefit. If a metric is unsupported, explain why and use the bounded fallback in the brief rather than fabricate results.

## 7. Detailed project pack

| Stage | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Data | [Data guide](data/README.md) · [Source register](data/SOURCE_REGISTER.md) · [Manifest](data/metadata/SOURCE_MANIFEST.md) |
| Build | [Build guide](project/LOCAL_BUILD_GUIDE.md) · [Deliverables](project/DELIVERABLES.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Review | [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [Success metrics](project/SUCCESS_METRICS.md) · [Rubric](project/ASSESSMENT_RUBRIC.md) · [Traceability](project/REQUIREMENTS_TRACEABILITY.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final template](submission/FINAL_SUBMISSION.md) |

## 8. Submit your own work

Create a personal delivery repository named `MTL-SOLO-DA-078-<your-handle>` or the assigned Mettelo repository. Follow the [contribution standard](CONTRIBUTIONS.md). Invite the designated reviewer if required; do not publish restricted materials. Tag your reviewed commit `v1.0-mettelo-submission` and submit the URL. Do not submit work to this master challenge repository.

---
**Mettelo — Built for What's Next**
