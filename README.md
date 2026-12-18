# Hypomnema

> *"a material memory of things read, heard, or thought"*
> — Foucault, on the hypomnemata of the ancient Greeks

Hypomnema makes a directory of notes searchable and reachable
programmatically — from the command line and from AI agents over MCP —
running locally on your machine. Search by filename, by content, or by
meaning; subscribe to change events while you're connected.

The original v0 gate is complete. Hypomnema now ships the core daemon,
CLI, HTTP API, MCP surfaces, multi-vault lifecycle, live CLI/HTTP change
events, content retrieval, and filesystem/content/semantic search over
Markdown notes.

## Get started

To install Hypomnema and search your first folder of notes, follow
[Install Hypomnema and search your first vault](./docs/getting-started/first-vault.md).
To let an AI agent search your notes, read
[Connect an MCP client](./docs/guides/connect-mcp-client.md).

To work on Hypomnema itself, use the Nix development shell
(`nix develop`, or direnv with `use flake`) and the `just` recipes, and
read [`AGENTS.md`](./AGENTS.md) first.

## Documentation

- **Orientation:** [`AGENTS.md`](./AGENTS.md)
- **Engineering docs:** [`engineering/`](./engineering/) — decisions, product, architecture, specs, reference, implementation
- **User docs:** [`docs/`](./docs/)
- **Skills (pattern guides):** [`.claude/skills/`](./.claude/skills/)

Current boundaries are tracked in
[`engineering/product/vision.md`](./engineering/product/vision.md). Commonly discussed
features that are **not implemented yet** include structured
frontmatter/tag/backlink metadata, durable/replayable event history,
semantic indexing for non-Markdown formats, MCP `vault_watch`, and the
Unix-socket MCP transport. These are no longer blocked by "v0 scope";
they need normal product/design work before implementation.
