# Decisions

This folder holds the architecture decision records (ADRs) of this
project. Each ADR records one decision, with its context and its
consequences. Maintainers read them to learn why the project works this
way. Write an ADR when a choice is expensive to reverse. Do not edit an
accepted ADR: to change the decision, write a new ADR that supersedes it.

- [ADR-0001: Adopt the Layered Documentation System](0001-adopt-layered-documentation-system.md)
- [ADR-0002: Rust over Python](0002-rust-over-python.md)
- [ADR-0003: Indexing in the Daemon, Not in the Consumer](0003-indexing-in-the-daemon.md)
- [ADR-0004: Three Search Modes as Peers](0004-three-search-modes-as-peers.md)
- [ADR-0005: Local Everything — No Required Cloud Dependencies](0005-local-everything.md)
- [ADR-0006: Daemon State Lives Outside the Watched Directory](0006-outbox-outside-watched-directory.md)
- [ADR-0007: sqlite-vec over Lance, qdrant, and Other Vector Stores](0007-sqlite-vec-over-alternatives.md)
- [ADR-0008: Two Binaries (hmnd + hmn) in One Crate](0008-two-binary-daemon-plus-cli.md)
- [ADR-0009: Multi-Vault per Daemon](0009-multi-vault-per-daemon.md)
- [ADR-0010: Vault Definitions Are Runtime State, Not Configuration](0010-vault-definitions-as-runtime-state.md)
- [ADR-0011: Vault Management Lives on `hmn`](0011-vault-management-on-hmn.md)
- [ADR-0012: MCP transport — stdio on `hmn` in v0; socket on `hmnd` deferred](0012-mcp-transport-stdio-v0.md)
- [ADR-0013: MCP transport — Streamable HTTP on `hmnd`](0013-mcp-transport-streamable-http.md)
