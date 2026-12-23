# Glossar der Domänentypen

> [English](glossary.md) · **Deutsch**

> Stand: Version 0.1.0, 2026-12-23

Der Code verwendet englische Bezeichner (RUST-01), damit Schnittstellen und Implementierung dieselben
Namen tragen. Die Tabelle führt die deutschen Fachbegriffe; in Klammern steht der Bezeichner aus dem
Code. Das Glossar der Fachbegriffe des Projekts steht in `CONTEXT.de.md`.

## Domäne (`monitor_domain`)

| Begriff | Bedeutung |
| --- | --- |
| **Lauf** (`Run`) | Der Zustand eines Ticket-Durchlaufs von mergewarden: Phase, Zeiten, Freigabe, Eskalation, Pull Request und die Phasenwechsel aus dem Protokoll. |
| **Freigabe** (`Approval`) | Die menschliche Freigabe eines Plans mit Zeitpunkt und der Grundlage, für die sie erteilt wurde. |
| **Freigabegrundlage** (`ApprovalBasis`) | Stand und Regeln, für die eine Freigabe gilt: Commit und die geltenden Regeln als JSON-Text. |
| **Eskalation** (`Escalation`) | Ein Lauf, der auf einen Menschen wartet, mit Grund, Ursachen und der Phase, aus der er kam. |
| **Pull Request** (`PullRequest`) | Der Merge Request eines Laufs mit Nummer und Adresse. |
| **Stand des Merge Requests** (`MergeState`) | Was der Host über den Merge Request eines Laufs sagt: offen, gemergt oder unbekannt; unbekannt, solange der Host nicht gefragt wurde oder nicht antwortete. |
| **Phasenwechsel** (`Transition`) | Ein Wechsel der Phase im Protokoll eines Laufs, mit der alten Phase (beim ersten Eintrag keine), der neuen und dem Zeitpunkt. |
| **Repo** (`Repo`) | Ein beobachtetes Repository mit seinen Läufen; jeder Lauf ist ein Ergebnis oder ein Lesefehler. |
| **Scan** (`Scan`) | Das Ergebnis der Suche unter einem Wurzelverzeichnis: die beobachtbaren Repos und die Einträge, die sich nicht untersuchen ließen. |
| **Lesefehler** (`ReadError`) | Warum eine Datei nicht gelesen werden konnte; die Meldung nennt immer den Pfad. Ein fehlerhafter Lauf bricht nicht den Scan ab. |
| **Instanz** (`Instance`) | Ein mergewarden-Prozess, der den Lauf eines Tickets bearbeitet: Repo, Arbeitsverzeichnis (sein Worktree), Ticket, Prozesskennung, Budget und Zustand. |
| **Prozesskennung** (`ProcessId`) | Die Kennung eines Prozesses im Betriebssystem; sie identifiziert eine Instanz. |
| **Instanzzustand** (`InstanceState`) | Wo eine Instanz steht: startend, laufend, wartet auf Freigabe, hängend, beendet (regulär geendet), wartet auf dich (an einem Gate pausiert), Limit erschöpft, abgestürzt, gestoppt (vom Monitor mit TERM beendet) oder getötet (nach der Frist mit KILL beendet). Beendet, wartet auf dich, Limit erschöpft, abgestürzt, gestoppt und getötet sind Endzustände. |
| **Instanzereignis** (`InstanceEvent`) | Etwas, das einer Instanz geschieht und ihren Zustand ändern kann, etwa Start gemeldet, Freigabe erteilt, Prozess verschwunden. |
| **Lebendigkeit** (`Liveness`) | Was das Betriebssystem über den Prozess einer Instanz sagt: lebt, beendet mit einem `ExitOutcome`, oder verschwunden ohne bekannten Exit-Status. `assess` macht daraus mit Lauf und Leerlauf einen `InstanceState`. |
| **Ausgang** (`ExitOutcome`) | Was das Ende eines Prozesses bedeutet: Erfolg, an einem Gate pausiert, Limit erschöpft oder Fehlschlag. Der Adapter leitet ihn aus Exit-Code, Ausgabe und Lauf ab. |
| **Recht** (`Right`, `Rights`) | Was `monitor-mcp` für die Person tun darf, beim Start festgelegt: `read`, `start`, `stop` und `run:<rolle>`. Ein Werkzeug ohne Recht wird nicht angeboten, und ein Aufruf ohne Recht wird mit dem fehlenden Recht abgelehnt (#44, ADR 261207-211852). |
| **Rolle** (`Role`) | Die Rolle eines mergewarden-Aufrufs: analyst, developer, reviewer, tester oder human. Sie gehört zum einzelnen Aufruf, und mergewarden prüft ihre Rechte; für einen Coding-Agenten und einen Broker lehnt es `human` ab. |
| **Instanzart** (`InstanceKind`) | Was ein Start ausführt: `agent` (`mergewarden agent`, ein Coding-Agent mit seinem Broker) oder `broker` (`mergewarden broker start`, der Broker allein, der nichts gegen das Budget zusagt). |
| **Stellvertreter** | Der Monitor, der für die Person handelt: Er startet Instanzen und gibt menschliche Befehle wie `approve-plan` als mergewarden-Befehle (ADR 261207-211852). |
| **Befehlsanfrage** (`CommandRequest`) | Ein kurzer mergewarden-Befehl für den Lauf eines Tickets: Repo, Ticket, `MergewardenCommand`, Rolle, `CommandArgument`s und Zeitlimit. |
| **mergewarden-Befehl** (`MergewardenCommand`) | Der Name eines kurzen mergewarden-Befehls wie `approve-plan` oder `finish`; nie `agent` oder `broker`, die als Instanz starten. |
| **Befehlsargument** (`CommandArgument`) | Ein Argument eines kurzen Befehls; nie `--role` oder `--lang` und ohne Steuerzeichen. |
| **Befehlsausgabe** (`CommandOutput`) | Was ein kurzer Befehl hinterließ: Exit-Code, stdout, stderr und ob sein Zeitlimit ihn beendet hat. |
| **Befehlsausführung** (`CommandRunner`) | Der Port, der einen kurzen mergewarden-Befehl im Worktree seines Tickets ausführt, ohne Shell (HEX-12); der Use Case `RunMergewarden` gibt den Befehl. |
| **Ticketreferenz** (`TicketRef`) | Eine geprüfte Ticketreferenz von mergewarden wie `42` oder `gitlab:host/gruppe/projekt#42`: 1 bis 200 Zeichen aus Buchstaben, Ziffern und `._:/#@+-`, nie mit `-` am Anfang. |
| **Zeitlimit** (`TimeLimit`) | Die ganzen Minuten, die eine Instanz laufen darf, von 1 bis 1440. |
| **Review-Runden** (`MaxReviews`) | Die höchste Zahl frischer Review-Runden je Lauf, die `start --max-reviews` an `mergewarden agent` weitergibt: eine ganze Zahl ab 1. Ohne die Option gilt der Standard von mergewarden: 3. |
| **Sprache** (`Language`) | Die Sprache der Ausgabe einer Instanz, `de` (Standard) oder `en`. |
| **Ungültige Eingabe** (`InvalidInput`) | Der Fehler einer nicht erlaubten Starteingabe; er nennt Feld, Wert und Grund. |
| **Ungültiger Übergang** (`InvalidTransition`) | Der Fehler, wenn ein Ereignis im aktuellen Zustand nicht erlaubt ist; er nennt Zustand und Ereignis. |
| **Session** (`Session`) | Was eine Sitzung des Coding-Agenten verbraucht hat: Harness, Tokens, Kosten (falls ein Preis bekannt ist) und Werkzeugaufrufe. |
| **Harness** (`Harness`) | Das Werkzeug, in dem der Coding-Agent läuft, derzeit OpenCode oder Claude Code. |
| **Tokenverbrauch** (`TokenUsage`) | Die Tokens einer Session, getrennt nach Eingabe und Ausgabe. |
| **Sessioneintrag** (`SessionRecord`) | Eine Session, wie der Speicher des Harness sie hält: Kennung, Titel, Verzeichnis, die beiden Zeitstempel und die summierten Tokens; `mentions` sagt, ob eine Aufgabenkennung in Titel oder Verzeichnis vorkommt. |
| **Erlaubnis** (`Allowance`) | Die Repo-Wurzeln und Harnesses, in denen `monitor-mcp` starten und Befehle geben darf, beim Start des Servers angegeben; ohne Angabe ist nichts begrenzt (#152). |
| **Abgelehnt** (`Denied`) | Warum ein Repo oder ein Harness außerhalb der `Allowance` liegt. |
| **Kosten** (`Cost`) | Ein Geldbetrag in Millionstel US-Dollar, ganzzahlig, ohne Gleitkomma. |
| **Preis** (`Price`) | Der Preis für eine Million Tokens, für Eingabe und Ausgabe; er rechnet einen Tokenverbrauch in Kosten um und rundet ab. |
| **Instanzdetail** (`InstanceDetail`) | Eine Instanz mit ihrem Lauf und ihrer Session, soweit bekannt, und den Lesefehlern, die sie betreffen. |
| **Snapshot** (`Snapshot`) | Alle Instanzen zu einem Zeitpunkt, jeweils mit Lauf und Session, die wartenden Starts, die Kapazität, plus alles, was sich nicht lesen ließ. |
| **Kapazität** (`Capacity`) | Wie voll der Monitor ist: die Grenze der Instanzen, die laufenden und wartenden Instanzen, das Budget, die Summe der `--budget`-Zusagen und was die Sitzungen gekostet haben. |
| **Wartender Lauf** (`Waiting`) | Ein Lauf, der auf eine Person wartet: Ticket, Art, Beginn der Wartezeit (der Zeitpunkt, zu dem der Lauf in seine Phase kam) und der Text zum Entscheiden. |
| **Art der Wartezeit** (`WaitingKind`) | Worauf ein Lauf wartet: auf eine Plan-Freigabe, eine Code-Freigabe, eine Entscheidung nach einer Eskalation oder darauf, dass jemand einen Lauf abschließt, dessen Merge Request der Host als gemergt meldet (`merged_unfinished`). |
| **Laufbericht** (`RunReport`) | Was `mergewarden status --json` über einen Lauf meldet: die Phase, die Kette der Phasen, die Schritte mit ihrem Akteur, worauf der Lauf wartet und den nächsten Schritt; tolerant gelesen, mit dem Format, wie mergewarden es schrieb, und einer Markierung, wenn es neuer ist, als der Monitor kennt. |
| **Berichtsphase** (`ReportPhase`) | Eine Phase der Kette eines Berichts mit ihrem Zustand (`done`, `current` oder `upcoming`), ihrer Dauer und der Zeit, die sie gewartet hat, in Sekunden. |
| **Berichtsschritt** (`ReportStep`) | Ein Schritt eines Laufs: die Aktion, der Akteur, der sie ausführte, der Zeitpunkt in Millisekunden und ihr Ergebnis. |
| **Schrittergebnis** (`StepOutcome`) | Was aus einem Schritt wurde: die Art, die Phase, in die er führte, und der freie Text von mergewarden. |
| **Wartet auf** (`WaitingFor`) | Worauf ein Lauf laut Bericht wartet: der Akteur, der handeln muss, die Art (`plan`, `hold`, `code` oder `answer`), seit wann und die Stufe. |
| **Isolationsfehler** (`IsolationError`, `check_isolation`) | Warum die Worktrees der Instanzen nicht vom Checkout getrennt sind oder ein Programm des Monitors enthalten; `check_isolation` prüft das vor jedem Start. |

## Anwendung (`monitor_application`)

| Begriff | Bedeutung |
| --- | --- |
| **Laufquelle** (`RunSource`) | Der Port, der beobachtbare Repos findet und ihre Läufe liest; er schreibt nie in sie. |
| **Läufe beobachten** (`ObserveRuns`) | Der Use Case, der über den Port die Läufe unter einem Wurzelverzeichnis liefert; Treiber (CLI, MCP, UI) rufen ihn. |
| **Instanzsteuerung** (`InstanceControl`) | Der Port, der Instanzen auflistet, startet und stoppt und ihre Ausgabe liest; gestartet wird ohne Shell (HEX-12). Er kennt keine Freigabe und keinen Befehl an einen laufenden Durchlauf (FI-01). |
| **Gescheiterter Start** (`FailedStart`) | Ein wartender Start, der beim Abarbeiten der Schlange gescheitert ist, mit der Fehlermeldung; `list` zeigt ihn, bis dasselbe Ticket im selben Repo erneut startet. |
| **Startanfrage** (`StartRequest`) | Was der Start einer Instanz braucht: Repo, Ticket, Rolle, Zeitlimit, Harness, Budget und optional die Review-Runden, jeweils als geprüfter Typ. |
| **Stoppergebnis** (`StopOutcome`) | Wie ein Stopp endete: mit TERM gestoppt, nach der Frist getötet oder schon vorher beendet. |
| **Ausgabeposition** (`OutputPosition`) | Wo das Lesen der Ausgabe beginnt: bei den letzten Zeilen oder ab einem Byte-Versatz. |
| **Ausgabe** (`Output`) | Ein Stück der Ausgabe einer Instanz und der Versatz, ab dem weitergelesen wird. |
| **Instanz starten** (`StartInstance`) | Der Use Case, der eine geprüfte Anfrage zulässt: Er lehnt einen zweiten Start eines Tickets und einen Start über dem Budget ab, reiht den Rest ein und startet aus der Schlange, solange Plätze frei sind (`drain`). |
| **Grenzen** (`Limits`) | Wie viele Instanzen gleichzeitig laufen dürfen und das Budget aller `--budget`-Zusagen. |
| **Zugelassen** (`Admitted`) | Was aus einem zugelassenen Start wurde: gestartet oder mit Position eingereiht. |
| **Ablehnung** (`Rejection`) | Warum ein Start nicht zugelassen wurde: Das Ticket läuft oder wartet schon, oder der Start würde das Budget überschreiten. |
| **Startfehler** (`StartError`) | Ein gescheiterter Start: eine Ablehnung oder ein Fehler eines Ports. |
| **Abgearbeitet** (`Drained`) | Was das Abarbeiten der Schlange bewirkt hat: die gestarteten Instanzen und die gescheiterten Starts. |
| **Warteschlange** (`StartQueue`) | Der Port, der die wartenden Starts hält und sie über Prozesse hinweg sperrt; `lock` liefert ein `QueueLock` mit `pending` und `store`. `MemoryQueue` hält sie im Speicher. |
| **Instanz stoppen** (`StopInstance`) | Der Use Case, der eine Instanz stoppt: erst TERM, nach der Frist KILL. |
| **Ausgabe lesen** (`ReadOutput`) | Der Use Case, der das Ende der Ausgabe einer Instanz liest oder ihr ab einem Versatz folgt. |
| **Live-Feed** (`LiveFeed`) | Der Use Case, der den Lebendzustand hält: `snapshot`, `subscribe` und `tick`; jede Oberfläche bekommt den Zustand über ihn (HEX-10). |
| **Feed-Ereignis** (`FeedEvent`) | Eine Änderung des Lebendzustands: Eine Instanz hat sich geändert oder ist verschwunden, die übrigen Fehler haben sich geändert, oder Kapazität oder Schlange haben sich geändert. |
| **Nummeriertes Ereignis** (`SequencedEvent`) | Ein Feed-Ereignis mit seiner Nummer; die Nummern beginnen bei 1 und haben keine Lücke. |
| **Nummerierter Snapshot** (`SequencedSnapshot`) | Der Lebendzustand mit der Nummer des letzten Ereignisses, das er enthält. |
| **Abonnement** (`Subscription`) | Die Ereignisse eines Abonnenten nach seinem Snapshot, ohne Warten gelesen. |
| **Empfangen** (`Received`) | Was das Lesen eines Abonnements ergab: ein Ereignis, nichts oder `Lagged` nach einer Trennung. |
| **Beobachten** (`Watch`, `WatchFeed`) | Der Lebendzustand für eine Oberfläche, die ihn fortlaufend zeigt, etwa `mergewarden-monitor watch`: `WatchFeed` gibt den Snapshot und danach die Ereignisse des Live-Feeds aus, und einen neuen Snapshot statt einer Lücke. |
| **Beobachtetes Element** (`WatchItem`, `SnapshotCause`) | Was eine Beobachtung ausgibt: einen Snapshot mit seinem Anlass (`start`, `lagged`, `recovered`), ein Ereignis oder einen gescheiterten Takt. |
| **Feed-Einstellungen** (`FeedSettings`) | Nach wie vielen Takten ohne Meldung der Feed neu abgleicht und wie viele Ereignisse auf einen Abonnenten warten dürfen. |
| **Berichtsquelle** (`RunReportSource`, `NoReports`) | Der Port, der den Bericht von mergewarden über den Lauf einer Instanz oder den Grund seines Scheiterns liefert; `StatusReportSource` fragt `mergewarden status --json`, `NoReports` liefert keinen. |
| **Merge-Request-Quelle** (`MergeRequestSource`, `NoMergeStates`) | Der Port, der den Host nach dem Stand des Merge Requests eines Laufs fragt; `NoMergeStates` fragt keinen und antwortet immer unbekannt. |
| **Sessionquelle** (`SessionSource`) | Der Port, der die Session einer Instanz liest. |
| **Sessionprotokoll** (`SessionLog`) | Der Port, der alle Sessions des Speichers eines Harness nur lesend liest; `OpenCodeStore` liest darüber die `opencode.db` von OpenCode. |
| **Preisquelle** (`PriceSource`) | Der Port, der den Preis eines Harness liest. |
| **Änderungsquelle** (`ChangeSource`) | Der Port, der anstehende Änderungen meldet, ohne zu blockieren: einen Lauf eines Repos, eine Instanz oder `Resync`, wenn er nicht sagen kann, was sich geändert hat. |
| **Instanzen auflisten** (`ListInstances`) | Der Use Case, der die bekannten Instanzen liefert. |
| **Instanz zeigen** (`ShowInstance`) | Der Use Case, der eine Instanz über ihre Prozesskennung mit Lauf und Session zeigt; der Lauf gehört zu Repo und Ticket der Instanz. |
| **Snapshot erstellen** (`TakeSnapshot`) | Der Use Case, der alle Instanzen mit Lauf und Session, die wartenden Starts und die Kapazität liefert; ein Lesefehler einer Instanz verliert die übrigen nicht. |
| **Wartende auflisten** (`ListWaiting`) | Der Use Case, der aus einem Snapshot die Läufe liefert, die auf eine Person warten, die älteste Wartezeit zuerst; er liest nur den Snapshot. |
| **Formatprüfung** (`FormatCheck`) | Der Port, der die Formatversion aller lesbaren `run.json` unter einer Wurzel zählt und jede nicht unterstützte als `FormatFinding` (Pfad und gefundene Version) meldet. |
| **Formatbericht** (`FormatReport`) | Das Ergebnis der Formatprüfung: Zahl der unterstützten Läufe und Liste der nicht unterstützten. |
| **Formatbefund** (`FormatVerdict`) | Die Bewertung des Berichts: alle Läufe unterstützt, ein Teil unterstützt (Warnung) oder keiner unterstützt (Ablehnung beim Start). |
| **Formate prüfen** (`CheckFormats`) | Der Use Case, der beim Start die Formatprüfung ausführt und den `FormatVerdict` liefert. |
