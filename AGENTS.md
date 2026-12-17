# herdr-worktreeinclude

Herdr plugin (`kaizen.herdr-worktreeinclude`) that copies `.worktreeinclude`-selected gitignored files into newly created Git worktrees and exposes a Herdr action delegating canonical worktree creation to Kaizen's `kaizen-worktree.sh`. Built as a standalone prebuilt Rust binary so end users need only `git`, `curl`, and `tar`—no Rust, Node, or Python runtime.

## Tech Stack

- **Language:** Rust (edition 2021, crate `herdr-worktreeinclude` v0.3.0)
- **Crates:** `serde_json` 1, `tempfile` 3 (kept intentionally minimal)
- **Plugin Platform:** Herdr ≥ 0.7.0 (`herdr-plugin.toml`, macOS + Linux `x86_64`/`arm64`)
- **Release Profile:** `opt-level = "z"`, `lto = true`, `strip = true`
- **CI / Packaging:** GitHub Actions (`.github/workflows/ci.yml`, `release.yml`), `install-prebuilt.sh`

## Directory Map

- `src/main.rs` — CLI dispatcher (`on-worktree-created`, `apply [--dry-run]`, `create-kaizen-worktree [--harness NAME] [--slug SLUG]`)
- `src/lib.rs` — library entrypoint re-exporting `apply`, `git`, and `parse_event`
- `src/apply.rs` — `.worktreeinclude` evaluation, path safety checks, and non-destructive file copying
- `src/git.rs` — Git subprocess wrappers and linked-worktree root resolution
- `src/parse_event.rs` — parser for `HERDR_PLUGIN_EVENT_JSON`
- `src/kaizen.rs` — `create-kaizen-worktree` CLI parser and `kaizen-worktree.sh` + Herdr launcher
- `tests/apply_test.rs` — integration tests covering pattern matching, negation, safety guards, and copy behavior
- `herdr-plugin.toml` — Herdr manifest declaring `[[build]]`, `worktree.created` hook, and workspace actions (`apply`, `create`)
- `install-prebuilt.sh` — downloads platform archive from GitHub Releases and verifies SHA-256 into `bin/`
- `.github/workflows/` — `ci.yml` (`cargo test`), `release.yml` (4-target prebuilt release workflow), `auto-merge-agent.yml` (generated stub)

## Commands

- Test suite (CI gate): `cargo test`
- Build release binary: `cargo build --release`
- Stage binary for local `herdr plugin link`: `mkdir -p bin && cp target/release/herdr-worktreeinclude bin/`
- Test prebuilt installer locally: `bash install-prebuilt.sh`
- Dry-run manual copy: `./bin/herdr-worktreeinclude apply --dry-run`
- Inspect plugin runtime logs: `herdr plugin log list --plugin kaizen.herdr-worktreeinclude`

## Conventions

- Evaluate `.worktreeinclude` patterns via Git's own ignore engine in a temporary empty Git repo (`git ls-files --others --ignored --exclude-standard` + `git check-ignore --no-index`) so the source repo's `.gitignore` never overrides `.worktreeinclude` `!` negations.
- Keep `on-worktree-created` non-fatal on soft failures: log to stderr with the `worktreeinclude:` prefix and return exit `0` so Herdr worktree creation is never blocked. Return non-zero (`1`/`2`) from `apply` and `create-kaizen-worktree` on errors or bad args.
- Enforce safety defaults on every copy: never overwrite existing destination paths, never copy tracked files, reject absolute paths and `..` traversal, skip files inside other linked worktrees, and treat a missing `.worktreeinclude` as a clean no-op.
- Pass explicit argv slices to `std::process::Command`; avoid shell string interpolation.

## Workflow Rules

- Keep `version` synchronized in `Cargo.toml` and `herdr-plugin.toml`. Prebuilt binaries are published by pushing a matching `v<version>` tag (`.github/workflows/release.yml`).
- After editing Rust sources for a locally linked plugin, rebuild and copy `target/release/herdr-worktreeinclude` to `bin/`; re-link (`herdr plugin unlink` then `link`) whenever `herdr-plugin.toml` changes.
- See [README.md](README.md) and [herdr-plugin.toml](herdr-plugin.toml) for user-facing manifest and action details.

## Gotchas / Do-Not

- **`herdr plugin link` skips `[[build]]`:** Local links do not run `install-prebuilt.sh`; build and copy into `bin/herdr-worktreeinclude` before testing in Herdr.
- **Do not replace Git's temp-repo matcher with a custom globber:** Hand-rolled globs diverge from `.gitignore` semantics and break `!` negation rules.
- **Do not hand-edit `.github/workflows/auto-merge-agent.yml`:** It is a generated workflow-contract stub (`pnpm build:workflow-contract`).
- **Default Kaizen harness is `automation`:** `src/kaizen.rs` defaults `--harness` to `automation` because Herdr is a transport, not a coding harness; override with `--harness` / `KAIZEN_HERDR_HARNESS` and `--slug` / `KAIZEN_HERDR_WORKTREE_SLUG`.
- **Do not commit binaries:** `bin/` and `target/` are gitignored; release artifacts belong on GitHub Releases only.
