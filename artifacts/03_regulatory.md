# 03. Regulatory + Compliance Analysis \u2014 0b51da59

## Primary certification
- FAA Part 107 (Small UAS Commercial Operations)

## Operations in v1 (no waiver required)
- Daylight only (or civil twilight w/ anti-collision lighting)
- Visual Line of Sight (VLOS) maintained by RPIC
- Speed \u2264 100 mph; altitude \u2264 400 ft AGL
- Operate only in Class G uncontrolled airspace OR with LAANC authorization
- Not over people unless Category 2/3 compliant (we are Category 1 in v1)
- Pre-flight inspection + Remote ID broadcast

## Waivers needed for v2+
| FAR | Title | Rationale |
|---|---|---|
| 107.31 | Beyond Visual Line of Sight (BVLOS) | Required to operate beyond 5 km |
| 107.35 | Multi-drone (one RPIC, many aircraft) | Fleet operations efficiency |
| 107.41 | Operations in Class B/C/D/E airspace | Airport-adjacent depots |
| 107.39 | Operations over people (Cat 2/3) | Urban delivery zones |

## Remote ID
- All drones broadcast Remote ID per Part 89 (Standard Remote ID modules)

## Airspace
- Use LAANC for Class B/C/D/E up to ceiling; specific waivers for closer-to-airport ops

## Tracking systems
- Required: ADS-B In on each drone, NOTAM monitoring, NOAA weather feed

## No-fly zones
- All FAA UAS Facility Maps NFZ data layered into routing
- Stadiums, prisons, military bases, presidential temporary flight restrictions
- Voluntary buffer 500 ft around schools, hospitals during peak hours

## Data protection
- **GDPR:** Camera footage = personal data when faces visible; retention 30 days then anonymize
- **GDPR_DPO:** Required (we process special category data via camera, special-category lifeguard)
- **ISO_27001:** Information Security Management System (ISMS) covers cloud + ground station + customer data

## Insurance
- **third party liability USD min:** 1000000
- **hull per drone USD:** 10k-50k depending on platform
- **RPIC personal indemnity:** carried via professional liability policy