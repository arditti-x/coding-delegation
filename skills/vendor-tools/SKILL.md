---
name: vendor-tools
description: >-
  Use before launching a named coding peer to choose documented vendor commands
  and skills instead of ad-hoc prompts.
---

# Vendor tools

The source of truth for each peer is [docs/agents/_template.md](../../docs/agents/_template.md) and the matching [docs/agents/<name>.md](../../docs/agents/); do not invent commands, slash commands, skills, or flags.

Follow `delegate-coding` for PR listeners and blocking waits. Use [Codex Cloud](../../docs/agents/codex.md) via background `codex exec --cloud --json -o <file> -` or [Herdr](../../docs/agents/herdr.md) for interactive sessions, as selected by prefs.

T3 Code MCP was evaluated on 2026-12-29 and skipped (runs agents locally on its host, no Codex/Claude cloud support, 45s max wait).
