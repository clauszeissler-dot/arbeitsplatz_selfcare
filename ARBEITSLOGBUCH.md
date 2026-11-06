# Projekt-Arbeitslogbuch

Ziel: [ZIEL.md](ZIEL.md) · Anforderungen: [AENDERUNGEN.md](AENDERUNGEN.md) · Aktueller Einstieg: [PLAN.md](PLAN.md)

## 2026-10-28 – Sichtprüfung und Tagesübergabe

- Anforderungs-IDs: A-006 bis A-008 geprüft; A-005 bleibt offen.
- Ergebnis: Das laufende Cockpit zeigt das originale KI-AffAIrs-Logo neben „Lotse“ und Bürostuhl als Standardhaltung. In den geöffneten Einstellungen sind Bürostuhl, Swopper, Stehen und Balance Board samt Hinzufügen/Entfernen sichtbar.
- Abgrenzung: Die konkrete Erkennungsabnahme für die zuvor beobachteten acht Ghostty-Tabs und beide Desktop-Apps ist nicht wiederholt worden; daher A-005 nicht als geprüft markieren. Rohansichten mit lokalen Tabtiteln oder Pfaden werden nicht als Social-Media-Asset verwendet.
- Social-Media-Übergabe: Drei datensparsam geprüfte Live-Screenshots liegen im separaten KW45-KI-AffAIrs-Paket; keine Veröffentlichung und keine Terminierung.
- Nachweis: [Handoff](docs/handoffs/20261028_01_tagesabschluss-lotse.md) · [PersonalOS-Aktivität](</Users/kiaffairs/Desktop/personalOS/daily/2026/2026-10-28/activity/01a18345-c858-75d3-9e8d-8a64ba555b4c.md>).


## 2026-10-28 – Lokale Projektaufnahme und Audio-Anforderung

- Anforderungs-IDs: A-001 bis A-003
- Tatsächliche Änderungen und Ergebnis: Repository nach `arbeitsplatz_selfcare` geklont und die verbindlichen Projektdateien angelegt. Bestehendes MVP geprüft: lokaler Tauri-Menüleistenbetrieb, konfigurierbare Pausen-/Trink-/Haltungsintervalle, visuelle Toast-Karte und optionaler Anmeldestart sind bereits vorhanden.
- Wesentliche Entscheidung und Begründung / Quelle: Der bestehende konfigurierbare Rhythmus bleibt erhalten. Ergänzt wird nur der explizit gewünschte, abschaltbare Ton als Systemton; kein eigener Audio-Stack nötig.
- Ergebnis am vereinbarten Zielort: noch ausstehend.
- Prüfung: Quellprüfung von `core/src/engine.rs`, `core/src/settings.rs`, `src-tauri/src/lib.rs`, Dashboard und Anleitung am 2026-10-28.
- Red / Green: Nicht anwendbar; Erweiterung eines bestehenden Produktverhaltens, kein Reproduktionsfehler.
- Offene Punkte und nächster Schritt: A-003 implementieren, anschließend Core-Tests und Tauri-Build durchführen.
- Versionsbezug: noch nicht committed

## 2026-10-28 – Originale KI-AffAIrs-Marke in der Kopfzeile

- Anforderungs-ID: A-008
- Tatsächliche Änderungen und Ergebnis: Der Textzug „KI AffAIrs“ wurde durch eine kompakte Bildmarke aus dem vorhandenen, originalen Markenbanner ersetzt; „Lotse“ bleibt als Produktkennung daneben. Es wurde keine neue oder generierte Logo-Variante erstellt.
- Wesentliche Entscheidung und Begründung / Quelle: Das Repository enthält kein separates Logo, aber das Original im bestehenden Markenbanner. Der lokale CSS-Ausschnitt verwendet genau diese Quelle und vermeidet doppelte Markenassets.
- Prüfung: `npm run build` – TypeScript-Prüfung und Frontend-Build erfolgreich. `npm run tauri build` – Produktions-Bundle und DMG erstellt. Die Projekt-App wurde nach einem kurzen macOS-Beendigungsübergang gezielt neu gestartet.
- Ergebnis am vereinbarten Zielort: Neue `Lotse.app` läuft aus `target/release/bundle/macos/`.
- Offene Punkte und nächster Schritt: Im geöffneten Cockpit die kleine Bildmarke neben „Lotse“ sichtbar bestätigen.
- Versionsbezug: Lokaler Commit `91f1ccc` (`feat(A-008): Markenlogo im Cockpit`); kein Push.

## 2026-10-28 – Individuell verwaltbare Haltungen

- Anforderungs-ID: A-007
- Tatsächliche Änderungen und Ergebnis: Das starre Haltungs-Enum wurde durch eine lokale Liste mit Name, stabiler Kennung und Wechselintervall ersetzt. Standard sind Bürostuhl, Swopper, Stehen und Balance Board. Das Cockpit zeigt alle gespeicherten Haltungen; in Einstellungen können Personen Haltungen ergänzen, umbenennen, ihr Intervall festlegen und entfernen. Mindestens eine Haltung bleibt erhalten.
- Kompatibilität: Alte lokale `sitting`-Einträge und deren Tageswerte werden beim Laden in `office_chair` (Bürostuhl) überführt. Ältere Einstellungen ohne Liste erzeugen die vier Standards aus ihren bestehenden Intervallen.
- Red / Green: Der neue Test war rot, da weder eine Haltungs-Liste noch eine eigene Haltung existierten. Er ist grün und prüft Swopper neben Bürostuhl, Auswahl einer persönlichen Haltung, dynamische Wechselaktionen und das Entfernen der gerade aktiven Haltung.
- Prüfung: `cargo test --workspace` – 30 Tests bestanden. `npm run tauri build` – Tauri-Produktions-Bundle und DMG erfolgreich erstellt.
- Ergebnis am vereinbarten Zielort: Das neue Bundle unter `target/release/bundle/macos/Lotse.app` und die DMG sind vorhanden; die gezielt neu gestartete Projekt-App läuft aus dem Bundle.
- Offene Punkte und nächster Schritt: Im Cockpit vier Standardhaltungen sowie Zahnrad → „Haltungen“ mit Hinzufügen/Entfernen sichtbar prüfen.
- Versionsbezug: Lokaler Commit `8d4e37a` (`feat(A-007): Haltungen lokal verwalten`); kein Push.

## 2026-10-28 – Bürostuhl als Standardhaltung und Wechselhinweis

- Anforderungs-ID: A-006
- Tatsächliche Änderungen und Ergebnis: Der bestehende technische Sitz-Zustand bleibt zur Kompatibilität mit gespeicherten lokalen Daten erhalten, erscheint aber im Cockpit, Menü, Einstellungen und allen Hinweisen nun als „Bürostuhl“. Der Ablauf nach dem Sitzintervall heißt ausdrücklich „Haltung wechseln“ und bietet Stehen oder Board an.
- Wesentliche Entscheidung und Begründung / Quelle: Der normale Bürostuhl ist laut Nutzer die tatsächliche Ausgangshaltung. Deshalb wurde kein vierter, inkompatibler Speicherzustand eingeführt, sondern der vorhandene Standard verständlich bezeichnet.
- Red / Green: Der neue fokussierte Test war rot, weil die Anwendung „Swopper“ zurückgab. Nach der Umbenennung ist `office_chair_is_the_default_and_prompts_a_posture_change` grün und prüft Standard, Intervall, Wechseltext sowie beide Aktionen.
- Prüfung: `cargo test --workspace` – 29 Tests bestanden. `npm run tauri build` – lokales `Lotse.app` und DMG erzeugt; ausführbares App-Binary und DMG danach vorhanden. Die gezielt neu gestartete Projekt-App läuft aus `target/release/bundle/macos/`.
- Ergebnis am vereinbarten Zielort: Das neue Bundle steht bereit und läuft; die Bildschirmprüfung ist offen, weil die Menüleisten-App ihr Cockpit absichtlich versteckt startet und die zugelassene UI-Abfrage darin einen Zeitüberschreitungsfehler meldete.
- Offene Punkte und nächster Schritt: Im Lotse-Menü „Cockpit öffnen“ und die sichtbare Standardhaltung „Bürostuhl“ bestätigen; parallel die schon offene A-005-Cockpit-Prüfung abschließen.
- Versionsbezug: Lokaler Commit `d3489ba` (`feat(A-006): Bürostuhl als Standardhaltung`); kein Push.

## 2026-10-28 – Prozessauslese und Codex-Zuordnung repariert

