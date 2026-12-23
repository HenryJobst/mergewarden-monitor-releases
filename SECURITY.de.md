# Sicherheit

> [English](SECURITY.md) · **Deutsch**

> Stand: Version 0.1.0, 2026-12-23

## Unterstützte Versionen

Releases erscheinen in [`HenryJobst/mergewarden-monitor-releases`](https://github.com/HenryJobst/mergewarden-monitor-releases),
beginnend mit 0.1.0. Sicherheitskorrekturen gibt es für das neueste Release und für `main`; ein älteres Release
bekommt keine, aktualisiere also auf das neueste.

## Schwachstelle melden

Bitte melde eine Schwachstelle nicht in einem öffentlichen Issue oder Merge Request. Melde sie stattdessen
vertraulich über die [GitHub Security Advisories](https://github.com/HenryJobst/mergewarden-monitor-releases/security/advisories/new)
des Release-Repositorys.

Bitte nenne:

- die betroffene Version oder den Commit,
- den Befehl oder Codepfad, der das Problem auslöst,
- die Auswirkung und, wenn vorhanden, eine Reproduktion,
- ob die Schwachstelle schon öffentlich ist.

Du bekommst eine Bestätigung, dass die Meldung angekommen ist, und Nachricht über den Fortschritt der Korrektur.
Wenn du willst, nennt die Veröffentlichung deinen Namen.

## Bedrohungsmodell

Der Monitor ist ein lokales Werkzeug auf einem Rechner. Er liest:

- Argumente der Kommandozeile und Umgebungsvariablen,
- die Laufverzeichnisse von mergewarden (`.mergewarden/runs/`) in allen Repositorys unter dem Wurzelverzeichnis,
- sein eigenes Zustandsverzeichnis mit den Instanzen und ihrer Ausgabe.

Er startet `mergewarden` als Kindprozess, stellt das Dashboard auf `127.0.0.1` bereit und bietet den MCP-Server
`monitor-mcp` über Standardein- und -ausgabe einem Agenten an, den die Person einbindet.

Der Monitor ist Stellvertreter der Person (ADR 261207-211852): Über die
Kommandozeile und `monitor-mcp` gibt er mergewarden-Befehle mit jeder Rolle, die mergewarden kennt, auch
`human`, zum Beispiel `approve-plan` oder `finish`. Ein Agent mit `monitor-mcp` kann also Pläne freigeben und
Läufe abschließen.

Sicherheitsziele:

- **Nur lesend gegenüber mergewarden.** Der Monitor schreibt nie in die Dateien eines Laufs. Eine beschädigte
  oder unbekannte Datei wird gemeldet, nicht erraten.
- **Freigaben bleiben bei mergewarden.** Der Monitor reicht die Rolle eines Aufrufs durch; mergewarden prüft
  die Rechte der Rolle und protokolliert die Freigabe (FI-01). Einen eigenen Kanal für Freigaben hat der Monitor
  nicht, und das Dashboard hat keine Aktion, die einen Plan oder einen Merge freigibt. mergewarden lehnt `human`
  für `mergewarden agent` und `broker start` selbst ab; der Monitor umgeht das nicht.
- **Kein Coding-Agent handelt über den Monitor.** Nennt `MERGEWARDEN_ROLE` eine Agentenrolle oder liegt das
  Arbeitsverzeichnis in den Worktrees der Instanzen, läuft der Monitor für einen Coding-Agenten und lehnt jeden
  Start, Stopp und Befehl ab, in der Kommandozeile und in `monitor-mcp`; lesen bleibt erlaubt (FI-05). So kann ein
  Coding-Agent weder als `human` handeln noch eine andere Rolle als seine eigene annehmen.
- **Ein beobachtender Agent kann nicht handeln.** `monitor-mcp --read-only` bietet `start_instance`,
  `stop_instance` und `run_mergewarden` nicht an und lehnt sie mit dem fehlenden Recht ab, wenn sie trotzdem
  aufgerufen werden. `--rights` gibt einem Agenten nur einen Teil davon, etwa `read,run:developer`; ein unbekanntes
  Recht beendet den Start.
- **Ein Server kann an Repos und Harnesses gebunden werden.** `--allowed-root` und `--allowed-harness` (oder ihre
  Umgebungsvariablen) begrenzen `start_instance` und `run_mergewarden` auf die genannten Wurzeln, Links aufgelöst und das
  Git-Verzeichnis des Repos, wie `git rev-parse` es meldet, mitgeprüft, und `start_instance` auf die genannten
  Harnesses. Ein wartender Start trägt die Grenzen des Servers, der ihn eingereiht hat, und jeder Prozess, der ihn abarbeitet, hält sie ein, neben seinen eigenen: `serve` löst das Repo auf und prüft Wurzeln, Harness und Git-Verzeichnis, und ein Prozess, der das nicht kann (die Kommandozeile), lässt den Start in der Warteschlange (#160).
  Wer unter einer erlaubten Wurzel schreiben darf, könnte zwischen der Prüfung und dem Start das Git-Verzeichnis
  austauschen; deshalb prüft der Monitor den Worktree, den er angelegt (oder wiederverwendet) hat, noch einmal und
  lehnt den Start ab, wenn das gemeinsame Git-Verzeichnis, das Git von innen meldet, außerhalb der Wurzeln liegt;
  einen eben angelegten Worktree nimmt er dann wieder aus dem Repo heraus (#153). Die Grenze kommt nur aus den Argumenten und der Umgebung des
  Servers; keine Datei in einem Repo hebt sie an. Ohne sie ist nichts begrenzt, wer eine Einbindung an einen Ort
  binden will, muss ihn also nennen (#152).
- **Getrennte Arbeitskopien.** Jede Instanz läuft in einem eigenen Worktree unter dem Zustandsverzeichnis. Vor
  einem Start prüft der Monitor, dass der Worktree dort liegt, und lehnt den Start sonst ab.
- **Grenzen.** Ein Limit für laufende Instanzen und ein optionales Budget über alle zugesagten Kosten bremsen
  außer Kontrolle geratene Starts. Über dem Budget wird ein Start abgelehnt.
- **Keine Geheimnisse im Zustand.** Das Zustandsverzeichnis enthält die Ticketreferenz, die Pfade und die
  Ausgabe der Instanzen, aber keine Tokens. Die Ausgabe kann trotzdem enthalten, was ein Agent ausgegeben hat;
  veröffentliche sie nicht.
- **Keine fremde Seite erreicht das Dashboard.** Der Server beantwortet nur Anfragen an seine eigene Adresse, an die
  Namen des Loopbacks und an die Hosts aus `--allow-host` (sonst 421); DNS-Rebinding hilft einer Seite im Browser also
  nicht. Ändernde Anfragen und WebSocket-Upgrades mit dem `Origin` eines anderen Hosts werden abgelehnt (403).
- **Kein `unsafe`.** Es ist im ganzen Workspace verboten.

Grenzen des Modells:

- **Nur vertrauenswürdige Repositorys.** `git worktree add` führt die Hooks und die konfigurierten Programme des
  Repositorys aus (zum Beispiel `post-checkout` oder `core.fsmonitor`). Richte den Monitor nur auf Repositorys,
  deren Git-Konfiguration du vertraust, wie vor einem `git checkout`.
- **Wer `monitor-mcp` einbindet, gibt die Freigaben ab.** Wer den Server ohne `--read-only` oder `--rights` einbindet,
  entscheidet, dass dieser Agent für die Person handelt; die Einbindung braucht eine menschliche Freigabe
  (APPROVAL-02). Inhalte, die in den Kontext des Agenten gelangen, etwa ein Ticket oder ein Diff, können seine
  Freigaben lenken. Binde den Server nur für einen Agenten ein, der freigeben soll, und gib einem beobachtenden
  Agenten `--read-only`, einem Agenten, der nur einen Teil tut, nur die Rechte für diesen Teil.
- **Derselbe Benutzer, dieselben Rechte.** Jeder Prozess desselben Benutzers erreicht das Dashboard auf
  `127.0.0.1` und kann das Zustandsverzeichnis lesen. Der Monitor schützt nicht vor anderen Prozessen dieses
  Benutzers.

## Lieferkette

- `cargo deny` (`deny.toml`) prüft Lizenzen, Sicherheitsmeldungen, Verbote und Quellen der Abhängigkeiten
  (`cargo xtask deny`). Die Liste der erlaubten Lizenzen ist bewusst kurz und wächst nur durch Entscheidung.
- `npm audit` prüft die npm-Pakete des Frontends auf Sicherheitsmeldungen (`cargo xtask frontend-audit`); ab dem
  Schweregrad `high` scheitert das Gate.
- `gitleaks` durchsucht die Git-Historie nach versehentlich eingecheckten Geheimnissen (`cargo xtask secrets`).
- Die Toolchain ist in `rust-toolchain.toml` festgelegt, die Werkzeuge der CI sind auf Versionen festgelegt, und
  ihre Downloads werden gegen Prüfsummen geprüft (`docs/tools.de.md`).
- Die Release-Archive baut die CI aus einem geschützten Tag `v<version>`. Jedes Release enthält `SHA256SUMS`
  zum Prüfen des Downloads, und jedes Archiv enthält `LICENSE` und `NOTICE` mit den Lizenzen der Abhängigkeiten
  (`cargo-about`).
- Die CI erreicht GitHub mit fein granulierten Tokens des Eigentümers: je ein Repository, die kleinsten Rechte,
  90 Tage Laufzeit, als geschützte und maskierte Variablen hinterlegt und nie auf einer Kommandozeile oder in
  einer Datei (Architektur, Kapitel 7, „Release“).

## Geltungsbereich

Dazu gehören Schwachstellen in diesem Repository, besonders Wege, eine Instanz außerhalb ihres Worktrees oder an
den Grenzen vorbei zu starten, Wege, auf denen ein Coding-Agent über den Monitor handelt oder ein Server mit
`--read-only` überhaupt handelt, Wege zu einem Befehl, den mergewarden nicht prüft, unsicherer Umgang mit Dateien
und Prozessen, offengelegte Tokens und Probleme in Abhängigkeiten. Schwachstellen in mergewarden selbst oder in
externen Werkzeugen (Rust-Toolchain, `cargo-deny`, `gitleaks`, Agent-Harnesses) gehören nicht dazu; bitte melde
sie dort.
