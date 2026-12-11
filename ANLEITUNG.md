# Anleitung: So läuft eine Lern-Session

Rhythmus: 2× 45 Min unter der Woche, 1× 90 Min am Wochenende.
Immer nur eine Sache gleichzeitig. Fällt eine Woche aus: nicht nachholen, einfach weitermachen.

---

## 1. Starten (ca. 3 Min)

1. VS Code mit dem Repo `practical-python` öffnen.
2. Terminal öffnen: **Strg+Ö** (oder Menü *Terminal → Neues Terminal*).
3. Prüfen, dass vorne **„(.venv)“** steht. Falls nicht:
   ```
   .venv\Scripts\activate
   ```
4. In den Arbeitsordner wechseln (die Datenpfade im Kurs, z. B. `Data/portfolio.csv`, gehen von dort aus):
   ```
   cd Work
   ```
5. Claude Code starten und prüfen, dass der Learning-Modus aktiv ist. Falls nicht: `/output-style learning`
6. Einstieg:
   > Lies progress.md: Wo war ich, was ist der nächste kleine Schritt?

## 2. Lernen (ca. 35 Min, am Wochenende länger)

1. Den nächsten Abschnitt in `Notes/` lesen.
2. Code in `Work/` schreiben und ausführen, z. B. `python pcost.py`.
3. Übungen **erst selbst versuchen**.
4. Feststecken? → Hinweis holen, keine Lösung.
5. Nach dem eigenen Versuch → idiomatische Python-Lösung zeigen lassen, mit Erklärung des Unterschieds zu C.
6. `Solutions/` erst nach dem eigenen Versuch anschauen.
7. Code prüfen: `ruff check .` (Stil und typische Fehler).
   `pytest` kommt dazu, sobald es Tests gibt (spätestens Kapitel 8).
8. Interessantes Nebenthema? → eine Zeile in `topics.md`, dann weitermachen.

## 3. Abschließen (ca. 5 Min)

1. Claude Code:
   > Aktualisiere progress.md, committe und pushe.
2. `/clear` eingeben (oder Claude Code schließen), damit die nächste Session frisch startet.

---

## Spickzettel: Sätze für Claude Code

| Wann | Was du sagst |
|---|---|
| Start | „Lies progress.md: Wo war ich, was ist der nächste kleine Schritt?“ |
| Feststecken | „Gib mir nur einen Hinweis, keine Lösung.“ |
| Nach dem Versuch | „Prüf meinen Code in Work/pcost.py.“ |
| Python-Stil lernen | „Zeig mir die idiomatische Python-Lösung und erklär den Unterschied zu C.“ |
| Ende | „Aktualisiere progress.md, committe und pushe.“ |

## Wann geht es weiter zu Phase 2?

Sobald Listen/Dicts, Comprehensions, Funktionen, Module und Dateiverarbeitung sitzen
(grob Kapitel 1–6). Dann: eigene Mini-Projekte, eins nach dem anderen, Ideen aus `topics.md`.
