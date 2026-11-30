# council-skill

A Cowork / Claude Code skill that convenes a **council of sub-agents** to debate
a hard question and return a verdict with an explicit confidence level.

Debaters open **in parallel with clean contexts** — each sees only the question
brief and its own role card, never your session's momentum toward a preferred
answer — then **cross-examine each other**. A Judge reads the whole transcript
(and nothing else) and rules.

## Panels

Pick by the *shape* of the question. The choice is a real fork: `classic`
produces a **decision**, `dmad` produces a **reframing**, `review` produces a
**findings list**.

| Panel | Seats | Use for |
|---|---|---|
| **`classic`** *(default)* | Advocate, Skeptic, Pragmatist | "Should we do X?" — choosing between options |
| **`dmad`** | Contrarian, First-Principles, Analogist, Outsider, Executor | Open or strategic questions where the *framing* may be wrong. Five reasoning **methods**, not five opinions |
| **`review`** | Security Auditor, Correctness Hawk, Feasibility Analyst, Clarity Editor | Reviewing a concrete artifact — a diff, a plan, a PR |
| custom | `--seats "a,b,c"` | Any mix of cards. A Judge is always added |
| lite | `--lite` | Advocate + Skeptic, one round, then the Judge — 3 spawns, for small reversible decisions |

More seats is not better. Five seats on a two-option question mostly produces
restatement — prefer `classic` and spend the tokens on `--rounds 3`.

## Usage

```
/council <question>                              # classic, 2 rounds, auto-research
/council <question> --panel dmad --rounds 3
/council <question> --research
/council <question> --seats "advocate,skeptic,security,pragmatist"
/council <question> --lite
/council <question> --rounds 1 --quiet
```

| Flag | Default | Effect |
|---|---|---|
| `--panel <name>` | `classic` | Which seats debate |
| `--rounds N` | **2** | 1 = openings · 2 = + cross-examination · 3 = + closings |
| `--research` / `--no-research` | auto | Force or suppress the web-research phase |
| `--seats "a,b,c"` | — | Custom seat list (2–6) |
| `--lite` | off | 3-spawn mode: Advocate + Skeptic, one round, Judge |
| `--quiet` | off | Verdict block only |
| `--caller afk` | — | Set by the afk skill: no questions, trailer v1 on every path |

**Two rounds by default**, because round 1 only collects positions — round 2 is
where a claim actually gets tested. A seat must quote a specific claim from
another seat and either rebut or **concede** it; concessions are recorded as
first-class output. Drop to `--rounds 1` only when something is waiting.

## Research phase

Debaters reason from what they're given, which on fact-dependent questions is a
liability: a confident council built on stale recollection is *worse* than no
council, because the debate launders the error into a verdict.

So a **Researcher** runs first — deep web search, several framings, following
into primary sources (release notes, advisories, official docs, the repo
itself) — and returns a cited evidence pack that every seat then argues over.
It must separate **fact from inference**, **date everything**, and **report what
it could not find** (absence of evidence is a finding: "no CVEs since 2024" and
"I couldn't find CVE data" point opposite ways).

Auto-runs when the question turns on library/tool status, pricing, benchmarks,
advisories, deprecations, or any checkable load-bearing claim. Skipped for
purely internal or purely value questions — and it says which, rather than
silently omitting it.

Findings are numbered `E1…En`. Then the ground rules apply to every seat,
whether or not research ran: **no tools, no recollection of external facts**,
every factual premise tagged `[E#]`, `[brief]` or `[assumption]`, and a debater
needing an absent fact writes `NEED: <fact>` rather than inventing one. The
Judge lists untagged factual claims as inadmissible. The Judge collects every `NEED:` line — they drive the confidence
level and become the "would change this verdict" list.

## Output

```
## Council verdict — <question>
`panel: classic · rounds: 2 · research: ran (7 findings) · spawns: 8`

**Advocate** (medium): ...
**Skeptic** (high): ...
**Pragmatist** (high): ...
**Round 2:** Skeptic conceded the pool concern is bounded at current volume, quoting the Pragmatist's load figure
**Open questions:** actual p99 job duration under load

### Verdict — confidence: MEDIUM
B — ...

**Recommended action:** ...
**Would change this verdict:** ...
**Evidence:** ...
```

Every council writes its own log, `council_log_<YYYYMMDD-HHMMSS>_<slug>.md`,
**before** the verdict is acted on — one file per run, so concurrent councils
never interleave. See
[`council/references/examples.md`](council/references/examples.md) for a full
worked council, brief to logged verdict.

## Called from the `afk` skill

