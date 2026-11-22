# ◆ Obsidian-Agent SDM – Wiki

Willkommen im Wiki des **Obsidian-Agent SDM**, einer quelloffenen, lokalen Weboberfläche für **Service Delivery Management und Vertrieb** auf Basis eines Obsidian-Vaults.

Der Quellcode ist offen: Jede und jeder kann ihn mit Vorschlägen, Fehlerkorrekturen und neuen Funktionen ergänzen. Wie das geht, steht unter [[Mitwirken]].

[![Heute-Ansicht](https://raw.githubusercontent.com/LUM-BitHawk/obsidian-SDM-Sales/main/obsidian-agent-readme/docs/screenshots/heute_de.png)](https://raw.githubusercontent.com/LUM-BitHawk/obsidian-SDM-Sales/main/obsidian-agent-readme/docs/screenshots/heute_de.png)

## Worum geht es?

Der Agent liest die Markdown-Notizen deines Vaults und macht daraus eine Arbeitsoberfläche:

- **Heute:** fällige Aufgaben, Lifecycle-Aktionen, überfällige Abschlüsse, nächste Meetings
- **Kunden:** SLA, Status, Pipeline, Kontakte, Eskalationen und ein Lifecycle-Zeitstrahl über 24 Monate
- **Lifecycle:** Hardware, Software, Lizenzen, Verträge, Zertifikate mit automatisch berechneter Phase
- **Pipeline:** Opportunities als Kanban mit gewichtetem Volumen
- **Meetings:** Protokolle, vorbefüllt mit Lifecycle-Themen und offenen Aufgaben
- **Aufgaben:** Checkbox-Zeilen aus dem ganzen Vault, kompatibel mit dem Obsidian-Plugin Tasks

**Grundprinzip:** Die Markdown-Dateien sind die einzige Wahrheit. Die SQLite-Datenbank ist nur ein Index, der bei jedem Sync neu aufgebaut wird. Es gibt keine Cloud und keinen Lock-in.

## Seiten in diesem Wiki

| Seite | Inhalt |
|---|---|
| [Installation und Einrichtung](Installation-und-Einrichtung) | Voraussetzungen, Setup unter Windows, macOS und Linux, Konfiguration, Update, Deinstallation, Fehlerbehebung |
| [Nutzung und Beispiele](Nutzung-und-Beispiele) | Tagesablauf, Anwendungsfälle Schritt für Schritt, YAML-Beispiele, Befehle, Python- und Dataview-Beispiele |
| [Architektur und Funktionsweise](Architektur-und-Funktionsweise) | Komponenten, Datenfluss, Datenmodell, Lifecycle-Algorithmus, HTTP-Schnittstellen, Mehrsprachigkeit |
| [[Mitwirken]] | Entwicklungsumgebung, Projektstruktur, Übersetzungen, Installer bauen, Pull Requests |

## Auf einen Blick

| | |
|---|---|
| **Version** | 2.0.0 |
| **Plattformen** | Windows 10/11, macOS 11+, Linux |
| **Voraussetzung** | Python 3.10+ (Windows) bzw. 3.9+ (macOS/Linux), Paket Flask |
| **Oberfläche** | Browser, nur lokal unter `http://127.0.0.1:5055` |
| **Sprachen** | Deutsch (Master), Englisch, Französisch, Italienisch, Spanisch, Rumänisch |
| **Daten** | Markdown im Obsidian-Vault, Index in `planer.db` (SQLite) |
| **Code** | Python (Flask, Jinja2), HTML/CSS ohne JavaScript-Framework |
| **Lizenz** | [MIT](https://github.com/LUM-BitHawk/obsidian-SDM-Sales/blob/main/LICENSE) |
| **Repository** | [github.com/LUM-BitHawk/obsidian-SDM-Sales](https://github.com/LUM-BitHawk/obsidian-SDM-Sales) |

## Schnellstart

1. [Python](https://www.python.org/downloads/) installieren (Windows: «Add python.exe to PATH» anhaken).
2. Download aus dem Repository: `ObsidianAgent-SDM-Setup-Windows.zip` (Windows) oder `ObsidianAgent-SDM-Mac.zip` (macOS).
3. Setup starten, Sprache und Vault wählen.
4. Im Browser öffnen: **http://127.0.0.1:5055**

Details: [Installation und Einrichtung](Installation-und-Einrichtung)

## Weitere Dokumentation

- Ausführliche Anleitungen in sechs Sprachen: [obsidian-agent-readme/docs](https://github.com/LUM-BitHawk/obsidian-SDM-Sales/tree/main/obsidian-agent-readme/docs)
- Projektseite: [README](https://github.com/LUM-BitHawk/obsidian-SDM-Sales) · [English](https://github.com/LUM-BitHawk/obsidian-SDM-Sales/blob/main/readme_en.md) · [Español](https://github.com/LUM-BitHawk/obsidian-SDM-Sales/blob/main/readme_es.md)
