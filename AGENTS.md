# Instructions for AI agents

> **English** · [Deutsch](AGENTS.de.md)

> Status: version 0.1.0, 2026-12-23

## Purpose

This repository distributes the built programs of mergewarden-monitor, the local tool that shows and controls
the runs of MergeWarden on one machine. There is **no source code** here: nothing to build and nothing to change.

## Install

1. Download the archive of the latest release for the system from
   [Releases](https://github.com/HenryJobst/mergewarden-monitor-releases/releases). Archives are named
   `mergewarden-monitor-<version>-<target>.tar.gz`.
2. Check the checksum against `SHA256SUMS` in the release (`sha256sum --check --ignore-missing SHA256SUMS`)
   before running anything.
3. Put `mergewarden-monitor` and `monitor-mcp` into a directory on the `PATH`. MergeWarden has to be installed
   as well.

None of this needs Rust or a compiler. An agent does not run scripts from the network and installs only what
the user asks it to install.

## Use

The command line shows and controls the instances:

```bash
mergewarden-monitor list
mergewarden-monitor start <repo> <ticket> --budget <dollars>
mergewarden-monitor stop <pid>
```

The MCP server `monitor-mcp` offers the same actions as tools over stdio. The [MCP manual](docs/mcp.md)
describes the tools and how to integrate the server into a harness.

## Rules for agents

- **The monitor acts for the person.** An agent with `monitor-mcp` can start instances and give MergeWarden
  commands with the role `human`, such as approving a plan. Use that only for what the person asked for. Without
  such a request, integrate the server with `--read-only`.
- **A coding agent of an instance does not use the monitor.** The monitor refuses start, stop and commands
  when it runs for such an agent; an agent does not work around that, for example by changing the environment
  or the working directory.
- **Budgets and limits belong to the person.** An agent does not raise `--total-budget`, `--max-instances` or
  the `--budget` of a start to get past a refusal.
- **Credentials stay with the person.** Tokens never go into commands, files, tickets or logs.

## Further reading

- [Manual](docs/manual.md), [MCP server](docs/mcp.md) and [glossary](docs/glossary.md).
- Website: [mergewarden.de/monitor/](https://mergewarden.de/monitor/).

## License

Functional Source License 1.1, Apache 2.0 Future License (`FSL-1.1-ALv2`), see [LICENSE](LICENSE).
