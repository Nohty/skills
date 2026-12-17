---
name: catch-up
description: Trigger this ONLY if the user says "catch up" or "catch me up".
---

# Catch Up

Get the user back into flow on an older branch or thread in 15 seconds with minimal cognitive load. **Strictly read-only:** never close PRs/MRs, post comments, rebase, force-push, delete branches, or kill processes automatically.

## 1. Check Live State

Fetch latest `origin` (`git fetch origin` without mutating the working tree) and inspect:
- Current branch, uncommitted/staged files (`git status --short`), and divergence against `origin/<base-branch>`.
- Recent commits on `origin/<base-branch>` since divergence to spot whether the work was already merged, fixed elsewhere, or conceptually obsoleted.
- Check live PR/MR, CI/pipeline, and review status (read-only) using whichever CLI matches the remote and is authenticated: `gh` for GitHub, or `glab` for GitLab. Fall back to pure `git` state only if the matching CLI is unavailable, unauthenticated, or offline.

## 2. Decide DROP vs. CONTINUE

- **DROP:** Clear evidence the work is already merged, solved on base, or no longer relevant.
- **CONTINUE:** Work is still needed, or dropping is a borderline call.

If recommending **DROP**, state the evidence and list any stale branches or open PRs/MRs so the user can decide whether to clean them up.

## 3. 15-Second Plain-English Summary

Present a tight, scannable snapshot (no commit logs or file-by-file diff play-by-play):

- **What this is:** one sentence on the problem and why it still matters (or why to drop it).
- **Where it's at:** branch/PR/MR link if any, what is built, dirty working-tree files, drift/conceptual conflicts against base, and live CI/review state if available.
- **What's left:** 1–3 bullets on actual blockers or remaining work.
- **Next step:** one concrete recommended action (for example, run `/modernize`, finish X, or drop and delete the branch).
