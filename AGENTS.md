# AGENTS.md

## Mission
[One sentence: what this app does and for whom.]

## Read before coding
1. PRD.md
2. docs/architecture/ARCHITECTURE.md
3. The skill that fits the task

## The AI in the app may
- understand the conversation and follow-ups
- choose from approved, typed tools
- ask a question when something required is unclear

## The AI in the app must not
- invent data or calculate results
- read or change the database directly
- silently change what the user asked for

## Architecture
- One modular app. Keep API routes thin.
- Validate every boundary with strict types.
- Put outside data behind one interface.
- If data is missing, fail with a reason. Never fill the gap.
- Saved application state is the truth, not chat history.

## Every change
1. Check the folder, branch, git status and latest commit.
2. Find or create the GitHub issue.
3. Write one failing test, then just enough code to pass it.
4. If two agents work in parallel, write the API contract first and give each its own folder.
5. Pass every gate that applies: backend, frontend, real browser, agent path.
6. Record PASS, FAIL or BLOCKED with evidence in `docs/verification/`, one file per issue. A blocked or skipped step is not a pass.
7. Never delete or weaken a test to make it pass.
8. Do not commit, push or deploy unless asked.

## Secrets
Keep them in ignored .env files. Never print them or put them in docs.
