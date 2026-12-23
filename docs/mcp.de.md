# MCP-Server

> [English](mcp.md) · **Deutsch**

> Stand: Version 0.1.0, 2026-12-23

`monitor-mcp` lässt einen Agenten mergewarden über das Model Context Protocol für die Person bedienen, ohne die
Kommandozeile als Unterprozess zu starten und ohne Textausgabe zu deuten. Er ist das zweite Programm des
Composition Root und ruft dieselben Use Cases auf wie `mergewarden-monitor`
(ADR 261206-215833, ADR 261207-211852).

## Was der Server ist

Der Monitor ist Stellvertreter der Person. Was die Person am Terminal mit mergewarden tut, kann der Server auf
Anfrage eines Agenten tun: Instanzen starten, beobachten und stoppen und kurze Befehle wie `approve-plan` oder
`finish` mit der Rolle `human` geben. Der Server hat keine eigene Rolle und keine Option `--role`; die Rolle
gehört zum einzelnen mergewarden-Aufruf, und mergewarden prüft ihre Rechte. Kein Werkzeugparameter ändert, wer
der Server ist (HEX-11).

Das heißt: Ein Agent mit `monitor-mcp` kann Pläne freigeben und Läufe abschließen. Binde den Server nur für einen
Agenten ein, der das tun soll. Gib einem Agenten, der nur beobachten soll, `--read-only`, und einem, der nur einen
Teil davon tun soll, nur die [Rechte](#rechte) für diesen Teil.

Ein Coding-Agent einer Instanz handelt nie über den Monitor: Er gibt keinen menschlichen Befehl (FI-05) und nimmt
keine andere Rolle als seine eigene an (HEX-11). Läuft der Server unter einem solchen Agenten, lehnt er
`start_instance`, `stop_instance` und `run_mergewarden` ab (Grund `coding_agent`); die lesenden Werkzeuge
arbeiten. Er erkennt das an `MERGEWARDEN_ROLE`, das mergewarden für das Harness von `mergewarden agent` auf die
Rolle des Agenten setzt, und an einem Arbeitsverzeichnis in den Worktrees der Instanzen. Wer den Server als
Person aus einem solchen Worktree startet, wird genauso abgelehnt und startet ihn woanders.

## Start

```
monitor-mcp [--read-only | --rights <liste>] [--root <verzeichnis>] [--lang de|en] [--state-dir <verzeichnis>]
            [--stall-minutes <minuten>] [--max-instances <n>] [--total-budget <dollar>]
            [--claude-projects <verzeichnis>] [--allowed-root <verzeichnis>]... [--allowed-harness <name>]...
```

Der Server spricht JSON-RPC über stdin und stdout (Transport stdio, offizielles Rust-SDK `rmcp`); einen
HTTP-Transport gibt es nicht. Er endet, wenn der Client stdin schließt.

| Option | Bedeutung |
| --- | --- |
| `--rights <liste>` | die [Rechte](#rechte) des Servers, eine kommagetrennte Liste wie `read,start,run:developer`; ohne sie sind alle Rechte vergeben; ein unbekanntes Recht beendet den Start |
| `--read-only` | Kurzform für `--rights read`; lesende Werkzeuge arbeiten, die anderen werden nicht angeboten; nicht mit `--rights` kombinierbar |
| `--root`, `--lang`, `--state-dir`, `--stall-minutes` | wie in der Kommandozeile, siehe [Handbuch](manual.de.md) |
| `--allowed-root <verzeichnis>` | begrenzt `start_instance` und `run_mergewarden` auf Repos unterhalb dieses Verzeichnisses; wiederholbar, oder `MERGEWARDEN_MONITOR_ALLOWED_ROOTS` als Liste, getrennt wie `PATH`. Das Verzeichnis muss existieren. Ein Repo außerhalb, eines, das nicht existiert, ein Link, der hinausführt, und eines, dessen Top-Level oder Git-Verzeichnis (wie `git rev-parse` es meldet, also auch eine `.git`-Datei, die woandershin zeigt) außerhalb liegt, werden mit dem Grund `not_allowed` und dem Pfad abgelehnt, bevor etwas startet. Der Server startet und führt im aufgelösten Pfad aus; ein wartender Start trägt die Wurzeln und Harnesses des Servers, der ihn eingereiht hat, und jeder Prozess, der ihn abarbeitet, hält sie ein, neben seinen eigenen (`serve` prüft sie, die Kommandozeile lässt einen solchen Start in der Warteschlange); er bleibt in der Warteschlange, wenn dieser Server ihn nicht starten darf. Es zählen nur diese Argumente und diese Variable: Keine Datei in einem Repo kann die Grenze anheben. Ohne Wurzel ist nichts begrenzt |
| `--allowed-harness <name>` | begrenzt das `harness` von `start_instance` für einen Agenten auf `claude-code` oder `opencode`; wiederholbar, oder `MERGEWARDEN_MONITOR_ALLOWED_HARNESSES` mit Kommas getrennt. Ein anderes Harness wird mit dem Grund `not_allowed` abgelehnt; auch der Standard `claude-code` zählt als Harness. Ohne Angabe ist nichts begrenzt |
| `--claude-projects <verzeichnis>` | wo die Transkripte von Claude Code gesucht werden; eine Session trägt `input_tokens`, `output_tokens`, `cache_write_tokens` und `cache_read_tokens`, siehe [Handbuch](manual.de.md); die Zahlen gelten für den Worktree, jeder Prozess eines Laufs trägt also dieselben, und sie dürfen nicht addiert werden |
| `--max-instances`, `--total-budget` | Grenze und Budget des [Parallelbetriebs](manual.de.md#parallelbetrieb) für jede Instanz, die `start_instance` startet; kein Feld eines Werkzeugs ändert sie |

Die Umgebungsvariablen der Kommandozeile gelten ebenso (`MERGEWARDEN_MONITOR_ROOT`, `MERGEWARDEN_MONITOR_LANG`,
`MERGEWARDEN_MONITOR_STATE_DIR`, `MERGEWARDEN_MONITOR_MAX_INSTANCES`, …). Eine unbekannte Option beendet das
Programm mit Exit-Code 2; `--role` wird mit dem Hinweis abgelehnt, dass die Rolle zu jedem Aufruf gehört.

## Rechte

Die Rechte stehen beim Start des Servers fest, und kein Werkzeug ändert sie (HEX-11). Ohne `--rights` hat der Server
alle.

| Recht | Erlaubt |
| --- | --- |
| `read` | `list_instances`, `instance_status`, `tail_instance` und `snapshot`; jeder Server hat es, auch wenn die Liste es nicht nennt |
| `start` | `start_instance` |
| `stop` | `stop_instance` |
| `run:<rolle>` | `run_mergewarden` mit dieser Rolle (`analyst`, `developer`, `reviewer`, `tester` oder `human`); das Recht gehört zur Rolle des Aufrufs, `run:developer` erlaubt also keinen Befehl als `human` |

Ein Werkzeug, das kein Recht öffnet, steht nicht in `tools/list`: Der Agent sieht es nicht, und seine Beschreibung
bleibt aus dem Kontext. Ein Aufruf, den die Rechte nicht decken, wird mit `reason.kind` `missing_right` abgelehnt,
und die Meldung nennt das fehlende Recht, etwa `run:human`. Die Rechte ändern nicht, wer der Server ist: Die Rolle
gehört weiter zum einzelnen Aufruf, und mergewarden prüft weiter, was die Rolle darf. `start_instance` braucht nur
`start`, welche Rolle auch angegeben wird, denn mergewarden lehnt `human` für einen Agenten und einen Broker selbst
ab. Die Rechte begrenzen, was der Server tut; in welchen Repos er starten darf, begrenzen sie nicht.

## Ergebnisse

Jedes Werkzeug antwortet mit Text in der Sprache des Servers und mit `structuredContent`, dessen Feld `state`
sagt, was geschah:

| `state` | Bedeutung |
| --- | --- |
| `ok` | das Werkzeug hat seine Arbeit getan |
| `queued` | der Start wartet in der Schlange auf Platz `position` |
| `rejected` | der Aufruf wurde abgelehnt, nichts ist geschehen; `reason.kind` ist `invalid`, `missing_right`, `coding_agent`, `unknown_instance`, `duplicate` oder `over_budget`, `reason.message` sagt warum |
| `failed` | mergewarden lief und hatte keinen Erfolg (`run_mergewarden`); Exit-Code und Ausgabe sind dabei |
| `error` | ein Port scheiterte, etwa an einem nicht lesbaren Register, oder mergewarden lehnte einen Start sofort ab; `reason.message` enthält dann Exit-Code und letzte Zeilen |

`rejected`, `failed` und `error` setzen außerdem `isError`. Ein unbekanntes Feld in den Argumenten ist ein
Protokollfehler, der das Feld nennt. Wie jeder Aufruf der Kommandozeile startet jedes Werkzeug zuerst die
wartenden Starts, sobald Platz frei ist, außer bei einem nur lesenden Server; was dabei scheitert, steht in
`warnings`.

## Werkzeuge

| Werkzeug | Argumente | Was es tut |
| --- | --- | --- |
| `list_instances` | keine | die Instanzen (pid, Ticket, Zustand, Worktree), die wartenden Starts und die Kapazität |
| `instance_status` | `pid` | eine Instanz mit ihrem Lauf (Phase, Nacharbeiten, Eskalation, Pull Request) und ihrer Sitzung |
| `start_instance` | `repo`, `ticket`, `role`, optional `kind` (`agent` oder `broker`), für einen Agenten `budget` (Dollar) und optional `time_limit` (Minuten) und `harness` | startet `mergewarden agent` bzw. `mergewarden broker start` im Worktree des Tickets; über der Grenze wartet der Start, über dem Budget und für ein laufendes Ticket wird er abgelehnt |
| `stop_instance` | `pid` | stoppt eine Instanz: zuerst TERM, nach der Frist KILL |
| `tail_instance` | `pid`, optional `lines` (20) | die letzten Zeilen der Ausgabe einer Instanz |
| `snapshot` | keine | Instanzen mit Lauf und Sitzung, wartende Starts, Kapazität und was nicht lesbar war |
| `run_mergewarden` | `repo`, `ticket`, `command`, `role`, optional `args` und `timeout_minutes` (30) | führt `mergewarden --role <rolle> <befehl> <argumente>` im Worktree des Tickets aus und gibt `exit_code`, `stdout`, `stderr` und `timed_out` zurück |

`role` ist `analyst`, `developer`, `reviewer`, `tester` oder `human`. `run_mergewarden` lehnt `agent` und
`broker` ab, die `start_instance` startet, und die Argumente `--role`, `--lang`, `--project`, `--state-file`,
`--rules-dir` und `--config-branch`: Rolle und Sprache setzt der Monitor, und der Befehl bleibt im Worktree
seines Tickets. Aus demselben Grund gibt er `MERGEWARDEN_ROLE`, `MERGEWARDEN_PROJECT`, `MERGEWARDEN_STATE_FILE`,
`MERGEWARDEN_RULES_DIR` und `MERGEWARDEN_BASE_BRANCH` aus seiner eigenen Umgebung nie weiter.

Der `state` einer Instanz ist `starting`, `running`, `awaiting_approval`, `stalled`, `finished` („beendet“: regulär
geendet; über Tests oder Review sagt das nichts), `paused` („wartet auf dich“: der Agent hält an einem Gate),
`limit_reached` („Limit erschöpft“), `crashed`, `stopped` oder `killed`. Wann welcher gilt, sagt das Handbuch
(„Zustände“).

Für `agent` und `broker start` lehnt mergewarden `human` selbst ab. Ein Start wartet eine Sekunde: Scheitert
mergewarden darin, antwortet `start_instance` statt mit einer Instanz mit `error`, dem Exit-Code und den letzten
Zeilen von mergewarden.

Grenze und Budget zählen Instanzen. Ein Befehl von `run_mergewarden`, der selbst Programme ausführt, etwa `test`
oder `mutate`, ist keine Instanz und zählt nicht dagegen.

Ein typischer Durchlauf eines Tickets:

1. `run_mergewarden` mit `command: "start"` und `role: "developer"` legt den Lauf im Worktree an.
2. `start_instance` mit `kind: "agent"` und `role: "developer"` lässt den Coding-Agenten planen.
3. `run_mergewarden` mit `command: "approve-plan"` und `role: "human"` gibt den Plan frei.
4. `start_instance` mit `kind: "broker"` hält das Token, während der Agent den Merge Request veröffentlicht.
5. `run_mergewarden` mit `command: "finish"` und `role: "human"` schließt den Lauf ab.

## Einbindung

Die Einbindung in ein Harness entscheidet, welcher Agent für die Person handeln darf. Sie gehört zu
APPROVAL-02: Eine Änderung an `opencode.json`, `.claude/settings.json` oder `.mcp.json` braucht eine menschliche
Freigabe. Dieses Repo bindet `monitor-mcp` selbst nicht ein. Eine
Konfiguration im Projekt liegt auch in jedem Worktree einer Instanz; der Monitor lehnt menschliche Befehle für
den Coding-Agenten dort dann Start, Stopp und Befehle ab, aber eine Konfiguration des Nutzers (außerhalb des Repos) hält den Server ganz
von Coding-Agenten fern.

**opencode** (`opencode.json`):

```json
{
  "mcp": {
    "monitor": {
      "type": "local",
      "command": ["monitor-mcp", "--lang", "de"],
      "enabled": true
    }
  }
}
```

**Claude Code**: Der Server steht in `.mcp.json` des Projekts und wird in `.claude/settings.json` erlaubt.

```json
{
  "mcpServers": {
    "monitor": {
      "command": "monitor-mcp",
      "args": ["--lang", "de"]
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

Erlaube die Werkzeuge, die starten, stoppen oder Befehle geben, nur für einen Agenten, der für die Person
handeln soll; für einen Beobachter gehört `--read-only` in den Befehl.
