# Worked examples

A full council, from a vague prompt to a logged verdict, followed by three
shorter runs: a round-2 exchange, a `--lite` run, and an afk-caller run with
its trailer. Use them to calibrate brief length, summary length, and how blunt
the verdict should be.

# Example 1 — classic, one round

> Run as `panel: classic · rounds: 1 · research: skipped` — the question turned
> entirely on internal facts (this team, this cluster, these incidents), so the
> research heuristics correctly declined to run. The `--rounds 2` default was
> suppressed here to keep the example readable; §"What round 2 would have
> added" at the end shows what was lost by doing so, and why 2 is the default.

---

## The prompt

> "should we switch our background jobs off celery"

## Step 0 — Sharpen and brief

Vague prompt in, decision out. Shown to the user before spawning:

> **Sharpened:** Should we migrate the existing Celery background-job workers
> to (A) stay on Celery, (B) move to Postgres-backed queue via `pgmq`, or
> (C) move to a managed queue (SQS + a thin worker)?

The brief handed to the debaters — and nothing else:

```
QUESTION: Should we migrate background jobs off Celery?

OPTIONS
A. Stay on Celery + Redis.
B. Move to pgmq (queue inside the existing Postgres).
C. Move to SQS with a thin worker process.

CONSTRAINTS (facts, not preferences)
- 4 backend engineers; none has run SQS in production.
- ~40 job types, ~2M jobs/day, p99 latency requirement is 30s (loose).
- Redis is a separate managed instance costing ~$400/mo; Postgres already
  runs at ~20% CPU headroom.
- Two production incidents in 6 months traced to lost Celery tasks on
  worker restart.
- No hard deadline. Team wants "less operational surface".
- Compliance: jobs may carry PII; data must stay in our VPC.
```

Note what is *not* in the brief: any hint that the session already leaned
toward pgmq. That lean goes in the log as **Orchestrator prior** and nowhere
else. (The IDs here happen to read in a natural order; in a real run they are
shuffled, and the mapping is logged.)

## Step 1 — Research: skipped

The question turned entirely on internal facts, so the research heuristics
declined to run (see the note at the top). No evidence pack; the debaters
argue from the brief alone, and the ground rules still apply: every factual
premise is tagged `[brief]` or `[assumption]`.

## Step 2 — Openings (parallel, clean contexts)

**Advocate** returned:

```
POSITION: B — move to pgmq; the lost-task incidents are a durability
problem and Postgres already gives us the transaction they need.
REASONING:
- The two incidents share a mechanism: Celery acks tasks before the work
  commits, so a restart drops in-flight work [brief + assumption: the ack
  timing is inferred, not stated]. pgmq lets the enqueue and the business
  write share one transaction — the failure mode stops existing [assumption].
- Removes Redis entirely: one less managed service, one less thing to page
  on [brief].
- PII stays in Postgres, inside the VPC — compliance is unchanged, not merely
  satisfiable [brief].
- 20% CPU headroom covers 2M jobs/day [brief]; pgmq's cost is a row insert
  and a SKIP LOCKED read, not a new engine [assumption].
STRONGEST COUNTER TO MY OWN VIEW: 40 job types means 40 migrations, and a
half-migrated system runs two queues at once — the riskiest state of all.
WOULD CHANGE MY MIND: evidence that per-type migration is impractical (shared
task code across types), which would force an all-at-once cutover.
NEED: none
CONFIDENCE: medium
```

**Skeptic** returned:

```
POSITION: NONE — the durability argument for B is sound but the migration is
being costed as if it were free; A's cheap fix is untried and C is unstaffed.
REASONING:
- Load-bearing assumption of B: "20% CPU headroom" [brief] is measured
  without the queue.
  Trigger: pgmq polling at high frequency across 40 job types adds constant
  read load; if headroom drops below ~10%, the queue and the primary database
  fail together — a shared-fate risk Celery+Redis does not have.
- Load-bearing assumption of A's rejection: the incidents are attributed to
  Celery, but ack-before-commit is a CONFIGURATION choice. `acks_late=True`
  plus idempotent tasks fixes it without a migration [assumption]. This is
  unproven, not wrong — nobody said they tried.
- Load-bearing assumption of C: that the team can run SQS; nobody has
  [brief], and PII-in-VPC adds endpoint work [brief].
- Trigger for a worse outcome: a long-running job holds a Postgres connection
  from a bounded pool; at 40 job types the pool becomes the new bottleneck.
- Retention: 2M jobs/day of queue rows means vacuum pressure. Nobody costed it.
STRONGEST COUNTER TO MY OWN VIEW: if the team genuinely cannot operate Redis
well — and two incidents suggest that — then "fix the config" keeps them on a
system they have already proven they mismanage.
WOULD CHANGE MY MIND: a staging run of pgmq at 2M jobs/day showing Postgres
CPU staying above 15% headroom.
NEED: the current `acks_late` setting in the Celery config — nobody has
established whether it is already on.
CONFIDENCE: high
```