- Anforderungs-IDs: A-005
- Tatsächliche Änderungen und Ergebnis: `collect::run` leert Standard- und Fehlerausgabe nun parallel zur Prozesswartezeit. Dadurch blockieren große `ps`-Ausgaben nicht mehr am Pipe-Puffer. Eingebettete Codex-Komponenten unter `ChatGPT.app` werden vor der allgemeinen ChatGPT-Regel als „Codex App“ klassifiziert.
- Red / Green: Der Großausgabe-Test schlug vorher reproduzierbar mit `Zeitüberschreitung` fehl und ist nach der Änderung grün. Der Codex-Zuordnungstest war vorher „ChatGPT“ statt „Codex App“ und ist grün.
- Prüfung: `cargo test --workspace` – 28 Tests bestanden. `npm run tauri build` – Produktions-Bundle erfolgreich erstellt. Die vorherige Projekt-App-Instanz wurde gezielt durch das aktuelle Bundle ersetzt und neu gestartet.
- Ergebnis am vereinbarten Zielort: Neue `Lotse.app` läuft aus `target/release/bundle/macos/`; die sichtbare Cockpit-Abnahme bleibt offen.
- Offene Punkte und nächster Schritt: Im geöffneten Cockpit die erwarteten 8 Tabs sowie Claude Desktop und Codex App prüfen.
- Versionsbezug: noch nicht committed

## 2026-10-28 – Erkennungsfehler: Ghostty und Desktop-Apps

- Anforderungs-IDs: A-005
- Tatsächliche Beobachtung: Das laufende Cockpit zeigt „Ghostty läuft gerade nicht“, 0 Tabs und 0 KI-Agenten. Die direkte Ghostty-AppleScript-Abfrage liefert hingegen 8 Tabs; Claude- und ChatGPT-Codex-Prozesse laufen lokal.
- Belegte Ursache: `ps` erzeugt 220883 Byte Ausgabe. `collect::run` wartet vor dem Lesen der umgeleiteten Ausgabe, sodass der Kindprozess am Pipe-Puffer blockiert, nach 5 Sekunden abgebrochen wird und eine leere Prozessliste entsteht.
- Nächster Schritt: roten Regressionstest ausführen, danach die Prozessausgabe beim Lauf lesen.
- Versionsbezug: noch nicht committed
- Learning-Bezug: Gemeinsame L-001 und L-002 angewendet; Wirksamkeitsbeleg folgt mit Zielortprüfung.

## 2026-10-28 – Audio-Option, lokaler Build und Abnahme

- Anforderungs-IDs: A-001 bis A-003
- Tatsächliche Änderungen und Ergebnis: `sound_enabled` als lokale, standardmäßig ausgeschaltete Einstellung ergänzt; Dashboard-Schalter speichert die Wahl. Bei jeder tatsächlich angezeigten Karte startet Lotse bei aktivem Schalter den macOS-Systemton `Glass.aiff`; der Tonfehler kann die Karte nicht verhindern. Die Dokumentation beschreibt die Option.
- Wesentliche Entscheidung und Begründung / Quelle: Der Systemton vermeidet eine zusätzliche Audio-Abhängigkeit, neue Berechtigungen und Netzverkehr. Der Standard ist aus, damit der Ton bewusst aktiviert wird.
- Wesentliche Zielabweichung oder Kurskorrektur: Der Standard-Build scheiterte an Xcode-27-Linker-Dylibs. `.cargo/config.toml` setzt ausschließlich für macOS `-Wl,-no_fixup_chains`; der anschließende reguläre Projekt-Build war erfolgreich.
- Ergebnis am vereinbarten Zielort: `target/release/bundle/macos/Lotse.app` (4,5 MB) und die DMG (2,9 MB) vorhanden; Bundle-Identifier `de.kiaffairs.lotse` geprüft.
- Prüfung: `cargo test -p lotse-core` – 25/25 erfolgreich. `npm run tauri build` – TypeScript/Vite und Tauri-Bundle erfolgreich. `git diff --check` erfolgreich.
- Red / Green: Kein reproduzierter Produktfehler; Regressionstest plus Produktions-Build sind der passende Nachweis.
- Offene Punkte und nächster Schritt: Produktentscheidung zu „ab Start“ bei Bedarf klären (Tageszustand behalten oder bei jedem Start zurücksetzen).
- Versionsbezug: Lokaler Commit `fbc544a` (`feat(A-001-A-003): lokale Lotse-Erinnerungen abrunden`); kein Push.
- Learning-Bezug: Gemeinsame L-001 nachgewiesen: App-Bundle am Zielort geprüft. Keine neue bestätigte projektspezifische Erkenntnis.

## 2026-10-28 – Aktivitätsbasierter Erinnerungsrhythmus bestätigt

- Anforderungs-IDs: A-004
- Tatsächliche Änderungen und Ergebnis: Die Nutzerentscheidung „aktivitätsbasiert“ als verbindliche Produktregel aufgenommen. Ein fokussierter Core-Test stellt sicher, dass reine Inaktivität den Rhythmus nicht startet und die erste Aktivität den Zähler bei null beginnt.
- Wesentliche Entscheidung und Begründung / Quelle: Nutzerentscheidung nach Erläuterung der Varianten.
- Ergebnis am vereinbarten Zielort: Die lokal gebaute App behält ihr aktivitätsbasiertes Verhalten; der Core-Test prüft den Startpunkt des Rhythmus.
- Prüfung: `cargo test -p lotse-core` – 26/26 erfolgreich, darunter `inactive_time_does_not_start_the_reminder_rhythm`.
- Offene Punkte und nächster Schritt: lokalen Commit erzeugen.
- Versionsbezug: noch nicht committed


## 2026-10-29 – Laufender Auftrag: Timer, Klanggestaltung und Dashboard-Erreichbarkeit

- A-009: Nutzer möchte insbesondere den 20-Sekunden-Augenhinweis starten können, mit Countdown und hörbarem Abschluss. Konkrete Übungsdauer wird strukturiert geführt; vergangene Arbeitszeit und Verschieben sind keine Timer.
- A-010: Bestehender Klang ist tatsächlich macOS Glass. Eigene lokale Stereo-Klänge für Hinweis, Start und Abschluss werden erstellt; keine Cloud-Abhängigkeit. Klanggeschmack wird nicht als technisch bewiesen ausgegeben.
- A-011: Nutzer verlangt einen laufenden Arbeitslog, damit Ergänzungen erhalten bleiben. Dieser Eintrag sowie PLAN.md/AENDERUNGEN.md führen den aktuellen Stand.
- A-012: Nutzer findet das geöffnete Dashboard nicht im Dock/⌘Tab. Befund: dauerhaft `ActivationPolicy::Accessory`. Öffnen soll auf Regular umschalten, Schließen wieder auf Accessory; Tray bleibt erhalten.
- Prüfstand: Umsetzung läuft; erster roter Regressionstest für strukturierte Übungsdauer gestartet. Lokales App-Bundle ist Ziel; kein Push/Release/Installation beauftragt.

- Ergänzung A-012: Nutzer bestätigt Menüleiste bei geschlossenem Fenster; bei geöffnetem Fenster Dock/⌘Tab erforderlich.
- Ergänzung A-013: Nutzer autorisiert Apple-Developer-Freigabe. Vorprüfung von Developer ID und lokalem Notarytool-Profil gestartet. Kein zusätzlicher öffentlicher Release/Push abgeleitet.

- Zwischenstand: Regressionstest war rot (fehlende strukturierte 20-s-Dauer), danach grün für Augen- und individuelle Pausendauern. Workspace: 33 Tests grün, inklusive nativer Countdown-Deadline, Aufrunden, Überbrücken von Standby, mehrfacher Start und einmaliger Abschluss.
- Ego Lite, TaskSpace 5: Augenhinweis gestartet und Abschluss bei 0:00/Fertig nachgewiesen. Screenshot zeigte zusätzlichen Platzbedarf; native Fensterhöhe auf 380 angepasst, Kartenbreite auf 364 begrenzt. Laufender Timer wird nicht automatisch ausgeblendet und nicht durch neue Hinweise ersetzt.
- Apple: gültiges Developer-ID-Zertifikat vorhanden; erster Produktions-Build signiert. Profil `lotse` fehlt; Nutzer bestätigt keine bisherige Einreichung. Sichere lokale Einrichtung mit `notarytool store-credentials` beschrieben; keine Zugangsdaten im Chat.


### Abschlussstand 2026-10-29T08:32:58+01:00

