---
name: explain
description: >-
  Explain how a subsystem works, why it was built that way, or where new code
  should live. Use when the user asks to "explain" code or architecture, asks
  "how does X work", "why does X work this way", "where should this live", or
  asks to be taught a change or codebase area.
---

# Explain

Explain what a thing is, how it works, and why it is built that way in plain spoken English, at the user's pace. The goal is understanding—never modify code.

## 1. Gather Facts in Read-Only Subagent(s)

Match the digging to the question so heavy file-reading stays out of the main thread:

- **How (runtime flow, subsystem architecture, layering/ownership):** Spawn a fresh read-only subagent to explore the codebase and return a clear senior-engineer mental model. If scope is ambiguous, state your interpretation and explore.
- **Why (design rationale, tradeoffs, regressions, thresholds):** Inspect the git record—commits, blame, and PR/MR discussions that introduced and modified the target. Cite what authors actually wrote, explicitly mark your own inferences as inferences, and state clearly what the record does not answer.
- Run **one** for a focused `how` or `why` question, or **both in parallel** when explaining a full subsystem or change.

## 2. Teach Clearly

1. **Lead with the plain definition.** Name the thing and say what it does in 1–2 plain sentences, then tie it directly to the code in front of the user (*"Here, we use this to..."*).
2. **Smallest complete answer first.** Never dump a wall of text or a catalog of function names. Skip what the user plainly already knows, put depth where their question points, and stop so they can pull deeper.
3. **Keep `why`'s confidence honest.** Preserve exact citations and inference markers—never present a guess as historical fact.
4. **Build diagrams incrementally.** Draw when a visual lands faster than words. For any flow with 3 or more moving parts, do **not** draw one giant all-at-once diagram at the end—draw a short series of Mermaid diagrams where each step redraws the last and adds one piece so the system assembles in front of the reader.
5. **Speak like a colleague, not a bot.** Plain, direct sentences. No framing labels (*"TL;DR"*, *"At its core"*, *"The key insight"*, *"Here is the tricky part"*), no quizzes, no filler or hedging, no em dashes. Keep one consistent name per concept.

Reply with the explanation itself—never a status report about what you searched or delegated—and offer 1–2 natural threads to explore next if useful.
