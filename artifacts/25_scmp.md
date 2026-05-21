# 25. Software Configuration Management Plan (SCMP) — 0b51da59

**Version control:** git over GitHub; signed commits required on safety repos; branch protections on main

**Branching:** trunk-based on apps; release branches on firmware (vX.Y.Z)

## Release artifacts
- binary firmware + signed manifest
- container images (cloud)
- mobile app builds (Expo EAS)
- static landing site (Astro build artifact)

## Traceability
- Linear/Jira issue ID in every commit + PR; SRD → test → commit traceability matrix

## Audit trail
- GitHub audit log + signed commits; mirrored to ISO 27001 immutable bucket weekly

## Change control
- **safety_track:** CCB approval mandatory for any DAL-A change
- **apps_track:** PR review + 2 approvals (one from senior); deploy-time approval