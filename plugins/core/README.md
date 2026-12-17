# Core Skills (`core`)

Curated, git-host-agnostic engineering and workflow skills shared across **Claude Code** and **Google Antigravity**.

## Skills (11)

| Skill | Invocation | Summary |
| --- | --- | --- |
| `grill-me` | Natural (*"grill me"*, stress-testing a plan) | Design-tree interview in frontier rounds with default-yes recommendations; looks up repo facts itself. |
| `/design-doc` | Slash-only | Big-feature workflow: brainstorm brief → section-by-section design doc → fresh-context Goldfish review with explicit checkpoint gates. |
| `/diagnose` | Slash-only | Hard-bug & perf diagnosis loop (red repro → minimize → hypotheses → targeted probes); proves root cause without auto-fixing production code. |
| `review-loop` | Keyword (*"review loop"* / *"review-loop"*) | Bounded fresh-eyes subagent code review (max 3 rounds) that verifies findings and pushes back on nits or scope creep. |
| `handoff` | Keyword (*"handoff"*) | Saves a timestamped, redacted session handoff document to the OS temp directory for a fresh agent. |
| `explain` | Natural (*"explain"*, *"how does X work"*, *"why does X work this way"*) | Explains architecture (`how`) and git/PR/MR rationale (`why`) via read-only subagents in plain English with incremental diagrams. |
| `blast-radius` | Keyword (*"blast radius"*) | Finds downstream breakage beyond grep and proves the key safety assumption by running real code (read-only). |
| `/unslop` | Slash-only | Concrete editing checklist to strip AI writing tells from docs, PRs/MRs, and prose. |
| `/modernize` | Slash-only | Conceptual `git` rebase: checks base-branch drift before rebasing and verifying locally; never auto-pushes. |
| `catch-up` | Phrase (*"catch up"* / *"catch me up"*) | Strictly read-only branch/PR/MR status check (`DROP` vs. `CONTINUE`) with a 15-second plain-English summary. |
| `/security-audit` | Slash-only | Read-only defensive security audit with parallel domain hunter subagents and an independent verifier (diffs, paths, or full repos). |
