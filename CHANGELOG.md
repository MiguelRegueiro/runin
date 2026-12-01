# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

- Added Nushell integration to change to the selected directory after a command exits.

## [0.5.0] - 2026-09-21

- Made `zoxide` the default directory source, with `fd` remaining available through configuration.
- Added native-style zoxide selection with frecency scores, directory previews, full history, and `~/…` paths.
- Improved fd selection with `~/…` paths and clearer fd-only configuration prompts.
- Fixed selecting `~` from the fd picker.
- Updated to Rust 2024, raised the minimum supported Rust version to 1.85, refreshed dependencies, and reduced release binary size.
- Added terminal launcher examples to the README.

## [0.4.0] - 2026-04-17

- Added `runin shell install`, `runin shell status`, `runin shell uninstall`, and `runin doctor` to make persistent directory changes easier to set up and verify.

## [0.3.0] - 2026-04-17

- Added shell integration via `runin init bash`, `runin init zsh`, and `runin init fish`.
- Added persistent directory changes after a command exits when shell integration is enabled.
- Added `cd_after_run = true` config, plus `--cd` / `--no-cd` one-run overrides.
- Added config controls: `runin config --cd-after-run` and `runin config --no-cd-after-run`.

## [0.2.2] - 2026-03-09

- Fixed a crash when `fzf` exited early after a selection and closed its stdin before directory streaming finished.
- Treat `BrokenPipe` from the `fzf` input pipe as normal early-exit behavior instead of a fatal error.

## [0.2.1] - 2026-03-04

- Improved first-run setup flow:
  - `runin` now launches interactive configuration automatically when no config file exists.
  - Non-interactive runs now fail fast with a clear instruction to run `runin config`.
  - `runin config` now guarantees config creation on first use, even when keeping defaults.
- Refined setup defaults and prompts:
  - `Search root` now displays the expanded home path (for example `/home/user/Documents`) instead of raw `$HOME/...`.
  - Default command is now `nvim .`.

## [0.2.0] - 2026-03-03

- Added hidden directory support controls:
  - Persistent config toggles via `runin config --include-hidden` / `--no-include-hidden`.
  - Added matching root toggles: `runin config --include-root` / `--no-include-root`.
  - One-run override via `-H, --hidden`.
  - Interactive config prompt includes `Include hidden paths (y/n)`.
- Improved config and runtime robustness:
  - Added `search_root` validation (must exist and be a directory) before running `fd`.
  - Improved `fd` failure errors with contextual details.
  - Tightened dependency checks to require successful `--version` execution.
  - Made home expansion safer by supporting start-only `$HOME`, `${HOME}`, and `~`.
- Improved CLI help output:
  - Added explicit clap color styling (cyan headers, green usage, yellow literals).
  - Refined help content and examples, including `runin -H`.
  - Kept custom usage/examples guidance in help footer.
- Refactored project layout for maintainability:
  - Moved runtime code into `src/lib.rs` with a thin `src/main.rs` entrypoint.
  - Split config persistence into `src/config.rs`.
  - Moved non-UI tests into `src/tests.rs`.
  - Removed temporary/editor artifacts and aligned code with rustfmt.

## [0.1.0] - 2026-03-03

- Initial public release.
- Fast project selection using `fd` piped into `fzf`.
- Command execution in selected directory via direct `exec`.
- Interactive `runin config` flow with three prompts:
  - `Search root [current]:`
  - `Default command [current]:`
- `Include root [y|n]:` toggle (default `false`) for showing `search_root` in the picker.
- Config persistence at `~/.config/runin/config.toml`.
- Runtime dependency checks for `fd` and `fzf` with clear install guidance.
- Basic tests for config roundtrip/parse errors and config UI input sanitization.
