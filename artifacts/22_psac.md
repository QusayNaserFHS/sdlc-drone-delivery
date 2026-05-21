# 22. Plan for Software Aspects of Certification (PSAC) — 0b51da59

## System overview
Drone delivery program covering: flight firmware (DAL A), telemetry+routing (DAL B), cloud+dashboard (DAL C), customer app+landing (DAL D).

## Certification basis
FAA Part 107 v1; BVLOS waiver target; DO-178C used voluntarily for software life-cycle data despite Part 107 not mandating it (defensive posture for liability + ISO 27001).

## Software level per subsystem
- **S-FLIGHT:** DAL A
- **S-ROUTE:** DAL B
- **S-GROUND:** DAL B
- **S-CLOUD:** DAL C
- **S-MGMT:** DAL C
- **S-APP:** DAL D
- **S-WEB:** DAL D
- **S-WEATHER:** DAL C
- **S-AUDIT:** DAL B

## Life-cycle processes
- Planning (this doc + SDP, SVP, SCMP, SQAP)
- Development (SRD, SDD, code, integration)
- Verification (reviews, analyses, testing per SVP)
- Configuration Management (per SCMP)
- Quality Assurance (per SQAP)
- Certification Liaison (FAA + internal)

## Additional considerations
- Use of open-source PX4: vendor sublevel B; safety overlays in-house at DAL A.