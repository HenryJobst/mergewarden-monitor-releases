# Änderungen

> [English](CHANGELOG.md) · **Deutsch**

> Stand: Version 0.1.0, 2026-12-23

Alle nennenswerten Änderungen an mergewarden-monitor. Die Datei wird von Hand gepflegt. `cargo xtask changelog
--check` prüft, dass der erste Abschnitt die unveröffentlichten Änderungen enthält und die englische Fassung
dieselben Abschnitte mit gleich vielen Einträgen hat; `--release` verlangt zusätzlich einen Abschnitt mit der
Version aus `Cargo.toml`.

## Unveröffentlicht

## 0.1.0 (2026-12-23)

- Behoben: Ein wartender Start trägt die Wurzeln und Harnesses des `monitor-mcp`, der ihn eingereiht hat, in
  `queue.json`; `serve` hält sie beim Abarbeiten der Warteschlange ein, und die Kommandozeile lässt einen solchen Start
  warten, sodass die Grenzen über die gemeinsame Warteschlange nicht mehr verloren gehen (#160).
- Behoben: Mit `--allowed-root` prüft der Monitor das Git-Verzeichnis des angelegten Worktrees noch einmal, weil das
  Git-Verzeichnis eines Repos zwischen Prüfung und Start ausgetauscht werden könnte; ein Start, dessen
  Git-Verzeichnis außerhalb der Wurzeln liegt, wird abgelehnt und der neue Worktree wieder entfernt (#153).
- Sicherheit: `vue-i18n` 11.5.3 und neuere Testpakete des Frontends schließen alle bekannten npm-Meldungen, und das Gate
  scheitert jetzt an neuen ab dem Schweregrad `high` (`cargo xtask frontend-audit`, CI-Job `supply-chain:frontend`) (#158).
- Behoben: Eine geplante Pipeline baut das Frontend vor `mutants-nightly`; der Job kompilierte nicht mehr, seit der
  Platzhalter in `frontend/dist` fehlte (#155).
- Behoben: Läufe mit gleicher Ticketreferenz in zwei Repos (etwa `local:7`) werden nicht mehr verwechselt: Jeder steht in
  seiner eigenen Gruppe der Warteschlange, und jeder Eintrag der Warteliste verlinkt seinen eigenen Prozess (#156).
- Behoben: Vergibt das System eine Prozesskennung erneut, nehmen `status`, `stop`, `tail` und das Dashboard die jüngste
  Instanz mit dieser Kennung statt einer älteren, beendeten; ihr Ende ändert den vermerkten Zustand der älteren nicht
  mehr, und der Live-Feed meldet zwei solche Instanzen nicht mehr ständig als geändert (#69).
- Sicherheit: Das Dashboard beantwortet nur noch Anfragen an seine eigene Adresse, `localhost`, `127.0.0.1`, `[::1]` und
  die Hosts der neuen Option `serve --allow-host <host>` (mehrfach nutzbar), sonst Status 421; eine Seite im Browser
  kann es so nicht mehr über DNS-Rebinding lesen. Ändernde Anfragen und WebSocket-Upgrades mit fremdem `Origin`
  bekommen Status 403. Wer das Dashboard unter einem anderen Namen aufruft, etwa hinter einem Proxy, muss ihn mit
  `--allow-host` nennen (#65).
- Geändert: `serve` hält den Live-Zustand in einem eigenen Thread aktuell statt innerhalb der Anfragen; ein langsames
  `mergewarden status` oder ein langsamer Host hält das Dashboard nicht mehr auf. Es sieht einmal je Sekunde nach, auch
  ohne geöffnetes Dashboard; `/api/snapshot` und `/api/updates` antworten bis zum ersten Snapshot mit Status 503 (#157).
- Hinzugefügt: `cargo xtask release-site` und der CI-Job `release-site` erneuern bei jedem Release die Download-Links und
  die Kennzahlen auf den Monitor-Seiten von mergewarden.de (Links auf die Archive des Tags und `SHA256SUMS`, der
  macOS-Link behält die vorige Version, bis sein Archiv angehängt ist, die Kennzahlen mit Datum, `lastmod` in der
  Sitemap); ein fehlender Marker stoppt den Schritt unter Nennung von Datei und Marker. Er braucht die geschützte
  Variable `SITE_RELEASE_TOKEN` (#49).
- Hinzugefügt: `monitor-mcp --rights read,start,stop,run:<rolle>` gibt dem Server nur die Rechte, die er haben soll;
  ein Werkzeug ohne Recht wird nicht aufgelistet, ein Aufruf ohne Recht wird mit dem fehlenden Recht abgelehnt
  (`missing_right`, früher `read_only`), und ein unbekanntes Recht beendet den Start. `--read-only` bleibt als Kurzform
  von `--rights read` (#44).
- Neu: `monitor-mcp --allowed-root <verzeichnis>` (wiederholbar, oder `MERGEWARDEN_MONITOR_ALLOWED_ROOTS`)
  begrenzt `start_instance` und `run_mergewarden` auf Repos unterhalb der genannten Verzeichnisse, Links aufgelöst,
  und `--allowed-harness` begrenzt das Harness eines Starts; ein Aufruf außerhalb wird mit dem Grund `not_allowed`
  abgelehnt, bevor etwas startet; ebenso ein Repo, dessen Git-Verzeichnis außerhalb liegt, benutzt wird der aufgelöste Pfad, und ein wartender Start eines anderen Prozesses wird beim Abarbeiten erneut geprüft. Es zählen nur die Argumente und die Umgebung des Servers, keine Datei in einem
  Repo, und ohne sie ist nichts begrenzt (#152).
- Behoben: Der Reiter „Läufe“ nennt, wie viele beendete Läufe er ausblendet („6 beendete Läufe ausgeblendet“),
  wenn alle Läufe beendet sind, statt „Keine Läufe.“ zu zeigen (#144).
- Geändert: Die Tests des OpenCode-Lesers bauen ihre Fixture-Datenbank einmal und kopieren sie und lassen die
  50 Runden des Schreiber-Szenarios nebeneinander laufen, mit einem `sqlite3`-Prozess je Schreiber; die langsamste
  Testdatei braucht so etwa 2 s statt 12 bis 20 s, das Szenario und das Testbudget bleiben unverändert (#126).
- Behoben: Die Kurzform `#N` eines Tickets wird vor der Benennung des Worktrees über `origin` zur vollen Referenz
  aufgelöst und legt daher keinen zweiten, leeren Worktree mehr an; ohne brauchbaren `origin` oder bei einem
  vorhandenen Kurzform-Worktree wird sie abgewiesen, mit Nennung der vollen Form (#83).
- Behoben: `build:frontend` läuft in einer eigenen Stage vor den Rust-Jobs, die `frontend/dist` einbinden, und
  verlässt sich nicht mehr auf einen Rest eines früheren Laufs auf dem Runner (#149).
- Behoben: Ein Start, der auf einen freien Platz wartet, behält sein Repo als absoluten Pfad und startet nicht mehr
  im falschen Verzeichnis, wenn ein anderer Prozess die Schlange abarbeitet; ein wartender Start, der scheitert,
  bleibt mit seiner Meldung in `list` als gescheitert stehen, bis das Ticket erneut gestartet wird (#84).
- Geändert: Ein Start, dessen Branch des Laufs (`mergewarden/<herkunft>-<projekt>-<nummer>`) schon besteht, stellt
  den Worktree auf diesen Branch statt ihn zu lösen, und lehnt den Start mit dem Namen des Worktrees ab, wenn ein
  anderer Worktree den Branch ausgecheckt hat; bisher scheiterte `open-mr` spät (#58).
- Changed: ein Start, der auf einen freien Platz wartet, nennt die Instanzen, die die Plätze belegen, mit ihrem
  Zustand und sagt, wie man eine hängende beendet; `Stalled` zählt weiter gegen die Grenze, und der Monitor beendet
  nichts von sich aus (#88).
- Behoben: Die Abfrage des Berichts eines Laufs (`mergewarden status --json`) bekommt die Host-Tokens nicht mehr in
  ihre Umgebung, weil sie die Dateien des Laufs liest und keinen Host; die kurzen Befehle und die Instanzen behalten
  sie (#140).
- Geändert: Der Monitor nimmt beim Start auch Variablen, deren Name auf `_SECRET` oder `_PASSWORD` endet, aus seiner
  Umgebung und gibt sie wie `*_TOKEN` nur dem Launcher einer Instanz und den kurzen Befehlen (#136).
- Geändert: `_KEY` kommt ins Muster. Der Quelltext von mergewarden zeigt, dass der Aufruf des Launchers
  `ANTHROPIC_API_KEY` weiter an den Launcher und den Agenten gibt; der Agent behält seine Anmeldung, und die Umgebung
  des Monitors zeigt den Schlüssel nicht mehr (#145).
- Behoben: Die Prozess-Tests warten bis zu 60 s auf ein Ereignis statt 5 s und kehren sofort zurück, wenn es eintritt;
  sie schlagen unter Last nicht mehr fehl. Das Zeitbudget von `cargo xtask test` beträgt 60 000 ms statt 40 000 ms,
  weil der erste Lauf nach einem Neubau 40,9 s und 44,3 s brauchte (#135).
- Behoben: der Titel der Regel `RUST-01` war seit #133 länger als die 200 Zeichen, die mergewarden annimmt; dadurch scheiterten `mergewarden rules` und jeder Lauf. Die Zeile ist wieder kurz, und ein Test hält jeden Regeltitel innerhalb der Grenze (#139).
- Geändert: Texte des Programms, die nicht über eine Sprachdatei laufen, sind englisch: die Fehler beim Start und in
  den Adaptern (zum Beispiel „Rejected: …“ und „format version 10 is not read“) und die Gründe einer ungültigen
  Eingabe. Das Dashboard, die Textausgabe der CLI und `monitor-mcp` bleiben deutsch und englisch; RUST-01 und
  `CONTRIBUTING.de.md` halten die Regel fest, und ein Test hält Deutsch aus diesen Texten fern (#133).
- Behoben: Der Monitor nimmt die `*_TOKEN`-Variablen beim Start aus seiner eigenen Umgebung (Linux und macOS) und
  gibt sie nur an den Launcher einer Instanz weiter; ein Agent desselben Benutzers kann sie damit nicht mehr aus
  `/proc/<pid>/environ` des Monitors oder seines Supervisors lesen; andere Variablen bleiben (#124).
- Behoben: Ein Agent, der an einem Gate endet (Exit-Code 3), erscheint als „wartet auf dich“, einer mit erschöpftem
  Limit (4) als „Limit erschöpft“ und einer, der nach einem regulären Lauf mit Exit-Code 1 endet, als beendet statt
  als abgestürzt; Broker, echte Fehlschläge und unbekannte Enden bleiben abgestürzt (#127).
- Behoben: Die Tabelle von „Wartet auf dich“ lässt sich in ihrem eigenen Bereich seitlich verschieben, den auch die
  Tastatur erreicht, statt die Seite zu verbreitern; `DESIGN.md` hält diese Regel für jede Tabelle fest (#115).
- Behoben: Ein Agent, der mit Exit-Code 0 endet, erscheint als beendet statt als abgestürzt, auch bei einem späteren
  `list` in einem anderen Prozess; ein kleiner Supervisor-Prozess zeichnet den Exit-Status jeder Instanz unter Linux
  und macOS auf, Fehlercode, Signal und unbekanntes Ende bleiben abgestürzt (#122).
- Neu: Dashboard und `monitor-mcp` zeigen die Tokens der Claude-Code-Sessions eines Laufs in vier Zahlen:
  Eingabe, Cache geschrieben, Cache gelesen und Ausgabe; die Option `--claude-projects` sagt, wo die Transkripte
  liegen (#4).
- Geändert: Die WebUI öffnet mit der Run-Konsole; „Wartet auf dich“ liegt jetzt unter `/#waiting`.
- Behoben: Im breiten Layout der Run-Konsole wählt ein Klick auf einen Lauf in der Warteschlange ihn aus und zeigt
  seine Details.


- Behoben: Ein Lauf, dessen `run.json` einen dem Monitor unbekannten Schlüssel enthält, etwa `plan_remarks` eines
  zurückgegebenen Plans, wird gelesen und erscheint mit Phase und Wartezustand; unbekannte Schlüssel werden
  ignoriert, Pflichtschlüssel, Typen und `format` werden weiter geprüft (#108).
- Geändert: Die WebUI übernimmt Phasenkette, Akteure und Wartegründe aus `mergewarden status --json`, statt sie
  abzuleiten: Der neue Port `RunReportSource` und sein Adapter `StatusReportSource` fragen den Bericht jedes Laufs
  nur ab, wenn sich `run.json` oder `log.jsonl` geändert haben, `/api/snapshot` und `/api/updates` tragen `report`
  und `report_error`, die Liste „Wartet auf dich“ folgt `waiting_for`, ein Bericht in neuerem Format erscheint mit
  einem Hinweis, ein unbekannter Code mit seinem rohen Namen, und ein gescheiterter Bericht lässt den Lauf mit
  seinen Grunddaten sichtbar; `runView.ts` entfällt (#90).
- Geändert: Die WebUI folgt `DESIGN.md`: eine dunkle Kopfleiste mit den Reitern „Wartet auf dich“ (Startseite) und
  „Läufe“, eine Zusammenfassungszeile über der Warteliste, die Phasenkette und die Schritte von Mensch und Agent
  auf der Detailseite eines Laufs, jede Farbe, Schrift und jeder Abstand als benannte Variable und jeder Text auf
  Deutsch und Englisch mit einer Sprachumschaltung, die dem Browser folgt; neue Abhängigkeit ist `vue-i18n` (#86).
- Neu: Die Aufgabenliste zeigt je Aufgabe Freigabe, letzte Aktivität sowie Eingabe- und Ausgabe-Tokens, und das
  Ticket verweist auf `/tasks/<process>`; jede Instanz von `/api/snapshot` und `/api/updates` trägt dafür
  `approval`, `last_activity` und `tokens` (#6).
- Neu: Das Dashboard zeigt die Aufgabenliste des Live-Feeds: Die neue Crate `monitor_web` liefert
  `/api/snapshot` und `/api/updates?after=<n>`, und die Vue-3-Aufgabenliste fragt sie alle 2 Sekunden ab.
  `cargo xtask frontend-check` und `frontend-build` laufen in `cargo xtask ci` und in der CI zuerst,
  `cargo xtask adr new <Slug>` beginnt eine Entscheidung, und ADR 261212-233000 hält fest: WebUI zuerst, cpui
  danach (#26).
- Behoben: Der Test `reading_while_a_writer_inserts_never_fails` scheitert nicht mehr zufällig mit „database is
  locked“: Sein Schreiber wartet mit einem Busy-Timeout auf die Sperre, und das Szenario läuft in 50 Runden (#77).
- Neu: Der Port `SessionLog` und sein Adapter `OpenCodeStore` lesen die Sessions von OpenCode aus `opencode.db`
  mit `sqlite3 -readonly`: Zeitstempel, summierte Tokens und die Sessions einer Aufgabe über ihre Kennung in
  Titel oder Verzeichnis (#3). Noch ist nichts verdrahtet.
- Geändert: Die Entscheidungen unter `docs/adr/` tragen die Kennung von mergewarden, den Zeitpunkt des ersten
  Commits (`JJMMTT-HHMMSS`), statt einer laufenden Nummer; die alte Nummer bleibt als Alias (`aliases.json`)
  erhalten, und `.mergewarden/config.json` nennt das Format. `cargo xtask adr` und die Dokumentationstests ziehen mit.
- Neu: `start --max-reviews <n>` gibt die Zahl der Review-Runden an `mergewarden agent` weiter; ohne die Option
  gilt der Standard von mergewarden: 3. Null und alles, was keine ganze Zahl ist, wird abgelehnt (#59).
- Geändert: `start --max-reviews <n>` erreicht auch den Aufruf `mergewarden review` des Agenten: Der Start hängt
  einen Prompt-Zusatz (`--prompt-append`) an, der die Option für diesen Aufruf nennt, sodass mit
  `--max-reviews 5` eine vierte Runde zählt. Ohne die Option kommt nichts hinzu (#71).
- Neu: Ein Projekt nennt Vorbereitungsschritte in `.mergewarden-monitor.json` (etwa `npm ci` in `frontend/`);
  der Monitor führt sie in jedem neu angelegten Worktree aus, bevor dort eine Instanz oder ein Befehl arbeitet,
  und ein fehlschlagender Schritt bricht den Start mit einer Meldung ab, die ihn nennt (#55).
- Geändert: Der Monitor liest das Laufformat 13, das mergewarden 0.1.1 ab Commit `49c8a1ed` schreibt; ein Lauf
  in einer anderen Version, auch 10 bis 12, ist ein Fehler mit Pfad und Version. Eine Protokollzeile ohne
  Phase, etwa ein Hinweis, wird übersprungen (ADR 261207-221031, Entscheidung 11).
- Geändert: Die Regeldateien unter `.mergewarden/` nennen die Schlüsselwörter von mergewarden ADR 261208-133817 (`MUST`,
  `SHOULD`, `Applies:`, `Excluded:`, `Paths:`, `Mode:`, `Exempt from`) in beiden Sprachen; mergewarden liest
  ab !213 nur noch diese (ADR 261207-112042, Entscheidung 3).
- Geändert: Der Bereich des Monitors auf der Website ist `mergewarden.de/monitor/` (Englisch) und
  `/de/monitor/`; seine Download-Links nennen die Version, und jedes Release erneuert sie (ADR 261207-221031,
  Entscheidung 2).
- Geändert: `SECURITY.md` beschreibt den Monitor als Stellvertreter der Person (ADR 261207-211852), den Meldeweg über
  die GitHub Security Advisories des Release-Repositorys, die unterstützten Versionen ab 0.1.0 sowie Prüfsummen,
  Hinweisdateien und Tokens des Releases. Sie gehört zu den öffentlichen Dateien.
- Neu: Release-Pipeline. Ein Tag `v<Version>` baut `mergewarden-monitor-<Version>-<Plattform>.tar.gz` für Linux
  x86_64 und aarch64 mit beiden Programmen, `LICENSE` und `NOTICE`, veröffentlicht die öffentlichen Dateien und
  das Release mit `SHA256SUMS` in `mergewarden-monitor-releases`, hängt das macOS-Archiv vom eigenen Mac an und
  pusht den Tag in den GitHub-Spiegel (`cargo xtask release-package`, `release-transfer`, `release-attach`,
  `release-mirror-tag`).
- Neu: `mergewarden-monitor --version` und `monitor-mcp --version` geben Programm und Version aus.
- Neu: `release/files.txt` nennt die Dateien des öffentlichen Release-Repositorys, mit einem eigenen README und
  `AGENTS.md` dafür. `cargo xtask release-docs` baut ihre öffentliche Form (Links auf interne Dateien und das
  private GitLab werden Klartext, ein Kopf mit Version und Datum) und scheitert an einer fehlenden, nicht
  gelisteten oder verbotenen Datei, einer fehlenden Sprache, einem toten Link oder einem zurückgelassenen Bild;
  es läuft in `cargo xtask ci` und in der CI (ADR 261207-221031).
- Neu: `CONTRIBUTING.de.md` (Voraussetzungen, Ablauf, Definition of Done, Architekturregeln, Dogfooding) und
  `AGENTS.de.md` für Coding-Agenten, beide auf Englisch und Deutsch.
- Neu: `LICENSE` (FSL-1.1-ALv2, wie bei mergewarden), `SECURITY.de.md`, dieses Änderungsprotokoll,
  `.gitattributes` und `.mailmap`. Jedes Crate nennt die Lizenz, und `cargo deny` lässt sie zu.
- Neu: `cargo xtask changelog` prüft das Änderungsprotokoll in beiden Sprachen und läuft in `cargo xtask ci` und
  in der CI.