- A-009: Strukturierte Dauer für Augen und Pausen; Pausentexte nutzen die eingestellte Dauer. Native Deadline mit 200-ms-Auswertung verhindert Webview-Drosselung; Timer bleibt bis Fertig/Abbruch erhalten, konkurrierende Hinweise werden unterdrückt. Abbrechen/Schließen einer gestarteten Pause beendet auch deren Pausenerfassung.
- A-010: Originale, reproduzierbare Stereo-Kompositionen (D-Dur-Pentatonik, weiche Teiltöne, Stereo-Echos; 1,9/2,8/4,4 s). Drei WAVs lokal eingebettet, kein Glass. Technische Analyse: alle Peaks -12 dBFS, beide Endsamples null. Hinweisschalter bleibt standardmäßig aus; bewusste Timerstarts haben unabhängigen Klangschalter. Einstellungen bieten drei Klangproben. Geschmack durch Claus noch nicht bewertet.
- Red/Green: Dauertest zuerst rot (Null statt 20 s), danach grün für 20 s / 7 min / 22 min. Frisch: `cargo test --workspace`, 33/33; `npm run tauri build` inklusive TypeScript/Vite erfolgreich. `bash -n scripts/notarize.sh` und `git diff --check` grün.
- Ego Lite TaskSpace 5: 20 s im Echtzeitablauf bis 0:00/Fertig; instrumentiert genau ein Start- und ein Abschlussaufruf; stummer 25-min-Start und Abbruch ohne Klangaufruf. Start/Fertig per Enter bedienbar; Status-Live-Region vorhanden. Einstellungen-Klangprobe lädt die 776204-Byte-WAV ohne Fehler; keine unbenannten Buttons im geprüften Einstellungsformular. Fenstergröße 380×380: Pausenkarte 350,94 px hoch, vollständig sichtbar. Screenshot: `docs/assets/timer.png`. TaskSpace danach geschlossen.
- A-012: Finale native Öffnen-/Schließen-Logik über macOS-Reopen und AX geprüft: geöffnet Regular (background-only=false, visible=true), geschlossen Accessory (background-only=true, visible=false). Tray-Menüabfrage über AX war nicht zuverlässig (ungültiger Menüindex); kein Hänger im Prozess-Sample, reguläres Wiederöffnen funktioniert. Menüaktion und Reopen verwenden dieselbe show_dashboard-Funktion. Keine tatsächliche ⌘Tab-Tastensequenz aufgezeichnet.
- A-013: Finales lokales App-Bundle und DMG mit `Developer ID Application: Claus Zeissler (ZWT6395G7Q)` signiert; Hardened Runtime, Zeitstempel und gültige Signatur nachgewiesen. DMG-Integritätsprüfung erfolgreich. Keine Apple-Einreichung erfolgt: Notarytool-Profil lotse fehlt. Gatekeeper weist das Paket derzeit ausdrücklich als Unnotarized Developer ID zurück. Sicherer Einrichtungsweg an Claus gegeben; vollständiger nachfolgender Einreichungs-/Ticket-/Prüfablauf unter `scripts/notarize.sh` vorbereitet, noch nicht gegen Apple ausgeführt.
- A-011: Projektlog, Anforderungen, Plan, Ziel und Learning fortgeschrieben. Globaler Arbeitslogbucheintrag erfolgreich geschrieben; keine persönliche Arbeitszeit angesetzt.
- Versionsbezug: gezielter lokaler Commit folgt; kein Push und keine Veröffentlichung. A-005 aus dem Altauftrag bleibt wie dokumentiert separat offen.


## 2026-10-29T08:44:19+01:00 – Nutzerkorrektur zu vorhandenem Apple-Zugang (A-013)

- Nutzer erinnert an frühere Einrichtung über Apple/Xcode. Gezielte Suche findet den dokumentierten Profilnamen `KI-Kennzeichnung-Notarization` im TimeAffAIrs-Handoff vom 2026-09-22.
- Frischer Nachweis: `notarytool history --keychain-profile KI-Kennzeichnung-Notarization --output-format json` authentifiziert erfolgreich. Keine Passwörter oder Schlüssel ausgelesen; nur Profilreferenz genutzt.
- Fehlerkorrektur: Fehlendes neues Profil lotse belegt keinen fehlenden Apple-Zugang. Aufforderung zur Passwort-Neueinrichtung war unnötig. Früherer Blocker aufgehoben; vorhandener signierter Stand wird jetzt eingereicht.
- Skriptstandard auf das vorhandene Profil geändert. Produktcode und Binärdatei unverändert, vorhandene Tests bleiben gültig.


### A-013 abgeschlossen · 2026-10-29T08:46:44+01:00

- Bestehender Schlüsselbundzugang ohne neues Passwort wiederverwendet. `scripts/notarize.sh` vollständig erfolgreich durchgelaufen.
- App: Apple `Accepted`, Submission `d54284b1-ce4c-41a3-9e02-4f90d0cd471f`. DMG: Apple `Accepted`, Submission `5572a356-ee23-4e09-aa22-54fb11d2d84a`. Beide Apple-Logs: `Ready for distribution`, `issues: null`.
- Original-Bundle: Ticket angebracht, `stapler validate`, `codesign --verify --deep --strict`, `spctl --assess --type execute` erfolgreich, `source=Notarized Developer ID`.
- Versand-ZIP erst nach Stapling neu erzeugt, anschließend in eigenen temporären Ordner entpackt: Signatur, Ticket und Gatekeeper erneut erfolgreich.
- Finales DMG enthält bereits gestapelte App, selbst signiert/notarisiert/gestapelt, Integritätsprüfung grün. Schreibgeschützt ohne Finder-Fenster gemountet: enthaltene App besteht Signatur-, Ticket- und Gatekeeper-Prüfung; eigenen Mount danach gezielt ausgehängt.
- Artefakte: `target/release/notarized/Lotse.zip`, `target/release/notarized/Lotse.dmg`; Apple-Resultate/Logs im selben Ordner. Frühere DMG unter `target/release/bundle/dmg/` ist nur der signierte Zwischenstand; Weitergabe des finalen Pakets aus `notarized/`.
- ZIP SHA-256: `57046b66075c8870c4b617e124203932f280a460b046809854f0bb445af0bde3`.
- DMG SHA-256: `05e13130616461f5d429ddde45b37329d4714ba808954757c838709a5c840475`.
- Anforderungen: A-013 geprüft erfüllt, ursprüngliche Blockerannahme korrigiert. A-009/A-011/A-012 behalten geprüften Stand, A-010 technisch geprüft und Klanggeschmack offen. Altpunkt A-005 bleibt wie bisher getrennt offen.
- Globaler Arbeitslog erfolgreich aktualisiert. Vorhandene Produktprüfungen aus `e5a09a5` gelten unverändert; kein Produktcode geändert, kein zusätzlicher Browserlauf erforderlich. Kein Push, keine öffentliche Veröffentlichung und keine Installation.


## 2026-10-29T09:00:00+01:00 – Repository-Download beauftragt (A-014/A-015)

- Ziel ist das bestehende private GitHub-Repository `clauszeissler-dot/arbeitsplatz_selfcare`, nicht Forgejo. `gh` ist dafür die passende CLI. Kein bestehender Release/Tag; Remote main ist Vorfahr des lokalen geprüften Stands.
- Nutzer autorisiert Upload und README-Link; dazu nötigen Push vorbereiten. Sichtbarkeit bleibt privat. Bestehenden signierten/notarisierten ARM64-Stand unverändert verwenden.
- Tag `lotse-0.1.0` vermeidet Auslösen der separaten `v*`-Universal-Build-Automation. Finale Download-Prüfung anhand SHA-256 vorgesehen.

- Zielabgleich 2026-10-29T09:01:17+01:00: GitHub verweigert Release-Ziel ade59bb, da dieser lokale Commit noch nicht remote existiert. Reihenfolge korrigiert: zuerst autorisierten Stand pushen, dann Release-Entwurf mit Remote-Commit erzeugen. Es wurde kein Release angelegt.
- Verbindliche Clippy-Prüfung vor Push findet `field_reassign_with_default` im bestehenden Migrations-Test. Testinitialisierung wird ohne Änderung am Produktverhalten korrigiert; keine erneute Notarisierung nötig.

- Vor Upload: DMG/ZIP stimmen mit den unter A-013 dokumentierten SHA-256-Werten überein; Architektur `arm64` bestätigt. README und deutsche/englische Anleitung enthalten identischen Direktlink und passende Installationsschritte. Lokale Markdown-Dateilinks geprüft.
- Clippy-Gate nach rein testinterner Initialisierungskorrektur grün, Core-Tests 31/31. Produktcode und signierte Binärdatei unverändert. README/Anleitungen/Release-Dokumentation bereit für autorisierten Push.


### A-014/A-015 abgeschlossen · 2026-10-29T09:04:10+01:00

