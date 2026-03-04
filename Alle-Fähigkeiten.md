# 🔬 Alle Fähigkeiten im Detail

Vollständige Analyse aller Features — offensichtliche und versteckte.

---

## 1. Self-Healing: Automatische CRLF-Korrektur

**Was es tut:**  
Beim Start prüft das Script mit `file "$SCRIPT_PATH"` ob Windows-Zeilenumbrüche (CRLF) vorhanden sind. Falls ja: automatisch korrigieren und sich selbst neu starten mit `exec`.

**Warum das wichtig ist:**  
Wer das Script in einem Windows-Editor kopiert oder auf einem Windows-PC bearbeitet hat, bekommt unsichtbare `\r`-Zeichen. In Bash führt das zu kryptischen `command not found`-Fehlern. Das Script repariert sich selbst, ohne dass der Nutzer etwas tun muss.

**Versteckte Fähigkeit:**  
`exec "$SCRIPT_PATH" "$@"` — das Script startet sich **mit den gleichen Argumenten** neu. Zukünftige CLI-Argumente werden also korrekt weitergeleitet.

---

## 2. Self-Install: PyYAML interaktiv

**Was es tut:**  
Wenn PyYAML nicht installiert ist, fragt das Script interaktiv nach und installiert es mit `pip install pyyaml --break-system-packages`.

**Versteckte Fähigkeit:**  
Der `--break-system-packages` Flag ist bewusst gewählt — HAOS verwendet eine restricted Python-Umgebung. Ohne diesen Flag schlägt pip fehl.

---

## 3. Location-aware Dateinamen

**Was es tut:**  
```bash
LOCATION_NAME=$(curl ... "$HA_API/config" | python3 -c "...data.get('location_name')")
ZIP_NAME="${LOCATION_NAME}_${TIMESTAMP}.zip"
```

**Versteckte Fähigkeit:**  
Der Anlagenname wird direkt aus der HA-Konfiguration gelesen — nicht hardcodiert. Wer mehrere HA-Instanzen betreibt, bekommt automatisch unterschiedlich benannte ZIPs: `Wohnung_2026-03-04.zip`, `Ferienhaus_2026-03-04.zip`.

Der Name wird mit `sed 's/[^a-zA-Z0-9_-]/_/g'` sanitized — Sonderzeichen (Umlaute, Leerzeichen) werden sicher ersetzt.

---

## 4. Registry-Extraktion: Die rohen HA-Daten

**Was es tut:**  
Kopiert drei binäre `.storage`-Dateien und hängt `.json` an:

| Quelldatei | Exportdatei | Inhalt |
|-----------|------------|--------|
| `.storage/core.entity_registry` | `core.entity_registry.json` | Alle Entitäten mit IDs, Plattformen, Gerätezuordnung |
| `.storage/core.device_registry` | `core.device_registry.json` | Alle Geräte mit Hersteller, Modell, Integration, Bereich |
| `.storage/core.area_registry` | `core.area_registry.json` | Alle Bereiche mit IDs und Namen |

**Versteckte Fähigkeit:**  
Diese Dateien sind **nicht YAML** — sie sind JSONs die direkt von HA's Storage-System verwaltet werden. Sie enthalten deutlich mehr Information als die API-Endpunkte:

- `core.device_registry` enthält `manufacturer`, `model`, `hw_version`, `sw_version` — für die Agency der Schlüssel zur **physischen Hardware-Realität** (Säule 3)
- `core.entity_registry` enthält `disabled_by`, `hidden_by`, `entity_category` — also auch deaktivierte und versteckte Entitäten
- Bereichs-IDs sind intern UUIDs, nicht die Namen — das Script löst sie korrekt auf

---

## 5. API-Export: Live-Systemzustand

**Was es tut:**  
Drei API-Calls gegen den HA Supervisor API (`http://supervisor/core/api`):

| Endpunkt | Datei | Inhalt |
|---------|-------|--------|
| `/api/states` | `states.json` | Aktueller Zustand **aller** Entitäten zum Exportzeitpunkt |
| `/api/config` | `config.json` | Systemkonfiguration: HA-Version, Zeitzone, Koordinaten, Einheiten |
| `/api/services` | `services.json` | Alle verfügbaren Services aller Integrationen |

**Versteckte Fähigkeiten:**

`states.json` ist ein Goldmine:
- Jede Entität hat `state`, `attributes`, `last_changed`, `last_updated`
- Für Sensoren: Einheit, Geräteklasse, Messwert
- Für Lights: aktuelle Helligkeit, Farbe, Farbtemperatur
- Für Personen: aktueller Aufenthaltsort

