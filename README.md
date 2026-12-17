# Nohty Skills Marketplace

Personal, cross-platform agent skills marketplace compatible with both **Claude Code** and **Google Antigravity**.

## Bundles

### `plugins/core` — Universal Engineering & Workflow (10 skills)

Install everywhere (works identically across GitLab, GitHub, Claude Code, and Antigravity):

| Skill | Invocation | What it does |
| --- | --- | --- |
| `grill-me` | Natural | Design-tree frontier interview with default-yes recommendations before coding. |
| `/design-doc` | Slash-only | Big-feature Concepts Brief → section-by-section Design Doc → fresh-context Goldfish review with checkpoint gates. |
| `/diagnose` | Slash-only | Red repro loop + hypothesis-driven root-cause investigation (never auto-fixes production code). |
| `review-loop` | Keyword (`"review loop"`) | Fresh-eyes read-only subagent review loop (max 3 rounds) with pushback on nits and scope creep. |
| `handoff` | Keyword (`"handoff"`) | Saves a redacted, timestamped session handoff doc to the OS temp directory. |
| `explain` | Natural | Read-only architecture (`how`) + git/PR history (`why`) walkthroughs in plain English. |
| `blast-radius` | Keyword (`"blast radius"`) | Downstream breakage audit beyond grep with real code proof (read-only). |
| `/unslop` | Slash-only | Strips AI writing tells and filler from docs, PRs, and prose. |
| `/modernize` | Slash-only | Conceptual `git` rebase checking base-branch drift locally (never auto-pushes). |
| `catch-up` | Phrase (`"catch up"`) | Read-only `DROP` vs. `CONTINUE` branch check and 15-second plain-English summary. |

### `plugins/github` — GitHub PR Workflows (1 skill)

Install on machines/repos using GitHub (kept separate so GitLab setups stay clean):

| Skill | Invocation | What it does |
| --- | --- | --- |
| `file-pr` | Natural | Problem-first GitHub PR filing via `gh` with verification proof and pre-submit secret/PII scan. |

## Repository Layout

```text
.
├── .claude-plugin/
│   └── marketplace.json
└── plugins/
    ├── core/
    │   ├── .antigravity-plugin/plugin.json
    │   ├── .claude-plugin/plugin.json
    │   ├── skills/<skill-name>/SKILL.md
    │   └── README.md
    └── github/
        ├── .antigravity-plugin/plugin.json
        ├── .claude-plugin/plugin.json
        ├── skills/file-pr/SKILL.md
        └── README.md
```

## Installation

### Claude Code

```bash
# One-time: register the marketplace
/plugin marketplace add Nohty/skills

# Install universal core skills
/plugin install core@nohty-skills

# Optional: install GitHub PR skills (skip on GitLab-only machines)
/plugin install github@nohty-skills

# Pull updates later
/plugin marketplace update nohty-skills
```

### Google Antigravity

#### Option A: Install directly via `agy` CLI (no git clone required)

```bash
agy plugin install https://github.com/Nohty/skills/tree/main/plugins/core
agy plugin install https://github.com/Nohty/skills/tree/main/plugins/github
```

Re-run those commands to update to the latest version (on Windows, if an in-place update hits a file lock, run `agy plugin uninstall <name>` first).

#### Option B: Live-link a local clone via `~/.gemini/config/plugins.json` (auto-updates on `git pull`)

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/skills/plugins",
      "include_only": ["core", "github"]
    }
  ]
}
```

## Validation

```bash
agy plugin validate --strict ./plugins/core
agy plugin validate --strict ./plugins/github
claude plugin validate .
```

## License

Licensed under [Apache-2.0](./LICENSE). Upstream attributions and MIT notices are preserved in [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).
