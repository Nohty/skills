---
name: blast-radius
description: >-
  Trigger this ONLY if the user says "blast radius". Finds what a change could
  break outside the diff before it ships and proves the key safety assumption
  by running real code instead of guessing.
---

# Blast Radius

Find what a change could break somewhere else before it ships. **Never edit production code**—only inspect, trace, and run isolated proof checks/scripts.

Listing callers is not the job; grep does that in a second. The job is the breakage grep misses.

## Proof Ladder

A writeup that merely *sounds* convincing is worthless. Push the load-bearing safety fact as far down this ladder as is cheap, and state explicitly where proof stopped:

1. **You said so** — worthless on its own.
2. **Pointed at the line** — real `file:line`, or the library's own source.
3. **Traced the bad case** — walked the failure path step-by-step and showed it cannot reach.
4. **Ran real code** — a small script or test importing the actual code/library that fails loud if wrong.
5. **Reproduced in the running app.**

## Steps

1. **Read the full change:** inspect the diff, added/changed/deleted symbols, and implicit behavior changes the diff does not spell out.
2. **Find the one fact it is safe because of:** most risky-looking changes hinge on one load-bearing invariant (for example, *"this path only runs on already-evicted cache entries"*). Focus here instead of listing twenty vague maybes.
3. **Look where grep stops:** inspect pinned library source, async/lifecycle ordering (microtasks, teardown, retries), JSON/API wire formats, DB columns/migrations, feature flags, cross-language consumers, and callers multiple hops downstream.
4. **Be honest about every risk:** give realistic likelihood and impact. Cite real `file:line` references; never invent a caller or API. Separate confirmed risks from areas checked and cleared.
5. **Prove the key fact:** run a minimal check/script against the real code and capture the actual output (clean up any temporary script afterward, or note it clearly).

## Report

- **What changed:** concise summary, including non-obvious behavior shifts.
- **Key safety fact:** state it, the proof ladder level reached (1–5), and the actual proof output (or explicitly write **unproven**).
- **Confirmed risks:** how each breaks, `file:line`, likelihood/impact, and proof where relevant.
- **Cleared:** what you checked and why it is safe.
- **Cheapest pre-merge check:** the smallest test or repro command that catches the real risk.