[`afk-skill`](https://github.com/pdrakeweb/afk-skill) delegates decisions here
while the user is away, invoking council with `--caller afk`. In that mode the
council runs `--quiet`, never asks a clarifying question (nobody is there to
answer, and asking is how an AFK session stalls), skips the "do not convene"
gate, and **always** ends with the trailer v1 lines — including when the Judge
or every seat fails:

```
COUNCIL_VERDICT: B | CONFIDENCE: medium
COUNCIL_NEEDS: current acks_late setting
COUNCIL_TRAILER: v1
COUNCIL_NEED: current acks_late setting
COUNCIL_ACTION: Read the Celery acks_late setting before writing any pgmq code
COUNCIL_LOG: council_log_20261130-143200_celery-migration.md
```

The first two lines are unchanged from earlier versions. The `COUNCIL_NEED`
lines become the "questions the council couldn't answer" section of your
return briefing. A `low` verdict — and `NONE` is always `low` — tells `afk` to
block and escalate rather than act. afk uses `--lite` for trivially reversible
decisions. The full contract is
[`council/references/afk-contract.md`](council/references/afk-contract.md).

The skills are independent — `council` works standalone, and `afk` degrades
gracefully to a flagged best-effort decision if `council` is not installed.

## Install

**As a Claude Code plugin (one command):**

```
/plugin marketplace add pdrakeweb/council-skill
/plugin install council@pdrakeweb-council
```

**As a Claude Desktop / claude.ai skill:** build the package and upload it via
**Settings → Capabilities → Skills → Upload a skill**:

```bash
./build.sh --zip          # Windows: .\build.ps1 -Zip
```

The plugin manifest lives in `.claude-plugin/marketplace.json` and points at `./council`, so the
skill stays where the build scripts expect it — `build.sh`/`build.ps1` auto-discover the single
`SKILL.md`-bearing directory one level down, and moving it under `skills/` would break them.

## Releasing

Tag it; CI does the rest.

```bash
git tag v0.2.0 && git push origin v0.2.0
```

The `release` workflow builds the package — which is also the validation, since `build.sh` refuses
to package on a naming, description or version-stamp problem — **refuses to publish if the tag
disagrees with the version stamps** (on manual runs too, which build the
requested tag rather than the default branch), refuses to overwrite an existing
release, and attaches `council.skill` and `council.zip` to a GitHub
Release. It can also be run manually from the Actions tab.

## Build and deploy

```powershell
.\build.ps1              # → council.skill
.\build.ps1 -Zip         # → council.skill + council.zip
.\deploy.ps1             # INSTALL into Claude Desktop on this machine
.\publish.ps1            # build, then copy to <Dropbox>\Skills
.\deploy.ps1  -DryRun    # either script; show what would happen, write nothing
.\publish.ps1 -DryRun
```

The two verbs are different targets and it matters which you want:

| Script | Target | Use when |
|---|---|---|
| `deploy.ps1` | Claude Desktop's local skills-plugin dir on **this machine** | You want to *use* the skill here |
| `publish.ps1` | `<Dropbox>\Skills` | You want the package available on your other machines, or to upload it |

```bash
./build.sh               # same, on macOS / Linux / Git Bash
./build.sh --zip
```

`build.sh` and `build.ps1` run the same validations and produce the same
archive layout — the skill folder as the single top-level entry, with the
same file contents — so it doesn't matter which one runs. The archive bytes
themselves can differ with the zip tool used. Both validate
before packaging and refuse to build on: a folder name that doesn't match the
frontmatter `name:`, a name breaking Anthropic's rules, an empty or >1024-char
description, or the two version stamps disagreeing.

Both scripts run the build first, so a failed validation aborts them and a
package that doesn't validate never reaches Claude Desktop or the shared folder.

`deploy.ps1` is the **skeleton's** installer, adopted here: it auto-detects the
nested `skills-plugin\<guid>\<guid>\skills\` layout, mirrors with robocopy
`/MIR` **excluding `data\`** so any runtime state survives a redeploy, keeps 5
backups, and — critically — registers the skill in `manifest.json`. Claude
Desktop only loads skills listed there, so a bare file copy is invisible.
**Restart Claude Desktop afterward.**

`publish.ps1` resolves Dropbox from `%LOCALAPPDATA%\Dropbox\info.json` (so it
survives Dropbox moving) and keeps the last 5 packages in `Skills\.backups\` —
Dropbox syncs deletions too, so overwriting a good package with a bad one
propagates everywhere, and a local backup is the fast way back. Override with
`-Destination`.

For web and mobile, upload `council.skill` via **Settings → Capabilities →
Skills** — that creates an account-synced copy which then takes precedence over
local files everywhere, including desktop. Rolling back works the same way in
reverse: rebuild the older version and re-upload or re-deploy it — an
account-synced copy does not follow the repo on its own, so a repo revert
alone does not recall a bad release.

## Honest limitation

All seats and the Judge are the same underlying model. Their disagreement is stylistic
and structural, not architectural — **correlated blind spots survive the
debate**. A council raises the floor on rigour; it is not an independent audit
and not a substitute for a domain expert. The skill states this in its own
verdicts whenever confidence is high.

## Relationship to the skeleton

Built from scratch rather than from
[claude-skill-skeleton](https://github.com/pdrakeweb/claude-skill-skeleton),
because this skill has no API, no cache, and no Python CLI — the skeleton's
SQLite/`skill_cache.py` machinery has nothing to do here. It **does** keep the
skeleton's conventions that apply: two matching semver stamps validated at
build time (`SKILL.md` frontmatter + `council/VERSION`), the same build-time
name/description validation, bump-on-every-commit versioning, and `git tag
vX.Y.Z`. See [CLAUDE.md](CLAUDE.md).

## Prior art

Surveyed before writing; none matched the required role set, confidence
rubric, logging, or AFK-callable contract, but ideas were borrowed with thanks:

- [mugenGH/ai-council](https://github.com/mugenGH/ai-council) — the
  correlated-model caveat in the verdict is its idea, and a good one.
- [ngmeyer/council-review](https://github.com/ngmeyer/council-review) —
  anti-sycophancy guardrails; the mandatory self-counter is a cousin of these.
- [wan-huiyan/agent-review-panel](https://github.com/wan-huiyan/agent-review-panel),
  [tsenart/council-skill](https://github.com/tsenart/council-skill).

## License

MIT — see [LICENSE](LICENSE).
