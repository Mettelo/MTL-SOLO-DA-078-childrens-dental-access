# Acceptance criteria

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | No mixed child/adult periods | Record actual value, expected condition and evidence; pass/fail/blocked |
| T2 | unique LA-period | Record actual value, expected condition and evidence; pass/fail/blocked |
| T3 | denominator consistent | Record actual value, expected condition and evidence; pass/fail/blocked |
| T4 | rate only with verified population | Record actual value, expected condition and evidence; pass/fail/blocked |
| T5 | suppressions retained | Record actual value, expected condition and evidence; pass/fail/blocked |
| T6 | five source cells checked. | Record actual value, expected condition and evidence; pass/fail/blocked |

| Gate | Pass condition |
|---|---|
| A1 | Approved public source edition and licence notice recorded; real data, no fabricated rows. |
| A2 | Exact cohort and field mappings documented; analysis reruns from original data and yields the same summary. |
| A3 | Required summary CSV includes `la_code,area,period_end,patients_seen,population,reach_pct,prior_reach_pct,change_pp,quality_flag` (unsupported optional values null with reason). |
| A4 | Coverage rates with comparable denominator plus change chart; fallback labelled counts-only time comparison. Report figures agree with summary; charts label scope, periods and measures. |
| A5 | Three evidence requests/referral priorities where rates supported; distinguish recorded NHS use from unmet need, private care, access barriers and clinical advice. |
| A6 | Final submission and contribution disclosure complete; no raw or personal data published without permission. |

Failed material gates prevent sign-off. Blocked tests must state why; revise or constrain conclusion accordingly. Do not mark tests as passed in advance.