**Pragmatist** returned:

```
POSITION: B — cheapest viable: a strangler, not a migration. Move the 3 job
types involved in the incidents first; leave the other 37 on Celery
indefinitely.
REASONING:
- 40 job types [brief] is weeks-to-months of calendar time and a long
  dual-queue window [assumption]. That window is where outages live. Nobody has budgeted for it.
- Option C is out on staffing alone: zero SQS experience across 4 engineers
  [brief], and PII-in-VPC [brief] means VPC endpoints and a compliance
  review — that is a quarter, not a sprint [assumption].
- The incident-causing jobs are a small, identifiable set. Fixing those buys
  most of the value in days, not weeks.
- Killing Redis saves $400/mo [brief]. That is not a reason to do anything; it is a
  rounding error against four engineers' time.
STRONGEST COUNTER TO MY OWN VIEW: running two queue systems permanently is a
real ongoing tax, and "temporary" dual-stacks have a way of becoming the
architecture.
WOULD CHANGE MY MIND: a hard deadline appearing — a strangler needs calendar
room a deadline would remove.
NEED: none
CONFIDENCE: high
```

## Step 3 — Round 2, cross-examination: not run

This example ran `--rounds 1` to stay readable, so there was no
cross-examination and no round-2 movement to record. §"What round 2 would
have added" at the end works through what that cost.

## Step 4 — Round 3, closings: not run

Closings exist only under `--rounds 3`.

## Step 5 — Judge

The Judge saw the seats as Seat 1 (Skeptic), Seat 2 (Pragmatist), Seat 3
(Advocate) — numbers only, without the CONFIDENCE lines.

```
REAL DISAGREEMENT: Not whether pgmq is durable — all three accept that — but
whether the durability win requires migrating 40 job types or 3.

FACTUAL vs VALUE: Two factual, one value. FACTUAL: does `acks_late=True` fix
the lost-task incidents (check: read the incident postmortems and the current
Celery config)? FACTUAL: does Postgres hold headroom under queue load (check:
staging run at production volume). VALUE: tolerance for permanently running
two queue systems versus tolerance for a long migration window.

EVIDENCE WEIGHT: no evidence pack — research skipped; all claims rest on the
brief's stated facts or are tagged as assumptions.

INADMISSIBLE: none — every factual premise was tagged. Note that Seat 3's
"acks before the work commits" and Seat 1's "acks_late fixes it" are both
[assumption]; neither is established.

OPEN NEEDS: the current `acks_late` setting (Seat 1) — load-bearing;
resolvable by reading the config, named in the verdict as the first check.

VERDICT: B — Move the 3 incident-implicated job types to pgmq; do not migrate the
other 37 on this evidence. The Pragmatist's strangler and the Advocate's
mechanism agree — the transactional enqueue is what fixes the incidents, and
it fixes them for 3 jobs as well as for 40. The Skeptic's headroom objection
is real but a 3-job pilot bounds it: it measures the CPU cost at small scale
before anything is committed. The Skeptic's `acks_late` point should be
checked FIRST — if it is untried, the cheap fix has not been ruled out and
even the 3-job migration may be unnecessary.

MITIGATIONS: none (not a review panel)

CONFIDENCE: MEDIUM — LOW did not match (one load-bearing NEED, no value
deadlock); HIGH did not match (an open NEED). "The decision hinges on a fact
that is cheap to check." Both open facts are cheap: one config read, one
staging run.

RECOMMENDED ACTION: Read the two incident postmortems and the current Celery
`acks_late` setting today. If acks are early and untried, fix the config and
re-evaluate in 30 days before writing any pgmq code.

WOULD CHANGE THIS VERDICT: `acks_late=True` already set and incidents still
occurring (→ migrate the 3 jobs immediately, confidence rises). Or a staging
run showing Postgres headroom below 10% under queue load (→ pgmq is off the
table entirely, revisit C despite the staffing cost).

HOLLOW SELF-COUNTERS: none — all three seats named real weaknesses.
```

## Step 6 — Report

The report to the user is the Step 6 verdict block assembled from the Judge's
output above:

