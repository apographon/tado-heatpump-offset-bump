# Examples

YAML sketches for Home Assistant. **Adapt entity IDs** before use. These are not drop-in production packages.

| File | Purpose |
|------|---------|
| [`helpers.yaml`](helpers.yaml) | Kill switch + idle / low / high / default offset setpoints |
| [`tado-demand-template.yaml`](tado-demand-template.yaml) | Aggregate valve demand ≥ 20% |
| [`tado-high-setpoint-template.yaml`](tado-high-setpoint-template.yaml) | Valve ≥ 20% and climate setpoint > 21 °C |
| [`offset-stepped-set-script.yaml`](offset-stepped-set-script.yaml) | ±5 K stepped EMS writes |
| [`offset-bump-automation.yaml`](offset-bump-automation.yaml) | Demand / high-setpoint / idle → bump |
| [`tado-idle-sink-automation.yaml`](tado-idle-sink-automation.yaml) | Idle compressor start → 1 h `tado.set_climate_timer` on one room |
| [`tado-foreign-demand-template.yaml`](tado-foreign-demand-template.yaml) | Any non-sink-room valve **> 0%** |
| [`tado-foreign-demand-boost-helpers.yaml`](tado-foreign-demand-boost-helpers.yaml) | Snapshot helpers + setpoint-mismatch binary |
| [`tado-foreign-demand-boost-automation.yaml`](tado-foreign-demand-boost-automation.yaml) | Foreign demand → living Soll+1 K for 1 h |
| [`tado-foreign-demand-boost-restore.yaml`](tado-foreign-demand-boost-restore.yaml) | After timer: restore prior Soll on schedule overlap |

Recommended order: helpers → demand templates → stepped script → offset-bump automation → optional idle-sink → optional foreign-demand boost (+ restore).
