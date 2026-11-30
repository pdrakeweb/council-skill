# CLAUDE.md — council-skill

## Divergence from claude-skill-skeleton (deliberate)

Per the machine-wide convention, new skills start from
`claude-skill-skeleton`. This one **intentionally does not**, and the reason is
recorded here so nobody "fixes" it later:

`council` is a pure-Markdown orchestration skill. It has no upstream API, no
data to cache, and no Python CLI — so `skill_cache.py`, `skill_schema.py`,
`cli.py`, TTLs, `protect_where`, `config-export`, and the auth-bootstrap paths
are all dead weight. Vendoring them would mean shipping a SQLite layer that
never opens a database.

What this repo **does** keep from the skeleton, because it applies:

| Skeleton convention | How it appears here |
|---|---|
| Two version stamps that must match | `council/SKILL.md` frontmatter `version:` **and** `council/VERSION` (`SKILL_VERSION = "X.Y.Z"`) |
| Build refuses to package on mismatch | `build.ps1` validates both stamps |
| Build validates skill naming rules | folder name == frontmatter `name:`, lowercase/hyphen only, no reserved words, description <= 1024 chars |
| Bump on every commit + `git tag vX.Y.Z` | see below |
| `data/` ships empty | `build.ps1` stages an empty `data/` |
| Compact Markdown output, no raw dumps | the verdict block in SKILL.md |
| Honest-limitations section | the correlated-model caveat |

The one shared file that changed shape: the second version stamp moved from
`scripts/skill_schema.py` to a plain `VERSION` file, since there is no Python.
If the skeleton ever grows first-class support for script-free skills, that is
the change to port back.

## Versioning — bump on EVERY commit that touches `council/`

Both stamps must match or `build.ps1` refuses to package:

1. `council/SKILL.md` frontmatter → `version: "X.Y.Z"`
2. `council/VERSION` → `SKILL_VERSION = "X.Y.Z"`

**One bump per release.** Inside a single unreleased PR, fixes to that PR's
own changes do not bump again — the version is set when the PR is opened and
the stamps move together at merge. The every-commit rule governs commits
that land on `main`, not iterations inside one open PR.

- **patch** — wording fixes, role-card tweaks, doc changes
- **minor** — new flags, new seats, new output fields
- **major** — breaking changes to the invocation contract, the output block, or
  the `COUNCIL_VERDICT:` line that `afk` parses

Then `git tag vX.Y.Z`.

## Build and deploy

```powershell
.\build.ps1              # → council.skill
.\build.ps1 -Zip         # → council.skill + council.zip
.\deploy.ps1             # INSTALL into Claude Desktop (skeleton's installer)
.\publish.ps1            # build + copy to <Dropbox>\Skills (keeps 5 backups)
.\deploy.ps1 -DryRun     # either script supports -DryRun
```

```bash
./build.sh               # POSIX counterpart; same validations and archive layout
./build.sh --zip
```

**`deploy.ps1` installs; `publish.ps1` publishes.** Do not conflate them — an
earlier revision of this repo used the name `deploy.ps1` for the Dropbox copy,
which collides with the skeleton's long-standing meaning and would confuse
anyone moving between skill repos on this machine.

