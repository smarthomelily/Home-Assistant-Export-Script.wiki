# 🏗️ Architektur & Interna

> Vollständige technische Beschreibung des Script-Internals für Entwickler.

---

## Ausführungsreihenfolge

```
START
  │
  ├─ 0. Self-Healing: CRLF-Check + ggf. exec() Neustart
  │
  ├─ 1. Voraussetzungen prüfen
  │     TOKEN gesetzt? curl vorhanden? python3 vorhanden? PyYAML installiert?
  │
  ├─ 2. Export-Verzeichnis vorbereiten
  │     LOCATION_NAME via API holen → sanitizen → TIMESTAMP → EXPORT_DIR
  │     archive_old_zips() → alte ZIPs nach archive/
  │
  ├─ 3. Registry-Dateien kopieren
  │     .storage/core.entity_registry → EXPORT_DIR/core.entity_registry.json
  │     .storage/core.device_registry → EXPORT_DIR/core.device_registry.json
  │     .storage/core.area_registry   → EXPORT_DIR/core.area_registry.json
  │
  ├─ 4. API-Daten holen
  │     /api/states   → states.json
  │     /api/config   → config.json
  │     /api/services → services.json
  │
  ├─ 5. Konfigurationsdateien kopieren
  │     configuration.yaml, automations.yaml, scripts.yaml, scenes.yaml
  │     (jeweils gesteuert durch USE_* Schalter)
  │
  ├─ 6. Dashboards exportieren [USE_DASHBOARDS=1]
  │     .storage/lovelace*    → dashboards/ (Storage-Quelle)
  │     /api/lovelace/*       → dashboards/ (API-Quelle)
  │     ui-lovelace.yaml      → dashboards/ (YAML-Modus)
  │
  ├─ 7. Ordner-Exporte [USE_*_DIR Schalter]
  │     automations/ → EXPORT_DIR/automations/ (rekursiv)
  │     scripts/     → EXPORT_DIR/scripts/     (rekursiv)
  │     scenes/      → EXPORT_DIR/scenes/      (rekursiv)
  │     packages/    → EXPORT_DIR/packages/    (rekursiv)
  │     [optional]   → _bundles/               (BUNDLE_PACKAGES_TOPLEVEL)
  │
  ├─ 8. Python-Übersichten (inline heredoc)
  │     cd "$EXPORT_DIR"
  │     python3 << 'PYTHON_SCRIPT'
  │       Liest: core.*.json
  │       Schreibt: devices_overview.yaml, README.md,
  │                 devices_list.txt, export_info.yaml
  │     PYTHON_SCRIPT
  │
  ├─ 9. ZIP erstellen + verifizieren
  │     cd "$EXPORT_BASE_DIR"
  │     zip -r -q "$ZIP_NAME" "$(basename "$EXPORT_DIR")"
  │     [ -f "$ZIP_NAME" ] oder exit 1
  │
  ├─ 10. Temporäre Dateien löschen
  │      rm -rf "$EXPORT_DIR"
  │
  └─ ENDE
```

---

## Self-Healing Mechanismus

```bash
SCRIPT_PATH="${BASH_SOURCE[0]}"
if file "$SCRIPT_PATH" 2>/dev/null | grep -q "CRLF"; then
    sed -i 's/\r$//' "$SCRIPT_PATH" 2>/dev/null
    exec "$SCRIPT_PATH" "$@"   # ← Neustart mit gleichen Argumenten
    exit 0
fi
```

**Warum `exec` statt normaler Rekursion:**  
`exec` ersetzt den aktuellen Prozess — kein Fork, keine verschachtelten Shells. Der neue Prozess erbt stdin/stdout/stderr und alle Argumente (`$@`). Für zukünftige CLI-Argumente ist das kritisch.

**Warum `${BASH_SOURCE[0]}` statt `$0`:**  
`$0` kann vom Aufrufer überschrieben werden. `${BASH_SOURCE[0]}` ist immer der physische Pfad des Scripts — auch wenn es via `source` oder als Subshell aufgerufen wird.

---

## API-Endpunkt: Supervisor vs. Core

Das Script nutzt `http://supervisor/core/api` — nicht die externe HA-API.

```bash
HA_API="http://supervisor/core/api"
```

Das ist der **interne Supervisor-Proxy** — nur erreichbar innerhalb des HAOS-Netzwerks.  
Vorteile gegenüber `http://homeassistant:8123/api`:
- Kein Port-Forwarding nötig
- Funktioniert auch wenn der externe Port deaktiviert ist
- Token-Authentifizierung identisch

---

## Python-Heredoc Pattern

Das Python-Script wird als Bash-Heredoc inline ausgeführt:

```bash
cd "$EXPORT_DIR" || exit 1
python3 << 'PYTHON_SCRIPT'
import json, yaml
# ...
PYTHON_SCRIPT
```

**Kritischer Punkt: `cd "$EXPORT_DIR"` vor dem Python-Block**  
Das Python-Script öffnet Dateien mit relativen Pfaden (`open('core.entity_registry.json')`).  
Ohne `cd` würden `FileNotFoundError` auftreten. Das war der Bug in v1.0 — ein doppelter Python-Block der *vor* dem `cd` lief.

