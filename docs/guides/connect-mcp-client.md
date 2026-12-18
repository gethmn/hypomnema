# Connect an MCP client

**Date**: 2026-12-18

## Goal

Let an AI agent, such as Claude Code, search your notes and manage your
vaults through the Model Context Protocol (MCP).

## Prerequisites

- `hmnd` runs and has at least one vault. To set this up, do
  [Install Hypomnema and search your first vault](../getting-started/first-vault.md).
- The embedding service runs, if the agent will use semantic search.
- An MCP client. The steps use Claude Code. For another client, see
  step 3.

## Steps

Hypomnema gives two ways to connect. Use one of them:

| Transport | How it works | Use it when |
|---|---|---|
| stdio | The client starts `hmn mcp`, which sends each tool call to `hmnd` | The client supports only stdio, or you want the usual setup |
| Streamable HTTP | The client connects to `hmnd` at `http://127.0.0.1:7777/mcp` | The client supports HTTP and you do not want a child process |

Both transports give the same tools and the same results.

1. Add Hypomnema to Claude Code with one of these commands.

   For stdio, give the full path to `hmn`, because the client starts it
   without a shell:

   ```bash
   claude mcp add hypomnema -- "$(command -v hmn)" mcp
   ```

   For Streamable HTTP:

   ```bash
   claude mcp add --transport http hypomnema http://127.0.0.1:7777/mcp
   ```

   Claude Code adds the server for the current project. To add it for
   all your projects, put `--scope user` after `add`.

2. When your config file is not at the default location, or the daemon
   is not on port 7777, tell `hmn mcp` where to look. Put the global
   options before `mcp`:

   ```bash
   claude mcp add hypomnema -- "$(command -v hmn)" --config /path/to/config.toml mcp
   ```

   For Streamable HTTP, change the port in the URL to the port of the
   `[http] bind` setting.

3. For another MCP client, add a server in its MCP settings. Many
   clients use this format for stdio:

   ```json
   {
     "mcpServers": {
       "hypomnema": {
         "command": "/full/path/to/hmn",
         "args": ["mcp"]
       }
     }
   }
   ```

   For Streamable HTTP, give the client the URL
   `http://127.0.0.1:7777/mcp`. Each client has its own settings
   format, so read its documentation.

4. Optional: to let the agent search but not change your vaults, add
   this to the config file, then restart `hmnd`:

   ```toml
   [mcp]
   enable_write_tools = false
   ```

   The agent can then search, read notes and list vaults. A call to a
   tool that creates, pauses, resumes, resets, renames, rescans or
   removes a vault returns the error `write_tools_disabled`.

## Result

Run:

```bash
claude mcp list
```

The `hypomnema` line shows that Claude Code is connected. Then ask the
agent a question about your notes, for example "Search my notes for
debouncing". The agent calls a Hypomnema search tool and answers from
your notes.

The [`hmn mcp` reference](../../engineering/reference/cli.md#mcp) lists
the tools. The [content retrieval spec](../../engineering/specs/content-retrieval.md)
describes `content_get`, which the agent uses to read a full note.

## Troubleshooting

### Tool calls fail with `daemon_unreachable`

This error comes from the stdio transport. `hmn mcp` cannot reach
`hmnd`. Start `hmnd`. When it already runs, check that `hmn mcp` reads
the same config file as `hmnd` (step 2). When `hmnd` starts again, the
next tool call works, and you do not restart the client.

### The HTTP client cannot connect

`hmnd` does not run, the port in the URL is wrong, or the config file
has `[mcp.http] enabled = false`. Start `hmnd`, check the port, or set
`enabled = true` and restart `hmnd`.

### The HTTP client gets `403` and `Origin not allowed`

`hmnd` accepts a request only when its origin is a loopback origin,
such as `http://localhost:3000`, or `null`, or when it has no origin. This prevents attacks from web
pages in your browser. A client that runs in a browser on another
origin cannot connect. See the
[Streamable HTTP spec](../../engineering/specs/mcp-streamable-http.md#origin-header-validation-dns-rebinding-defense).

### Semantic search fails with `embedding_unavailable`

The embedding service does not run. Start it. The other search tools
work without it, but only for files that the daemon indexed while the
service ran.
