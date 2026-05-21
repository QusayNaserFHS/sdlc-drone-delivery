# 05. Software Requirements Specification (SRS) — 0b51da59

15 requirements (10 functional + 5 non-functional).
DAL classification per DO-178C: A (catastrophic) to E (no effect).

## Requirements

### R-001 — Order placement (customer app + website) (functional · DAL C)
- **Acceptance:** Customer selects item, sets delivery address (geocoded), submits order. Order persisted with status=pending.
- **Owner:** fullstack-lead
- **Compliance:** GDPR Art. 6 (contract)

### R-002 — Dispatch + routing (functional · DAL B)
- **Acceptance:** System assigns order to drone slot within 60s. Route computed avoiding NFZs, current weather, NOTAMs.
- **Owner:** routing-lead
- **Compliance:** FAA 107

### R-003 — Flight control + autonomous navigation (functional · DAL A)
- **Acceptance:** Drone follows planned waypoints ±5 m horizontal, ±3 m vertical. Geofence breach → auto-hold.
- **Owner:** firmware-lead
- **Compliance:** FAA 107

### R-004 — Real-time telemetry to ground station (functional · DAL B)
- **Acceptance:** Telemetry packets at 1 Hz on LTE primary + 0.5 Hz on 900 MHz fallback. Loss-of-link triggers RTL after 30s.
- **Owner:** firmware-lead
- **Compliance:** FAA 107

### R-005 — Customer live tracking (functional · DAL D)
- **Acceptance:** Customer app shows live drone position on map + ETA. Updates every 5s (rate-limited from 1Hz telemetry).
- **Owner:** mobile-lead
- **Compliance:** GDPR (location data)

### R-006 — Delivery confirmation (functional · DAL D)
- **Acceptance:** On landing/payload-release, customer confirms in app or via auto-detect (camera + AprilTag).
- **Owner:** mobile-lead
- **Compliance:** GDPR (camera)

### R-007 — Management dashboard (ops + fleet) (functional · DAL C)
- **Acceptance:** Dispatcher sees: active flights, pending orders, drone health, weather, NFZ status. Single-pane-of-glass.
- **Owner:** frontend-lead
- **Compliance:** ISO 27001 (access control)

### R-008 — Maintenance scheduling (functional · DAL B)
- **Acceptance:** Per-drone maintenance log; auto-flag overdue inspections; lockout if maintenance overdue.
- **Owner:** ops-lead
- **Compliance:** FAA Part 107 pre-flight

### R-009 — Incident reporting (functional · DAL B)
- **Acceptance:** Any abnormal event triggers automated incident draft pre-populated; RPIC reviews/signs; FAA-reportable events flagged.
- **Owner:** safety-lead
- **Compliance:** FAA Part 107, ISO 27001

### R-010 — Camera footage handling (privacy) (functional · DAL C)
- **Acceptance:** Footage encrypted in transit + at rest; face/license-plate blur on retention; 30-day deletion default.
- **Owner:** privacy-lead
- **Compliance:** GDPR Art. 5/9/25/32

### R-011 — Safety (DAL classification) (non-functional · DAL A)
- **Acceptance:** Flight control = DAL A (catastrophic). Routing/telemetry = DAL B. Apps/dashboard = DAL C-D.
- **Owner:** safety-lead
- **Compliance:** DO-178C

### R-012 — Availability (non-functional · DAL B)
- **Acceptance:** Cloud SLO 99.9%. Per-drone availability >= 95% during operating hours.
- **Owner:** platform-lead
- **Compliance:** (none)

### R-013 — Latency (non-functional · DAL C)
- **Acceptance:** p95 telemetry ingestion <= 500 ms; p95 customer-app live update <= 5 s.
- **Owner:** platform-lead
- **Compliance:** (none)

### R-014 — Auditability (non-functional · DAL B)
- **Acceptance:** All state-mutating actions on backend emit audit log entry with actor + timestamp + hash. Flight logs retained 7 years.
- **Owner:** security-lead
- **Compliance:** FAA records, ISO 27001 A.12.4

### R-015 — Data residency (non-functional · DAL C)
- **Acceptance:** Customer + telemetry data stored in US region for US customers; EU region for EU customers.
- **Owner:** security-lead
- **Compliance:** GDPR Art. 44-49