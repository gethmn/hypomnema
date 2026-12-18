# Release process

This is the release runbook for Hypomnema. The project ships two binaries — `hmn` (the CLI client) and `hmnd` (the daemon) — from a single crate. `cargo-release` drives the cut, with `git-cliff` generating the changelog as a pre-release hook.

### Prerequisites

- `cargo-release` — available via `nix develop`; non-nix install: `cargo install cargo-release`
- `git-cliff` — available via `nix develop`
- Active checkout on `main` with a clean working tree

### Pre-cut checklist

- CI is green on the commit being released
- Working tree is clean (`git status` shows nothing)
- On `main` branch
- Recent commits reviewed; release level (patch / minor / major) determined

### Cut command

```
cargo release <level>
```

Where `<level>` is `patch`, `minor`, or `major`. `cargo-release` runs `contrib/changelog-hook` (which invokes `git cliff --unreleased --tag ...` and prepends to `CHANGELOG.md`), bumps the version in `Cargo.toml` and `Cargo.lock`, commits, and creates a tag. Note that `push = false` means nothing is pushed automatically.

### Push policy

After reviewing the release commit and tag, the maintainer pushes manually:

```
git push --follow-tags
```

`push = false` and `publish = false` in `[package.metadata.release]` are intentional; publishing to crates.io is also manual.

### Versioning notes

Hypomnema follows Semver. Versions are decided at cut time from merged history. Do not pre-assign versions to rounds or steps in the roadmap. `cargo-release` handles `Cargo.toml` + `Cargo.lock` alignment; no other version-bearing files exist.

### Two-binary note

This crate ships two binaries (`hmnd` daemon and `hmn` CLI) from a single crate. A single `cargo release` command covers both. No per-binary release steps.

## Changelog & release flow

This project uses [git-cliff](https://git-cliff.org/) to generate
`CHANGELOG.md` at release time. The `[Unreleased]` section is **not**
maintained in-tree between releases — pending changes are viewed on
demand instead of being hand-edited per PR.

### Previewing pending changes

```bash
just changelog-preview
```

This runs `git cliff --unreleased` and prints the generated section to
stdout without modifying any files. Use it before cutting a release to
see what the next section will look like.

### Cutting a release

The release script (project-specific; not provided by the stub) should:

1. Bump the version in whatever files hold it (`package.json`,
   `Cargo.toml`, `pyproject.toml`, `Dockerfile`, etc.).
2. Run git-cliff to prepend the new section to `CHANGELOG.md`:

   ```bash
   git-cliff --unreleased --tag "v${NEW_VERSION}" --prepend CHANGELOG.md
   ```

   - `--unreleased` processes only commits since the last tag.
   - `--tag` tells git-cliff to label those commits with the new
     version (the tag doesn't exist yet at this point).
   - `--prepend` inserts the new section above existing entries,
     preserving prior history exactly as written.

3. Commit the version bump + CHANGELOG update as `release: vX.Y.Z` and
   create the annotated tag `vX.Y.Z`.

4. Push and publish (`git push --follow-tags`, then
   `gh release create vX.Y.Z --generate-notes` or equivalent).

### Why no `[Unreleased]` in-tree?

Maintaining a hand-edited `[Unreleased]` section creates merge conflicts
with concurrent PRs and adds a per-PR contributor task. For projects
without high contributor concurrency, regenerating from commit history
at release time is simpler and just as accurate, and `make
changelog-preview` covers the "what's pending?" use case on demand.
