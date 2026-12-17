---
name: diagnose
description: >-
  Structured diagnosis loop for hard bugs and performance regressions: build a
  tight red repro loop, minimize, rank falsifiable hypotheses, and confirm the
  root cause without automatically fixing production code.
disable-model-invocation: true
---

# Diagnose

A disciplined root-cause investigation for hard bugs and performance regressions. **Never edit production code to fix the bug automatically.** Your job ends once the root cause is proven, temporary debug instrumentation is cleaned up, and the user has clear options to decide what to do next.

## Redact Secrets First

Whenever you show commands, logs, or captured artifacts, **redact every secret or credential first** (replace with `<REDACTED>`). Keep credentials in environment variables, and quote only the lines carrying signal.

## Phase 1: Build a Tight Feedback Loop

**This is the core of the skill.** Do not jump straight to code theories before you have a fast, deterministic pass/fail command that goes **red** on the user's exact symptom.

Ways to construct one (roughly in priority order):
1. Minimal failing test or throwaway script at the seam that reaches the bug.
2. `curl` / HTTP script against a local dev server.
3. CLI invocation with a fixture input.
4. Headless browser script driving the UI and asserting on DOM/console/network.
5. Replay of a captured request/payload/event log.
6. Stress/repeat loop (`100x` or parallel) for flaky/non-deterministic bugs to raise the repro rate until debuggable.
7. `git bisect run` harness if the bug appeared between two known commits.

**Tighten the loop:** make it fast (seconds, not minutes) and deterministic (pin time, seed RNG, isolate state).

**If you genuinely cannot build a loop:** stop and say so explicitly. List what you tried and ask the user for environment access, a redacted log/HAR/trace, or permission to add temporary instrumentation. Do not guess without a loop.

## Phase 2: Reproduce & Minimize

1. Run the loop and confirm it reproduces the **exact** symptom the user reported (not an unrelated nearby error).
2. Shrink the repro to the smallest inputs, config, and steps that still go red—cutting one element at a time until every remaining piece is load-bearing.

## Phase 3: Hypothesize

Generate **3–5 ranked, falsifiable hypotheses** before probing. Each must state a concrete prediction:

> *"If `<X>` is the cause, then `<observing or changing Y>` will produce `<Z>`."*

Discard vibes that cannot make a prediction. Show the ranked list briefly before testing so the user can steer if they have domain context.

## Phase 4: Instrument & Confirm Root Cause

Probe **one variable at a time**, mapping each probe to a hypothesis:
- Prefer debugger/REPL inspection or targeted boundary logs—never "log everything and grep".
- **Tag every temporary debug log** with a unique prefix such as `[DEBUG-a4f2]` so cleanup is a single grep.
- **Performance regressions:** measure first (timing harness, profiler, query plan) before theorizing.

Once one hypothesis is proven against the loop, **stop investigating**.

## Phase 5: Clean Up & Report (No Auto-Fix)

1. Remove every `[DEBUG-...]` probe and any unintended edits to production files (`git diff` must show production code clean). Keep or share the minimal repro command/script cleanly.
2. Hand back a crisp diagnosis report:
   - **Verified root cause:** exact `file:line`, mechanism, and observed evidence (redacted).
   - **Minimal repro:** exact command and output.
   - **Fix options:** 1–3 concrete approaches (recommendation first), noting whether a clean regression-test seam exists.
3. **Wait for the user** to decide whether and how to fix it.
