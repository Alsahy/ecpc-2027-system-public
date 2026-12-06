# Architecture overview

## Production system (high-level)

The private production platform is organized around these conceptual parts:

1. **Browser interfaces** — trainee, team, and coach experiences.
2. **Application API** — authenticated operations for retrieving team data and managing tasks and shared resources.
3. **Identity** — sign-in and role-aware access control.
4. **Data and integrations** — external workspace-backed records and supporting storage.
5. **Automation and notifications** — scheduled or event-driven coordination workflows.

This document intentionally stays at a conceptual level. It does not publish production endpoints, credentials, internal database identifiers, deployment settings, or operational scripts.

## Public portfolio snapshot

The public repository contains static HTML previews with fictional data:

- `demo.html?preview=trainee` initializes its preview state before authentication and uses local sample data.
- `team.html?preview=design` renders the built-in sample teams and resources.
- Both pages are read-only in preview mode and are intended to run as static files.

The public pages are not a deployable production environment. They do not require an API server, OAuth configuration, Notion access, or notification services.

## Data boundaries

All sample names, handles, tasks, and links in the previews are fictional examples. Never copy production exports or live records into this repository.
