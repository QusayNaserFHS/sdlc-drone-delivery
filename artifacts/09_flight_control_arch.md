# 09. Flight Control Architecture — 0b51da59

**Stack:** Companion computer (NVIDIA Jetson) running ROS2 + safety overlay; PX4 autopilot on Pixhawk 6X

## DAL partitioning
- **DAL_A_modules:** geofence enforcer, altitude limiter, RTL-on-link-loss, battery cutoff
- **DAL_B_modules:** telemetry encoder, waypoint executor, mission monitor
- **DAL_C_modules:** mission planner integration, camera control

## Redundancy
- Dual IMU + dual GPS; voting by Kalman filter; disagreement triggers controlled descent
- Dual battery banks; hot-swap mid-flight not allowed but cross-feed during charge
- Two telemetry radios (LTE + 900 MHz); failover < 3 s

## Fail-safes
| Trigger | Action |
|---|---|
| GPS lock lost > 5 s | Hover; if not recovered in 10 s, controlled descent at current location |
| Battery < 25% | Divert to nearest authorized LZ |
| Telemetry link lost > 30 s | Return To Launch (RTL) on cached mission |
| Geofence breach | Auto-hold; RPIC must manually override |
| Wind > 25 kts gust | RTL |
| IMU disagreement | Controlled descent + parachute (if equipped) |

## Verification strategy
- Each DAL-A module has formal model (TLA+ or SCADE); each fail-safe path covered by simulation + HIL test