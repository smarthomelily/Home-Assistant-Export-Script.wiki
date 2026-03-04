# 📐 Export-Format Referenz

> **Zielgruppe:** HA-Lilly-Agency Entwickler und andere Tool-Integratoren.  
> Für den stabilen Kontrakt siehe auch [CONTRACT.md](https://github.com/smarthomelily/Home-Assistant-Export-Script/blob/main/CONTRACT.md).

---

## Einstiegspunkt: `export_info.yaml`

**Immer zuerst lesen.** Enthält alle Metadaten und die Liste der vorhandenen Dateien.

```yaml
schema_version: "1"                        # Breaking-Change-Indikator — prüfe das zuerst
script_version: "1.1.1"                    # Script-Version (informativer Wert)
export_timestamp: "2026-03-04T14:30:00.123456"  # ISO 8601

statistics:
  areas: 8                                 # Anzahl Bereiche/Räume
  devices: 124                             # Anzahl physische Geräte
  entities: 847                            # Anzahl Entitäten (logische Einheiten)
  entities_by_domain:                      # Aufschlüsselung nach Domain
    binary_sensor: 143
    button: 12
    climate: 8
    cover: 6
    light: 52
    media_player: 7
    sensor: 312
    switch: 89
    update: 58
    # ...

files_exported:                            # Dynamisch — spiegelt tatsächlichen Inhalt
  - automations.yaml
  - config.json
  - configuration.yaml
  - core.area_registry.json
  - core.device_registry.json
  - core.entity_registry.json
  - dashboards/dashboard_default_config.json
  - dashboards/dashboard_list.json
  - dashboards/lovelace_default.json
  - dashboards/lovelace.energy.json
  - devices_list.txt
  - devices_overview.yaml
  - export_info.yaml
  - packages/10_climate/heizung.yaml
  - packages/20_lights/licht.yaml
  - README.md
  - scenes.yaml
  - scripts.yaml
  - services.json
  - states.json
```

**Konsumenten-Logik:**
```python
import yaml

with open('export_info.yaml') as f:
    info = yaml.safe_load(f)

assert info['schema_version'] == '1', f"Unbekannte schema_version: {info['schema_version']}"

has_dashboards = any(f.startswith('dashboards/') for f in info['files_exported'])
has_packages   = any(f.startswith('packages/')   for f in info['files_exported'])
```

---

## Semantischer Kern: `devices_overview.yaml`

Die wichtigste Datei für die Agency. Vollständig aufgelöste Geräte-Entitäten-Raum-Hierarchie.

```yaml
export_info:
  timestamp: "2026-03-04T14:30:00.123456"
  total_areas: 8
  total_devices: 124
  total_entities: 847

areas:
  Wohnzimmer:                              # Raumname (aus area_registry aufgelöst)
    light:                                 # HA-Domain
      - entity_id: light.wohnzimmer_decke
        name: Deckenlampe                  # original_name aus entity_registry
        platform: hue                      # Integration/Plattform
      - entity_id: light.wohnzimmer_stehlampe
        name: Stehlampe
        platform: hue
    sensor:
      - entity_id: sensor.wohnzimmer_temperatur
        name: Temperatur
        platform: zha
      - entity_id: sensor.wohnzimmer_luftfeuchtigkeit
        name: Luftfeuchtigkeit
        platform: zha
    media_player:
      - entity_id: media_player.wohnzimmer_tv
        name: Fernseher
        platform: androidtv
  Küche:
    switch:
      - entity_id: switch.kueche_geschirrspueler
        name: Geschirrspüler
        platform: homematic
  No Room:                                 # Geräte ohne Bereichszuordnung
    sensor:
      - entity_id: sensor.aussentemperatur
        name: Außentemperatur
        platform: zha
  No Device:                               # Entitäten ohne Gerät (manuelle, virtuelle)
    input_boolean:
      - entity_id: input_boolean.gast_modus
        name: Gastmodus
        platform: input_boolean
```

**Wichtige Anmerkungen:**
- `No Room` = Gerät vorhanden, aber kein Bereich zugeordnet
- `No Device` = Entität ohne physisches Gerät (Helfer, Input-Entitäten, Virtuelle)
- Sortierung: Räume alphabetisch, Domains alphabetisch, Entitäten in Registrierungsreihenfolge
- `platform` ist die Integration, nicht der Gerätetyp

---

## Physische Realität: `core.device_registry.json`

Enthält die rohen HA-internen Gerätedaten — weit mehr als die API zurückgibt.

```json
{
  "data": {
    "devices": [
      {
        "id": "abc123def456",              // Interne UUID
        "name": "Wohnzimmer Sensor",
        "name_by_user": null,              // Überschriebener Name (falls gesetzt)
        "manufacturer": "IKEA of Sweden",  // ← Hardware-Realität
        "model": "TRADFRI motion sensor",  // ← Modell für Latenzen/Eigenschaften
        "hw_version": null,
        "sw_version": "24.4.5",            // ← Firmware-Version
        "via_device_id": "hub789",         // Elterngerät (z.B. Zigbee-Coordinator)
        "area_id": "wohnzimmer_id",        // ← Raumzuordnung (UUID!)
        "config_entries": ["entry_xyz"],
        "connections": [["mac", "AA:BB:CC:DD:EE:FF"]],
        "identifiers": [["zha", "AA:BB:CC:DD:EE:FF"]],
        "disabled_by": null,               // null = aktiv
        "entry_type": null
      }
    ]
  }
}
```

**Für die Agency besonders wertvoll:**
- `manufacturer` + `model` → Geräte-spezifische Eigenschaften nachschlagen (Latenzen, Wake-Up-Zeiten)
- `via_device_id` → Topologie der Funkstrecken rekonstruieren
- `sw_version` → veraltete Firmware erkennen
- `disabled_by` → inaktive Geräte ausfiltern

---

## Logische Ebene: `core.entity_registry.json`

```json
{
  "data": {
    "entities": [
      {
        "id": "entity_uuid_123",
        "entity_id": "light.wohnzimmer_decke",    // Stabiler Identifier
        "name": null,                              // Benutzerdefinierter Name (falls überschrieben)
        "original_name": "Deckenlampe",            // ← Geräteseitiger Name
        "platform": "hue",                         // ← Integration
        "device_id": "abc123def456",               // Verknüpfung zum Gerät
        "area_id": null,                           // Direkte Bereichszuweisung (override)
        "unique_id": "hue_light_42",
        "disabled_by": null,                       // null = aktiv
        "hidden_by": null,                         // null = sichtbar
        "entity_category": null,                   // "config", "diagnostic", oder null
        "icon": null,
        "unit_of_measurement": null,
        "device_class": null
      }
    ]
  }
}
```

**Filterempfehlungen für die Agency:**
```python
# Nur aktive, sichtbare, nicht-diagnostische Entitäten
relevant = [
    e for e in entities
    if e.get('disabled_by') is None
    and e.get('hidden_by') is None
    and e.get('entity_category') is None
]
```

---

## Live-Zustand: `states.json`

Punkt-in-Zeit-Snapshot **aller** Entitätszustände beim Export.

```json
[
  {
    "entity_id": "light.wohnzimmer_decke",
    "state": "on",
    "attributes": {
      "brightness": 180,
      "color_temp": 370,
      "friendly_name": "Deckenlampe",
      "supported_features": 44
    },
    "last_changed": "2026-03-04T13:45:22.123Z",
    "last_updated": "2026-03-04T13:45:22.123Z",
    "context": {"id": "ctx_abc", "parent_id": null, "user_id": null}
  },
  {
    "entity_id": "sensor.wohnzimmer_temperatur",
    "state": "21.4",
    "attributes": {
      "unit_of_measurement": "°C",
      "device_class": "temperature",
      "state_class": "measurement",
      "friendly_name": "Temperatur"
    },
    "last_changed": "2026-03-04T14:22:10.456Z",
    "last_updated": "2026-03-04T14:22:10.456Z"
  }
]
```

**Agency-Nutzung:**
- Initialen Systemzustand für LIA-Kontext laden
- `last_changed` Analyse → inaktive Geräte identifizieren (seit >30 Tagen nicht geändert)
- `attributes.supported_features` → welche Aktionen sind möglich

---

## Systemkonfiguration: `config.json`

```json
{
  "location_name": "Mein Zuhause",
  "latitude": 53.5488,
  "longitude": 9.9872,
  "elevation": 6,
  "unit_system": {
    "length": "km",
    "mass": "kg",
    "pressure": "hPa",
    "temperature": "°C",
    "volume": "L"
  },
  "time_zone": "Europe/Berlin",
  "components": ["automation", "binary_sensor", "cover", "hue", "zha", "homematic", ...],
  "version": "2025.10.4",
  "config_dir": "/config"
}
```

**Agency-Nutzung:**
- `components` → welche Integrationen sind aktiv (für Service-Calls relevant)
- `version` → HA-Version-spezifische API-Unterschiede berücksichtigen
- `time_zone` → Zeitberechnungen in Automationen

---

## Fähigkeiten: `services.json`

Vollständige Liste aller aufrufbaren Services — strukturiert nach Domain.

```json
[
  {
    "domain": "light",
    "services": {
      "turn_on": {
        "name": "Turn on",
        "description": "Turn on one or more lights.",
        "fields": {
          "entity_id": {...},
          "brightness": {
            "description": "Number indicating brightness (0-255)",
            "selector": {"number": {"min": 0, "max": 255}}
          },
          "color_temp": {...},
          "rgb_color": {...}
        }
      },
      "turn_off": {...}
    }
  }
]
```

**Agency-Nutzung:**
- LIA kann prüfen welche Parameter ein Service akzeptiert bevor sie Code generiert
- `selector` Typen geben Constraints vor (min/max, Optionen-Listen, etc.)

---

## Dashboard-Dateien

| Datei | Quelle | Inhalt | Stabilität |
|-------|--------|--------|-----------|
| `dashboards/lovelace_default.json` | `.storage/lovelace` | Vollständige UI-Konfiguration | ✅ Stabil |
| `dashboards/lovelace.*.json` | `.storage/lovelace.*` | Weitere Dashboard-Speicher | ✅ Stabil |
| `dashboards/dashboard_list.json` | Supervisor API | Dashboard-Index mit Metadaten | ✅ Stabil |
| `dashboards/dashboard_*_config.json` | Supervisor API | Pro-Dashboard Konfiguration | ✅ Stabil |
| `dashboards/dashboard_default_config.json` | Supervisor API | Standard-Dashboard via API | ✅ Stabil |
| `dashboards/ui-lovelace.yaml` | Dateisystem | YAML-Modus Dashboard | Nur wenn vorhanden |

---

## Schema-Versionierung

| `schema_version` | Eingeführt in | Änderungen |
|-----------------|---------------|------------|
| `"1"` | v1.1.1 | Initiales versioned schema |

**Regel:** Breaking Changes (Feldumbenennung, Strukturänderung) → `schema_version` erhöhen.  
Non-breaking Changes (neue optionale Felder) → kein Increment.
