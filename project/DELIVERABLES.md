# Deliverables — Children's NHS Dental Access Analysis

| ID | Artifact | Required evidence |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` | Exact files, source dates, scope, unit, cohort inclusion/exclusion, field mapping, licence, business question and stakeholder. |
| D2 | `analysis/analysis.sql`, `analysis/analysis.ipynb` or `analysis/analysis.xlsx` | Editable, repeatable preparation and calculation; retain raw data unmodified; document excluded and missing records. |
| D3 | `outputs/dental_reach.csv`, `outputs/data_quality.csv`, `outputs/report.pdf` or editable report | Summary columns: la_code,area,period_end,patients_seen,population,reach_pct,prior_reach_pct,change_pp,quality_flag. Quality table: check, input count, retained count, excluded/missing count, reason, unit. Coverage rates with comparable denominator plus change chart; fallback labelled counts-only time comparison. |
| D4 | `docs/03-validation/test_results.csv` | All 6 scenario-specific tests recorded with actual/expected, evidence and disposition. At least five traceable source spot checks; resolve material failures or explicitly block affected conclusions. |
| D5 | `docs/04-handover/recommendation.md` | Three evidence requests/referral priorities where rates supported; distinguish recorded NHS use from unmet need, private care, access barriers and clinical advice. Each recommendation links to a figure/table, scope, proposed next step, owner and measure to evaluate. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Exact commit/tag, artifact links, reproduction instructions, limitations, assistance disclosure. |

## Required content of decision pack
One-page executive summary (decision, key evidence, scope); 2–4 labelled charts with units and source; table of priority actions (group, actual result, comparison, owner, next step, measurement and limitation); methods/quality appendix. An editable workbook/script/notebook and exported CSV are required; screenshots alone do not count. Make the number of recommendations match supported evidence, not a quota achieved by inventing findings.

## Evidence standard
- reach (%) = child patients seen in preceding 12 months / matching child population ×100 where denominator exists
- change pp
- count change
- denominator coverage

Every number in the report must be traceable to the summary table. Reviewer must be able to locate the original source cell/row and reproduce the formula. Keep raw files local.