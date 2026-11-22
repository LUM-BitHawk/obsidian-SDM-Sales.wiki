Konkrete Anwendungsfälle aus dem Alltag von Service Delivery Managern und Account Managern, mit den passenden Notizen, Befehlen und Code-Beispielen.

- [Ein typischer Tag](#ein-typischer-tag)
- [Anwendungsfall 1: Neuen Kunden aufnehmen](#anwendungsfall-1-neuen-kunden-aufnehmen)
- [Anwendungsfall 2: Asset erfassen und Lifecycle verstehen](#anwendungsfall-2-asset-erfassen-und-lifecycle-verstehen)
- [Anwendungsfall 3: Aus einem Lifecycle-Fall eine Opportunity machen](#anwendungsfall-3-aus-einem-lifecycle-fall-eine-opportunity-machen)
- [Anwendungsfall 4: Service Review vorbereiten](#anwendungsfall-4-service-review-vorbereiten)
- [Anwendungsfall 5: Aufgaben und Follow-ups](#anwendungsfall-5-aufgaben-und-follow-ups)
- [Anwendungsfall 6: Eskalation dokumentieren](#anwendungsfall-6-eskalation-dokumentieren)
- [Notizen direkt in Obsidian schreiben](#notizen-direkt-in-obsidian-schreiben)
- [Befehle (CLI)](#befehle-cli)
- [Python-Beispiele](#python-beispiele)
- [Abfragen in Obsidian](#abfragen-in-obsidian)
- [Arbeiten im Team](#arbeiten-im-team)

---

## Ein typischer Tag

| Zeit | Seite | Was du tust |
|---|---|---|
| Morgen | **Heute** | Fällige Aufgaben abhaken, Lifecycle-Aktionen ohne Opportunity anschauen, Kunden mit Status rot prüfen. Dieselbe Übersicht liegt als `00_Cockpit/Heute.md` in Obsidian. |
| Vor dem Termin | **Meetings → Neues Meeting vorbereiten** | Protokoll anlegen; es enthält die Lifecycle-Themen und offenen Aufgaben des Kunden. |
| Im Termin | Obsidian | Notizen und Pain Points ins Protokoll schreiben, Aufgaben als `- [ ] … 📅 Datum` erfassen. |
| Nachbereitung | **Lifecycle / Pipeline** | Für auslaufende Systeme Opportunities anlegen, Phasen in der Pipeline nachziehen. |
| Wochenende | **Kunden** | Status, Pipeline und Eskalationen je Kunde prüfen. |

[![Kunden-Steckbrief](https://raw.githubusercontent.com/LUM-BitHawk/obsidian-SDM-Sales/main/obsidian-agent-readme/docs/screenshots/kunde_de.png)](https://raw.githubusercontent.com/LUM-BitHawk/obsidian-SDM-Sales/main/obsidian-agent-readme/docs/screenshots/kunde_de.png)

## Anwendungsfall 1: Neuen Kunden aufnehmen

**In der Oberfläche:** *Kunden → + Kunde*, Name, SLA-Level, Status, Vertragsende, Kündigungsfrist, SDM Lead und Account Manager ausfüllen.

**Ergebnis im Vault:** `01_Kunden/Kunde_Muster_AG.md`

```yaml
---
typ: kunde
name: Muster AG
branche: Industrie
sla_level: gold
status: gelb
vertragsende: 2027-12-31
kuendigungsfrist_monate: 6
jahresumsatz: 420000
sdm_lead: Daniel Meier
account_manager: Sandra Keller
hauptkontakt:
entscheider:
tags: [kunde]
---
```

Darunter folgen die Abschnitte der Vorlage: Eckdaten, IT-Landschaft, Risiken, Verkaufschancen und **«✅ Aufgaben & Next Steps»**. In diesen letzten Abschnitt schreibt der Agent neue Aufgaben.

## Anwendungsfall 2: Asset erfassen und Lifecycle verstehen

**In der Oberfläche:** *Lifecycle → Neues Asset*. Hersteller-Daten (End of Support/Life) und Vertragsdaten werden getrennt erfasst.

```yaml
---
typ: asset
kunde: "[[Kunde_Muster_AG]]"
kategorie: lizenz
hersteller: Microsoft
produkt_version: M365 E3 · 120 Seats
anzahl_units: 120
vertragsende: 2027-06-30
kuendigungsfrist_monate: 3
kritikalitaet: mittel
betriebsstatus: betrieb
---
```

**So rechnet der Agent** (Stichtag 21.11.2026):

| Schritt | Wert |
|---|---|
| Vertragsende | 30.06.2027 |
| minus Kündigungsfrist 3 Monate = **Handlungstermin** | 30.03.2027 |
| Tage bis zum Handlungstermin | 129 |
| Phase (≤ 183 Tage) | 🟡 **Angebot** |

Weitere Beispiele:

| Asset | Daten | Phase |
|---|---|---|
| SQL Server 2016 | `end_of_support: 2026-07-14`, `esu_bis: 2029-07-17` | 🔴 Abgelaufen, Anzeige «ESU bis 17.07.2029» |
| Windows Server 2016 | `end_of_support: 2027-01-12` | 🟠 Umsetzung (52 Tage) |
| FortiGate, `kritikalitaet: hoch` | `end_of_support: 2027-05-11` (171 Tage) | 🟠 Umsetzung statt Angebot (kritisch = eine Stufe früher) |
| Notebook-Flotte | `end_of_support: 2028-06-30` | 🟢 OK |
| Wartungsvertrag, Frist schon vorbei | `vertragsende: 2027-01-31`, `kuendigungsfrist_monate: 3` | 🔴 Frist verpasst |

## Anwendungsfall 3: Aus einem Lifecycle-Fall eine Opportunity machen

1. Auf **Heute** oder **Lifecycle** beim Asset auf **«+ Opportunity»** bzw. **«keine – anlegen?»** klicken.
2. Das Formular ist vorbefüllt: Titel «Ablösung …», Kunde, Quelle *Lifecycle*, geplanter Abschluss = Handlungstermin.
3. Volumen eintragen, **Opportunity anlegen**.

Der Agent verknüpft beide Richtungen:

```yaml
# 05_Sales_Chancen/Opp_Ablösung_Windows_Server_2016.md
typ: opportunity
kunde: "[[Kunde_Muster_AG]]"
phase: qualifizierung
wahrscheinlichkeit: 20
volumen: 36500
abschluss_geplant: 2027-01-12
quelle: lifecycle
verknuepftes_asset: "[[Asset_Windows-Server-Farm]]"
```

```yaml
# 06_IT_Assets_Lifecycle/Asset_Windows-Server-Farm.md (ergänzt)
verknuepfte_opportunity: "[[Opp_Ablösung_Windows_Server_2016]]"
```

In der **Pipeline** änderst du die Phase direkt auf der Karte. Bei *Gewonnen* oder *Verloren* setzt der Agent die Wahrscheinlichkeit auf 100 bzw. 0 %.

[![Pipeline](https://raw.githubusercontent.com/LUM-BitHawk/obsidian-SDM-Sales/main/obsidian-agent-readme/docs/screenshots/pipeline_de.png)](https://raw.githubusercontent.com/LUM-BitHawk/obsidian-SDM-Sales/main/obsidian-agent-readme/docs/screenshots/pipeline_de.png)

## Anwendungsfall 4: Service Review vorbereiten

*Meetings → Neues Meeting vorbereiten*: Kunde, Art (Jour Fixe, Service Review, QBR, Call, Workshop) und Datum wählen.

Erzeugt wird z. B. `03_Meetings/2026-11-24_Service_Review_Muster_AG.md`:

```markdown
## 📋 Agenda & Service Delivery Check
1. **SLA-Rückblick & Tickets:**
2. **Laufende Projekte / Changes:**
3. **Offene Eskalationen:**
4. **Lifecycle-Check:**
   - [[Asset_SQL-Cluster_Produktion|SQL-Cluster Produktion]] · Abgelaufen · 14.07.2026
   - [[Asset_Windows-Server-Farm|Windows-Server-Farm]] · Umsetzung · 12.01.2027
   - [[Asset_Microsoft_365_E3|Microsoft 365 E3]] · Angebot · 30.03.2027

## 🔁 Offene Aufgaben vor dem Termin
- [[Kunde_Muster_AG]]: Lifecycle-Risiko SQL im Service Review ansprechen (21.11.2026)
```

## Anwendungsfall 5: Aufgaben und Follow-ups

Aufgaben sind normale Checkbox-Zeilen in **beliebigen** Notizen, kompatibel mit dem Obsidian-Plugin **Tasks**:

```markdown
- [ ] Angebot Exchange Online nachfassen 📅 2026-11-25
- [ ] Budgetplanung 2027 anstossen 📅 2026-11-27 ⏫
- [x] Vertrag prüfen ✅ 2026-11-01
```

| Regel | Bedeutung |
|---|---|
| `📅 JJJJ-MM-TT` | Fälligkeit; ohne Datum landet die Aufgabe unter «Ohne Datum» |
| Kunde | ergibt sich aus der Notiz: Kundennotiz selbst oder Eigenschaft `kunde` |
| Abhaken in der Oberfläche | setzt `[x]` und `✅ Datum`; wieder öffnen entfernt `✅` |
| Neue Aufgabe in der Oberfläche | wird im Abschnitt «✅ Aufgaben & Next Steps» der Kundennotiz angehängt, ohne Kunde in `00_Cockpit/Aufgaben.md` |

## Anwendungsfall 6: Eskalation dokumentieren

Im Kunden-Steckbrief rechts **«+ Eskalation erfassen»**: Titel, Priorität (P1–P3), Auswirkung. Es entsteht `04_Service_Eskalationen/Incident_<Datum>_<Titel>.md` mit `status: offen`. Offene Eskalationen erscheinen beim Kunden und zählen in der Kennzahl. Zum Schliessen in Obsidian `status: geschlossen` setzen.

---

## Notizen direkt in Obsidian schreiben

Der Agent erkennt Notizen an der Eigenschaft **`typ`**, nicht am Ordner. Die Schlüssel sind in allen Sprachen gleich; Werte dürfen auch frei geschrieben werden («Grün», «Green», «Lifecycle-Management», «Won» …).

| `typ` | Pflicht | Wichtige Eigenschaften und erlaubte Werte |
|---|---|---|
| `kunde` | – | `sla_level`: gold, silber, bronze · `status`: gruen, gelb, rot · `vertragsende` · `kuendigungsfrist_monate` · `jahresumsatz` · `sdm_lead` · `account_manager` |
| `kontakt` | `kunde` | `funktion` · `rolle`: entscheider, einfluss, anwender, einkauf · `stimmung`: positiv, neutral, kritisch · `email` · `telefon` · `loeschen_nach` |
| `asset` | `kunde` | `kategorie`: hardware, netzwerk, betriebssystem, applikation, lizenz, vertrag, zertifikat · `hersteller` · `produkt_version` · `anzahl_units` · `end_of_support` · `end_of_life` · `vertragsende` · `kuendigungsfrist_monate` · `esu_bis` · `kritikalitaet`: hoch, mittel, niedrig · `betriebsstatus`: planung, betrieb, auslauf, ausser_betrieb |
| `opportunity` | `kunde` | `phase`: qualifizierung, angebot, verhandlung, gewonnen, verloren · `wahrscheinlichkeit` (leer = aus Phase: 20/50/75/100/0) · `volumen` · `abschluss_geplant` · `quelle`: lifecycle, service, bestandskunde, neukunde · `verknuepftes_asset` |
| `meeting` | `kunde` | `art`: jour_fixe, service_review, qbr, call, workshop · `datum` · `teilnehmer` |
| `eskalation` | `kunde` | `prioritaet`: p1, p2, p3 · `status`: offen, geschlossen · `beginn` |

**Hinweise:**
- Datumsformat `JJJJ-MM-TT` (auch `TT.MM.JJJJ` wird gelesen).
- Kunden verknüpfen: `kunde: "[[Kunde_Muster_AG]]"` (Anführungszeichen nötig) oder `kunde: Muster AG`.
- Beträge: `48000`, `48'000`, `48.000` und `48,000` werden erkannt.
- Notizen ohne `typ` erscheinen in der Suche, aber nicht in den Fachseiten.

## Befehle (CLI)

```bash
python agent.py sync              # Vault einlesen, Heute.md schreiben
python agent.py sync --geplant    # wie oben, zählt als geplanter Tageslauf
python agent.py heute             # fällige und überfällige Aufgaben in der Konsole
python agent.py sprache fr        # Sprache setzen (de, en, fr, it, es, ro)
python app.py                     # Oberfläche starten (http://127.0.0.1:5055)
```

Windows-Skripte im Programmordner:

```bat
start.bat                         :: öffnen bzw. im Hintergrund starten
installieren.bat it               :: Einrichtung wiederholen, Sprache Italienisch
deinstallieren.bat                :: Deinstallation mit Sicherung
```

## Python-Beispiele

Der Kern ist als Bibliothek nutzbar, z. B. für eigene Reports oder Exporte.

**Alle Lifecycle-Fälle der nächsten 6 Monate als CSV:**

```python
import csv, sys
sys.path.insert(0, r"C:\Users\anna\AppData\Local\Programs\Obsidian-Agent")
from agent import Agent, PHASE_TEXT

a = Agent()              # liest config.json
a.sync()                 # Index aktualisieren
with open("lifecycle.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.writer(f, delimiter=";")
    w.writerow(["Kunde", "Asset", "Produkt", "Phase", "Handlungstermin", "Opportunity"])
    for x in a.assets():
        if x["lc"]["klasse"] in ("abgelaufen", "umsetzung", "angebot"):
            w.writerow([x["kunde_name"], x["titel"], x["produkt_version"],
                        PHASE_TEXT[x["lc"]["klasse"]], x["lc"]["frist"],
                        x["opportunity"]["titel"] if x["opportunity"] else ""])
```

**Gewichtete Pipeline je Kunde:**

```python
from collections import defaultdict
summe = defaultdict(float)
for o in a.opportunities():
    if o["phase"] not in ("gewonnen", "verloren"):
        summe[o["kunde_name"]] += o["gewichtet"]
for kunde, wert in sorted(summe.items(), key=lambda kv: -kv[1]):
    print(f"{kunde:30} {wert:>12,.0f}")
```

**Aufgabe aus einem Skript anlegen** (z. B. aus einem Ticket-Export):

```python
k = a.kunde_finden("Muster AG")
a.aufgabe_anlegen("Patch-Report versenden", "2026-11-30", k["pfad"])
```

## Abfragen in Obsidian

Weil alles Markdown mit Eigenschaften ist, funktionieren auch eigene Abfragen. Beispiel mit dem Community-Plugin **Dataview**:

````markdown
```dataview
TABLE kunde, kategorie, produkt_version, end_of_support, vertragsende
FROM "06_IT_Assets_Lifecycle"
WHERE typ = "asset" AND end_of_support AND end_of_support <= date(today) + dur(365 days)
SORT end_of_support ASC
```
````

Die Phase mit Kündigungsfrist berechnet nur der Agent. Für Auswertungen mit Phase den Agent oder das Python-Beispiel oben nutzen.

## Arbeiten im Team

- **Gemeinsamer Vault** über Obsidian Sync, Git oder ein Netzlaufwerk. Jeder Teamkollege installiert den Agent lokal und zeigt auf denselben Vault.
- **Gemischte Sprachen:** Jeder wählt seine Sprache. Die Eigenschaften bleiben gleich, die Ordner werden nicht umbenannt.
- **Datenschutz:** Kontaktnotizen sachlich halten, `loeschen_nach` setzen. Ein gemeinsamer Vault hat keine Feinberechtigungen.
