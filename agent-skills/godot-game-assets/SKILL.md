---
name: godot-game-assets
description: Add Sprites4You-generated sprites, animations, tilesets and UI to a Godot 4 project (SpriteFrames .tres, AnimatedSprite2D scenes, textures under res://). Use when the user works in Godot and wants art imported, not just generated.
---

# Godot 4 game assets

## Setup

This skill needs the Sprites4You MCP server (https://sprites4you.com/mcp). If its tools (for example `get_capabilities`) are not
available, tell the user to connect it first: https://sprites4you.com/mcp-server has setup steps for Claude Code, Codex CLI, Cursor, VS Code + GitHub Copilot, Google Antigravity, Windsurf, Grok Build, Claude Desktop and claude.ai, Zed, Cline and OpenCode.
Sign-in is OAuth (or an `s4y_live_` API key).

## Workflow

1. Find the project root (the folder with `project.godot`) and the art folder the project already uses
   (for example `res://art/` or `res://assets/`). Create a subfolder per character or asset group.
2. Generate as in the game-asset-generation and sprite-sheet-generation skills.
3. Stills: `get_export_urls(image_id)` -> save the Trimmed PNG (or Preset Asset) as a `.png` under the art folder.
   Godot imports it on the next editor focus. For pixel art, set the texture filter to Nearest on the node or in
   Project Settings -> Rendering -> Textures.
4. Animations: `get_export_urls(image_id=<sheet id>, target_engine="godot")` -> download the Engine Pack ZIP and
   unzip it into the art folder. It contains the atlas PNG, a SpriteFrames `.tres` and an AnimatedSprite2D `.tscn`
   you can instance in a scene. Do not edit the `.tres` paths by hand; keep the files together.
5. Tilesets: generate with `generate_asset(preset="tileset_platformer" | "tileset_topdown" | "tile_isometric")` and
   create a TileSet resource from the PNG in the editor (TileSet -> Atlas, tile size to match the sheet grid).
6. Tell the user which files were added and how to use them (node type and resource path).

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
