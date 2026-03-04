# ⚙️ Konfiguration & Schalter

Alle konfigurierbaren Optionen befinden sich am **Anfang des Scripts** — nur dort muss man etwas ändern.

---

## Token (Pflicht)

```bash
TOKEN="INSERT_YOUR_TOKEN_HERE"
```

**Erstellen:**  
`Einstellungen → Personen → [Dein Profil] → Sicherheit → Langlebige Zugriffstoken`

Der Token wird für die HA Supervisor API benötigt. Er wird **nicht** in der ZIP gespeichert.

---

## Verzeichnisse (normalerweise nicht ändern)

```bash
HA_CONFIG_DIR="/homeassistant"       # Wurzel der HA-Konfiguration
EXPORT_BASE_DIR="$HA_CONFIG_DIR/export"  # Wo ZIPs landen
ARCHIVE_DIR="$EXPORT_BASE_DIR/archive"  # Wo alte ZIPs archiviert werden
```

**Wann ändern?** Nur wenn du HAOS nicht auf dem Standardpfad betreibst (sehr selten).

---

## Feature-Schalter

```bash
# 1 = aktiv, 0 = deaktiviert
USE_AUTOMATIONS_FILE=1   # automations.yaml exportieren
USE_AUTOMATIONS_DIR=1    # automations/ Ordner rekursiv
USE_SCRIPTS_FILE=1       # scripts.yaml exportieren
USE_SCRIPTS_DIR=0        # scripts/ Ordner (default aus — aktivieren wenn Ordner genutzt)
USE_SCENES_FILE=1        # scenes.yaml exportieren
USE_SCENES_DIR=0         # scenes/ Ordner (default aus)
USE_PACKAGES_DIR=1       # packages/ Ordner rekursiv
USE_DASHBOARDS=1         # Lovelace Dashboards exportieren
```

### Empfehlungen nach Setup-Typ

| Setup | Empfohlene Einstellungen |
|-------|--------------------------|
| Standard (alles in einzelnen Dateien) | Defaults — alles passt |
| Package-heavy (Simon42-Stil) | `USE_PACKAGES_DIR=1`, `BUNDLE_PACKAGES_TOPLEVEL=1` |
| Ordner-Automationen | `USE_AUTOMATIONS_DIR=1`, `USE_AUTOMATIONS_FILE=0` |
| Ordner-Scripts | `USE_SCRIPTS_DIR=1` aktivieren |
| Reine YAML-Dashboards | `USE_DASHBOARDS=1` bleibt, `ui-lovelace.yaml` wird automatisch gefunden |

---

## Package-Bündelung

```bash
BUNDLE_PACKAGES_TOPLEVEL=0   # 0 = aus, 1 = an
BUNDLE_OUTPUT_DIR=""         # Leer = Export-Root; z.B. "_bundles" für Unterordner
```

**Was es macht:**  
Jeden Top-Level-Unterordner in `packages/` zu einer einzigen YAML-Datei zusammenfassen.

**Beispiel mit `BUNDLE_OUTPUT_DIR="_bundles"`:**
```
export/
├── packages/             ← Einzeldateien (immer)
│   ├── 10_climate/
│   │   └── heizung.yaml
│   └── 20_lights/
│       └── licht.yaml
└── _bundles/             ← Bündel (zusätzlich)
    ├── 10_climate.yaml   ← heizung.yaml + weitere
    └── 20_lights.yaml    ← licht.yaml + weitere
```

**Empfehlung für HA-Lilly-Agency:** `BUNDLE_PACKAGES_TOPLEVEL=1`, `BUNDLE_OUTPUT_DIR="_bundles"` — LIA kann das gebündelte YAML direkt als Kontext laden, ohne viele kleine Dateien einzeln zu öffnen.

---

## Vollständige Konfigurationsreferenz

| Variable | Default | Beschreibung |
|----------|---------|--------------|
| `TOKEN` | *(Pflicht)* | Long-Lived Access Token |
| `HA_CONFIG_DIR` | `/homeassistant` | HA Konfigurationsverzeichnis |
| `EXPORT_BASE_DIR` | `…/export` | ZIP-Ausgabeordner |
| `ARCHIVE_DIR` | `…/export/archive` | Archivordner für alte ZIPs |
| `USE_AUTOMATIONS_FILE` | `1` | `automations.yaml` exportieren |
| `USE_AUTOMATIONS_DIR` | `1` | `automations/` Ordner exportieren |
| `USE_SCRIPTS_FILE` | `1` | `scripts.yaml` exportieren |
| `USE_SCRIPTS_DIR` | `0` | `scripts/` Ordner exportieren |
| `USE_SCENES_FILE` | `1` | `scenes.yaml` exportieren |
| `USE_SCENES_DIR` | `0` | `scenes/` Ordner exportieren |
| `USE_PACKAGES_DIR` | `1` | `packages/` Ordner exportieren |
| `USE_DASHBOARDS` | `1` | Lovelace Dashboards exportieren |
| `BUNDLE_PACKAGES_TOPLEVEL` | `0` | Package-Bündelung aktivieren |
| `BUNDLE_OUTPUT_DIR` | `""` | Ausgabeordner für Bündel |
