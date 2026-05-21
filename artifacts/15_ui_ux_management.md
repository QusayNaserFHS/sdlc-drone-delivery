# 15. UI/UX — Management Dashboard — 0b51da59

**Surface:** Management dashboard (web, Next.js)
**Users:** Dispatcher, Chief Pilot, Fleet manager, Safety officer

## Pages
- **`/`** — Today at a glance: active flights, pending orders, fleet health, weather
- **`/fleet`** — All drones: status, location, maintenance due, recent flights
- **`/fleet/[id]`** — Single drone: telemetry history, flight log, photos, incidents
- **`/orders`** — Pending + active + delivered, filter by zone/time/customer
- **`/map`** — Live map: all active flights + NFZs + weather + ADS-B traffic
- **`/incidents`** — Incident reports, FAA-filing workflow, root-cause docs
- **`/maintenance`** — Schedule, overdue, parts inventory
- **`/users`** — RPIC roster, certifications, training records
- **`/reports`** — FAA compliance reports, audit exports, weekly KPIs
- **`/audit`** — Audit log search; immutable evidence for ISO 27001

## Key components
- LiveMap
- FleetCard
- TelemetryChart
- IncidentDrawer
- MaintenanceCalendar
- AuditTimeline
- WeatherWidget
- OrderQueue
- RpicShiftBoard
- ConfirmDestructiveDialog

## A11y
- WCAG 2.1 AA; high-contrast theme for control-room ambient light; keyboard-only ops

## Themes
- light, dark, high-contrast

## Real-time
- WebSocket → server-sent telemetry rolled up at 1 Hz per drone