---
name: handoff
description: >-
  Trigger this ONLY if the user says "handoff" or asks to write a handoff
  document for a fresh agent session.
---

# Handoff

Write a concise handoff Markdown document summarizing the current session so a fresh agent can pick up the work cleanly.

## Where to Save

Save to the OS temporary directory (`$TMPDIR`, `/tmp`, or `%TEMP%` on Windows) with a descriptive timestamped filename (for example, `handoff-YYYY-MM-DD-HHMM-<topic>.md`)—never inside the git workspace.

## What to Include

1. **Timestamp & drift warning:** Start with the current date/time and explicitly instruct the next agent that every claim was true at that time and live state (branch, files, PR/MR, checks) must be re-checked before acting.
2. **Focus / next objective:** If the user specified what the next session will focus on, tailor the document directly to that goal.
3. **Current state & decisions:** Key decisions settled, files touched, open blockers, and exact next concrete step.
4. **Pointers, not duplicates:** Never copy content already stored in specs, design docs, commits, issues, or diffs—reference them by path or URL.
5. **Suggested skills:** Name any skills the next agent should reach for.
6. **Strict redaction:** Redact any secrets, tokens, passwords, or personally identifiable information (`<REDACTED>`).

## Reply

Return the exact path to the saved handoff file and a single copy-paste starter line for the fresh session:

```text
Continue from <saved-handoff-path>
```