- Autorisierter Push: alle zuvor lokalen Produktänderungen und Download-Dokumentation als Commit `f1244a5` nach `origin/main` übertragen. Kein fremder Stand überschrieben; Fast-Forward aus dem bisherigen Remote-Stand.
- Release veröffentlicht: https://github.com/clauszeissler-dot/arbeitsplatz_selfcare/releases/tag/lotse-0.1.0, Assets `Lotse.dmg` (5890548 Byte), `Lotse.zip` (5544267 Byte) und `SHA256SUMS` (152 Byte). Repository bleibt privat.
- Abschlussnachweis am Zielort: alle drei Dateien mit `gh release download` in eigenen temporären Ordner erneut von GitHub heruntergeladen; SHA-256 aller Dateien identisch zu den freigegebenen lokalen Quellen. Heruntergeladenes DMG besteht `stapler validate` und `codesign --verify`.
- DMG SHA-256: `05e13130616461f5d429ddde45b37329d4714ba808954757c838709a5c840475`; ZIP SHA-256: `57046b66075c8870c4b617e124203932f280a460b046809854f0bb445af0bde3`.
- Remote-README über GitHub-API auf main gelesen: prominenter Direktlink entspricht exakt der veröffentlichten Asset-URL `/releases/download/lotse-0.1.0/Lotse.dmg`. Beide Installationsanleitungen aktualisiert; Apple-Silicon-Voraussetzung ausdrücklich angegeben.
- Core-Tests 31/31 und Clippy ohne Warnung. GitHub-CI-Kernlogik für `f1244a5` erfolgreich; separater unsignierter Universal-Build zu diesem Zeitpunkt noch in Arbeit. Dieser CI-Build liefert nicht das freigegebene Download-Paket. Vorhandene lokale Produktions-/Notarisierungs-/Ego-Lite-Belege bleiben gültig, da nur Testinitialisierung und Dokumentation geändert wurden.
- Anforderungsabgleich: A-014 und A-015 geprüft erfüllt; keine offenen Punkte für Upload/README. A-005 und subjektive Klangbewertung bleiben wie zuvor getrennt dokumentiert.


## 2026-10-29T09:49:22+01:00 – README auf neue Funktionen abgeglichen (A-016)

- Timer, Sounds, Haltungsverwaltung und notarisierten Download waren vorhanden; Dock/⌘Tab war nur in der Anleitung beschrieben. README ergänzt: Dock/⌘Tab, optionale 20-Sekunden-Augenpause, konfigurierte Pausendauer, drei Klangproben mit getrenntem Timer-Schalter und aktivitätsbasierter Rhythmus.
- Vorhandenen tatsächlichen Ego-Lite-Timer-Screenshot eingebunden. Lokale Inhaltsprüfung gegen Funktionsliste und alle lokalen Markdown-Dateilinks erfolgreich. Binärpakete unverändert; keine neue Signierung/Notarisierung nötig. Remote-Abgleich nach Push.

- A-016 Abschluss: Commit `2cdf97c` nach main übertragen. README anschließend per GitHub-API gelesen und bytegleich mit lokal geprüfter Fassung verglichen. Alle ergänzten Funktionsangaben am Ziel vorhanden. Dokumentation geprüft, keine Produkt-/Paketänderung.


## 2026-10-29T10:06:05+01:00 – Lizenz und Entwickleridentität (A-017/A-018)

- Nutzer erlaubt Nutzung/Weitergabe der Original-App und bestätigt ausdrücklich geänderte Veröffentlichungen unter eigener Identität. Keine Berechtigung zur Verwendung seiner Developer ID oder zum Publizieren veränderter Apps als offizielles Lotse-Produkt.
- Befund: noch keine LICENSE-Datei; Cargo nennt UNLICENSED, npm keine Lizenz. Notarisierungsskript enthält feste Original-Identität und festen Profil-Default. Diese Vorgaben werden für externe Selbstbauer explizit gemacht statt automatisch benutzt.
- Entscheidung: unveränderter Apache-2.0-Text für Code/Doku/eigene Klänge, separate Marken-/Identitätsrichtlinie und README-Zusammenfassung. Offizielles notarisiertes DMG/ZIP nicht verändern; zusätzliche Lizenz-Dateien als Release-Anhänge bereitstellen.

- Implementierung: offizieller Apache-2.0-Text direkt von apache.org übernommen (Ego Lite TaskSpace 16); NOTICE und BRANDING.md erklären Code-Lizenz, Originalweitergabe auch für lotse-0.1.0, Marken-/Grafikausnahmen sowie eigene Identität für Forks. Apache-Abschnitte 4/6 und Apples Code-Signing-Erklärung als Primärquellen geprüft.
- Cargo/npm/Lock-Metadaten auf Apache-2.0 gesetzt; eigene Drittkomponenten werden nicht neu lizenziert. README und beide Selbstbau-Anleitungen verlangen eigene Bundle-ID; Release-/Entwicklungsanleitung erklärt eigene Marken, Signierung und Profile.
- Skript: keine eingebauten Claus-Zertifikats-/Profilvorgaben; Identität und Profil müssen explizit vorliegen. APP_PATH unterstützt eigene App-Namen und Paketdateien. Red/Green: drei Konfigurationstests zuerst rot (externe Aktion trotz fehlender Konfiguration/falscher App-Pfad), nach Anpassung grün. Tests nutzen nur einen lokalen codesign-Stub und stoppen vor realem Schlüsselbund/Apple-Aufruf.
- Vorhandenes DMG/ZIP SHA-256 unverändert zu A-013. Lizenz wird separat an den bestehenden Release gehängt; kein Umverpacken, kein erneutes Signieren oder Notarisieren dieses Downloads.


### A-017/A-018 abgeschlossen · 2026-10-29T10:15:07+01:00

- Commit `1297a97` mit Lizenz, Nutzungs-/Markenrichtlinie, Metadaten, Anleitungen und expliziter Skript-Konfiguration nach GitHub main gepusht.
- Remote-Abnahme: LICENSE, NOTICE, BRANDING.md, README, Cargo.toml und scripts/notarize.sh per GitHub-API bytegleich zur geprüften lokalen Fassung. Alle drei Lizenz-/Hinweis-Dateien beim bestehenden Release angehängt, erneut von GitHub heruntergeladen und identisch bestätigt. Release-Text erklärt Geltung auch für die ursprüngliche Version lotse-0.1.0 und die unveränderten Originalpakete.
- DMG-/ZIP-Digests der veröffentlichten Assets entsprechen weiterhin den unter A-013/A-014 geprüften SHA-256-Werten. Keine Pakete verändert oder erneut signiert.
- Prüfung: offizielle Apache-2.0-Vorlage unverändert; Cargo-Metadaten beider Crates und npm/Lock-Metadaten Apache-2.0; lokale Dateilinks gültig. `bash -n` und drei Konfigurationstests grün. Die Tests werden in die bestehende CI übernommen; kein realer Schlüsselbund- oder Apple-Aufruf im Test. Keine getrackten `.p8`, `.p12`, `.pem` oder `.key`-Dateien gefunden (keine Aussage einer vollständigen Geheimnisprüfung).
- Abgleich: A-017 und A-018 geprüft erfüllt, keine offenen Lizenz-/Dokumentationspunkte dieses Auftrags. Apache-Code-Rechte bleiben unverändert; Marken-/Identitätsabgrenzung wird nicht als Änderung am Standardlizenztext ausgegeben. Frühere Produktprüfungen gelten für den unveränderten Download weiter.


## 2026-10-29T10:41:27+01:00 – Codex-Security-Audit (A-019)

- Nutzerkorrektur berücksichtigt: Host ist Codex CLI, nicht Codex Desktop. Der Standardscan wurde über den CLI-geeigneten Workflow ausgeführt. Der Plugin-Advisory `not_granted` widerspricht der vom Nutzer bestätigten, Ende September verlängerten Daybreak-Freigabe und wurde nicht als Zugriffssperre behandelt.
- Versiegelter Scan `4eb909c1-564f-4aaa-8d1c-a7a978d4af62` für Revision `0dd35bd32f51edb16642ea351387ac032c694f6a`; Bericht und SARIF im Codex-Security-Scanverzeichnis. Ergebnis: 1 hohes Finding zu mutable GitHub-Action-Tags im credentialtragenden Release-Job; 2 niedrige Findings zu Save-Reihenfolge und fehlendem App-Signer-Abgleich im Notarisierungsskript.
- Datenspeicherung: `settings.json` und `state.json` als unverschlüsseltes JSON unter `/Users/kiaffairs/Library/Application Support/de.kiaffairs.lotse/`. Dateien aktuell `0644`, App-Ordner `0755`, aber `Library` und `Application Support` jeweils `0700`; andere lokale Konten können den Pfad daher auf diesem Mac nicht durchqueren. Prozesse desselben Nutzerkontos können die Dateien lesen. Raw Ghostty-Titel, Arbeitsverzeichnisse und Prozessargumente werden nur live verarbeitet, nicht in `state.json` persistiert.
- Positivbefunde: keine eingebetteten Secrets/privaten Schlüssel; feste absolute Prozesse und konstantes AppleScript; CSP und Tauri-Capabilities ohne Remote-/Shell-/Dateisystemfreigabe; dynamische UI-Texte maskiert. `npm audit --json`: 0 bekannte Advisories bei 82 Abhängigkeiten.
- GitHub-Konfiguration schreibgeschützt geprüft: Repository aktuell öffentlich; `main` ungeschützt; Secret Scanning, Push Protection und Dependabot Security Updates deaktiviert; Actions erlaubt alle Quellen und verlangt keine SHA-Pins. Frühere Projekteinträge mit „privat“ waren damit zum Prüfzeitpunkt nicht mehr aktuell; keine Einstellung wurde verändert.
- Release-Beleg: GitHub-Asset-Digests entsprechen den dokumentierten lokalen Hashes. Unsandboxed `codesign`, `stapler validate`, Gatekeeper und DMG-Integrität grün. Frühere Fehler innerhalb der eingeschränkten Sandbox waren Fehlbefunde.
- Offene Prüflücke: kein aktueller RustSec-Abgleich, weil GitHub-Dependabot deaktiviert und lokal weder `cargo-audit` noch eine Advisory-Datenbank vorhanden ist. Keine CVE-Freiheit für Rust-Abhängigkeiten behauptet.
- Versionsbezug: Produktcode unverändert; Dokumentationscommit folgt lokal. Kein Push.


