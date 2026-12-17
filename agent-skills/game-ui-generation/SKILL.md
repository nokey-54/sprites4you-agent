---
name: game-ui-generation
description: Generate game UI pieces (panels, buttons, HUD bars, menu icons, menu backgrounds with safe zones) with the Sprites4You MCP server. Use when the user needs UI art, a HUD, menu screens or icons for their game interface.
---

# Game UI generation

## Setup

This skill needs the Sprites4You MCP server (https://sprites4you.com/mcp). If its tools (for example `get_capabilities`) are not
available, tell the user to connect it first: https://sprites4you.com/mcp-server has setup steps for Claude Code, Codex CLI, Cursor, VS Code + GitHub Copilot, Google Antigravity, Windsurf, Grok Build, Claude Desktop and claude.ai, Zed, Cline and OpenCode.
Sign-in is OAuth (or an `s4y_live_` API key).

## Workflow

1. Get the UI presets from `get_capabilities` (category `ui`: ui_panel, ui_button, ui_hud_bar) and icon presets
   (category `icon`). Each preset has a fixed pixel size.
2. Agree on one style first (see the consistent-game-art skill); UI looks wrong when pieces do not match.
3. Generate each element with `generate_asset(preset=..., prompt=..., style=...)`. Describe the frame and material,
   not text labels: add text in the engine so it stays sharp and translatable.
4. Backgrounds behind menus: use a background preset and pass `ui_notes` for safe zones, e.g.
   "keep the left 30% dark and empty for the menu list".
5. Download with `get_export_urls`; the Preset Asset link gives the exact preset size. Slice panels and buttons as
   9-slice (NinePatchRect in Godot, Sprite Editor borders in Unity).

## Credits

Generation spends the user's credits; read-only tools are free. Never quote prices from memory: call
`estimate_cost` before any batch and `get_credits` when unsure, and ask before spending on more than one image
unless the user asked for a set. Pass a unique `idempotency_key` on every generation call so a retry after a timeout
returns the first result instead of charging again. An `Error [insufficient_credits]` result means stop and tell the user.

## Saving files

On the hosted server call `get_export_urls(image_id)`. The signed links work without headers for one hour; download
them with curl (or your HTTP tool) straight into the user's project, e.g.
`curl -L -o assets/sprites/potion.png "<Trimmed PNG link>"`. Only the local stdio server offers `export_sprite`,
`export_animation` and `export_asset` for direct disk writes.
