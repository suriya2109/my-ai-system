# My AI engineering system

How I build software with AI agents. This repository is the source of truth: if something changes, I change it here first.

**One idea:** I own the process. The AI writes, and I decide and check.

## The six phases

| Phase | I do | The AI does | Result |
| --- | --- | --- | --- |
| 1. Set up | Install tools, sign in, keep keys out of git | Set the issue tracker, labels and doc locations | `AGENTS.md`, `docs/agents/` |
| 2. Define | Say who it is for, why, and the limits | Interview me | `PRODUCT.md` |
| 3. Sharpen | Answer each question | Find conflicts, record decisions | `CONTEXT.md`, ADRs, a prototype of the risky part |
| 4. Plan | Approve the spec and the tickets | Write the API contract, spec and thin tickets | `docs/api-contract.md`, GitHub issues |
| 5. Build | Read the tests and the diff | One ticket at a time, test first, then review | Code, tests, proof |
| 6. Deploy | Say yes, then check real values | Build, deploy, check health after each step | A live app and new feedback |

Feedback from phase 6 goes back to phase 3.

## The cybernetic loop

From BG Ghose's talk. Steer the system by feeding its result back in, like a thermostat.

```mermaid
flowchart TD
    G["Goal: my spec"] --> C{"Compare: pass, or a gap?"}
    C -->|Gap| K["Controller: me or my harness"]
    K --> A["Actuator: AI agent"]
    A --> S["System: my codebase"]
    S --> T["Sensor: tests and linters"]
    T -->|Feedback| C
    D["Disturbance: new idea or bug"] -.-> S
    C -->|Pass| R["I read the diff, then ship"]
```

If it keeps going round without improving, I step in and change the goal or the checks.

## Files

| File | Use it for |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Rules every AI agent reads. Copy it into each new app |
| [CHECKLIST.md](CHECKLIST.md) | Starting a new app |
| [CHECKS.md](CHECKS.md) | The four gates and the six kinds of checks |
| [PROMPTS.md](PROMPTS.md) | Skills and prompts I reuse |
| [DECISIONS.md](DECISIONS.md) | What I changed in this system, and why |

Visual pages: [AI engineering playbook](https://claude.ai/artifact/YWuhi6up6cqA4J2tUczoVj) and [Reliable AI software](https://claude.ai/artifact/BAYZ7Rutq872iBjfrSDoEp).

Reading list: [AI engineering links and event notes](https://docs.google.com/spreadsheets/d/1fdXtFw5BYFool7e92Zhn_BWOkZ6tFDEa6SP9-4Ym_0s/edit?gid=0#gid=0) (Google Sheet). Articles, videos and tools to study, plus my notes from the AI Native Development event.

## Rules I keep

- The repository holds the context, not the chat.
- AI understands, code calculates. Numbers come from tested code.
- If data is missing, show the reason. Never guess.
- Choose boring tools I already understand.
- A blocked or skipped check is not a pass.
- Nothing is committed, pushed or deployed until I say so.

## Where this came from

My own project rules, plus ideas from:

- [The AI SDLC guide](https://claude.ai/artifact/2nW6XXHkj6vw6NaN8sQvwp) by Bargav: the six phases, the order of the skills and the shared API contract
- [Matt Pocock's skills](https://github.com/mattpocock/skills)
- [Impeccable](https://github.com/pbakaus/impeccable), by Paul Bakaus: the product and design steps
- Baishampayan "BG" Ghose's talk "Trust me, bro", 12 December 2026 ([video](https://www.youtube.com/watch?v=OWiDysTb4T8), [slides](https://deck.spraka.sh/bg-reliable-software))
- [Guide to that talk](https://bsbarkur.github.io/explainers/bg-ghose-reliable-software/), with slides and a transcript, on bsbarkur's GitHub site
- [Harness Engineering Is Cybernetics](https://x.com/odysseus0z/status/2030416758138634583), by George (@odysseus0z)
