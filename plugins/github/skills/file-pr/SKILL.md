---
name: file-pr
description: >-
  File a concise, problem-first GitHub pull request via gh. Use when the user
  asks to file, open, or create a PR.
---

# File PR

Before filing, inspect `git status --short`, confirm you are not on `main`/`master`, check whether an open PR already exists for this branch (`gh pr view --json number,url,state`), and review the full diff against `origin/<base-branch>` to make sure its contents match the goal.

## Title

PR titles usually become commit messages, so follow the repository's conventions (check recent merged PRs and git log). Write a concise, human-readable title that explains why the change matters:

- ❌ `perf(server): negotiate permessage-deflate on the websocket`
- ✅ `perf(server): cut websocket frame size by 70%+ with gzipping`

## Description

If the repository has `.github/pull_request_template.md` (or `.github/PULL_REQUEST_TEMPLATE.md`), follow its structure concisely. Otherwise:

1. **Problem & solution first:** Open with a plain explanation of the problem based on the user's goal, then briefly explain the solution. Never lead with a robotic file-by-file inventory:
   - ❌ `Removed implicit workspace carry-over from every "new thread" entry point... Deleted buildContextualThreadOptions and startNewThreadInProjectFromContext.`
   - ✅ `My "new worktree" default was ignored when starting new threads on existing worktrees. Now your preferences always apply.`
2. **Verification:** Include a brief **Verification** section stating how you proved the change (commands run and output, repro before/after, or scenario tested). If no permanent test cleared the repo's bar, write `Tests kept: none` and show the proof instead.
3. Do **not** append a model/harness attribution footer unless the user explicitly asks for one.

## Pre-Submit Safety Check

Before creating or updating the PR, scan the title, description, quotes, and any attachments for secrets, tokens, internal URLs, or personal details. Stop and flag anything suspicious to the user before posting.

## Create or Update

1. Push the branch (`git push -u origin <branch>`).
2. Write the PR body to a temporary file outside the repo (and remove it afterward) and pass `--body-file` so multi-line Markdown works reliably across Windows, macOS, and Linux.
3. Open a real PR rather than a draft (unless the user asked for `--draft`) so CI and review checks run:
   - New PR: `gh pr create --base <base> --title "<title>" --body-file <tmp-file>`
   - Existing open PR: `gh pr edit --title "<title>" --body-file <tmp-file>`
   - If `gh pr create` fails due to GraphQL rate limits, fall back to REST:
     `gh api repos/<owner>/<repo>/pulls -f title=... -f head=... -f base=... -F body=@<tmp-file>`

Return the clickable PR URL and initial check status (`gh pr checks`). Never merge automatically or post unasked follow-up comments.
