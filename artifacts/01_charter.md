# 01. Project Charter \u2014 0b51da59

## Vision
Autonomous last-mile drone delivery within a 10 km radius of urban depots. Goal: 30-min average delivery, 99.5% safe-flight rate, FAA Part 107 + future BVLOS waiver compliant.

## In scope
- small UAS (sub-25 kg) delivery
- urban + suburban zones (Class G + approved Class B/D)
- VLOS operations day 1; BVLOS waiver track day 90
- weather windows up to 25 kts wind / no precip
- 5 kg max payload
- real-time customer tracking
- management dashboard for ops + dispatch
- drone fleet maintenance scheduling
- incident response + insurance

## Out of scope
- beyond-10km routes (v1)
- transport of hazmat / lithium-ion cells
- passenger-carrying drones
- fully autonomous swarm coordination

## Stakeholders (RACI)
| Role | Name | RACI |
|---|---|---|
| Chief Pilot | (named per program) | A |
| Safety Officer | (named) | A |
| Engineering Lead (firmware) | (named) | R |
| Engineering Lead (cloud + apps) | (named) | R |
| FAA Liaison | (named) | C |
| Customer Operations Lead | (named) | R |
| Insurance + Risk Officer | (named) | C |
| Privacy / DPO | (named, GDPR) | C |
| Information Security Officer | (named, ISO 27001) | A |

## Success criteria
- First commercial flight under Part 107 within 6 months.
- BVLOS waiver application filed by month 9.
- Zero serious incidents (NTSB-reportable) in first 12 months of operation.
- Customer median delivery time \u2264 30 min within 5 km radius.
- Fleet availability \u2265 95% during operating hours.
- FAA + GDPR + ISO 27001 audits passed without major findings.

## Team composition (20 total)
- **Firmware Engineers:** 4
- **Cloud Engineers:** 4
- **Frontend Engineers:** 3
- **Mobile Engineers:** 2
- **Qa Engineers:** 2
- **Designers:** 2
- **Chief Pilot And Safety:** 2
- **Ops Managers:** 1

## Compliance
- FAA Part 107 (Small UAS commercial)
- Future: FAA Part 137 / BVLOS waiver
- GDPR (customer data + camera footage)
- ISO 27001 (information security)