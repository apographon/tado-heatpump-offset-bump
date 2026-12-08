# Tado ↔ Heat Pump Offset-Bump (EMS-ESP)

> Repository name: **`tado-heatpump-offset-bump`** (preferred over “Tado-Heatpump-Integration” — this is a control pattern + field notes, not an HA custom component.)

**Bridge real radiator demand (Tado valves) into a weather-compensated heat pump that has no room unit**, by shifting only the heating-curve offset (`hc1_offsettemp`) via Home Assistant + EMS-ESP.

This is **not** a Home Assistant custom integration package. It is a documented control pattern: helpers, one automation, one stepped write script, and measured results.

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

Use **`hc1_offsettemp`** as the only write lever:

- **No Tado demand** → lower offset (idle floor **−5 K**; EMS rejects values below that).
- **Tado demand** → raise offset to at least a configured base (**0 K**), optionally a bit more so target flow sits ~**2 K** above actual flow, with a **cap** (base + 3 K).

Writes are **stepped ±5 K** because EMS silently drops large jumps and illegal values.

```mermaid
flowchart LR
  Tado["Tado valve %"] --> Need{"any valve ≥ 20%?"}
  Need -->|yes 2 min| Bump["offset ≥ basis\nup to Ist+2 / cap"]
  Need -->|no 20 min and heating off| Idle["offset = −5 K"]
  Bump --> EMS["hc1_offsettemp via EMS-ESP"]
  Idle --> EMS
  EMS --> Curve["weather curve → target flow"]
  Curve --> HP["compressor hysteresis ±4 / −2"]
  HP -->|heating 2 min, no demand| Sink["tado.set_climate_timer\n1 h Ist+0.5 on one room"]
  Sink -->|valve opens| Need
```

## What you need

- EMS-ESP exposing `number.…_hc1_offsettemp` (name may vary by board/firmware).
- Home Assistant with the official **Tado** integration (cloud polling; expect ~5 minutes lag, sometimes worse).
- Tado entities `sensor.*_heating` (valve opening %).
- Willingness to accept weather-curve heating; this pattern does **not** turn the HP into a pure room thermostat.

## Configuration (reference)

### Helpers

| Helper | Role | Example values |
|--------|------|----------------|
| `input_number.heizung_offset_mit_bedarf` | Offset when demand is present | **0 K** in this example |
| `input_number.heizung_offset_ohne_bedarf` | Idle offset | **−5 K** (EMS floor) |
| `input_number.heizung_offset_default` | Restore when kill switch off | **0 K** |
| `input_boolean.heizung_offset_bump_kill_switch` | Enable dynamic bump | on = dynamic |
| Template `binary_sensor.tado_warmebedarf` | Demand flag | any `*_heating` **≥ 20** |

### Demand template (concept)

```jinja
{{ [
  states('sensor.living_room_heating'),
  states('sensor.bathroom_heating'),
  ...
] | map('float', 0) | select('ge', 20) | list | count > 0 }}
```

Use your own Tado `*_heating` entity IDs. Threshold **20%** ignores micro-openings; keep it below real comfort opens (e.g. 50–100%).

### Automation behaviour

| Trigger | Debounce | Action |
|---------|----------|--------|
| Demand on | **2 min** | Stepped write toward bump target |
| Demand off | **20 min** and heating already off | Stepped write to idle (−5 K) |
| Heating active → off | if demand already off 20 min | Same idle write (do not yank the curve while the compressor is still heating) |
| HA start | immediate | Sync to current demand state |

Bump formula (concept):

1. Let `basis` = `heizung_offset_mit_bedarf`.
2. Estimate target flow if offset were `basis`.
3. If that is already ≥ actual flow + **2 K**, use `basis`.
4. Else raise offset enough to reach that band, but not above **`basis + 3`**.

See [`examples/`](examples/) for YAML sketches (adapt entity IDs; do not copy blindly).

### Kill switch

Turning the kill switch **off** stops the bump automation path and restores `heizung_offset_default`. Useful when EMS-ESP or Tado misbehaves.

### Optional: idle sink (Tado timer)

Under frost, the idle offset is already at the EMS floor (−5 K). The compressor can still restart into closed valves. Companion automation (live since **8 Dec 2026**):

| Trigger | Guards | Action |
|---------|--------|--------|
| `heatingactive` on **2 min** | no Tado demand, no DHW/defrost/window/existing overlay, EMS enable on, room Ist **&lt; 22 °C** | `tado.set_climate_timer` **1 h** on one living-room climate, setpoint **Ist+0.5 K** (min 20 °C) |

Uses a **TIMER** overlay so Tado returns to the smart schedule itself. When the valve opens (≥ 20 %), demand goes on and the offset bump raises the curve — intended. See [`examples/tado-idle-sink-automation.yaml`](examples/tado-idle-sink-automation.yaml).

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
| 7–13 Nov | 6.9 °C | **13.1** | **9.0** | 23.0 | 2.6 | fixed offset +2/+4 |
| 15–21 Nov | 7.7 °C | **8.4** | **5.5** | 14.7 | 2.7 | Offset-Bump, mild |
| 22–28 Nov | 0.2 °C | **12.6** | **11.0** | 23.4 | 2.1 | Offset-Bump, frost |
| 29 Nov–5 Dec | 0.0 °C | **14.4** | **12.4** | 26.9 | 2.2 | Offset-Bump; idle waits for heating off; −3 K from 5 Dec evening |

Peak day before bump: **21 starts** (13 Nov, outdoor mean 3.7 °C). Mild bump week landed around **6–12** starts/day. Under frost the start count rose again even with the bump, because closed-valve night cycles return when outdoor is near 0 °C and idle offset is already at the EMS floor (−5 K). First full −3 K day (6 Dec): **16 starts**, outdoor −2.7 °C, day COP ≈ 2.2.

**Caveat:** weather and heat demand dominate kWh. The mild-week start drop matches the idle offset of −5 K with open valves; it is not a permanent COP floor. Occasional short runs (&lt;10 min) without a real sink still occur.

Raw tables: [`data/daily-starts-outdoor-temp.csv`](data/daily-starts-outdoor-temp.csv), [`data/weekly-energy-comparison.csv`](data/weekly-energy-comparison.csv).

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
