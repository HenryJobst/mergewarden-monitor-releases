# mergewarden-monitor: Programme

> [English](README.md) · **Deutsch**

> Stand: Version 0.1.0, 2026-12-23

<!-- badges:start -->
[![KI-Kosten: rund 530 USD](https://img.shields.io/badge/KI--Kosten-rund_530_USD-blue)](docs/effort.de.md) [![Tests: 1223](https://img.shields.io/badge/Tests-1223-brightgreen)](docs/effort.de.md) [![Abdeckung: 93.9 %](https://img.shields.io/badge/Abdeckung-93.9_%25-brightgreen)](docs/effort.de.md) [![Downloads: noch kein Release](https://img.shields.io/badge/Downloads-noch_kein_Release-blue)](docs/effort.de.md)
<!-- badges:end -->

mergewarden-monitor zeigt die Durchläufe von [MergeWarden](https://mergewarden.de) auf einem Rechner und steuert
sie. Er liest die Durchläufe aller Repositorys unter einem Wurzelverzeichnis, startet und stoppt mehrere
MergeWarden-Instanzen in eigenen Worktrees, hält ein Limit und ein Budget über alle ein und bietet dieselben
Aktionen über ein Dashboard, eine Kommandozeile und einen MCP-Server. Die Website liegt unter
[mergewarden.de/de/monitor/](https://mergewarden.de/de/monitor/).

Dieses Repository enthält nur, was zum Herunterladen und Benutzen des Monitors gehört: die gebauten Programme,
ihre Prüfsummen, die Lizenzhinweise und die Dokumentation. Der Quellcode liegt in einem anderen, nicht
öffentlichen Repository.

## Inhalt eines Releases

Jedes Release unter [Releases](https://github.com/HenryJobst/mergewarden-monitor-releases/releases) hat je
Plattform (Linux x86_64, Linux aarch64, macOS aarch64) ein Archiv mit:

- `mergewarden-monitor`: Dashboard und Kommandozeile,
- `monitor-mcp`: der MCP-Server,
- die `LICENSE` und die Lizenzhinweise der verwendeten Bibliotheken (`NOTICE`).

`SHA256SUMS` im Release enthält die Prüfsummen aller Archive.

## Installation

1. Lade das Archiv für dein System herunter und prüfe es: `sha256sum --check --ignore-missing SHA256SUMS`.
2. Lege `mergewarden-monitor` und `monitor-mcp` in ein Verzeichnis im `PATH`.
3. Installiere auch MergeWarden; der Monitor startet `mergewarden` und liest seine Durchläufe.
4. Starte das Dashboard: `mergewarden-monitor serve --root ~/code`, dann öffne `http://127.0.0.1:8080`.

## Kompatibilität

Der Monitor liest das Laufformat, das MergeWarden schreibt, und lehnt eine Version, die er nicht kennt, mit Pfad
und Version ab. Der Abschnitt jedes Releases im [Änderungsprotokoll](CHANGELOG.de.md) nennt die Version des
Laufformats und die MergeWarden-Versionen, die es schreiben.

## Dokumentation

- [Handbuch](docs/manual.de.md): Start, Wurzelverzeichnis, Instanzen, Parallelbetrieb und Kommandozeile.
- [MCP-Server](docs/mcp.de.md): Werkzeuge, Ergebnisse und wie man `monitor-mcp` in einen Harness einbindet.
- [Glossar](docs/glossary.de.md): die Begriffe des Monitors.
- [AGENTS.de.md](AGENTS.de.md): Anweisungen für KI-Agenten, die den Monitor benutzen.
- [Sicherheit](SECURITY.de.md): unterstützte Versionen, Meldeweg für Schwachstellen, Bedrohungsmodell.

## Lizenz

Functional Source License 1.1, Apache 2.0 Future License (`FSL-1.1-ALv2`), siehe [LICENSE](LICENSE). Wer den
Monitor weitergibt, legt den Lizenztext bei.
