# claude-plugins

Frxctured's Claude Code plugin marketplace: plugins for making games, mostly on Roblox.
They are shown on [frxctured.com](https://frxctured.com).

## Use

```
/plugin marketplace add Frxctured/claude-plugins
/plugin install vfxmith@frxctured
```

## Plugins

| Plugin | Where it lives | What |
|---|---|---|
| `vfxmith` | [Frxctured/roblox-vfxmith](https://github.com/Frxctured/roblox-vfxmith) | Roblox VFX kit, effect library and replicate mode |

## Adding a plugin

- **Small / skill-only:** add `plugins/<name>/` (see `plugins/README.md`) and an entry with `"source": "./plugins/<name>"`.
- **Large or separately versioned:** keep it in its own repo and add an entry with `"source": {"source": "github", "repo": "Frxctured/<repo>"}`.

Plugin names must be unique in this marketplace. Bump `version` in each plugin's `plugin.json` so users receive updates.
