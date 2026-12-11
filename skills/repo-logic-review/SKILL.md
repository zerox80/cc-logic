---
name: repo-logic-review
description: Logik-Bug-Review des kompletten Repositorys mit vielen Agents – erst das ganze Repo anschauen, dann 10 Reviewer-Agents nacheinander (immer nur 1 gleichzeitig) gezielt nach P0-, P1- und P2-Logikfehlern suchen lassen, Duplikate zusammenführen und jeden Fund (f01, f02, …) von je 3 unabhängigen Agents validieren lassen. Alle Arbeitsdateien und der Abschlussbericht liegen im Repo unter .claude/logic-review/. Verwende diesen Skill immer, wenn der Nutzer ein Code-Review auf Logikfehler, Bugs, Fehlverhalten oder Korrektheit für das ganze Repo, Projekt oder die ganze Codebase möchte – auch wenn er nur „Logic Bugs“, „P0/P1/P2 Bugs“, „Bug-Review vom Repo“, „finde Fehler im Code“ oder „check mal das Repo auf Bugs“ schreibt. Nicht für Security-Audits und nicht für ein Review nur des aktuellen Diffs, Branches oder Pull Requests.
---

# Repo Logic Review

Ziel: echte Logikfehler (P0, P1 und P2) im ganzen Repository finden – mit möglichst wenig Fehlalarmen und ohne Duplikate. Qualität vor Menge: Ein Bericht mit zwei sicheren Funden ist mehr wert als einer mit fünfzehn Vermutungen.

## Ablauf im Überblick

| Phase | Wer | Ergebnis (alles unter `RUN`) |
|---|---|---|
| 0 Setup | du (Haupt-Agent) | Run-Ordner, `state.md` |
| 1 Repo ansehen | du | `00-repo-map.md`, `01-plan.md` mit 10 Aufträgen |
| 2 Review | 10 Reviewer-Agents, **strikt nacheinander** | `reviewers/r01.md` … `r10.md`, Register `findings.md` + `findings/fNN.md` ohne Duplikate |
| 3 Validierung | je Fund 3 Validator-Agents | `validation/fNN-v1.md` … `v3.md`, Status im Register |
| 4 Bericht | du | `REPORT.md`, `rejected.md`, Zusammenfassung im Chat |

`RUN` = `<repo>/.claude/logic-review/<run-id>/`

## Grundregeln

1. **Alles im Repo unter `.claude/`.** Jede Datei, die du oder ein Agent anlegt – Notizen, Zwischenstände, Repro-Skripte, Bericht – liegt unter `RUN`. Nichts nach `/tmp`, ins Scratchpad oder ins Home-Verzeichnis. Projektdateien werden nicht verändert, nichts wird committet, kein Branch, kein PR. Das ist ein Review; ob und wie gefixt wird, entscheidet der Nutzer danach.
2. **Immer nur ein Reviewer gleichzeitig.** Die 10 Reviewer laufen nacheinander: einen starten, auf sein Ergebnis warten, Funde einsortieren, dann den nächsten. Nie mehrere Agent-Aufrufe in derselben Nachricht, nie einen weiteren Agent starten, solange einer läuft. Das schont Ressourcen und sorgt dafür, dass jeder Reviewer die Funde seiner Vorgänger kennt – so entstehen Duplikate gar nicht erst.
3. **Nur P0, P1 und P2.** Alles darunter (P3) wird weder gemeldet noch validiert noch berichtet. P2 ist kein Sammelbecken für Vermutungen: Auch ein P2 braucht einen konkreten Auslöser und eine konkrete falsche Auswirkung.
4. **Keine Duplikate.** Jeder Fehler erscheint genau einmal im Register und im Bericht (Regeln unten).
5. **Nur Logikfehler.** Gesucht ist funktionale Korrektheit: Der Code tut etwas anderes, als er soll. Reine Sicherheitslücken (Injection, XSS, Auth-Bypass usw.) gehören in ein Security-Audit, nicht hierher.

## Schweregrade

