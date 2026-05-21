# 18. Database Schema — 0b51da59

**Engine:** PostgreSQL 16 with PostGIS for geospatial

## Tables (10)
- `customers (id pk, phone, email, name, addresses jsonb, region, consent_marketing, created_at)`
- `drones (id pk, serial, make_model, fcc_remote_id, max_payload_kg, status, last_maint, created_at)`
- `rpics (id pk, name, faa_cert_id, expiry, training_log jsonb)`
- `orders (id pk, customer_id fk, region, items jsonb, total_minor, status, dispatched_at, delivered_at)`
- `missions (id pk, order_id fk, drone_id fk, rpic_id fk, planned_path geometry, status, started_at, ended_at)`
- `telemetry_logs (id, mission_id fk, ts timestamptz, position geometry, alt_m_agl, battery_pct, fault_codes)`
- `incidents (id pk, mission_id fk, severity, description, faa_reportable, filed_at, root_cause)`
- `maintenance (id pk, drone_id fk, type, performed_at, technician, parts_replaced jsonb, signed_off_by)`
- `nfz_polygons (id pk, name, polygon geometry, ceiling_ft, source, effective_from, effective_to)`
- `audit_log (id pk, actor_id, role, action, resource_type, resource_id, payload_hash, ts) -- append-only`

## Indexes
```sql
CREATE INDEX missions_drone_status ON missions(drone_id, status);
CREATE INDEX telemetry_mission_ts ON telemetry_logs(mission_id, ts DESC);
CREATE INDEX nfz_geom_gix ON nfz_polygons USING GIST(polygon);
CREATE INDEX audit_resource_ts ON audit_log(resource_type, resource_id, ts DESC);
```

## RLS policies
- customers: SELECT/UPDATE WHERE id=auth.uid() OR is_admin()
- orders: SELECT WHERE customer_id=auth.uid() OR is_admin() OR is_dispatcher()
- telemetry_logs: SELECT for assigned RPIC or admin; never for customer
- audit_log: SELECT for admin; DELETE forbidden (append-only)

## Data residency
- Region column on every row; query routed to US or EU schema/cluster

## Retention
- **customers:** 7y after last order or DSAR
- **telemetry_logs:** 7y FAA
- **audit_log:** 10y (ISO 27001 + insurance)
- **incidents:** permanent