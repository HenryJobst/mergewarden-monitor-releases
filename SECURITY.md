# Security

> **English** · [Deutsch](SECURITY.de.md)

> Status: version 0.1.0, 2026-12-23

## Supported versions

Releases are published in [`HenryJobst/mergewarden-monitor-releases`](https://github.com/HenryJobst/mergewarden-monitor-releases),
starting with 0.1.0. Security fixes are made for the latest release and for `main`; an older release gets none,
so update to the latest one.

## Reporting a vulnerability

Please do not report a vulnerability in a public issue or merge request. Instead, report it privately through
the [GitHub security advisories](https://github.com/HenryJobst/mergewarden-monitor-releases/security/advisories/new)
of the release repository.

Please include:

- the affected version or commit,
- the command or code path that triggers the problem,
- the impact, and a reproduction if you have one,
- whether the vulnerability is already public.

You get a confirmation that the report arrived and news as the fix progresses. If you want, the publication
names you.

## Threat model

The monitor is a local tool on one machine. It reads:

- command-line arguments and environment variables,
- the run directories of mergewarden (`.mergewarden/runs/`) in all repositories below the root directory,
- its own state directory with the instances and their output.

It starts `mergewarden` as a child process, serves the dashboard on `127.0.0.1` and offers the MCP server
`monitor-mcp` on standard input and output to an agent that the person integrates.

The monitor is the stand-in of the person (ADR 261207-211852): through the
command line and `monitor-mcp` it gives mergewarden commands with every role mergewarden knows, `human`
included, for example `approve-plan` or `finish`. An agent with `monitor-mcp` can therefore approve plans and
finish runs.

Security goals:

- **Read-only towards mergewarden.** The monitor never writes to the files of a run. A damaged or unknown file
  is reported, not guessed at.
- **Approvals stay with mergewarden.** The monitor passes the role of a call on; mergewarden checks the rights
  of the role and records the approval (FI-01). The monitor has no approval channel of its own, and the
  dashboard has no action that approves a plan or a merge. mergewarden itself refuses `human` for
  `mergewarden agent` and `broker start`; the monitor does not get around that.
- **No coding agent acts through the monitor.** When `MERGEWARDEN_ROLE` names an agent role or the working
  directory lies in the worktrees of the instances, the monitor runs for a coding agent and refuses every start,
  stop and command, in the command line and in `monitor-mcp`; reading still works (FI-05). A coding agent can
  thus neither act as `human` nor take a role other than its own.
- **A watching agent cannot act.** `monitor-mcp --read-only` does not offer `start_instance`, `stop_instance` and
  `run_mergewarden`, and refuses them with the missing right when they are called anyway. `--rights` gives an
  agent only part of it, such as `read,run:developer`; an unknown right ends the start.
- **A server can be bound to repos and harnesses.** `--allowed-root` and `--allowed-harness` (or their
  environment variables) limit `start_instance` and `run_mergewarden` to the given roots, with links resolved and the git
  directory of the repo, as `git rev-parse` reports it, checked as well, and `start_instance` to the given
  harnesses. A waiting start carries the limits of the server that queued it, and every process that works it off holds to them as well as to its own: `serve` resolves the repo and checks the roots, the harness and the git directory, and a process that cannot (the command line) leaves the start in the queue (#160).
  Someone who can write below an allowed root could swap the git directory between the check and the start;
  therefore the monitor looks again at the worktree it has added (or reuses) and refuses the start when the
  common git directory that git reports from inside it lies outside the roots, and takes a worktree it has just
  added out of that repo again (#153). The limit comes from the arguments and the environment of the server
  only; no file in a repo raises it. Without them nothing is limited, so an integration that should stay in one
  place has to name it (#152).
- **Separated working copies.** Every instance runs in a worktree of its own below the state directory. Before
  a start the monitor checks that the worktree lies there and refuses the start otherwise.
- **Limits.** A limit on running instances and an optional budget over all promised costs stop runaway starts.
  Above the budget a start is refused.
- **No secrets in the state.** The state directory holds the ticket reference, the paths and the output of the
  instances, but no tokens. The output can still contain what an agent printed; do not publish it.
- **No foreign page reaches the dashboard.** The server answers only requests for its own address, the names of the
  loopback and the hosts of `--allow-host` (else 421), so DNS rebinding does not help a page in the browser. Requests
  that change something and WebSocket upgrades with the `Origin` of another host are refused (403).
- **No `unsafe`.** It is forbidden in the whole workspace.

Limits of the model:

- **Trusted repositories only.** `git worktree add` runs the hooks and the configured programs of the
  repository (for example `post-checkout` or `core.fsmonitor`). Point the monitor only at repositories whose
  Git configuration you trust, as you would before a `git checkout`.
- **Integrating `monitor-mcp` hands over the approvals.** Whoever integrates the server without `--read-only` or `--rights`
  decides that this agent acts for the person; the integration needs a human approval (APPROVAL-02).
  Content that reaches the agent's context, such as a ticket or a diff, can steer its approvals. Integrate the
  server only for an agent that is meant to approve, and give a watching agent `--read-only`, an agent that does only part of it just the rights for that part.
- **Same user, same rights.** Every process of the same user can reach the dashboard on `127.0.0.1` and read the
  state directory. The monitor does not protect against other processes of that user.

## Supply chain

- `cargo deny` (`deny.toml`) checks the licenses, advisories, bans and sources of the dependencies
  (`cargo xtask deny`). The list of allowed licenses is short on purpose and grows only by decision.
- `npm audit` checks the npm packages of the frontend for advisories (`cargo xtask frontend-audit`); the severities
  `high` and `critical` fail the gate.
- `gitleaks` scans the Git history for secrets that were committed by mistake (`cargo xtask secrets`).
- The toolchain is pinned in `rust-toolchain.toml`, the tools of the CI are pinned and their downloads are
  checked against checksums (`docs/tools.md`).
- Release archives are built by the CI from a protected tag `v<version>`. Every release carries `SHA256SUMS`
  for checking the download, and every archive carries `LICENSE` and `NOTICE` with the licenses of the
  dependencies (`cargo-about`).
- The CI reaches GitHub with fine-grained tokens of the owner: one repository each, the smallest rights, 90 days
  of lifetime, stored as protected and masked variables and never on a command line or in a file
  (Architecture, chapter 7, "Release").

## Scope

In scope are vulnerabilities in this repository, especially ways to start an instance outside its worktree or
around the limits, ways for a coding agent to act through the monitor or for a `--read-only` server to act at
all, ways to give a command that mergewarden does not check, unsafe handling of files and processes, leaked
tokens, and dependency problems. Vulnerabilities in mergewarden itself or in external tools (Rust toolchain,
`cargo-deny`, `gitleaks`, agent harnesses) are out of scope; please report them there.
