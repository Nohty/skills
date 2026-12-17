---
name: review-loop
description: >-
  Trigger this ONLY if the user says "review loop" or "review-loop". Runs a
  bounded independent fresh-eyes subagent code review loop (max 3 rounds) that
  verifies findings and pushes back on uninteresting nits or scope creep.
---

# Review Loop

Run an independent, fresh-eyes subagent review of your current code changes in a tight loop (model-agnostic across Claude Code and Antigravity).

Make the smallest possible fixes for real issues. Push back on scope creep and uninteresting suggestions. If the diff starts growing meaningfully from review changes, stop immediately and check with the user.

## Reviewer & Budget

- Spawn **one** read-only subagent with a **fresh context window** (no prior conversation history; it must not edit files, commit, push, or spawn subagents).
- **Hard cap: max 3 rounds.**
- Stop early if a round returns only `nit` items, or if your edits since the previous round were only docs, comments, formatting, or deleting redundant code/tests.

## 1. Scope & Baseline

Check `git status --short` and keep unrelated dirty edits out of scope (stop and ask if they overlap). Determine the base commit (`git merge-base HEAD origin/<base-branch>` after `git fetch origin`, or `HEAD` for uncommitted changes only). Record `git diff --shortstat <base>` and run relevant local checks before round 1.

## 2. Round 1 Brief

Send this brief to the fresh read-only reviewer subagent:

```text
Review only. Do not edit files, commit, push, comment on PRs/MRs, or start subagents.
Repo: <absolute path>
Base: <sha> (inspect via `git diff <base> [-- <paths>]` plus untracked files in `git status --short`)
Intent: <1-2 sentences>
Out of scope: <scope>
Checks: <command results; note any missing or pre-failing>

Read surrounding code. Find real bugs, broken callers, or mismatches with intent.
Skip style unless it hides a bug. Favor the smallest change.
Flag unneeded code, guards, or low-value tests (say whether to delete, trim, or fold).
Do not ask for tests on rare edge cases, UI polish, or nits. Only ask for a test if you name the realistic regression and why existing checks miss it.

Severity: blocker (intent is broken), should (real bug callers will hit), nit (everything else).
Reply format:
VERDICT: APPROVE or CHANGES
S1 [blocker|should|nit] <file>:<line> <issue>. Fix: <suggestion>
```

## 3. Verify & Talk Back

Independently verify every finding and its severity against the code—never accept findings blindly. For subtle bug claims, prove them directly (inspect callers or run a quick check) before accepting. Rare edge cases, hypothetical future paths, style preferences, or bare "add a test" asks are **nits** regardless of how the reviewer labeled them.

- **Agree (`blocker` or `should`):** Make the smallest fix (prefer deleting or narrowing code over adding helpers, caches, or options) and prove it works. Keep a permanent test only if it clears the repo's testing bar.
- **Disagree / not interesting:** Push back directly with concrete evidence (`file:line`, runtime behavior, or command output) explaining why it is a false positive, nit, or out of scope—and decline it in one line.

Re-run checks and `git diff --shortstat <base>`. If the diff grew meaningfully from review changes, stop immediately and ask the user before continuing.

## 4. Follow-Up Rounds (Up to Round 3)

Run another round only if a `blocker` or `should` remains open, or if behavior code changed after the last review.

Send the fresh reviewer the original brief, what you fixed or pushed back on (with evidence), and the diff since the previous round. Ask it to check only open findings and changed code, marking each prior ID `resolved` or `still open: <reason>`.

## 5. Finish

- **Approved:** Zero open `blocker` or `should` findings on the current diff.
- **Stuck or hit round 3:** Summarize both sides in 2–3 lines each and let the user decide. Hitting the 3-round cap is not approval.

Never commit or push during or after the loop unless explicitly asked. End with a tight summary: rounds run, diff size before/after, fixes applied, findings declined/pushed back on, and check results.
