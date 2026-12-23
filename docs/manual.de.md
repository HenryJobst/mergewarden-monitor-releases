# Handbuch

> [English](manual.md) · **Deutsch**

> Stand: Version 0.1.0, 2026-12-23

mergewarden-monitor beobachtet die Läufe von mergewarden auf
einer Maschine und startet und stoppt mergewarden-Instanzen. Dieses Handbuch beschreibt, was das
Programm heute kann. Jedes Ticket, das die Bedienung ändert, ergänzt dieses Handbuch (Regel DOC-01).

## Bauen

Die Toolchain kommt aus `rust-toolchain.toml`. Das Binärprogramm enthält das Frontend, deshalb wird zuerst das
Frontend gebaut:

```
npm --prefix frontend ci
npm --prefix frontend run build
cargo build --release -p mergewarden-monitor
```

Das Programm liegt danach unter `target/release/mergewarden-monitor`. Das lokale Gate ist `cargo xtask ci`; welche
Werkzeuge es braucht, steht in docs/tools.de.md. Mit `--version` allein geben `mergewarden-monitor` und
`monitor-mcp` Programm und Version aus.

## Release

Jedes Release ist ein Archiv je Plattform (Linux x86_64, Linux aarch64, macOS aarch64) im öffentlichen Repository
[mergewarden-monitor-releases](https://github.com/HenryJobst/mergewarden-monitor-releases/releases):
`mergewarden-monitor-<Version>-<Plattform>.tar.gz` mit `mergewarden-monitor` (Frontend eingebettet),
`monitor-mcp`, `LICENSE` und `NOTICE`, den Lizenzhinweisen der verwendeten Bibliotheken. `SHA256SUMS` im Release
enthält die Prüfsummen aller Archive:

```
sha256sum --check --ignore-missing SHA256SUMS
tar -xzf mergewarden-monitor-<Version>-<Plattform>.tar.gz
mergewarden-monitor-<Version>-<Plattform>/mergewarden-monitor --version
```

Die Linux-Programme brauchen glibc 2.31 oder neuer. Ein Release entsteht aus einem Tag `v<Version>`, der die
Version aus `Cargo.toml` nennt; die Jobs, die Tokens und ihre Erneuerung beschreibt die
Architektur, Kapitel 7.

## Starten

```
mergewarden-monitor serve [--root <verzeichnis>] [--lang de|en] [--state-dir <verzeichnis>] [--stall-minutes <minuten>]
                          [--max-instances <n>] [--total-budget <dollar>]
                          [--claude-projects <verzeichnis>] [--allow-host <host>]...
```

`serve` startet den Dashboard-Server; ohne Unterkommando gibt das Programm seine Hilfe aus (siehe
[Kommandozeile](#kommandozeile)). Der Server prüft zuerst die Läufe unter dem Wurzelverzeichnis (siehe unten). Danach liefert es das Dashboard
unter `http://127.0.0.1:8080` aus, bis es mit Strg-C beendet wird. Adresse und Port stehen vorerst fest.

Eine Seite in deinem Browser darf das Dashboard nicht hinter deinem Rücken erreichen (#65). Der Server beantwortet
deshalb nur Anfragen, deren `Host`-Header seine eigene Adresse, `localhost`, `127.0.0.1` oder `[::1]` nennt, und zwar
auf jedem Pfad; jeder andere Host bekommt Status 421. Hinter einem Proxy oder unter einem weiteren Namen der Maschine,
etwa ihrem MagicDNS-Namen, startest du `serve` mit `--allow-host <host>` (mehrfach nutzbar; ein Name oder eine Adresse
ohne Schema, Port und Pfad). Eine Anfrage, die etwas ändert (jede Methode außer `GET` und `HEAD`), und ein
WebSocket-Upgrade werden mit Status 403 abgelehnt, wenn ihr `Origin`-Header einen anderen Host nennt; ohne diesen Header
gehen sie durch. Der Port spielt keine Rolle. Eine Anmeldung ist das nicht: Wer den Port erreicht, liest das Dashboard.

Das
Dashboard zeigt über der Aufgabenliste den Bereich „Wartet auf dich“: jeden Lauf, der auf eine Plan-Freigabe, eine
Code-Freigabe oder eine Entscheidung nach einer Eskalation wartet, die älteste Wartezeit zuerst, mit dem Ticket
(ein Link auf `/tasks/<process>`), der Art (`plan approval`, `code approval` oder `escalation`), dem Beginn der
Wartezeit und dem Text zum Entscheiden (die Plan-Datei, der Link des Merge Requests oder die Ursache der
Eskalation). Er wendet dieselbe Regel an wie der Befehl `waiting`; ein Lauf, der auf nichts Menschliches wartet,
erscheint nicht, und ein Lauf, der zu warten beginnt oder nicht mehr wartet, erscheint bzw. verschwindet
innerhalb des Abfrageintervalls, ohne Neuladen. Der Bereich zeigt nur; das Handeln aus ihm gehört nicht dazu.
Ein Lauf in der Phase `merge-request`, dessen Merge Request der Host als gemergt meldet, zeigt statt `code approval` die
Art `merged unfinished` („gemergt, Lauf nicht abgeschlossen“): Niemand muss mehr den Code ansehen, jemand muss den Lauf
abschließen (#141, ADR 261222-113557). Die Konsole fragt den Host über
`glab` (GitLab) oder `gh` (GitHub); beide müssen installiert und angemeldet sein oder ihr Token aus den Host-Tokens des
Monitors bekommen. Gefragt werden nur `github.com`, `gitlab.com` und die Hosts aus `MERGEWARDEN_MONITOR_MERGE_HOSTS` (kommagetrennt als `gitlab:HOST` oder `github:HOST`, ohne
Schema; ein Host gehört zu genau einer Forge), weil die Adresse aus einer Datei im Worktree stammt und die Programme ihr Token an jeden Host senden. Ohne das
Programm, bei einem fehlgeschlagenen Aufruf oder nach 5 Sekunden bleibt der Stand
unbekannt, und der Lauf steht wie bisher in der Liste. Der CLI-Befehl `waiting` und `monitor-mcp` fragen den Host nicht.
Wartet der Lauf auf `finish` und ist die Planfreigabe älter als 86 400 Sekunden (die Grenze von mergewarden,
henry/mergewarden#263), nennt die Laufseite diese Ursache und zeigt keinen Befehl (#142). Darunter steht die
Aufgabenliste: eine Zeile je Instanz mit Ticket (ein Link auf `/tasks/<process>`), Phase,
Zustand, Freigabe (`approved`, `awaiting` oder `none`), letzter Aktivität (der Zeit, zu der der Lauf in seine
Phase eintrat) und der gesamten Eingabe und Ausgabe seiner Sessions in Tokens; ein Strich steht, wo es keinen Lauf oder keine
Session gibt. Ein Phasenwechsel erscheint innerhalb des Abfrageintervalls in der Liste, ohne Neuladen. Ein Klick auf das Ticket öffnet die Detailansicht `/tasks/<process>` (sie
funktioniert auch nach einem Neuladen): die Phasenübergänge und die Freigabe des Plans in zeitlicher Reihenfolge
mit ihren Zeitstempeln, die Eskalation mit ihren Ursachen, die Antworten auf Rückfragen sowie die vier Token-Zahlen. Texte von Eskalationen und Antworten erscheinen im Klartext, ohne Redaktion. Ein neuer Übergang
einer laufenden Aufgabe erscheint in dieser Ansicht innerhalb des Abfrageintervalls, ohne Neuladen; eine
unbekannte Aufgabe wird als nicht gefunden gemeldet. Es liest einmal
`/api/snapshot` und fragt alle 2 Sekunden `/api/updates?after=<n>` nach dem, was sich geändert hat; beide
antworten mit JSON in den Feldnamen von `--json`. Bis `serve` seinen ersten Snapshot hat, antworten beide mit Status 503.
Ein `after`, das keine Zahl ist, beantwortet der Server mit Status 400, ein `after`, das älter als der Puffer ist, mit einem neuen Snapshot. Während das Frontend entwickelt
wird, liefert `npm --prefix frontend run dev` es mit einem Proxy von `/api` an `127.0.0.1:8080` aus; ein
laufendes `serve` liefert dann die Daten.

## Weboberfläche

Das Dashboard folgt DESIGN.de.md (#86). Eine dunkle Kopfleiste trägt den Namen „mergewarden
monitor“, die Reiter „Konsole“ (die Startseite), „Wartet auf dich“ und „Läufe“ und rechts die Sprachumschaltung. „Wartet auf
dich“ (`/#waiting`) beginnt mit einer Zusammenfassungszeile, die zählt, was wartet („2 Dinge warten auf dich“), über der Tabelle
der Einträge; „Läufe“ zeigt die Aufgabenliste, und ein Klick auf ein Ticket öffnet die Detailseite
`/tasks/<process>`. Der Reiter „Läufe“ hat die Adresse `/#runs`. Ist die Aufgabenliste breiter als das Fenster,
lässt sie sich in ihrem eigenen Bereich seitlich verschieben, den auch die Tastatur erreicht. Auch die
Tabelle von „Wartet auf dich“ lässt sich seitlich verschieben, wenn sie breiter als das Fenster ist, in ihrem eigenen
Bereich, den auch die Tastatur erreicht. Die Detailseite zeigt außerdem die Phasenkette des
Laufs, jede Phase mit Symbol und Text und die aktuelle hervorgehoben, worauf der Lauf wartet (`waiting_for`) und den
nächsten Schritt, darunter die Schritte der Menschen und der Agenten, je mit ihrem Akteur. All das stammt aus
`mergewarden status --json`: Das Dashboard leitet weder Phasenzustand noch Akteur noch Wartegrund selbst ab, und die
Liste „Wartet auf dich“ folgt `waiting_for` dieses Berichts. Der Monitor fragt den Bericht nur ab, wenn sich
`run.json` oder `log.jsonl` eines Laufs geändert haben, und braucht dafür das installierte `mergewarden`. Ein Bericht
in neuerem Format wird gelesen, soweit er passt, und die Seite sagt, dass die Anzeige unvollständig sein kann; ein
Code, den die Sprachdateien nicht kennen, erscheint mit seinem rohen Namen und der Markierung „unbekannt“. Das gilt auch für die Aktionen der Schritte, den nächsten Schritt und die Eskalationsursache. Freier Text
des Laufs (der Grund eines Schritts, die Ursachen einer Eskalation und die Antworten) wird nicht übersetzt und steht
als Zitat in Anführungszeichen. Scheitert
der Bericht eines Laufs, bleibt der Lauf mit seinen Grunddaten (Phase, Freigabe, die Phasenübergänge des Protokolls)
in den Listen, und die Seite nennt den Fehler am Lauf; nur Phasenkette, Akteure und Wartegrund fehlen.

Der Reiter „Konsole“ (`/` oder `/#console`), mit dem das Dashboard öffnet, zeigt das Gerüst der Run-Konsole (#109, Teil 1 von 6): unter der Kopfleiste
(48 px) drei angedockte Spalten, die Warteschlange (360 px), den Lauf und den Inspektor (340 px), unten die
Statusleiste (28 px). Die Warteschlange (#110, Teil 2 von 6) listet die Läufe in drei Gruppen, wie der Server sie sortiert: „Wartet auf
dich“ (die älteste Wartezeit zuerst), „Läuft“ und „Heute beendet“ (die neuesten zuerst; der Tag ist der lokale Tag
des Rechners, auf dem der Monitor läuft). Jeder Lauf zeigt sein Ticket und eine Statusmarke aus Symbol und Text:
„●“ Wartet, „▶“ Läuft, „✓“ Beendet; ein beendeter Lauf, dessen Agent an einem Gate pausiert oder sein Limit
erschöpft hat, zeigt „!“ mit „Wartet auf dich“ oder „Limit erschöpft“, ein anderer, der nicht sauber fertig wurde,
„?“ und den Rohnamen seines Zustands. Der erste wartende Lauf ist vorgewählt, sonst der erste laufende; gibt es keinen von
beiden, sagt es ein Text. Die Spalte des Laufs (#111, Teil 3 von 6) zeigt den vorgewählten Lauf: sein Ticket, die
Phasenkette, den Kasten „Zu entscheiden“ und die Schritte (dieselbe Liste wie auf der Seite des Laufs). Der Kasten
erscheint, solange der Lauf auf einen Menschen wartet, und zeigt, was zu tun ist, und den Befehl, den der Server
dafür baut, zum Beispiel `mergewarden-monitor run <repo> <ticket> approve-plan --role human`
(`confirm-merge-ready` bei einem Halt, `finish` bei der Code-Freigabe, `answer` mit dem Platzhalter `-- "<answer>"`
für den Text einer Antwort); eine Art des Wartens, die der Server nicht kennt, zeigt ihren Rohnamen und keinen
Befehl. Der Kasten enthält kein Bedienelement: der Monitor zeigt den Befehl und führt ihn nicht aus. Der Inspektor
zeigt die Kennwerte des Laufs als Definitionsliste, Wartegrund und nächsten Schritt zuerst, danach die Prozesse
und die Tokens; ohne Bericht zeigt er Phase, Zustand, Prozesse und Tokens aus den Grunddaten, und Wartegrund,
nächster Schritt und Freigabe zeigen „–“. Die Tasten und die Adresse (#113, Teil 5 von 6): Pfeil auf und Pfeil ab wählen den vorigen und den nächsten Lauf in der
Reihenfolge der Warteschlange (an beiden Enden bleibt die Auswahl stehen), Pfeil links und Pfeil rechts bewegen den
Fokus zwischen den drei Spalten (der erste Druck fokussiert die Warteschlange); die fokussierte Spalte hat einen
sichtbaren Rahmen. Die Tasten bleiben unberührt, solange der Fokus in einem Eingabefeld, einer Auswahlliste oder
einem editierbaren Element liegt und solange Strg, Alt, Meta oder Umschalt gehalten wird. Die Statusleiste nennt die
Tasten. Der gewählte Lauf steht in der Adresse als `/#console/<Prozess>`; ein Link mit dieser Adresse wählt den Lauf,
und eine Adresse mit unbekanntem Prozess fällt auf den vorgewählten Lauf zurück. Die anderen Reiter bleiben wie sie
sind.
Unter 60 rem (#114, Teil 6 von 6) zeigt die Konsole eine Spalte: die Schaltflächen „Warteschlange“, „Lauf“ und
„Inspektor“ wechseln die Ansicht, der Start ist der Lauf. Dort ist jeder Eintrag der Warteschlange eine
Schaltfläche; ein Klick darauf oder Pfeil auf und Pfeil ab mit dem Fokus in der Warteschlange wählt den Lauf und
öffnet seine Ansicht. Pfeil links und Pfeil rechts wechseln mit dem Fokus auch die Ansicht.
Die Statusleiste (#112, Teil 4 von 6) zeigt als Text „n von m Plätzen belegt“ (ein Lauf, der auf dich wartet, belegt keinen Platz, solange sein Prozess beendet ist; die
Leiste kann also weniger Plätze zeigen, als die Liste Läufe als wartend führt; #143) und die Zahl der Starts, die auf
einen Platz warten, beides wie der Server es meldet, und die Zeit der letzten erfolgreichen Abfrage (UTC). Ist die
letzte Abfrage fehlgeschlagen oder die letzte erfolgreiche älter als sechs Sekunden, steht daneben der Hinweis
„Veraltete Daten“; vor der ersten erfolgreichen Abfrage steht dort, dass es noch keine gibt. Die Leiste ist eine
Live-Region (`role="status"`), ein Screenreader meldet also jede Änderung. Sie nennt keine Tasten: die
Tastensteuerung folgt in Teil 5 (#113).
Einen Platz belegt eine Instanz, die der Monitor gestartet hat und deren mergewarden-Prozess nicht beendet ist. Ein
Lauf, der an einem Gate auf eine Person wartet, belegt keinen, weil sein Prozess beendet ist; ein Prozess, den jemand
außerhalb des Monitors gestartet hat, etwa von Hand im Terminal, steht nicht im Register und belegt ebenfalls keinen,
auch wenn er im Laufverzeichnis arbeitet (#151).
Die Maße sind die Variablen `--size-header`, `--size-queue`, `--size-inspector` und `--size-status`
aus DESIGN.md.

Jeder Text steht auf Deutsch und auf Englisch. Die Sprache folgt dem Browser (Deutsch bei einem deutschen
Browser, sonst Englisch); die Schaltflächen „Deutsch“ und „English“ in der Kopfleiste schalten um, und der
Browser merkt sich die Wahl. Die Texte stehen in `frontend/src/locales/de.json` und `en.json`, die Farben,
Schriften und Abstände als benannte Variablen in `frontend/src/styles/variables.css`; ein neuer Wert kommt zuerst
in DESIGN.md. Alle Bedienelemente sind per Tastatur erreichbar und zeigen einen Fokusring in der Akzentfarbe.

## Wurzelverzeichnis

Der Monitor sucht beobachtbare Repos unter einem Wurzelverzeichnis: im Verzeichnis selbst und in seinen direkten
Unterverzeichnissen. Ein Repo zählt, wenn es ein Verzeichnis `.mergewarden/` hat. Die Wurzel kommt in dieser
Reihenfolge aus:

1. `--root <verzeichnis>` oder `--root=<verzeichnis>` auf der Kommandozeile,
2. der Umgebungsvariable `MERGEWARDEN_MONITOR_ROOT`, wobei ein leerer Wert als nicht gesetzt gilt,
3. dem aktuellen Verzeichnis.

`--root` ohne Wert, mit leerem Wert oder mit einer weiteren Option an Stelle des Werts ist ein Fehler. Das
Programm hört dann auf, bevor es den Server startet.

## Formatprüfung beim Start

Beim Start liest der Monitor den Schlüssel `format` jeder lesbaren `run.json` unter der Wurzel (Port
`FormatCheck`, Use Case `CheckFormats`). Er versteht nur die Formatversion 13, die mergewarden 0.1.1 ab Commit
`49c8a1ed` schreibt; jede andere Version, auch 10 bis 12, liest er nicht. Ein solcher Lauf ist auch in `list`,
`watch` und im Dashboard ein Fehler mit Pfad und Version.

- Alle Läufe haben Version 13, oder es gibt keine Läufe: Der Monitor startet ohne Meldung.
- Ein Teil der Läufe hat eine andere oder keine Version: Der Monitor startet und gibt je Lauf eine Warnung auf
  stderr aus, mit Pfad, gefundener und erwarteter Version, zum Beispiel
  `warning: …/run.json: format version 10 is not read (expected: 13)`.
- Kein Lauf hat Version 13: Der Monitor lehnt den Start ab und listet jeden Lauf mit seiner Version auf.

Texte des Programms ohne Sprachdatei sind englisch: diese Meldungen, die Fehler beim Start und die Lesefehler
der Läufe. Nur das Dashboard, die Textausgabe der CLI und `monitor-mcp` laufen über Sprachdateien und bleiben
deutsch und englisch.

## Kompatibilität mit mergewarden

Der Monitor liest das Laufformat, das mergewarden schreibt. Welche Version des Formats ein Release des Monitors
liest und welche mergewarden-Versionen sie schreiben, steht im Abschnitt dieses Releases im Änderungsprotokoll
([CHANGELOG.de.md](../CHANGELOG.de.md)); eine eigene Tabelle gibt es nicht.

## Was der Monitor liest

Je Lauf liest er `run.json` (den Zustand) und `log.jsonl` (das Protokoll mit den Phasenwechseln) in
`.mergewarden/runs/<ticket>/`. Das Format beschreibt
docs/formats/mergewarden-run.de.md. Schlüssel der `run.json`, die der Monitor nicht
kennt, etwa `plan_remarks` eines zurückgegebenen Plans, werden ignoriert; der Lauf erscheint wie gewohnt.

Der Monitor schreibt nie in diese Dateien. Er sperrt sie nicht, legt keine Dateien daneben an und berührt
`run.lock` nicht. Ein Lauf, in den mergewarden gerade schreibt, ist kein Fehler: Eine Protokollzeile, die noch
geschrieben wird, wird ausgelassen, und ein Laufverzeichnis, das gerade angelegt wird, wird übersprungen. Eine
fehlende, unlesbare oder kaputte Datei ist ein Fehler mit Pfad für genau diesen Lauf; die übrigen Läufe werden
weiter gelesen.

Die Sessions von OpenCode stammen aus seiner Datenbank `~/.local/share/opencode/opencode.db` (Port
`SessionLog`, Adapter `OpenCodeStore`; noch nicht ins Dashboard verdrahtet). Dafür muss das Programm `sqlite3`
im `PATH` liegen. Der Monitor öffnet die Datenbank mit `sqlite3 -readonly`, führt ein einziges `SELECT` aus und
wartet bei einer belegten Datenbank bis zu fünf Sekunden; er schreibt, sperrt und cacht nichts und liest die
Dateien `opencode.db-wal` und `opencode.db-shm` so, wie OpenCode sie hinterlässt, sodass ein laufendes OpenCode
keinen Fehler verursacht. Eine fehlende Datei oder eine Datei, die keine Datenbank ist, ist ein Fehler mit
Pfad. Titel und Verzeichnisse der Sessions sind Daten: Der Monitor vergleicht sie nur mit einer Aufgabenkennung.

## Instanzen

Der Monitor kann mergewarden-Instanzen starten, beobachten und stoppen (Port `InstanceControl`, Use Cases
`StartInstance`, `StopInstance` und `ReadOutput`). Die Kommandozeile (#24) bietet das an, siehe unten; der MCP-Server folgt mit #25.
Die Einstellungen unten prüft das Programm schon beim Start: Ein ungültiger Wert beendet es, bevor der Server
startet.

**Start.** Eine Instanz ist ein lang laufender mergewarden-Prozess. Ein Coding-Agent führt
`mergewarden --lang <sprache> agent <ticket> --role <rolle> --non-interactive --time-limit <minuten> --harness
<harness> --budget <dollar>` und, wenn `--max-reviews <n>` angegeben ist, `--max-reviews <n>` aus, ein Broker allein (`--kind broker`) `mergewarden --lang <sprache> broker start
<ticket> --role <rolle>`. Beide laufen in einem Worktree des Repos als Arbeitsverzeichnis (siehe
[Parallelbetrieb](#parallelbetrieb)), ohne Shell und in einer eigenen Prozessgruppe, damit sie weiterlaufen,
wenn der Monitor endet. Die Eingaben werden vorher geprüft: Die Rolle ist `analyst`, `developer`, `reviewer`,
`tester` oder `human`, die Ticketreferenz hat 1 bis 200 Zeichen aus Buchstaben, Ziffern und `._:/#@+-` und
beginnt nicht mit `-`, das Zeitlimit liegt zwischen 1 und 1440 Minuten, und das Repo muss ein Verzeichnis sein.
Die Rechte der Rolle prüft mergewarden selbst; für `agent` und `broker start` lehnt es `human` ab (sein ADR
261122-104410). Ein Start wartet eine Sekunde: Scheitert mergewarden darin, scheitert der Start mit dessen
Exit-Code und letzten Ausgabezeilen als Grund. Ein Agent, der schon dann als `Paused`, `LimitReached` oder
`Finished` endet (siehe „Zustände“), wird stattdessen eingetragen.

**Durchlauf und Ticketreferenz.** Der Monitor leitet an und legt keinen Durchlauf an (#52): `mergewarden agent`
braucht einen bestehenden Durchlauf, und der einzige Weg, ihn anzulegen, ist
`mergewarden-monitor run <repo> <ticket> start`; das ruft `mergewarden start` im Worktree des Tickets auf und
lässt den Checkout des Repos in Ruhe. Lehnt mergewarden einen Start ab und der Worktree enthält keinen Durchlauf
des Tickets, endet die Meldung mit diesem Befehl und der vollen Referenz des Tickets. Das Ticket ist eine volle
Referenz wie `local:38` oder `gitlab:host/project#38`. Eine bloße Nummer wie `38` lehnen `start` und `run` ab,
bevor ein Prozess startet, weil mergewarden sie als `local:38` läse und das Issue des Hosts verfehlte; die
Meldung nennt beide Formen.
Die Kurzform `#38` löst der Monitor über das Remote `origin` des Repos zur vollen Referenz auf
(`gitlab:host/project#38`, für `github.com` `github:owner/repo#38`), bevor er den Worktree benennt; `#38` und die
volle Referenz arbeiten also im selben Worktree und rufen mergewarden mit der vollen Referenz auf. Ein `#38`
wird mit der vollen Form in der Meldung abgelehnt, wenn das Repo kein brauchbares `origin` hat oder wenn schon
ein Worktree der Kurzform `#38` besteht; der Monitor legt dafür nie einen zweiten Worktree an.

**Befehle für die Person.** Der Monitor handelt für die Person
(ADR 261207-211852). Kurze mergewarden-Befehle wie `start`, `approve-plan`,
`open-mr` oder `finish` laufen mit `mergewarden-monitor run` oder dem MCP-Werkzeug `run_mergewarden` als
`mergewarden --lang <sprache> --role <rolle> <befehl> <argumente>` im Worktree des Tickets, ohne Shell und mit
leerem stdin. Die Rolle kommt aus dem Aufruf und nie aus `MERGEWARDEN_ROLE`; kein Argument darf `--role`,
`--lang`, `--project`, `--state-file`, `--rules-dir` oder `--config-branch` sein, und der Monitor gibt
`MERGEWARDEN_ROLE`, `MERGEWARDEN_PROJECT`, `MERGEWARDEN_STATE_FILE`, `MERGEWARDEN_RULES_DIR` und
`MERGEWARDEN_BASE_BRANCH` nicht weiter, damit der Befehl im Worktree seines Tickets bleibt. Am Zeitlimit (30
Minuten, falls nicht angegeben) bekommt der Befehl TERM und nach der Frist KILL; seine Ausgabe kommt mit den
letzten 64 KiB von stdout und stderr zurück. Freigaben bleiben bei mergewarden: Der Monitor gibt den Befehl,
mergewarden prüft und protokolliert ihn.

**Host-Tokens.** Ein Agent desselben Benutzers kann `/proc/<pid>/environ` des Monitors lesen. Darum nimmt
`mergewarden-monitor` beim Start jede Variable, deren Name auf `_TOKEN`, `_SECRET`, `_PASSWORD` oder `_KEY` endet, aus
seiner Umgebung: Er startet sich an
Ort und Stelle neu (gleiche Prozess-ID, gleiche Argumente) ohne sie und bekommt sie auf seinem stdin, das kein
Unterbefehl liest. Auch der Aufsichtsprozess einer Instanz zeigt keine: Er bekommt sie ebenfalls auf stdin, und nur
der Aufruf der Instanz (und die kurzen Befehle oben) erhält sie, die Instanzen behalten also ihren Zugang zum Host.
Die Abfrage des Berichts eines Laufs (`mergewarden status --json`) liest die Dateien des Laufs und keinen Host: Sie
bekommt kein Token und zeigt keines in ihrer Umgebung. Welche Variablen zählen, entscheidet allein der Name: das Muster `*_TOKEN`, das mergewarden bei seinem eigenen Launcher
entfernt, und die Endungen `_SECRET` und `_PASSWORD`, die ein Geheimnis ebenso eindeutig benennen (#136), sowie `_KEY`
(#145). Eine Variable mit einer dieser Endungen, die kein Host-Token ist, wird ebenso behandelt und erreicht den
Launcher weiter, kein Start verliert also eine Variable; jede andere Variable (eine Einstellung `MONITOR_*`) bleibt
unberührt. Die Anmeldevariable eines Harness wie `ANTHROPIC_API_KEY` endet auf `_KEY` und erreicht den Agenten weiter:
Der Quelltext von mergewarden zeigt, dass der Aufruf des Launchers sie weitergibt und dass der Agent die Umgebung des
Launchers ohne die Zugangsvariablen zum Host erbt, zu denen sie nicht gehört. Der Neustart setzt Linux oder macOS voraus; sonst
behält der Monitor die Tokens in seiner Umgebung. Nur Linux zeigt die Wirkung in `/proc/<pid>/environ`, dort lesen die
Tests sie; unter macOS liest `ps eww` die Umgebung vom Start, die Wirkung ist dieselbe, steht aber nicht unter Test.
`monitor-mcp` wird nicht neu gestartet, weil sein stdin der Protokollkanal ist; es behält die Variablen, die es
bekam, gib ihm also keine, die ein Agent nicht lesen darf. In einem Steuer-Pod in Kubernetes nimmt der Monitor Tokens
aus einem Secret als Umgebungsvariablen genauso heraus; eine eingebundene Datei bleibt unberührt, und der Monitor
liest kein Token aus Dateien (ADR 261219-100000).

Ein Coding-Agent einer Instanz handelt nie über den Monitor: Er gibt keinen menschlichen Befehl (FI-05) und nimmt
keine andere Rolle als seine eigene an (HEX-11). Nennt `MERGEWARDEN_ROLE` eine Agentenrolle (mergewarden setzt
sie für das Harness von `mergewarden agent`) oder liegt das Arbeitsverzeichnis in den Worktrees, läuft der
Monitor für einen solchen Agenten und lehnt `start`, `stop` und `run` ab; `list`, `status` und `tail` arbeiten.
Wer den Monitor als Person aus einem Worktree einer Instanz aufruft, wird genauso abgelehnt und ruft ihn aus
einem anderen Verzeichnis auf.

**Sprache.** Die Sprache der Instanzen ist eine Einstellung des Monitors, in dieser Reihenfolge aus:

1. `--lang de`, `--lang en` oder `--lang=<sprache>` auf der Kommandozeile,
2. der Umgebungsvariable `MERGEWARDEN_MONITOR_LANG`,
3. Deutsch (`de`).

Der Monitor übergibt sie bei jedem Start als `--lang` und setzt zusätzlich `MERGEWARDEN_LANG` für die Instanz,
damit auch der MCP-Server, den der Agent der Instanz startet, dieselbe Sprache spricht. `LANG`, `LC_ALL` und ein
`MERGEWARDEN_LANG` in der Umgebung des Monitors haben keinen Einfluss. Ein anderer Wert als `de` oder `en` ist
ein Fehler.

**Register und Ausgabe.** Der Monitor führt ein Register seiner Instanzen in `instances.json` (Prozesskennung,
Startzeit, Repo, Worktree, Ticket, Budget, Laufverzeichnis, Endzustand) und schreibt die Ausgabe (stdout und stderr) jeder Instanz
in eine Datei unter `output/`, beides im Zustandsverzeichnis, nie in ein beobachtetes Repo. Das
Zustandsverzeichnis kommt aus `--state-dir <verzeichnis>`, sonst `MERGEWARDEN_MONITOR_STATE_DIR`, sonst
`mergewarden-monitor` in `XDG_STATE_HOME`, sonst `.local/state/mergewarden-monitor` in `HOME`. Nach einem
Neustart findet der Monitor seine Instanzen im Register wieder. Die Ausgabe ist als ihre letzten Zeilen oder ab
einem Versatz lesbar; so wird sie verfolgt.

Den Exit-Status eines Prozesses erfährt nur sein Elternprozess, und `start` endet lange vor dem Agenten. Der
Monitor startet deshalb jede Instanz über einen eigenen kleinen Aufsichtsprozess (das Programm des Monitors
selbst, in einer eigenen Prozessgruppe). Er wartet auf die Instanz und schreibt den Exit-Code, oder `signal`, in
eine Datei `output/<name>.exit` neben der Ausgabe. So sieht jeder spätere Aufruf, von `list` ebenso wie vom
Dashboard und vom MCP-Server, wie die Instanz geendet hat. Ein Prozess, der verschwunden ist oder dessen
Prozesskennung inzwischen einem anderen Prozess gehört, und zu dem kein Exit-Status festgehalten ist, gilt als
abgestürzt; das gilt auch für Instanzen, die eine ältere Version des Monitors gestartet hat.

Der Aufsichtsprozess ist ein verborgener Aufruf der Programme des Monitors und kein Befehl für Personen oder
Agenten. Er startet nichts als `mergewarden` aus dem `PATH` mit genau dem Start einer Instanz, wie ihn der Monitor
baut (`agent` oder `broker start`), in einem Worktree unter dem Zustandsverzeichnis und mit einer Ausgabedatei, die
der Monitor dort angelegt hat; jeden anderen Aufruf lehnt er ab. Ein Coding-Agent (siehe „MCP-Server“) wird
abgelehnt, bevor etwas gelesen wird.

**Zustände.** Eine lebende Instanz ist `Starting`, bis ihr Laufverzeichnis existiert, danach `Running`. Sie ist
`Stalled`, wenn sich weder `run.json` noch `log.jsonl` ihres Laufs länger als die Frist geändert haben:
`--stall-minutes <minuten>`, sonst `MERGEWARDEN_MONITOR_STALL_MINUTES`, sonst 30 Minuten. Eine hängende Instanz
läuft weiter; der Monitor meldet sie nur. Eine beendete Instanz zeigt einen dieser Zustände, auch einem späteren
Aufruf des Monitors als dem, der sie gestartet hat:

| Zustand | Wann |
|---|---|
| `Finished` („beendet“) | Exit-Code 0; ein Coding-Agent auch mit Exit-Code 1 nach einem regulären Lauf (siehe unten) |
| `Paused` („wartet auf dich“) | ein Coding-Agent endete mit Exit-Code 3: Er hält an einem Gate, ein Mensch muss entscheiden |
| `LimitReached` („Limit erschöpft“) | ein Coding-Agent endete mit Exit-Code 4 |
| `Crashed` („abgestürzt“) | alles andere: ein anderer Code, ein Signal oder kein bekannter Exit-Status |

Nur `mergewarden agent` verwendet die Codes 1, 3 und 4 in diesem Sinn: Ein Broker, der mit ihnen endet, ist
`Crashed`, ebenso jede von einer älteren Version des Monitors gestartete Instanz, die mit einem anderen Code als 0
endet.

`mergewarden agent` endet auch dann mit Exit-Code 1, wenn seine Arbeit getan und nur der Merge Request noch nicht
erreicht ist. Der Monitor wertet das als `Finished`, wenn die letzte Ausgabezeile, die mit `Ergebnis:` oder
`Outcome:` beginnt, mit `Befehl endete mit Exit-Code 0).` oder `command exited with code 0).` endet, ihr nur leere
Zeilen und Zeilen folgen, die mit `Claude Code:` oder `OpenCode:` beginnen, und der Lauf in der Phase
`implementation`, `merge-request` oder `done` steht. `Finished` („beendet“) heißt nur, dass der Agent regulär
endete, nicht, dass Tests oder Review erfolgreich waren.

**Tokens.** Dashboard und `monitor-mcp` lesen nur lesend die Transkripte von Claude Code zum Worktree einer
Instanz und zählen alle ihre Sessions zusammen, die der Subagenten eingeschlossen. Vier Zahlen bleiben getrennt:
Eingabe (nicht aus dem Cache), in den Cache geschrieben, aus dem Cache gelesen und Ausgabe. Die Aufgabenliste
zeigt „Eingabe gesamt“, die Summe der ersten drei, und die Ausgabe; Detailansicht und Inspektor zeigen alle vier.
Ein Strich steht bei einer Instanz ohne Transkripte und bei einer, die im Repo selbst arbeitet, damit deine
eigenen Sessions nie mitzählen. Gesucht wird im Verzeichnis
`projects` der Umgebungsvariable `CLAUDE_CONFIG_DIR` und in `~/.claude/projects`;
`--claude-projects <verzeichnis>` ersetzt beide. Von jeder Zeile werden nur das Arbeitsverzeichnis, die
Nachrichten-Kennung, der Verbrauch und die Kennungen der Werkzeugaufrufe gelesen. Neue Zahlen erscheinen mit der
nächsten Änderung am Lauf oder dem periodischen Neuabgleich. Kosten in Dollar werden nicht angezeigt, und
OpenCode-Sessions werden noch nicht gelesen.

**Stopp.** Ein Stopp sendet TERM an die Prozessgruppe der Instanz und wartet 10 Sekunden. Ist die Instanz bis
dahin beendet, ist sie `Stopped`; sonst sendet der Monitor KILL, und sie ist `Killed`. Der Zustand bleibt im
Register. Wer eine schon beendete Instanz stoppt, sendet nichts und bekommt ihren Zustand.

Den Stand eines Merge Requests fragt der Monitor bei `glab` oder `gh`, wenn der Host GitLab oder GitHub ist; beide sind
optional und werden über `PATH` gefunden, in einem Container-Image müssen sie installiert sein (PLAT-04).

Die Instanzsteuerung braucht `ps`, `kill` und `git`, die macOS und Linux mitbringen. Sie, und mit ihr der
Aufsichtsprozess, läuft unter Linux und macOS und nicht unter Windows.

## Parallelbetrieb

Mehrere Instanzen dürfen gleichzeitig laufen, auch im selben Repo (#22, ADR 261207-171940).

**Worktrees.** Der Monitor startet jede Instanz in einem eigenen Worktree: Vor dem ersten Start eines Tickets
führt er im Repo `git worktree add --detach <zustandsverzeichnis>/worktrees/<name> HEAD` aus. Besteht der Branch des
Laufs (`mergewarden/<herkunft>-<projekt>-<nummer>`, etwa `mergewarden/gitlab-project-58`) schon, steht der Worktree
auf diesem Branch statt detached, und ein früher begonnener Lauf geht dort weiter. Hat ein anderer Worktree den
Branch ausgecheckt, lehnt der Monitor den Start mit einer Meldung ab, die diesen Worktree nennt; löse den Branch dort
(`git switch --detach`) oder entferne den Worktree und starte erneut. Ein abgelehnter Start hinterlässt keinen Worktree. Der Name ist das
Ticket, in dem jedes Zeichen außer Buchstaben, Ziffern, `.`, `_` und `-` durch `-` ersetzt ist, gefolgt von einer
Prüfsumme aus Repo und Ticket; dasselbe Ticket in zwei Repos bekommt so zwei Worktrees. mergewarden legt den Branch seines Laufs im Worktree an; zwei Instanzen arbeiten so auf
getrennten Branches, und der Checkout des Repos bleibt unberührt. Der Lauf einer Instanz liegt in ihrem
Worktree, und der Monitor liest ihn dort. Ein späterer Start desselben Tickets nutzt den vorhandenen Worktree
wieder. Der Monitor entfernt keine Worktrees; das erledigt `git worktree remove` im Repo.

**Vorbereitung.** Ein Worktree enthält nur, was git versioniert; Abhängigkeiten wie `frontend/node_modules`
fehlen darin, und ein Testbefehl des Projekts würde scheitern (#55). Das Projekt nennt die Schritte, die sie
installieren, in der Datei `.mergewarden-monitor.json` an seiner Wurzel, die im Repo versioniert ist:

```json
{
  "prepare": [
    { "dir": "frontend", "program": "npm", "args": ["ci"] }
  ]
}
```

Gleich nachdem er einen Worktree angelegt hat und bevor dort eine Instanz oder ein Befehl arbeitet, führt der
Monitor die Schritte in ihrer Reihenfolge aus, jeden in seinem `dir` (relativ zum Worktree, Vorgabe `.`).
`program` ist ein Name, der in den absoluten Verzeichnissen von `PATH` gesucht wird, nie ein Pfad, und der
Schritt läuft mit einem Argumentvektor, ohne Shell. Ein Schritt mit einem Verzeichnis, das den Worktree verlässt,
oder mit einem Programmnamen mit Pfadtrenner wird abgelehnt. Schlägt ein Schritt fehl, fehlt sein Programm oder
ist die Datei unlesbar, endet der Start mit einem Fehler, der den Schritt, seinen Exit-Code und die letzten
Zeilen seiner Fehlerausgabe nennt; der Monitor entfernt den Worktree wieder, wenn dieser Start ihn angelegt hat, damit der nächste Start neu
vorbereitet. Ein Worktree, der schon vor dem Start existierte, wird von einer fehlgeschlagenen Vorbereitung nie
entfernt, weil er nicht versionierte Dateien enthalten kann; er bleibt und wird vom nächsten Start erneut
vorbereitet. Hat eine Vorbereitung bestanden, schreibt der Monitor die Markerdatei `mergewarden-monitor-prepared`
in das git-Verwaltungsverzeichnis des Worktrees (nicht in den Worktree selbst). Der Marker entscheidet, nicht
das Vorhandensein des Worktrees: Ein Worktree ohne ihn, ob er aus der Zeit vor dieser Änderung stammt oder eine
fehlgeschlagene Vorbereitung ihn zurückgelassen hat, wird beim nächsten Start vorbereitet; ein Worktree mit ihm
wird nicht erneut vorbereitet. Ein Projekt ohne die Datei braucht keine Schritte. Ein Schritt läuft höchstens 15 Minuten:
ein Schritt, der hängt (etwa `npm ci` ohne Netz), wird gestoppt, und der Start endet mit einem Fehler, der ihn
nennt. Der Monitor behält nur die letzten 16 KiB seiner Fehlerausgabe.

**Trennung.** Vor jedem Start prüft der Monitor, dass das Verzeichnis `worktrees/` und der Checkout des Repos
nicht ineinander liegen und dass weder das Programm des Monitors noch `mergewarden` noch `git` in `worktrees/`
liegt. Sonst lehnt er den Start mit Grund ab. `mergewarden` sucht er einmal, und zwar nur in den absoluten
Verzeichnissen von `PATH`, und startet genau die geprüfte Datei. Ein Zustandsverzeichnis im Checkout wird deshalb abgelehnt. Eine
Instanz, die mergewarden-monitor selbst baut, ändert so nie das Programm, das sie beobachtet.

**Eine Instanz je Ticket.** Ein Start eines Tickets, das im selben Repo schon läuft oder wartet, wird mit Grund
und Exit-Code 2 abgelehnt. Nach dem Ende der Instanz darf das Ticket wieder starten.

**Grenze und Warteschlange.** Höchstens `--max-instances <n>` Instanzen laufen gleichzeitig, sonst so viele, wie
`MERGEWARDEN_MONITOR_MAX_INSTANCES` sagt, sonst 3. Beendete Instanzen zählen nicht. Ein Start über der Grenze
wartet in einer Warteschlange: `start` meldet seine Position und endet mit Exit-Code 0. Die Schlange liegt in
`queue.json` im Zustandsverzeichnis und übersteht das Ende des Monitors; `queue.lock` daneben lässt zwei
gleichzeitige Aufrufe nacheinander zum Zug kommen. Jeder Aufruf der Kommandozeile außer `help`, und `serve` alle
5 Sekunden, startet die wartenden Starts in ihrer Reihenfolge, sobald ein Platz frei ist. Scheitert dabei ein
wartender Start, fällt er mit einer Warnung auf stderr aus der Schlange und bleibt in `queue.json` als gescheiterter
Start mit der Fehlermeldung stehen; `list` zeigt ihn (Text: `gescheitert: <Ticket> in <Repo>: <Meldung>`, JSON:
`failed`), bis dasselbe Ticket im selben Repo erneut gestartet wird. Ein Start behält das Repo als absoluten Pfad,
aufgelöst beim Eingang des Aufrufs; ein wartender Start läuft so im selben Repo, aus welchem Verzeichnis der
Monitor später auch arbeitet. Eine unlesbare Schlange ist ebenfalls
nur eine Warnung: `stop`, `status` und `list` funktionieren weiter, und `list` nennt den Fehler.

Eine hängende Instanz (`Stalled`) zählt wie eine laufende gegen die Grenze: Sie lebt, und der Monitor weiß nicht,
ob sie nur lange arbeitet, ohne einen Protokolleintrag zu schreiben. Der Monitor beendet für einen wartenden Start
nie von sich aus eine Instanz. Ein wartender Start nennt die Instanzen, die die Plätze belegen (PID, Ticket, Repo,
Zustand; in JSON die Liste `holders`, ebenso bei `monitor-mcp`), und weist, wenn eine davon hängt, auf
`stop <pid>` hin. Der Mensch entscheidet; wer eine hängende Instanz sieht, deren Lauf gemergt oder geschlossen
ist, stoppt sie (#88).

Das Register `instances.json` hat eine eigene Sperre, `instances.lock`; `serve` und ein Aufruf der
Kommandozeile überschreiben so nie gegenseitig ihre Einträge.

**Budget.** `--total-budget <dollar>`, sonst `MERGEWARDEN_MONITOR_TOTAL_BUDGET`, legt fest, wie viel die
`--budget`-Zusagen aller laufenden und wartenden Instanzen zusammen höchstens betragen. Ohne Wert gibt es kein
Budget. Ein Start, der es überschreiten würde, wird mit Budget, zugesagter Summe und verlangtem Betrag abgelehnt
und nicht eingereiht. Das Budget genau auszuschöpfen ist erlaubt. Wegen des Budgets stoppt der Monitor nie eine
laufende Instanz.

**Kapazität.** Der Snapshot enthält die Grenze, die laufenden und wartenden Instanzen, das Budget, die zugesagte
Summe und die bisherigen Kosten der Sitzungen (unbekannt, bis Sitzungen gelesen werden, #25). `list` zeigt sie
in einer Zeile nach den Instanzen, davor die wartenden Starts.

**Läufe in der Anzeige.** Das Register `instances.json` führt jeden je gestarteten Prozess: den Agenten, jeden
Review-Aufruf, den Test und den Broker. Die Laufliste und „Wartet auf dich" im Dashboard (#91) zeigen einen Lauf
einmal: ein Lauf sind die Prozesse eines Tickets in einem Arbeitsverzeichnis. Der jüngste Prozess, der letzte
Registereintrag des Laufs, gibt Zustand, Phase und Bericht; die Detailseite listet alle Prozesse des Laufs mit ihrem
Zustand, und die Seite eines älteren Prozesses zeigt seinen Lauf. Beendete Einträge bleiben in `instances.json`, bis
du sie mit `prune` (unten) entfernst; der Monitor räumt kein Laufverzeichnis auf (er liest nur), ältere Prozesse sind
also in der Anzeige zusammengeklappt. Die MCP-Werkzeuge zeigen jeden Prozess.

**Beendete Instanzen.** Eine Instanz ist in den Zuständen `finished`, `crashed`, `stopped` und `killed` beendet.
`list` und die Tabelle von `watch` lassen diese weg und nennen, wie viele sie ausblenden; `--all` zeigt sie. Dasselbe
gilt für `list --json`; die Zeilen von `watch --json` melden immer jede Instanz, und `status <pid>` zeigt jede davon.
Die Tabelle des Reiters „Läufe“ blendet einen Lauf aus, dessen Prozesse alle beendet sind; das Kontrollkästchen
„Beendete Läufe anzeigen“ darüber, das erscheint, sobald es einen solchen Lauf gibt, zeigt sie. Sind alle Läufe beendet, sagt der Reiter das („6 beendete Läufe ausgeblendet“) neben dem
Kontrollkästchen, statt „Keine Läufe.“ zu zeigen. Ein Lauf mit einem
Prozess, der noch arbeitet, bleibt sichtbar. Die Konsole und „Wartet auf dich“ bleiben unverändert.

**Beendete Einträge entfernen.** `mergewarden-monitor prune` nennt die Registereinträge, die es entfernen würde, je
mit Prozesskennung, Ticket, Grund und Verzeichnis, und entfernt nichts. `mergewarden-monitor prune --yes` entfernt
sie und gibt aus, was es entfernt hat. Ein Eintrag kann gehen, wenn seine Instanz beendet ist und entweder das
Verzeichnis, in dem sie gearbeitet hat, nicht mehr existiert (`Worktree weg`) oder jeder Lauf ihres Tickets dort in
der Phase `done` oder `aborted` ist (`Lauf abgeschlossen`). Ein beendeter Eintrag, dessen Worktree mit einem offenen,
unlesbaren oder fehlenden Lauf existiert, bleibt. Ein Eintrag, dessen Prozess noch läuft, wird nie entfernt. `prune`
entfernt nur Einträge des Registers: Worktrees, Laufverzeichnisse und die Ausgabedateien im Zustandsverzeichnis
bleiben. Ein entfernter Eintrag ist aus `status`, `tail` und dem Dashboard verschwunden, und die Kosten seiner
Sitzung zählen nicht mehr zu `verbraucht`. Ein Coding-Agent einer Instanz kann die Einträge nennen lassen, sie aber
nicht entfernen (Exit-Code 2).

## Kommandozeile

Die Kommandozeile (#24) zeigt und steuert die Instanzen und gibt mergewarden-Befehle für die Person. Sie ruft
dieselben Use Cases auf wie Dashboard und MCP-Server; eine Freigabe ist ein mergewarden-Befehl wie
`approve-plan` mit der Rolle `human`, den mergewarden prüft und protokolliert.

```
mergewarden-monitor serve
mergewarden-monitor list [--all]
mergewarden-monitor watch [--all]
mergewarden-monitor prune [--yes]
mergewarden-monitor waiting
mergewarden-monitor status <pid>
mergewarden-monitor start <repo> <ticket> --budget <dollar> [--role <rolle>] [--time-limit <minuten>] [--harness <harness>] [--max-reviews <n>]
mergewarden-monitor start <repo> <ticket> --kind broker [--role <rolle>]
mergewarden-monitor run <repo> <ticket> <befehl> [--role <rolle>] [--timeout <minuten>] [-- <argumente>]
mergewarden-monitor stop <pid>
mergewarden-monitor tail <pid> [--lines <n>]
mergewarden-monitor help
```

- `list` zeigt jede nicht beendete Instanz mit Prozesskennung, Zustand, Phase ihres Laufs, Ticket und Repo, danach
  die Zahl der ausgeblendeten beendeten Instanzen, die wartenden Starts und die Kapazität; `--all` zeigt auch die
  beendeten. Nicht lesbare Läufe stehen auf stderr. In JSON hat das Objekt `instances`, `queued`, `failed`, `capacity`
  und `errors`.
- `prune` nennt die Registereinträge beendeter Instanzen, die gehen können, `prune --yes` entfernt sie (siehe
  „Beendete Einträge entfernen“ unter [Parallelbetrieb](#parallelbetrieb)). In JSON hat das Objekt `removed` (`true`
  mit `--yes`) und `entries`, je mit `process`, `ticket`, `repo`, `workdir` und `reason` (`worktree_gone` oder
  `run_completed`).
- `mergewarden-monitor watch` zeigt dasselbe wie `list` und hält es aktuell, bis Strg-C es mit Exit-Code 0
  beendet. Im Terminal wird die Tabelle bei jeder Änderung neu gezeichnet; ist stdout eine Pipe oder eine Datei,
  hängt jede Änderung die ganze Tabelle nach einer Strichlinie an, ohne Steuerzeichen. Mit `--json` ist jede Zeile
  ein JSON-Objekt mit `type`: zuerst ein `snapshot` (`cause` `start`, mit `instances`, `queued`, `capacity` und
  `errors` wie bei `list`), danach `instance_changed` (mit `instance` wie bei `status`), `instance_removed` (mit
  `process`), `errors_changed` und `capacity_changed`; jedes davon trägt seine Nummer `seq`, die lückenlos
  weiterzählt. Zwei Arten haben keine Nummer: `failed` und, vor dem ersten Snapshot, `warning` für einen wartenden
  Start, der sich nicht starten ließ, beide mit `message`.
  `watch` liest den Live-Feed des Monitors und sieht einmal je Sekunde nach Änderungen; die wartenden Starts
  startet es einmal zu Beginn und überlässt den Rest `serve`. Ist `watch` hinter dem Feed zurückgefallen, zeigt es
  einen neuen Snapshot mit `cause` `lagged` statt einer stillen Lücke; ließ sich der Zustand nicht lesen, gibt es
  einmal `failed` mit der Meldung aus und einen neuen Snapshot mit `cause` `recovered`, sobald das Lesen wieder
  gelingt.
- `waiting` listet auf, was auf dich wartet, die älteste Wartezeit zuerst (#61, Use Case `ListWaiting`; er liest
  nur den Snapshot). Ein Lauf erscheint, wenn er auf eine Plan-Freigabe wartet (Phase `planning`, Plan noch nicht
  freigegeben und der Agent, der ihn schreibt, ist beendet, denn `run.json` kennzeichnet einen fertigen Plan
  erst durch die Freigabe; der Text ist `plan.md`), auf eine Code-Freigabe (Phase `merge-request` mit veröffentlichtem Merge
  Request; der Text ist sein Link) oder nach einer Eskalation (Phase `escalated`; der Text ist die Ursache). Ein
  Lauf in jedem anderen Zustand erscheint nicht. Jeder Eintrag zeigt, seit wann er wartet (der Zeitpunkt, zu dem
  der Lauf in seine Phase kam), die Art, das Ticket und den Text zum Entscheiden. Wartet nichts, sagt das die
  Textausgabe. In JSON hat das Objekt `waiting`, eine Liste (leer, wenn nichts wartet) von Objekten mit `ticket`,
  `kind` (`plan_approval`, `code_approval`, `escalation` oder `merged_unfinished`), `since` und `text`.
- `status <pid>` zeigt eine Instanz mit ihrem Lauf: Phase, Nacharbeiten und Merge Request.
- `start <repo> <ticket>` startet eine Instanz wie unter [Instanzen](#instanzen) beschrieben. `--budget` (Dollar,
  zum Beispiel `2.50`) ist Pflicht; `--role` ist `developer`, `--time-limit` 60 Minuten und `--harness`
  `claude-code`, falls nicht angegeben. `--max-reviews <n>` (eine ganze Zahl ab 1) gibt `--max-reviews <n>` an
  `mergewarden agent` weiter und setzt so die höchste Zahl der Review-Runden des Laufs. Der Start hängt außerdem
  `--prompt-append` mit dem Text an, `mergewarden review --max-reviews <n>` aufzurufen, weil der eigene
  Review-Aufruf des Agenten die Option von `agent` nicht erbt; mit `--max-reviews 5` zählt also eine vierte
  Review-Runde. Ohne die Option gibt der
  Monitor nichts weiter, und mergewarden behält seinen Standard von 3 Runden. Null und alles, was keine ganze
  Zahl ist, werden mit Exit-Code 2 abgelehnt. Mit `--kind broker` startet der Broker allein und nimmt weder
  `--budget` noch `--harness` noch `--time-limit` noch `--max-reviews`; er sagt nichts gegen das Budget zu. Über der Grenze wartet der Start in
  der Schlange; ein zweiter Start eines Tickets und ein Start über dem Budget werden abgelehnt (siehe
  [Parallelbetrieb](#parallelbetrieb)).
- `run <repo> <ticket> <befehl>` gibt einen kurzen mergewarden-Befehl im Worktree des Tickets, zum Beispiel
  `mergewarden-monitor run ~/repo local:42 approve-plan --role human` oder
  `mergewarden-monitor run ~/repo local:42 abort --role human -- "Ticket geändert"`. Alles nach `--` geht unverändert
  an mergewarden. `--role` ist `developer` und `--timeout` 30 Minuten, falls nicht angegeben; `agent` und
  `broker` werden abgelehnt, sie starten mit `start`. stdout und stderr von mergewarden gehen durch, und `run`
  endet mit dem Exit-Code von mergewarden; in JSON hat das Objekt `command`, `role`, `exit_code`, `stdout`,
  `stderr` und `timed_out`.
- `stop <pid>` stoppt eine Instanz: zuerst TERM, nach der Frist KILL.
- `tail <pid>` gibt die letzten 20 Zeilen der Ausgabe aus, oder so viele, wie `--lines` sagt.
- Das System vergibt eine Prozesskennung nach dem Ende ihres Prozesses erneut; mehrere Einträge des Registers können
  deshalb dieselbe tragen. `status`, `stop` und `tail` nehmen dann den jüngsten Eintrag, den einzigen, der noch leben
  kann; `list --all` zeigt die anderen. `stop` sendet kein Signal, wenn diese Instanz beendet ist, auch wenn jetzt ein
  anderes Programm die Prozesskennung hat.
- `help` oder `--help` gibt die Hilfe aus.

Jeder Befehl außer `watch` nimmt außerdem `--json` und gibt dann genau ein JSON-Objekt auf stdout aus, auch bei Fehlern
(`{"error": {"kind": "input", "message": …}}`). In JSON haben die Zustände feste englische Namen wie `running`
oder `stalled`; die Textausgabe folgt der Sprache (`--lang`, `MERGEWARDEN_MONITOR_LANG`, sonst Deutsch). Die
Optionen `--root`, `--lang`, `--state-dir`, `--stall-minutes`, `--max-instances`, `--total-budget` und `--claude-projects` dürfen
überall im Aufruf stehen. Ein wartender Start gibt `{"queued": {"kind": …, "ticket": …, "repo": …, "budget": …, "position": …}}`
aus.

| Exit-Code | Bedeutung |
| --- | --- |
| 0 | Erfolg |
| 1 | Fehler des Systems: Register, Laufverzeichnis oder ein Prozess ließen sich nicht verwenden |
| 2 | falsche Eingabe: unbekanntes Unterkommando oder unbekannte Option, fehlender oder ungültiger Wert, unbekannte Instanz, ungültige Einstellung, kein Unterkommando, ein zweiter Start eines Tickets, ein Start über dem Budget, ein Start, Stopp, `prune --yes` oder Befehl von einem Coding-Agenten |
| andere | `run`: der Exit-Code von mergewarden; ein Befehl, den sein Zeitlimit beendet, ist ein Fehler des Systems (1) |

## MCP-Server

`monitor-mcp` lässt einen Agenten mergewarden über MCP (stdio) für die Person bedienen, mit den Werkzeugen
`list_instances`, `instance_status`, `start_instance`, `stop_instance`, `tail_instance`, `snapshot` und
`run_mergewarden`. Er hat keine eigene Rolle; `--rights` (oder `--read-only`) beschränkt ihn auf die Rechte, die er bekommt, und ein Werkzeug ohne Recht wird nicht angeboten. `--allowed-root` und `--allowed-harness` (oder `MERGEWARDEN_MONITOR_ALLOWED_ROOTS` und `MERGEWARDEN_MONITOR_ALLOWED_HARNESSES`) begrenzen, wo und mit welchem Harness er startet. Start,
Optionen, Werkzeuge und die Einbindung in opencode und Claude Code beschreibt [MCP-Server](mcp.de.md).
