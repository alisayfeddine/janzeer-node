# Janzeer node sensors for Home Assistant

A package of RESTful sensors (no custom component required) so a Janzeer node shows up
next to your other Home Assistant devices.

## Sensors

| Sensor | Source | Notes |
|--------|--------|-------|
| `sensor.janzeer_node_sync_status` | `GET /api/v1/info/sync` → `payload.syncStatus` | attributes: `tipHeight`, `targetHeight`, `peers` |
| `sensor.janzeer_node_version` | `GET /api/v1/info/version` → `payload.version` | refresh hourly |
| `sensor.janzeer_node_update_available` | `GET /api/v1/info/update` → `payload.updateAvailable` | attribute: `latestVersion` |
| `binary_sensor.janzeer_node_healthy` | templated | `syncStatus == SYNCHRONIZED` and `tipHeight` within 2 of `targetHeight` |

## Install

1. Copy `janzeer.yaml` into your Home Assistant `packages/` directory.
2. Change the `resource:` URLs if your node is not on `http://localhost:7019`.
3. Restart Home Assistant (or reload YAML).

## Notes

- No registration or coins are needed; a watch-only node is enough.
- The `update` endpoint returns `updateAvailable` + `latestVersion`; the sensor is a
  template so it degrades gracefully if the endpoint is unavailable.
