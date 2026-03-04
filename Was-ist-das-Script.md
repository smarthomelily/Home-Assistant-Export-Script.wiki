# 🤔 Was ist das Home Assistant Export Script?

## Das Problem

Home Assistant speichert alles verteilt:
- Geräte, Entitäten und Bereiche in binären `.storage`-Dateien
- Automationen in YAML, manchmal als einzelne Datei, manchmal in Ordnern
- Dashboards in `.storage/lovelace*` — nur als rohe JSON
- Packages über mehrere verschachtelte Ordner
- Den aktuellen Systemzustand nur live über die API

**Das Ergebnis:** Du weißt nach 2 Jahren kaum noch, was du eigentlich hast.

---

## Die Lösung

Das Export Script zieht **alles auf einmal** heraus und macht daraus:

1. **Einen vollständigen Backup-Snapshot** — alle Dateien, alle Registry-Daten, alle States
2. **Menschenlesbare Übersichten** — wer hat welche Entitäten, in welchem Raum, auf welcher Plattform
3. **Maschinenlesbare Strukturdaten** — für externe Tools, VS Code, Git, oder die HA-Lilly-Agency

---

## Wofür du es konkret nutzen kannst

### 👤 Als normaler HA-Nutzer

| Anwendungsfall | Wie |
|----------------|-----|
| **"Was habe ich eigentlich alles?"** | `README.md` im ZIP öffnen → alle Geräte nach Räumen sortiert |
| **Konfiguration in Git versionieren** | ZIP entpacken, in Git-Repo einchecken |
| **In VS Code entwickeln** | Export auf PC kopieren, in VS Code öffnen |
| **Vor HA-Update sichern** | Script manuell ausführen → ZIP archivieren |
| **Dashboard-Backup** | `dashboards/` Ordner im ZIP enthält alle Lovelace-Konfigurationen |
| **Umzug auf neues System** | Komplette YAML-Basis sofort verfügbar |

### 🤖 Als HA-Lilly-Agency Entwickler

| Anwendungsfall | Wie |
|----------------|-----|
| **Chronisten-Modul** (Säule 3) | `devices_overview.yaml` → `system_info.md` befüllen |
| **Digitaler Zwilling** (Säule 2) | Entity-Tree aus `devices_overview.yaml` als semantischen Layer nutzen |
| **Hardware-Realität kennen** | `core.device_registry.json` enthält Hersteller, Modell, Integration |
| **Automations-Analyse** | Alle YAML-Automationen sind strukturiert verfügbar |
| **Dashboard-Versionierung** | `dashboards/` als Basis für LIA-Dashboard-Vorschläge |

---

## Was es NICHT ist

- ❌ Kein HA-Backup (ersetzt nicht `ha backup create` — keine Add-on Daten, keine DB)
- ❌ Kein Live-Monitoring Tool
- ❌ Kein Restore-Tool (nur Export, kein Import)

> **Merke:** Das Script ist eine **Wissensextraktion**, kein Systembackup.
