# Council log template

One file per run, so concurrent councils (for example several from one afk
absence) never interleave: `council_log_<YYYYMMDD-HHMMSS>_<slug>.md` in the
working directory, where `<slug>` is up to five lowercase hyphenated words
from the sharpened question. If the name exists, append `-2`, `-3`, ….

The run's transcript files live beside it in
`council_run_<YYYYMMDD-HHMMSS>_<slug>/` (SKILL.md, *Run files*).

```markdown
# Council log — <sharpened question>
- **Run:** <YYYY-MM-DD HH:MM> UTC · log <this file> · transcripts <run dir or "inline">
- **Config:** panel <name> · rounds <n> · research <ran (n findings)|skipped — reason|unavailable> · lite <yes|no>
- **Invoked by:** user | afk skill
- **Option IDs:** <ID → option, as shuffled into the brief>
- **Orchestrator prior:** <the orchestrator's own lean before spawning, or "none"> (never shown to seats or the Judge)
- **Brief:** <constraints and options given to the seats>
- **Evidence:** <n findings; key sources + dates; what could not be established>
- **Judge seat numbers:** <1 → Skeptic, 2 → Advocate, …>
- **<Seat>:** <position> (<conf>) — <reasoning digest>   ← one per seat
- **Round 2:** <cross-examination | steelman (unanimous round 1) | not run> — <concessions, each with what moved it, or "none">
- **Round 3:** <run | skipped — converged | not requested>
- **Inadmissible claims:** <from the Judge, or "none">
- **Open questions (NEED):** <load-bearing list, or "none">
- **Verdict:** <ID> — <ruling> — confidence **<LEVEL>**
- **Recommended action:** <action>
- **Would change this verdict:** <trigger>
- **Trailer:** <the trailer lines emitted, afk runs only>
```

Improvised seat cards and designed panels (`panel-design.md`) are appended
under the entry verbatim.

On a Judge failure, the **Verdict** line reads `JUDGE FAILURE — <whatever
the Judge returned, or "no output">`.

Log **before** acting on the verdict. If the action goes wrong, the log is the
record of what was known at decision time.
