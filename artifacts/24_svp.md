# 24. Software Verification Plan (SVP) — 0b51da59

## Objectives
- Show every requirement is verified (SRD → test traceability matrix)
- Show flight-control code is structurally covered (MC/DC for DAL A)
- Show invariants of routing algorithm hold (property-based tests)
- Show apps + dashboard meet acceptance criteria (E2E + integration)

## Methods
- Reviews: SRR, PDR, CDR (DAL A + B); peer reviews (DAL C + D)
- Analyses: Code static analysis (MISRA), Dataflow + control-flow on flight code
- Testing: Unit, integration, simulation (SITL), HIL, field

## Test categories
| Name | Scope | Tool |
|---|---|---|
| Unit tests | All DAL levels | GoogleTest (C++), Vitest (TS), pytest (Py) |
| Integration | Subsystem-pair contract tests | Custom |
| SITL | Flight scenarios end-to-end in simulator | PX4 SITL + Gazebo |
| Property-based | Routing + state machines | Hypothesis / fast-check |
| HIL | Firmware + companion computer in bench rig | Custom HIL station |
| Field test | Real flights at sanctioned ranges | RPIC + Visual observer |
| E2E | App + dashboard against staging cloud | Playwright + Detox |

## Coverage targets
- **DAL_A:** 100% MC/DC
- **DAL_B:** 100% decision coverage
- **DAL_C:** >= 80% statement
- **DAL_D:** exit criteria per req

## Regression
- Full SITL + property suite on every PR to safety branch; smoke on apps PRs