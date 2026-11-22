Obsidian-Agent SDM ist ein Open-Source-Projekt. Der Quellcode kann von allen mit Vorschlägen ergänzt werden: als Issue mit einer Idee, als Übersetzung oder direkt als Pull Request mit Code. Fehlermeldungen, Ideen, Übersetzungen und Pull Requests sind willkommen.

## Wie du helfen kannst

| Beitrag | Wo |
|---|---|
| Fehler melden | [Issues](https://github.com/LUM-BitHawk/obsidian-SDM-Sales/issues): Betriebssystem, Python-Version, Schritte, erwartetes und tatsächliches Verhalten, Auszug aus dem Protokoll |
| Idee vorschlagen | Issue mit Anwendungsfall: Wer braucht was und warum? |
| Übersetzung verbessern | `i18n/<sprache>.json`, Anleitungen in `docs/` |
| Code beitragen | Fork → Branch → Pull Request |
| Doku verbessern | dieses Wiki oder die Anleitungen |

## Entwicklungsumgebung

```bash
git clone https://github.com/LUM-BitHawk/obsidian-SDM-Sales.git
cd obsidian-SDM-Sales
unzip obsidian-agent-2.0.0-quellcode.zip
cd obsidian-agent-2.0.0/obsidian-agent
python3 -m venv .venv && . .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python agent.py sprache de
python app.py
```

Für die Entwicklung empfiehlt sich ein eigener **Test-Vault** mit fiktiven Daten. Den Pfad setzt du unter *Einstellungen*. Arbeite nie mit echten Kundendaten in Issues oder Screenshots.

## Projektstruktur

Siehe [Architektur und Funktionsweise](Architektur-und-Funktionsweise#projektstruktur). Kurzfassung:

- **Fachlogik** gehört nach `agent.py`, nicht in die Routen.
- **Routen** in `app.py` bereiten Daten auf und rendern Templates.
- **Darstellung** in `templates/` mit den Makros aus `_macros.html` und den Klassen aus `static/style.css`.

## Konventionen

- **Python 3.9-kompatibel**, nur Standardbibliothek plus Flask. Neue Abhängigkeiten nur mit guter Begründung.
- **Bezeichner auf Deutsch** (wie im bestehenden Code), z. B. `kunde_anlegen`, `lc_phase`.
- **Markdown bleibt die Wahrheit:** Nichts darf nur in der Datenbank existieren. Jede Änderung wird als Notiz geschrieben.
- **Nichts zerstören:** Keine Notizen löschen oder umbenannte Ordner erzwingen. Bestehende Eigenschaften nur gezielt ändern (`set_frontmatter`).
- **Eigenschaftsnamen und Codes** im Frontmatter sind sprachneutral und werden nicht übersetzt.
- **Oberflächentexte** immer über `_('Deutscher Text')`, nie fest im Template.
- **Design:** neue Farben nur als Token-Paar (`--xyz-bg` / `--xyz-ink`) in `style.css`; Farbe nie als einziger Informationsträger.

## Übersetzungen

Deutsch ist die Mastersprache, der deutsche Text ist der Schlüssel.

1. Neuen Text im Code oder Template mit `_('…')` einbauen.
2. In **allen** Dateien `i18n/en.json`, `fr.json`, `it.json`, `es.json`, `ro.json` einen Eintrag ergänzen. Platzhalter wie `{n}` oder `{pfad}` müssen in der Übersetzung identisch vorkommen.
3. Seiten in jeder Sprache prüfen (Sprachwahl unten links in der Navigation).

**Neue Sprache hinzufügen:**

| Datei | Was ergänzen |
|---|---|
| `i18n/<code>.json` | alle Schlüssel |
| `i18n.py` | `SPRACHEN`, `DATUM_FORMAT`, `TAUSENDER`, `HTML_LANG` |
| `agent.py` | Spalte in `ORDNER_STANDARD` |
| `vorlagen.py` | `DATEINAME`, `PRAEFIX`, `SPRACH_INDEX` |
| `installieren.ps1`, `deinstallieren.ps1`, `mac/*.command` | Meldungstexte |
| `installer/texte.py`, `windows.nsi` | Setup-Texte und `MUI_LANGUAGE` |
| `docs/` | Anleitung in der neuen Sprache |

## Prüfen vor dem Pull Request

Eine automatisierte Testsuite gibt es noch nicht; Beiträge dafür sind besonders willkommen. Bis dahin bitte von Hand prüfen:

- [ ] `python agent.py sync` läuft mit dem Test-Vault ohne Fehler.
- [ ] Alle Seiten laden: Heute, Kunden, Steckbrief (alle Register), Lifecycle, Pipeline, Meetings, Aufgaben, Suche, Einstellungen.
- [ ] Anlegen von Kunde, Asset, Opportunity (auch aus einem Asset), Meeting, Kontakt, Eskalation und Aufgabe funktioniert; die Notizen sehen in Obsidian korrekt aus.
- [ ] Abhaken und Wieder-Öffnen einer Aufgabe ändert genau eine Zeile.
- [ ] Alle sechs Sprachen zeigen keine fehlenden Übersetzungen.
- [ ] Hell- und Dunkelmodus sind lesbar.
- [ ] Shell-Skripte: `bash -n mac/*.command start.sh`.

## Installer bauen

Beide Installer lassen sich unter Linux bauen.

```bash
# Windows-Setup (NSIS 3)
sudo apt install nsis
cd installer
python3 texte.py                 # erzeugt texte.nsh aus den Übersetzungen
makensis windows.nsi             # erwartet das Programm unter ../stage/obsidian-agent

# macOS-Paket (xar, ohne Apple-Werkzeuge)
python3 build_pkg.py             # erzeugt ../ObsidianAgent-SDM.pkg
```

Die Installer sind **nicht signiert**. Für eine signierte Veröffentlichung wird ein Code-Signing-Zertifikat (Windows: `signtool`/`osslsigncode`) bzw. ein Apple-Developer-Zertifikat (`productsign`, Notarisierung) benötigt.

## Pull Requests

1. Fork anlegen und einen Branch mit sprechendem Namen erstellen (`fix/aufgabe-abhaken`, `feature/export-csv`).
2. Kleine, fokussierte Änderungen; eine Sache pro Pull Request.
3. Beschreibung: Was ändert sich, warum, wie getestet? Bei Oberflächenänderungen ein Screenshot mit fiktiven Daten.
4. Neue Texte in allen sechs Sprachen, Wiki oder Anleitung bei Bedarf anpassen.

## Versionierung

Semantische Versionierung `MAJOR.MINOR.PATCH`. Die Version steht in `installer/windows.nsi` (`VERSION`), `installer/build_pkg.py` (`VERSION`) und im Namen des Quellcode-Archivs.

## Lizenz

Obsidian-Agent SDM steht unter der **[MIT-Lizenz](https://github.com/LUM-BitHawk/obsidian-SDM-Sales/blob/main/LICENSE)** (© 2026 LUM-BitHawk). Du darfst den Code frei nutzen, ändern und weitergeben, auch kommerziell, solange der Lizenzhinweis erhalten bleibt. Vorschläge zur Ergänzung des Quellcodes sind ausdrücklich erwünscht. Mit einem Beitrag erklärst du dich einverstanden, dass er unter der MIT-Lizenz veröffentlicht wird.
