---
type: dashboard
status: active
source: human
updated: 2026-12-30
tags:
  - stackvault-lite/start
---

# Start Here — StackVault Lite

Welcome to **StackVault Lite**, a free 0-plugin Obsidian starter vault for AI builders and solo freelancers.

## Inside This Starter Vault
- `CLAUDE.md` & `AGENTS.md` (vault root) — Drop-in rules for Claude Code, Cursor, and Codex.
- [[README-Agent-Inbox]] — How the `00-Inbox/` "One Writer, Many Readers" pattern keeps agents from corrupting your notes.
- [[Template-Project-Brief]] — Scoped build brief with clear acceptance criteria.
- [[Template-Session-Log]] — 2-minute session handoff so tomorrow's agent picks up immediately.
- [[Template-Decision-Log]] — Short ADR table so settled choices stay settled.
- [[SOP-AI-Build-QA-Gate]] — Pre-delivery QA checklist for AI-assisted builds.

## Next Step
Duplicate [[Template-Project-Brief]] for your active build, point your AI coding tool at `CLAUDE.md` or `AGENTS.md`, and have it write its first session handoff into `00-Inbox/`.

## Using the Templates

The core **Templates** plugin is enabled and points at `01-Templates/`. Create a new note, then run **Templates: Insert template** from the Command Palette (`Ctrl/Cmd + P`). `{{date}}` is filled in automatically; `{{project_slug}}` and `{{project_name}}` are manual fill-ins, so replace them yourself. You can also duplicate a template note and edit the copy.
