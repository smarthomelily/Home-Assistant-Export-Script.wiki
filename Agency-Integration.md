# 🤖 HA-Lilly-Agency Integration

> **Zielgruppe:** Entwickler der HA-Lilly-Agency.  
> Beschreibt wie das Export-Script als **Chronisten-Modul** in die Agency-Architektur eingebettet wird.

---

## Architekturelle Position

```
┌─────────────────────────────────────────────────┐
│               HA-Lilly-Agency                    │
│                                                  │
│  ┌──────────┐    ┌──────────────────────────┐   │
│  │   LIA    │───▶│   Chronisten-Modul       │   │
│  │ (Agent)  │    │   (Export-Script Output) │   │
│  └──────────┘    └──────────────────────────┘   │
│       │                    │                    │
│       │           ┌────────┴────────┐           │
│       │           │  system_info.md │           │
│       │           │  (Wissens-DB)   │           │
│       │           └─────────────────┘           │
└───────┼─────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────┐
│         Home Assistant OS (Laufzeit)             │
│                                                  │
│  export_ha.sh ──▶ /homeassistant/export/*.zip    │
│                        │                        │
│               ┌────────┴────────────┐           │
│               │ export_info.yaml    │           │
│               │ devices_overview.yaml│           │
│               │ core.*.json         │           │
│               │ states.json         │           │
│               │ dashboards/         │           │
│               │ packages/           │           │
│               └─────────────────────┘           │
└─────────────────────────────────────────────────┘
```

---

## Säulen-Mapping

| Agency-Säule | Export-Datei | Verwendung |
|-------------|-------------|------------|
| **Säule 2: Digitaler Zwilling** | `devices_overview.yaml` | Räumliche Entitäten-Karte als semantischer Layer |
| **Säule 3: Chronist** | `core.device_registry.json` | Hardware-Realität: Hersteller, Modell, Firmware |
| **Säule 3: Chronist** | `export_info.yaml` | system_info.md Metadaten, Timestamps |
| **Säule 1: Hybrid-Autonomie** | `services.json` | LIA weiß welche Aktionen möglich sind |
| **Säule 1: Hybrid-Autonomie** | `automations/` + `packages/` | Bestehende Logik für Analyse und Erweiterung |
| **Säule 4: Guardian** | `schema_version` in export_info | Breaking Changes erkennen bevor Parsing |

---

## Empfohlene Script-Konfiguration für Agency

```bash
# In export_ha.sh — optimiert für Agency-Konsum
USE_AUTOMATIONS_FILE=1
USE_AUTOMATIONS_DIR=1
USE_SCRIPTS_FILE=1
USE_SCRIPTS_DIR=1        # Aktivieren — Agency braucht alle Scripts
USE_SCENES_FILE=1
USE_SCENES_DIR=1         # Aktivieren
USE_PACKAGES_DIR=1
USE_DASHBOARDS=1

BUNDLE_PACKAGES_TOPLEVEL=1   # Aktivieren — LIA kann Bündel als Kontext laden
BUNDLE_OUTPUT_DIR="_bundles"
```

---

## system_info.md befüllen (Säule 3)

Das Export-Script ist die **primäre Datenquelle** für `system_info.md`. Empfohlene Pipeline:

