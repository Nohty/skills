---
name: modernize
description: >-
  Bring an older branch up to date conceptually, not just mechanically: check
  base-branch drift for architectural clashes before rebasing locally, verify
  with range-diff and checks, and never auto-push.
disable-model-invocation: true
---

# Modernize

Modernize the idea, not just the branch. A clean git rebase does not prove the change still fits.

## Guardrails

- Works with pure `git` (GitLab, GitHub, or any remote).
- Use a disposable worktree if the active checkout is dirty or in use; never discard uncommitted user work.
- **Never auto-push, merge, close, or comment on PRs/MRs.** Rebase and verify **locally only**, then ask the user before running any `git push --force-with-lease`.

## 1. Check Intent & Conceptual Drift

1. Fetch the latest base branch (`git fetch origin <base-branch>`), then record `<pre-rebase-head>` (`git rev-parse HEAD`) and `<pre-rebase-base>` (`git merge-base HEAD origin/<base-branch>`).
2. Read this branch's commits and full diff (`git diff origin/<base-branch>...HEAD`).
3. Inspect commits landed on `origin/<base-branch>` since divergence (`git log HEAD..origin/<base-branch> --oneline` and relevant diffs) for conceptual conflicts:
   - Was the problem already solved or replaced on base?
   - Did APIs, types, schemas, or ownership boundaries change?
   - Was the touched code deleted, moved, or intentionally simplified?
   - Would landing this restore old behavior or create two competing ways to do the same thing?

## 2. Choose a Disposition Before Rebasing

- **OBSOLETE:** The problem is already fixed or the feature no longer applies. Stop, cite the base commit(s) that obsoleted it, and do not rebase.
- **REWORK:** The goal still holds, but a mechanical rebase preserves an outdated design or bypasses newer invariants. Stop, explain the clash with `file:line` / commit references, and propose how to adapt it before touching the branch.
- **MODERNIZE:** Goal and shape still fit cleanly. Proceed to Step 3.

## 3. Rebase & Verify Locally

1. Rebase onto `origin/<base-branch>`, resolving conflicts to preserve both this branch's intent and newer invariants on base. If a conflict reveals an unexpected architectural clash, abort (`git rebase --abort`) and switch to **REWORK**.
2. Inspect `git range-diff <pre-rebase-base>..<pre-rebase-head> origin/<base-branch>..HEAD` and the final diff to confirm nothing was silently dropped or mangled.
3. Run focused tests/checks for the touched area.

## 4. Report & Ask Before Pushing

Report: disposition (`MODERNIZE` / `REWORK` / `OBSOLETE`), pre-rebase SHA, key base-branch changes checked, conflict resolutions (if any), check results, and ask whether the user wants to push (`git push --force-with-lease`).
