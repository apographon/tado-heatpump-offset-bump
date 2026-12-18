# Examples

YAML sketches for Home Assistant. **Adapt entity IDs** before use. These are not drop-in production packages.

| File | Purpose |
|------|---------|
| [`helpers.yaml`](helpers.yaml) | Kill switch + idle / low / high / default offset setpoints |
| [`tado-demand-template.yaml`](tado-demand-template.yaml) | Aggregate valve demand ≥ 20% |
| [`tado-high-setpoint-template.yaml`](tado-high-setpoint-template.yaml) | Valve ≥ 20% and climate setpoint > 21 °C |
| [`offset-stepped-set-script.yaml`](offset-stepped-set-script.yaml) | ±5 K stepped EMS writes |
| [`offset-bump-automation.yaml`](offset-bump-automation.yaml) | Demand / high-setpoint / idle → bump (raise-only while heating) |
| [`offset-reset-on-heating-off.yaml`](offset-reset-on-heating-off.yaml) | Heating off → stamp pause + drop offset to basis/idle |
| [`living-buffer-templates.yaml`](living-buffer-templates.yaml) | Buffer need / escalate / flow-near templates |
| [`living-buffer-helpers.yaml`](living-buffer-helpers.yaml) | Buffer active / delta / start (+ reuse boost snapshot helpers) |
| [`living-buffer-automation.yaml`](living-buffer-automation.yaml) | Idle / small / living closed → living S0+delta Cap 22 / 75 min |
| [`living-buffer-offset-raise.yaml`](living-buffer-offset-raise.yaml) | Buffer + VL near stop 45 s → raise EMS offset |
| [`living-buffer-restore.yaml`](living-buffer-restore.yaml) | After timer: restore prior Soll on schedule overlap |
| [`tado-idle-sink-automation.yaml`](tado-idle-sink-automation.yaml) | **Superseded** — idle sink only |
| [`tado-foreign-demand-template.yaml`](tado-foreign-demand-template.yaml) | **Superseded** — any non-sink-room valve **> 0%** |
| [`tado-foreign-demand-boost-helpers.yaml`](tado-foreign-demand-boost-helpers.yaml) | Snapshot helpers (still used by living buffer) |
| [`tado-foreign-demand-boost-automation.yaml`](tado-foreign-demand-boost-automation.yaml) | **Superseded** — foreign demand → living Soll+1 K |
| [`tado-foreign-demand-boost-restore.yaml`](tado-foreign-demand-boost-restore.yaml) | **Superseded** — see living-buffer-restore |

Recommended order: helpers → demand templates → stepped script → offset-bump → offset-reset → living-buffer templates/helpers → buffer + offset-raise + restore.
