# MIG Cloud Overlay

This directory is the managed control plane overlay surface.

Current implementation in `migd` exposes:
- `POST /cloud/v0.1/orgs`
- `POST /cloud/v0.1/tenants`
- `POST /cloud/v0.1/gateways`
- `GET /cloud/v0.1/usage`

Future work includes AWS multi-region control plane services, metering pipeline, and DR automation.
