# 06. Preliminary Hazard Analysis (PHA) — 0b51da59

7 hazards identified. Severity x Likelihood = risk; mitigations bring residual risk to ALARP.

| ID | Hazard | Severity | Likelihood | Mitigations |
|---|---|---|---|---|
| PH-001 | Drone collision with person | Catastrophic | Remote | geofence around populated areas; ADS-B + visual observer; parachute system on drones > 2 kg; Part 107 restrictions + Category 1 weight |
| PH-002 | Mid-air collision with manned aircraft | Catastrophic | Remote | ADS-B In + automated descent; 100-400 ft AGL band enforced by firmware; LAANC + airspace classification check before flight |
| PH-003 | Payload dropped on person / property | Major | Occasional | redundant latch + load cell; wind-speed gate at release; delivery only to authorized landing pads |
| PH-004 | Lithium battery fire | Catastrophic | Remote | BMS with per-cell monitoring; fire-resistant battery box; ground crew training + fire suppression at depot |
| PH-005 | Privacy violation (camera footage) | Major | Probable | on-device face/plate blurring; encrypted storage; 30-day deletion default; DPO sign-off on retention policy; GDPR Art. 25 by design |
| PH-006 | Cyber attack on fleet (drone hijack) | Catastrophic | Remote | mTLS on telemetry; signed firmware updates; isolated VLAN for ground station; ISO 27001 SoA covering A.5/A.8/A.12 |
| PH-007 | Loss of customer trust due to crash near home | Major | Occasional | proactive comms playbook; transparent incident reports; operating zone selection criteria |