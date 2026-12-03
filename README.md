# pstack

Cursor marketplace fork of [pstack](https://github.com/cursor/plugins/tree/main/pstack). The plugin lives at [`plugins/pstack/`](plugins/pstack/README.md) so a **Your marketplaces** import can install it.

`.cursor-plugin/marketplace.json` is the only manifest at the repo root. It sets `pluginRoot` to `plugins` and lists `pstack` with `"source": "pstack"`, which resolves to `plugins/pstack/.cursor-plugin/plugin.json`.