## 2026-10-29T10:58:32+01:00 – Sicherheitshärtung gestartet (A-020)

- Nutzer beauftragt die vollständige Umsetzung des abgestimmten Härtungsplans. Zielort ist ein lokal vollständig geprüfter, PR-fähiger Stand und danach das geschützte GitHub-Repository; ein neuer Produktrelease gehört nicht zum Auftrag.
- Entscheidungen übernommen: Dateirechte und Datensparsamkeit statt Anwendungsverschlüsselung, manuelle GitHub-Environment-Freigabe vor Apple-Secrets, Änderungen an `main` nur über Pull Requests.
- Verbindliche Gates: drei Scan-Findings mit Regressionstests schließen; bestehende Release-Artefakte und fremde ungetrackte Handoffs nicht verändern; keine Secrets auslesen; S1-Sicherheitsprüfung mit Missbrauchs- und Positivkontrollen vor Abschluss.
- Arbeitsbeginn und erster Zielabgleich: 2026-10-29T10:58:32+01:00. Nächster Schritt sind Red-Tests an den drei tatsächlichen Sicherheitsgrenzen.


### A-020 abgeschlossen · 2026-10-29T11:51:38+01:00

- Findings geschlossen: atomare/geordnete Persistenz verhindert ältere dauerhafte Überschreibungen; Signieridentität, Team-ID und Bundle-ID stoppen bei Abweichung vor Apple; Release-Build und privilegierte Signierung sind getrennt, Actions vollständig SHA-gepinnt und der Signierjob hinter `production-release`.
- Lokaler Datenschutz: App-Ordner und Klangordner auf `0700`, vorhandene JSON-/WAV-Dateien auf `0600` migriert und per `stat` bestätigt. App repariert Rechte künftig selbst, verweigert Symlinks, quarantänisiert beschädigtes JSON einmalig und zeigt Speicherfehler im Dashboard/Tray. Verlauf auf die letzten 60 Tageszusammenfassungen begrenzt; keine Anwendungsverschlüsselung gemäß Nutzerentscheidung.
- Zusätzliche Härtung: Prozessausgaben auf 4 MiB/64 KiB begrenzt; Tauri-Capabilities/CSP statisch abgesichert; UI verwirft fehlgeschlagene Speicheraktionen nicht mehr still; SECURITY.md und Dependabot-Konfiguration ergänzt.
- S1-Nachweis: Missbrauchstests für Symlink, übergroße Ausgabe, falsche Identität/Team/Bundle-ID, veränderliche Actions und Secret-Zugriff im Build-Job; Positivkontrollen für atomare Speicherung, geordnete Parallelmutation, korrekte Signaturmetadaten und Universal-Build. Unabhängiger Nachreview führte zur Entfernung jedes automatischen Tag-Triggers und zur sichtbaren UI-Fehlerbehandlung.
- Lokale Gates: 40 Rust-Tests, Formatierung und Clippy grün; 11 Python-/Securitytests und Shellsyntax grün; npm audit 0 bekannte Schwachstellen und Frontend-Build grün; Universal-App mit `x86_64 arm64` und Bundle-ID `de.kiaffairs.lotse`. RustSec scannt 423 Abhängigkeiten ohne blockierende Vulnerability; erlaubt dokumentiert: RUSTSEC-2024-0370 (`proc-macro-error`, unmaintained) und RUSTSEC-2024-0429 (`glib 0.18.5`, unsound/transitiv). Dependabot-Alert #1 zu `glib` nach Zielgraphprüfung als `not_used` geschlossen: nur Tauri-Linux/GTK, kein Pfad im unterstützten macOS-Ziel; bei Linux-Support oder Upstream-Upgrade neu bewerten.
- Remote: PR #1 nach korrigierter Plattformaufteilung gemergt, Merge-Commit `9f95ac81fb8b29a04f632b6b1618214745bc025a`. Pflichtchecks `Kernlogik und Security` (2:51) und `Mac-App bauen (unsigniert)` (9:18) grün. Der erste Lauf belegte die falsche Linux-Workspace-Zuordnung; L-007 und CI korrigieren sie.
- GitHub-Kontrollen read-only nachgewiesen: öffentliches Repository; Actions `selected`, nur GitHub-eigene Actions, `sha_pinning_required=true`; `main` PR-pflichtig und aktuell, beide Checks erforderlich, Admins eingeschlossen, lineare Historie, keine Force-Pushes/Löschung; Secret Scanning und Push Protection aktiv; Dependabot-Sicherheitsupdates und Alerts aktiv; private Vulnerability Reports aktiv. Zusätzliche Secret-Validity-Checks bleiben deaktiviert.
- Release-Environment: `production-release` verlangt Claus' manuelle Freigabe und geschützte Branches. Noch keine Apple-Secrets vorhanden; Workflow ist dadurch fail-closed. Einmalige Secret-Einrichtung ist in `docs/RELEASE.md` dokumentiert und erst vor einem tatsächlich beauftragten neuen Release nötig.
- Kein Release-Tag, kein neuer Release und keine Änderung vorhandener Release-Artefakte. Die drei fremden ungetrackten AUTO-Handoffs blieben unangetastet.
- Anforderungsabgleich: A-020 geprüft erfüllt. Einziger Betriebsrest ist die bewusst vertagte Environment-Secret-Einrichtung; keine offene Code- oder Repository-Härtung.


### A-020 Nachkontrolle · 2026-10-29T12:21:52+01:00

- Letzter Echtzustandscheck fand `state.json` erneut als `0644`. Ursache war die seit 08:31 Uhr weiterlaufende alte lokale Entwicklungsinstanz aus `target/release/bundle/macos/Lotse.app`; die notarisiert installierte App unter `/Applications` lief nicht.
- Die alte Instanz wurde gezielt über Bundle-ID beendet, nicht global gekillt. Der gehärtete neue Universal-Build wurde lokal mit `Developer ID Application: Claus Zeissler (ZWT6395G7Q)` signiert und gestartet. Neuer Prozesspfad: `target/universal-apple-darwin/release/bundle/macos/Lotse.app`.
- Beim ersten strikten Signaturtest fiel auf, dass `Info.plist` `CFBundleExecutable=lotse` nennt, das Universal-Skript aber hart `Contents/MacOS/Lotse` schrieb. Auf dem case-insensitiven Dateisystem lief das Bundle, die Signaturbindung war jedoch ungültig. Regressionstest zuerst rot.
- Folge-PR #10: Skript liest `CFBundleExecutable` aus beiden architekturspezifischen Plists, lehnt leere, pfadhaltige oder abweichende Namen ab und verwendet den exakten Wert für `lipo`. Test danach grün; tatsächliches Bundle enthält `Contents/MacOS/lotse`, `x86_64 arm64`.
- Lokaler Developer-ID-Test nach Korrektur: `codesign --verify --deep --strict` erfolgreich; Identifier `de.kiaffairs.lotse`, Team `ZWT6395G7Q`, erwartete Authority und Hardened Runtime bestätigt. Keine Apple-Einreichung, kein Tag und kein Release.
- Laufzeitkontrolle: `state.json` wurde nach Start nachweislich mehrfach atomar neu geschrieben und blieb `0600`; `settings.json` `0600`, App-/Soundordner `0700`. Damit ist die Migration nicht nur testseitig, sondern mit der tatsächlich laufenden neuen Instanz belegt.


## 2026-10-29T14:22:45+01:00 – Stabilität, Farblogik und Zeitübersicht gestartet (A-021 bis A-023)

- Nutzer meldet: Klänge kamen an, aber Benachrichtigungen nicht mehr; Dashboard blieb schwarz, Neustart half. Zuvor wurden Aufforderungen wiederholt ignoriert/weggeklickt. Ursache ist offen und wird vor jeder Korrektur aus Logs, Crashreports und Zustandsfluss ermittelt.
- Zusätzliche Wünsche: konsistente Farblogik für Fokus/Pause und sichtbarer Tagesverlauf mit Beginn/aktiver Dauer erkannter Tasks sowie Beginn/Ende/Dauer von Pausen.
- Datenschutzannahme: „Tasks“ meint die bereits erkannten Projekte/Agenten. Nur lokale, begrenzte Anzeige mit abgeleiteten Namen und Zeitwerten; keine dauerhafte Speicherung von Rohpfaden, Tabtiteln oder vollständigen Prozessargumenten.
- Der zuvor gestartete direkte Apple-Notarisierungsbefehl wurde vom Werkzeug/Nutzerfluss abgebrochen. Vor einer Wiederaufnahme wird geprüft, ob ein Prozess oder Teilartefakt zurückblieb. Kein erfolgreicher Apple-Status wird angenommen.
- Arbeitsbeginn und Zielabgleich: 2026-10-29T14:22:45+01:00. Nächster Schritt: reine Phase-1-Diagnose, noch keine Produktkorrektur.


