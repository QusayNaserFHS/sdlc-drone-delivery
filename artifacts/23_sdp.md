# 23. Software Development Plan (SDP) — 0b51da59

## Methodology track
- **safety_track:** Waterfall with phase gates (firmware, routing, telemetry)
- **apps_track:** Agile Scrum, 2-week sprints (cloud, dashboard, app, landing)

## Life-cycle environment
Linux dev workstations; PX4 SITL on dev; HIL bench in lab; cloud staging in AWS dev account

## Standards
- MISRA C 2012 for firmware
- TypeScript strict mode for cloud/web/mobile
- PEP 8 + ruff for any tooling Python
- Conventional Commits + signed-off-by

## Milestones
- Q1: SRR + PDR (Software Requirements Review + Preliminary Design Review); sim-only flights
- Q2: CDR + SITL integration; first private VLOS test flights
- Q3: HIL + first commercial Part 107 flights in one zone
- Q4: Multi-zone + BVLOS waiver application

## Transition criteria
Each phase gate produces a documented review record; CCB approves before next phase starts.