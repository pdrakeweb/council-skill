---
name: "council"
version: "0.5.0"
license: MIT
description: >
  Use on "council this", "convene the council", "debate this", "argue both
  sides", "stress-test this decision", "get multiple opinions", "what would a
  skeptic say", or for an architectural, strategic, or high-consequence choice
  that would earn an ADR. Sub-agents debate in clean parallel contexts,
  cross-examine each other, and a Judge rules with high/medium/low confidence
  and a recommended action; an optional research phase first builds a cited
  evidence pack so the panel argues over facts. Panels: classic, dmad, review
  (artifact review), custom seats, and a 3-spawn --lite mode. Not for questions
  with a single verifiable answer, decisions that are cheap to reverse,
  security red-team engagements, or as a substitute for reading the code or
  running a test.
when_to_use: >
  Also invoked by the afk skill (with --caller afk) for decisions and
  questions arising while the user is away, and by the
  android-app-development skill for choices a non-expert user cannot evaluate.
---

# Council

A structured multi-agent debate. Debaters open in **clean parallel contexts**,
**cross-examine each other**, and a Judge — who sees the transcript and nothing
else from your session — rules with an explicit confidence level.

The point is adversarial pressure over shared facts. A recommendation that
survives a Skeptic who was *paid to kill it*, arguing from sourced evidence
rather than recollection, is worth more than one that was never challenged.

## When to convene (and when not to)

Convene when **at least two** are true:

- The decision is expensive to reverse (schema, public API, dependency, hire).
- Reasonable experts would disagree.
- You notice yourself pattern-matching to the first plausible answer.
- The user asked for a debate, red-team of a plan, or second opinion.
- Another skill routed a decision or question here — the `afk` skill for
  decisions arising while the user is away, or the `android-app-development`
  skill for choices a non-expert user cannot evaluate themselves.

**Do not convene** for questions with a checkable answer (run the test, read
the code, grep it), for pure preference with no downside, or when speed matters
more than rigour. Say so in one line and answer directly — a council on a
trivial question burns tokens and buries the real answer. **Exception:** with
`--caller afk` this gate is skipped (`references/afk-contract.md`).

**Capability check.** A council needs the Agent tool (or the runtime's
equivalent) to spawn sub-agents. If it is unavailable here — for example, the
council was invoked from inside a sub-agent — say so plainly and do not
simulate seats in your own context. With `--caller afk`, emit the `NONE | low`
trailer.

## Invocation

```
/council <question>
/council <question> --panel dmad --rounds 3
/council <question> --research
/council <question> --seats "advocate,skeptic,security,pragmatist"
/council <question> --lite
/council <question> --rounds 1 --quiet
```

| Flag | Default | Effect |
|------|---------|--------|
| `--panel <name>` | `classic` | Which seats debate. See **Panels** below. |
| `--rounds N` | **2** | 1 = openings only. 2 = openings + cross-examination. 3 = adds closings when round 2 was contested (Step 4). Max 3. |
| `--lite` | off | Advocate + Skeptic, one round, then the Judge: 3 spawns. Research only if `--research` forces it. Same report and trailer. For decisions that are trivially reversible (one command, no external state, nothing built on top). Overrides `--panel`, `--rounds` and `--seats`. |
| `--research` / `--no-research` | auto | Force or suppress the web-research phase (see **Research phase**). |
| `--seats "a,b,c"` | — | Custom seat list, overriding `--panel`. 2–6 seats. Names resolve against `references/roles.md` (see **Custom seats** below). |
| `--quiet` | off | Print the verdict block only. The log still records everything. |
| `--caller afk` | — | Called by the `afk` skill: no questions, gate skipped, trailer v1 on every path. Full contract: `references/afk-contract.md`. |

Anything not recognized as a flag is the question. If no question is present,
ask for one — never invent it (with `--caller afk`, emit `NONE | low` instead).

**Cost envelope.** A run costs (seats × rounds) + 1 Judge spawn, plus 1
Researcher when the research phase runs. Rough token cost, including each
spawn's harness overhead — estimates, not measurements:

| Run | Spawns | Rough tokens |
|---|---|---|
| `--lite` | 3 | ~30–45k |
| classic, 2 rounds, no research | 7 | ~70–100k |
| classic, 2 rounds, research | 8 | ~100–180k |
| dmad, 3 rounds, research | 17 | ~250–350k |

Deep research alone is ~30–100k. If the stakes do not justify the spend, do
not convene — answer directly and say why. State the expected spawn count in
the configuration line.

## Panels

Pick by the **shape of the question**, not by how important it is. If unsure,
`classic` is right more often than not — say which you picked and why in one
line before spawning.

| Panel | Seats | Use for |
|-------|-------|---------|
| **`classic`** *(default)* | Advocate, Skeptic, Pragmatist | Should we do X? Choosing between options. The general case. |
| **`dmad`** | Contrarian, First-Principles, Analogist, Outsider, Executor | Diverse-method deliberation for open or strategic questions where the framing itself may be wrong. Five *reasoning methods*, not five opinions. |
| **`review`** | Security Auditor, Correctness Hawk, Feasibility Analyst, Clarity Editor | Reviewing a concrete artifact — a diff, a plan, a design doc, a PR. Each seat owns a failure category. |
| **custom** | `--seats "..."` | Mix any cards from `references/roles.md`. A Judge is always added. |
| **lite** | `--lite`: Advocate, Skeptic | A small, reversible decision. One round, no cross-examination. |

Panel choice is a real fork: `classic` produces a **decision**, `dmad` produces
a **reframing**, `review` produces a **findings list**. Choosing `review` for a
"should we?" question yields four critiques and no answer.

### Custom seats

Seat names resolve case-insensitively against the cards in
`references/roles.md`, including these aliases: `security` → Security Auditor,
`correctness` → Correctness Hawk, `feasibility` → Feasibility Analyst,
`clarity` → Clarity Editor. For a name with no card, the orchestrator writes
one before spawning, in the roles.md format (a one-line job, rules, and the
shared output contract), names it in the configuration line, and includes the
card text in the log entry — an improvised card is part of the record, not a
silent invention.

The output contract follows the panel, not the card: in a `review` panel
every seat uses the findings contract; in any other panel every seat —
including an aliased review seat — uses the shared debater contract, arguing
from its card's categories as its lens.

Configuration line for a custom panel: `panel: custom (seats: <names>) ·
rounds: <n> · research: <...>`. Mark each improvised seat with `*` in the
line, and beside its card in the log.

An improvised card must assign a failure category or a stance to test —
never a conclusion to reach. If a card as drafted presupposes the answer,
rewrite it before spawning and note the rewrite in the log.

More seats is not better. Five seats on a question with two real options mostly
produces restatement. Prefer `classic` and spend the tokens on `--rounds 3`.

When the question is research, drafting, or grading rather than a decision or
a review, design a panel: `references/panel-design.md`.

## Research phase

Debaters reason from what they were given. On questions that turn on **external,
checkable facts**, that is a liability: a confident council built on stale
recollection is worse than no council, because the debate launders the error
into a verdict. The research phase fixes the facts first.

**Auto-run** when the question depends on any of: the current state of a
library, tool, service, or standard; pricing, quotas, limits, or SLAs;
benchmarks or capacity numbers; security advisories, CVEs, breaking changes,
deprecations; anything a vendor or project announced, and roughly when; a
checkable, load-bearing claim in the user's own framing.

**Skip** when the question is purely internal (this codebase, this team, this
data), purely a value judgment, or when the brief already carries the facts.
Say `research: skipped — <reason>` in one line rather than silently omitting it.
`--research` / `--no-research` override the heuristics; `--lite` skips unless
`--research` is given.

**How it runs.** Spawn **one Researcher** before the debaters, serially, with
the sharpened question and the Researcher card from `references/roles.md`. Give
it a real budget: several framings, primary sources (release notes,
changelogs, advisories, official docs, the repo), primary over summary. It is
the only seat that uses tools.

