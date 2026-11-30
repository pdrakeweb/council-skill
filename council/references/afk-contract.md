# Being called by the `afk` skill — Trailer v1 contract

The `afk` skill routes decisions **and questions it would otherwise have asked
the user** here while they are away. It invokes council with `--caller afk`.
That flag is the only signal of AFK mode; never infer it from the wording of
the brief.

This file is the single statement of the contract. afk-skill's
`CLAUDE.md` mirrors it; change both in the same session (see this repo's
`CLAUDE.md`, *The contract with afk-skill*).

## What `--caller afk` changes

- **No questions.** The brief arrives pre-built. Use it as-is; never ask a
  clarifying question — there is nobody there to answer, and asking is how an
  AFK session stalls. If the brief is missing something, that is a NEED.
- **The "do not convene" gate is skipped.** afk routes only questions it needs
  answered. If a question truly cannot be councilled (it has a checkable
  answer the seats cannot check, or there are no options to choose between),
  emit `NONE | low` with a `COUNCIL_NEED` line saying why.
- **Defaults:** `--rounds 2 --quiet`. Drop to `--rounds 1` if afk says a queue
  is waiting. afk passes `--lite` for trivially reversible decisions (one
  command, no external state, nothing built on top).
- **Research** runs on its normal heuristics. An AFK council depends on it
  more, not less: nobody is present to catch a stale premise.
- **The log is still written in full**, with seat summaries, even though
  `--quiet` trims the reply. afk reads the seat summaries from the file named
  on `COUNCIL_LOG`.
- **The trailer is emitted on every path** — see below.

## The trailer

The last lines of the reply, in this order, with nothing after them:

```
COUNCIL_VERDICT: <ID|NONE> | CONFIDENCE: <high|medium|low>
COUNCIL_NEEDS: <comma-separated missing facts, or none>
COUNCIL_TRAILER: v1
COUNCIL_NEED: <one missing fact>
COUNCIL_ACTION: <one line: what to do for the chosen option, or "none">
COUNCIL_LOG: <path to the council log file, or none>
```

Field rules:

| Line | Rule |
|---|---|
| `COUNCIL_VERDICT` | Byte-compatible with the pre-v1 line. `<ID>` is exactly one option ID from the brief (`A`, `B`, `C`, … for classic, dmad, lite and custom panels), or for the `review` panel one of `SHIP`, `SHIP_WITH_FIXES`, `DO_NOT_SHIP`. `NONE` when no ruling exists. Never free text. |
| `CONFIDENCE` | Lowercase. Mapped from the Judge's line `CONFIDENCE: HIGH — <row>` by taking the level word and lowercasing it: `HIGH` → `high`, `MEDIUM` → `medium`, `LOW` → `low`. `NONE` is always paired with `low`. |
| `COUNCIL_NEEDS` | Byte-compatible with the pre-v1 line: the load-bearing NEEDs, comma-separated, or `none`. Kept for older consumers; v1 consumers read the `COUNCIL_NEED` lines instead. |
| `COUNCIL_TRAILER` | The literal `v1`. Its presence tells the consumer the lines below it exist. |
| `COUNCIL_NEED` | 0..n lines, one per load-bearing NEED, the same items as `COUNCIL_NEEDS`. One fact per line, so a fact may contain commas. Zero lines when `COUNCIL_NEEDS: none`. |
| `COUNCIL_ACTION` | One line, from the Judge's RECOMMENDED ACTION for the chosen option. `none` when the verdict is `NONE`. |
| `COUNCIL_LOG` | The path of this run's log file, relative to the working directory, or `none` if it could not be written (the log is then printed to chat, per SKILL.md *Error handling*). |

## Every path emits a trailer

| Path | Trailer |
|---|---|
| Normal verdict | From the Judge's output, per the field rules. |
| `--lite` run | Same as a normal verdict. |
| The Judge fails (spawn errors, returns nothing, or returns no VERDICT or no CONFIDENCE) | `NONE \| low`; the NEEDs are the seats' collected load-bearing NEED lines, or `none`; `COUNCIL_ACTION: none`. The orchestrator emits it mechanically — a status line, not a ruling. The log records `JUDGE FAILURE` and whatever the Judge returned. Return the seat summaries above the trailer. |
| All seats fail | `NONE \| low`, with `COUNCIL_NEED: no council seat returned output`. |
| Sub-agents cannot be spawned here (for example, council was invoked from inside a sub-agent) | `NONE \| low`, with `COUNCIL_NEED: council could not run — sub-agents unavailable in this context`. |
| The question cannot be councilled (see the gate above) | `NONE \| low`, with a `COUNCIL_NEED` naming why. |

## How afk consumes it

Recorded here so the two repos cannot drift on meaning:

- `high` / `medium` → proceed with the option `COUNCIL_VERDICT` names, using
  `COUNCIL_ACTION` as the step.
- `low` → do not proceed: block the item and escalate it in the return
  briefing. `NONE` is always `low`, so it fails closed.
- A missing trailer, a malformed trailer, or an ID that is not one of the IDs
  afk put in the brief → treated as `low`.
- The `COUNCIL_NEED` lines become the "questions the council couldn't answer"
  section of the user's return briefing — the things only the user can close.

## Example

```
### Verdict — confidence: MEDIUM
B — Move the 3 incident-implicated job types to pgmq; leave the other 37 on
Celery. Check `acks_late` first.

COUNCIL_VERDICT: B | CONFIDENCE: medium
COUNCIL_NEEDS: current acks_late setting in the Celery config
COUNCIL_TRAILER: v1
COUNCIL_NEED: current acks_late setting in the Celery config
COUNCIL_ACTION: Read the two incident postmortems and the current Celery acks_late setting before writing any pgmq code
COUNCIL_LOG: council_log_20261130-143200_celery-migration.md
```
