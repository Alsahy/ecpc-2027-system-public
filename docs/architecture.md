# ECPC 2027 — System Overview

## 1. Product purpose

ECPC 2027 is a training coordination platform for competitive programming communities. It brings trainee practice, team commitments, and coach follow-up into one workflow.

The product is organized around three role-oriented experiences:

- **Trainee dashboard:** personal progress, assigned tasks, shared team tasks, activity indicators, completed work, and excuse submission.
- **Team workspace:** member overview, shared commitments, and pinned team resources.
- **Coach dashboard:** cross-team monitoring, member follow-up, overdue work, activity refresh, excuse review, encouragement nudges, and review of progress digests.

## 2. Core domain concepts

### Teams and members

A team groups trainees under a shared training plan. A member belongs to a team and may have a Codeforces handle used to retrieve competitive-programming activity.

### Individual tasks

An individual task is assigned to one trainee. It can include a category, priority, deadline, and reference URL. Its completion state belongs to that trainee's task.

### Shared team tasks

A shared task is assigned to a team rather than copied to each member. It has one shared completion state. This distinction avoids inconsistent duplicate task records when the work is genuinely collective.

### Activity and progress

The platform combines task state with Codeforces activity indicators, including whether a trainee solved a problem during the current day and their current solving streak. Activity can be refreshed through the application.

### Supporting workflows

- Team resource links keep useful references in one place.
- Excuse records allow trainees to submit a reason and coaches to review records by period or member.
- Encouragement nudges provide lightweight coach-to-trainee communication.
- Progress digests can be queued for coach review, then approved for dispatch or skipped.

## 3. Production architecture

The live application uses a layered architecture:

1. **Browser layer** — role-oriented HTML/CSS/JavaScript interfaces for trainees, teams, and coaches.
2. **Identity and authorization** — Google sign-in verification and server-side role checks. A coach identity is handled separately from trainee membership.
3. **Application API** — Python serverless handlers for authentication, team data, task operations, excuses, team resources, and communication/review actions.
4. **Operational data** — Notion stores structured training records such as members, teams, tasks, excuses, and team links.
5. **Session and transient state** — Redis is used for session-related and short-lived application state.
6. **External activity source** — Codeforces API data is used to enrich trainee progress.
7. **Automation and notifications** — scheduled GitHub Actions support synchronization and report workflows; Telegram is used for operational notifications.

Conceptual request flow:

```text
Browser dashboard
      |
      v
Authenticated application API
      |
      +---- Identity / role validation
      |
      +---- Notion: teams, members, tasks, records
      |
      +---- Redis: sessions and transient state
      |
      +---- Codeforces: activity signals
      |
      +---- Automation / messaging workflows
```

The public documentation intentionally describes responsibilities and data flow, not production endpoint inventories, secret names, database identifiers, deployment configuration, or operational scripts.

## 4. Coach dashboard

The production coach dashboard provides a consolidated view across teams and members. Its reviewed capabilities include:

- Team and member summary indicators.
- Search and filters for trainees, activity status, and overdue work.
- Individual and shared task visibility, including completion updates.
- Codeforces activity refresh across members.
- Coach-to-trainee encouragement nudges.
- Excuse review with date-range and member filtering.
- Review of queued progress digests, with approve/send or skip actions.
- Shareable team/member progress summaries through communication links.

The original coach page remains in the private production repository. This public snapshot contains a separate `coach-preview.html` implementation that recreates selected monitoring and review workflows with fictional data. Search, filters, task checkboxes, nudge feedback, digest review, and excuse filters operate locally in the browser only. They do not send requests, dispatch notifications, or update production records.

## 5. Public portfolio snapshot

This repository is a curated, static portfolio representation—not a deployable copy of the production system.

| File | Purpose |
| --- | --- |
| `index.html` | Project landing page and guided overview |
| `demo.html?preview=trainee` | Trainee interface preview with fictional data |
| `team.html?preview=design` | Team interface preview with fictional data |
| `coach-preview.html` | Coach interface preview with fictional data and local-only interactions |
| `README.md` | Project summary and local preview instructions |
| `SECURITY.md` | Public repository security scope |

The preview pages are designed to run without production credentials or API connectivity. Actions that would mutate production records are unavailable in preview mode.

## 6. Data and security boundaries

- Sample names, handles, tasks, and links in the public previews are fictional.
- No production trainee records or private database identifiers belong in this repository.
- Production credentials, OAuth configuration, session secrets, notification state, scheduled automation, and deployment settings remain private.
- The public repository must not be connected to the production deployment.
- The private repository remains the source of truth for the live application.

## 7. Run the previews locally

From the repository root:

```bash
python3 -m http.server 8000
```

Open:

- `http://localhost:8000/index.html`
- `http://localhost:8000/demo.html?preview=trainee`
- `http://localhost:8000/team.html?preview=design`
- `http://localhost:8000/coach-preview.html`

The pages are static previews. They do not require Google OAuth, Notion access, Redis, Telegram, or a running API server.