It returns an **evidence pack** with numbered findings:

```
FINDINGS
- E1: <claim> — <source URL> — <YYYY-MM> — direct | inferred
CONTESTED: <where sources disagree, with both sides>
COULD NOT ESTABLISH: <what was searched for and not found>
STALENESS: <how time-sensitive these facts are>
```

The Researcher must separate fact from inference, report what it could not
find ("no CVEs since 2024" and "I couldn't find CVE data" point opposite ways),
and date everything.

**How the evidence is used.** The pack is appended to the brief and given to
every debater, so they argue over the same facts. The **ground rules** in
`references/roles.md` go on every debater and Judge card, pack or no pack:
no tools, no recollection of external facts, every factual premise tagged
`[E#]`, `[brief]` or `[assumption]`, and a missing fact becomes a `NEED:` line.
The Judge lists untagged factual claims as inadmissible.

## Protocol

### Step 0 — Frame the question

Restate it in one sentence, as a **decision between options** rather than an
open prompt. "Should we move sessions from JWT to server-side?" beats "thoughts
on auth?". If the prompt was vague, sharpen it and show the sharpened version
before spawning — a bad frame wastes every seat. (With `--caller afk`, the
brief arrives built; use it as-is.)

Assemble a **brief** (max ~400 words, plus the review allowance below):

- the sharpened question,
- the candidate options, **given neutral IDs (A, B, C, …) in shuffled order** —
  not the order the user listed them or the order you prefer them. Record the
  ID mapping in the log. If the brief names an incumbent or a proposal, say so
  as a fact ("A is the current system"), not as a preference,
- hard constraints that are facts, not opinions (deadline, budget, stack,
  compliance, team size),
- excerpts the debaters need — inlined, since seats do not read files,
- the evidence pack, if the research phase ran.

**Review panel artifact allowance.** A `review` brief also carries the
artifact itself, inlined verbatim — the diff, or excerpts with `file:line`
headers — up to about 1,500 lines. For a larger artifact, review the riskiest
hunks and list what was excluded in the brief and the log, or split it into
several reviews.

The brief is the *only* context the debaters get. They must not inherit your
session's momentum toward a preferred answer. If you have a lean, record it in
the log as **Orchestrator prior** — never in the brief, never to the Judge.

State the configuration in one line before spawning:
`panel: classic · rounds: 2 · research: ran (7 findings) · spawns: 8`.

### Run files

Each run gets a directory `council_run_<YYYYMMDD-HHMMSS>_<slug>/` in the
working directory. Write each round's seat outputs to `round1.md`,
`round2.md`, `round3.md` there as they arrive. In later rounds, give each seat
the transcript file's **path** (the ground rules allow reading exactly that
file) instead of re-pasting every output into every prompt. If sub-agents here
cannot read files, inline the transcript verbatim instead. The Judge always
gets the transcripts inlined, relabelled by seat number (Step 5).

### Step 1 — Research (if applicable)

Run the Researcher, append the evidence pack to the brief. If it returns
nothing usable, say so and continue — but tell the Judge, because a research
phase that found nothing is a confidence input.

### Step 2 — Round 1, openings (parallel, clean contexts)

Launch every seat in **one message with N tool calls** so they run
concurrently. Each gets the brief plus its own role card plus the ground rules,
and **nothing else** — no transcript, no other seat's output, no hint about
which option you like.

Each returns the shared output contract (`references/roles.md`): POSITION
(starting with an option ID), tagged REASONING, a mandatory STRONGEST COUNTER
TO MY OWN VIEW, WOULD CHANGE MY MIND, NEED, CONFIDENCE. Review seats return the
findings contract instead.

The mandatory self-counter is an anti-sycophancy device. A seat that cannot
name a weakness in its own position has not thought hard enough; a hollow
self-counter is reported and that seat is discounted.

With `--lite`, or `--rounds 1`, go straight to Step 5.

### Step 3 — Round 2, cross-examination (default)

