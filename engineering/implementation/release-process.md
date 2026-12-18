# Release process

This is the release runbook for Hypomnema. The project ships two binaries — `hmn` (the CLI client) and `hmnd` (the daemon) — from a single crate. `cargo-release` drives the cut, with `git-cliff` generating the changelog as a pre-release hook.

## Prerequisites

- `cargo-release` — available via `nix develop`; non-nix install: `cargo install cargo-release`
- `git-cliff` — available via `nix develop`
- Active checkout on `main` with a clean working tree

## Pre-cut checklist

- CI is green on the commit being released
- Working tree is clean (`git status` shows nothing)
- On `main` branch (`allow-branch = ["main"]` enforces it)
- Recent commits reviewed; release level (patch / minor / major) determined

## Previewing pending changes

```bash
just changelog-preview
```

This runs `git cliff --unreleased` and prints the generated section to
stdout without modifying any files. Use it before cutting a release to
see what the next section will look like.

## Cut command

```
cargo release <level>
```

Where `<level>` is `patch`, `minor`, or `major`. `cargo-release` does these steps:

1. Bumps the version in `Cargo.toml` and `Cargo.lock`. No other version-bearing files exist.
2. Runs the pre-release hook [`contrib/changelog-hook`](../../contrib/changelog-hook), which prepends the new section to `CHANGELOG.md`:

   ```bash
   git-cliff --unreleased --tag "v${NEW_VERSION}" --prepend CHANGELOG.md
   ```

   - `--unreleased` processes only commits since the last tag.
   - `--tag` tells git-cliff to label those commits with the new
     version (the tag doesn't exist yet at this point).
   - `--prepend` inserts the new section above existing entries,
     preserving prior history exactly as written.

3. Commits the version bump and the `CHANGELOG.md` update, and creates the tag `vX.Y.Z` (`tag-prefix = "v"`). Commits and tags are not signed (`sign-commit = false`, `sign-tag = false`).

`push = false` means nothing is pushed automatically.

## Push policy

After reviewing the release commit and tag, the maintainer pushes manually:

```
git push --follow-tags
```

`push = false` and `publish = false` in `[package.metadata.release]` are intentional; publishing to crates.io is also manual.

TODO: confirm whether a GitHub release is created after the push (for example `gh release create vX.Y.Z --generate-notes`).

## Why no `[Unreleased]` in-tree?

`CHANGELOG.md` is generated at release time. The `[Unreleased]` section is **not**
maintained in-tree between releases — pending changes are viewed on
demand instead of being hand-edited per PR.

Maintaining a hand-edited `[Unreleased]` section creates merge conflicts
with concurrent PRs and adds a per-PR contributor task. For projects
without high contributor concurrency, regenerating from commit history
at release time is simpler and just as accurate, and `just
changelog-preview` covers the "what's pending?" use case on demand.

## Versioning notes

Hypomnema follows Semver. Versions are decided at cut time from merged history. Do not pre-assign versions to rounds or steps in the roadmap.

## Two-binary note

This crate ships two binaries (`hmnd` daemon and `hmn` CLI) from a single crate. A single `cargo release` command covers both. No per-binary release steps.