**Warum Heredoc statt externe Datei:**  
Das Script soll als einzelne Datei deploybar sein — keine `requirements.txt`, keine `scripts/` Ordner. Alles in einer Datei.

**Warum einfaches Anführungszeichen bei `'PYTHON_SCRIPT'`:**  
`<< 'PYTHON_SCRIPT'` (mit Quotes) deaktiviert Variable-Expansion im Heredoc.  
`<< PYTHON_SCRIPT` (ohne Quotes) würde `$variables` im Python-Code als Bash-Variablen interpretieren — ein subtiler Bug-Vektor.

---

## Bereichs-Auflösung im Python-Block

Das ist der semantisch komplexeste Teil:

```python
# Drei Registries laden
entities = json.load(f)['data']['entities']    # Liste der Entitäten
devices  = json.load(f)['data']['devices']     # Liste der Geräte
areas    = json.load(f)['data']['areas']       # Liste der Bereiche

# Lookup-Maps bauen (O(1) statt O(n) pro Lookup)
area_map   = {area['id']:   area['name'] for area in areas}
device_map = {device['id']: device       for device in devices}

# Drei-stufige Auflösung pro Entität
for entity in entities:
    device_id = entity.get('device_id')
    
    if device_id and device_id in device_map:
        device  = device_map[device_id]
        area_id = device.get('area_id')
        area_name = area_map.get(area_id, 'No Room')  # Kein Bereich → "No Room"
    else:
        area_name = 'No Device'                        # Kein Gerät → "No Device"
```

**Warum nicht `entity.area_id` direkt nutzen?**  
Entitäten können einen direkten `area_id` Override haben — aber das ist selten und bedeutet die Entität ist manuell einem anderen Raum als ihr Gerät zugeordnet. Das Script folgt der Gerätezuordnung (physisch korrekt), nicht dem Entitäts-Override. Für die Agency ist die physische Realität wichtiger.

---

## archive_old_zips: nullglob Detail

```bash
archive_old_zips() {
    mkdir -p "$ARCHIVE_DIR"
    shopt -s nullglob          # ← Kritisch
    local moved=0
    for z in "$EXPORT_BASE_DIR"/*.zip; do
        mv -f "$z" "$ARCHIVE_DIR"/ && moved=$((moved+1))
    done
    shopt -u nullglob          # ← Wieder deaktivieren
}
```

Ohne `shopt -s nullglob`: Wenn keine ZIPs vorhanden sind, iteriert die Shell über den Literal-String `"*.zip"` — `mv` würde versuchen eine Datei namens `*.zip` zu verschieben → Fehler.

Mit `nullglob`: Leeres Glob-Pattern expandiert zu leerer Liste → Loop wird nicht ausgeführt.

`shopt -u nullglob` danach ist wichtig — andere Teile des Scripts könnten von Glob-Expansion abhängen.

---

## ZIP-Strategie: Sicherheitsnetz

```bash
cd "$EXPORT_BASE_DIR" || exit 1      # cd mit Fehlerprüfung
zip -r -q "$ZIP_NAME" "$(basename "$EXPORT_DIR")"

if [ -f "$ZIP_NAME" ]; then
    ZIP_SIZE=$(du -h "$ZIP_NAME" | cut -f1)
    print_success "ZIP created: $ZIP_NAME ($ZIP_SIZE)"
else
    print_error "ZIP could not be created!"
    exit 1                            # EXPORT_DIR bleibt erhalten bei Fehler!
fi

# NUR wenn ZIP verifiziert:
rm -rf "$EXPORT_DIR"
```

**Datensicherheit:** Wenn zip fehlschlägt (Platz voll, Berechtigungen), bleibt `EXPORT_DIR` mit allen exportierten Dateien erhalten. Kein Datenverlust.

---

## Erweiterungspunkte für die Agency

Stellen im Script die für Agency-Integration relevant sind:

1. **Nach `archive_old_zips()`** — Hook für Agency-Benachrichtigung "Export gestartet"
2. **Nach dem Python-Block** — Hook für Intermediate-Data-Processing (z.B. system_info.md Update vor ZIP)
3. **Nach ZIP-Verifikation, vor `rm -rf`** — Hook für Agency-Upload des Exports
4. **Am Ende** — Hook für Agency-Benachrichtigung "Export fertig, ZIP bereit"

Diese Hooks können als optionale `if [ -f "/homeassistant/agency_hooks.sh" ]` Blöcke implementiert werden — ohne die Standalone-Nutzbarkeit zu beeinträchtigen.

---

## Bekannte Limitierungen

| Limitation | Begründung | Workaround |
|-----------|-----------|------------|
| Keine HA-Backup-DB | SQLite-Recorder DB nicht exportiert (zu groß, binär) | `ha backup create` für DB |
| Keine Add-on Daten | Add-ons laufen in eigenen Containern | Add-on-spezifische Backup-Tools |
| Kein Live-Restore | Nur Export, kein Import | Manuelle Wiederherstellung aus YAML |
| Python inline | Kein separates Skript, kein Testing | Unit-Tests in separater Test-Datei |
| Single-Thread | Alle Operationen sequenziell | Für HAOS-Einsatz ausreichend |