**If round 1 was unanimous** — every seat backed the same option — **and no
seat wrote a NEED**, run the **steelman** variant instead: one fresh seat
argues the strongest rejected option (`references/roles.md`, *Round 2 variant
— steelman*). Say `round 2: steelman (unanimous round 1)` in the report. This
does not apply to `review` panels.

Otherwise re-spawn every seat in parallel with the round-2 addendum. Each
receives the brief **plus the round-1 output of every seat, including its
own — always**: a re-spawned seat is a fresh context and cannot say what moved
it if it cannot see its own words. Each must:

- quote at least one **specific** claim from another seat and rebut or concede it,
- update its POSITION if moved, quoting what moved it,
- keep the same output format.

**Concession is a signal, not a failure.** Record concessions with what moved
them; they are the highest-value output of the round. If round 2 produces no
movement and no new argument on any side, say "round 2 added nothing" rather
than padding.

### Step 4 — Round 3, closings (only with `--rounds 3`)

Decide mechanically, not by feel: run round 3 if, after round 2, **any seat
changed its POSITION** or **the seats still back two or more different
options** (for `review`, any finding is disputed or `[revised]`). Otherwise
skip it and say `round 3: skipped — converged`. Closings use the round-3
addendum, which keeps the NEED line and has a review-seat format.

### Step 5 — The Judge

Spawn the Judge **after** the debaters finish, with the brief (including the
evidence pack), all rounds, the ground rules, and the Judge card. Present the
seats as **Seat 1, Seat 2, …** in shuffled order, with role names and
self-rated CONFIDENCE lines removed; keep the number mapping in the log. The
Judge does not see your session or your prior.

The Judge card (`references/roles.md`) is the single statement of how it
rules. In short, it must:

1. Locate the real disagreement, and classify each as factual (name the check)
   or value (surface it).
2. Enforce evidence: weigh `[E#]`/`[brief]` claims above assertion, and list
   untagged or mis-tagged factual claims as inadmissible.
3. Merge duplicate NEEDs and mark each load-bearing or minor.
4. Rule: one option ID, or `NONE`. For `review`, a disposition token —
   `SHIP`, `SHIP_WITH_FIXES` or `DO_NOT_SHIP` — under the disposition rule in
   the Judge card, with every mitigation on its `MITIGATIONS:` line.
5. Assign confidence from the rubric below — no other basis.
6. Give one recommended action and what would change the verdict.

**Confidence rubric.** Check the rows **in this order** and stop at the first
match: **low**, then **high**, otherwise **medium**. The Judge quotes the row.

| Level | Criteria |
|-------|----------|
| **low** | Any of: >2 load-bearing open `NEED:` lines (after merging duplicates); research could not establish a load-bearing fact; a failure mode could not be bounded; the seats argued past each other; or the decisive disagreement is a **value** tradeoff the brief does not settle (→ `NEED: user preference on <the tradeoff>`). **Low must name the specific missing information.** |
| **high** | All of: no load-bearing open `NEED:` lines; the brief's constraints suffice to decide; every failure mode raised has a named mitigation; and **either** the disagreement was factual and resolved by cited evidence, **or** the seats converged **and each concession quotes the specific argument or evidence that moved it**. Convergence without a cited reason caps at medium — every seat is the same model. |
| **medium** | Everything else: genuine disagreement but one option is better on the stated constraints; the decision hinges on a fact that is cheap to check; or 1–2 load-bearing open `NEED:` lines. |

A `--lite` run has no cross-examination, so it reaches high only on the
evidence path. A missing or failed research phase on a question that needed it
caps confidence at medium.

Never inflate confidence to sound helpful. A `low` verdict that names the
missing fact is more useful than a `high` verdict that is wrong.

### Step 6 — Report

Map seat numbers back to seat names.

