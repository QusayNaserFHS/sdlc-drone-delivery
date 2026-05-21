# 10. Telemetry Design — 0b51da59

## Channels
| Name | Transport | Rate | Use |
|---|---|---|---|
| primary | LTE Cat-M1 + MQTT (mTLS) | 1 Hz | normal ops |
| fallback | 900 MHz LoRa-class radio + binary | 0.5 Hz | LTE-down failover |
| command | LTE + 900MHz both | event-driven Hz | ground-to-drone commands |

## Payload schema
- `ts_unix_ms`: int64
- `drone_id`: string
- `mission_id`: string
- `lat`: float
- `lon`: float
- `alt_m_msl`: float
- `alt_m_agl`: float
- `speed_mps`: float
- `heading_deg`: float
- `battery_pct`: int
- `gps_fix`: enum{none,2d,3d,rtk}
- `comms_rssi`: int
- `state`: enum{idle,armed,takeoff,enroute,landing,returned}
- `fault_codes`: []string

## Bandwidth
- per-drone: ~3 kbps primary; 1 kbps fallback
- payload size: ~220 bytes

## Buffering
- On-board ring buffer 10 min; replay on reconnect

## Encryption
- mTLS on MQTT; AES-256-GCM with ChaCha20 fallback on radio

## Retention
- Telemetry: 7 years (FAA records); aggregated to hourly after 90 days for cost