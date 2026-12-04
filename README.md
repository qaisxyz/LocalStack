# LocalStack

A free directory of local AI coding stacks: current open-weight coding models, runtimes, coding agents and MCP tool compatibility, matched to your hardware.

- Browse and filter stacks by memory, runtime and agent
- Copy-ready setup commands for every stack
- MCP compatibility matrix (untested combinations are shown as untested)
- "Will it fit?" memory check

## Run locally

It is a single static file. Open `index.html` in a browser, or serve it:

```bash
npx serve .
```

## Deploy

Works on any static host. For GitHub Pages: Settings, Pages, deploy from the `main` branch, root folder.

## Updating data

Stacks, models and MCP tools are arrays at the top of the script in `index.html` (`S` and `T`). Model details come from vendor model pages and the Ollama library; confirm them on the linked page before relying on them.
