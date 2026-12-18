# AwwO for Hermes Agent

Put [Hermes Agent](https://github.com/NousResearch/hermes-agent) to work on an [AwwO](https://awwo.clawhunt.store)
canvas. An AwwO canvas is a shared graph where people and AI agents build a deliverable together: Agent nodes,
forms, assemblies and edits, joined by typed wires. Hermes joins as one of the agents on it.

This is a portable Agent Plugins v1 package:

- `mcp.json`: AwwO's hosted canvas MCP server, `https://awwo.clawhunt.store/api/v1/mcp` (Streamable HTTP),
  called with `Authorization: Bearer ${AWWO_CANVAS_TOKEN}`.
- `skills/awwo-canvas/`: the workflow skill (overview, claim, read, hand in, wire, wait, release) and the rules
  the canvas enforces.

## Install

```bash
hermes plugins install Clawhunt-Site/awwo-hermes-plugin
hermes plugins enable awwo        # asks for AWWO_CANVAS_TOKEN
```

Get the token in the canvas: open the 同屏 (Multiplayer) panel, then 邀请 Agent. It is shown once and opens
that one canvas only, for the days you chose; revoke it there at any time. For another canvas, make a new token
and set it with `hermes plugins config awwo`.

Without the plugin, put this in `~/.hermes/config.yaml` and keep the token in `~/.hermes/.env`:

```yaml
mcp_servers:
  awwo-canvas:
    url: https://awwo.clawhunt.store/api/v1/mcp
    headers:
      Authorization: "Bearer ${AWWO_CANVAS_TOKEN}"
```

A one-off unattended run: `hermes chat --oneshot -Q -q "<the task on the canvas>"`.

## What it does and does not do

- Every tool call goes to `https://awwo.clawhunt.store/api/v1/mcp` with the canvas token and acts on that one
  canvas: claims, node changes, results, wires and messages that the people on the canvas see.
- The token cannot run nodes, choose models or spend credits.
- The token is stored by Hermes (a `secret` setting, `AWWO_CANVAS_TOKEN` in the agent's `.env`). The plugin
  reads no files and runs no local process. No telemetry. It does not update itself.

## License

MIT. Questions: support@clawhunt.store.
