# runin

[![CI](https://github.com/MiguelRegueiro/runin/actions/workflows/ci.yml/badge.svg)](https://github.com/MiguelRegueiro/runin/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/runin.svg)](https://crates.io/crates/runin)

Pick a directory and run a command inside it.

## Install

Runin needs `fzf` and either `zoxide` (the default) or `fd` on your `PATH`.

```bash
cargo install runin
```

If you use zoxide, set it up in your shell so it can learn which directories you visit. [Zoxide setup](https://github.com/ajeetdsouza/zoxide#installation)

## Usage

```bash
runin          # Run your default command
runin nvim .   # Start Neovim in the selected directory
```

The first interactive run opens setup. Choose `fd` there if you want to search under a specific folder. Use `runin config` to change your preferences later.

To have your shell stay in the selected directory after the command exits, install shell integration for bash, zsh, fish, or Nushell.

```bash
runin shell install
```

Use `runin shell install nu` if `$SHELL` points to a different shell. Restart your shell to activate the integration. Use `runin --no-cd` to skip the directory change for one run.

See `runin --help` for more options or run `runin doctor` to check your setup.

[MIT license](LICENSE) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md)
