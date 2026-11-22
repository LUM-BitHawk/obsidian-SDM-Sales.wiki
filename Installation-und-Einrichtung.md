Diese Seite führt Schritt für Schritt durch Voraussetzungen, Installation und Konfiguration.

- [1. Voraussetzungen](#1-voraussetzungen)
- [2. Windows: Setup-Assistent](#2-windows-setup-assistent)
- [3. macOS: Installationspaket](#3-macos-installationspaket)
- [4. Linux und manuelle Installation](#4-linux-und-manuelle-installation)
- [5. Installation aus dem Quellcode](#5-installation-aus-dem-quellcode)
- [6. Konfiguration](#6-konfiguration)
- [7. Obsidian einrichten](#7-obsidian-einrichten)
- [8. Täglicher Sync und Autostart](#8-täglicher-sync-und-autostart)
- [9. Update](#9-update)
- [10. Deinstallation und Umzug](#10-deinstallation-und-umzug)
- [11. Fehlerbehebung](#11-fehlerbehebung)

---

## 1. Voraussetzungen

| Komponente | Anforderung | Hinweis |
|---|---|---|
| Betriebssystem | Windows 10/11, macOS 11+, Linux | keine Administratorrechte nötig |
| Python | 3.10+ (Windows), 3.9+ (macOS/Linux) | Windows: beim Installieren **«Add python.exe to PATH»** anhaken |
| Internet | nur beim ersten Start | lädt das Paket **Flask** per `pip` in eine eigene Python-Umgebung (`.venv`) |
| Obsidian | beliebige aktuelle Version | der Agent braucht nur den Vault-Ordner; Obsidian muss nicht laufen |
| Browser | beliebig | die Oberfläche läuft unter `http://127.0.0.1:5055` |

Hinter einem Firmen-Proxy: `pip` braucht Zugang zu `pypi.org`. Ist er gesperrt, richtet die IT entweder einen Proxy ein oder installiert Flask zentral.

## 2. Windows: Setup-Assistent

**Download:** `ObsidianAgent-SDM-Setup-Windows.zip` aus dem Repository, entpacken.

[![Setup-Assistent](https://raw.githubusercontent.com/LUM-BitHawk/obsidian-SDM-Sales/main/obsidian-agent-readme/docs/screenshots/Setup-Assistent_Vorschau.png)](https://raw.githubusercontent.com/LUM-BitHawk/obsidian-SDM-Sales/main/obsidian-agent-readme/docs/screenshots/Setup-Assistent_Vorschau.png)

| Schritt | Was passiert |
|---|---|
| 1. `ObsidianAgent-SDM-Setup.exe` starten | Bei *«Der Computer wurde durch Windows geschützt»* auf **Weitere Informationen → Trotzdem ausführen** klicken. Das Setup ist nicht signiert. |
| 2. Sprache | Deutsch, English, Français, Italiano, Español oder Română. Die Wahl gilt auch für Oberfläche, Ordnernamen und Vorlagen. |
| 3. Willkommen | **Weiter** |
| 4. Zielverzeichnis und Optionen | Standard: `%LOCALAPPDATA%\Programs\Obsidian-Agent`. Optionen: Autostart bei der Anmeldung, Verknüpfung im Startmenü, Verknüpfung auf dem Desktop. |
| 5. Obsidian-Vault | Vault-Ordner wählen oder «Später in den Einstellungen festlegen» anhaken. **Installieren** |
| 6. Installation | Programm kopieren, Python-Umgebung anlegen, Flask installieren, Sprache und Vault speichern, geplante Aufgaben einrichten (ohne Konsolenfenster). |
| 7. Fertig stellen | «Obsidian-Agent SDM öffnen» startet die Oberfläche im Browser. |

Meldet das Setup **«Python wurde nicht gefunden»**, öffnet es python.org. Nach der Python-Installation das Setup einfach erneut starten.

**Was das Setup anlegt:**
- Programmordner mit Code, Vorlagen, Anleitungen (`docs/html`) und `Uninstall.exe`
- Geplante Aufgabe **«Obsidian-Agent Weboberflaeche»** (Start bei Anmeldung, im Hintergrund), sofern gewählt
- Geplante Aufgabe **«Obsidian-Agent Tages-Sync»** (täglich 04:00, verpasste Läufe werden nachgeholt)
- Einträge im Startmenü und auf dem Desktop (optional) sowie unter *Einstellungen → Apps*

## 3. macOS: Installationspaket

1. Python installieren: [python.org](https://www.python.org/downloads/macos/) oder `brew install python`.
2. `ObsidianAgent-SDM-Mac.zip` entpacken und `ObsidianAgent-SDM.pkg` mit **Rechtsklick → Öffnen** starten. Es ist nicht signiert. Bei einer Sperre: *Systemeinstellungen → Datenschutz & Sicherheit → Dennoch öffnen*.
3. Das Paket installiert nach `~/Applications/Obsidian-Agent` und öffnet ein **Terminal-Fenster** für die Einrichtung:
   - Sprache wird aus den macOS-Einstellungen übernommen.
   - Vault per Ordner-Dialog wählen.
   - Frage, ob der Agent bei jeder Anmeldung automatisch startet.
   - Täglicher Sync per `launchd` (`~/Library/LaunchAgents/ch.obsidian-agent.sync.plist`).
4. Liegt der Vault in *Dokumente*, auf dem *Schreibtisch* oder in *iCloud Drive*, kann macOS den Hintergrund-Sync blockieren. Das Skript zeigt dann den Pfad, der unter **Festplattenvollzugriff** freigegeben werden muss.
5. Starten: `~/Applications/Obsidian-Agent/mac/starten_mac.command` per Doppelklick.

## 4. Linux und manuelle Installation

```bash
unzip ObsidianAgent-SDM.zip -d ~/Programme
cd ~/Programme/obsidian-agent
./start.sh                       # legt .venv an, installiert Flask, startet die Oberfläche
python3 agent.py sprache de      # optional: Sprache setzen (de, en, fr, it, es, ro)
```

Täglichen Sync per Cron einrichten (`crontab -e`):

```cron
0 4 * * * cd /home/<user>/Programme/obsidian-agent && .venv/bin/python agent.py sync --geplant
```

Die ZIP-Variante funktioniert auch unter Windows (`installieren.bat [sprache]`) und macOS (`mac/installieren_mac.command [sprache]`), etwa wenn kein Setup ausgeführt werden darf.

## 5. Installation aus dem Quellcode

```bash
git clone https://github.com/LUM-BitHawk/obsidian-SDM-Sales.git
cd obsidian-SDM-Sales
unzip obsidian-agent-2.0.0-quellcode.zip
cd obsidian-agent-2.0.0/obsidian-agent
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt        # Windows: .venv\Scripts\pip install -r requirements.txt
.venv/bin/python agent.py sprache de
.venv/bin/python app.py                           # öffnet http://127.0.0.1:5055
```

Den Vault-Pfad trägst du danach unter **Einstellungen** ein oder direkt in `config.json`.

## 6. Konfiguration

Alle Einstellungen liegen in **`config.json`** im Programmordner. Die meisten sind auch unter **Einstellungen** in der Oberfläche änderbar. Fehlt die Datei, legt der Agent sie mit Standardwerten an.

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `sprache` | `de` | Sprache der Oberfläche, Vorlagen und Ordnernamen: `de`, `en`, `fr`, `it`, `es`, `ro` |
| `vault_path` | `~/Documents/Obsidian` | Pfad zum Obsidian-Vault |
| `db_path` | `planer.db` | SQLite-Index, relativ zum Programmordner oder absolut |
| `planer_ordner` | `00_Cockpit` | Ordner für `Heute.md` und `Aufgaben.md` |
| `kunden_ordner` | `01_Kunden` | neue Kundennotizen |
| `kontakte_ordner` | `02_Kontakte` | neue Kontakte |
| `meetings_ordner` | `03_Meetings` | neue Meeting-Protokolle |
| `service_ordner` | `04_Service_Eskalationen` | neue Eskalationen |
| `sales_ordner` | `05_Sales_Chancen` | neue Opportunities |
| `assets_ordner` | `06_IT_Assets_Lifecycle` | neue Assets |
| `vorlagen_ordner` | `99_Vorlagen` | Obsidian-Vorlagen (werden beim Sync ignoriert) |
| `waehrung` | `CHF` | Anzeige-Währung für Volumen und Umsatz |
| `sync_zeit` | `04:00` | Uhrzeit des täglichen Syncs (HH:MM) |
| `demnaechst_tage` | `7` | Zeitraum für «Demnächst» und Meetings auf der Heute-Seite |
| `port` | `5055` | lokaler Port der Oberfläche |
| `obsidian_vault_name` | – | optional: Vault-Name für `obsidian://`-Links, wenn der Ordner anders heisst als der Vault |

Die Ordnernamen hängen von der Sprache ab (z. B. `01_Customers`, `01_Clients`). Bestehende Ordner werden **nie umbenannt**. Neue Standardnamen gelten nur für Ordner, die es noch nicht gibt.

**Umgebungsvariablen:**

| Variable | Wirkung |
|---|---|
| `OBSIDIAN_AGENT_NO_BROWSER=1` | beim Start keinen Browser öffnen (Autostart) |
| `OBSIDIAN_AGENT_SECRET` | fester Schlüssel für die Sitzungs-Cookies (sonst zufällig pro Start) |

Nach einer Änderung von `sync_zeit` oder `port` die Einrichtung erneut ausführen (`installieren.bat` bzw. `mac/installieren_mac.command`), damit der Zeitplan angepasst wird.

## 7. Obsidian einrichten

| Einstellung in Obsidian | Empfehlung |
|---|---|
| Kernplugin **Eigenschaften** | aktiv lassen (Standard) |
| Kernplugin **Vorlagen** | aktivieren, Vorlagenordner auf `99_Vorlagen` setzen (bzw. sprachabhängig) |
| Community-Plugin **Tasks** | optional, für Aufgabenlisten direkt in Obsidian |
| Kernplugin **Bases** | optional, für eigene Tabellen |
| Dataview | nicht nötig |

Die Vorlagen schreibt der Agent beim ersten Sync in den Vorlagenordner: Kunde, Kontakt, Asset, Opportunity, Meeting und Eskalation.

## 8. Täglicher Sync und Autostart

| | Windows | macOS | Linux |
|---|---|---|---|
| Oberfläche beim Anmelden | Aufgabe «Obsidian-Agent Weboberflaeche» (optional) | LaunchAgent `ch.obsidian-agent.gui` (optional) | eigene Lösung, z. B. systemd-User-Dienst |
| Täglicher Sync | Aufgabe «Obsidian-Agent Tages-Sync» | LaunchAgent `ch.obsidian-agent.sync` | Cron |
| Verpasste Läufe | werden nachgeholt | werden beim Aufwachen nachgeholt | – |
| Protokoll | `%LOCALAPPDATA%\obsidian-agent\gui.log` | `~/Library/Logs/obsidian-agent/` | Konsole |

Läuft die Oberfläche, prüft sie zusätzlich jede Minute, ob der geplante Sync fällig ist.

## 9. Update

- **Windows:** neues Setup über die bestehende Installation laufen lassen. Der laufende Agent wird beendet und neu gestartet. `config.json` und die Datenbank bleiben erhalten.
- **macOS:** neues Paket installieren. `config.json`, `planer.db` und `.venv` bleiben erhalten.
- **Von der früheren Projekt-Version:** Die Datenbank wird automatisch neu aufgebaut. Alte Lifecycle-Notizen (`LCM_*.md`, `typ: lcm`) werden als Assets erkannt, das Feld `projekt` wird als Kunde gelesen.

## 10. Deinstallation und Umzug

| | Windows | macOS |
|---|---|---|
| Deinstallieren | *Einstellungen → Apps → Obsidian-Agent SDM* oder `deinstallieren.bat` | `mac/deinstallieren_mac.command` |
| Was passiert | Agent beenden, Aufgaben und Autostart entfernen, `config.json` und `planer.db` nach `Desktop\obsidian-agent-backup_<Datum>` sichern | gleich, Sicherung auf dem Schreibtisch |
| Vault | **bleibt unverändert** | **bleibt unverändert** |

**Umzug auf einen anderen PC:** dort installieren und `config.json` aus der Sicherung in den Programmordner kopieren. Die `planer.db` ist optional, sie wird aus dem Vault neu aufgebaut.

## 11. Fehlerbehebung

| Problem | Ursache und Lösung |
|---|---|
| Browser zeigt «Seite nicht erreichbar» | Agent läuft nicht: Desktop-Verknüpfung, `start.bat` oder `mac/starten_mac.command` starten. Protokoll prüfen (siehe Abschnitt 8). |
| «Vault-Ordner nicht gefunden» | Pfad unter **Einstellungen** korrigieren. |
| Setup: «Flask konnte nicht installiert werden» | Keine Verbindung zu pypi.org (Proxy/Firewall). Danach `installieren.bat` im Programmordner erneut starten. |
| Port 5055 belegt | `port` in `config.json` ändern und Einrichtung erneut ausführen. |
| Asset erscheint nicht im Lifecycle | Hat die Notiz `typ: asset`? Liegt sie nicht im Vorlagenordner? Dann **Jetzt aktualisieren**. |
| Kunde wird nicht zugeordnet | `kunde: "[[Kunde_Muster_AG]]"` oder genauer Kundenname. Die Kundennotiz braucht `typ: kunde`. |
| Aufgabe lässt sich nicht abhaken | Die Notiz wurde seit dem letzten Sync geändert. **Jetzt aktualisieren** und erneut versuchen. |
| macOS: Sync im Hintergrund schlägt fehl | Festplattenvollzugriff für die angezeigte Python-Datei erteilen. |
| Eigenschaften mit Kommentaren (`# …`) | Werden erkannt, aber Obsidian löscht Kommentare beim Bearbeiten. Erlaubte Werte stehen im Wiki unter [Nutzung und Beispiele](Nutzung-und-Beispiele). |
