# Decisions

Add the newest at the top: what changed, and why.

## 2026-12-26: Version 1

- This repository is the source of truth. The web pages are a visual copy.
- Existing apps are not rewritten. Add checks around one risky part at a time, and fix only what fails.

## To confirm

These steps are in the system, but I have not confirmed that I follow them yet. Mark each one "yes", "planned" or "remove".

- [ ] Two agents working in parallel from one API contract
- [ ] Frontend tests and AI evals on every pull request
- [ ] The code review steps: point at the issue, review, sort findings, fix with a test
- [ ] Full logging in Loki (shown on the playbook web page)
