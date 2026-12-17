---
name: consistent-game-art
description: Keep every generated asset in one art style across a game (saved styles, reference images, planned packs) with the Sprites4You MCP server. Use when the user asks for a set, a pack, matching assets, or says new art must look like existing art.
---

# Consistent game art

## Setup

This skill needs the Sprites4You MCP server (https://sprites4you.com/mcp). If its tools (for example `get_capabilities`) are not
available, tell the user to connect it first: https://sprites4you.com/mcp-server has setup steps for Claude Code, Codex CLI, Cursor, VS Code + GitHub Copilot, Google Antigravity, Windsurf, Grok Build, Claude Desktop and claude.ai, Zed, Cline and OpenCode.
Sign-in is OAuth (or an `s4y_live_` API key).

## Workflow

1. Check `list_styles`. If the game already has a style, use its exact name as `style=` on every generation.
2. No style yet:
   - From a vibe: `suggest_style(vibe="...")` (a paid AI call), then `create_style(name, description)`.
   - From existing Sprites4You assets: `create_style(name, description, image_ids=[...])`.
   The description is the look only (palette, outline, shading, camera), never the subject.
3. For a set, `plan_pack(theme, count)` returns one prompt and preset per item. Call `estimate_cost` with the item
   count and confirm with the user before generating all of them.
4. Generate every item with the same `style`, `perspective` and `size`. When one result is exactly right, add it with
   `add_style_reference(style, image_id)` so later items follow it.
5. For a character used in several assets (portrait, sprite, animation), pass its id as `source_image_id`.

## Credits

Generation spends the user's credits; read-only tools are free. Never quote prices from memory: call
`estimate_cost` before any batch and `get_credits` when unsure, and ask before spending on more than one image
unless the user asked for a set. Pass a unique `idempotency_key` on every generation call so a retry after a timeout
returns the first result instead of charging again. An `Error [insufficient_credits]` result means stop and tell the user.
