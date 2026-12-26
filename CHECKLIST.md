# Start a new app

Copy this file into the new repository and tick as you go.

## 1. Understand
- [ ] Write `PRD.md`: users, problem, goal, limits
- [ ] Let `grill-with-docs` question the idea
- [ ] Record words in `CONTEXT.md` and choices in an ADR
- [ ] Prototype the part most likely to fail

## 2. Set the rules
- [ ] Copy `AGENTS.md` and change the mission
- [ ] Install skills and commit the lock file
- [ ] Create the issue labels

## 3. Build the base
- [ ] Typed models first
- [ ] Services that work without any AI
- [ ] One interface for outside data, with test data behind it
- [ ] API contract before two agents build in parallel
- [ ] Sign-in, private data and rate limits

## 4. Add the AI
- [ ] Approved typed tools only
- [ ] Guards on input, tools and output
- [ ] Ten or more eval cases, approved by two people

## 5. Prove it
- [ ] One `validate` command that runs everything
- [ ] Backend, frontend and browser tests on each pull request
- [ ] One rule that must always be true, written as a check
- [ ] A verification record for each change
- [ ] Run the real app on real data
- [ ] Review the code for each ticket

## 6. Ship and watch
- [ ] Deploy script that names the exact commit
- [ ] Health check after every step
- [ ] Monitoring switched on, with private data removed
