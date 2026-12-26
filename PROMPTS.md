# Skills and prompts

## Skills, in order

| Step | Command |
| --- | --- |
| Set up a repository, once | `/mattpocock-skills:setup-matt-pocock-skills` |
| Capture the product | `/impeccable:impeccable init` |
| Question the idea | `/mattpocock-skills:grill-with-docs` |
| Write the spec | `/mattpocock-skills:to-spec` |
| Cut it into tickets | `/mattpocock-skills:to-tickets` |
| Build a ticket | `/mattpocock-skills:implement` |
| Review the change | `/mattpocock-skills:code-review` |

## Prompts

**Interview**

> Before any code, ask me one question at a time until you know exactly what to build.

**Check**

> Try to find an input that breaks this rule: [your rule]. Show me the failing case before you fix it.

**Simplify**

> Keep every test as it is. Make this code simpler without changing what it does.

## What to tell each agent when several work together

1. What to read first
2. Which folder it owns, and which it must not touch
3. Which tests to write
4. What to report back
