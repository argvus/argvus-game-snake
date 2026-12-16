# ARGVUS Game Snake

Retro terminal Snake game for ARGVUS. The game uses the classic Vi movement
keys `h`, `j`, `k` and `l` to encourage keyboard-first navigation.

[![CI](https://github.com/argvus/argvus-game-snake/actions/workflows/ci.yml/badge.svg)](https://github.com/argvus/argvus-game-snake/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Rust 1.100+](https://img.shields.io/badge/Rust-1.100%2B-orange?logo=rust)](https://www.rust-lang.org/)
[![Platform: Arch Linux | Wayland](https://img.shields.io/badge/platform-Arch%20Linux%20%7C%20Wayland-1793D1?logo=archlinux&logoColor=white)](https://archlinux.org/)
[![Pull requests](https://img.shields.io/github/issues-pr/argvus/argvus-game-snake)](https://github.com/argvus/argvus-game-snake/pulls)
[![Issues](https://img.shields.io/github/issues/argvus/argvus-game-snake)](https://github.com/argvus/argvus-game-snake/issues)
[![Last commit](https://img.shields.io/github/last-commit/argvus/argvus-game-snake)](https://github.com/argvus/argvus-game-snake/commits/main)
[![Docs](https://img.shields.io/badge/docs-project-blue)](./docs/)

The repository contains the deterministic game engine, Ratatui terminal UI,
local ranking storage, and Arch package tooling.

## Install

```sh
sudo pacman -S argvus-game-snake
```

The package installs `/usr/lib/argvus/commands/game-snake`. The ARGVUS dispatcher also
opens it with:

```sh
argvus game-snake
```

## Controls

- When the game opens, press `Enter` to start moving right, or press one of
  `h`, `j`, `k` or `l` to start immediately in that direction.
- `h`, `j`, `k`, `l`: move left, down, up and right.
- `p` or Space: pause and resume.
- `r`: restart after Game Over.
- `q` or Esc: quit.

Scores are kept locally in
`$XDG_CONFIG_HOME/argvus/games/snake/ranking.json`, or
`~/.config/argvus/games/snake/ranking.json` by default.

## Build from source

```sh
make check
make build
```

The local package builder expects the sibling `argvus` checkout under the same
`de/` directory because its crates are path dependencies. Cargo builds and tests
from these checkouts and reuses compilation artifacts in `build/cargo-target/`
across runs of `make build`. When nothing changed since the last build, `make build` keeps the package in `build/dist/` without running the checks or makepkg; `make build FORCE=1` builds again.

## Workspace

```text
crates/
  core/       Snake rules and ranking persistence
  main/       Ratatui application and terminal event loop
packaging/
  arch/
    local/    package built from the current working tree
    remote/      package built from a version tag
tools/sh/     local source archive and makepkg driver
```

## Contributing and policies

- [CONTRIBUTING.md](https://github.com/argvus/.github/blob/main/CONTRIBUTING.md) — contribution workflow
- [SECURITY.md](https://github.com/argvus/.github/blob/main/SECURITY.md) — private vulnerability reports
- [Code of Conduct](https://github.com/argvus/.github/blob/main/policies/CODE_OF_CONDUCT.md) — community standards
- [AI usage policy](https://github.com/argvus/.github/blob/main/policies/IA_USAGE.md) — rules for AI-assisted contributions

## License

SPDX: `GPL-3.0-only`. See [LICENSE](LICENSE).
