# Changelog

## 2026-12-08 — idle sink via Tado timer overlay

- Optional companion automation: when `heatingactive` stays on for **2 min** with no Tado demand, open one room for **1 h** with `tado.set_climate_timer` at **Ist+0.5 K** (floor 20 °C). Schedule restores itself — no manual overlay clear.
- Guards: DHW, defrost, open window, existing overlay, room Ist ≥ 22 °C, same EMS enable switch as the offset bump.
- Example YAML: [`examples/tado-idle-sink-automation.yaml`](examples/tado-idle-sink-automation.yaml). Field notes in the German subpage and feldlog.
- Starts / outdoor chart refreshed through **8 Dec** (partial day) with idle-sink marker.

## 2026-12-07 — experimental subpage and field log

- German page `docs/smarthome/ha/smarte-thermostate.md` for a later slot under the community HA guide. The upstream page is not modified.
- Field log of this installation in `docs/smarthome/ha/feldlog.md`. Helper names on the page stay generic.
- Refreshed starts / outdoor / energy charts and CSVs through **6 Dec 2026** (four weekly buckets).

## 2026-11-30 — idle restore waits for heating off

- Do not drop `hc1_offsettemp` to idle (−5 K) while `heatingactive` is still on
- Tado-off debounce 10 → **20 min** (typical Tado 10-min gaps were killing runs)

## 2026-11-22 — initial public-ready package

- Documented Offset-Bump pattern (Tado demand → `hc1_offsettemp` via EMS-ESP / Home Assistant)
- Added sanitized daily starts / outdoor-temp CSV and weekly energy comparison
- Added SVG charts (starts vs AT, weekly averages)
- Added example YAML (helpers, demand template, stepped write script, bump automation)

### Field timeline (summary)

| When | Change |
|------|--------|
| ~7–13 Nov 2026 | Fixed weather-curve offset (+2…+4); high start counts |
| 14 Nov evening | Offset-Bump enabled |
| 15–16 Nov | Debounce shortened (5→2 min), Ist+2 / cap basis+3, demand ≥20% |
| 15–21 Nov | Avg ~8.4 starts/day vs ~13.1 the week before (refreshed 7 Dec) |
