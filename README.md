# Tado ↔ Heat Pump Offset-Bump (EMS-ESP)

> Repository name: **`tado-heatpump-offset-bump`** (preferred over “Tado-Heatpump-Integration” — this is a control pattern + field notes, not an HA custom component.)

**Bridge real radiator demand (Tado valves) into a weather-compensated heat pump that has no room unit**, by shifting only the heating-curve offset (`hc1_offsettemp`) via Home Assistant + EMS-ESP.

This is **not** a Home Assistant custom integration package. It is a documented control pattern: helpers, an offset-bump automation (with an optional high-setpoint tier), a stepped write script, living-room buffer + offset-raise companions, and measured results.

| | |
|---|---|
| Heat pump class | Air-to-water, Bosch/Buderus family (tested on CS5800i-class) |
| Gateway | [EMS-ESP](https://emsesp.org/) |
| Room valves | Tado (cloud) |
| Orchestration | Home Assistant |
| Status | Field-tested Nov–Dec 2026; public repo |

---

## Problem

With room control type set to `aus` (no Bosch room thermostat), the heat pump follows the outdoor-temperature curve only. Tado opens/closes radiators, but the HP **does not see** that demand.

When valves are closed, flow temperature at the unit still cools toward the hysteresis restart threshold (documented Bosch behaviour: stop when actual ≥ target **+4 K**, restart when actual ≤ target **−2 K**). That produces short compressor cycles into standing water — more starts, lower efficiency, little useful heat.

Hard “stop” levers such as setting HK1 mode to `aus` were tried and **rejected**: boiler `selflowtemp` jumped to **75 °C**.

## Idea

Use **`hc1_offsettemp`** as the only EMS write lever, with three bases in the live trial:

| Situation | Basis | Cap (basis + 3) |
|-----------|------:|----------------:|
| No Tado demand | **−5 K** (EMS floor) | −5 K |
| Demand, all requesting setpoints ≤ 21 °C | **0 K** (since 13 Dec 2026) | **+3 K** |
| Demand and at least one requesting setpoint **> 21 °C** | **−1 K** | **+2 K** |

On top of the chosen basis, the bump may raise offset so target flow sits ~**2 K** above actual flow, but not above the cap. Writes are **stepped ±5 K** because EMS silently drops large jumps and illegal values.

**Living-room buffer** (replaces idle-sink + foreign-demand boost): while heating with idle / small-room / living valve &lt; 20%, open living via `tado.set_climate_timer` at **schedule snapshot + delta** (1.0 → 1.5 K), comfort **cap 22 °C**, timer **75 min**. While buffer active, hold EMS offset ≥ `offset_with_demand`. Companion **offset raise**: if Ist-VL ≥ Soll-VL + 2 K for **45 s**, raise offset so Soll ≈ Ist − 1 K (cap basis + 5).

```mermaid
flowchart LR
  Tado["Tado valve %"] --> Need{"any valve ≥ 20%?"}
  Need -->|no 20 min and heating off| Idle["offset = −5 K"]
  Need -->|yes 2 min| Tier{"requesting setpoint > 21 °C?"}
  Tier -->|no| Low["basis 0 K\nup to Ist+2 / cap +3"]
  Tier -->|yes| High["basis −1 K\nup to Ist+2 / cap +2"]
  Idle --> EMS["hc1_offsettemp via EMS-ESP"]
  Low --> EMS
  High --> EMS
  EMS --> Curve["weather curve → target flow"]
  Curve --> HP["compressor hysteresis ±4 / −2"]
  HP -->|idle / small / living closed| Buf["living buffer\nS0+delta Cap 22 / 75 min"]
  Buf -->|valve opens| Need
  Buf -->|Ist ≥ Soll+2 45s| Raise["offset raise\nSoll ≈ Ist−1 / cap basis+5"]
  Raise --> EMS
  Buf -->|timer end + overlap| Restore["prior Soll MANUAL / NEXT_TIME_BLOCK"]
```

## What you need

- EMS-ESP exposing `number.…_hc1_offsettemp` (name may vary by board/firmware).
- Home Assistant with the official **Tado** integration (cloud polling; expect ~5 minutes lag, sometimes worse).
- Tado entities `sensor.*_heating` (valve opening %) and climate entities for setpoints / timer overlay.
- Willingness to accept weather-curve heating; this pattern does **not** turn the HP into a pure room thermostat.

## Configuration (reference)

### Helpers

| Helper | Role | Live trial values |
|--------|------|------------------:|
| `input_number.…_ohne_bedarf` / `offset_without_demand` | Idle offset | **−5 K** (EMS floor) |
| `input_number.…_mit_bedarf` / `offset_with_demand` | Low demand basis | **0 K** (since 13 Dec 2026; was −3) |
| `input_number.…_mit_bedarf_hoch` / `offset_with_high_setpoint` | High demand basis | **−1 K** (since 7 Dec 2026) |
| `input_number.…_offset_default` | Restore when kill switch off | **0 K** |
| `input_boolean.…_kill_switch` / EMS enable | Enable dynamic control | on = dynamic |
| Template `binary_sensor.tado_warmebedarf` | Demand flag | any `*_heating` **≥ 20** |
| Template `binary_sensor.tado_bedarf_uber_21` | High-setpoint demand | valve ≥ 20% **and** climate setpoint **> 21 °C** |
| Templates `living_buffer_*` | Buffer need / escalate / flow-near | see [`examples/living-buffer-templates.yaml`](examples/living-buffer-templates.yaml) |

The 21 °C threshold is the **thermostat setpoint**, not measured room temperature.

### Demand templates (concept)

```jinja
{{ [
  states('sensor.living_room_heating'),
  states('sensor.bathroom_heating'),
  ...
] | map('float', 0) | select('ge', 20) | list | count > 0 }}
```

High-setpoint flag: same valve threshold **and** `state_attr('climate.…', 'temperature') > 21`. See [`examples/`](examples/).

### Automation behaviour (offset bump)

| Trigger | Debounce | Action |
|---------|----------|--------|
| Demand on | **2 min** | Stepped write toward bump target (low or high basis) |
| High-setpoint on | **2 min** | Raise to high basis (also while heating) |
| High-setpoint off | **2 min** | Back to low basis **only if heating already off** |
| Demand off | **20 min** and heating already off | Stepped write to idle (−5 K); not during defrost |
| Heating active → off | if demand already off 20 min | Same idle write |
| HA start | immediate | Sync to current demand state |

Bump formula (concept):

1. Let `basis` = high or low helper depending on `tado_bedarf_uber_21`.
2. Estimate target flow if offset were `basis`.
3. If that is already ≥ actual flow + **2 K**, use `basis`.
4. Else raise offset enough to reach that band, but not above **`basis + 3`**.

### Kill switch

Turning the kill switch **off** stops the bump automation path and restores the default offset. Useful when EMS-ESP or Tado misbehaves.

### Living-room buffer + offset raise

Short cycles often come from idle starts, a **small** room alone, or living valve still closed while others heat. Unified companion (live since **12–13 Dec 2026**; replaces idle-sink + foreign-demand boost):

| Piece | Trigger | Action |
|-------|---------|--------|
| Buffer | heating + (no demand **or** only small rooms **or** living valve &lt; 20%) for **1 min** | Snapshot schedule Soll → timer **75 min** at **S0 + delta** (1.0 then escalate 1.5), comfort **cap 22 °C**; hold offset ≥ `offset_with_demand` |
| Escalate | buffer ≥ **5 min** and (living &lt; 30% **or** flow near stop) | delta **1.5 K**, re-apply timer |
| Offset raise | buffer + Ist-VL ≥ Soll-VL + **2 K** for **20 s** | raise offset so Soll ≈ Ist − 1 K, cap **basis + 5**, only upward |
| Offset reset | heating → off | stamp last-stop; step offset to basis or idle (−5); bump never lowers while heating; Ist+2 while off only after **45 min** pause |
| Restore | overlay off | clear buffer flag; if prior overlay + schedule ≠ snapshot → `MANUAL` / `NEXT_TIME_BLOCK` |

Tado alone cannot move the Bosch stop bar (Ist ≥ Soll + 4 K). Offset raise is the lever for that. Older idle-sink / foreign-boost YAML remains under [`examples/`](examples/) marked superseded. See [`living-buffer-automation.yaml`](examples/living-buffer-automation.yaml), [`living-buffer-offset-raise.yaml`](examples/living-buffer-offset-raise.yaml), [`living-buffer-restore.yaml`](examples/living-buffer-restore.yaml).

## What we deliberately did **not** do

- Fake CR10 / room-unit simulation.
- Driving `selflowtemp` / `heatingactivated` directly (UI often overwrites).
- Permanent `hppumpmode = kontinuierlich` (possible next experiment for idle short cycles).
- Permanent Tado overlays (`climate.set_temperature`) — only timed overlays that self-restore.
- Local Tado API (still cloud; lag remains).

## Results (field data, 7 Nov – 8 Dec 2026)

Outdoor temperature = day mean of the boiler outdoor sensor. Starts = `off`→`on` on `binary_sensor.…_heatingactive`. Electricity = dedicated HP energy meter. Heat = boiler total thermal energy counter. Day COP ≈ heat / electricity (rough system AZ for that day).

There is **no** combined “starts vs outdoor” chart in Home Assistant today — only live tiles/badges (`heatingactive`, outdoor, Arbeitszahl) on the heating dashboards. The series below is rebuilt from HA history for this README.

### Chart: starts vs outdoor temperature

![Starts vs outdoor temperature](assets/starts-vs-outdoor-temp.svg)

Markers: Offset-Bump (14 Nov), idle restore waits for heating off (30 Nov), demand basis **−3 K** (5 Dec), idle sink timer (8 Dec, partial day). Shared y-axis shows both starts/day and outdoor mean °C.

### Chart: weekly averages

![Weekly averages](assets/weekly-averages.svg)

| Period | Outdoor mean | Avg starts/day | Electric kWh/day | Heat kWh/day | Approx day COP | Config |
|--------|-------------:|---------------:|-----------------:|-------------:|---------------:|--------|
| 7–13 Nov | 6.9 °C | **13.1** | **9.0** | 23.0 | 2.5 | fixed offset +2/+4 |
| 15–21 Nov | 7.7 °C | **8.4** | **5.5** | 14.7 | 2.7 | Offset-Bump, mild |
| 22–28 Nov | 0.2 °C | **12.6** | **11.0** | 23.4 | 2.1 | Offset-Bump, frost |
| 29 Nov–5 Dec | 0.0 °C | **14.4** | **12.4** | 26.9 | 2.2 | Idle waits for heating off; −3 K from 5 Dec evening |
| 6–8 Dec | −2.2 °C | **11.0** | **11.6** | 25.8 | 2.2 | −3 K; high basis −1 K (7 Dec); idle sink (8 Dec partial) |

Peak day before bump: **21 starts** (13 Nov, outdoor mean 3.7 °C). Mild bump week landed around **6–12** starts/day. Under frost the start count rose again even with the bump, because closed-valve night cycles return when outdoor is near 0 °C and idle offset is already at the EMS floor (−5 K). First full −3 K day (6 Dec): **16 starts**, outdoor −2.7 °C, day COP ≈ 2.2.

**Caveat:** weather and heat demand dominate kWh. The mild-week start drop matches the idle offset of −5 K with open valves; it is not a permanent COP floor. Occasional short runs (&lt;10 min) without a real sink still occur. 8 Dec is a partial day.

### Chart: November energy — gas years vs WP 2026

![November gas vs WP electricity](assets/november-energie-gas-vs-wp.svg)

Weighted November gas baseline **2022–2025: 504 kWh** vs heat-pump electricity **November 2026: 253 kWh** (Shelly). Blue strokes are Open-Meteo outdoor means (gas years average **4.8 °C**, 2026 **3.4 °C**). End-energy comparison (gas vs electricity), not a thermal COP claim.

Raw tables: [`data/daily-starts-outdoor-temp.csv`](data/daily-starts-outdoor-temp.csv), [`data/weekly-energy-comparison.csv`](data/weekly-energy-comparison.csv), [`data/november-energie-vergleich.csv`](data/november-energie-vergleich.csv).

### Early bump timeline (example morning)

User raised bathroom setpoint ~07:30 → HA first saw valve 100% / demand on at **07:45** (Tado cloud) → after 5 min debounce (later shortened to 2 min) offset left −5 at **07:50** → heating active **07:52**. Lesson: do not stack a long HA debounce on top of cloud lag.

## Experimental write-up

A German subpage meant to sit later beside the community Home Assistant guide, without editing that guide: [Smarte Thermostate](docs/smarthome/ha/smarte-thermostate.md). Day-by-day numbers of this installation: [Feldlog](docs/smarthome/ha/feldlog.md). How a later upstream PR would look: [UPSTREAM-PR](docs/smarthome/ha/UPSTREAM-PR.md).

## References

- Bosch/Buderus community docs — cycling / hysteresis: [Optimierungen – Taktverhalten](https://bosch-buderus-wp.github.io/docs/optimierungen/)
- EMS-ESP project: https://emsesp.org/
- Orientation on start counts (not a hard standard): WIN / Fraunhofer field discussion (~2 000–5 500 starts/year bands); popular guidance often cites ~10–15 starts/day with longer cycles preferred.

## License

MIT — see [LICENSE](LICENSE).
