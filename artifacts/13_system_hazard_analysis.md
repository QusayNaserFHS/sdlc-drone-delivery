# 13. System Hazard Analysis (SHA) — 0b51da59

7 hazard scenarios across architecture subsystems.

| ID | Subsystem | Scenario | Severity | Mitigation |
|---|---|---|---|---|
| SHA-001 | S-FLIGHT | Geofence breach + RPIC override fails | Catastrophic | Dual-channel geofence (firmware + companion computer); RPIC override requires 2-step confirm |
| SHA-002 | S-ROUTE | Routing returns path through NFZ due to stale data | Catastrophic | NFZ data refreshed every 1 h; path-validation pass after planning; firmware geofence backstop |
| SHA-003 | S-GROUND | Telemetry MQTT broker offline; both LTE + 900MHz fail | Major | Drone executes cached RTL mission on link loss > 30 s |
| SHA-004 | S-CLOUD | Order dispatch sends two drones to same target | Major | Per-order lock; route deconfliction; pre-flight dispatcher confirm |
| SHA-005 | S-MGMT | Dispatcher misclicks 'cancel all' | Major | Confirm dialog with typed-in confirm + 5-min undo window |
| SHA-006 | S-AUDIT | Audit log tampering by insider | Major | Append-only WORM bucket; daily Merkle-root hash to external attestation |
| SHA-007 | S-WEATHER | Weather API returns stale data labeled fresh | Major | Source-side freshness timestamp validated; fallback source |