### A-021 bis A-023 umgesetzt und lokal abgenommen · 2026-10-29T14:37:04+01:00

- Diagnose: weder in DiagnosticReports/CrashReporter noch im gefilterten Unified Log lag ein Lotse-/WebKit-Crash vor. Weiterlaufender nativer Klang belegt, dass Engine/Takt aktiv waren. Der Dashboard-Start ließ bei einem einmaligen Invoke-Fehler die leere Root ohne Catch/Retry stehen; der Toast konnte sein ausschließlich flüchtig zugestelltes `hint`-Event vor dem Listener verpassen. Ein Neustart lädt beide WebViews neu und passt damit zum beobachteten Recovery. Wiederholtes Schließen/Verwerfen nimmt den Zustand idempotent; kein Beleg, dass Ignorieren den Fehler ausgelöst hat.
- A-021: sichtbarer Lade-/Fehlerzustand, drei begrenzte Wiederholungen und „Erneut verbinden“; Toast registriert Listener vor dem Abruf und holt den aktuellen nativen Hinweis beim Start/Fokus nach. `ui-diagnostics.json` enthält höchstens 50 Einträge nur aus Zeitstempel und erlaubter Fehlerkategorie.
- A-022: Fokusfarbe kommt aus der konfigurierten Engine-Ampel. Pause verwendet durchgehend Cyan für Chip, Kartenkante, Modus-Badge, Ring und Beenden-Aktion; Pausenstart ist cyan umrandet.
- A-023: heutige Zeitleiste mit erkannter Aufgabe (Projekt/App/Agent), Beginn, letzter Aktivität und aktiver Dauer sowie Pausenbeginn/-ende/-dauer. Persistiert werden höchstens 50 Aufgaben und 50 Pausen; Projektpfade werden vor Speicherung auf das letzte Segment gekürzt. Tatsächliche `state.json`: Tasks vorhanden, alle Labels ohne `/` oder `\\`, Dateimodus `0600`.
- TDD: UI-Modelle und Core-Zeitmodell zuerst rot, danach grün. Abschluss: 43 Rust-Tests, 5 UI-Tests, 12 Python-/Release-/Securitytests, TypeScript/Vite-Build, Formatierung und Clippy erfolgreich.
- Ego Lite TaskSpace 22 mit harmlosen Mockdaten abgeschlossen: Fokuskarte `tone-yellow` mit `#f5b00b`; Pausenkarte/Knopf `tone-pause` mit `#00f5ff`; laufende Pause und Zeitleiste sichtbar, kein horizontaler Overflow. Ausschließlich Ego Lite, kein Chrome/Playwright.
- Universal-Build `x86_64 arm64` mit Developer ID signiert. Apple Accepted: App-Submission `31d8f567-de74-4030-8f91-a648d3b44158`, DMG-Submission `bf8a1a41-0522-479b-b7ab-fe8161f93dbd`; Tickets, strikte Signatur, Gatekeeper und DMG-Integrität grün. SHA-256: ZIP `4ca8a7690cda04744da7fec3e25b036b719edc55834245fb52a08ab2ca1e3284`, DMG `43fd20755e20cb70aa0dfc2e9fc43c488baa5ddec39ea4ab70110c23dc1f3167`.
- Zielort: alte `/Applications/Lotse.app` gezielt beendet und unter `/private/tmp/Lotse.app.before-a021-20261029` rückrollbar gesichert. Neue notarisierten App läuft aus `/Applications/Lotse.app`; Cockpit per Accessibility `background only=false`, `visible=true`. App-Datenordner `0700`, `state.json`/`settings.json` `0600`.
- Kein Tag und kein GitHub-Release. README, DE-/EN-Anleitung und SECURITY.md an Zeitansicht, Farblogik, Recovery und Datenumfang angepasst. Nächster Schritt: geschützten PR integrieren.

### Remote-Abschluss · 2026-10-29T14:46:18+01:00

- PR #11 nach beiden geschützten Pflichtchecks per Squash gemergt; `main` steht auf `c78209e`.
- `Kernlogik und Security` erfolgreich in 2:23 Minuten; `Mac-App bauen (unsigniert)` erfolgreich in 6:46 Minuten einschließlich Workspace-Tests, Clippy, Frontend- und Universal-Build.
- Der lokal installierte notarisierten Stand entspricht dem integrierten Produktcode. Die vier fremden AUTO-Handoffs wurden weder gestagt noch verändert. Kein Tag, kein GitHub-Release und keine Änderung des bestehenden Downloads.

### Nutzer-Reproduktion korrigiert Diagnose und Universal-Build · 2026-10-29T14:57:33+01:00 (A-024)

- Direkt nach PR #11 meldete der Nutzer erneut: Cockpit schwarz, Klänge hörbar, Hinweise unsichtbar. Die erste Abschlussdiagnose war damit als vollständige Ursache widerlegt. Kein Neustart vor Spurensicherung.
- Beleg: laufender nativer Prozess, sichtbare Fensterrahmen, aber keine `ui-diagnostics.json`. Unified Log zeigt für beide WebContents `DocumentLoader::mainReceivedError`/`Failed provisional load` mit `errorCode = -1004`. Der native Engine-/Klangpfad lief weiter.
- Ursache: `scripts/build-universal.sh` rief für beide Architekturen `cargo build` ohne das von `tauri build` gesetzte Feature `custom-protocol` auf. Die App enthielt den Release-Code, versuchte ihre Oberfläche aber über `http://localhost:1420/` zu laden. Der kurz gestartete lokale Server plus Cmd+R stellte die Oberfläche laut Nutzer nicht wieder her; dieser Recovery-Versuch wird ausdrücklich nicht als erfolgreich gewertet.
- TDD: neuer Test `test_universal_release_embeds_frontend_instead_of_using_dev_server` zuerst rot, danach grün. `src-tauri/Cargo.toml` definiert `custom-protocol = ["tauri/custom-protocol"]`; beide Release-Cargo-Builds aktivieren es explizit. Dokumentation erklärt die Grenze.
- Abschlussgates erneut grün: 43 Rust-Tests, 5 UI-Tests, 13 Python-/Securitytests, Build, Formatierung, Clippy. Korrigierte architekturspezifische App-Bundles wuchsen von ca. 5,5/5,9 MiB auf 7,6/7,9 MiB, weil die Frontend-Ressourcen nun eingebettet sind.
- Apple Accepted: App `73b7d690-8341-423b-93e8-573a376adad7`, DMG `58ccb4ac-0ef6-47f9-be12-17a028b3675d`; finale ZIP-SHA-256 `c00ad50b409d65d5435d9496eade825e7561e2da2dbca2e11bbe64779fe87b12`, DMG-SHA-256 `8706dcc49580a070d5e8a1dedf83788dea2270d86b8eab361abba4dab9d70d22`.
- Zielprüfung ohne Dev-Server: final notarisierten `/Applications/Lotse.app`, PID 38347; Signatur/Ticket/Gatekeeper grün, keine `-1004`-Logs. Cockpit erneut geöffnet; feste Überschriften „Ampel steht auf“ und „Heute · Aufgaben & Pausen“ bei 322 Accessibility-Knoten vorhanden; `state.json` weiterhin `0600`.
- Bestehender GitHub-Release `lotse-0.1.0` separat heruntergeladen, schreibgeschützt gemountet und kurz ohne Dev-Server gestartet: kein `-1004`. Dieser frühere Tauri-Build ist nicht betroffen; kein Austausch des veröffentlichten Downloads nötig.


## 2026-10-29T15:39:27+01:00 – Sichere GitHub-Updates gestartet (A-025)

- Nutzer beauftragt die Integration automatischer Updates aus den offiziellen GitHub Releases. Die aktuelle `0.1.0` besitzt keinen Updater und benötigt daher einmalig ein manuelles Übergangsupdate.
- Sichtbares Ziel: updaterfähiges Cockpit, feste offizielle Updatequelle, Zustimmung vor Installation sowie kryptografisch signierte Universal-Updateartefakte und Metadaten im geschützten Releasepfad. Kein neuer Release in diesem Auftrag.
- S1-Gate: Manipulierte, unsignierte oder falsch adressierte Updates dürfen die App nicht verändern; ein korrekt signiertes synthetisches Kontrollupdate muss den echten Prüfpfad bestehen. Privater Update-Schlüssel bleibt außerhalb von App und Repository; Apple Developer ID und Notarisierung bleiben getrennte Pflichtgates.
- Arbeitsbeginn und Zielabgleich: 2026-10-29T15:39:27+01:00. Die fremden ungetrackten AUTO-Handoffs bleiben unangetastet. Nächster Schritt: offizielle Tauri-v2-Spezifikation mit Ego Lite prüfen, dann TDD-Red.

