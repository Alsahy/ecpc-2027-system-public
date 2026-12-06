# ECPC 2027 — Training Coordination Platform

A role-based training coordination platform for competitive programming teams. It helps trainees organize practice, teams coordinate shared work, and coaches monitor progress and follow-up.

## Project overview

Start with the [project landing page](./index.html) for a guided introduction to the product, its role-based workflows, architecture, and available previews.

## Core capabilities

- Individual trainee tasks with categories, priorities, deadlines, references, and completion state.
- Shared team tasks with one common completion state.
- Trainee, team, and coach dashboards.
- Codeforces activity indicators and progress follow-up.
- Team resource links.
- Excuse records and coach review.
- Encouragement nudges and coach-reviewed progress digests.

## Public interactive previews

This repository is a curated portfolio snapshot. Preview pages use fictional sample data and are intended for interface review only.

- [Trainee dashboard](./demo.html?preview=trainee)
- [Team workspace](./team.html?preview=design)

The production system includes a coach dashboard, but the original authenticated coach page is intentionally kept in the private repository. The public landing page explains its capabilities; a dedicated fictional-data preview can be added separately.

## Architecture and documentation

- [System architecture overview](./docs/architecture.md)
- [Security scope](./SECURITY.md)

The live application uses role-aware authentication, Python API handlers, Notion for structured training records, Redis for session/transient state, Codeforces activity data, and scheduled automation/notification workflows. See the architecture document for the conceptual flow and repository boundaries.

## Repository boundaries

| Repository | Purpose |
| --- | --- |
| Private `ecpc-2027-system` | Source of truth for the live system and operational code |
| Public `ecpc-2027-system-public` | Curated portfolio snapshot, static previews, and public documentation |

This public repository is not a deployable copy of production. It does not contain production credentials, private database identifiers, trainee records, notification state, scheduled automation, or deployment configuration. Do not connect it to the production deployment.

## Run locally

From the repository root:

```bash
python3 -m http.server 8000
```

Then open:

- `http://localhost:8000/index.html`
- `http://localhost:8000/demo.html?preview=trainee`
- `http://localhost:8000/team.html?preview=design`

## Security

See [SECURITY.md](./SECURITY.md) for the scope of this public snapshot and how to report a potential exposure.
