# 20. Privacy + Camera Policy — 0b51da59

## Data categories (GDPR Art. 6 basis per row)
- Customer name + phone + address (contract basis, GDPR Art. 6.1.b)
- Drone position + telemetry (legitimate interest, GDPR Art. 6.1.f)
- Camera footage during delivery (legitimate interest + consent for marketing reuse)
- Audit logs (legal obligation, GDPR Art. 6.1.c)

## Camera handling
- Camera captures only during final-approach and delivery phases
- On-device YOLO-based face + license-plate blur applied before transmission
- Footage encrypted in transit (TLS 1.3) and at rest (AES-256)
- Default retention 30 days; auto-delete via scheduled job
- DSAR (data subject access request) workflow: 30-day SLA; verified via app login

## DPO signoff required: True

## Transparency commitments
- Privacy policy page lists every processor (sub-processor inventory)
- Camera-active LED on every drone; audible chirp during recording
- Annual GDPR audit + report posted to /safety