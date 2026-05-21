# 19. Threat Model (STRIDE + STPA-Sec) — 0b51da59

10 threats across air, ground, cloud, app surfaces.

| ID | Surface | STRIDE | Threat | Mitigation |
|---|---|---|---|---|
| T-01 | Drone telemetry link | Spoofing | Attacker injects fake telemetry to mislead dispatcher | mTLS on MQTT; firmware-signed packets on radio |
| T-02 | Drone command channel | Tampering | Attacker injects command to redirect drone | Signed commands with mission-scoped session key; drone refuses out-of-mission commands |
| T-03 | Customer mobile app | Information disclosure | Other customers' addresses leaked via list endpoint | RLS enforces customer_id=auth.uid(); penetration test |
| T-04 | Management dashboard | Elevation of privilege | Dispatcher gains admin privileges | Role enum + ABAC; ISO 27001 A.9 access reviews quarterly |
| T-05 | Audit log | Repudiation | Insider deletes audit log entries to cover misuse | WORM bucket + daily Merkle hash to external attestation |
| T-06 | Camera footage | Information disclosure | Footage of non-customer faces/plates retained | On-device blur; 30-day retention; DPO sign-off |
| T-07 | Routing service | Denial of service | Adversary floods route requests; legitimate orders starved | Per-customer rate limit + WAF |
| T-08 | Firmware OTA update | Tampering | Malicious firmware deployed to fleet | Signed updates + dual-control approval + staged rollout |
| T-09 | Cloud backend | Spoofing | API key leak grants drone-control access | Short-lived JWTs; per-action scopes; key rotation 30d; ISO 27001 A.9.4 |
| T-10 | ADS-B receiver | Spoofing | Adversary spoofs nearby manned aircraft to force descent | Cross-check ADS-B with FAA SWIM; require multiple sources before action |