```
## Council verdict — <sharpened question>
`panel: <name> · rounds: <n> · research: <ran (n findings) | skipped — reason> · spawns: <n>`

**<Seat>** (<conf>): <2-3 sentences>
   … one line per seat …

**Round 2:** <who conceded what, and what moved them | steelman result | "none" | "not run">
**Open questions:** <load-bearing NEEDs, or "none">

### Verdict — confidence: HIGH | MEDIUM | LOW
<ID> — <2-4 sentences: the ruling and what decided it>

**Recommended action:** <one concrete next step>
**Would change this verdict:** <what fact or event would flip it>
**Evidence:** <key sources with dates, if research ran>
**Inadmissible:** <claims the Judge excluded, if any>
```

With `--quiet`, print only from `### Verdict` down. With `--caller afk`, end
with the trailer (`references/afk-contract.md`).

For a `review` panel, the per-seat lines carry finding counts by severity
instead of positions, and the `### Verdict` block carries the disposition with
the blocking findings named and every mitigation the Judge recorded, with its
basis.

### Step 7 — Log

Write the run's log to `council_log_<YYYYMMDD-HHMMSS>_<slug>.md` in the working
directory — one file per run, so concurrent councils never interleave — using
`references/log-template.md`. Log **before** acting on the verdict: if the
action goes wrong, the log is the record of what was known at decision time.

## Honest limitations

State this in the verdict block whenever confidence is high, and any time the
council is being treated as an independent audit:

> All seats and the Judge are the same underlying model. Their disagreement is
> stylistic and structural, not architectural — correlated blind spots survive
> the debate. A council raises the floor on rigour; it is not a substitute for
> a domain expert or a real second implementation.

Also worth naming when they apply:

- The council can only reason over the brief and the evidence pack. A missing
  constraint produces a confident, wrong verdict — the main failure mode.
- The research phase reduces this but does not eliminate it: search finds what
  is written and indexed, and recency is not reliability.
- Seats cannot run code. If a disagreement is factual and **locally**
  checkable, stop and check it rather than convening again.
- Seats are told not to use tools, but that is an instruction, not a sandbox.
- Re-running the same question is not an independent sample; cross-run
  agreement is weak evidence.
- More rounds ≠ more truth. Rounds surface disagreement; they do not resolve a
  missing fact.

## Error handling

With `--caller afk`, **every** case below also ends with the trailer, as
specified in `references/afk-contract.md`.

- **Sub-agents cannot be spawned** — say so; do not simulate seats. afk: `NONE | low`.
- **A seat fails or returns nothing** — proceed with the rest, and name the
  empty seat in the verdict block and the log. Never silently substitute your
  own reasoning for a missing agent.
- **All seats fail** — do not fabricate a council. Answer directly, labelled
  `UNCOUNCILED — single-model opinion, no debate ran`. afk: `NONE | low`.
- **The Judge fails** (the spawn errors, returns nothing, or returns no VERDICT
  or no CONFIDENCE line) — print the seat summaries and stop at
  `### Verdict — confidence: LOW (judge unavailable)`. A missing Judge is not
  licence to rule from your own context, which is exactly the bias the Judge's
  clean context exists to avoid. The log records `JUDGE FAILURE` and whatever
  the Judge returned (or "no output"). afk: `NONE | low`.
- **The Researcher fails or has no web access** — continue without it, mark the
  verdict `research: unavailable`, and cap confidence at **medium** if the
  question was one the heuristics said needed research. Do not let debaters
  backfill from recollection.
- **The log cannot be written** — print the entry to chat verbatim, prefixed
  `⚠ council log not written to disk:`, so the record survives the transcript.
  afk: `COUNCIL_LOG: none`.

## References

- `references/roles.md` — ground rules, every seat's card, the Researcher, the
  Judge (the single statement of the review disposition rule), and the round
  addenda, including the steelman variant.
- `references/afk-contract.md` — `--caller afk` behaviour and the trailer v1
  contract.
- `references/log-template.md` — log file naming and the entry template.
- `references/panel-design.md` — designing a panel for research, drafting, or
  grading, with example rosters.
- `references/examples.md` — worked councils: a full classic run, a round-2
  exchange, a lite run, and an afk-caller run with its trailer.
