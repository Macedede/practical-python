# Themen-Landkarte

Nachschlagewerk zur Orientierung: Was gibt es rund um Python, und wofür ist es gut?
Keine To-do-Liste. Was konkret dran ist, steht priorisiert in [topics.md](topics.md).
Themen, die practical-python selbst behandelt, fehlen hier bewusst. Reißt der Kurs ein Thema nur an, steht das in Klammern dabei.

## Sprache: was der Kurs nicht zeigt
- **mypy** — prüft Type Hints vor dem Start, ähnlich wie der C-Compiler Typfehler findet (Kurs: Type Hints nur kurz, „rein informativ")
- **Dataclasses** — Datencontainer ohne Boilerplate, das Gegenstück zum C-`struct`
- **`enum`** — benannte Konstanten wie in C, aber mit eigenem Typ
- **`match`/`case`** — Pattern Matching ab Python 3.10; mehr als ein C-`switch`, zerlegt auch Datenstrukturen
- **Eigene Context Manager** (`contextlib`, `__enter__`/`__exit__`) — Ressourcen garantiert freigeben, auch bei Fehlern

## Standardbibliothek
- **pathlib** — Pfade und Dateien als Objekte statt zusammengebauter Strings
- **json** — Daten austauschen, Konfiguration speichern
- **datetime & zoneinfo** — Zeitstempel und Zeitzonen, wichtig für Messreihen
- **argparse** — eigene Kommandozeilen-Tools mit Optionen und Hilfetext
- **functools** (`lru_cache`, `partial`) — Ergebnisse cachen, Funktionen vorbelegen
- **`re` vertieft** — Logs und Textformate zerlegen (Kurs: ein Kurzbeispiel)

## Testing & Codequalität
- **pytest vertieft** (Fixtures, `parametrize`, Marker, `conftest.py`) — Tests ohne Wiederholung, sauber strukturiert (Kurs: nur der Einstieg)
- **Coverage** (coverage.py, pytest-cov) — zeigt, welcher Code nie getestet wird
- **Mocking** (`unittest.mock`, pytest-mock) — Abhängigkeiten wie Hardware oder Netz im Test ersetzen
- **Hypothesis** — Property-based Testing: Tests erzeugen ihre Eingaben selbst und finden Randfälle
- **ruff** — Linter und Formatierer in einem, sehr schnell
- **pre-commit** — Prüfungen laufen automatisch vor jedem Commit
- **GitHub Actions** — Tests laufen bei jedem Push automatisch
- **tox / nox** — gegen mehrere Python-Versionen testen

## Daten & Visualisierung
- **pandas** — Tabellen laden, filtern, gruppieren, auswerten
- **matplotlib / plotly** — Diagramme, statisch oder interaktiv
- **numpy** — schnelle Zahlen-Arrays, Grundlage von pandas und vielen Datentools
- **Jupyter Notebooks** — Daten interaktiv erkunden, Code und Ergebnis nebeneinander
- **requests** — REST-APIs und Webdaten abrufen
- **sqlite3** — Datenbank ohne Server, schon in der Standardbibliothek

## KI / LLM
- **Claude API** (anthropic SDK) — eigene KI-Tools bauen
- **Prompting & strukturierte Ausgaben** — LLM-Antworten zuverlässig weiterverarbeiten
- **Embeddings / RAG** — eigene Dokumente durchsuchbar machen (größeres Thema)

## Nebenläufigkeit & Performance
- **GIL** — warum Python-Threads anders ticken als C-Threads; seit 3.13 gibt es optional einen Build ohne GIL
- **threading vs. multiprocessing vs. asyncio** — wann man was nimmt
- **asyncio** — viele gleichzeitige I/O-Vorgänge (Netzwerk, Geräte) ohne Threads
- **Profiling** (`cProfile`) — messen, wo die Zeit hingeht, bevor man optimiert

## Alltag & Hardware
- **Dateien automatisieren** (`shutil`, `glob`, `pathlib`) — sortieren, umbenennen, aufräumen
- **pyserial** — serielle Schnittstelle, z. B. Arduino
- **python-can** — CAN-Botschaften lesen, senden, simulieren
- **openpyxl** — Excel-Dateien lesen und schreiben
- **Umgebungsvariablen & `.env`** — Secrets und Einstellungen aus dem Code heraushalten

## Web & Deployment
- **FastAPI** — kleine eigene REST-Schnittstelle bauen
- **Docker** — Projekte samt Umgebung verpacken, laufen überall gleich

## Umgebung & Packaging
- **pyproject.toml** — moderner Standard für Projekt-Metadaten und Abhängigkeiten (Kurs: noch `setup.py`)
- **uv** — sehr schneller Ersatz für pip und venv, verwaltet auch Python-Versionen
