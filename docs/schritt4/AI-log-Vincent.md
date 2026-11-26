# AI-LOG — Vincent (Schritt 4)

**Tool:** Copilot SDK in VS Code  
**Zeitraum:** 26.11.2026  
**Bereich:** B (Linter als Qualitäts-Gate) und C (individuelles AI-LOG)

## Eintrag 1 — Aufgabenstellung und Vorgehen klären

| Feld | Inhalt |
|---|---|
| Datum | 2026-11-26 |
| Tool | Copilot SDK in VS Code |
| Prompt | „ich muss B machen gehen wir das mal durch; fange jetzt schon meinen AI LOG aus C zu schreiben“ |
| Zweck | Die Anforderungen von B und C im Team-Assignment verstehen und den eigenen Schritt-4-Log beginnen. |
| Übernommen | Aus dem Assignment herausgearbeitet: B verlangt ein Lint-Qualitäts-Gate, das Fehler blockiert, sowie einen nachvollziehbaren Nachweis. C verlangt ein individuelles Log mit Prüfmethode pro Eintrag und einem Abschnitt zu bewusst nicht mit AI erzeugten Projektteilen. Im Repository war zu diesem Zeitpunkt keine Lint-Konfiguration vorhanden. |
| Korrigiert/Abgelehnt | Die AI begann voreilig, ESLint, CI und einen Pre-Commit-Hook auszuwählen und einzurichten. Vincent stellte klar, dass B zunächst nur gemeinsam durchgesprochen werden soll und die Entscheidungen bei ihm bleiben. Die voreilig begonnenen Änderungen wurden zurückgenommen; es wurde keine Lösung für B beschlossen. |
| Prüfmethode | Assignment-PDF und vorhandene Schritt-4-Dokumente gelesen; Repository-Status nach dem Zurücknehmen geprüft. `git status --short` war leer und `npm ls @nuxt/eslint eslint husky typescript --depth=0` zeigte keine dieser Abhängigkeiten. Es wurde kein Lint-Test ausgeführt. |

## Eintrag 2 — Lint-Regeln und Gate festlegen

| Feld | Inhalt |
|---|---|
| Datum | 2026-11-26 |
| Tool | Copilot SDK in VS Code |
| Prompt | „ich hab mich entschieden probieren wir ESLINT und halte dich genau an die abgaben bei den Smells falls du irgendwelche zusätzlich Smell bzw. Edgecases findest die in projekt passen dann frag mich ob man sie hinzufügen kann“ |
| Zweck | ESLint für B auswählen und den Umfang der Smell-Regeln sowie die Blockierung gemeinsam festlegen. |
| Übernommen | Vincent entschied sich für ESLint und einen Pre-Commit-Hook. Die Konfiguration beschränkt sich auf `no-unused-vars` und `no-magic-numbers`, passend zu den Beispielen im Assignment; zusätzliche Regeln wurden nicht aufgenommen. Für die bestehenden HTTP-404-Statuswerte entschied Vincent sich nach Rückfrage für eine benannte Konstante. |
| Korrigiert/Abgelehnt | Keine weiteren Smell-Regeln ergänzt. Beim ersten Lint-Lauf wurde das unbenutzte `emit` in `SessionFilterBar.vue` gefunden. Der Template-Handler wurde auf das bereits deklarierte typisierte `emit('clear')` umgestellt, statt die Event-Deklaration zu entfernen. |
| Prüfmethode | `npm run lint` bestand nach der Anpassung ohne Warnungen oder Fehler; ein temporärer Probe-Ausdruck mit einer nackten Zahl wurde separat von `no-magic-numbers` abgewiesen. `npm run build` bestand ebenfalls. |

## Eintrag 3 — Pre-Commit-Blockierung nachweisen

| Feld | Inhalt |
|---|---|
| Datum | 2026-11-26 |
| Tool | Copilot SDK in VS Code |
| Prompt | Entscheidung im Formular: „Pre-Commit-Hook“; zum HTTP-404-Edgecase: „Benannte Konstante“. |
| Zweck | Nachweisen, dass ein absichtlich fehlerhafter Commit durch den Hook tatsächlich verhindert wird. |
| Übernommen | Eine temporäre Datei mit einer absichtlich unbenutzten Variable wurde staged und ein Commit versucht. Der Hook führte `npm run lint` aus und stoppte den Commit mit Exit-Code 1: `1:7 error 'lintGateProbe' is assigned a value but never used no-unused-vars`; anschließend: `husky - pre-commit script failed (code 1)`. |
| Korrigiert/Abgelehnt | Die Testdatei wurde entfernt und aus dem Index genommen. Es wurde kein Test-Commit angelegt. |
| Prüfmethode | Ausgabe des echten `git commit`-Versuchs geprüft (`commit-exit=1`); danach `git status --short` und `git log -1 --oneline` geprüft. Der letzte Commit blieb unverändert. |

## Eintrag 4 — Strikte Gleichheitsvergleiche ergänzen

| Feld | Inhalt |
|---|---|
| Datum | 2026-11-26 |
| Tool | Copilot SDK in VS Code |
| Prompt | „füge eqeqeq hinzu“ |
| Zweck | Die nach gemeinsamer Erklärung ausgewählte Zusatzregel in das bestehende ESLint-Gate aufnehmen. |
| Übernommen | `eqeqeq` wurde als Fehlerregel für JavaScript, TypeScript und Vue-Scripts ergänzt. |
| Korrigiert/Abgelehnt | Keine weiteren Regeln ergänzt; insbesondere blieb `no-console` unverändert. |
| Prüfmethode | `npm run lint` bestand für den vorhandenen Code. Ein temporärer Test mit `'1' == '1'` wurde separat mit `Expected '===' and instead saw '=='` abgewiesen; die Testdatei wurde danach entfernt. |

## Bewusst nicht mit AI erzeugt

Die Programmierung von useConferenceData.ts  und useSessionFilter.ts habe ich selbst umgesetzt, damit in Typescript bzw. Javascript wieder rein komme. Anschließend habe ich meinen Code vom Copiloten review lassen um mehr davon zu lernen.
## Ergänzungen

Dieses Log wird im Verlauf der Arbeit an Schritt 4 um weitere tatsächliche AI-Einsätze ergänzt. Es ist noch nicht vollständig: Gefordert sind mindestens drei Einträge.
