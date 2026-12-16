# roblox-claude-plugins

A Claude Code plugin marketplace for Roblox development.

## Use

```
/plugin marketplace add Frxctured/roblox-claude-plugins
/plugin install vfxmith@roblox-claude-plugins
```

## Plugins

| Plugin | Where it lives | What |
|---|---|---|
| `vfxmith` | [Frxctured/roblox-vfxmith](https://github.com/Frxctured/roblox-vfxmith) | Roblox VFX kit, effect library and replicate mode |

## Adding a plugin

- **Small / skill-only:** add `plugins/<name>/` (see `plugins/README.md`) and an entry with `"source": "./plugins/<name>"`.
- **Large or separately versioned:** keep it in its own repo and add an entry with `"source": {"source": "github", "repo": "Frxctured/<repo>"}`.

Plugin names must be unique in this marketplace. Bump `version` in each plugin's `plugin.json` so users receive updates.
