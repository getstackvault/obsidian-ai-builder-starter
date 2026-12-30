# AGENTS.md — StackVault Lite Rules (Codex, Cursor, Windsurf, CLI Agents)

Local-first Obsidian starter vault for AI builders and freelancers. Plain Markdown, zero required plugins.

## Layout
- `00-Inbox/` — Agent write-back staging zone (create new files here only)
- `01-Templates/` — Templates for project briefs, session logs, and decision logs
- `02-Sample-SOP/` — Pre-delivery QA gate SOP

## Non-Negotiable Rules
1. Write new drafts and session handoffs only into `00-Inbox/` using `YYYY-MM-DD-short-slug.md`.
2. Include YAML frontmatter (`type`, `status: draft`, `source: agent`, `updated: YYYY-MM-DD`).
3. Never fabricate test results or store secrets/PII in Markdown files.
4. Keep context tight: read `AGENTS.md`, the active brief, and the latest session log.