```python
import yaml, json, zipfile
from pathlib import Path

def update_system_info(zip_path: str, system_info_path: str):
    """
    Extrahiert Kerndaten aus dem Export-ZIP und schreibt system_info.md.
    Wird nach jedem Export-Lauf ausgeführt.
    """
    with zipfile.ZipFile(zip_path) as z:
        # Schema prüfen — Pflicht
        info = yaml.safe_load(z.read('export_info.yaml'))
        assert info['schema_version'] == '1', f"Unbekannte schema: {info['schema_version']}"
        
        # Geräte-Übersicht laden
        overview = yaml.safe_load(z.read('devices_overview.yaml'))
        
        # Hardware-Details laden
        devices_raw = json.loads(z.read('core.device_registry.json'))
        devices = {d['id']: d for d in devices_raw['data']['devices']}
        
        # Systemconfig laden
        config = json.loads(z.read('config.json'))

    # system_info.md schreiben
    lines = [
        f"# System Info – {config['location_name']}",
        f"",
        f"**HA Version:** {config['version']}",
        f"**Zeitzone:** {config['time_zone']}",
        f"**Export:** {info['export_timestamp']}",
        f"",
        f"## Statistik",
        f"- Bereiche: {info['statistics']['areas']}",
        f"- Geräte: {info['statistics']['devices']}",
        f"- Entitäten: {info['statistics']['entities']}",
        f"",
        f"## Geräte nach Raum",
    ]
    
    for area, domains in overview['areas'].items():
        lines.append(f"\n### {area}")
        for domain, entities in domains.items():
            for e in entities:
                # Hardware-Details anreichern
                entity_raw = next(
                    (ent for ent in ... if ent['entity_id'] == e['entity_id']), {}
                )
                device = devices.get(entity_raw.get('device_id', ''), {})
                hw_info = ""
                if device.get('manufacturer') and device.get('model'):
                    hw_info = f" [{device['manufacturer']} {device['model']}]"
                
                lines.append(
                    f"- `{e['entity_id']}` – {e['name']}{hw_info}"
                    f" (via {e['platform']})"
                )
    
    Path(system_info_path).write_text('\n'.join(lines), encoding='utf-8')
```

---

## LIA-Kontext aufbauen

Wenn LIA eine Automation generieren soll, empfohlener Kontext-Aufbau:

```python
def build_lia_context(zip_path: str) -> dict:
    """
    Baut den minimalen Kontext für LIA aus einem Export-ZIP.
    Gibt ein Dict zurück das als System-Prompt-Ergänzung dient.
    """
    with zipfile.ZipFile(zip_path) as z:
        info    = yaml.safe_load(z.read('export_info.yaml'))
        overview = yaml.safe_load(z.read('devices_overview.yaml'))
        config  = json.loads(z.read('config.json'))
        services = json.loads(z.read('services.json'))
        
        # Optional: Packages für Konventionen
        bundles = {}
        for fname in info['files_exported']:
            if fname.startswith('_bundles/') and fname.endswith('.yaml'):
                bundles[fname] = yaml.safe_load(z.read(fname))
    
    return {
        'ha_version': config['version'],
        'location': config['location_name'],
        'timezone': config['time_zone'],
        'device_tree': overview['areas'],         # Räumliche Struktur
        'available_services': [                   # Welche Services existieren
            {'domain': s['domain'], 'services': list(s['services'].keys())}
            for s in services
        ],
        'package_bundles': bundles,               # Bestehende Konventionen
        'statistics': info['statistics'],
    }
```

---

## Guardian-Kompatibilität (Säule 4)

Das Script schreibt **nur in** `/homeassistant/export/` — niemals in `/config`.  
Damit ist es von Natur aus Guardian-kompatibel: kein `ha core check` nötig, keine Sandbox-Vorschau, kein Safe-Write-Prozess.

Der Export ist **read-only** aus HA-Sicht. Schreiboperationen zurück nach HA müssen über die Guardian-Pipeline der Agency laufen — das Script ist nur die Leseschicht.

---

## Automatisierung via HA

Das Script kann durch eine HA-Automation getriggert werden und die Agency benachrichtigen:

```yaml
alias: "Export + Agency Update"
trigger:
  - platform: time
    at: "03:00:00"
action:
  - service: shell_command.export_ha
  - delay: "00:00:30"  # Warten bis ZIP fertig
  - service: rest_command.notify_agency_new_export
    data:
      zip_path: "/homeassistant/export/{{ now().strftime('%Y-%m-%d') }}"
```

---

## Versionsstrategie

| Ebene | Versioniert durch | Breaking Change Erkennung |
|-------|------------------|--------------------------|
| Script-Logik | `script_version` in export_info.yaml | Informativ |
| Export-Schema | `schema_version` in export_info.yaml | **Prüfe das immer** |
| HA-Datenformat | `version` in config.json | HA-intern, selten breaking |

**Empfehlung:** Die Agency sollte `schema_version` bei jedem Export-Konsum prüfen und bei unbekannter Version einen Warning-Log schreiben statt stillschweigend falsch zu parsen.
