# Nohty Skills Marketplace

Personal, cross-platform agent skills marketplace compatible with both **Claude Code** and **Google Antigravity**.

## Repository Layout

```text
.
├── .claude-plugin/
│   └── marketplace.json                 # Claude Code marketplace catalog
└── plugins/
    └── core/                            # Core personal bundle (install everywhere)
        ├── .antigravity-plugin/
        │   └── plugin.json              # Antigravity native manifest
        ├── .claude-plugin/
        │   └── plugin.json              # Claude Code native manifest
        ├── skills/
        │   └── <skill-name>/SKILL.md    # Shared single source of truth
        └── README.md
```

Additional bundles (for example, `plugins/work/`) can be added under `plugins/` and registered in `.claude-plugin/marketplace.json` so work-only and personal skills stay cleanly separated.

## Installation

### Claude Code

Add this repository as a marketplace, then install the plugins you want:

```bash
# One-time: register the marketplace
/plugin marketplace add Nohty/skills

# Install the core bundle
/plugin install core@nohty-skills

# Pull updates later
/plugin marketplace update nohty-skills
```

### Google Antigravity

Install directly via the `agy` CLI, or clone locally to live-link updates:

#### Option A: Install via `agy` CLI (appears in Customizations > Installed)

```bash
git clone https://github.com/Nohty/skills.git
agy plugin install ./skills/plugins/core
```

Re-run `agy plugin install ./skills/plugins/core` after `git pull` to refresh installed files.

#### Option B: Live-link via `~/.gemini/config/plugins.json` (auto-updates on `git pull`)

Point `~/.gemini/config/plugins.json` at the repo's `plugins/` folder so edits and `git pull` take effect immediately without reinstalling:

```json
{
  "entries": [
    {
      "path": "/absolute/path/to/skills/plugins",
      "include_only": ["core"]
    }
  ]
}
```

## Validation

Validate each plugin locally with the Antigravity CLI (and Claude Code CLI if installed):

```bash
# Antigravity (checks manifest and all bundled skills)
agy plugin validate --strict ./plugins/core

# Claude Code (checks marketplace.json and plugin manifests)
claude plugin validate .
```
