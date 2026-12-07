# Späterer PR an die Community-Doku

Zielseite, unverändert lassen: <https://bosch-buderus-wp.github.io/docs/smarthome/ha>

Diese Dateien hier sind der Entwurf der Unterseite, nicht der PR.

## Was der PR nicht tut

- `docs/smarthome/ha.md` (oder wie die bestehende Seite im Quellrepo heißt) nicht umschreiben.
- Keine Zahlen dieser Versuchsanlage in die allgemeine EMS-ESP-Anleitung mischen.
- Keine Entitäten dieser Anlage als Vorgabe für andere.

## Was der PR täte

1. Neue Datei, zum Beispiel `docs/smarthome/ha/smarte-thermostate.md`, Inhalt aus diesem Ordner.
2. Sidebar-Eintrag unter der bestehenden HA-Seite, Label etwa „Smarte Thermostate (Experiment)“.
3. Optional ein einzelner Satz auf der bestehenden Seite, der nur verlinkt. Auch den kann man weglassen. Ohne ihn bleibt das Original bytegleich.

Vorschlag für den PR-Text:

```markdown
## Summary

- Add an experimental subpage on driving a weather-compensated Bosch/Buderus
  heat pump from smart radiator valves via the heating-curve offset only.
- Leave the existing Home Assistant guide unchanged.
- Mark the page as a single-installation field report, with generic helper
  names and a separate field log.

## Test plan

- [ ] Sidebar shows the new page under Home Assistant.
- [ ] The existing HA page renders as before.
- [ ] Mermaid diagrams render in the docs build.
- [ ] No entity IDs from the source installation are required to read the page.
```

Quelle der beiden Markdown-Dateien: dieses Repo, `docs/smarthome/ha/`.
