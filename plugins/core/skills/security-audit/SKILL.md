---
name: security-audit
description: >-
  Read-only security audit with parallel subagent hunters and an independent
  verifier for diffs, targeted paths, or full repositories.
disable-model-invocation: true
---

# Security Audit

Perform a high-signal, **strictly read-only defensive security audit** and return a verified audit report. **Never edit production code, never commit/push, and never generate exploit payloads or offensive attack scripts.**

## Guardrails

- **Redact secrets immediately:** If you find hardcoded API keys, tokens, passwords, or private keys, show only the `file:line`, variable name, and key type—replace the secret value with `<REDACTED>`.
- **High-signal focus:** Prioritize real, reachable vulnerabilities (injection, auth/authz flaws, IDOR, SSRF, XSS, path traversal, unsafe deserialization, exposed secrets, insecure defaults, vulnerable dependencies). Skip style nits, speculative/theoretical findings, and generic DoS/rate-limiting chatter unless the user explicitly asks for them.
- **Graceful partial recovery:** If any scanner is unavailable, note it and continue. If any subagent stops, errors, times out, or hits context limits, retry it **once** with a fresh, clean context window (narrowing the file batch if context size was the issue). If the retry also stops or fails, do **not** abort the audit—record that exact scope/file and reason under **Needs Manual Review** and finish auditing all remaining areas.

## 1. Choose Audit Scope

If the user did not specify scope, ask via the harness question tool (`ask_question` / `AskUserQuestion`):

- **Diff mode (Recommended for recent changes):** Audit the current branch/uncommitted diff against `origin/<base-branch>` plus surrounding callers and auth middleware.
- **Full-repo mode (for full audit reports):** Map high-risk attack surfaces across the repository (scales cleanly to large codebases) and audit by security domain.
- **Targeted paths:** Audit specific directories, services, or endpoints named by the user.

## 2. Narrow the Surface (Prevent Context Overload)

### In Diff Mode
1. Identify modified/added files (`git diff --name-only <base>...HEAD` + untracked files) and the full diff.
2. Locate surrounding auth middleware, route definitions, schema validators, and direct callers so subagents see real security boundaries.

### In Full-Repo Mode
1. **Run available local scanners (read-only, skip any not installed):** Check for and run installed static/secret/dependency tools (such as `semgrep`, `opengrep`, `gitleaks`, `trivy`, `composer audit`, `npm audit`, `pip-audit`, `govulncheck`) and note which ran vs. were unavailable.
2. **Map attack-surface entry points first:** Instead of reading every file, use fast directory/symbol searches to index the high-risk surface:
   - HTTP routes, controllers, GraphQL/RPC resolvers, webhooks
   - Auth, session, JWT/OAuth, RBAC/permission middleware and guards
   - Database/ORM queries, raw SQL, subprocess/shell execution, template rendering
   - File uploads/downloads, path handling, outbound HTTP clients
   - Security-sensitive configs (`.env.example`, Dockerfiles, CI/CD, CORS/cookie/TLS settings)

## 3. Fan Out Parallel Read-Only Hunter Subagents

Spawn **fresh, read-only subagents in parallel**, partitioned by security domain (skip domains irrelevant to the scope) so each stays focused:

1. **Auth, Authz & Access Control:** Authentication bypass, missing/inconsistent authorization checks, IDOR/object-level access flaws, privilege escalation, session/token handling.
2. **Input Handling & Injection:** SQL/NoSQL/command/template/XXE injection, XSS, path traversal, unsafe deserialization, mass assignment.
3. **Secrets, Crypto & Configuration:** Hardcoded credentials/keys, weak or misused cryptography, insecure/fail-open defaults, permissive CORS/cookies/headers, debug flags left enabled.
4. **External Calls, File I/O & Dependencies:** SSRF, unsafe file reads/writes/uploads, untrusted redirects, risky third-party/dependency findings from local scanners.

Give every hunter subagent this brief:

```text
Defensive security code audit only (read-only). Do not edit files, run mutating
commands, generate exploit payloads/PoCs, or start subagents.
Scope: <diff or mapped entry-point files for this domain>
Domain: <domain name and focus>

Trace actual code paths. Report only high-confidence (>80%) reachable security
issues. Skip style, speculative issues, and generic DoS/rate-limiting.
Redact any discovered secret values as <REDACTED>.

Reply format:
C1 [Critical|High|Medium] <file>:<line> <vulnerability class>
- Source -> Sink: <traced data flow or missing control>
- Why it matters: <concrete security impact>
- Defensive fix: <specific remediation>
```

## 4. Independent Defensive Verification

Collect all candidate findings from scanners and hunter subagents. If there are zero candidates, skip to Step 5.

Spawn **one fresh, zero-context read-only Verifier subagent** (for large candidate lists, split into batches so context stays sharp) with this brief:

```text
Defensive verification only (read-only). Do not edit files or generate exploit
payloads/attack scripts. You have zero prior context by design.

For each candidate finding below, read the real source files, callers,
middleware, framework protections, and configs to trace whether untrusted input
can actually reach the sink without an effective auth or validation control.

Classify each candidate strictly as:
- CONFIRMED: Reachable vulnerability verified in source/config with exact file:line.
- FALSE POSITIVE: Mitigated by framework/middleware/validation or unreachable (cite file:line).
- NEEDS MANUAL REVIEW: Indeterminate from static code alone (state exact gap).
```

## 5. Audit Report

Present a clean, scannable Markdown report (or save to a file path if the user asks):

- **Scope & Coverage:** Mode (`Diff` / `Full-Repo` / `Targeted`), base ref/commit, entry-point areas audited, local scanners run (and any skipped), plus total candidates checked vs. confirmed vs. dismissed.
- **Confirmed Findings** (grouped by `Critical`, `High`, `Medium`; or explicitly state *"No confirmed security findings"*):
  - `[Severity] <title> — <file>:<line>`
  - **Traced path / root cause:** concrete source → missing control → sink
  - **Impact:** what breaks if abused
  - **Recommended fix:** minimal, defensive code or config change
- **Needs Manual Review** *(only if any)*: Files/checks that could not be verified statically or where a subagent stopped/declined, with the exact reason.
- **Dismissed False Positives:** Count + one-line summary of why they were filtered out.

Stop after presenting the report and wait for the user to decide which findings (if any) to fix.
