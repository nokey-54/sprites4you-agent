---
name: sprite-sheet-generation
description: Create animated sprite sheets (idle, walk, run, attack, jump, hurt, death, 4-direction walk, VFX loops) with the Sprites4You MCP server and export them for a game engine. Use when the user wants an animation, a walk cycle, a sprite sheet or frames for a character or effect.
---

# Sprite sheet generation

## Setup

This skill needs the Sprites4You MCP server (https://sprites4you.com/mcp). If its tools (for example `get_capabilities`) are not
available, tell the user to connect it first: https://sprites4you.com/mcp-server has setup steps for Claude Code, Codex CLI, Cursor, VS Code + GitHub Copilot, Google Antigravity, Windsurf, Grok Build, Claude Desktop and claude.ai, Zed, Cline and OpenCode.
Sign-in is OAuth (or an `s4y_live_` API key).

## Workflow

1. Make or pick the character first. If the user already has one from Sprites4You, find its id with `list_sprites`.
   Otherwise call `generate_sprite` and keep the id. An animation based on an existing sprite keeps its design.
2. Pick the action from `get_capabilities` -> `animation.actions`: idle, walk, run, attack, skill, jump, hurt, death,
   walk_4dir (16 frames, 4 directions, also used for RPG Maker) or effect. Use `custom` with a `motion` text for
   anything else.
3. Call `estimate_cost(kind="sheet")`, then
   `generate_animation(prompt, action=..., source_image_id=<character id>, size="2K", idempotency_key=...)`.
   `frames` may be 4, 8, 12 or 16; leave it out to use the action's default.
4. Export: `get_export_urls(image_id=<sheet id>, target_engine=<engine>)`. Engines: cocos2d, godot, phaser, unity, aseprite, rpgmaker, gamemaker, construct, gdevelop, defold, love2d, bevy, monogame, pygame, libgdx, roblox.
   The links also include a horizontal strip PNG and an animated GIF preview.
5. Download the Engine Pack ZIP and unzip it into the project's art folder.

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

## Pitfalls

- A sheet is one image; it costs the same as one image of its size.
- Keep `perspective` the same as the base sprite (side, topdown, isometric or front).
- rpgmaker export needs a walk_4dir sheet.