```markdown
## Council verdict — Migrate background jobs off Celery to pgmq, SQS, or stay?
`panel: classic · rounds: 1 · research: skipped — internal facts · spawns: 4`

**Advocate** (medium): Option B — pgmq inside the existing Postgres;
transactional enqueue ends the lost-task incident class, and retiring Redis
is a bonus.
**Skeptic** (high): NONE of the three options yet — Postgres headroom is
unvalidated and `acks_late=True` was never tried; the migration is being
costed as if it were free.
**Pragmatist** (high): Option B as a strangler — move the 3 incident jobs,
leave the other 37 on Celery; Option C is out on staffing and compliance.

**Round 2:** not run
**Open questions:** the current `acks_late` setting in the Celery config (Skeptic)

### Verdict — confidence: MEDIUM
B — Move the 3 incident-implicated job types to pgmq; do not migrate the other
37 on this evidence. Check `acks_late` first — if it is untried, the cheap
fix has not been ruled out and even the 3-job migration may be unnecessary.

**Recommended action:** Read the two incident postmortems and the current
Celery `acks_late` setting today; if untried, fix the config and re-evaluate
in 30 days.
**Would change this verdict:** `acks_late` already on and incidents persist →
migrate the 3 jobs now. Staging headroom below 10% → pgmq is off the table.
```

## Step 7 — Log entry

Written to `council_log_20261130-143200_celery-migration.md`:

```markdown
# Council log — Migrate background jobs off Celery to pgmq, SQS, or stay?
- **Run:** 2026-11-30 14:32 UTC · log council_log_20261130-143200_celery-migration.md · transcripts council_run_20261130-143200_celery-migration/
- **Config:** panel classic · rounds 1 · research skipped — internal facts · lite no
- **Invoked by:** user
- **Option IDs:** A → stay on Celery · B → pgmq · C → SQS
- **Orchestrator prior:** leaned B before spawning (not shown to seats or Judge)
- **Brief:** 3 options; 4 engineers, no SQS experience; 2M jobs/day, p99 30s;
  2 lost-task incidents in 6mo; PII must stay in VPC; Postgres at 20% CPU
  headroom; no deadline.
- **Evidence:** none — research skipped (question turned on internal facts).
- **Judge seat numbers:** 1 → Skeptic · 2 → Pragmatist · 3 → Advocate
- **Advocate:** B (pgmq) (medium) — transactional enqueue removes the
  lost-task mechanism; drops Redis; PII stays in VPC.
- **Skeptic:** NONE (high) — headroom unvalidated; shared-fate risk;
  `acks_late=True` never tried; vacuum pressure uncosted.
- **Pragmatist:** B as a strangler, 3 jobs not 40 (high) — 40-type migration
  is a months-long dual-queue window; C blocked on staffing + compliance.
- **Round 2:** not run (`--rounds 1`)
- **Round 3:** not requested
- **Inadmissible claims:** none
- **Open questions (NEED):** current `acks_late` setting in the Celery config
  (load-bearing).
- **Verdict:** B — migrate the 3 incident-implicated jobs only; check
  `acks_late` first — confidence **MEDIUM**
- **Recommended action:** Read the 2 postmortems + current `acks_late` config
  today; if untried, fix config and re-evaluate in 30 days.
- **Would change this verdict:** `acks_late` already on and incidents persist
  → migrate now. Staging headroom <10% → pgmq off the table.
```

---

## What round 2 would have added

Round 1 left one exchange unresolved, and it is the kind cross-examination is
for. The Skeptic asserted that `acks_late=True` would fix the incidents without
any migration. Nobody answered it — the Advocate never saw the claim, and the
Pragmatist built a plan on top of a premise the Skeptic had just questioned.

