# Janzeer node sensors for Home Assistant

A package of REST sensors, a template binary sensor for node health, and example
automations. No custom component required.

## Entities

| Entity | Type | Source |
|--------|------|--------|
| `sensor.janzeer_node_sync_status` | sensor | `GET /api/v1/info/sync` → `payload.syncStatus`; attributes `tipHeight`, `targetHeight`, `peers` |
| `sensor.janzeer_node_tip_height` | sensor | `payload.tipHeight` (numeric, so an automation can react to it) |
| `sensor.janzeer_node_target_height` | sensor | `payload.targetHeight` |
| `sensor.janzeer_node_peers` | sensor | `payload.peers` |
| `sensor.janzeer_node_version` | sensor | `GET /api/v1/info/version` → `payload.version` |
| `sensor.janzeer_latest_version` | sensor | `GET /api/v1/info/update` → `payload.latestVersion` |
| `binary_sensor.janzeer_update_available` | binary sensor (`device_class: update`) | `payload.updateAvailable` |
| `input_datetime.janzeer_last_tip_change` | helper | set by an automation whenever the tip moves |
| `binary_sensor.janzeer_node_healthy` | binary sensor (`device_class: connectivity`) | on when `syncStatus == SYNCHRONIZED`, `peers > 0`, and the tip moved in the last 3 minutes |

## Install

1. Enable packages (or copy the file into a package that is already loaded):
   ```yaml
   homeassistant:
     packages:
       janzeer: !include packages/janzeer.yaml
   ```
2. Copy `janzeer.yaml` to `<config>/packages/janzeer.yaml`.
3. Set the node address once — it is the `input_text.janzeer_node_url` helper at the
   top of the package (default `http://localhost:7019`). Edit it in the file before the
   first start, or later in the UI under Settings → Devices & services → Helpers. Every
   REST sensor builds its URL from that single value with `resource_template`, so the
   address is written only once.
4. Restart Home Assistant.

## Automations

- **Notify when the node is unhealthy for 5 minutes**: a `notify.notify` message when
  `binary_sensor.janzeer_node_healthy` has been `off` for 5 minutes.
- **Notify when an update is available**: a `notify.notify` message when
  `binary_sensor.janzeer_update_available` turns `on`.

Both use the `notify.notify` service; point them at your own notification target
(for example `notify.mobile_app_<phone>`) if you prefer.

## Notes

- A watch-only node is enough. No registration or coins are required.
- The node serves these endpoints itself on port `7019`; the package also works against
  a public node, for example `https://explorer.janzeer.org`.
- The `update` endpoint reports `updateAvailable` and `latestVersion`; until the node
  answers for the first time the entities are `unavailable`, not wrong.
- Verified by loading this package in a current Home Assistant against the public
  mainnet node `https://explorer.janzeer.org`; the entities and their live values are
  shown in the screenshot attached to the pull request.
