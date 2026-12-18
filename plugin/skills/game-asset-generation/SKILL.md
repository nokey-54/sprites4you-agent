---
name: game-asset-generation
description: Generate game-ready 2D assets (transparent sprites, props, icons, tilesets, textures, backgrounds) with the Sprites4You MCP server and save them into the project. Use when the user asks for game art, a sprite, an item, an icon, a background or a texture for their game.
---

# Game asset generation

Use the Sprites4You MCP tools to make 2D game assets and put them into the user's project.

## Setup

This skill needs the Sprites4You MCP server (https://sprites4you.com/mcp). If its tools (for example `get_capabilities`) are not
available, tell the user to connect it first: https://sprites4you.com/mcp-server has setup steps for Claude Code, Codex CLI, Cursor, VS Code + GitHub Copilot, Google Antigravity, Windsurf, Grok Build, Claude Desktop and claude.ai, Zed, Cline and OpenCode.
Sign-in is OAuth (or an `s4y_live_` API key).

## Workflow

1. Call `get_capabilities` once per session. It lists every preset id with its pixel size, the animation actions,
   perspectives, shapes and quality tiers. Do not guess preset ids.
2. Decide the tool:
   - Free-form sprite, character, item or prop: `generate_sprite(prompt, size="1K", shape="1:1", perspective=...)`.
   - Asset that must fit a known slot (icon, tileset, seamless texture, UI element, background):
     `generate_asset(preset=<id>, prompt=...)`.
   - Anything animated: use the sprite-sheet-generation skill (`generate_animation`).
3. Write the prompt as the subject only ("a red healing potion with a cork"), plus the art direction if the user gave
   one. Do not name copyrighted characters.
4. Call `estimate_cost` for batches, then generate. Use `count` above 1 only when the user wants variations.
5. Read the result line `id <id> | ...`. Keep the id: you need it for downloads, styles and animations.
6. Download with `get_export_urls` and save the files where the project keeps art.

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

## Quality tips

- Quality tiers: `model="medium"` (default; single sprites at 1K, animation sheets and presets at their native size, sheets 2K), `"high"` (most precise, 2K) or `"fast"`
  (single sprites, props and icons, half price). Use `choose_image_model` (free) only to preview the tier and cost.
- If a result misses the brief, call `optimize_prompt` once and regenerate with its prompt.
- For several assets that must match, use the consistent-game-art skill first.
