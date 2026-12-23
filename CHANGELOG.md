# Changelog

> **English** · [Deutsch](CHANGELOG.de.md)

> Status: version 0.1.0, 2026-12-23

All notable changes to mergewarden-monitor. The file is maintained by hand. `cargo xtask changelog --check` checks
that the first section holds the unreleased changes and that the German file has the same sections with as many
entries; `--release` also asks for a section named after the version in `Cargo.toml`.

## Unreleased

## 0.1.0 (2026-12-23)

- Fixed: a waiting start carries the roots and harnesses of the `monitor-mcp` that queued it in `queue.json`; `serve`
  holds to them when it works off the queue, and the command line leaves such a start waiting, so the limits no
  longer get lost through the shared queue (#160).
- Fixed: with `--allowed-root` the monitor checks the git directory of the worktree it has added once more, because the
  git directory of a repo could be swapped between the check and the start; a start whose git directory lies outside
  the roots is refused and the new worktree is removed again (#153).
- Security: `vue-i18n` 11.5.3 and newer test packages of the frontend close all known npm advisories, and the gate now
  fails on new ones from the severity `high` on (`cargo xtask frontend-audit`, CI job `supply-chain:frontend`) (#158).
- Fixed: a scheduled pipeline builds the frontend before `mutants-nightly`, which did not compile any more since the
  placeholder in `frontend/dist` was gone (#155).
- Fixed: runs of the same ticket reference in two repos (such as `local:7`) no longer get mixed up: each one stands in its
  own group of the queue, and each entry of the waiting list links its own process (#156).
- Fixed: when the system gives a process ID out again, `status`, `stop`, `tail` and the dashboard take the youngest
  instance with it instead of an older, ended one; ending it no longer changes the recorded state of the older one, and
  the live feed no longer reports two such instances as changed again and again (#69).
- Security: the dashboard answers only requests for its own address, `localhost`, `127.0.0.1`, `[::1]` and the hosts of
  the new option `serve --allow-host <host>` (repeatable), else status 421, so a page in the browser cannot read it
  through DNS rebinding. Requests that change something and WebSocket upgrades from a foreign `Origin` get status 403.
  Whoever calls the dashboard under another name, such as behind a proxy, has to name it with `--allow-host` (#65).
- Changed: `serve` keeps the live state up to date in a thread of its own instead of within the requests, so a slow
  `mergewarden status` or host no longer holds up the dashboard. It looks once a second, also while no dashboard is
  open; `/api/snapshot` and `/api/updates` answer with status 503 until the first snapshot is taken (#157).
- Added: `cargo xtask release-site` and the CI job `release-site` renew the download links and the figures on the monitor
  pages of mergewarden.de at every release (links to the archives of the tag and `SHA256SUMS`, the macOS link keeps the
  version before until its archive is attached, the figures with their date, `lastmod` in the sitemap); a missing
  marker stops the step with file and marker. It needs the protected variable `SITE_RELEASE_TOKEN` (#49).
- Added: `monitor-mcp --rights read,start,stop,run:<role>` gives the server only the rights it is meant to have; a tool
  without a right is not listed, a call without one is refused with the missing right (`missing_right`, formerly
  `read_only`), and an unknown right ends the start. `--read-only` stays as the short form of `--rights read` (#44).
- Added: `monitor-mcp --allowed-root <dir>` (repeatable, or `MERGEWARDEN_MONITOR_ALLOWED_ROOTS`) limits
  `start_instance` and `run_mergewarden` to repos below the given directories, links resolved, and
  `--allowed-harness` limits the harness of a start; a call outside is refused with the reason `not_allowed`
  before anything starts; a repo whose git directory lies outside is refused too, the resolved path is the one that is used, and a waiting start of another process is checked again when it is worked off. Only the arguments and the environment of the server count, no file in a repo, and
  without them nothing is limited (#152).
- Fixed: the tab "Runs" says how many ended runs it hides ("6 ended runs hidden") when every run has ended,
  instead of showing "No tasks." (#144).
- Changed: the OpenCode reader tests build their fixture database once and copy it, and run the 50 rounds of
  the writer scenario side by side with one `sqlite3` process per writer, so the slowest test file takes about
  2 s instead of 12 to 20 s; the scenario and the test budget are unchanged (#126).
- Fixed: the short form `#N` of a ticket is resolved to the full reference through `origin` before the worktree
  is named, so it no longer creates a second, empty worktree; without a usable `origin`, or with an existing
  short-form worktree, it is refused with the full form named (#83).
- Fixed: `build:frontend` runs in a stage of its own before the Rust jobs, which embed `frontend/dist` and no longer
  depend on a leftover of an earlier run on the runner (#149).
- Fixed: a start that waits for a free place keeps its repo as an absolute path, so it no longer starts in the wrong
  directory when another process works off the queue; a waiting start that fails stays in `list` as failed, with its
  message, until the ticket is started again (#84).
- Changed: a start whose run branch (`mergewarden/<origin>-<project>-<number>`) exists already puts the worktree on
  that branch instead of detaching it, and refuses the start, naming the worktree, when another worktree has the
  branch checked out; before, `open-mr` failed late (#58).
- Changed: a start that waits for a free place names the instances that hold the places, with their state, and says
  how to end a stalled one; `Stalled` keeps counting against the limit and the monitor ends nothing on its own
  (#88).
- Fixed: the query for the report of a run (`mergewarden status --json`) no longer gets the host tokens in its
  environment, because it reads the files of the run and no host; the short commands and the instances keep them
  (#140).
- Changed: the monitor also takes variables whose name ends in `_SECRET` or `_PASSWORD` out of its environment at
  start and hands them only to the launcher of an instance and to the short commands, like `*_TOKEN` (#136).
- Changed: `_KEY` joins that pattern. The source of mergewarden shows that the launcher call still hands
  `ANTHROPIC_API_KEY` on to the launcher and the agent, so the agent keeps its login and the environment of the
  monitor no longer shows the key (#145).
- Fixed: the process tests wait up to 60 s for an event instead of 5 s and return at once when it happens, so they no
  longer fail under load; the time budget of `cargo xtask test` is 60 000 ms instead of 40 000 ms, because the first
  run after a rebuild took 40.9 s and 44.3 s (#135).
- Fixed: the title of the rule `RUST-01` was longer than the 200 characters that mergewarden accepts since #133, so `mergewarden rules` and every run failed. The line is short again and a test keeps every rule title within the limit (#139).
- Changed: texts of the program that do not run through a language file are English: the errors of the start and of
  the adapters (for example "Rejected: …" and "format version 10 is not read") and the reasons of an invalid input.
  The dashboard, the text output of the CLI and `monitor-mcp` stay in German and English; RUST-01 and
  `CONTRIBUTING.md` state the rule and a test keeps German out of those texts (#133).
- Fixed: the monitor takes the `*_TOKEN` variables out of its own environment at start (Linux and macOS) and hands
  them only to the launcher of an instance, so an agent of the same user can no longer read them from
  `/proc/<pid>/environ` of the monitor or of its supervisor; other variables stay (#124).
- Fixed: an agent that ends at a gate (exit code 3) is shown as "waiting for you", one that used up its limit (4)
  as "limit used up", and one that ends with exit code 1 after a regular run as "finished" instead of crashed;
  brokers, real failures and unknown ends stay crashed (#127).
- Fixed: the table of "Waits for you" scrolls sideways in its own container, which the keyboard reaches, instead of
  widening the page; `DESIGN.md` states this rule for every table (#115).
- Fixed: an agent that ends with exit code 0 is shown as finished, not as crashed, also by a later `list` in
  another process; a small supervisor process records the exit status of each instance on Linux and macOS, an
  error code, a signal or an unknown end stay crashed (#122).
- New: the dashboard and `monitor-mcp` show the tokens of the Claude Code sessions of a run, in four counts:
  input, cache written, cache read and output; the option `--claude-projects` says where the transcripts are (#4).
- Changed: the WebUI opens on the run console; "Waits for you" moves to `/#waiting`.
- Fixed: in the wide layout of the run console, a click on a run in the queue chooses it and shows its details.


- Fixed: a run whose `run.json` holds a key the monitor does not know, such as `plan_remarks` of a returned plan,
  is read and shown with its phase and what it waits for; unknown keys are ignored, while required keys, types and
  `format` stay checked (#108).
- Changed: the WebUI takes phase chain, actors and waiting reasons from `mergewarden status --json` instead of
  deriving them: the new port `RunReportSource` and its adapter `StatusReportSource` ask for the report of each
  run only when `run.json` or `log.jsonl` changed, `/api/snapshot` and `/api/updates` carry `report` and
  `report_error`, the "Waits for you" list follows `waiting_for`, a report in a newer format is shown with a
  notice, an unknown code with its raw name, and a failed report leaves the run visible with its basic data;
  `runView.ts` is gone (#90).
- Changed: the WebUI follows `DESIGN.md`: a dark header bar with the tabs "Waits for you" (start page) and "Runs",
  a summary line above the waiting list, the phase chain and the steps of the human and the agent on the detail
  page of a run, every colour, font and spacing as a named variable, and every text in German and English with
  a language switch that follows the browser; the new dependency is `vue-i18n` (#86).
- New: the task list shows approval, last activity and input and output tokens per task, and the ticket links
  to `/tasks/<process>`; every instance of `/api/snapshot` and `/api/updates` carries `approval`, `last_activity`
  and `tokens` for it (#6).
- New: the dashboard shows the task list of the live feed: the new crate `monitor_web` serves `/api/snapshot`
  and `/api/updates?after=<n>`, and the Vue 3 task list polls them every 2 seconds. `cargo xtask frontend-check`
  and `frontend-build` run first in `cargo xtask ci` and in the CI, `cargo xtask adr new <slug>` starts a
  decision, and ADR 261212-233000 records WebUI first, cpui second (#26).
- Fixed: the test `reading_while_a_writer_inserts_never_fails` no longer fails at random with "database is
  locked": its writer waits on a lock with a busy timeout, and the scenario runs in 50 rounds (#77).
- New: the port `SessionLog` and its adapter `OpenCodeStore` read the sessions of OpenCode from `opencode.db`
  with `sqlite3 -readonly`: timestamps, summed tokens, and the sessions of a task by its id in title or
  directory (#3). Nothing is wired yet.
- Changed: the decisions under `docs/adr/` carry the identifier of mergewarden, the time of the first commit
  (`YYMMDD-HHMMSS`), instead of a running number; the old number stays as an alias (`aliases.json`) and
  `.mergewarden/config.json` names the format. `cargo xtask adr` and the documentation tests follow.
- New: `start --max-reviews <n>` passes the number of review rounds on to `mergewarden agent`; without it
  mergewarden keeps its default of 3. Zero and anything that is not a whole number are refused (#59).
- Changed: `start --max-reviews <n>` also reaches the `mergewarden review` call of the agent: the start adds a
  prompt addition (`--prompt-append`) that names the option for that call, so a fourth round counts with
  `--max-reviews 5`. Without the option nothing is added (#71).
- New: a project lists preparation steps in `.mergewarden-monitor.json` (for example `npm ci` in `frontend/`);
  the monitor runs them in every newly added worktree before an instance or command works there, and a failing
  step stops the start with a message that names it (#55).
- Changed: the monitor reads run format 13, which mergewarden 0.1.1 writes from commit `49c8a1ed` on; a run
  in any other version, 10 to 12 included, is an error with its path and version. A log line without a phase,
  such as a note, is skipped (ADR 261207-221031, decision 11).
- Changed: the rule files under `.mergewarden/` use the keywords of mergewarden ADR 261208-133817 (`MUST`, `SHOULD`,
  `Applies:`, `Excluded:`, `Paths:`, `Mode:`, `Exempt from`) in both languages; mergewarden from !213 on reads
  only these (ADR 261207-112042, decision 3).
- Changed: the website section of the monitor is `mergewarden.de/monitor/` (English) and `/de/monitor/`; its
  download links name the version and each release renews them (ADR 261207-221031, decision 2).
- Changed: `SECURITY.md` describes the monitor as the stand-in of the person (ADR 261207-211852), the reporting path
  through the GitHub security advisories of the release repository, the supported versions from 0.1.0 and the
  checksums, notices and tokens of the release. It is part of the public files.
- New: release pipeline. A tag `v<version>` builds `mergewarden-monitor-<version>-<platform>.tar.gz` for Linux
  x86_64 and aarch64 with both programs, `LICENSE` and `NOTICE`, publishes the public files and the release with
  `SHA256SUMS` in `mergewarden-monitor-releases`, adds the macOS archive from our own Mac and pushes the tag to
  the GitHub mirror (`cargo xtask release-package`, `release-transfer`, `release-attach`, `release-mirror-tag`).
- New: `mergewarden-monitor --version` and `monitor-mcp --version` print the program and its version.
- New: `release/files.txt` names the files of the public release repository, with a README and `AGENTS.md` of
  their own for it. `cargo xtask release-docs` builds their public form (links to internal files and the private
  GitLab become text, a header with version and date) and fails on a missing, unlisted or forbidden file, a
  missing language, a dead link or an image left behind; it runs in `cargo xtask ci` and in the CI (ADR 261207-221031).
- New: `CONTRIBUTING.md` (requirements, workflow, definition of done, architecture rules, dogfooding) and
  `AGENTS.md` for coding agents, both in English and German.
- New: `LICENSE` (FSL-1.1-ALv2, as for mergewarden), `SECURITY.md`, this changelog, `.gitattributes` and
  `.mailmap`. Every crate names the license, and `cargo deny` allows it.
- New: `cargo xtask changelog` checks the changelog in both languages and runs in `cargo xtask ci` and in the CI.
