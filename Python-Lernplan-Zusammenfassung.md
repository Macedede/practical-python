# Python lernen mit Claude Code – Plan (überarbeitet)

## Ziel
- Python nebenberuflich lernen, wenig Zeit (~3 Std./Woche: 2× 45 Min + 1× 90 Min)
- Python als **allgemeines, branchenübergreifendes Werkzeug** für Alltag und eigene Projekte — bewusst nicht auf eine Branche verengt
- Nebeneffekt: 2–3 saubere GitHub-Repos (Tests + README + CI)
- Hintergrund: C/CAPL, Head of Testing (Automotive) — Programmier-Grundlagen sind da, es geht um Python-Idiome und den Unterschied zu C

## Grundprinzip: immer nur EINE Sache gleichzeitig
Seriell, nicht parallel. Erst der Kurs, danach je ein Mini-Projekt nach dem anderen. Kein Mischbetrieb — das hält bei wenig Zeit den Fokus.

## Phase 1 – Grundlagen mit practical-python
- Kurs: **dabeaz-course/practical-python** (David Beazley) — baut über die Kapitel *ein* zusammenhängendes Programm auf, ist dadurch nicht abstrakt
- Repo forken, klonen, in VS Code öffnen
- Claude Code als Tutor im Learning-Modus (`/output-style learning`), kein Plugin
- **Tutor-Regel (für erfahrene Entwickler angepasst):** erst selbst versuchen → Hinweise beim Feststecken → danach die idiomatische Python-Lösung zeigen und das *Warum* erklären (Unterschied zu C)
- **Weiter zu Phase 2, sobald der Stoff sitzt** (Listen/Dicts, Comprehensions, Funktionen, Module, Dateiverarbeitung — grob Kap. 1–6), nicht nach festem Kalender

## Phase 2 – Eigene Mini-Projekte (eins nach dem anderen)
- Je 2–4 Wochen, frei nach Lust, **breit über Domänen gestreut** — die Vielfalt ist die Botschaft („Python als universelles Werkzeug"):
  - Laufdaten auswerten (Garmin-Export, pandas, matplotlib)
  - Balkonkraftwerk-Ertrag/Speicher auswerten
  - Astro-Helfer (Sichtbarkeit berechnen, Fotos sortieren/stapeln)
  - Arduino/CAN: serielle Daten einlesen, CAN mit python-can simulieren
  - Eigene KI-Tools mit der Claude-API
  - Alltagsautomatisierung (Dateien sortieren, Reports)
- Kein Lern-Plugin nötig — du kannst dann einfach bauen. Tooling bleibt schlank.

## Werkzeuge & Qualität
**Ab Tag eins (auch im Kurs-Repo):**
- Umgebung: **venv** pro Projekt
- **ruff** (Linting/Format) und **pytest** (Tests) laufen immer mit

**Ab Phase 2 – nur in den eigenen Projekt-Repos, nicht im Kurs-Repo:**
- **GitHub Actions / CI** — Tests laufen automatisch bei jedem Push
- **README** pro Repo
- Qualitäts-Hygiene, die in jeder Branche wertvoll ist

## Arbeitsregeln
- Jede Session endet mit einem Commit + kurzem Eintrag in `progress.md`
- Sessionstart: „Wo war ich, was ist der nächste kleine Schritt?"
- Fällt eine Woche aus: nicht nachholen, einfach weitermachen
- Interessante Nebenthemen nicht sofort verfolgen, sondern in `topics.md` sammeln — eins nach dem anderen

## CLAUDE.md (als Datei im Repo-Root angelegt)
```markdown
# Lernkontext
Ich lerne Python und komme aus C/CAPL (Embedded/Automotive-Testing).
Programmier-Grundlagen sind vorhanden. Wenig Zeit: Sessions 45–90 Min.
Immer nur ein Projekt gleichzeitig.

# Regeln
- Erst Hinweise, Schritt für Schritt. Erst wenn ich es selbst versucht habe,
  die idiomatische Python-Lösung zeigen und das Warum erklären.
- Unterschiede zu C kurz erklären, Grundlagen der Programmierung überspringen.
- venv, ruff und pytest gehören zu jedem Projekt.
- Am Ende jeder Session: Commit vorschlagen und progress.md aktualisieren.
- Zu Sessionbeginn progress.md lesen und den nächsten kleinen Schritt nennen.

# Kursstruktur (practical-python)
- Kapitel liegen in Notes/, mein Code kommt nach Work/
- Solutions/ erst nach meinem eigenen Versuch heranziehen
```

## Weitere geprüfte Optionen (nur bei Bedarf)
- **dabeaz-course/python-mastery** – Folgekurs nach practical-python, anspruchsvoller; passt gut zu einem erfahrenen Entwickler
- **exercism/python** – kleine Übungen für 20-Min-Sessions
- bernhardpg/claude-tutor, yarikleto/claude-teacher-plugin, egouilliard-leyton/python-tutor-skill – Tutor-Templates/Skills
- rafagomes/learning-workflow – Lern-Plugin; bewusst **nicht** Teil des Plans (Overhead), nur als Option notiert
- Hinweis: Community-Plugins vor Installation kurz prüfen (Hooks/Skills)

## Nächster Schritt in Claude Code
1. practical-python forken und klonen (ggf. schon erledigt, falls dieses Repo der Fork ist)
2. CLAUDE.md ist angelegt → noch eine leere `progress.md` anlegen
3. `venv` anlegen, `ruff` + `pytest` installieren
4. `/output-style learning` aktivieren
5. Mit Kapitel 1 starten