`config.json` enthält:
- `latitude` / `longitude` — Koordinaten der Anlage
- `unit_system` — metrisch oder imperial
- `time_zone` — z.B. `Europe/Berlin`
- `version` — exakte HA Core Version
- `components` — alle geladenen Integrationen

`services.json` ist für die Agency besonders wertvoll: Es listet **alle aufrufbaren Services** mit ihren Parametern — LIA kann daraus wissen, welche Aktionen möglich sind.

---

## 6. Konfigurations-Export mit Feature-Switches

**Was es tut:**  
Kopiert YAML-Konfigurationsdateien, gesteuert durch Schalter:

```bash
USE_AUTOMATIONS_FILE=1   # automations.yaml
USE_SCRIPTS_FILE=1       # scripts.yaml
USE_SCENES_FILE=1        # scenes.yaml
USE_AUTOMATIONS_DIR=1    # automations/ Ordner rekursiv
USE_SCRIPTS_DIR=0        # scripts/ Ordner (standard: aus)
USE_SCENES_DIR=0         # scenes/ Ordner (standard: aus)
```

**Versteckte Fähigkeit:**  
Das Script exportiert **beide Varianten** — Datei UND Ordner können gleichzeitig aktiv sein. Wer `automations.yaml` hat (leer, als Verweis) UND einen `automations/` Ordner — beides wird exportiert. Kein Datenverlust bei hybriden Setups.

---

## 7. Dashboard-Export: Dual-Source Strategie

**Was es tut:**  
Exportiert Lovelace-Dashboards aus **zwei Quellen gleichzeitig**:

**Quelle 1: .storage Dateien** (garantiert vollständig)
```
.storage/lovelace           → dashboards/lovelace_default.json
.storage/lovelace.energy    → dashboards/lovelace.energy.json
.storage/lovelace.tablet    → dashboards/lovelace.tablet.json
```

**Quelle 2: Supervisor API** (strukturiert, mit Metadaten)
```
GET /api/lovelace/dashboards    → dashboards/dashboard_list.json
GET /api/lovelace/config        → dashboards/dashboard_default_config.json
GET /api/lovelace/config?url_path=energy → dashboards/dashboard_energy_config.json
```

**Versteckte Fähigkeiten:**

- Der `.storage` Export ist **robuster** — funktioniert auch wenn die API antwortet aber einen leeren Body zurückgibt
- Der API Export enthält **Metadaten** (Titel, Icon, show_in_sidebar) die im Storage nicht explizit sind
- Beide zusammen ermöglichen vollständige Rekonstruktion
- `ui-lovelace.yaml` wird separat geprüft und exportiert — für YAML-Modus Nutzer
- `dashboard_list.json` enthält alle Dashboard-URLs, Icons, Titel — für die Agency als Navigationskarte

---

## 8. Packages-Export mit optionalem Bündeln

**Was es tut:**  
Exportiert `/homeassistant/packages/` rekursiv mit erhaltener Struktur.

**Versteckte Fähigkeit — Package Bundling:**  
```bash
BUNDLE_PACKAGES_TOPLEVEL=1
BUNDLE_OUTPUT_DIR="_bundles"
```

Jeder Top-Level-Unterordner wird zu einer einzigen YAML zusammengefasst:
```
packages/10_climate/heizung.yaml  ─┐
packages/10_climate/warmwasser.yaml─┤→ _bundles/10_climate.yaml
packages/10_climate/solar.yaml    ─┘
```

Jede Quelldatei bekommt einen Kommentar-Header:
```yaml
# === packages/10_climate/heizung.yaml ===
climate:
  - platform: generic_thermostat
    ...
```

Das ist **ideal für LIA**: statt hunderte kleine Dateien zu lesen, kann die Agency ein gebündeltes YAML pro Themenbereich laden.

---

## 9. Auto-Archiv: Keine verlorenen Backups

**Was es tut:**  
```bash
archive_old_zips() {
    for z in "$EXPORT_BASE_DIR"/*.zip; do
        mv -f "$z" "$ARCHIVE_DIR"/
    done
}
```

Vor jedem Export werden **alle** vorhandenen ZIPs nach `export/archive/` verschoben — nicht gelöscht.

**Versteckte Fähigkeit:**  
`shopt -s nullglob` vor der Loop — verhindert dass bei leeren Ordnern der Literal-String `*.zip` als Dateiname behandelt wird. Ohne das würde das Script bei leerem Ordner einen Fehler produzieren.

