# Glossary of the domain types

> **English** · [Deutsch](glossary.de.md)

> Status: version 0.1.0, 2026-12-23

Code uses English identifiers (RUST-01) so that interfaces and implementation share the same names.
The table lists the English terms; in parentheses stand the German terms used in the German
documentation. The glossary of the project's domain terms is in `CONTEXT.md`.

## Domain (`monitor_domain`)

| Term | Meaning |
| --- | --- |
| **Run** (`Run`, Lauf) | The state of a ticket's pass through mergewarden: phase, times, approval, escalation, pull request and the phase changes from the log. |
| **Approval** (`Approval`, Freigabe) | The human approval of a plan with its time and the basis it was given for. |
| **Approval basis** (`ApprovalBasis`, Freigabegrundlage) | The state and rules an approval holds for: the commit and the rules in force as JSON text. |
| **Escalation** (`Escalation`, Eskalation) | A run that waits for a human, with its cause, causes and the phase it came from. |
| **Pull request** (`PullRequest`, Pull Request) | The merge request of a run with its number and URL. |
| **Merge state** (`MergeState`, Stand des Merge Requests) | What the host says about the merge request of a run: open, merged or unknown; unknown while the host was not asked or did not answer. |
| **Transition** (`Transition`, Phasenwechsel) | A change of phase in the log of a run, with the old phase (none for the first entry), the new one and the time. |
| **Repo** (`Repo`) | An observed repository with its runs; each run is a result or a read error. |
| **Scan** (`Scan`) | The result of the search below a root directory: the observable repos and the entries that could not be examined. |
| **Read error** (`ReadError`, Lesefehler) | Why a file could not be read; the message always names the path. A broken run does not abort the scan. |
| **Instance** (`Instance`) | A mergewarden process that works on the run of a ticket: repo, working directory (its worktree), ticket, process ID, budget and state. |
| **Process ID** (`ProcessId`) | The identifier of an operating-system process; it identifies an instance. |
| **Instance state** (`InstanceState`) | Where an instance is: starting, running, awaiting approval, stalled, finished (ended regularly), paused (at a gate, waits for a human), limit reached, crashed, stopped (ended by TERM from the monitor) or killed (ended by KILL after the grace period). Finished, paused, limit reached, crashed, stopped and killed are final. |
| **Instance event** (`InstanceEvent`) | Something that happens to an instance and may change its state, such as start reported, approval given, process vanished. |
| **Liveness** (`Liveness`, Lebendigkeit) | What the operating system says about the process of an instance: alive, exited with an `ExitOutcome`, or gone without a known exit status. `assess` turns it, together with the run and the idle time, into an `InstanceState`. |
| **Exit outcome** (`ExitOutcome`, Ausgang) | What the end of a process means: success, paused at a gate, limit reached or failure. The adapter derives it from the exit code, the output and the run. |
| **Right** (`Right`, `Rights`, Recht) | What `monitor-mcp` may do for the person, fixed at its start: `read`, `start`, `stop` and `run:<role>`. A tool without a right is not offered, and a call without one is refused with the missing right (#44, ADR 261207-211852). |
| **Role** (`Role`, Rolle) | The role of a mergewarden call: analyst, developer, reviewer, tester or human. It belongs to the single call, and mergewarden checks its rights; it refuses `human` for a coding agent and a broker. |
| **Instance kind** (`InstanceKind`, Instanzart) | What a start runs: `agent` (`mergewarden agent`, a coding agent with its broker) or `broker` (`mergewarden broker start`, the broker alone, which promises nothing against the budget). |
| **Stand-in** (Stellvertreter) | The monitor acting for the person: it starts instances and gives human commands such as `approve-plan` as mergewarden commands (ADR 261207-211852). |
| **Command request** (`CommandRequest`, Befehlsanfrage) | A short mergewarden command for the run of a ticket: repo, ticket, `MergewardenCommand`, role, `CommandArgument`s and time limit. |
| **Mergewarden command** (`MergewardenCommand`, mergewarden-Befehl) | The name of a short mergewarden command such as `approve-plan` or `finish`; never `agent` or `broker`, which start as an instance. |
| **Command argument** (`CommandArgument`, Befehlsargument) | One argument of a short command; never `--role` or `--lang` and without control characters. |
| **Command output** (`CommandOutput`, Befehlsausgabe) | What a short command left: exit code, stdout, stderr and whether its time limit ended it. |
| **Command runner** (`CommandRunner`) | The port that runs a short mergewarden command in the worktree of its ticket, without a shell (HEX-12); the use case `RunMergewarden` gives the command. |
| **Ticket reference** (`TicketRef`, Ticketreferenz) | A checked ticket reference of mergewarden such as `42` or `gitlab:host/group/project#42`: 1 to 200 characters from letters, digits and `._:/#@+-`, never starting with `-`. |
| **Time limit** (`TimeLimit`, Zeitlimit) | The whole minutes an instance may run, from 1 to 1440. |
| **Review rounds** (`MaxReviews`, Review-Runden) | The most fresh review rounds per run that `start --max-reviews` passes to `mergewarden agent`: a whole number of 1 or more. Without it mergewarden keeps its default of 3. |
| **Language** (`Language`, Sprache) | The language of the output of an instance, `de` (default) or `en`. |
| **Invalid input** (`InvalidInput`, ungültige Eingabe) | The error of a start input that is not allowed; it names field, value and reason. |
| **Invalid transition** (`InvalidTransition`) | The error when an event is not allowed in the current state; it names the state and the event. |
| **Session** (`Session`) | What a coding-agent session used: harness, tokens, cost (when a price is known) and tool calls. |
| **Harness** (`Harness`) | The tool that hosts the coding agent, currently OpenCode or Claude Code. |
| **Token usage** (`TokenUsage`) | The tokens of a session, split into input and output. |
| **Session record** (`SessionRecord`) | One session as the harness store holds it: id, title, directory, the two timestamps and the summed tokens; `mentions` tells whether a task id occurs in its title or directory. |
| **Allowance** (`Allowance`) | The repo roots and harnesses that `monitor-mcp` may start and run in, given when the server starts; without a setting nothing is limited (#152). |
| **Denied** (`Denied`) | Why a repo or a harness is outside the `Allowance`. |
| **Cost** (`Cost`) | An amount of money in millionths of a US dollar, an integer without floating point. |
| **Price** (`Price`) | The price of one million tokens, for input and output; it converts token usage into cost and rounds down. |
| **Instance detail** (`InstanceDetail`) | An instance with its run and session as far as known, and the read errors that concern it. |
| **Snapshot** (`Snapshot`) | All instances at one moment, each with run and session, the waiting starts, the capacity, plus everything that could not be read. |
| **Capacity** (`Capacity`, Kapazität) | How full the monitor is: the limit of instances, the running and waiting instances, the budget, the sum of the `--budget` promises and what the sessions have cost. |
| **Waiting** (`Waiting`, Wartender Lauf) | One run that waits for a person: ticket, kind, the start of the wait (the time the run entered its phase) and the text to decide with. |
| **Waiting kind** (`WaitingKind`, Art der Wartezeit) | What a run waits for: a plan approval, a code approval, a decision after an escalation, or somebody to finish a run whose merge request the host reports as merged (`merged_unfinished`). |
| **Run report** (`RunReport`, Laufbericht) | What `mergewarden status --json` reports about a run: the phase, the chain of phases, the steps with their actor, what the run waits for and the next step; read tolerantly, with the format as mergewarden wrote it and a flag when it is newer than the monitor knows. |
| **Report phase** (`ReportPhase`) | One phase of the chain of a report with its state (`done`, `current` or `upcoming`), its duration and the time it waited, in seconds. |
| **Report step** (`ReportStep`) | One step of a run: the action, the actor who took it, the time in milliseconds and its outcome. |
| **Step outcome** (`StepOutcome`) | What came of a step: the kind, the phase it led into and the free text of mergewarden. |
| **Waiting for** (`WaitingFor`) | What a run waits for according to the report: the actor who has to act, the kind (`plan`, `hold`, `code` or `answer`), since when and the stage. |
| **Isolation error** (`IsolationError`, `check_isolation`) | Why the worktrees of the instances are not apart from the checkout or hold a program the monitor runs; `check_isolation` checks it before every start. |

## Application (`monitor_application`)

| Term | Meaning |
| --- | --- |
| **Run source** (`RunSource`, Laufquelle) | The port that finds observable repos and reads their runs; it never writes to them. |
| **Observe runs** (`ObserveRuns`, Läufe beobachten) | The use case that returns the runs below a root directory through the port; the drivers (CLI, MCP, UI) call it. |
| **Instance control** (`InstanceControl`) | The port that lists, starts and stops instances and reads their output; starting runs without a shell (HEX-12). It has no approval and no command to a running pass (FI-01). |
| **Failed start** (`FailedStart`) | A waiting start that failed when the queue was worked off, with the message; `list` shows it until the same ticket starts again in the same repo. |
| **Start request** (`StartRequest`) | What starting an instance needs: repo, ticket, role, time limit, harness, budget and optionally the review rounds, each a checked type. |
| **Stop outcome** (`StopOutcome`) | How a stop ended: stopped by TERM, killed after the grace period, or already ended before. |
| **Output position** (`OutputPosition`) | Where reading the output begins: the last lines, or from a byte offset on. |
| **Output** (`Output`) | A piece of the output of an instance and the offset to read on from. |
| **Start instance** (`StartInstance`) | The use case that admits a checked request: it refuses a second start of a ticket and a start over the budget, queues the rest and starts from the queue while places are free (`drain`). |
| **Limits** (`Limits`, Grenzen) | How many instances may run at once and the budget of all `--budget` promises. |
| **Admitted** (`Admitted`) | What became of an admitted start: started, or queued with its position. |
| **Rejection** (`Rejection`, Ablehnung) | Why a start was not admitted: the ticket runs or waits already, or the start would go over the budget. |
| **Start error** (`StartError`) | A failed start: a rejection or an error of a port. |
| **Drained** (`Drained`) | What working off the queue did: the instances started and the starts that failed. |
| **Start queue** (`StartQueue`, Warteschlange) | The port that keeps the waiting starts and locks them across processes; `lock` gives a `QueueLock` with `pending` and `store`. `MemoryQueue` keeps them in memory. |
| **Stop instance** (`StopInstance`) | The use case that stops an instance: TERM first, KILL after the grace period. |
| **Read output** (`ReadOutput`) | The use case that reads the end of the output of an instance or follows it from an offset. |
| **Live feed** (`LiveFeed`, Live-Feed) | The use case that holds the live state: `snapshot`, `subscribe` and `tick`; every surface gets the state through it (HEX-10). |
| **Feed event** (`FeedEvent`, Feed-Ereignis) | A change of the live state: an instance changed or was removed, the other errors changed, or the capacity or the queue changed. |
| **Sequenced event** (`SequencedEvent`) | A feed event with its number; numbers start at 1 and have no gap. |
| **Sequenced snapshot** (`SequencedSnapshot`) | The live state with the number of the last event it contains. |
| **Subscription** (`Subscription`, Abonnement) | The events of one subscriber after its snapshot, read without waiting. |
| **Received** (`Received`) | What reading a subscription found: an event, nothing, or `Lagged` after a cut-off. |
| **Watch** (`Watch`, `WatchFeed`) | The live state for a surface that shows it on and on, such as `mergewarden-monitor watch`: `WatchFeed` hands out the snapshot and then the events of the live feed, and a new snapshot instead of a gap. |
| **Watch item** (`WatchItem`, `SnapshotCause`) | What a watch hands out: a snapshot with its cause (`start`, `lagged`, `recovered`), an event, or a failed tick. |
| **Feed settings** (`FeedSettings`) | After how many ticks the feed resyncs without a report, and how many events may wait for one subscriber. |
| **Run report source** (`RunReportSource`, `NoReports`) | The port that delivers the report of mergewarden about the run of an instance, or the reason it failed; `StatusReportSource` asks `mergewarden status --json`, `NoReports` gives none. |
| **Merge request source** (`MergeRequestSource`, `NoMergeStates`) | The port that asks the host for the state of the merge request of a run; `NoMergeStates` asks none and always answers unknown. |
| **Session source** (`SessionSource`) | The port that reads the session of an instance. |
| **Session log** (`SessionLog`) | The port that reads all sessions of a harness store, read-only; `OpenCodeStore` reads `opencode.db` of OpenCode through it. |
| **Price source** (`PriceSource`) | The port that reads the price of a harness. |
| **Change source** (`ChangeSource`) | The port that reports pending changes without blocking: a run of a repo, an instance, or `Resync` when it cannot say what changed. |
| **List instances** (`ListInstances`) | The use case that returns the known instances. |
| **Show instance** (`ShowInstance`) | The use case that shows one instance by its process ID with run and session; the run belongs to the repo and ticket of the instance. |
| **Take snapshot** (`TakeSnapshot`) | The use case that returns all instances with run and session, the waiting starts and the capacity; a read error of one instance does not lose the others. |
| **List waiting** (`ListWaiting`, Wartende auflisten) | The use case that returns from a snapshot the runs that wait for a person, the oldest wait first; it only reads the snapshot. |
| **Format check** (`FormatCheck`, Formatprüfung) | The port that counts the format version of every readable `run.json` under a root and reports each unsupported one as a `FormatFinding` (path and version found). |
| **Format report** (`FormatReport`, Formatbericht) | The result of the format check: number of supported runs and list of unsupported ones. |
| **Format verdict** (`FormatVerdict`, Formatbefund) | The assessment of the report: all runs supported, some supported (warning) or none supported (rejected at start). |
| **Check formats** (`CheckFormats`) | The use case that runs the format check at start and returns the `FormatVerdict`. |
