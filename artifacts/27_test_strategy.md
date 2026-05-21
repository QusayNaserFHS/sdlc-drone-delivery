# 27. Test Strategy (3-tier) — 0b51da59

## Tiers
| Tier | Scope | Method/Tool |
|---|---|---|
| Formal | Flight control DAL-A modules | Model checking (TLA+ for state machines) + theorem proving (Coq for arithmetic correctness on geofence math) |
| Property-based | Routing + telemetry encoding + state machines | Hypothesis (Python) / fast-check (TS) |
| Standard regression | Apps + dashboard + landing | Vitest + Playwright + Detox |

## Simulation
- PX4 SITL + Gazebo; mission scenarios scripted; runs in CI; gates merge

## HIL
- Hardware-in-the-loop bench: actual Pixhawk + companion computer + simulated env

## Field
- Sanctioned test range; phased: tethered, untethered VLOS, BVLOS pilot

## Coverage
- **DAL_A:** MC/DC 100%
- **DAL_B:** decision 100%
- **DAL_C:** statement >= 80%
- **DAL_D:** exit criteria

## Apps pyramid
- 70% unit / 20% integration / 10% E2E (apps track)