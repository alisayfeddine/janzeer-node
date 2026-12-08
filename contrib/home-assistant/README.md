# Janzeer node sensors for Home Assistant

A package of RESTed sensors, a template binary sensor for node health, and example
automations. No custom component required.

## Entities

| Entity | Type | Source |
|--------|------|--------|
| `sensor.janzeer_node_sync_status` | sensor | `GET /api/v1/info/sync` → `payload.syncStatus`; attributes `tipHeight`, `targetHeight`, `peers` |
| `sensor.janzeer_node_version` | sensor | `GET /api/v1/info/version` → `payload.version` |
| `sensor.janzeer_node_update_available` | sensor | `GET /api/v1/info/update` → `payload.updateAvailable`; attribute `latestVersion` |
| `sensor.janzeer_tip_height` | template sensor | numeric tip height (so automations can react) |
| `input_datetime.janzeer_last_tip_change` | helper | set by an automation whenever the tip moves |
| `binary_sensor.janzeer_node_healthy` | binary sensor | on when `syncStatus == SYNCHRONIZED`, `peers > 0`, and the tip moved in the last 3 minutes |

## Install

1. Add the node address once to `secrets.yaml`:
   ```yaml
   janzeer_host: "http://localhost:7019"
   ```
2. Enable packages (or copy the file into a package that is already loaded):
   ```yaml
   homeassistant:
     packages:
       janzeer: !include packages/janzeer.yaml
   ```
3. Copy `janzeer.yaml` to `<config>/packages/janzeer.yaml` and restart Home Assistant.

## Automations

- **Notify when the node is unhealthy for 5 minutes**: a `notify.notify` message when
  `binary_sensor.janzeer_node_healthy` is `off` for 5 minutes.
- **Notify when an update is available**: a `notify.notify` message when
  `sensor.janzeer_node_update_available` turns `on`.

Both use the `notify.notify` service; point them at your own notification target.

## Notes

- A watch-only node is enough. No registration or coins are required.
- The `update` endpoint returns `updateAvailable` and `latestVersion`; the sensor degrades
  gracefully if the endpoint is unavailable.
