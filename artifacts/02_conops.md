# 02. Concept of Operations (ConOps) \u2014 0b51da59

## Mission types
- scheduled grocery + pharmacy delivery
- on-demand small package
- B2B medical sample courier

## Operating envelope
- **altitude_agl_ft:** 100-400
- **speed_kts_max:** 35
- **payload_kg_max:** 5
- **wind_kts_max:** 25
- **precip_allowed:** False
- **visibility_sm_min:** 3
- **ceiling_ft_min:** 1000

## Concept of use
1. Customer places order via mobile app or website.
2. Dispatch software groups orders within delivery radius + assigns to drone slot.
3. Drone loads at depot conveyor (human attendant verifies).
4. Mission plan auto-generated: avoids NFZs, weather hot spots, recent NOTAMs.
5. Pre-flight checklist: battery, payload secure, comms link, GPS lock, RPIC present.
6. Take-off authorized by Remote Pilot in Command (RPIC).
7. Telemetry streams to ground station every 1 s; customer sees ETA + map.
8. Drone hovers at delivery point, lowers package via tether OR lands on customer-designated pad.
9. Customer confirms receipt in app; return-to-depot mission.
10. Post-flight log archived to ISO 27001-encrypted bucket; auditable retention 7 years.

## Abnormal modes
| Event | Response |
|---|---|
| lost link | auto return-to-launch (RTL) after 30s; secondary radio failover |
| low battery | divert to nearest authorized landing zone (LZ) |
| weather change mid-flight | RTL or divert based on current vs forecast |
| hardware fault detected | controlled descent + parachute (geofenced LZ) |
| geofence breach | auto-hold + RPIC override required |

## Personnel
- **Rpic Per Drone:** 1
- **Visual Observers Per Route:** 1
- **Dispatch Ops Per Shift:** 2
- **Ground Crew Per Depot:** 3