In round 2 the Advocate receives that claim verbatim and has to either rebut it
("`acks_late` re-delivers on restart but does not make the enqueue atomic with
the business write, so the double-write window stays open") or concede it. Both
outcomes are worth more than the Judge inferring the answer:

- A **rebuttal** would have promoted the verdict from MEDIUM toward HIGH, since
  the cheap-alternative question — the thing that made it MEDIUM — would be
  settled inside the debate rather than deferred to a config read.
- A **concession** would have flipped the recommended action entirely: not "fix
  3 jobs", but "fix one config line and re-evaluate".

That is why `--rounds 2` is the default. Round 1 collects positions; round 2 is
where a claim actually gets tested. Drop to `--rounds 1` only when a queue is
waiting on the answer.

Note also what round 2 would **not** have done: neither seat could have
established whether `acks_late` is currently set. That is a NEED, and it stays a
NEED however many rounds run. Rounds surface disagreement; they do not
manufacture missing facts.

## What this example is calibrated to show

- The **brief carries the constraints**, and the verdict is only as good as
  they are. Had "Postgres at 20% headroom" been omitted, the Skeptic's best
  objection would not exist.
- The Judge **narrowed** the disagreement (40 jobs vs 3) rather than splitting
  the difference between three positions.
- Confidence is `MEDIUM` because two cheap checks are outstanding — not
  because the Judge wanted to hedge.
- The recommended action is a **thing to read**, not a thing to build. That is
  frequently the right answer and the council should not be embarrassed by it.

---

# Example 2 — the round-2 exchange Example 1 skipped

Same brief, `--rounds 2`. Each seat receives the path
`council_run_<id>/round1.md` and reads every opening, including its own. The
Advocate's round-2 output, abridged:

```
POSITION: B — unchanged, but narrowed to the 3 incident job types.
REASONING:
- Rebutting the Skeptic's "`acks_late=True` plus idempotent tasks fixes it
  without a migration": `acks_late` re-delivers on restart, but it does not
  make the enqueue atomic with the business write [assumption], so the
  double-write window the incidents exposed stays open.
- Conceding the Pragmatist's "40 job types is weeks-to-months of calendar
  time and a long dual-queue window": that moved me from "migrate" to
  "migrate the 3", because the dual-queue window is the riskiest state [brief:
  40 job types].
STRONGEST COUNTER TO MY OWN VIEW: my rebuttal of `acks_late` is itself an
assumption; nobody has read the incident postmortems.
WOULD CHANGE MY MIND: a postmortem showing the lost tasks were re-delivery
failures, not double-writes.
NEED: what the two incident postmortems say the lost tasks were.
CONFIDENCE: medium
```

What the Judge can do with this that it could not with round 1:

- The Advocate's concession **quotes what moved it**, so it counts toward
  convergence. A bare "fair point" would not.
- The `acks_late` question is now a clean factual disagreement with a named
  check (the postmortems). It stays a NEED however many rounds run — rounds
  surface disagreement, they do not manufacture missing facts — so confidence
  stays MEDIUM until someone reads the postmortems.

Round 3 under `--rounds 3`: the Advocate changed position (narrowed), so the
mechanical rule says run closings.

---

# Example 3 — `--lite`

`/council "Default the export format to CSV or JSON?" --lite` — a setting the
user can change in one click, no external state. Configuration line:
`panel: lite · rounds: 1 · research: skipped — internal preference · spawns: 3`.

```
## Council verdict — Default export format: A (JSON) or B (CSV)?
`panel: lite · rounds: 1 · research: skipped — internal preference · spawns: 3`

**Advocate** (medium): B — the brief says the main consumers are spreadsheet
users [brief]; CSV opens without a converter.
**Skeptic** (medium): B survives best — A's load-bearing assumption is that
consumers parse JSON, which the brief does not establish; B's is that the data
is flat, which the brief does establish [brief].

**Round 2:** not run (lite)
**Open questions:** none

### Verdict — confidence: MEDIUM
B — CSV as the default; JSON stays one click away. Both seats rest on the
brief's statement about consumers. A lite run has no cross-examination, so the
convergence cannot count toward HIGH.

**Recommended action:** Set the default to CSV and note it in the changelog.
**Would change this verdict:** a consumer survey showing most exports feed
scripts, not spreadsheets.
```

---

# Example 4 — called by afk (`--caller afk`)

afk routed a decision with a pre-built brief and option IDs `A` and `B`. The
reply is `--quiet`, so it starts at the verdict, and ends with the trailer:

```
### Verdict — confidence: LOW
NONE — The choice between A (pin the dependency) and B (upgrade and patch the
two call sites) turns on whether the upgrade's breaking change touches the
billing path, which the brief does not establish and research could not find.

**Recommended action:** none until the billing call sites are checked.
**Would change this verdict:** confirmation that billing does not call the
changed API → B at medium.

COUNCIL_VERDICT: NONE | CONFIDENCE: low
COUNCIL_NEEDS: whether billing calls the changed serialize() API, the upgrade's migration notes for 4.x
COUNCIL_TRAILER: v1
COUNCIL_NEED: whether billing calls the changed serialize() API
COUNCIL_NEED: the upgrade's migration notes for 4.x
COUNCIL_ACTION: none
COUNCIL_LOG: council_log_20261130-021500_pin-or-upgrade.md
```

afk reads `low`, blocks the item, and puts the two `COUNCIL_NEED` lines in the
return briefing. A `NONE` here is a ruling that no option can be chosen on this
record; afk handles it exactly like a Judge failure, because both are `low`.
