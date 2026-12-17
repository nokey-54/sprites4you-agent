<p align="center"><img src="plugin/.claude-plugin/icon.png" width="120" alt="Sprites4You"></p>

# Sprites4You for AI coding agents

Generate game-ready 2D sprites, animation sheets, tilesets, textures, icons and UI from your coding agent, and save
them straight into your Godot, Unity or Phaser project. This repo holds the
[Sprites4You MCP server](https://sprites4you.com/mcp-server) plugin and five agent skills.

The MCP server is hosted at `https://sprites4you.com/mcp`. Sign-in is OAuth in your browser; new accounts get free
starter credits, and MCP works on every plan, including the free one.

## Install

**Claude Code** (plugin with MCP server and skills):

```
/plugin marketplace add nokey-54/sprites4you-agent
/plugin install sprites4you --marketplace nokey-54/sprites4you-agent
```

**Claude Code, MCP server only:**

```
claude mcp add --transport http sprites4you https://sprites4you.com/mcp
```

**Codex CLI, Cursor, VS Code + Copilot, Antigravity, Windsurf, Grok Build, Zed, Cline, OpenCode, Claude Desktop:**
step-by-step setup at https://sprites4you.com/mcp-server.

## Skills

| Skill | Use it for |
| --- | --- |
| [game-asset-generation](agent-skills/game-asset-generation/SKILL.md) | Sprites, props, icons, tilesets, textures, backgrounds |
| [sprite-sheet-generation](agent-skills/sprite-sheet-generation/SKILL.md) | Idle, walk, run, attack and VFX animation sheets |
| [godot-game-assets](agent-skills/godot-game-assets/SKILL.md) | Importing art into Godot 4 (SpriteFrames, AnimatedSprite2D, TileSet) |
| [consistent-game-art](agent-skills/consistent-game-art/SKILL.md) | Keeping every asset in one art style |
| [game-ui-generation](agent-skills/game-ui-generation/SKILL.md) | Panels, buttons, HUD bars and menu backgrounds |

Copy a folder from `agent-skills/` into your agent's skills folder to use a skill on its own. The skills need the
MCP server connected.

## Files

- `plugin/`: the plugin (Claude Code `.claude-plugin/`, portable Agent Plugins `plugin.json` / `mcp.json`)
- `.claude-plugin/marketplace.json`: Claude Code marketplace entry
- `server.json`: official MCP Registry entry (`com.sprites4you/mcp`)

Pricing: https://sprites4you.com/pricing · Docs: https://sprites4you.com/docs/mcp ·
Privacy: https://sprites4you.com/privacy · Terms: https://sprites4you.com/terms

The skill and manifest files in this repo are MIT licensed. The Sprites4You service itself is governed by its
[terms](https://sprites4you.com/terms).
