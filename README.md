# mergewarden-monitor: programs

> **English** · [Deutsch](README.de.md)

> Status: version 0.1.0, 2026-12-23

<!-- badges:start -->
[![AI cost: about USD 530](https://img.shields.io/badge/AI_cost-about_USD_530-blue)](docs/effort.md) [![Tests: 1223](https://img.shields.io/badge/Tests-1223-brightgreen)](docs/effort.md) [![Coverage: 93.9 %](https://img.shields.io/badge/Coverage-93.9_%25-brightgreen)](docs/effort.md) [![Downloads: no release yet](https://img.shields.io/badge/Downloads-no_release_yet-blue)](docs/effort.md)
<!-- badges:end -->

mergewarden-monitor shows the runs of [MergeWarden](https://mergewarden.de) on one machine and controls them.
It reads the runs of all repositories below one root directory, starts and stops several MergeWarden instances in
worktrees of their own, keeps a limit and a budget over all of them, and offers the same actions through a
dashboard, a command line and an MCP server. The website lives at
[mergewarden.de/monitor/](https://mergewarden.de/monitor/).

This repository holds only what belongs to downloading and using the monitor: the built programs, their
checksums, the license notices and the documentation. The source code lives in another, non-public repository.

## Contents of a release

Each release under [Releases](https://github.com/HenryJobst/mergewarden-monitor-releases/releases) has one
archive per platform (Linux x86_64, Linux aarch64, macOS aarch64) with:

- `mergewarden-monitor`: dashboard and command line,
- `monitor-mcp`: the MCP server,
- the `LICENSE` and the license notices of the libraries used (`NOTICE`).

`SHA256SUMS` in the release holds the checksums of all archives.

## Install

1. Download the archive for your system and check it: `sha256sum --check --ignore-missing SHA256SUMS`.
2. Put `mergewarden-monitor` and `monitor-mcp` into a directory on the `PATH`.
3. Install MergeWarden as well; the monitor starts `mergewarden` and reads its runs.
4. Start the dashboard: `mergewarden-monitor serve --root ~/code`, then open `http://127.0.0.1:8080`.

## Compatibility

The monitor reads the run format that MergeWarden writes and refuses a version it does not know, with the path
and the version. The section of each release in the [changelog](CHANGELOG.md) names the version of the run
format and the MergeWarden versions that write it.

## Documentation

- [Manual](docs/manual.md): start, root directory, instances, parallel operation and the command line.
- [MCP server](docs/mcp.md): tools, results and how to integrate `monitor-mcp` into a harness.
- [Glossary](docs/glossary.md): the terms of the monitor.
- [AGENTS.md](AGENTS.md): instructions for AI agents that use the monitor.
- [Security](SECURITY.md): supported versions, how to report a vulnerability, threat model.

## License

Functional Source License 1.1, Apache 2.0 Future License (`FSL-1.1-ALv2`), see [LICENSE](LICENSE). Whoever
passes the monitor on includes the license text.
