# ECPC 2027 — Team Progress Platform

A training coordination platform for competitive programming teams. It helps trainees and coaches organize practice, track progress, and keep shared team work visible.

## What the platform is designed to support

- Individual tasks assigned to a trainee and shared team tasks with one completion state.
- Trainee and team dashboards for tracking practice.
- Codeforces contest and problem references.
- Team resources and pinned links.
- A responsive trainee experience and coach-oriented workflows.

## Public previews

This repository is a curated portfolio snapshot. The demo pages use fictional sample data and are intended for interface review only.

- Trainee dashboard: open [demo.html](./demo.html) with `?preview=trainee`.
- Team page: open [team.html](./team.html) with `?preview=design`.

The preview pages are read-only and must not connect to the production service.

## Architecture at a glance

The private production system integrates browser interfaces with a Python API and external services for identity, data storage, team records, and notifications. Those operational integrations are intentionally not included in this public repository.

## Repository boundaries

| Repository | Purpose |
| --- | --- |
| Private `ecpc-2027-system` | Source of truth for the live system and its operational code |
| Public `ecpc-2027-system-public` | Curated, sanitized portfolio snapshot and offline UI previews |

This public repository does not contain production credentials, private database identifiers, trainee records, notification state, scheduled automation, or deployment configuration. It is not a deployable copy of the production platform.

## Run the previews locally

Use Python's built-in static server from the repository root:

```bash
python3 -m http.server 8000
```

Then open:

- `http://localhost:8000/demo.html?preview=trainee`
- `http://localhost:8000/team.html?preview=design`

## Security

See [SECURITY.md](./SECURITY.md) for the scope of this public snapshot and how to report a potential exposure.
