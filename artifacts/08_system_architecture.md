# 08. System Architecture — 0b51da59

9 subsystems · 6 ADRs · 6 interfaces.

## Subsystems
| ID | Name | Owner | DAL |
|---|---|---|---|
| S-FLIGHT | Flight control firmware | firmware-lead | A |
| S-GROUND | Ground station + telemetry sink | platform-lead | B |
| S-CLOUD | Cloud backend (orders, routing, audit, fleet) | platform-lead | C |
| S-MGMT | Management dashboard (web) | frontend-lead | C |
| S-APP | Customer mobile app | mobile-lead | D |
| S-WEB | Landing website | frontend-lead | D |
| S-ROUTE | Routing service (path planning + NFZ) | routing-lead | B |
| S-WEATHER | Weather + GIS integration | platform-lead | C |
| S-AUDIT | Audit log + retention | security-lead | B |

## C4 Context
```mermaid
C4Context
  Person(customer, "Customer")
  Person(dispatcher, "Dispatcher")
  Person(rpic, "RPIC + Visual Observer")
  System(app, "Customer mobile app")
  System(web, "Management dashboard")
  System(land, "Landing website")
  System(cloud, "Cloud backend")
  System(ground, "Ground station")
  System(drone, "Drone (firmware)")
  System_Ext(faa, "FAA LAANC + UAS Maps")
  System_Ext(weather, "NOAA + Foreflight")
  Rel(customer, app, "Orders + tracks")
  Rel(dispatcher, web, "Manages fleet")
  Rel(rpic, ground, "Commands flight")
  Rel(ground, drone, "Telemetry")
  Rel(app, cloud, "REST + WS")
  Rel(web, cloud, "REST + WS")
  Rel(cloud, faa, "LAANC submit")
  Rel(cloud, weather, "Forecast poll")
```

## ADRs
### ADR-001 — Flight firmware: PX4 (open-source) on Pixhawk-class autopilot
- **Decision:** PX4 modified with safety overlays. ArduPilot considered; PX4 chosen for cleaner RTOS + companion-computer split.
- **Consequence:** DAL-A code lives in companion-computer overlay; PX4 itself treated as DAL-B (vendor).

### ADR-002 — Telemetry: 1Hz JSON over MQTT (LTE) + binary fallback over 900MHz
- **Decision:** MQTT broker on cloud edge; ZMQ-Lite over 900MHz when LTE drops.
- **Consequence:** Dual-stack tested in HIL.

### ADR-003 — Cloud: AWS us-east + eu-west; data residency enforced
- **Decision:** Lambda + RDS Postgres + S3; CloudFront for static.
- **Consequence:** Per-customer region tag on every row; routing dispatcher region-aware.

### ADR-004 — Management web: Next.js + TypeScript
- **Decision:** SSR for SEO + fast first paint; client-side hydration for real-time map.
- **Consequence:** Vercel deploy with preview branches.

### ADR-005 — Customer app: React Native (single codebase iOS + Android)
- **Decision:** React Native + Expo EAS for builds; native modules only for live tracking.
- **Consequence:** Single mobile team of 2 covers both platforms.

### ADR-006 — Routing: custom A* over discretized airspace + NFZ overlay
- **Decision:** Custom path planner; OpenAIP for airspace; FAA UAS Facility Maps for ceiling.
- **Consequence:** Property-based tests on path-planner invariants (always-avoids-NFZ, always-returns-feasible).

## Interfaces
| From | To | Protocol | Frequency |
|---|---|---|---|
| S-FLIGHT | S-GROUND | MAVLink + custom safety extension | 1 Hz |
| S-GROUND | S-CLOUD | MQTT (mTLS) | 1 Hz |
| S-APP | S-CLOUD | HTTPS REST + WebSocket for live track | 0.2 Hz |
| S-MGMT | S-CLOUD | HTTPS REST + WS | 1 Hz |
| S-CLOUD | S-ROUTE | gRPC | on-demand Hz |
| S-CLOUD | S-WEATHER | REST poll | 0.0166 Hz |