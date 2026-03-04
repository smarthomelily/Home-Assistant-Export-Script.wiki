# 🧩 Automatisierungs-Rezepte

Praktische Anwendungsfälle für das Export-Script im Alltag.

---

## Rezept 1: Tägliches automatisches Backup

**Ziel:** Script läuft jeden Tag um 3 Uhr morgens automatisch.

**configuration.yaml:**
```yaml
shell_command:
  ha_export: "/homeassistant/export_ha.sh"
```

**automations.yaml:**
```yaml
- alias: "Täglicher HA Export"
  id: "daily_ha_export"
  trigger:
    - platform: time
      at: "03:00:00"
  condition: []
  action:
    - service: shell_command.ha_export
  mode: single
```

---

## Rezept 2: Export vor HA-Updates

**Ziel:** Automatisch exportieren wenn ein HA Core Update verfügbar ist.

```yaml
- alias: "Export vor HA Update"
  id: "export_before_update"
  trigger:
    - platform: state
      entity_id: update.home_assistant_core_update
      to: "on"
  action:
    - service: shell_command.ha_export
    - service: notify.notify
      data:
        title: "HA Export erstellt"
        message: "Backup vor Update wurde erstellt. Update kann gestartet werden."
```

---

## Rezept 3: Export bei Schaltflächen-Druck

**Ziel:** Manuellen Export per Dashboard-Button auslösen.

**In der Lovelace-Konfiguration:**
```yaml
type: button
name: HA Konfiguration exportieren
icon: mdi:database-export
tap_action:
  action: call-service
  service: shell_command.ha_export
```

**Feedback mit Benachrichtigung:**
```yaml
- alias: "Manueller Export mit Bestätigung"
  trigger:
    - platform: state
      entity_id: input_button.export_trigger
  action:
    - service: shell_command.ha_export
    - service: notify.mobile_app_mein_telefon
      data:
        title: "✅ Export abgeschlossen"
        message: "Konfiguration wurde nach /homeassistant/export/ exportiert"
```

---

## Rezept 4: Export-Status als Sensor

**Ziel:** Letzten Export-Zeitpunkt in HA als Sensor anzeigen.

Das Script erzeugt eine Datei mit Zeitstempel-Namen. Einen File-Sensor darauf zeigen:

**configuration.yaml:**
```yaml
sensor:
  - platform: command_line
    name: "Letzter HA Export"
    command: "ls -t /homeassistant/export/*.zip 2>/dev/null | head -1 | xargs basename 2>/dev/null || echo 'Kein Export'"
    scan_interval: 3600
```

---

## Rezept 5: Export in Git einchecken

**Ziel:** Konfigurationsänderungen über Zeit verfolgen.

**Workflow (manuell oder als Cron):**
```bash
# Auf einem Linux-PC oder NAS mit Samba-Zugriff
cd /mnt/homeassistant/export/

# Neueste ZIP entpacken
LATEST=$(ls -t *.zip | head -1)
unzip -o "$LATEST" -d ./current/

# In Git einchecken
cd current/
git add -A
git commit -m "HA Export $(date '+%Y-%m-%d %H:%M')"
git push
```

**Was du damit bekommst:**
- `git log` zeigt wann du was geändert hast
- `git diff` zeigt genau welche Entitäten dazugekommen sind
- `git blame` zeigt wann eine Automation zuletzt geändert wurde

---

## Rezept 6: Export auf NAS kopieren

```yaml
- alias: "Export auf NAS kopieren"
  trigger:
    - platform: time
      at: "03:30:00"  # 30 Min nach Export
  action:
    - service: shell_command.copy_export_to_nas
```

**configuration.yaml:**
```yaml
shell_command:
  copy_export_to_nas: >
    scp -i /homeassistant/.ssh/id_rsa
    $(ls -t /homeassistant/export/*.zip | head -1)
    nas_user@192.168.1.100:/backups/homeassistant/
```

---

## Rezept 7: Disk-Space-Alert

**Ziel:** Warnung wenn der Export-Ordner zu groß wird.

```yaml
- alias: "Export Ordner zu groß"
  trigger:
    - platform: template
      value_template: >
        {{ states('sensor.export_folder_size_mb') | float > 500 }}
  action:
    - service: notify.notify
      data:
        title: "⚠️ Export-Ordner voll"
        message: "Export-Ordner ist über 500MB. Alte Backups in /export/archive/ prüfen."
```

**configuration.yaml Sensor dazu:**
```yaml
sensor:
  - platform: command_line
    name: "Export Folder Size MB"
    command: "du -sm /homeassistant/export/ 2>/dev/null | cut -f1"
    unit_of_measurement: "MB"
    scan_interval: 3600
```