**P0 – kritisch** (trifft bei normaler Nutzung zu, nicht nur bei exotischen Eingaben):
- Datenverlust oder Datenkorruption (persistente Daten falsch geschrieben, überschrieben, gelöscht)
- Kernfunktion liefert falsche Ergebnisse oder fällt aus
- Absturz, Hänger oder Endlosschleife im Hauptpfad
- falsche Beträge, Abrechnungen, Mengen oder Berechtigungsentscheidungen durch einen Logikfehler (z. B. invertierte Bedingung)
- irreversible Fehlaktion (falscher Datensatz gelöscht, falsche Nachricht verschickt, doppelte Buchung)

**P1 – hoch** (realistische Bedingungen, spürbarer Schaden):
- wichtige Funktion verhält sich in einem häufigen Randfall falsch (leere Liste, letzter Eintrag, Monats-/Jahreswechsel, Zeitzone, gleichzeitige Anfragen)
- inkonsistenter Zustand nach Fehler oder Teilfehler, ohne Recovery
- verschluckte Fehler, die zu stillen Falschergebnissen führen
- Race Condition mit realer Auswirkung
- Absturz bei einem häufigen Randfall

**P2 – mittel** (echter Logikfehler mit konkretem Auslöser, aber begrenztem Schaden):
- Nebenfunktion verhält sich falsch, die Kernfunktion bleibt intakt
- wichtige Funktion verhält sich in einem seltenen, aber realistischen Randfall falsch (z. B. Schaltjahr, sehr lange Eingabe, ungewöhnliche, aber gültige Konfiguration)
- falsches Ergebnis, das sichtbar ist und sich ohne bleibenden Schaden korrigieren lässt (Workaround vorhanden, kein Datenverlust)
- falsche oder irreführende Meldung bzw. Statusanzeige, die den Nutzer zu einer falschen Handlung verleitet
- Absturz in einem seltenen Randfall oder in einer Nebenfunktion

**Nicht melden:**
- P3: konstruierte Eingaben, die praktisch nie vorkommen; nur Log- oder Meldungstexte falsch, ohne Folgen; kosmetische Fehler
- Stil, Naming, Refactoring-Wünsche, Performance (außer sie führt zu Timeout oder Ausfall), fehlende Tests, Doku
- reine Security-Themen
- Hypothetisches ohne konkreten Auslöser („könnte theoretisch …“)
- Code in Vendored-, Generated- und Build-Verzeichnissen; Testcode nur, wenn Tests selbst das Produkt sind
- bekannte, als TODO/FIXME markierte Lücken, sofern sie nicht P0 sind

## Phase 0 – Setup

1. **Repo bestimmen:** `git rev-parse --show-toplevel`. Ohne Git: das aktuelle Arbeitsverzeichnis, wenn es erkennbar ein Projekt ist. Ist unklar, welches Repo gemeint ist (z. B. leerer Ordner), frag den Nutzer.
2. **Fokus:** Hat der Nutzer einen Pfad oder ein Thema genannt, schränkt das den Scope ein. Notiere das später im Plan.
3. **Run-Ordner:** Run-ID = Zeitstempel `YYYYMMDD-HHMM`. Lege `RUN/`, `RUN/reviewers/`, `RUN/findings/`, `RUN/validation/` an.
4. **Git-Schutz:** Fehlt `<repo>/.claude/logic-review/.gitignore`, lege sie mit dem Inhalt `*` an. Dann landen Reviewdateien nie versehentlich in einem Commit, ohne dass Dateien außerhalb von `.claude/` angefasst werden.
5. **`RUN/state.md`** anlegen und nach jedem Schritt aktualisieren: aktuelle Phase, erledigte Reviewer, erledigte Validierungen, Commit-Hash (`git rev-parse --short HEAD`, plus Hinweis, falls der Arbeitsbaum Änderungen hat).
6. **Fortsetzen:** Wird ein abgebrochener Run fortgesetzt (der Nutzer sagt das, oder du arbeitest nach einer Kontext-Zusammenfassung weiter), lies `state.md` und `findings.md` und mach dort weiter, statt neu zu starten.

