---
tags:
  - client/acme
---
## Goal

Set up a GitHub Actions CI pipeline that runs linting, tests, and builds on every pull request.

## Context

Currently there is no automated CI. Developers merge directly to main after manual code review. Test coverage is below 40%.

## Notes

- Repo uses Maven — need to configure caching for faster builds #learning
- Agreed with Jane to start with a minimal pipeline (lint + test) before adding deployment steps #decision
- The team had a bad experience with a previous CI tool (Jenkins) — worth being mindful of this when introducing new tooling #pattern

## Tasks

- [ ] Create `.github/workflows/ci.yml` 📅 2026-04-14 #client/acme
- [ ] Configure Maven dependency caching 📅 2026-04-14 #client/acme
- [ ] Add pipeline status badge to README 📅 2026-04-15 #client/acme

## Related

- [[Clients/Acme Corp/Overview]]
- [[Meetings/2026-04-08 Kickoff Meeting]]
