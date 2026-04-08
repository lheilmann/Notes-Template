---
tags:
  - meeting
  - client/acme
  - meeting/kickoff
client: acme
date: 2026-04-08
---
## Attendees

- [[Jane Doe]] (Engineering Lead)
- Tom Baker (Product Owner)
- Sarah Lin (QA)

## Notes

- Project scope confirmed: migrate legacy batch jobs to event-driven architecture by Q3
- Team works in 2-week sprints; next sprint starts Monday
- Main constraint is a hard go-live date in September — no flexibility #decision
- Jane flagged that the current test coverage is below 40% — this is a risk we need to address early #pattern

## Decisions

- We will use Kafka as the event broker — already approved by the architecture board #decision
- First milestone: have the CI pipeline running by end of sprint 1

## Action Items

- [ ] Set up local dev environment 📅 2026-04-10 #client/acme
- [ ] Review existing architecture docs shared by Tom 📅 2026-04-09 #client/acme
- [ ] Book intro 1-1s with Jane and Sarah 📅 2026-04-09 #client/acme

## Open Questions

- Who owns the deployment process — DevOps or the product team?
- Is there a staging environment available for testing?

## Related

- [[Clients/Acme Corp/Overview]]
- [[001 Setup CI Pipeline]]