## Phase 1 – Repo ansehen

Das machst du selbst: Du brauchst das Verständnis später für den Plan, das Zusammenführen von Duplikaten und das Bewerten der Validierungen. Nur bei sehr großen Repos (Faustregel: über ~2000 Quelldateien) darfst du die Kartierung an einen einzelnen Explore-Agent abgeben; die Reviewer starten erst danach, es läuft also weiterhin nur ein Agent.

Schau dir an:
- README, Doku, `CLAUDE.md`/`AGENTS.md`, Manifeste (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`, `*.csproj` …), CI-Konfiguration
- Verzeichnisbaum ohne `node_modules`, `dist`, `build`, `vendor`, `.venv`, `target`, Lockfiles, generierten Code
- Einstiegspunkte: `main`, Server-Routen, CLI-Kommandos, Jobs/Cron, Event-Handler, öffentliche API einer Library
- Datenmodell und Persistenz (Schema, Migrationen, Repositories/DAOs)
- Tests: was abgedeckt ist und was nicht
- Hotspots aus Git (Bash):
  - oft geänderte Dateien: `git log --since="12 months ago" --format= --name-only | sort | uniq -c | sort -rn | head -30`
  - Stellen mit früheren Bugfixes: `git log --oneline -i --grep=fix | head -50`

Schreibe `RUN/00-repo-map.md` (höchstens ~150 Zeilen):
- Zweck und Tech-Stack
- Module: Pfad → Verantwortung (eine Zeile je Modul)
- kritische Flüsse, in denen ein Fehler P0 wäre: Einstiegspunkt → beteiligte Dateien
- Hotspots
- ausgeschlossene Bereiche und warum

Schreibe `RUN/01-plan.md` mit 10 Aufträgen `r01` … `r10`. Jeder Auftrag hat:
- **Linse** (siehe Tabelle)
- **Scope:** konkrete Pfade, priorisiert
- **Leitfragen:** 3–5 Fragen speziell für dieses Repo (nicht generisch – z. B. „Was passiert in `applyDiscount`, wenn zwei Gutscheine denselben Artikel betreffen?“)

Abdeckung: Jedes relevante Modul kommt in mindestens einem Auftrag vor, die kritischsten Flüsse aus der Repo-Map in mindestens zwei Linsen.

Standard-Linsen – passe sie ans Repo an. Gibt es z. B. keine Nebenläufigkeit, ersetze r07 durch eine Linse, die hier mehr bringt:

| # | Linse | Typische Fehler |
|---|---|---|
| r01 | Kernlogik & Hauptflüsse | Berechnungen, Geschäftsregeln, falsches Ergebnis im Normalfall |
| r02 | Grenzen & Off-by-one | Indizes, Bereiche, Pagination, leere oder einelementige Listen, Schleifenende, inklusive vs. exklusive Grenzen |
| r03 | Bedingungen & Kontrollfluss | invertierte oder falsche Bedingungen, Operator-Präzedenz, `&&`/`\|\|` vertauscht, fehlende Zweige, falsches Early Return, Fallthrough |
| r04 | Fehlerbehandlung | verschluckte Exceptions, falsche Weitergabe, Teilfehler hinterlässt halben Zustand, fehlendes Cleanup/Rollback, Retries mit doppelter Wirkung |
| r05 | Werte, Typen & Konvertierung | null/undefined/None, Typ-Coercion, Parsing, Rundung, Float bei Geld, Overflow, Einheiten, Datum/Zeitzone/Sommerzeit |
| r06 | Zustand & Lebenszyklus | Zustandsautomaten, Cache-Invalidierung, Init-Reihenfolge, veralteter Zustand, geteilte veränderliche Objekte, Ressourcen-Lebenszyklus |
| r07 | Nebenläufigkeit & Async | Races, fehlendes `await`, Reihenfolge, Locks, Idempotenz, doppelte Verarbeitung |
| r08 | Persistenz & Datenkonsistenz | Transaktionen, Migrationen, Serialisierung hin und zurück, Schema vs. Code, Update/Delete trifft falsche Datensätze |
| r09 | Schnittstellen & Verträge | falsche Annahmen zwischen Aufrufer und Aufgerufenem, vertauschte Argumente, falsche Defaults/Config, ignorierte Rückgabewerte |
| r10 | Joker | frischer Blick auf die kritischsten Flüsse aus der Repo-Map, Ende zu Ende vom Einstiegspunkt bis zur Persistenz |

## Phase 2 – 10 Reviewer, nacheinander

Für `r01` bis `r10`, einer nach dem anderen:

1. **Prompt bauen** aus der Reviewer-Vorlage (unten). Setze unter `{BEKANNT}` alle Zeilen des aktuellen Registers ein (`fNN | Ort | Titel`), oder „(noch keine)“.
2. **Genau einen Agent starten:** Agent-Tool (in älteren Versionen „Task“), `subagent_type: general-purpose`, Beschreibung `Logic review rNN`. Keine weiteren Agent-Aufrufe in derselben Nachricht.
3. **Warten**, bis der Reviewer fertig ist. Laufen Subagents im Hintergrund, wartest du auf die Fertig-Meldung und startest in der Zwischenzeit keinen anderen Agent.
4. **Ergebnis lesen:** Die Antwort ist eine Kurzliste; Details stehen in `RUN/reviewers/rNN.md`.
5. **Einsortieren** nach den Duplikat-Regeln, Register und Fund-Dateien aktualisieren.
6. **`state.md`** aktualisieren: `rNN` erledigt, Anzahl neuer Funde und Duplikate.

Scheitert ein Reviewer (Fehler, Abbruch), starte ihn einmal neu. Scheitert er erneut, vermerke das in `state.md` und später im Bericht, und mach mit dem nächsten weiter.

### Duplikate erkennen und zusammenführen

Ein Duplikat ist derselbe Fehler, nicht dieselbe Formulierung. Leitfrage: **Würde derselbe Fix beide Meldungen erledigen?** Dann ist es ein Fund.

- Gleiche Stelle oder Funktion, gleicher Defekt, andere Worte → Duplikat.
- Defekter Helper, gemeldet von verschiedenen Aufrufstellen aus → ein Fund mit der Ursache im Helper; die Aufrufstellen sind betroffene Orte.
- Gleiches kopiertes Fehlermuster an mehreren Stellen → ein Fund mit allen Orten.
- Verschiedene Defekte in derselben Funktion → getrennte Funde.

Bei einem Duplikat: keine neue ID. Trage den Reviewer bei „Gemeldet von“ nach und ergänze in `findings/fNN.md` nur echte neue Informationen (weiterer Auslöser, weiterer Ort).

Bei einem neuen Fund: nächste freie ID (`f01`, `f02`, … zweistellig, fortlaufend, nie wiederverwendet). Lege `RUN/findings/fNN.md` an – Inhalt wie im Reviewer-Format, plus Zeile `Gemeldet von: rNN (Kn)` – und ergänze `RUN/findings.md`:

```
| ID | Schwere (Reviewer) | Titel | Ort | Gemeldet von | Status |
|---|---|---|---|---|---|
| f01 | P1 | Rabatt wird doppelt abgezogen | src/cart/total.ts:88 | r01, r05 | offen |
```

Vorfilter: Ist ein Kandidat offensichtlich kein P0/P1/P2 oder offensichtlich kein Logikfehler (Stil, reine Performance, reine Security), registriere ihn nicht, sondern notiere ihn mit Grund „Vorfilter“ in `RUN/rejected.md`. Im Zweifel registrieren und validieren lassen.

## Phase 3 – Validierung, 3 Agents pro Fund

Erst wenn alle 10 Reviewer fertig sind – so wird nichts doppelt validiert. Reihenfolge: P0 vor P1 vor P2, innerhalb davon nach ID.

Pro Fund:
1. **Drei Validatoren in einer Nachricht starten** (V1, V2, V3), Vorlage unten, jeweils mit eigenem Schwerpunkt. Daneben läuft kein anderer Agent. Validatoren bekommen nur `findings/fNN.md` und die Repo-Map – nie die Ergebnisse der anderen Validatoren.
2. **Auf alle drei warten.**
3. **Auswerten** nach den Regeln unten, Status in `findings.md` und `state.md` eintragen.
4. Dann der nächste Fund (f01 → 3 Agents, f02 → 3 Agents, …).

### Auswertung

- **Bestätigt**, wenn mindestens 2 von 3 Validatoren `BESTÄTIGT` sagen. Sonst **verworfen**.
- **Schwere** aus den Stimmen aller drei, wobei `WIDERLEGT` und `UNKLAR` als `NIEDRIGER` zählen:
  - mindestens 2 Stimmen P0 → **P0**
  - sonst mindestens 2 Stimmen P0 oder P1 → **P1**
  - sonst mindestens 2 Stimmen P0, P1 oder P2 → **P2**
  - sonst **herabgestuft** → fliegt raus (unter P2)
- **2:1 mit Gegenbeweis:** Nennt der widersprechende Validator unter `GEGENBEWEIS` eine konkrete Stelle (z. B. einen Guard), prüfe genau diese Stelle selbst. Hält der Gegenbeweis, ist der Fund verworfen.
- Zeigt die Validierung, dass zwei Funde dieselbe Ursache haben, führe sie zusammen: die niedrigere ID bleibt, die andere bekommt den Status „Duplikat von fXX“.

Status im Register: `bestätigt P0 (3/3)`, `bestätigt P1 (2/3)`, `bestätigt P2 (2/3)`, `verworfen`, `herabgestuft`, `Duplikat von fXX`.

## Phase 4 – Bericht

`RUN/REPORT.md` – nur bestätigte P0/P1/P2-Funde, jeder genau einmal, sortiert nach Schwere (P0, dann P1, dann P2) und innerhalb davon nach ID:

```
# Logic Review – <Repo-Name>
Run <run-id> · Commit <hash> · <Datum>

## Zusammenfassung
Reviewer: 10 · Kandidaten: X · nach Duplikat-Abgleich: Y · bestätigt: Z (P0: a, P1: b, P2: c) · verworfen/herabgestuft: d

| ID | Schwere | Titel | Ort | Stimmen |
|---|---|---|---|---|

## Funde

### f01 – <Titel> (P0, 3/3)
**Ort:** `pfad:zeile` (weitere Orte)
**Fehler:** was der Code tut vs. was er tun müsste
**Auslöser:** konkrete Eingabe/Abfolge und Einstiegspunkt
**Auswirkung:** was schiefgeht und wen es trifft
**Belege:** kurze Codezitate mit pfad:zeile
**Fix-Vorschlag:** 1–3 Sätze
**Validierung:** je ein Satz von V1, V2, V3
```

Gibt es keinen bestätigten Fund, sag das klar und liste, welche Bereiche geprüft wurden – „nichts gefunden“ ist ein gültiges Ergebnis.

`RUN/rejected.md`: Tabelle `ID | Titel | Grund | Stimmen` für verworfene, herabgestufte und vorgefilterte Kandidaten – damit beim nächsten Lauf niemand dieselben Fehlalarme erneut prüft.

`state.md` auf `Phase: fertig` setzen.

Im Chat: kurze Zusammenfassung mit den Zahlen, die Tabelle der bestätigten Funde und ein Link auf `.claude/logic-review/<run-id>/REPORT.md`. Keine Fixes ohne Auftrag des Nutzers.

## Vorlage: Reviewer-Prompt

```
Du bist Reviewer {NN} von 10 in einem Logik-Bug-Review des Repositorys {REPO}.
Ziel: echte Logikfehler mit Schweregrad P0, P1 oder P2 finden – nichts anderes. Arbeite zuerst die kritischen Flüsse ab (P0/P1), melde aber auch jeden sauber belegten P2.

Kontext
- Repo-Überblick: {RUN}/00-repo-map.md – lies ihn zuerst.
- Deine Linse: {LINSE}
- Scope (in dieser Reihenfolge priorisieren): {SCOPE}
- Leitfragen: {LEITFRAGEN}
Du darfst Code außerhalb des Scopes lesen, um Aufrufer, Guards und Datenflüsse zu prüfen.

Schweregrade
- P0: Datenverlust/-korruption; Kernfunktion falsch oder ausgefallen; Absturz/Hänger im Hauptpfad; falsche Beträge, Mengen oder Berechtigungsentscheidungen; irreversible Fehlaktion – jeweils bei normaler Nutzung.
- P1: wichtige Funktion falsch in einem häufigen Randfall; inkonsistenter Zustand nach Teilfehler; verschluckte Fehler mit stillen Falschergebnissen; Race Condition mit realer Auswirkung; Absturz bei häufigem Randfall.
- P2: echter Logikfehler mit begrenztem Schaden – Nebenfunktion falsch; wichtige Funktion falsch in einem seltenen, aber realistischen Randfall; sichtbares Falschergebnis ohne bleibenden Schaden (korrigierbar, Workaround vorhanden); irreführende Meldung/Statusanzeige, die zu einer falschen Handlung verleitet; Absturz in seltenem Randfall oder in einer Nebenfunktion.
Nicht melden: P3 (konstruierte Eingaben, die praktisch nie vorkommen; kosmetisch; nur Logs ohne Folgen), Stil, Refactoring, Performance ohne Ausfall, fehlende Tests, Doku, reine Security-Themen, Hypothetisches ohne konkreten Auslöser, Vendored/Generated/Build-Code.

Bereits bekannte Funde – NICHT erneut melden, auch nicht anders formuliert oder von einer anderen Aufrufstelle aus:
{BEKANNT}

Arbeitsweise
- Lies den Code wirklich, statt nach Mustern zu raten. Verfolge für jeden Kandidaten den Pfad vom Einstiegspunkt bis zur Fehlerstelle und prüfe, ob davor ein Guard, eine Validierung, ein Typ, ein DB-Constraint oder ein Aufrufer den Fall verhindert.
- Melde nur, was du mit konkretem Auslöser (Eingabe oder Abfolge) und konkreter falscher Auswirkung belegen kannst.
- Lieber null Funde als ein schwacher. Null Funde sind ein gültiges Ergebnis.

Regeln
- Ändere keine Projektdateien, committe nichts, keine Installationen, kein Netzwerk.
- Schreibe ausschließlich nach {RUN}/ – nirgendwo sonst (kein /tmp, kein Home-Verzeichnis).

Ausgabe
1. Schreibe {RUN}/reviewers/r{NN}.md mit einem Abschnitt pro Kandidat:
   ## K<n> – <Titel>
   - Schwere: P0 | P1 | P2
   - Ort: `pfad:zeile[-zeile]` (Funktion/Methode)
   - Fehler: was der Code tut vs. was er tun müsste
   - Auslöser: konkrete Eingabe/Abfolge und Einstiegspunkt
   - Auswirkung: was konkret schiefgeht und wen es trifft
   - Belege: kurze Codezitate mit pfad:zeile; welche möglichen Guards du geprüft hast und warum sie nicht greifen
   - Fix-Idee: 1–2 Sätze
   Am Ende ein Abschnitt „Geprüft ohne Fund“ mit Stichpunkten, welche Bereiche du durchgesehen hast.
2. Deine letzte Antwort ist NUR die Kurzliste, eine Zeile pro Kandidat:
   K<n> | P0/P1/P2 | pfad:zeile | Titel
   oder genau: KEINE FUNDE
```

## Vorlage: Validator-Prompt

Schwerpunkte für `{WINKEL}`:
- **V1 – Code-Pfad:** Verfolge den Code beim genannten Auslöser Schritt für Schritt – Werte, Typen, Kontrollfluss, Semantik der verwendeten Bibliotheksfunktionen. Tut er wirklich das Behauptete?
- **V2 – Erreichbarkeit:** Kann der Auslöser über echte Einstiegspunkte (API, UI, CLI, Jobs, Events, öffentliche Library-API) überhaupt eintreten? Prüfe alle Aufrufer, vorgelagerte Validierung, Typen, DB-Constraints und Konfiguration.
- **V3 – Absicht & Schwere:** Ist das Verhalten beabsichtigt oder dokumentiert (Tests, Doku, Kommentare, `git log`/`git blame`)? Ist die Auswirkung wirklich P0, P1 oder P2 – und welche Stufe genau? Wenn mit wenig Aufwand und ohne Seiteneffekte möglich (keine echten Datenbanken, Dienste oder Netzwerk), reproduziere mit einem minimalen Skript oder Test unter `{RUN}/repro/` und halte die echte Ausgabe fest.

```
Du bist Validator V{K} für Fund {FID} aus einem Logik-Bug-Review des Repositorys {REPO}.
Du arbeitest unabhängig: Du siehst weder die anderen Validatoren noch ihr Ergebnis.

Lies:
- {RUN}/findings/{FID}.md – die Behauptung
- {RUN}/00-repo-map.md – Überblick über das Repo

Haltung: skeptisch. Reviewer liegen oft falsch – übersehene Guards, falsch gelesene Typen, beabsichtigtes Verhalten, unrealistische Auslöser. Suche aktiv nach Gründen, warum der Fund NICHT stimmt. Bestätige nur, was du selbst im Code nachvollzogen hast.

Dein Schwerpunkt: {WINKEL}
Prüfe trotzdem den ganzen Fund, bevor du urteilst.

Schweregrade
- P0: Datenverlust/-korruption; Kernfunktion falsch oder ausgefallen; Absturz/Hänger im Hauptpfad; falsche Beträge, Mengen oder Berechtigungsentscheidungen; irreversible Fehlaktion – jeweils bei normaler Nutzung.
- P1: wichtige Funktion falsch in einem häufigen Randfall; inkonsistenter Zustand nach Teilfehler; verschluckte Fehler mit stillen Falschergebnissen; Race Condition mit realer Auswirkung; Absturz bei häufigem Randfall.
- P2: echter Logikfehler mit begrenztem Schaden – Nebenfunktion falsch; wichtige Funktion falsch in einem seltenen, aber realistischen Randfall; sichtbares Falschergebnis ohne bleibenden Schaden (korrigierbar, Workaround vorhanden); irreführende Meldung/Statusanzeige, die zu einer falschen Handlung verleitet; Absturz in seltenem Randfall oder in einer Nebenfunktion.
- NIEDRIGER: alles darunter (konstruierte Eingaben, die praktisch nie vorkommen; kosmetisch; nur Logs ohne Folgen).

Regeln
- Ändere keine Projektdateien, committe nichts, keine Installationen, kein Netzwerk.
- Schreibe ausschließlich nach {RUN}/. Repro-Skripte, falls du welche schreibst: {RUN}/repro/{FID}-v{K}.*

Ausgabe
1. Schreibe {RUN}/validation/{FID}-v{K}.md: Verdikt, Schwere, Begründung Schritt für Schritt mit pfad:zeile, ggf. Gegenbeweis, ggf. Repro mit echter Ausgabe.
2. Deine letzte Antwort sind NUR diese vier Zeilen:
   VERDIKT: BESTÄTIGT | WIDERLEGT | UNKLAR
   SCHWERE: P0 | P1 | P2 | NIEDRIGER
   GEGENBEWEIS: <pfad:zeile> oder -
   KURZ: <ein Satz>
```

## Aufwand

10 Reviewer + 3 × Anzahl der Funde nach Duplikat-Abgleich. Bei 8 Funden sind das 34 Agents. Mit P2 kommen meist deutlich mehr Funde zusammen als nur mit P0/P1 – entsprechend mehr Validatoren. Sag dem Nutzer am Anfang kurz, dass der Lauf eine Weile dauert, und halte ihn nach jedem Reviewer mit einer Zeile auf dem Laufenden (z. B. „r04 fertig: 2 neue Funde, 1 Duplikat“).
