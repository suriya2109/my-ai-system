# Checks

## Four gates before "done"

1. **Backend:** tests for calculations, the API and failure cases.
2. **Frontend:** unit tests, type check and production build.
3. **Real browser:** a real click-through on the local app.
4. **Agent path:** send the request through the real chat, then check the state it made.

Write PASS, FAIL or BLOCKED for each, with the command and the evidence.

## Six kinds of checks

| Check | Question it answers | Example: split a bill | Tool |
| --- | --- | --- | --- |
| Examples | Does a known case work? | 900 for 3 people is 300 each | pytest |
| Properties | What must always be true? | The shares add up to the bill | Hypothesis, Hegel, Bombadil for screens |
| Fuzzing | What do strange inputs do? | 0 people, or a bill of 1 paisa | Hypothesis, Bombadil |
| Oracles | Does it match an answer I trust? | A slow, simple method agrees | A trusted reference |
| Regressions | Is the old bug still fixed? | 100 for 3 people is tested forever | git bisect finds the bad commit |
| Formal | Can the design itself fail? | Two people pay at the same moment | TLA+ |

## Habits

- See the test fail on the broken code first, for the right reason.
- Read the diff, not the chat. Look for deleted tests and files I did not ask for.
- If I can't review a change in two minutes, it is too big.
- If I repeat a review comment, turn it into a linter rule.
