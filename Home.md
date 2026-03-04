# 📖 Home Assistant Export Script – Wiki

> **Dieses Wiki gilt für zwei Zielgruppen:**
> - 👤 **Nutzer** — die das Script standalone einsetzen
> - 🤖 **HA-Lilly-Agency Entwickler** — die den Export als Datenquelle integrieren

---

## Navigation

| Seite | Für wen | Kurzbeschreibung |
|-------|---------|-----------------|
| [[Was-ist-das-Script]] | 👤 Nutzer | Problem & Lösung, Anwendungsfälle |
| [[Quickstart]] | 👤 Nutzer | In 3 Schritten zum ersten Export |
| [[Alle-Fähigkeiten]] | 👤 + 🤖 | Alle Features inkl. versteckter |
| [[Konfiguration]] | 👤 + 🤖 | Alle Schalter & Variablen |
| [[Export-Format-Referenz]] | 🤖 Entwickler | Datei-für-Datei Referenz mit Beispielen |
| [[Agency-Integration]] | 🤖 Entwickler | HA-Lilly-Agency Anbindung |
| [[Architektur-und-Interna]] | 🤖 Entwickler | Script-Interna, Ausführungsreihenfolge |
| [[Automatisierungs-Rezepte]] | 👤 Nutzer | 7 praktische Rezepte für den Alltag |

---

## Kurz erklärt

Du führst ein Script aus. Du bekommst eine ZIP. Die ZIP enthält alles was in deinem Home Assistant steckt — lesbar, strukturiert, versionierbar.

```
/homeassistant/export/
├── MeinHaus_2026-03-04_14-30-00.zip   ← Heute
└── archive/
    └── MeinHaus_2026-03-03_03-00-00.zip  ← Gestern (automatisch archiviert)
```

**Für Nutzer:** ZIP öffnen → `README.md` → alle Geräte nach Raum. Fertig.

**Für die Agency:** `export_info.yaml` ist der maschinenlesbare Einstiegspunkt mit `schema_version` — stabil und versioniert.

---

## Links

- [📦 Repository](https://github.com/smarthomelily/Home-Assistant-Export-Script)
- [📜 CHANGELOG](https://github.com/smarthomelily/Home-Assistant-Export-Script/blob/main/CHANGELOG.md)
- [📐 CONTRACT](https://github.com/smarthomelily/Home-Assistant-Export-Script/blob/main/CONTRACT.md)
- [🚀 Releases](https://github.com/smarthomelily/Home-Assistant-Export-Script/releases)