### Zielabgleich · 2026-10-29T16:01:42+01:00

- Updater, Cockpit-Bedienung, geteilte Fensterrechte und signierter Releasepfad sind implementiert. Der echte Universal-Build `0.2.0` ist Developer-ID-signiert und der Laufzeitverifier akzeptiert sein signiertes Archiv; eine Bit-Manipulation und die Wiederverwendung derselben Signatur für `0.3.0` werden abgelehnt.
- Der private Updater-Schlüssel liegt nicht im Repository, sondern nur als generische Schlüsselbundobjekte; im Quellstand befindet sich ausschließlich der öffentliche Prüfschlüssel. Ein zusätzlicher Schutz lehnt `/` als Ausgabeziel des Artefaktskripts ab.
- Die lokale GitHub-CLI-Authentifizierung ist abgelaufen. Deshalb wurden weder Environment-Secrets noch PR/Remote-Änderungen behauptet oder vorgenommen. Lokale Abschlussprüfung und Commit werden unabhängig davon fertiggestellt; kein Tag oder Release.

### Lokale Abnahme und Release-Secret-Gate · 2026-10-29T16:10:46+01:00

- GitHub-CLI-Zugang über den bereits funktionierenden macOS-Credential-Helper wiederhergestellt; ein kurzzeitig verwendeter isolierter Ego-Lite-Gerätefluss wurde ohne Browser-Fallback sauber beendet. Im geschützten Environment `production-release` liegen jetzt `TAURI_SIGNING_PRIVATE_KEY` und `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`; kontrolliert wurden ausschließlich Namen und Aktualisierungszeit, keine Werte.
- Das Universal-Bundle wurde nach einer inkonsistenten alten lokalen Signatur frisch mit `Developer ID Application: Claus Zeissler (ZWT6395G7Q)` signiert und strikt verifiziert (`x86_64 arm64`, Version `0.2.0`). Das daraus neu erzeugte Updatearchiv hat SHA-256 `4f68c1199e42f15cc3bc64be4e84b9267ef673850a0a8ad6a50d51c9921d9814`; sein realer Tauri-Laufzeitverifier- und Manipulationstest ist grün.
- Frische Gates: 8/8 UI-Tests, Produktions-Frontendbuild, zunächst 18/18, nach CI-Korrektur 19/19 Python-/Release-/Securitytests, 44 reguläre Rust-Tests plus realer ignorierter Archivtest, Formatierung, Clippy mit Warnungen als Fehler, Shellsyntax, Diff-Check und npm-Audit mit 0 Schwachstellen. Updater-Prüfung hat 30 Sekunden Timeout, der bewusste Download/Installationsschritt fünf Minuten.
- Apple-Environment-Secrets bleiben weiterhin absent; der künftige Releasejob stoppt damit vor Signierung und Notarisierung. Kein Tag, Draft oder Release wurde angelegt. Nächster Schritt: gezielter Commit, Push, geschützter PR und Remote-CI.

### CI-Rückkopplung · 2026-10-29T16:13:55+01:00

- PR #13 scheiterte im Ubuntu-Job unmittelbar im Python-Vertragstest, während das macOS-Gate noch wartete. Ursache war die macOS-spezifische `plutil`-Abhängigkeit im ansonsten synthetisch plattformneutralen Artefakttest.
- Die Versionslesung nutzt jetzt Python-`plistlib`; Regressionstest erzwingt die Linux-Testbarkeit und verbietet `plutil` im Artefaktskript. 19/19 Tests und Shellsyntax lokal grün. Korrigierter Commit/CI-Lauf folgt; der fehlgeschlagene Erstlauf wird nicht als Abnahme gezählt.

### Remote-Abschluss · 2026-10-29T16:28:15+01:00

- Korrigierter Run `40899540892`: `Kernlogik und Security` erfolgreich in 3:44 Minuten; `Mac-App bauen (unsigniert)` erfolgreich in 12:36 Minuten einschließlich Workspace-Tests, Clippy, npm-Audit, Frontend und echtem Universal-Build.
- PR #13 sauber und mergefähig, danach per Squash gemergt. `main` steht auf `00d5dd029b56c0ffcdb90248b19b4e08b1155c27`; Remote-Feature-Branch gelöscht. Der veraltete bereits fehlgeschlagene Erstlauf wurde beendet, bevor sein wartender Mac-Job Ressourcen verbrauchte.
- Remote-Kontrolle: ausschließlich die zwei Updater-Secret-Namen im geschützten Environment sichtbar; nur Release `lotse-0.1.0` vorhanden. Kein `v0.2.0`-Tag, kein Draft und keine Veröffentlichung. Die sechs fremden AUTO-Handoffs blieben ungestagt und unverändert.

## 2026-10-30T11:50:00+02:00 – Laufzeit-Anzeigen und „Tag beenden“ (A-026 bis A-029)

- Nutzer: gestrige Anpassungen heute nicht sichtbar; Wunsch nach Chat-Logs, Laufzeitanzeigen und Tagesende.
- Ursache A-026: Autostart-LaunchAgent zeigt auf den veralteten Build in `target/`; Prozess seit 07:56, Binary ohne `break_timeline`, `state.json` noch `0644`. Alte Instanz beendet, `/Applications/Lotse.app` gestartet (`state.json` `0600`, 3 Aufgaben erfasst). Direktes Ändern der Autostart-Datei lehnte die Berechtigungsprüfung ab und wurde nicht umgangen.
- TDD: 9 neue Core-Tests und 6 UI-Tests zuerst rot (fehlende API), dann grün. Gates: `cargo test --workspace` (43 Core, 10 Tauri), 14 UI-Tests, 19 Python-Tests, `cargo fmt --check`, Clippy `-D warnings`, `npm run build` grün.
- Build `0.2.0` arm64 (`tauri build --no-sign`), mit Developer ID signiert, nicht notarisiert, in `/Applications` installiert; zuvor notarisierte 0.1.0 gesichert. Screenshot belegt die Laufuhren.
- Nicht ausgeführt: Klick auf „Tag beenden“ (hätte den laufenden Tag beendet); Universal-Build, Notarisierung, Release.
- Konsistenznachtrag: A-002 (Erinnerungsrhythmus, Hinweis-Karte) war bereits am 2026-10-28 geprüft (`cargo test -p lotse-core` 25/25) und blieb unverändert; die Laufzeit-Änderungen berühren seine Auslöselogik nicht.
- Status je ID: A-026 umgesetzt (Autostart-Neusetzung offen), A-027 geprüft (Screenshot), A-028 umgesetzt (Klicktest offen), A-029 umgesetzt (Granularität mit Claus klären).

## 2026-10-30T13:00:00+02:00 – Versionierung umgesetzt (A-030)

- Nach freigegebenem Plan: gemeinsames Werkzeug `scripts/versioning.py` (check/set/changelog/newer), Wrapper `set-version.sh`, `build-local.sh` (liest den Autostart-Pfad nur, ändert ihn nie), erweiterte `validate-release.sh`, Release-Text aus dem Changelog, Build-Marker `LOTSE_BUILD` (nur `release.yml` setzt `release`).
- TDD: 13 neue Python-Tests (zuerst 8 Fehlschläge/2 Fehler), 3 Rust- und 2 UI-Tests zuerst rot. Ein Regex-Fehler (`(?s)`, katastrophales Backtracking) ließ den ersten Testlauf hängen; Flag entfernt, dann grün. Gates: 32 Python-, 13 Rust-, 16 UI-Tests, Clippy `-D warnings`, `cargo fmt`, `npm run build`.
- Bewusst nicht ausgeführt: `build-local.sh` (hätte die installierte 0.2.0 ersetzt, die für den Live-Update-Test erhalten bleiben soll), `validate-release.sh` (braucht Tag und `origin/main`). Version in den Dateien bleibt 0.2.0 bis zum Release. Kein Push.

## 2026-11-03 – Versionen bereinigt, Projektführung nachgezogen

