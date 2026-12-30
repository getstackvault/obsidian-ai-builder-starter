# StackVault Lite — Free Obsidian + AI Agent Starter Vault

**How do you give Claude Code, Cursor, or Codex persistent project memory inside Obsidian without turning your vault into a messy pile of AI-generated notes?**

StackVault Lite is a free, MIT-licensed, **0-plugin Obsidian starter vault** built for AI builders and solo freelancers. It gives your coding and work agents a strict folder map, a canonical YAML frontmatter contract, and a **"One Writer, Many Readers"** write-back inbox (`00-Inbox/`) so agents never silently overwrite your source-of-truth notes.

## What's Inside

```text
obsidian-ai-builder-starter/
├── CLAUDE.md                        # Auto-loaded rules for Claude Code
├── AGENTS.md                        # Auto-loaded rules for Codex, Cursor & CLI agents
├── START-HERE.md                    # Home note & 3-minute setup
├── 00-Inbox/
│   └── README-Agent-Inbox.md        # "One Writer, Many Readers" staging pattern
├── 01-Templates/
│   ├── Template-Session-Log.md      # 2-minute handoff note for tomorrow's session
│   ├── Template-Decision-Log.md     # Short ADR table so agents don't undo choices
│   └── Template-Project-Brief.md    # Scoped build brief with acceptance criteria
├── 02-Sample-SOP/
│   └── SOP-AI-Build-QA-Gate.md      # Pre-delivery QA gate for AI-assisted builds
└── .obsidian/                       # Core-only Obsidian config (0 community plugins)
```

## Quick Start (3 Minutes)

1. **Clone or download** this repo as a ZIP.
2. In **Obsidian** (free at [obsidian.md](https://obsidian.md)), click **Open folder as vault** and select this folder.
3. Open `START-HERE.md`, then point **Claude Code** (reads `CLAUDE.md`), **Codex** (reads `AGENTS.md`), or **Cursor** (reference `AGENTS.md` in `.cursor/rules/`) at the vault root.

## Core Pattern: One Writer, Many Readers

- **Many Readers:** Any AI agent can read your project brief, decision log, and SOPs.
- **One Canonical Writer (You):** Agents write drafts and end-of-session handoffs **only** into `00-Inbox/` with `source: agent` and `status: draft`.
- **2-Minute Triage:** You review `00-Inbox/`, promote verified decisions/logs, and delete scratch notes.

## Want the Full Operating System?

StackVault Lite is completely usable on its own under the MIT License. If you want the full **StackVault v2.0** operating vault (complete client ops from intake to handover, 5 reusable SOPs, 32 dedicated AI builder & freelancer prompts, worked examples, and a bonus 33-lesson vault-product course), you can see the full file list and sample notes at [getstackvault.github.io](https://getstackvault.github.io/?utm_source=github&utm_medium=readme&utm_campaign=lite-starter).

## License

MIT License — see [LICENSE](LICENSE).
