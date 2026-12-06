# Security policy

## Scope

This repository is a curated, public-facing portfolio snapshot. It contains static interface previews and documentation only. It is not the production application and must not be configured with production credentials or connected to production services.

## Excluded by design

Do not add any of the following:

- API keys, OAuth client secrets, access tokens, session cookies, or private keys.
- Production API routes or deployment configuration.
- Notion database/page identifiers or private workspace URLs.
- Trainee, coach, or team personal data.
- Runtime state, exports, logs, notification records, or scheduled automation.
- Private coach routes or other access-control paths.

The repository ignore rules cover common local secrets and runtime data files, but they are not a substitute for reviewing every proposed commit.

## Reporting

If you believe a secret or personal data has been exposed, do not reproduce it in an issue. Contact the repository owner privately and include the affected file path and commit reference.