---

## 10. Python-Übersichten: Der semantische Layer

**Was es tut:**  
Ein inline Python-Script (heredoc) verarbeitet die Registry-JSONs und erstellt vier Ausgabedateien:

### `devices_overview.yaml` — Der Kern für die Agency

```yaml
export_info:
  timestamp: "2026-03-04T14:30:00"
  total_areas: 8
  total_devices: 124
  total_entities: 847

areas:
  Wohnzimmer:
    light:
      - entity_id: light.wohnzimmer_decke
        name: Deckenlampe
        platform: hue
    sensor:
      - entity_id: sensor.wohnzimmer_temperatur
        name: Temperatur
        platform: zha
```

**Versteckte Fähigkeit — Bereichs-Auflösung:**  
Das Python-Script löst die internen UUIDs korrekt auf:
1. `entity.device_id` → Gerät nachschlagen
2. `device.area_id` → Bereich nachschlagen
3. Bereichsname als lesbaren String setzen

Entitäten ohne Gerät (`area_name = 'No Device'`) werden separat gruppiert. Entitäten mit Gerät aber ohne Bereichszuordnung landen in `'No Room'`.

### `README.md` — Menschenlesbar im Browser

Generiert aus den gleichen Daten eine Markdown-Datei die direkt im Browser, in GitHub, in Obsidian oder in VS Code lesbar ist — kein Tool nötig.

### `devices_list.txt` — Schnelle Übersicht

Kompaktes Textformat für Terminal-Nutzer und schnelle Suche.

### `export_info.yaml` — Maschinenlesbarer Einstiegspunkt

```yaml
schema_version: "1"          # ← Stabil und versioniert
script_version: "1.1.1"
export_timestamp: "..."
statistics:
  areas: 8
  devices: 124
  entities: 847
  entities_by_domain:
    light: 52
    sensor: 312
files_exported:               # ← Dynamisch gebaut, spiegelt tatsächlichen Inhalt
  - automations.yaml
  - dashboards/lovelace_default.json
  - packages/10_climate/heizung.yaml
  ...
```

**Versteckte Fähigkeit:**  
`files_exported` wird dynamisch durch `os.walk()` der tatsächlich exportierten Ordner gebaut — kein Hardcoding. Die Agency kann damit **genau wissen** was in diesem Export enthalten ist, ohne die ZIP selbst zu scannen.

---

## 11. ZIP mit eigenem Sicherheitsnetz

**Was es tut:**  
```bash
zip -r -q "$ZIP_NAME" "$(basename "$EXPORT_DIR")"
if [ -f "$ZIP_NAME" ]; then ...
else print_error "ZIP could not be created!"; exit 1
fi
```

**Versteckte Fähigkeit:**  
Das Script prüft **nach** dem ZIP-Befehl ob die Datei tatsächlich existiert — nicht nur ob zip mit Exit-Code 0 zurückgekehrt ist. Erst nach Verifikation werden die temporären Dateien gelöscht. Niemals Datenverlust durch halbfertige ZIPs.

---

## 12. Zweisprachigkeit: EN + DE als gleichwertige Varianten

Beide Scripts (`export_ha.sh` und `export_ha-DE.sh`) sind funktional identisch, nicht nur übersetzt. Alle Features, Bugfixes und Schalter werden in beiden Versionen gepflegt.

---

## Versteckte Gesamtfähigkeit: Composite Intelligence

Die eigentliche versteckte Stärke liegt in der **Kombination** der Datenquellen:

| Datei | Unique Information |
|-------|-------------------|
| `core.device_registry.json` | Hardware: Hersteller, Modell, Firmware |
| `core.entity_registry.json` | Logik: Plattform, Konfiguration, Sichtbarkeit |
| `states.json` | Live: Aktueller Zustand, letzte Änderung |
| `config.json` | System: HA-Version, Zeitzone, Koordinaten |
| `services.json` | Fähigkeiten: Was kann das System tun |
| `devices_overview.yaml` | Semantik: Räumliche Zuordnung |
| `packages/` + `automations/` | Logik: Was ist automatisiert und wie |
| `dashboards/` | UI: Wie ist das System visualisiert |

**Kein einzelnes dieser Elemente ist vollständig. Zusammen ergeben sie ein vollständiges Bild der Smarthome-Realität** — das ist der Wert für die HA-Lilly-Agency als Grundlage für intelligente Automation-Erstellung.
