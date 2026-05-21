# 48. Retrospective — 0b51da59

## What went well
- Hybrid SDLC (Waterfall safety + Agile apps) avoided forcing flight-control into 2-week sprints
- Phase gates caught a missing hazard mitigation before flight-control code-complete
- Property-based tests for routing service surfaced 3 edge-case bugs sim tests missed
- Canary deploy auto-rollback worked once during Austin rollout (60s impact)

## What to improve
- PSAC sign-off took 4 weeks; pre-circulate draft 2 weeks earlier next time
- Pilot recurrent training overlapped sprint demos; reschedule to off-week
- Mermaid diagrams in MD docs not rendering in some viewers; switch to PNG export pipeline
- Customer-comms template for outages was incomplete; add 3 more scenario templates

## Action items
| Owner | Item | Due (week) |
|---|---|---|
| Eng Director | Pre-circulate plans 2w earlier | 12 |
| Chief Pilot | Reschedule training cadence | 4 |
| DocOps | PNG export pipeline for diagrams | 6 |
| PMM | Expand customer-comms templates | 2 |