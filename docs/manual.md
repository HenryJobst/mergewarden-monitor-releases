# Manual

> **English** · [Deutsch](manual.de.md)

> Status: version 0.1.0, 2026-12-23

mergewarden-monitor watches the runs of mergewarden on one
machine, and starts and stops mergewarden instances. This manual describes what the program does
today. Every ticket that changes how it is operated also updates this manual (rule DOC-01).

## Build

The toolchain comes from `rust-toolchain.toml`. The binary embeds the frontend, so build the frontend first:

```
npm --prefix frontend ci
npm --prefix frontend run build
cargo build --release -p mergewarden-monitor
```

The binary is `target/release/mergewarden-monitor`. The local quality gate is `cargo xtask ci`; see
docs/tools.md for the tools it needs. With `--version` alone, `mergewarden-monitor` and
`monitor-mcp` print the program and its version.

## Release

Each release is an archive per platform (Linux x86_64, Linux aarch64, macOS aarch64) in the public repository
[mergewarden-monitor-releases](https://github.com/HenryJobst/mergewarden-monitor-releases/releases):
`mergewarden-monitor-<version>-<platform>.tar.gz` with `mergewarden-monitor` (frontend embedded), `monitor-mcp`,
`LICENSE` and `NOTICE`, the license notices of the libraries used. `SHA256SUMS` in the release holds the
checksums of all archives:

```
sha256sum --check --ignore-missing SHA256SUMS
tar -xzf mergewarden-monitor-<version>-<platform>.tar.gz
mergewarden-monitor-<version>-<platform>/mergewarden-monitor --version
```

The Linux programs need glibc 2.31 or later. A release is made from a tag `v<version>` that names the version in
`Cargo.toml`; the jobs, the tokens and their renewal are described in the
architecture, chapter 7.

## Start

```
mergewarden-monitor serve [--root <directory>] [--lang de|en] [--state-dir <directory>] [--stall-minutes <minutes>]
                          [--max-instances <n>] [--total-budget <dollars>]
                          [--claude-projects <directory>] [--allow-host <host>]...
```

`serve` starts the dashboard server; without a subcommand the program prints its help (see
[Command line interface](#command-line-interface)). The server first checks the runs below the root directory (see below). Then it serves the dashboard on
`http://127.0.0.1:8080` until it is stopped with Ctrl-C. Address and port are fixed for now.

A page in your browser must not reach the dashboard behind your back (#65). The server therefore answers only requests
whose `Host` header names the address it is bound to, `localhost`, `127.0.0.1` or `[::1]`, on every path; any other
host gets status 421. Behind a proxy or under a further name of the machine, such as its MagicDNS name, start `serve`
with `--allow-host <host>` (repeatable; a name or an address without scheme, port and path). A request that changes
something (every method but `GET` and `HEAD`) and a WebSocket upgrade are refused with status 403 when their `Origin`
header names another host; without that header they pass. The port plays no part. This is no sign-in: whoever reaches
the port reads the dashboard.

The dashboard
shows the section "Waits for you" above the task list: every run that waits for a plan approval, a code approval
or a decision after an escalation, the oldest wait first, with the ticket (a link to `/tasks/<process>`), the kind
(`plan approval`, `code approval` or `escalation`), the time the wait began and the text to decide on (the plan
file, the link of the merge request or the cause of the escalation). It applies the same rule as the command
`waiting`, so a run that waits for nothing human does not appear; a run that starts or stops waiting appears or
disappears within the polling interval, without a reload. The section only shows; acting on an entry is not part of
it. A run in the phase `merge-request` whose merge request the host reports as merged shows the kind `merged unfinished`
("merged, run not finished") instead of `code approval`: nobody has to look at the code any more, somebody has to finish
the run (#141, ADR 261222-113557). The console asks the host through `glab`
(GitLab) or `gh` (GitHub), which have to be installed and signed in or get their token from the monitor's host tokens;
only `github.com`, `gitlab.com` and the hosts named in `MERGEWARDEN_MONITOR_MERGE_HOSTS` (comma-separated `gitlab:HOST` or `github:HOST`, without scheme; a host belongs to one forge)
are asked, because the address comes from a file in the worktree and the programs send their token to any host; without the program, with a failing call or after 5 seconds the state stays unknown and the run is listed as before.
The CLI command `waiting` and `monitor-mcp` do not ask the host. When the wait is for `finish` and the plan approval of
the run is older than 86 400 seconds (the limit of mergewarden, henry/mergewarden#263), the run page names that cause
and shows no command (#142). Below it stands the task list: one row per instance with ticket (a link to `/tasks/<process>`), phase, state, approval
(`approved`, `awaiting` or `none`), last activity (the time the run entered its phase) and the total input and
output tokens of its sessions; a dash stands where there is no run or session. A phase change shows up in the list
within the polling interval, without a reload. A click on the ticket opens the detail view `/tasks/<process>`
(it also works after a reload): the phase transitions and the approval of the plan in order of time with their
timestamps, the escalation with its causes, the answers to questions, and the four token counts. Texts of
escalations and answers are shown in plain text, without redaction. A new transition of a running task appears
in this view within the polling interval, without a reload; an unknown task is reported as not found. It reads `/api/snapshot` once and asks
`/api/updates?after=<n>` every 2 seconds for what changed; both answer with JSON in the field names of
`--json`. Until `serve` has taken its first snapshot both answer with status 503. An `after` that is not a number is answered with status 400, an `after` older than the buffer with a
new snapshot. While the frontend is developed, `npm --prefix frontend run dev` serves it with a proxy of `/api`
to `127.0.0.1:8080`, so a running `serve` supplies the data.

## Web interface

The dashboard follows DESIGN.md (#86). A dark header bar carries the name "mergewarden monitor",
the tabs "Console" (the start page), "Waits for you" and "Runs", and the language switch on the right. "Waits for you"
(`/#waiting`) opens
with one summary line that counts what waits ("2 things wait for you") above the table of the entries; "Runs"
shows the task list, and a click on a ticket opens the detail page `/tasks/<process>`. The tab "Runs" has the
address `/#runs`. Where the task list is wider than the window, it scrolls sideways inside its own area, which
the keyboard reaches. Likewise the table of "Waits for you" scrolls sideways inside its own area where it is wider
than the window, and the keyboard reaches it. The detail page also shows the phase chain of the run, each phase with a symbol and a text, the
current one marked, who or what the run waits for (`waiting_for`) and the next step, and below it the steps of the
humans and the agents, each with its actor. All of this comes from `mergewarden status --json`: the dashboard
derives no phase state, actor or waiting reason itself, and the "Waits for you" list follows `waiting_for` of
that report. The monitor asks for the report only when `run.json` or `log.jsonl` of a run changed, and
needs the installed `mergewarden` for it. A report in a newer format is read as far as it fits and the page says
that the display may be incomplete; a code the language files do not know appears with its raw name and the mark
"unknown". This holds for the actions of the steps, the next step and the escalation cause as well. Free text of the
run (the reason of a step, the causes of an escalation and the answers) is not translated and stands as a quotation
in quotation marks. When the report of a run fails, the run stays in the lists with its basic data (phase, approval, the
phase transitions of the log), and the page names the error at the run; only the phase chain, the actors and the
waiting reason are missing.

The tab "Console" (`/` or `/#console`), which the dashboard opens with, shows the frame of the run console (#109, part 1 of 6): below the header bar
(48 px) three docked columns, the queue (360 px), the run and the inspector (340 px), and at the bottom the
status bar (28 px). The queue (#110, part 2 of 6) lists the runs in three groups, as the server sorts them: "Waits for you" (the
oldest wait first), "Running" and "Ended today" (the newest first; the day is the local day of the machine that
runs the monitor). Each run shows its ticket and a status mark made of a symbol and a text: "●" Waiting, "▶" Running,
"✓" Finished; an ended run whose agent paused at a gate or used up its limit shows "!" with "Waiting for you" or
"Limit used up", another one that did not finish cleanly shows "?" and the raw name of its state. The first waiting run
is pre-selected, else the first running one; if there is neither, a text says so. The run column (#111, part 3 of 6)
shows the pre-selected run: its ticket, the phase chain, the box "Zu entscheiden" and the steps (the same list as
on the page of the run). The box appears while the run waits for a person and shows what is to be done and the
command the server builds for it, for example `mergewarden-monitor run <repo> <ticket> approve-plan --role human`
(`confirm-merge-ready` for a hold, `finish` for the code approval, `answer` with the placeholder `-- "<answer>"`
for the text of an answer); a kind of wait the server does not know shows its raw name and no command. The box
holds no control: the monitor shows the command and does not run it. The inspector shows the key figures of the
run as a definition list, the wait reason and the next step first, then the processes and the tokens; without a
report it shows phase, state, processes and tokens from the basic data, and the wait reason, the next step and the
approval show "–". The keys and the address (#113, part 5 of 6): arrow up and arrow down choose the previous and the next run in the order of the queue
(they stop at both ends), arrow left and arrow right move the focus between the three columns (the first press
focuses the queue); the focused column has a visible ring. The keys are left alone while the focus is in an input
field, a select list or an editable element, and while Ctrl, Alt, Meta or Shift is held. The status bar names the
keys. The chosen run stands in the address as `/#console/<process>`; a link with that address chooses the run, and
an address with an unknown process falls back to the pre-selected run. The other tabs stay as they are.
Below 60 rem (#114, part 6 of 6) the console shows one column: the buttons "Queue", "Run" and "Inspector" switch
between the views, and it starts with the run. There each entry of the queue is a button; a click on it, or arrow up
and arrow down with the focus in the queue, chooses the run and opens its view. Arrow left and arrow right switch
the view together with the focus.
The status bar (#112, part 4 of 6) shows, as text, "n of m slots in use" (a run that waits for you holds no slot while its process has ended, so the bar may show
fewer slots than the queue shows waiting runs; #143) and the number of starts that wait for a
slot, both as the server reports them, and the time of the last successful poll (UTC). If the last poll failed or the
last successful one is older than six seconds, the hint "Stale data" appears next to it; before the first
successful poll it says that there is none yet. The bar is a live region (`role="status"`), so a screen reader
announces a change. It names no keys: the keyboard control follows in part 5 (#113).
A slot is held by an instance the monitor started and whose mergewarden process has not ended. A run that waits
for a person at a gate holds none, as its process has ended; a process that someone started outside the monitor, for
example by hand in a terminal, is not in the register and holds none either, however much it works in the run
directory (#151).
The measures are the variables `--size-header`, `--size-queue`, `--size-inspector` and `--size-status` of DESIGN.md.

Every text is in German and in English. The language follows the browser (German for a browser in German,
English otherwise); the buttons "Deutsch" and "English" in the header bar switch it, and the browser remembers
the choice. The texts live in `frontend/src/locales/de.json` and `en.json`, the colours, fonts and spacings as
named variables in `frontend/src/styles/variables.css`; a new value is added to DESIGN.md first. All controls
work by keyboard and show a focus ring in the accent colour.

## Root directory

The monitor looks for observable repositories below one root directory: the directory itself and its direct
subdirectories. A repository counts when it has a `.mergewarden/` directory. The root comes from, in this
order:

1. `--root <directory>` or `--root=<directory>` on the command line,
2. the environment variable `MERGEWARDEN_MONITOR_ROOT`, where an empty value counts as not set,
3. the current directory.

`--root` without a value, with an empty value, or followed by another option instead of a value, is an error.
The program then stops before it starts the server.

## Format check at start

At start the monitor reads the key `format` of every readable `run.json` below the root (port `FormatCheck`,
use case `CheckFormats`). It understands only format version 13, which mergewarden 0.1.1 writes from commit
`49c8a1ed` on; every other version, 10 to 12 included, is not read. Such a run is an error with its path and
version in `list`, `watch` and the dashboard as well.

- All runs have version 13, or there are no runs: the monitor starts without a message.
- Some runs have another version or none: the monitor starts and prints one warning per run on stderr, with
  the path, the version found and the version expected, for example
  `warning: …/run.json: format version 10 is not read (expected: 13)`.
- No run has version 13: the monitor refuses to start and lists every run with its version.

Texts of the program without a language file are English: these messages, the start errors and the read errors
of the runs. Only the dashboard, the text output of the CLI and `monitor-mcp` run through language files and
stay in German and English.

## Compatibility with mergewarden

The monitor reads the run format that mergewarden writes. Which version of the format a release of the monitor
reads, and which mergewarden versions write it, is in the section of that release in the changelog
([CHANGELOG.md](../CHANGELOG.md)); there is no table of its own.

## What the monitor reads

Per run it reads `run.json` (the state) and `log.jsonl` (the log with the phase transitions) in
`.mergewarden/runs/<ticket>/`. The format is described in
docs/formats/mergewarden-run.md. Keys of `run.json` that the monitor does not know,
such as `plan_remarks` of a returned plan, are ignored; the run is shown as usual.

The monitor never writes to these files. It does not lock them, does not create files next to them and does
not touch `run.lock`. A run that mergewarden is writing at that moment is no error: a log line that is still
being written is left out, and a run directory that is still being created is skipped. A missing, unreadable
or broken file is an error with its path for that one run; the other runs are still read.

The sessions of OpenCode come from its database `~/.local/share/opencode/opencode.db` (port `SessionLog`,
adapter `OpenCodeStore`; not wired into the dashboard yet). This needs the program `sqlite3` on the `PATH`. The
monitor opens the database with `sqlite3 -readonly`, runs one `SELECT` and waits up to five seconds on a busy
database; it writes, locks and caches nothing, and it reads the files `opencode.db-wal` and `opencode.db-shm`
as OpenCode leaves them, so a running OpenCode causes no error. A missing file or a file that is no database is
an error with its path. Session titles and directories are data: the monitor only compares them with a task id.

## Instances

The monitor can start mergewarden instances, watch them and stop them (port `InstanceControl`, use cases
`StartInstance`, `StopInstance` and `ReadOutput`). The command line (#24) offers this, see below; the MCP server follows in #25.
The settings below are already checked at start: an invalid value stops the program before the server starts.

**Start.** An instance is a long-running mergewarden process. A coding agent runs
`mergewarden --lang <language> agent <ticket> --role <role> --non-interactive --time-limit <minutes> --harness
<harness> --budget <dollars>` and, when `--max-reviews <n>` is given, `--max-reviews <n>`, a broker alone (`--kind broker`) runs `mergewarden --lang <language> broker start
<ticket> --role <role>`. Both run in a worktree of the repository as working directory (see
[Parallel operation](#parallel-operation)), without a shell and in a process group of their own, so they keep
running when the monitor ends. The inputs are checked first: the role is `analyst`, `developer`, `reviewer`,
`tester` or `human`, the ticket reference has 1 to 200 characters from letters, digits and `._:/#@+-` and does
not start with `-`, the time limit lies between 1 and 1440 minutes, and the repository must be a directory.
mergewarden itself checks the rights of the role; it refuses `human` for `agent` and `broker start` (its ADR
261122-104410). A start waits one second: when mergewarden fails within it, the start fails with its exit
code and last lines of output as the reason. An agent that already ends as `Paused`, `LimitReached` or `Finished`
(see "States") is registered instead.

**Run and ticket reference.** The monitor guides and does not create a run (#52): `mergewarden agent` needs an
existing run, and the one way to create it is `mergewarden-monitor run <repo> <ticket> start`, which runs
`mergewarden start` in the worktree of the ticket and leaves the checkout of the repository on its branch. When
mergewarden refuses a start and the worktree holds no run of the ticket, the message ends with that command and
the full reference of the ticket. The ticket is a full reference such as `local:38` or
`gitlab:host/project#38`. A bare number such as `38` is refused by `start` and `run` before a process starts,
because mergewarden would read it as `local:38` and miss the issue of the host; the message names both forms.
The short form `#38` is resolved through the remote `origin` of the repository to the full reference
(`gitlab:host/project#38`, or `github:owner/repo#38` for `github.com`) before the worktree is named, so `#38` and
the full reference work in the same worktree and call mergewarden with the full reference. A `#38` is refused,
with the full form in the message, when the repository has no usable `origin`, or when a worktree of the short
form `#38` already exists; the monitor never creates a second worktree for it.

**Commands for the person.** The monitor acts for the person (ADR 261207-211852).
Short mergewarden commands such as `start`, `approve-plan`, `open-mr` or `finish` run with
`mergewarden-monitor run` or the MCP tool `run_mergewarden` as `mergewarden --lang <language> --role <role>
<command> <arguments>` in the worktree of the ticket, without a shell and with an empty stdin. The role comes
from the call and never from `MERGEWARDEN_ROLE`; an argument may not be `--role`, `--lang`, `--project`,
`--state-file`, `--rules-dir` or `--config-branch`, and the monitor passes none of `MERGEWARDEN_ROLE`,
`MERGEWARDEN_PROJECT`, `MERGEWARDEN_STATE_FILE`, `MERGEWARDEN_RULES_DIR` and `MERGEWARDEN_BASE_BRANCH` on, so
the command stays in the worktree of its ticket. At its time limit (30 minutes unless given) the command gets
TERM and, after the grace period, KILL; its output comes back with the last 64 KiB of stdout and of stderr.
Approvals stay with mergewarden: the monitor gives the command, mergewarden checks and records it.

**Host tokens.** An agent of the same user can read `/proc/<pid>/environ` of the monitor. So `mergewarden-monitor`
takes every variable whose name ends in `_TOKEN`, `_SECRET`, `_PASSWORD` or `_KEY` out of its environment at start: it
starts itself again in place
(same process ID, same arguments) without them and receives them on its stdin, which no subcommand of it reads. The
supervisor of an instance shows none either: it gets them on its stdin, too, and only the call of the instance (and
the short commands above) receives them, so instances keep their access to the host. The query for the report of a run
(`mergewarden status --json`) reads the files of the run and no host: it gets no token and shows none in its
environment. Which variables count is
decided by the name alone: the pattern `*_TOKEN`, which mergewarden strips from its own launcher, and the endings
`_SECRET` and `_PASSWORD`, which name a secret as clearly (#136), and `_KEY` (#145). A variable with one of these
endings that is no host token is treated the same way and still reaches the launcher, so no start loses a variable;
any other variable (a `MONITOR_*` setting) is not touched. The login variable of a harness, such as
`ANTHROPIC_API_KEY`, ends in `_KEY` and still reaches the agent: the source of mergewarden shows that the launcher
call hands it on and that the agent inherits the environment of the launcher without the host access variables, which
do not include it. The re-execution needs Linux
or macOS; elsewhere the monitor keeps the tokens in its environment. Only Linux shows the effect in
`/proc/<pid>/environ`, and the tests read it there; on macOS `ps eww` reads the environment of the start, so the
effect is the same but not under test. `monitor-mcp` is not started again, because its stdin is the protocol
channel; it holds the variables it was given, so give it none that an agent must not read. In a Kubernetes control
pod, tokens from a Secret as environment variables are taken out of the monitor the same way; a mounted file is not
touched, and the monitor reads no token from files
(ADR 261219-100000).

A coding agent of an instance never acts through the monitor: it gives no human command (FI-05) and takes no
other role than its own (HEX-11). When `MERGEWARDEN_ROLE` names an agent role (mergewarden sets it for the
harness of `mergewarden agent`) or the working directory lies in the worktrees, the monitor runs for such an
agent and refuses `start`, `stop` and `run`; `list`, `status` and `tail` work. A person who calls the monitor
from a worktree of an instance is refused in the same way and calls it from another directory.

**Language.** The language of the instances is a setting of the monitor, from, in this order:

1. `--lang de`, `--lang en` or `--lang=<language>` on the command line,
2. the environment variable `MERGEWARDEN_MONITOR_LANG`,
3. German (`de`).

The monitor passes it on every start as `--lang` and also sets `MERGEWARDEN_LANG` for the instance, so the MCP
server the instance's agent starts speaks the same language. `LANG`, `LC_ALL` and a `MERGEWARDEN_LANG` of the
monitor's own environment have no influence. Another value than `de` or `en` is an error.

**Register and output.** The monitor keeps a register of its instances in `instances.json` (process ID, start
time, repository, worktree, ticket, budget, run directory, final state) and writes the output (stdout and stderr) of each instance
to a file below `output/`, both in the state directory, never in an observed repository. The state directory
comes from `--state-dir <directory>`, else `MERGEWARDEN_MONITOR_STATE_DIR`, else `mergewarden-monitor` in
`XDG_STATE_HOME`, else `.local/state/mergewarden-monitor` in `HOME`. After a restart the monitor finds its
instances again in the register. The output can be read as its last lines or from an offset on, which is how it is
followed.

Only the parent of a process learns its exit status, and `start` ends long before the agent does. The monitor
therefore starts every instance through a small supervising process of its own (the monitor's own program, in its
own process group). It waits for the instance and writes the exit code, or `signal`, to a file
`output/<name>.exit` next to the output. So every later call, of `list` as well as of the dashboard and the MCP
server, sees how the instance ended. A process that is gone, or whose process ID now belongs to another process,
and that has no recorded exit status counts as crashed; this also holds for instances started by an older version
of the monitor.

The supervisor is a hidden call of the monitor's programs and no command for people or agents. It starts nothing but
`mergewarden` from `PATH` with exactly the start of an instance as the monitor builds it (`agent` or `broker start`),
in a worktree below the state directory and with an output file the monitor created there; every other call is
refused. A coding agent (see "MCP server") is refused before anything is read.

**States.** A living instance is `Starting` until its run directory exists and `Running` after. It is
`Stalled` when neither `run.json` nor `log.jsonl` of its run has changed for longer than the stall limit:
`--stall-minutes <minutes>`, else `MERGEWARDEN_MONITOR_STALL_MINUTES`, else 30 minutes. A stalled instance keeps
running; the monitor only reports it. An instance that has ended shows one of these states, also to a later call
of the monitor than the one that started it:

| State | When |
|---|---|
| `Finished` ("finished") | exit code 0; a coding agent also with exit code 1 after a regular run (see below) |
| `Paused` ("waiting for you") | a coding agent ended with exit code 3: it stopped at a gate and a human has to decide |
| `LimitReached` ("limit used up") | a coding agent ended with exit code 4 |
| `Crashed` ("crashed") | everything else: another code, a signal or no known exit status |

Only `mergewarden agent` uses the codes 1, 3 and 4 in this way: a broker that ends with them is `Crashed`, as is
every instance an older version of the monitor started that ends with a code other than 0.

`mergewarden agent` also ends with exit code 1 when its work is done and only the merge request is not reached yet.
The monitor counts this as `Finished` when the last line of the output that begins with `Ergebnis:` or `Outcome:`
ends with `Befehl endete mit Exit-Code 0).` or `command exited with code 0).`, only empty lines and lines beginning
with `Claude Code:` or `OpenCode:` follow it, and the run is in the phase `implementation`, `merge-request` or
`done`. `Finished` ("finished") only means that the agent ended regularly, not that tests or review succeeded.

**Tokens.** The dashboard and `monitor-mcp` read the transcripts of Claude Code, read-only, for the worktree of an
instance and add up all of its sessions, subagents included. Four counts are kept apart: input (not cached), cache
written, cache read and output. The task list shows "total input", the sum of the first three, and the output; the
detail view and the inspector show all four. A dash stands for an instance without transcripts, and for one that
works in the repo itself, so your own sessions never count. The transcripts are searched in
the `projects`
directory of the environment variable `CLAUDE_CONFIG_DIR` and in `~/.claude/projects`; `--claude-projects <directory>`
replaces both. Of each line
only the working directory, the message id, the usage and the ids of tool calls are read. New counts appear with
the next change of the run or the periodic reconciliation. Costs in dollars are not shown, and OpenCode sessions
are not read yet.

**Stop.** A stop sends TERM to the process group of the instance and waits 10 seconds. An instance that has
ended by then is `Stopped`; otherwise the monitor sends KILL and the instance is `Killed`. The state stays in
the register. Stopping an instance that has already ended sends nothing and reports its state.

The state of a merge request is asked from `glab` or `gh` when the host is GitLab or GitHub; both are optional and found
through `PATH`, and in a container image they have to be installed (PLAT-04).

The instance control needs `ps`, `kill` and `git`, which macOS and Linux provide. It, and with it the supervising
process, runs on Linux and macOS and not on Windows.

## Parallel operation

Several instances may run at the same time, also in the same repository (#22, ADR 261207-171940).

**Worktrees.** The monitor starts every instance in a worktree of its own: before the first start of a ticket it
runs `git worktree add --detach <state directory>/worktrees/<name> HEAD` in the repository. If the branch of the run
(`mergewarden/<origin>-<project>-<number>`, for example `mergewarden/gitlab-project-58`) exists already, the
worktree stands on that branch instead of being detached, so a run that was begun earlier goes on there. If another
worktree has that branch checked out, the start is refused with a message that names the worktree; detach the branch there
(`git switch --detach`) or remove that worktree, then start again. A refused start leaves no worktree behind. The name is the
ticket with every character other than letters, digits, `.`, `_` and `-` replaced by `-`, followed by a checksum
of repository and ticket, so the same ticket in two repositories gets two worktrees. mergewarden creates the branch of its run in the worktree, so two instances work on separate
branches and the checkout of the repository stays untouched. The run of an instance lies in its worktree, and
the monitor reads it there. A later start of the same ticket uses the existing worktree again. The monitor does
not remove worktrees; `git worktree remove` in the repository does that.

**Preparation.** A worktree holds only what git versions, so dependencies such as `frontend/node_modules` are
missing in it and a test command of the project would fail (#55). The project lists the steps that install them
in the file `.mergewarden-monitor.json` at its root, committed to the repository:

```json
{
  "prepare": [
    { "dir": "frontend", "program": "npm", "args": ["ci"] }
  ]
}
```

Right after it added a worktree, and before an instance or a command works in it, the monitor runs the steps in
their order, each in its `dir` (relative to the worktree, default `.`). `program` is a name looked up in the
absolute directories of `PATH`, never a path, and the step runs with an argument vector, without a shell. A step
with a directory that leaves the worktree or a program name with a path separator is refused. If a step fails,
its program is missing or the file is unreadable, the start ends with an error that names the step, its exit
code and the last lines of its error output; the monitor removes the worktree again if that start added it, so the next start
prepares anew. A worktree that existed before the start is never removed by a failed preparation, as it may
hold uncommitted files; it stays and is prepared again by the next start. Once a preparation passed, the monitor
writes the marker file `mergewarden-monitor-prepared` into the git admin directory of the worktree (not into the
worktree itself). The marker, not the existence of the worktree, decides: a worktree without it, whether it
dates from before this change or a failed preparation left it behind, is prepared at the next start; a worktree
with it is not prepared again. A project without the file needs no steps.
A step runs for at most 15 minutes: a step that hangs (for example `npm ci` without network) is stopped and the
start ends with an error that names it. The monitor keeps only the last 16 KiB of its error output.

**Separation.** Before every start the monitor checks that the directory `worktrees/` and the checkout of the
repository do not lie in each other, and that neither the monitor's own program, nor `mergewarden`, nor `git`
lies in `worktrees/`. Otherwise it refuses the start with the reason. It looks up `mergewarden` once, in the
absolute directories of `PATH` only, and starts exactly the file it checked. A state directory inside the checkout is
refused for this reason. An instance that builds mergewarden-monitor itself therefore never changes the program
that watches it.

**One instance per ticket.** A start of a ticket that already runs or waits in the same repository is refused
with the reason and exit code 2. Once the instance has ended, the ticket may start again.

**Limit and queue.** At most `--max-instances <n>` instances run at the same time, else as many as
`MERGEWARDEN_MONITOR_MAX_INSTANCES` says, else 3. Instances that have ended do not count. A start over the limit
waits in a queue: `start` reports its position and ends with exit code 0. The queue lies in `queue.json` in the
state directory and survives the end of the monitor; `queue.lock` next to it makes two calls at the same moment
take their turn. Every call of the command line except `help`, and `serve` every 5 seconds, starts the waiting
starts in their order as soon as a place is free. A waiting start that then fails leaves the queue with a
warning on stderr and stays in `queue.json` as a failed start with the message of the failure; `list` shows it
(text: `failed: <ticket> in <repo>: <message>`, JSON: `failed`) until the same ticket is started again in the same
repo. A start keeps the repo as an absolute path, resolved when the call comes in, so a waiting start runs in the
same repo whichever directory the monitor works from later. A queue that cannot be read is a warning too: `stop`, `status` and `list` still work, and
`list` names the error.

A `Stalled` instance counts against the limit like a running one: it lives, and the monitor does not know whether
it only works for long without writing a log entry. The monitor never ends an instance on its own for a waiting
start. A start that waits names the instances that hold the places (PID, ticket, repo, state; in JSON the list
`holders`, with `monitor-mcp` too) and, if one of them is stalled, says that `stop <pid>` ends it. The person
decides; whoever sees a stalled instance whose run is merged or closed stops it (#88).

The register `instances.json` has a lock of its own, `instances.lock`, so `serve` and a call of the command line
never overwrite each other's entries.

**Budget.** `--total-budget <dollars>`, else `MERGEWARDEN_MONITOR_TOTAL_BUDGET`, sets the most that the
`--budget` promises of all running and waiting instances may add up to. Without it there is no budget. A start
that would go over it is refused with budget, promised sum and requested amount, and nothing is queued. Using
up the budget exactly is allowed. The monitor never stops a running instance because of the budget.

**Capacity.** The snapshot holds the limit, the running and waiting instances, the budget, the promised sum
and what the sessions of the instances have cost (unknown until sessions are read, #25). `list` shows them in
one line after the instances, and the waiting starts before it.

**Runs in the display.** The register `instances.json` keeps every process ever started: the agent, each review
call, the test and the broker. The run list and "Waits for you" of the dashboard (#91) show a run once: a run is the
processes of one ticket in one working directory. The youngest process, the last register entry of the run, gives
its state, phase and report; the detail page lists all processes of the run with their state, and the page of an
older process shows its run. Ended entries stay in `instances.json` until you remove them with `prune` (below); the
monitor tidies no run directory (it only reads), so older processes are collapsed in the display. The MCP tools show
every process.

**Ended instances.** An instance has ended in the states `finished`, `crashed`, `stopped` and `killed`. `list` and
the table of `watch` leave these out and say how many they hide; `--all` shows them. The same holds for `list
--json`; the lines of `watch --json` always report every instance, and `status <pid>` shows any of them. The table of
the tab "Runs" hides a run whose processes have all ended; the checkbox "Show ended runs" above it, which appears as
soon as there is such a run, shows them. When every run has ended, the tab says so ("6 ended runs hidden") next to
the checkbox instead of "No tasks.". A run with one process that still works stays visible. The console and
"Waits for you" are unchanged.

**Removing ended entries.** `mergewarden-monitor prune` names the register entries it would remove, each with
process ID, ticket, reason and directory, and removes nothing. `mergewarden-monitor prune --yes` removes them and
prints what it removed. An entry can go when its instance has ended and either the directory it worked in no longer
exists (`worktree gone`) or every run of its ticket there is in phase `done` or `aborted` (`run completed`). An
ended entry whose worktree exists with an unfinished, unreadable or missing run stays. An entry whose process still
runs is never removed. `prune` removes entries of the register only: worktrees, run directories and the output files
in the state directory stay. A removed entry is gone from `status`, `tail` and the dashboard, and the cost of its
session no longer counts into `spent`. A coding agent of an instance can name the entries, not remove them
(exit code 2).

## Command line interface

The command line (#24) shows and controls the instances and gives mergewarden commands for the person. It calls
the same use cases as the dashboard and the MCP server; an approval is a mergewarden command such as
`approve-plan` with the role `human`, which mergewarden checks and records.

```
mergewarden-monitor serve
mergewarden-monitor list [--all]
mergewarden-monitor watch [--all]
mergewarden-monitor prune [--yes]
mergewarden-monitor waiting
mergewarden-monitor status <pid>
mergewarden-monitor start <repo> <ticket> --budget <dollars> [--role <role>] [--time-limit <minutes>] [--harness <harness>] [--max-reviews <n>]
mergewarden-monitor start <repo> <ticket> --kind broker [--role <role>]
mergewarden-monitor run <repo> <ticket> <command> [--role <role>] [--timeout <minutes>] [-- <arguments>]
mergewarden-monitor stop <pid>
mergewarden-monitor tail <pid> [--lines <n>]
mergewarden-monitor help
```

- `list` shows every instance that has not ended with process ID, state, phase of its run, ticket and repository,
  then the number of hidden ended instances, the waiting starts and the capacity; `--all` shows the ended ones as
  well. Runs that cannot be read are named on stderr. In JSON the object has `instances`, `queued`, `failed`, `capacity`
  and `errors`.
- `prune` names the register entries of ended instances that can go, `prune --yes` removes them (see "Removing
  ended entries" under [Parallel operation](#parallel-operation)). In JSON the object has `removed` (`true` with
  `--yes`) and `entries`, each with `process`, `ticket`, `repo`, `workdir` and `reason` (`worktree_gone` or
  `run_completed`).
- `mergewarden-monitor watch` shows the same as `list` and keeps it up to date until Ctrl-C, which ends it with
  exit code 0. In a terminal the table is drawn anew on every change; when stdout is a pipe or a file, every
  change appends the whole table after a line of dashes, without escape codes. With `--json` every line is one
  JSON object with `type`: first a `snapshot` (`cause` `start`, with `instances`, `queued`, `capacity` and
  `errors` as in `list`), then `instance_changed` (with `instance` as in `status`), `instance_removed` (with
  `process`), `errors_changed` and `capacity_changed`; each of these carries its number `seq`, which counts on
  without a gap. Two kinds have no number: `failed` and, before the first snapshot, `warning` for a waiting start
  that could not be started, both with `message`. `watch` reads the live feed of the monitor and looks for changes once a second; it starts the waiting
  starts once, at the beginning, and leaves the rest to `serve`. When `watch` fell behind the feed, it shows a
  new snapshot with `cause` `lagged` instead of a silent gap; when the state could not be read, it prints
  `failed` with the message, once, and a new snapshot with `cause` `recovered` as soon as reading works again.
- `waiting` lists what waits for you, the oldest wait first (#61, use case `ListWaiting`; it only reads the
  snapshot). A run appears when it waits for a plan approval (phase `planning`, plan not yet approved and the agent that writes it has
  ended, because `run.json` marks a finished plan only by its approval; the text is `plan.md`), a code approval (phase `merge-request` with a published merge request; the text is its link) or
  after an escalation (phase `escalated`; the text is the cause). A run in any other state does not appear.
  Each entry shows since when it waits (the time the run entered its phase), its kind, the ticket and the text to
  decide with. When nothing waits, the text output says so. In JSON the object has `waiting`, a list (empty when
  nothing waits) of objects with `ticket`, `kind` (`plan_approval`, `code_approval`, `escalation` or `merged_unfinished`), `since` and
  `text`.
- `status <pid>` shows one instance with its run: phase, reworks and merge request.
- `start <repo> <ticket>` starts an instance as described under [Instances](#instances). `--budget` (dollars, for
  example `2.50`) is required; `--role` is `developer`, `--time-limit` 60 minutes and `--harness` `claude-code`
  unless given. `--max-reviews <n>` (a whole number of 1 or more) passes `--max-reviews <n>` on to
  `mergewarden agent` and so sets the most review rounds of the run. The start also adds `--prompt-append` with
  the text to call `mergewarden review --max-reviews <n>`, because the agent's own review call does not inherit
  the option of `agent`; so with `--max-reviews 5` a fourth review round counts. Without the option the monitor passes nothing and
  mergewarden keeps its default of 3 rounds. Zero and anything that is not a whole number are refused with
  exit code 2. With `--kind broker` the broker starts alone and takes neither `--budget` nor `--harness` nor
  `--time-limit` nor `--max-reviews`; it promises nothing against the budget. Over the limit the start waits in the queue; a second
  start of a ticket and a start over the budget are refused (see [Parallel operation](#parallel-operation)).
- `run <repo> <ticket> <command>` gives a short mergewarden command in the worktree of the ticket, for example
  `mergewarden-monitor run ~/repo local:42 approve-plan --role human` or
  `mergewarden-monitor run ~/repo local:42 abort --role human -- "ticket changed"`. Everything after `--` goes to
  mergewarden unchanged. `--role` is `developer` and `--timeout` 30 minutes unless given; `agent` and `broker`
  are refused, they start with `start`. stdout and stderr of mergewarden pass through, and `run` ends with the
  exit code of mergewarden; in JSON the object has `command`, `role`, `exit_code`, `stdout`, `stderr` and
  `timed_out`.
- `stop <pid>` stops an instance: TERM first, KILL after the grace period.
- `tail <pid>` prints the last 20 lines of the output, or as many as `--lines` says.
- The system gives a process ID out again after its process has ended, so several entries of the register can carry
  the same one. `status`, `stop` and `tail` then take the youngest entry, the only one that can still be alive;
  `list --all` shows the others. `stop` sends no signal when that instance has ended, even if another program holds
  the process ID now.
- `help` or `--help` prints the help.

Every command except `watch` also takes `--json` and then prints exactly one JSON object on stdout, errors included
(`{"error": {"kind": "input", "message": …}}`). In JSON the states have fixed English names such as `running`
or `stalled`; the text output follows the language (`--lang`, `MERGEWARDEN_MONITOR_LANG`, else German). The
options `--root`, `--lang`, `--state-dir`, `--stall-minutes`, `--max-instances`, `--total-budget` and `--claude-projects` may stand
anywhere in the call. A start that waits prints `{"queued": {"kind": …, "ticket": …, "repo": …, "budget": …, "position": …}}`.

| Exit code | Meaning |
| --- | --- |
| 0 | success |
| 1 | system error: the register, the run directory or a process could not be used |
| 2 | wrong input: unknown subcommand or option, missing or invalid value, unknown instance, invalid setting, no subcommand, a second start of a ticket, a start over the budget, a start, stop, `prune --yes` or command from a coding agent |
| other | `run`: the exit code of mergewarden; a command ended by its time limit is a system error (1) |

## MCP server

`monitor-mcp` lets an agent operate mergewarden for the person over MCP (stdio), with the tools
`list_instances`, `instance_status`, `start_instance`, `stop_instance`, `tail_instance`, `snapshot` and
`run_mergewarden`. It has no role of its own; `--rights` (or `--read-only`) limits it to the rights it is given, and a tool without a right is not offered. `--allowed-root` and `--allowed-harness` (or `MERGEWARDEN_MONITOR_ALLOWED_ROOTS` and `MERGEWARDEN_MONITOR_ALLOWED_HARNESSES`) limit where and with which harness it starts. Start,
options, tools and the integration into opencode and Claude Code are described in [MCP server](mcp.md).
