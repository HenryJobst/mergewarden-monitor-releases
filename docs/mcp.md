# MCP server

> **English** · [Deutsch](mcp.de.md)

> Status: version 0.1.0, 2026-12-23

`monitor-mcp` lets an agent operate mergewarden for the person over the Model Context Protocol, without
starting the command line as a subprocess and without reading text output. It is the second program of the
composition root and calls the same use cases as `mergewarden-monitor` (ADR 261206-215833,
ADR 261207-211852).

## What the server is

The monitor is the stand-in of the person. Whatever the person does at the terminal with mergewarden, the server
can do on request of an agent: start instances, watch and stop them, and give short commands such as
`approve-plan` or `finish` with the role `human`. The server has no role of its own and no option `--role`; the
role belongs to each single mergewarden call, and mergewarden checks its rights. No tool parameter changes who
the server is (HEX-11).

This means: an agent that has `monitor-mcp` can approve plans and finish runs. Only integrate the server for an
agent that is meant to do so. Give an agent that should only watch `--read-only`, and one that should do part of it
only the [rights](#rights) for that part.

A coding agent of an instance never acts through the monitor: it gives no human command (FI-05) and takes no
other role than its own (HEX-11). When the server runs under such an agent, it refuses `start_instance`,
`stop_instance` and `run_mergewarden` (reason `coding_agent`); the reading tools work. It knows this from
`MERGEWARDEN_ROLE`, which mergewarden sets for the harness of `mergewarden agent` to the agent's role, and from a
working directory in the worktrees of the instances. A person who starts the server from such a worktree is
refused in the same way and starts it elsewhere.

## Start

```
monitor-mcp [--read-only | --rights <list>] [--root <dir>] [--lang de|en] [--state-dir <dir>]
            [--stall-minutes <minutes>] [--max-instances <n>] [--total-budget <dollars>]
            [--claude-projects <directory>] [--allowed-root <dir>]... [--allowed-harness <name>]...
```

The server speaks JSON-RPC over stdin and stdout (stdio transport, official Rust SDK `rmcp`); there is no HTTP
transport. It ends when the client closes stdin.

| Option | Meaning |
| --- | --- |
| `--rights <list>` | the [rights](#rights) of the server, a comma-separated list such as `read,start,run:developer`; without it every right is granted; an unknown right ends the start |
| `--read-only` | short for `--rights read`; reading tools work and the others are not offered; it cannot be combined with `--rights` |
| `--root`, `--lang`, `--state-dir`, `--stall-minutes` | as for the command line, see the [manual](manual.md) |
| `--allowed-root <dir>` | limits `start_instance` and `run_mergewarden` to repos below this directory; repeatable, or `MERGEWARDEN_MONITOR_ALLOWED_ROOTS` as a list separated as `PATH` is. The directory has to exist. A repo outside, one that does not exist, a link that leads out, and one whose top level or git directory (as `git rev-parse` reports it, so also a `.git` file that points elsewhere) lies outside are refused with the reason `not_allowed` and the path, before anything starts. The refused path is not used again: the server starts and runs in the resolved path, and a waiting start carries the roots and harnesses of the server that queued it, and every process that works it off holds to them as well as to its own (`serve` checks them, the command line leaves such a start in the queue); it stays in the queue if this server may not start it. Only these arguments and this variable count: no file in a repo can raise the limit. Without a root nothing is limited |
| `--allowed-harness <name>` | limits the `harness` of `start_instance` for an agent to `claude-code` or `opencode`; repeatable, or `MERGEWARDEN_MONITOR_ALLOWED_HARNESSES` separated by commas. Another harness is refused with the reason `not_allowed`; the default `claude-code` counts as a harness too. Without one nothing is limited |
| `--claude-projects <directory>` | where Claude Code transcripts are searched; a session carries `input_tokens`, `output_tokens`, `cache_write_tokens` and `cache_read_tokens`, see the [manual](manual.md); the counts are those of the worktree, so every process of one run carries the same ones and they must not be added up |
| `--max-instances`, `--total-budget` | limit and budget of the [parallel operation](manual.md#parallel-operation) for every instance that `start_instance` starts; no field of a tool changes them |

The environment variables of the command line apply as well (`MERGEWARDEN_MONITOR_ROOT`,
`MERGEWARDEN_MONITOR_LANG`, `MERGEWARDEN_MONITOR_STATE_DIR`, `MERGEWARDEN_MONITOR_MAX_INSTANCES`, …). An
unknown option ends the program with exit code 2; `--role` is refused with the hint that the role belongs to
each call.

## Rights

The rights are fixed when the server starts, and no tool changes them (HEX-11). Without `--rights` the server has
all of them.

| Right | Allows |
| --- | --- |
| `read` | `list_instances`, `instance_status`, `tail_instance` and `snapshot`; every server has it, even when the list does not name it |
| `start` | `start_instance` |
| `stop` | `stop_instance` |
| `run:<role>` | `run_mergewarden` with this role (`analyst`, `developer`, `reviewer`, `tester` or `human`); the right belongs to the role of the call, so `run:developer` does not allow a command as `human` |

A tool that no right opens is not in `tools/list`, so the agent does not see it and its definition stays out of
the context. A call that the rights do not cover is refused with `reason.kind` `missing_right`, and the message
names the right that is missing, such as `run:human`. The rights do not change who the server is: the role still
belongs to each call, and mergewarden still checks what the role may do. `start_instance` needs only `start`,
whatever role it is given, since mergewarden refuses `human` for an agent and a broker itself. The rights limit what
the server does; which repos it may start in is not limited by them.

## Results

Every tool answers with text in the language of the server and with `structuredContent`, whose field `state`
says what happened:

| `state` | Meaning |
| --- | --- |
| `ok` | the tool did its work |
| `queued` | the start waits in the queue at `position` |
| `rejected` | the call was refused and nothing happened; `reason.kind` is `invalid`, `missing_right`, `coding_agent`, `unknown_instance`, `duplicate` or `over_budget`, `reason.message` says why |
| `failed` | mergewarden ran and did not succeed (`run_mergewarden`); exit code and output are included |
| `error` | a port failed, such as an unreadable register, or mergewarden refused a start at once; `reason.message` then holds its exit code and last lines |

`rejected`, `failed` and `error` also set `isError`. An unknown field in the arguments is a protocol error
that names the field. Like every call of the command line, every tool except a read-only server first starts
the waiting starts once a place is free; what fails there comes back in `warnings`.

## Tools

| Tool | Arguments | What it does |
| --- | --- | --- |
| `list_instances` | none | the instances (pid, ticket, state, worktree), the waiting starts and the capacity |
| `instance_status` | `pid` | one instance with its run (phase, reworks, escalation, pull request) and session |
| `start_instance` | `repo`, `ticket`, `role`, optional `kind` (`agent` or `broker`), for an agent `budget` (dollars) and optional `time_limit` (minutes) and `harness` | starts `mergewarden agent` or `mergewarden broker start` in the worktree of the ticket; over the limit the start waits, over the budget or for a ticket that runs it is refused |
| `stop_instance` | `pid` | stops an instance: TERM first, KILL after the grace period |
| `tail_instance` | `pid`, optional `lines` (20) | the last lines of the output of an instance |
| `snapshot` | none | instances with run and session, waiting starts, capacity and what could not be read |
| `run_mergewarden` | `repo`, `ticket`, `command`, `role`, optional `args` and `timeout_minutes` (30) | runs `mergewarden --role <role> <command> <args>` in the worktree of the ticket and returns `exit_code`, `stdout`, `stderr` and `timed_out` |

`role` is one of `analyst`, `developer`, `reviewer`, `tester` and `human`. `run_mergewarden` refuses `agent`
and `broker`, which `start_instance` starts, and the arguments `--role`, `--lang`, `--project`, `--state-file`,
`--rules-dir` and `--config-branch`: the monitor sets role and language, and the command stays in the worktree
of its ticket. For the same reason it never passes `MERGEWARDEN_ROLE`, `MERGEWARDEN_PROJECT`,
`MERGEWARDEN_STATE_FILE`, `MERGEWARDEN_RULES_DIR` or `MERGEWARDEN_BASE_BRANCH` from its own environment on.

The `state` of an instance is `starting`, `running`, `awaiting_approval`, `stalled`, `finished` (ended regularly;
this says nothing about tests or review), `paused` (the agent stopped at a gate and waits for you),
`limit_reached` (a limit is used up), `crashed`, `stopped` or `killed`. The manual says when each one applies
("States").

mergewarden refuses `human` for `agent` and `broker start` itself. A start waits one second: when mergewarden
fails within it, `start_instance` answers `error` with mergewarden's exit code and last lines instead of an
instance.

Limit and budget count instances. A command of `run_mergewarden` that runs programs itself, such as `test` or
`mutate`, is no instance and does not count against them.

A typical pass of a ticket:

1. `run_mergewarden` with `command: "start"` and `role: "developer"` creates the run in the worktree.
2. `start_instance` with `kind: "agent"` and `role: "developer"` lets the coding agent plan.
3. `run_mergewarden` with `command: "approve-plan"` and `role: "human"` approves the plan.
4. `start_instance` with `kind: "broker"` holds the token while the agent publishes the merge request.
5. `run_mergewarden` with `command: "finish"` and `role: "human"` finishes the run.

## Integration

The integration into a harness decides which agent may act for the person. It belongs to APPROVAL-02: a change
of `opencode.json`, `.claude/settings.json` or `.mcp.json` needs a human approval. This repository does not
integrate `monitor-mcp` itself. A configuration in the project is also present in every worktree of an
instance; the monitor then refuses start, stop and commands for the coding agent there, but a configuration of the user
(outside the repository) keeps the server away from coding agents altogether.

**opencode** (`opencode.json`):

```json
{
  "mcp": {
    "monitor": {
      "type": "local",
      "command": ["monitor-mcp", "--lang", "en"],
      "enabled": true
    }
  }
}
```

**Claude Code**: the server is declared in `.mcp.json` of the project and allowed in `.claude/settings.json`.

```json
{
  "mcpServers": {
    "monitor": {
      "command": "monitor-mcp",
      "args": ["--lang", "en"]
    }
  }
}
```

```json
{
  "enabledMcpjsonServers": ["monitor"],
  "permissions": {
    "allow": ["mcp__monitor__list_instances", "mcp__monitor__instance_status", "mcp__monitor__snapshot"]
  }
}
```

Allow the tools that start, stop or give commands only for an agent that is meant to act for the person; for an
observer, add `--read-only` to the command.
