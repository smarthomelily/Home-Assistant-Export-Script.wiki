# 🚀 Schnellstart

**Ziel:** Script installieren und ersten Export in unter 5 Minuten erstellen.

---

## Schritt 1 – Long-Lived Access Token erstellen

1. Home Assistant öffnen → **Einstellungen** → **Personen**
2. Deinen Nutzer anklicken → Reiter **Sicherheit**
3. Ganz unten: **Langlebige Zugriffstoken** → **Token erstellen**
4. Namen vergeben (z.B. `export-script`) → **OK**
5. Den Token **sofort kopieren** — er wird nur einmal angezeigt

---

## Schritt 2 – Script hochladen

**Option A: File Editor Add-on (empfohlen)**
1. File Editor öffnen
2. Zur Wurzel `/homeassistant/` navigieren
3. Neue Datei `export_ha.sh` erstellen
4. Inhalt aus GitHub einfügen
5. Deinen Token in Zeile 47 eintragen: `TOKEN="dein-token-hier"`
6. Speichern

**Option B: SSH Terminal**
```bash
nano /homeassistant/export_ha.sh
# Inhalt einfügen, TOKEN in Zeile 47 eintragen
# Ctrl+X → Y → Enter
```

---

## Schritt 3 – Ausführen

In **Advanced SSH & Web Terminal**:

```bash
# Erster Start (behebt Windows-Zeilenumbrüche + macht ausführbar)
sed -i 's/\r$//' /homeassistant/export_ha.sh && chmod +x /homeassistant/export_ha.sh && /homeassistant/export_ha.sh
```

Ab dem zweiten Mal reicht:
```bash
/homeassistant/export_ha.sh
```

---

## Schritt 4 – Ergebnis finden

Das Script gibt am Ende aus wo die ZIP liegt:
```
==========================================
Export successfully completed!
==========================================
File: /homeassistant/export/MeinHaus_2026-03-04_14-30-00.zip
Size: 3.2M
```

ZIP herunterladen über:
- **File Editor**: `/homeassistant/export/` → Datei anklicken → Download
- **Samba/SMB**: `\\homeassistant\config\export\`
- **SSH/SCP**: `scp root@homeassistant:/homeassistant/export/*.zip ./`

---

## Was passiert beim Ausführen?

```
[INFO] Checking prerequisites...
[INFO] Creating export directory: /homeassistant/export/MeinHaus_2026-03-04_14-30-00
[INFO] Archived 1 old ZIP(s) → /homeassistant/export/archive    ← Alte ZIPs werden gesichert
[INFO] Exporting registry files...
[OK]   Copied: core.entity_registry
[OK]   Copied: core.device_registry
[OK]   Copied: core.area_registry
[INFO] Exporting API data...
[OK]   API states exported                                       ← Aktueller Zustand aller Geräte
[OK]   API config exported
[OK]   API services exported
[INFO] Exporting configuration files...
[OK]   Copied: configuration.yaml
[OK]   Copied: automations.yaml
[INFO] Exporting dashboards (Lovelace)...
[OK]   Copied: lovelace (default dashboard)
[OK]   API dashboard list exported
[INFO] Exporting packages from /homeassistant/packages...
[OK]   Copied: packages/10_climate/heizung.yaml
[INFO] Creating overviews...
[INFO] Creating ZIP archive...
[OK]   ZIP created: MeinHaus_2026-03-04_14-30-00.zip (3.2M)
[INFO] Cleaning up temporary files...
==========================================
Export successfully completed!
==========================================
```

---

## Automatisch ausführen (optional)

Automation in HA anlegen die das Script täglich um 3 Uhr nachts ausführt:

```yaml
alias: "Täglicher HA Export"
trigger:
  - platform: time
    at: "03:00:00"
action:
  - service: shell_command.export_ha
```

Und in `configuration.yaml`:
```yaml
shell_command:
  export_ha: "/homeassistant/export_ha.sh"
```

> **Hinweis:** `shell_command` läuft unter dem HA-Nutzer — der hat Zugriff auf `/homeassistant/`.
