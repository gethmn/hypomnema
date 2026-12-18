# Install Hypomnema and search your first vault

**Date**: 2026-12-18

## What you will build

At the end of this tutorial, the Hypomnema daemon (`hmnd`) runs on your
machine and indexes one folder of Markdown notes. You search that folder
by file name, by text and by meaning with the CLI (`hmn`).

Hypomnema only reads your notes. It keeps its index outside the folder,
in its own data folder.

## Prerequisites

- **A Rust toolchain.** Install it with [rustup](https://rustup.rs). The
  repository pins Rust 1.88.0 in `rust-toolchain.toml`, and rustup gets
  that version the first time you build.
- **A C compiler.** The build compiles the bundled sqlite-vec library.
  On Debian or Ubuntu, install `build-essential`. On macOS, install the
  Xcode Command Line Tools.
- **Docker**, or another container runtime, for the embedding service.
- **git**, to get the source. Hypomnema has no prebuilt binaries yet.
- **A folder of Markdown notes.** Hypomnema indexes only `.md` files.
  An Obsidian vault works, but any folder does.

## Steps

### 1. Build and install the binaries

Get the source, then build and install both binaries:

```bash
git clone https://github.com/gethmn/hypomnema.git
cd hypomnema
cargo install --path . --locked
```

Cargo builds `hmnd` (the daemon) and `hmn` (the CLI) and copies them to
`~/.cargo/bin`. The first build takes some minutes. Check that the
binaries are on your `PATH`:

```bash
hmn --version
```

```
hmn 0.7.1
```

Your version number can be higher.

### 2. Start the embedding service

Hypomnema sends each note to an embedding service to make the vectors
for semantic search. The default is
[Text Embeddings Inference](https://github.com/huggingface/text-embeddings-inference)
(TEI) with the `nomic-embed-text-v1.5` model, on port 8080. Start it in
a terminal of its own:

```bash
docker run --rm -p 8080:80 \
  ghcr.io/huggingface/text-embeddings-inference:cpu-latest \
  --model-id nomic-ai/nomic-embed-text-v1.5
```

The first start downloads the image and the model. When the service is
ready, the last log line ends with `Ready`. Keep this terminal open.

Start the embedding service before you register a vault. Hypomnema
indexes a file only when its embedding succeeds. While the service is
down, new files do not appear in any search, not even a file-name
search.

### 3. Make a config file

`hmnd` and `hmn` need a config file, but the file can be empty. With an
empty file, every setting takes its default: the daemon listens on
`127.0.0.1:7777`, it uses the embedding service from step 2, and it
keeps its data in `~/.local/share/hypomnema`.

```bash
mkdir -p "${XDG_CONFIG_HOME:-$HOME/.config}/hypomnema"
touch "${XDG_CONFIG_HOME:-$HOME/.config}/hypomnema/config.toml"
hmnd config-validate
```

`hmnd config-validate` prints nothing and exits with code 0 when the
file is valid. The
[configuration reference](../../engineering/reference/configuration.md)
lists every setting.

### 4. Start the daemon

In a second terminal, start the daemon:

```bash
hmnd
```

The daemon runs in the foreground and logs to the terminal. Look for
these lines:

- `embedding service reachable, vector length matches dimension`: the
  daemon can use the service from step 2.
- `no vaults registered. The daemon is idle`: this is correct, because
  you have not registered a folder yet.
- `hmnd: http server listening bind=127.0.0.1:7777`: the daemon is
  ready.

Keep this terminal open too.

### 5. Register your notes folder

In a third terminal, register your folder as a vault. Give it a short
name with letters, digits, `-` or `_`:

```bash
hmn vault create --name notes ~/path/to/your/notes
```

```
id:         01a28a4b-c221-7a71-bdab-8134ee253961
name:       notes
path:       /home/you/path/to/your/notes
status:     active
created_at: 2026-12-18T17:55:50.433151Z
```

The daemon reads every Markdown file in the folder and sends it to the
embedding service. A large folder takes some time. To see the progress,
run:

```bash
hmn status
```

```
vault:         /home/you/path/to/your/notes
indexed files: 2
last indexed:  2026-12-18T17:56:50.248476Z
```

### 6. Search your notes

Hypomnema has three search modes. Find files by a glob on their path:

```bash
hmn search filesystem '**/*.md'
```

```
notes/debounce.md  54 bytes  2026-12-18T17:55:21.567785Z
notes/pgvector.md  44 bytes  2026-12-18T17:55:21.567785Z
```

Find files that contain a text:

```bash
hmn search content pgvector
```

```
notes/pgvector.md (1 matches)
```

Find notes by meaning, even when they do not contain your words:

```bash
hmn search semantic 'editor save events'
```

```
notes/debounce.md  (score: 0.88)
  > Debouncing
  # Debouncing

Editors save files in bursts of events.
```

Your results come from your own notes, so they are different.

### 7. Change a note

Add a note to the folder, or edit one, and search again. The daemon
watches the folder, so the change shows in the results after a few
seconds. You do not run a command to index again.

### 8. Stop the services

In the daemon terminal, press Ctrl+C. The daemon finishes its work and
logs `hmnd: drain complete, exiting cleanly`. Then press Ctrl+C in the
embedding service terminal.

The next time you start `hmnd`, it opens your vault again and indexes
only the files that changed while it was stopped.

## What you learned

- You built and installed `hmnd` and `hmn` from source.
- You ran the embedding service that indexing needs.
- You made a config file that uses the defaults.
- You registered a folder as a vault with `hmn vault create`.
- You searched it by path, by text and by meaning.

## Next steps

- To let an AI agent search your notes, read
  [Connect an MCP client](../guides/connect-mcp-client.md).
- To pause, rename, rescan or remove a vault, read the
  [`hmn vault` commands](../../engineering/reference/cli.md#vault).
- For the search options, such as `--limit`, `--vaults` and `--prefix`,
  read the [`hmn search` reference](../../engineering/reference/cli.md#search).
- To change a port, the embedding model or the files to ignore, read the
  [configuration reference](../../engineering/reference/configuration.md).