- `deploy.ps1` is the **skeleton's file, adopted verbatim** except for one
  documented divergence (below). It installs into Claude Desktop's nested
  `skills-plugin\<guid>\<guid>\skills\` layout, mirrors with robocopy `/MIR`
  **excluding `data\`**, keeps 5 backups, and registers the skill in
  `manifest.json`. **Claude Desktop only loads skills listed in that manifest**
  — a bare file copy is invisible, which is the single most common way a
  "deployed" skill silently fails to appear.
- `publish.ps1` copies the built package to `<Dropbox>\Skills`.

**Divergence in `deploy.ps1`:** the skeleton's `Resolve-BuildOutput` looks for
`<name>.zip`; this repo's `build.ps1` emits `<name>.skill` by default. The
adopted copy accepts either. That is a candidate to port back to
claude-skill-skeleton — do it if the skeleton ever grows `.skill` output.

`build.ps1`, `build.sh`, `deploy.ps1`, and `publish.ps1` are all **shared
files** — generic, no per-skill content, byte-identical to afk-skill's copies.
Fix them in one repo and copy to the other.

Two Windows traps these already handle; don't regress them:

- **`python3` on PATH is usually the Microsoft Store alias stub.** It resolves
  under `command -v` but exits non-zero telling you to install from the Store.
  `build.sh` therefore probes each candidate by actually running it
  (`python3 -c 'import zipfile'`) rather than trusting the name to resolve.
  `zip` is also absent from a default Git Bash install, hence the fallback
  chain zip → python → Compress-Archive.
- **A PowerShell script that falls off its end does not set `$LASTEXITCODE`.**
  A caller reads a stale value from some earlier native command instead, so
  `build.ps1` ends with an explicit `exit 0` and `deploy.ps1` resets
  `$LASTEXITCODE` before invoking it. Without both, deploy refuses good builds.

These are repo-root files, **outside the skill directory**, so changing them
does not require a version bump — the bump rule above is scoped to commits
touching `council/`.

## The contract with afk-skill — do not break silently

`afk-skill` invokes council with `--caller afk` and parses the trailer v1
lines at the end of the reply. The single statement of the contract is
`council/references/afk-contract.md`; `validate.yml` fails if that file stops
stating these lines exactly:

```
COUNCIL_VERDICT: <ID|NONE> | CONFIDENCE: <high|medium|low>
COUNCIL_NEEDS: <comma-separated missing facts, or none>
COUNCIL_TRAILER: v1
COUNCIL_NEED: <one missing fact>
COUNCIL_ACTION: <one line: what to do for the chosen option, or "none">
COUNCIL_LOG: <path to the council log file, or none>
```

- The first two lines are byte-compatible with the pre-v1 format; v1 (0.5.0)
  added the last four lines, constrained `<option>` to an option ID from the
  brief (or `SHIP` / `SHIP_WITH_FIXES` / `DO_NOT_SHIP` for `review`), and made
  the trailer mandatory on **every** path with `--caller afk` — Judge
  failure, all seats failing, sub-agents unavailable, and an uncouncillable
  question all emit `NONE | low`. Adding lines is additive (minor).
- Changing the format or meaning of an existing line is a **major** version
  bump, and `afk-skill` must be updated in the same session.
- `afk` consumes the trailer by CONFIDENCE: `high`/`medium` proceed with the
  verdict's option, `low` blocks and escalates. `NONE` is always paired with
  `low`, so it fails closed. A missing or malformed trailer, or an ID afk did
  not put in the brief, is treated as `low` on the afk side.

**Ship the pair together.** Companion changes in the two repos merge in the
same session and are distributed together (both packages rebuilt and
re-uploaded), so no installed copy consumes a format the other has not
shipped.

`COUNCIL_NEED` lines become the "questions the council couldn't answer"
section of the user's return briefing, so they must be populated honestly:
they are the list of things only the user can close.

When called by `afk`, the council **must not ask a clarifying question** — there
is nobody there to answer, and asking is exactly how an AFK session stalls. This
is a correctness property of the integration, not a stylistic preference.

## Invariants

- Debaters get the **brief only** — never the session transcript, never each
  other's output in round 1, never a hint about the preferred answer. Options
  get neutral IDs in shuffled order; the orchestrator's lean goes in the log
  only. Leaking session context is the failure that makes the whole skill
  theatre.
- Debaters and the Judge run under the **ground rules** in `roles.md`: no
  tools (except reading a transcript file the prompt names), no recollection
  of external facts, every factual premise tagged. The Judge sees seats by
  number, without role names or self-rated confidence.
- **Round 2 is the default and should stay that way.** Round 1 only collects
  positions; round 2 is where a claim gets tested and where concessions happen.
  Dropping to 1 round is a latency concession, not a quality-neutral default.
- **Evidence discipline is enforced in the role cards, not just described.**
  Debaters may cite only the evidence pack (numbered `E1…En`) and the brief,
  pack or no pack; a missing fact becomes a `NEED:` line, never an invention,
  and the Judge rules untagged factual claims inadmissible. This is the whole
  reason the research phase is worth its cost — remove it and the pack becomes
  decoration that a debater can talk over.
- **The Researcher takes no position.** If it starts recommending, it has become
  a fourth debater with a search engine, and the Judge will weight it as
  evidence. Keep the card's separation of FACT and INFERENCE intact.
- **"Could not establish" is a required output**, not an optional one. "No
  advisories since 2024" and "I could not find advisory data" point in opposite
  directions, and only one of them is a reason for confidence.
- **Panels are not interchangeable.** `classic` produces a decision, `dmad` a
  reframing, `review` a findings list. Do not quietly widen a panel's seat list
  to make it cover more — that is how every panel becomes the same mush.
- **More seats and more rounds do not resolve a missing fact.** If the Judge is
  short of information, the answer is research or a `NEED:` line, never another
  round.
- The Judge runs **after** the debaters, in a clean context, and is the only
  seat allowed to rule. If the Judge fails, the skill reports LOW confidence —
  it does not rule from the orchestrating session's own (biased) context.
- Confidence is assigned **from the rubric only**, checked low → high →
  medium. Convergence counts toward high only when each concession quotes
  what moved it — every seat is the same model. Never inflate to sound
  decisive; `low` must always name the missing information.
- The review disposition rule lives in one place: the Judge card in
  `roles.md`. SKILL.md and the review panel section point to it.
- Log **before** acting on a verdict.
- A missing debater is disclosed in the verdict block and the log — never
  silently backfilled by the orchestrator.
