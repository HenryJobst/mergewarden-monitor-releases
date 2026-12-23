# Anweisungen für KI-Agenten

> [English](AGENTS.md) · **Deutsch**

> Stand: Version 0.1.0, 2026-12-23

## Zweck

Dieses Repository verteilt die gebauten Programme von mergewarden-monitor, dem lokalen Werkzeug, das die
Durchläufe von MergeWarden auf einem Rechner zeigt und steuert. Hier liegt **kein Quellcode**: nichts zu bauen und
nichts zu ändern.

## Installation

1. Lade das Archiv des neuesten Releases für das System von
   [Releases](https://github.com/HenryJobst/mergewarden-monitor-releases/releases) herunter. Die Archive heißen
   `mergewarden-monitor-<Version>-<Ziel>.tar.gz`.
2. Prüfe die Prüfsumme gegen `SHA256SUMS` im Release (`sha256sum --check --ignore-missing SHA256SUMS`), bevor
   du etwas ausführst.
3. Lege `mergewarden-monitor` und `monitor-mcp` in ein Verzeichnis im `PATH`. MergeWarden muss ebenfalls
   installiert sein.

Nichts davon braucht Rust oder einen Compiler. Ein Agent führt keine Skripte aus dem Netz aus und installiert nur,
worum die Nutzerin ihn bittet.

## Benutzung

Die Kommandozeile zeigt und steuert die Instanzen:

```bash
mergewarden-monitor list
mergewarden-monitor start <Repo> <Ticket> --budget <Dollar>
mergewarden-monitor stop <PID>
```

Der MCP-Server `monitor-mcp` bietet dieselben Aktionen als Werkzeuge über stdio an. Das
[MCP-Handbuch](docs/mcp.de.md) beschreibt die Werkzeuge und wie man den Server in einen Harness einbindet.

## Regeln für Agenten

- **Der Monitor handelt für die Person.** Ein Agent mit `monitor-mcp` kann Instanzen starten und MergeWarden
  Befehle mit der Rolle `human` geben, etwa einen Plan freigeben. Nutze das nur für das, worum die Person
  gebeten hat. Ohne einen solchen Auftrag binde den Server mit `--read-only` ein.
- **Ein Coding-Agent einer Instanz benutzt den Monitor nicht.** Der Monitor lehnt Start, Stopp und Befehle ab,
  wenn er für einen solchen Agenten läuft; ein Agent umgeht das nicht, etwa indem er Umgebung oder
  Arbeitsverzeichnis ändert.
- **Budgets und Limits gehören der Person.** Ein Agent erhöht `--total-budget`, `--max-instances` oder das
  `--budget` eines Starts nicht, um an einer Ablehnung vorbeizukommen.
- **Zugangsdaten bleiben bei der Person.** Tokens kommen nie in Befehle, Dateien, Tickets oder Protokolle.

## Weitere Informationen

- [Handbuch](docs/manual.de.md), [MCP-Server](docs/mcp.de.md) und [Glossar](docs/glossary.de.md).
- Website: [mergewarden.de/de/monitor/](https://mergewarden.de/de/monitor/).

## Lizenz

Functional Source License 1.1, Apache 2.0 Future License (`FSL-1.1-ALv2`), siehe [LICENSE](LICENSE).
