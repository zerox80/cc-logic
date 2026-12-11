# cc-logic

Skill für Claude Code, der ein komplettes Repository nach Logikfehlern mit Schweregrad P0, P1 und P2 durchsucht.

## Ablauf

1. Das Repo wird angesehen: Einstiegspunkte, Datenmodell, Tests und Git-Hotspots. Daraus entsteht ein Plan mit 10 Aufträgen.
2. 10 Agents suchen nacheinander nach Logikfehlern, jeder mit eigenem Schwerpunkt. Es läuft immer nur einer gleichzeitig.
3. Doppelte Meldungen werden zusammengeführt. Jeder Fehler bekommt genau eine ID (`f01`, `f02`, …).
4. Jeder Fund wird von 3 unabhängigen Agents geprüft und ist ab 2 von 3 Stimmen bestätigt.
5. Der Bericht enthält nur bestätigte P0/P1/P2-Funde.

Alle Dateien landen im untersuchten Repo unter `.claude/logic-review/<zeitstempel>/`. Projektdateien werden nicht verändert, und es wird nichts committet.

## Installation

PowerShell:

```powershell
git clone https://github.com/zerox80/cc-logic
Copy-Item -Recurse cc-logic/skills/repo-logic-review "$HOME/.claude/skills/"
```

Bash:

```bash
git clone https://github.com/zerox80/cc-logic
cp -r cc-logic/skills/repo-logic-review ~/.claude/skills/
```

## Benutzung

In Claude Code im gewünschten Repo `/repo-logic-review` eingeben oder einfach schreiben, z. B. „check mal das Repo auf Logic Bugs“.

Ergebnis: `.claude/logic-review/<zeitstempel>/REPORT.md`
