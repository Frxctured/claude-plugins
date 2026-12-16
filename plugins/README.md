# plugins/

Small plugins that live directly in this repo. Each gets its own folder:

```
plugins/<name>/
├── .claude-plugin/plugin.json
├── skills/<skill>/SKILL.md
└── commands/ (optional)
```

Then list it in `.claude-plugin/marketplace.json` with `"source": "./plugins/<name>"`.
Large or independently-versioned plugins should live in their own repo and be
referenced with a `github` source instead (see `vfxmith`).
