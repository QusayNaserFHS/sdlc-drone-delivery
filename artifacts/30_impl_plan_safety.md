# 30. Impl Plan — Safety track (Waterfall) — 0b51da59

**Track:** Waterfall with phase gates (firmware + routing + telemetry)

## Phases
| ID | Name | Duration (weeks) | Exit criterion |
|---|---|---|---|
| WF-1 | Requirements freeze | 4 | SRR signed |
| WF-2 | Preliminary design | 6 | PDR signed |
| WF-3 | Detailed design + code | 12 | CDR signed; code complete |
| WF-4 | Verification (sim + HIL) | 8 | SVP objectives met |
| WF-5 | Field test + acceptance | 6 | First commercial flight |

## Change control
- Every change post-CDR goes through CCB; impact analysis mandatory

## Deliverables
- Per DO-178C: SRD, SDD, code, test artifacts, review records, SAS at end