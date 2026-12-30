# Project brief — MTL-SOLO-DA-078

## Objective
Which three local authorities warrant further service-planning investigation based on recorded NHS dental reach among children?

## Scope and data
**Official dataset:** [NHSBSA Dental Statistics England 2025/26](https://opendata.nhsbsa.net/dataset/dental-official-statistics)

Download 'Patients seen geographical aggregations - patient location' CSV; use corrected annual summary tables from https://www.nhsbsa.nhs.uk/statistical-collections/dental-england/dental-statistics-england-202526 . If the CSV does not publish a comparable population percentage, use the published patient-location summary rate or obtain matching official ONS population denominator; do not fabricate it.

**Required scope:** Yorkshire and the Humber LAs, children, 12 months ending March 2026 vs March 2025; same patient-location geography. If comparable population denominators unavailable, report counts and changes only, no cross-area coverage rank.

**Fields to locate:** period ending; geography type; LA code/name; patient age group; patients seen; population/percentage when officially available; disclosure flag. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Business questions
1. Which areas have lower recorded reach?
2. Which changed on equivalent periods?
3. What other evidence would be needed to interpret service barriers?

## Required output grain
`dental_reach.csv`: la_code,area,period_end,patients_seen,population,reach_pct,prior_reach_pct,change_pp,quality_flag. Use one row per explicitly defined comparison group/period; add source sheet or record reference where needed. Include missingness and count reconciliation in a separate quality output.

## Analytical workflow
1. Filter to LA geography, child group, March end dates and same patient-location basis. Keep suppressed counts null. Match comparable child population age and geography only if necessary.
2. Verify 12-month windows and avoid summing overlapping rolling counts. If rates unavailable, compare time change within authority, not raw counts as access ranking..

## Metrics
- reach (%) = child patients seen in preceding 12 months / matching child population ×100 where denominator exists
- change pp
- count change
- denominator coverage

## Required visualisations and decision
Coverage rates with comparable denominator plus change chart; fallback labelled counts-only time comparison.

Three evidence requests/referral priorities where rates supported; distinguish recorded NHS use from unmet need, private care, access barriers and clinical advice.

## Out of scope
Production deployment, predictive modelling, collecting personal records, expanding to additional years without a documented need, or claiming causation. Yorkshire and the Humber LAs, children, 12 months ending March 2026 vs March 2025; same patient-location geography. If comparable population denominators unavailable, report counts and changes only, no cross-area coverage rank.

See [deliverables](DELIVERABLES.md) and [acceptance](ACCEPTANCE_CRITERIA.md).