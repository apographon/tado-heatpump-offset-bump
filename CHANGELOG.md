# Changelog

## 2026-12-18 — anti short-cycle: offset reset, no lower while heating, tighter buffer

Field analysis of **17 Dec 2026** (8 starts, median ~36 min): hot idle restart at 02:32 (VL only 49→46 °C before restart while offset still ~+5), bump/raise fighting (0↔2↔5), afternoon double-starts with high start VL.

Live changes (HA):

1. **Offset reset on heating off** — new automation stamps `heizung_letzter_stopp` and steps offset down to demand basis (0 / −1) or idle (−5). Never leave raise values (+1…+5) after stop (fixes Soll−2 restart into still-hot water).
2. **Offset bump while heating: only raise** — `ziel = max(bump, offset_now)`; when heating is off, Ist+2 raise only after `heizung_min_pause_minuten` (default **45**), otherwise basis only. New trigger: heating on for 30 s with demand.
3. **Offset raise debounce 45 s → 20 s** while living buffer + VL near stop.
4. **Living buffer harder** — need debounce 2→**1 min**; escalate age 15→**5 min**.

Not changed: `hppumpmode` stays **auto** (continuous pump still deferred).

Examples: reset automation, pause helpers, bump/raise/buffer YAML updated. README + feldlog notes.

## 2026-12-13 — living buffer Cap 22 + offset raise 45 s + demand basis 0 K

- **Living-room buffer** replaces idle-sink + foreign-demand boost: open living via `tado.set_climate_timer` (75 min) at schedule snapshot **S0 + delta** (1.0 → 1.5), comfort **cap 22 °C** (no ratchet to `max_temp`). Triggers: heating + idle / only small rooms / living valve &lt; 20%.
- **Offset raise** companion: while buffer active and Ist-VL ≥ Soll-VL + 2 K for **45 s**, raise `hc1_offsettemp` so Soll ≈ Ist − 1 K (cap `offset_with_demand` + 5).
- Low demand basis **−3 → 0 K** (cap +3 K). Idle −5 K and high-setpoint −1 K unchanged.
- Examples: `living-buffer-*.yaml`; older idle-sink / foreign-boost marked superseded. README + feldlog updated.

## 2026-12-09 — living-room +1 K on foreign demand

- Optional companion: when any **non-living** room has valve opening **> 0%** for **2 min**, raise the living-room setpoint by **+1 K** for **1 h** via `tado.set_climate_timer` (even if an overlay already exists).
- Snapshot helpers store prior Soll / overlay / termination. On overlay end: restore prior Soll only if overlap proxy \(O_0 \land |S_1-S_0|>0.05\) — `MANUAL` or `NEXT_TIME_BLOCK`. HA does not expose overlay end time (`projectedExpiry`).
- Examples: foreign-demand template, boost helpers, boost + restore automations. README + German subpage + feldlog updated.

## 2026-12-08 — docs aligned with live three-tier bump + idle sink

- English README brought in line with the live trial: idle **−5 K**, low demand **−3 K**, high setpoint **−1 K** (Soll > 21 °C), plus optional idle-sink timer.
- Examples updated: helpers, high-setpoint template, offset-bump automation with high tier; idle-sink example already present.
- Field charts/CSVs refreshed through **8 Dec 2026**; weekly bucket **6–8 Dec**; November gas-vs-WP energy chart added.
- German overview flowchart now includes the idle-sink path.

## 2026-12-08 — idle sink via Tado timer overlay

- Optional companion automation: when `heatingactive` stays on for **2 min** with no Tado demand, open one room for **1 h** with `tado.set_climate_timer` at **Ist+0.5 K** (floor 20 °C). Schedule restores itself — no manual overlay clear.
- Guards: DHW, defrost, open window, existing overlay, room Ist ≥ 22 °C, same EMS enable switch as the offset bump.
- Example YAML: [`examples/tado-idle-sink-automation.yaml`](examples/tado-idle-sink-automation.yaml). Field notes in the German subpage and feldlog.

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
| 14 Nov evening | Offset-Bump enabled (idle −5 / demand 0) |
| 15–16 Nov | Debounce shortened (5→2 min), Ist+2 / cap basis+3, demand ≥20% |
| 15–21 Nov | Avg ~8.4 starts/day vs ~13.1 the week before |
| 30 Nov | Idle restore only after 20 min without demand **and** heating off |
| 5 Dec ~15:52 | Demand basis **0 → −3 K** (cap 0 K) |
| 7 Dec ~08:07 | High-setpoint basis **−1 K** when requesting Soll > 21 °C |
| 8 Dec ~09:55 | Idle-sink `tado.set_climate_timer` 1 h on living room |
| 9 Dec ~07:08 | Foreign-demand living +1 K / 1 h + overlap restore |
| 12–13 Dec | Living buffer (S0+delta Cap 22 / 75 min) + offset raise 45 s |
| 13 Dec ~afternoon | Demand basis **−3 → 0 K**; Cap22 + 45 s raise live |
| 18 Dec ~11:35 | Offset reset on stop; bump never lowers while heating; pause 45 min; raise 20 s; buffer 1/5 min |