- Anforderungs-IDs: A-026 (Beobachtung), A-010 (Status), A-001 bis A-030 (Entscheidungen)
- Auf Wunsch von Claus: installierte Lotse-Versionen gezählt (1× `/Applications/Lotse.app` 0.2.0, 4 Build-Bundles in `target/`). Gelöscht: `target/universal-apple-darwin/release/bundle/macos/Lotse.app`, `target/lotse-arm64/aarch64-apple-darwin/release/bundle/macos/Lotse.app`, `target/lotse-x86_64/x86_64-apple-darwin/release/bundle/macos/Lotse.app` (alle vom 2026-10-29, `target/` ist von Git ausgeschlossen). Behalten: `/Applications/Lotse.app` und `target/release/bundle/macos/Lotse.app`. Lotse aus `/Applications` gestartet, Prozess läuft.
- Beobachtung: `~/Library/LaunchAgents/Lotse.plist` fehlt, Autostart ist aus.
- Projektführung: `ENTSCHEIDUNGEN.md` (E-001 bis E-030) angelegt, Leerzeilen in der Anforderungstabelle entfernt, Planschritte 24 bis 30 ergänzt, A-010 auf „umgesetzt“ korrigiert. `arbeitsstandard.py check` ohne Befund.
- Kein Code geändert, keine Tests neu ausgeführt.
- Versionsbezug: Commit mit diesen IDs folgt

## 2026-11-03 – Hintergrund-Wächter und Cockpit-Übersicht (A-031 bis A-034)

- Hintergrund-Wächter für die laufende App (Prozess, Neustart, CPU, Speicher, Takt, Absturzberichte, Fehlerlog), seit 11:45 ohne Befund. Nicht Teil des Repositorys.
- Auf Wunsch von Claus: Pausenuhr im Ring, „Fokus/Pause seit“ statt Lauf-Zeile, Haltungsampel als Pillen, „Entwicklung“ in „Letzte Tage“ mit Augenpausen, Lotsenregel und Feierabend; Core zählt Augenpausen.
- TDD: 4 Core-Tests (zuerst Kompilierfehler), 11 neue UI-Tests (zuerst fehlender Export bzw. 1 Fehlschlag Lotsenregel), danach grün. Frisch: `cargo test --workspace` (60), Clippy `-D warnings`, `cargo fmt --check`, `npm run test:ui` (27), `npm run build`, Python-Tests OK.
- Sichtprüfung: Ego-Lite-Screenshots der Designvorschau (Fokus, Pause, nur Bürostuhl, Entwicklung). Die laufende App blieb unberührt, keine zweite Instanz.
- App-Bundle gebaut: `LOTSE_BUILD=local-fc1db62 npm run tauri -- build --no-sign --bundles app`, Exit 0, `target/release/bundle/macos/Lotse.app` (0.2.0, unsigniert). Nicht ausgeführt: Signieren und `/Applications/Lotse.app` ersetzen (Freigabe offen).
- Versionsbezug: Commit „Cockpit-Übersicht (A-031 bis A-034)“
- 13:2x Nachtrag: Auf Rückfrage von Claus („ich sehe es in der Oberfläche nicht“) den Build fc1db62 mit Developer ID signiert, alte App nach `target/local-backup/Lotse.app` gesichert, `/Applications/Lotse.app` ersetzt und gestartet (PID 96912). Der Tagesstand blieb erhalten (231 min aktiv). Die neuen Felder `eyes_offered` und `eyes_done` sind im Zustand vorhanden. Nicht notarisiert.

## 2026-11-03 – Tagesende, A-028 live bestätigt

- Anforderungs-IDs: A-028 (geprüft), A-031 bis A-034 (installiert, Sicht offen)
- 13:51:25 „Tag beenden“ ausgelöst. `state.json` hat `day_closed_at`, Historie 2026-11-03 mit 239 min aktiv, 4 Pausen, 13 Aufgaben, Augenpausen 0/0 (Zählung erst seit 13:40). Lotse-Prozess beendet, kein Absturzbericht; der Wächter meldete „läuft nicht mehr“ um 13:51:29.
- Wächter auf Wunsch von Claus zum Sitzungsende beendet.

## 2026-11-06 – Pausenerkennung und Haltungspillen (A-035 bis A-037)

- Anforderungs-IDs: A-035, A-036, A-037
- Live-Zustand gelesen (`state.json`, Sicherung im Scratchpad der Sitzung). Befund: Die letzte Pause dauerte 26:32 min und lag damit unter 30 min, also keine lange Pause, der LongBreak-Hinweis kam bei der Rückkehr. 11 Pause-Events, Leerlauf ab 2 min. Eine Pause von 29 min war in 4 Stücke zerfallen und nicht angerechnet.
- TDD: Core-Tests zuerst Kompilierfehler, danach mit gezielt abgeschalteter Logik als Verhaltensrot belegt (Toleranz aus: 0 statt 1 lange Pause; Lücke 0 s: 2 Tests rot). 5 UI-Tests zuerst rot (fehlende Exporte).
- Frisch grün: `cargo test --workspace` (63), Clippy `-D warnings`, `cargo fmt --check`, `npm run test:ui` (32), `npm run build`, Python-Tests OK.
- Ego Lite (Vorschau `?pause=1`): keine `.seg`-Buttons, 4 Pillen-Buttons mit `aria-pressed`, Tab-Fokus wandert, „Lange Pause: noch 21 min“, Sammelzeile für kurze Unterbrechungen. Screenshot `cockpit-haltung-pause.png` im Scratchpad.
- Versionsbezug: Commit „Pausenerkennung und Haltungspillen (A-035 bis A-037)“
- Befund nach der ersten Installation (038ae69): Die zusammengeführte Pause von 29 min wird angerechnet. Die schon vorher gezählte Pause von 26,5 min setzt `last_long_break_end` aber nicht, weil die Migration bereits gezählte Pausen übersprang. Regressionstest `loading_marks_an_already_counted_26_minute_pause_as_long` war rot (Tagesbeginn statt Pausenende) und ist nach der Korrektur grün. Frisch: 64 Rust-Tests, Clippy, fmt, 32 UI-Tests, Build.
- Installation am Zielort: Build 7ae5052 mit Developer ID signiert (nicht notarisiert), `codesign --verify --deep --strict` grün, `/Applications/Lotse.app` ersetzt. Die vorherige App 0.2.0/fc1db62 liegt unter `target/local-backup/Lotse.app`. Live-`state.json` (0600) nach dem Neustart: 3 angerechnete Pausen (18,6 / 29,2 / 26,5 min), `last_long_break_end` 13:12:16, 8 statt 11 Pausen-Events, Tagesstand erhalten (239 min aktiv). Ein Screenshot des installierten Cockpits zeigt 3 Pausen und „+ 5 kurze Unterbrechungen unter 15 min“.
- Nachtrag: Claus bestätigt die Schwelle von 25 min und lässt die Hinweissperre nach Pausenende übernehmen (60 s, wie nach Meetings). Test zuerst rot (LongBreak beim Anstoßen), danach grün. Frisch: 65 Rust-Tests, Clippy, fmt, 32 UI-Tests, Build.
- Nachtrag 15:15: Nach einer bewussten Pause von 15 min kam 8 s nach der Rückkehr der Hinweis zur langen Pause. Ursache: Die letzte lange Pause lag 2 h zurück. Neue Regel: Der Hinweis kommt erst, wenn auch der Arbeitsblock pausenreif ist. Test `no_long_break_nag_right_after_a_short_break` rot → grün. Frisch: 66 Rust-Tests, Clippy, fmt, 32 UI-Tests.

## Nachprüfung 2026-11-06, 16:09 · A-035 bis A-037

Erneuter Auftrag gegen vorhandene Umsetzung abgeglichen: keine zusätzliche Codeänderung erforderlich. Prozess läuft aus `/Applications/Lotse.app`; installiertes Binary byteidentisch zum Bundle vom 15:19. Der gelesene Tageszustand enthält die 26:32-min-Pause als angerechnete Pause; `last_long_break_end` entspricht ihrem Ende um 13:12:16. Einstellungen weiterhin 30 min, Anrechnung ab 25 min. Keine Tagesdaten geändert.

Frische Nachweise: 53 Core-Tests und 32 UI-Tests grün. Ego Lite TaskSpace 20: Vorschau zeigt „Lange Pause: noch 21 min“, vier Haltungspillen als Buttons, keine `.seg`-Auswahl, passende `posture_<id>`-Aktionen und `aria-pressed`. Vorschau ist kein nativer Klicktest; reale Haltungsdaten bewusst nicht verändert. Vorhandene Installationsbelege und Regressionstests wiederverwendet. E-035 bis E-037 gelten unverändert; Alltagsbestätigung bleibt offen. Kein Build, keine Neuinstallation, kein Push nötig.

## 2026-11-06 – Push, Merge und Tagesabschluss

- Auf Auftrag von Claus: Branch `claude/20261030-laufzeit-tagesende` gepusht und PR #16 angelegt. CI „Kernlogik und Security“ grün (2 min 36 s), „Mac-App bauen (unsigniert)“ grün (12 min 42 s). Squash-Merge 9910233 in `main`, lokaler Inhalt identisch zu `main`.
- IDs: A-030 (Push/PR erledigt), A-035 bis A-037 umgesetzt, aber nicht geprüft.
- Tagesabschluss auf dem Branch `claude/20261106-tagesabschluss` mit Handoff `docs/handoffs/20261106_01_lotse-pausen-haltung-merge.md`.
