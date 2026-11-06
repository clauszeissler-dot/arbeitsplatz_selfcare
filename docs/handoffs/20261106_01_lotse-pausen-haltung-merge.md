# Handoff — Lotse (arbeitsplatz_selfcare) — 2026-11-06

## Stand
Live-Befund vom 2026-11-06: Nach einer Pause von 26 min kam sofort „keine lange Pause“. Außerdem gab es zu viele kleine Pausen, und die Haltungskarte hatte doppelte Buttons. Alles behoben, installiert und über PR #16 nach `main` gemergt.

- A-035 → E-035: Eine lange Pause zählt ab 5/6 der eingestellten Dauer (30 → 25 min, von Claus bestätigt). Nach dem Ende einer Leerlaufpause gibt es 60 s Ruhe, wie nach Meetings. Der Hinweis auf die lange Pause kommt erst, wenn der laufende Block wieder pausenreif ist, also nicht mehr direkt nach einer kurzen Pause. · Claus, 2026-11-06 · live Build 5ab4e86 am 2026-11-06
- A-036 → E-036: Unterbrechungen bis 60 s werden zu einer Pause zusammengeführt. Gespeicherte Pausen werden einmalig migriert. Kurze Pausen unter der Mindestdauer erscheinen gesammelt in einer Zeile. · Claus, 2026-11-06 · live 5ab4e86
- A-037 → E-037: Die Haltungspillen mit Prozent und Ampel sind jetzt klickbare Buttons. Die Einzel-Buttons sind entfallen. · Claus, 2026-11-06 · live 5ab4e86
- A-030: Push und PR sind erledigt (PR #16, Squash 9910233, CI grün). Release 0.3.0 steht weiter aus.
- Geprüft im Sinne von „Status geprüft“: keine neue ID. A-035 bis A-037 sind umgesetzt und installiert, die Bestätigung durch Claus im Alltag fehlt.

## Geänderte Dateien
- `core/src/engine.rs`: Toleranz für lange Pausen, Zusammenführung und Migration, Hinweissperre, Regel für den Hinweis auf die lange Pause, neue Tests
- `ui/src/dashboard-model.ts`, `ui/src/dashboard-model.test.ts`: `postureButtons`, `pauseList` und `longBreakFact` mit Tests
- `ui/src/dashboard.ts`, `ui/src/dashboard.css`, `ui/src/api.ts`: klickbare Pillen, Pausenliste mit Sammelzeile, Fortschritt der langen Pause, neue Felder im Snapshot
- `AENDERUNGEN.md`, `ENTSCHEIDUNGEN.md`, `PLAN.md`, `ARBEITSLOGBUCH.md`: A-035 bis A-037, E-035 bis E-037 mit Nachträgen, Abschlussabgleich, nächster Schritt
- `docs/handoffs/20261106_01_lotse-pausen-haltung-merge.md`: dieses Handoff

## Verifikation
- Getestet: `cargo test --workspace` mit 66 Tests grün, `cargo clippy --workspace --all-targets -- -D warnings` grün, `cargo fmt --all -- --check` grün, `npm run test:ui` mit 32 Tests grün, `npm run build` grün.
- Rot → Grün:
  - `a_26_minute_pause_counts_as_long_break_and_no_long_hint_follows`
  - `loading_marks_an_already_counted_26_minute_pause_as_long`
  - `a_brief_mouse_move_during_a_pause_does_not_pop_up_a_hint`
  - `no_long_break_nag_right_after_a_short_break`
- CI zu PR #16: beide Pflichtprüfungen grün.
- Zielort:
  - `/Applications/Lotse.app` mit Build 5ab4e86, Developer-ID-signiert, `codesign --verify --deep --strict` grün, Prozess läuft.
  - `state.json` nach dem Neustart: Tagesstand erhalten (4 Pausen, 328 min aktiv).
  - Die vorherige App liegt unter `target/local-backup/Lotse.app`.
- Nicht getestet:
  - Haltungspillen in der installierten App, nur in der Ego-Lite-Vorschau geprüft.
  - Verhalten der neuen Hinweisregel im Alltag.
  - Der Build ist nicht notarisiert.
  - `arbeitsstandard verify` hat für das Projekt keinen Befehl definiert.
- Secrets-Check: `git diff` nach Schlüsselmustern durchsucht, kein Fund.
- PersonalOS-Rückschreibung: siehe Commit im PersonalOS vom 2026-11-06, Lotse-Projekt-Record ergänzt.

## Git-Status
Branch `claude/20261106-tagesabschluss`, abgezweigt von `main` (9910233). Darauf liegt der lokale Abschluss-Commit mit den Projektdateien und diesem Handoff, nicht gepusht. Der Feature-Branch `claude/20261030-laufzeit-tagesende` ist gemergt und liegt noch auf GitHub; er kann gelöscht werden. Ungetrackt bleiben die `docs/handoffs/AUTO_20261029_*.md`, sie werden bewusst nicht committet.

## Offene Folgeschritte
1. A-035: Claus bestätigt die Pausenregeln im Alltag (Toleranz, 60 s Ruhe, kein Nörgeln nach kurzer Pause). Danach „geprüft“.
2. A-036: Claus bestätigt die zusammengefasste Pausenliste im Cockpit.
3. A-037: Claus prüft die klickbaren Haltungspillen in der installierten App.
4. A-031, A-032, A-033, A-034: Sichtbestätigung des Cockpits und der Schwellen durch Claus.
5. A-026: Autostart „Beim Anmelden starten“ wieder einschalten und den Pfad prüfen.
6. A-010: Klangabnahme durch Claus.
7. A-029: Granularität der Tagesprotokolle klären.
8. A-005: Sichtbestätigung offen.
9. A-030: Nur auf Auftrag: Apple-Secrets, Release 0.3.0 und Live-Update-Test 0.2.0 → 0.3.0.
10. Nur auf Wunsch: Abschluss-Branch per PR nach `main`, gemergten Feature-Branch löschen, `target/local-backup/Lotse.app` aufräumen.

## Sources
- ARBEITSLOGBUCH.md: Abschnitte „2026-11-06 – Pausenerkennung und Haltungspillen“ und „2026-11-06 – Push, Merge und Tagesabschluss“
- PR https://github.com/clauszeissler-dot/arbeitsplatz_selfcare/pull/16, Merge 9910233
- Commits 038ae69, 7ae5052, 6a4603d, b96664b, 5ab4e86, 4782d0a (Doku aus einer anderen Sitzung)
- ENTSCHEIDUNGEN.md E-035 bis E-037 mit Nachträgen vom 2026-11-06

## Re-entry
Lies dieses Handoff, ZIEL.md, AENDERUNGEN.md, ENTSCHEIDUNGEN.md und PLAN.md, dann weiter mit dem ersten offenen Folgeschritt.
