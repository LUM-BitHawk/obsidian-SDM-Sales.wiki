Diese Seite erklärt, wie die Komponenten zusammenspielen, wie Daten fliessen und welche Schnittstellen es gibt.

- [Überblick](#überblick)
- [Komponenten](#komponenten)
- [Projektstruktur](#projektstruktur)
- [Datenfluss: Sync](#datenfluss-sync)
- [Datenfluss: Aktion in der Oberfläche](#datenfluss-aktion-in-der-oberfläche)
- [Datenmodell](#datenmodell)
- [Datenbank-Index](#datenbank-index)
- [Lifecycle-Algorithmus](#lifecycle-algorithmus)
- [Aufgaben: Lesen und Abhaken](#aufgaben-lesen-und-abhaken)
- [Schnittstellen](#schnittstellen)
- [Mehrsprachigkeit](#mehrsprachigkeit)
- [Betrieb: Zeitplan und Installer](#betrieb-zeitplan-und-installer)
- [Sicherheit](#sicherheit)
- [Erweitern](#erweitern)

---

## Überblick

```mermaid
flowchart LR
    subgraph PC["Lokaler Computer"]
        O["Obsidian"] <-->|"liest/schreibt"| V[("Vault<br/>Markdown-Notizen")]
        A["agent.py<br/>Kernlogik"] <-->|"liest/schreibt"| V
        A <-->|"Index"| DB[("planer.db<br/>SQLite")]
        W["app.py<br/>Flask-Webserver<br/>127.0.0.1:5055"] --> A
        B["Browser"] <-->|"HTTP"| W
        S["Zeitplan<br/>Aufgabenplanung / launchd / cron"] -->|"agent.py sync --geplant"| A
    end
```

**Kernidee:** Der Vault ist die einzige Wahrheit. `planer.db` ist ein Wegwerf-Index, der bei jedem Sync komplett neu aufgebaut wird. Änderungen aus der Oberfläche werden sofort als Markdown in den Vault geschrieben und danach nur für diese eine Datei neu indexiert.

## Komponenten

| Datei | Aufgabe |
|---|---|
| `agent.py` | Kernlogik: Konfiguration, Frontmatter-Parser, Index, Sync, Lifecycle-Berechnung, Anlegen und Ändern von Notizen, CLI |
| `app.py` | Flask-Webserver: Routen, Formular-Verarbeitung, Template-Filter (Datum, Zahl), Hintergrund-Zeitplaner |
| `i18n.py` | Übersetzung (deutscher Text = Schlüssel), Datums- und Zahlenformat je Sprache |
| `i18n/*.json` | Übersetzungen für en, fr, it, es, ro |
| `vorlagen.py` | Obsidian-Vorlagen je Typ und Sprache, Dateinamen und Präfixe |
| `templates/*.html` | Jinja2-Seiten: `base`, `heute`, `kunden`, `kunde`, `lifecycle`, `pipeline`, `meetings`, `aufgaben`, `suche`, `einstellungen`, `_macros` |
| `static/style.css` | Design-System: Tokens (Farben, Radien), Komponenten (Phase-Pill, SLA-Badge, Lifecycle-Leiste, Kanban), Dark Mode |
| `hintergrund.pyw` | Start ohne Konsole unter Windows (Autostart), Protokoll nach `%LOCALAPPDATA%\obsidian-agent\gui.log` |
| `installieren.ps1/.bat`, `deinstallieren.ps1/.bat`, `start.bat` | Einrichtung, Deinstallation und Start unter Windows |
| `mac/*.command`, `start.sh` | Einrichtung, Start und Deinstallation unter macOS bzw. Linux |
| `installer/windows.nsi`, `texte.py` | NSIS-Setup-Assistent (6 Sprachen) |
| `installer/build_pkg.py` | baut das macOS-Paket (xar-Format) ohne Apple-Werkzeuge |

Einzige externe Abhängigkeit ist **Flask** (bringt Jinja2 und Werkzeug mit). Alles andere ist Python-Standardbibliothek.

## Projektstruktur

```text
obsidian-agent/
├── agent.py            Kernlogik + CLI
├── app.py              Weboberfläche (Flask)
├── i18n.py             Übersetzung
├── i18n/               en.json fr.json it.json es.json ro.json
├── vorlagen.py         Obsidian-Vorlagen
├── templates/          Jinja2-Seiten
├── static/             style.css, Symbol
├── docs/               Anleitungen (md + html)
├── mac/                macOS-Skripte
├── installieren.ps1    Windows-Einrichtung (auch still, für das Setup)
├── deinstallieren.ps1
├── hintergrund.pyw
├── start.bat / start.sh
├── requirements.txt    flask>=3.0
├── config.json         entsteht beim ersten Start
└── planer.db           entsteht beim ersten Sync
```

## Datenfluss: Sync

Ein Sync läuft manuell («Jetzt aktualisieren»), geplant (täglich) oder per CLI.

```mermaid
sequenceDiagram
    participant T as Auslöser
    participant A as agent.py
    participant V as Vault
    participant D as planer.db
    T->>A: sync()
    A->>V: Ordner und Vorlagen anlegen, falls sie fehlen
    A->>D: Tabellen notizen und aufgaben leeren
    loop jede .md-Datei (ohne .obsidian, .trash, .git, Vorlagenordner)
        A->>V: Datei lesen
        A->>A: Frontmatter parsen, typ und kunde bestimmen
        A->>D: Zeile in notizen (Metadaten als JSON)
        A->>D: Checkbox-Zeilen in aufgaben
    end
    A->>D: Kundenverweise auf Dateinamen auflösen
    A->>V: 00_Cockpit/Heute.md schreiben
    A->>D: Eintrag in sync_log
```

Der Sync ist mit einem Lock geschützt, damit geplanter und manueller Lauf nicht gleichzeitig schreiben. Eine defekte Datei wird protokolliert und übersprungen.

## Datenfluss: Aktion in der Oberfläche

Beispiel: Opportunity aus einem Asset anlegen.

```mermaid
sequenceDiagram
    participant B as Browser
    participant W as app.py
    participant A as agent.py
    participant V as Vault
    participant D as planer.db
    B->>W: POST /pipeline/neu (titel, kunde, phase, volumen, asset)
    W->>A: opportunity_anlegen()
    A->>V: Vorlage lesen, Platzhalter füllen
    A->>V: 05_Sales_Chancen/Opp_<Titel>.md schreiben
    A->>V: verknuepfte_opportunity im Asset ergänzen
    A->>D: beide Dateien neu indexieren
    W-->>B: Weiterleitung + Meldung «Angelegt: …»
```

Alle schreibenden Aktionen folgen diesem Muster (Post/Redirect/Get). Es gibt keine Daten, die nur in der Datenbank existieren.

## Datenmodell

```mermaid
erDiagram
    KUNDE ||--o{ KONTAKT : "kunde"
    KUNDE ||--o{ ASSET : "kunde"
    KUNDE ||--o{ OPPORTUNITY : "kunde"
    KUNDE ||--o{ MEETING : "kunde"
    KUNDE ||--o{ ESKALATION : "kunde"
    ASSET |o--o| OPPORTUNITY : "verknuepfte_opportunity / verknuepftes_asset"
    KUNDE ||--o{ AUFGABE : "in Notizen des Kunden"
```

| Typ (`typ:`) | Zweck | Erkennung |
|---|---|---|
| `kunde` | Kundensteckbrief | `typ: kunde` (oder `customer`) |
| `kontakt` | Ansprechpartner | `typ: kontakt` (oder `contact`) |
| `asset` | Hardware, Software, Lizenz, Vertrag, Zertifikat | `typ: asset`, `typ: lcm` oder Dateiname `LCM_*` |
| `opportunity` | Verkaufschance | `typ: opportunity` (oder `opp`) |
| `meeting` | Protokoll | `typ: meeting` (oder `jourfixe`) |
| `eskalation` | Incident/Eskalation | `typ: eskalation` (oder `incident`, `stoerung`) |
| Aufgabe | Checkbox-Zeile | `- [ ] …` in jeder Notiz außer Vorlagen |

**Kundenzuordnung:** Der Agent liest `kunde` (alternativ `customer` oder `projekt`), entfernt `[[…]]`, Pfad und Alias und vergleicht mit Dateiname, Titel und `name` aller Kundennotizen. Gespeichert wird immer der Dateiname der Kundennotiz (z. B. `Kunde_Muster_AG`) als stabiler Schlüssel.

**Werte-Normalisierung:** Freie Eingaben werden über eine Alias-Tabelle auf Codes abgebildet (`Grün` → `gruen`, `Won` → `gewonnen`, `Lifecycle-Management` → `lifecycle`). Gespeichert werden neue Notizen immer mit Codes.

**Frontmatter-Parser:** bewusst schlank (ohne YAML-Bibliothek): flache Schlüssel, Inline-Listen `[a, b]` und Blocklisten werden als Komma-Text gelesen, Anführungszeichen und Inline-Kommentare (`# …`) werden entfernt.

## Datenbank-Index

```sql
CREATE TABLE notizen (                -- eine Zeile pro Markdown-Datei
    pfad TEXT PRIMARY KEY,            -- relativ zum Vault
    titel TEXT, typ TEXT, kunde TEXT, -- kunde = Dateiname der Kundennotiz
    geaendert TEXT, inhalt TEXT,      -- Text ohne Frontmatter (für die Suche)
    meta TEXT                         -- komplettes Frontmatter als JSON
);
CREATE TABLE aufgaben (               -- eine Zeile pro Checkbox
    pfad TEXT, zeile INTEGER,         -- Datei und Zeilennummer
    text TEXT, roh TEXT,              -- bereinigter Text / Originalzeile
    faellig TEXT, erledigt INTEGER, kunde TEXT,
    PRIMARY KEY (pfad, zeile)
);
CREATE TABLE sync_log (               -- Protokoll der Läufe
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    zeitpunkt TEXT, art TEXT, dateien INTEGER, aufgaben_offen INTEGER,
    aufgaben_faellig INTEGER, assets INTEGER, dauer_ms INTEGER, fehler TEXT
);
```

Fachliche Werte (Phase, gewichtetes Volumen, Kennzahlen) werden **nicht gespeichert**, sondern bei jedem Seitenaufruf aus `meta` berechnet. So ist der Index nie veraltet.

## Lifecycle-Algorithmus

Funktion `lc_phase(asset, heute)` in `agent.py`:

```text
wenn betriebsstatus = ausser_betrieb            → inaktiv
hart       = [end_of_support, end_of_life]       (vorhandene)
vertrag    = vertragsende (oder eol_vertragsende)
ende       = frühestes aus hart + vertrag
termin     = frühestes aus hart + (vertrag − kuendigungsfrist_monate)
tage       = termin − heute

wenn ende < heute                → abgelaufen (mit esu_bis in der Zukunft: «ESU bis …»)
sonst wenn tage < 0              → abgelaufen, Frist verpasst
sonst wenn tage < 91             → umsetzung
sonst wenn tage < 183            → angebot
sonst wenn tage < 366            → strategie
sonst                            → ok
wenn kritikalitaet = hoch: strategie → angebot, angebot → umsetzung
```

Die Kündigungsfrist wirkt nur auf das **Vertragsende**, nicht auf Hersteller-Daten. Kalendermonate werden korrekt abgezogen (31.05. − 3 Monate = 28./29.02.).

Weitere Berechnungen:
- **Wahrscheinlichkeit** einer Opportunity: Eigenschaft `wahrscheinlichkeit`, sonst aus der Phase (20/50/75/100/0 %).
- **Gewichtetes Volumen** = Volumen × Wahrscheinlichkeit.
- **Abschluss überfällig** = `abschluss_geplant` liegt in der Vergangenheit und die Phase ist offen.

## Aufgaben: Lesen und Abhaken

- **Erkennung:** Regex `^\s*[-*+] \[( |x|X)\] (.*)$`. Fälligkeit aus `📅 JJJJ-MM-TT`; Tasks-Emojis (⏫ 🔼 🔽 ✅ ➕ …) werden für die Anzeige entfernt.
- **Abhaken:** Die Oberfläche sendet Datei, Zeilennummer **und den Originaltext** der Zeile. Der Agent ändert die Zeile nur, wenn sie unverändert ist (optimistische Sperre). Wurde die Notiz in Obsidian bearbeitet, erscheint ein Hinweis statt einer falschen Änderung.
- **Neue Aufgabe:** wird an den Abschnitt `## ✅ …` der Zielnotiz angehängt; fehlt er, wird er angelegt.

## Schnittstellen

### Dateischnittstelle (primär)

Die wichtigste Schnittstelle ist der **Vault selbst**: Jedes Werkzeug, das Markdown mit Frontmatter schreibt (Obsidian, Skripte, Git, andere Programme), kann Daten liefern. Das Format ist unter [Nutzung und Beispiele](Nutzung-und-Beispiele#notizen-direkt-in-obsidian-schreiben) beschrieben.

### HTTP-Endpunkte

Die Oberfläche ist serverseitig gerendert (HTML-Formulare, kein JavaScript-Framework). Es gibt **keine JSON-REST-API**; die Endpunkte sind für den Browser gedacht. Alle POST-Endpunkte antworten mit einer Weiterleitung.

| Methode | Pfad | Zweck | Parameter |
|---|---|---|---|
| GET | `/` | Heute | – |
| POST | `/sync` | Sync auslösen | – |
| GET | `/kunden` | Kundenübersicht | `q`, `sla`, `status` |
| POST | `/kunden/neu` | Kunde anlegen | `name`, `branche`, `sla_level`, `status`, `vertragsende`, `kuendigungsfrist_monate`, `jahresumsatz`, `sdm_lead`, `account_manager` |
| GET | `/kunde/<key>` | Kunden-Steckbrief | `tab` = assets, opps, meetings, kontakte, aufgaben |
| POST | `/kunde/<key>/kontakt` | Kontakt anlegen | `name`, `funktion`, `rolle`, `email`, `telefon`, `stimmung`, `loeschen_nach` |
| POST | `/kunde/<key>/eskalation` | Eskalation erfassen | `titel`, `prioritaet`, `beschreibung` |
| GET | `/lifecycle` | Assets | `kategorie`, `phase`, `kunde` |
| POST | `/lifecycle/neu` | Asset anlegen | `titel`, `kunde`, `kategorie`, `hersteller`, `produkt_version`, `anzahl_units`, `end_of_support`, `end_of_life`, `vertragsende`, `kuendigungsfrist_monate`, `esu_bis`, `kritikalitaet`, `betriebsstatus` |
| GET | `/pipeline` | Kanban | `kunde`, `quelle`, `asset` (Vorbelegung) |
| POST | `/pipeline/neu` | Opportunity anlegen | `titel`, `kunde`, `phase`, `volumen`, `wahrscheinlichkeit`, `abschluss_geplant`, `quelle`, `asset` |
| POST | `/pipeline/phase` | Phase ändern | `pfad`, `phase` |
| GET | `/meetings` | Meetings | `kunde` |
| POST | `/meetings/neu` | Protokoll anlegen | `kunde`, `art`, `datum`, `titel`, `teilnehmer` |
| GET | `/aufgaben` | Aufgaben | `kunde` |
| POST | `/aufgaben/neu` | Aufgabe anlegen | `text`, `faellig`, `kunde` oder `ziel` (Pfad) |
| POST | `/aufgaben/umschalten` | abhaken/öffnen | `pfad`, `zeile`, `roh` |
| GET | `/suche` | Volltextsuche | `q` |
| GET/POST | `/einstellungen` | Einstellungen | Konfigurationsschlüssel, `sprache`, `vorlagen_neu` |
| POST | `/sprache` | Sprache wechseln | `sprache` |

Beispiel (lokal, z. B. aus einem Skript):

```bash
curl -s -X POST http://127.0.0.1:5055/aufgaben/neu \
     --data-urlencode "text=Patch-Report versenden" \
     --data-urlencode "faellig=2026-11-30" \
     --data-urlencode "kunde=Kunde_Muster_AG" -o /dev/null -w "%{http_code}\n"   # 302
```

### Python-Schnittstelle

`agent.Agent` ist als Bibliothek nutzbar: `sync()`, `kunden()`, `kunde(key)`, `assets()`, `opportunities()`, `meetings()`, `kontakte()`, `aufgaben()`, `suche(q)` zum Lesen sowie `kunde_anlegen()`, `asset_anlegen()`, `opportunity_anlegen()`, `opportunity_phase()`, `meeting_anlegen()`, `kontakt_anlegen()`, `eskalation_anlegen()`, `aufgabe_anlegen()`, `aufgabe_umschalten()` zum Schreiben. Beispiele: [Nutzung und Beispiele](Nutzung-und-Beispiele#python-beispiele).

### CLI

`python agent.py sync [--geplant] | heute | sprache <code>`

## Mehrsprachigkeit

```mermaid
flowchart LR
    T["Template / Code<br/>_('Kunden')"] --> I["i18n.t(sprache, text)"]
    I -->|de| D["Kunden"]
    I -->|en| E["i18n/en.json → Customers"]
    I -->|fr| F["i18n/fr.json → Clients"]
```

- **Deutsch ist Master:** Der deutsche Text ist der Schlüssel. Fehlt eine Übersetzung, erscheint der deutsche Text.
- Übersetzt werden Oberfläche, Fachbegriffe (Phasen, Kategorien …), Vorlagen, Cockpit-Notiz, Ordner- und Dateinamen sowie die Meldungen der Installations-Skripte.
- **Nicht übersetzt** werden Eigenschaftsnamen und Codes im Frontmatter. Dadurch können Teams mit verschiedenen Sprachen denselben Vault nutzen.
- Datum und Zahlen: `de` 21.11.2026 / 12'500, `en` 21/11/2026 / 12,500, `fr` 21/11/2026 / 12 500, `it`/`es` 21/11/2026 / 12.500, `ro` 21.11.2026 / 12.500.

## Betrieb: Zeitplan und Installer

| | Windows | macOS | Linux |
|---|---|---|---|
| Installer | NSIS-Setup (`windows.nsi`), Benutzerkontext, ohne Adminrechte | Product-Archive `.pkg`, entpackt nach `~/Applications` und startet die Einrichtung im Terminal | ZIP + `start.sh` |
| Einrichtung | `installieren.ps1 -Sprache xx -Still -Vault <Pfad> [-OhneAutostart]` | `installieren_mac.command [xx]` | manuell |
| Autostart | Aufgabenplanung beim Anmelden, Fallback: Autostart-Verknüpfung | LaunchAgent mit `RunAtLoad` | – |
| Täglicher Sync | Aufgabenplanung täglich, `StartWhenAvailable` | LaunchAgent `StartCalendarInterval` | Cron |
| Exit-Codes Einrichtung | 0 OK, 1 Fehler, 2 kein Python, 3 Flask-Installation fehlgeschlagen | – | – |

## Sicherheit

- Der Webserver bindet **nur an `127.0.0.1`** und ist von anderen Rechnern nicht erreichbar. Es gibt keine Anmeldung, weil nur der lokale Benutzer Zugriff hat. Den Port nicht per Weiterleitung freigeben.
- Dateipfade aus Formularen werden gegen den Vault geprüft (`abs_in_vault`); Zugriffe ausserhalb des Vaults werden abgewiesen.
- Der Agent löscht oder benennt keine Notizen um. Einzige Ausnahme: die automatisch erzeugte `Heute.md` einer zuvor eingestellten Sprache.
- Es werden keine Daten ins Internet übertragen. Netzwerkzugriff gibt es nur bei der Einrichtung (`pip install flask`).

## Erweitern

**Neue Sprache:** `i18n/<code>.json` mit allen deutschen Schlüsseln anlegen, Code in `i18n.SPRACHEN`, `DATUM_FORMAT`, `TAUSENDER`, `HTML_LANG`, in `agent.ORDNER_STANDARD` sowie in `vorlagen.DATEINAME`/`PRAEFIX` ergänzen. Siehe [[Mitwirken]].

**Neuer Notiztyp:** Vorlage in `vorlagen.TYPEN` und `vorlagen.vorlage()`, Ordner in `ORDNER_STANDARD`, Lese- und Anlegefunktion in `agent.Agent`, Route und Template in `app.py`/`templates/`.

**Neue Kennzahl:** Berechnung in der passenden Route in `app.py` (z. B. `pipeline()`), Anzeige als `.kpi` im Template.
