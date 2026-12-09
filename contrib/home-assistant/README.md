# Home Assistant sensors for a Janzeer node

A Home Assistant **package** that puts a Janzeer node next to your other devices:
sync state, tip and target height, peers, version, update notice — plus a
"node healthy" binary sensor and two notifications. It uses the built-in
[RESTful sensor](https://www.home-assistant.io/integrations/rest/) and
[template](https://www.home-assistant.io/integrations/template/) integrations,
so there is no custom component to install and nothing to restart on the node.

Works against the node's own API on your LAN, or against the public explorer if
you have no node of your own. A watch-only node is enough; no registration or
coins are needed.

## Install

1. Copy `janzeer.yaml` to `<config>/packages/janzeer.yaml`.
2. Add the node address to `secrets.yaml`; it appears nowhere else:

   ```yaml
   janzeer_node_url: "http://192.168.1.10:7019"
   ```

3. Load the packages directory in `configuration.yaml` (skip if you already do):

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

4. Check the configuration and restart Home Assistant.

No node yet? Point the secret at the public explorer instead:
`janzeer_node_url: "https://explorer.janzeer.org"`. The explorer is also the
built-in fallback while the secret is empty, which is what the sample output
below was taken against.

The package creates one sensor that holds the address and derives every REST
resource from it, so moving the node means editing one line in `secrets.yaml`.

## Observed against mainnet

Captured 2026-12-09 from the public explorer; the templates below are mapped to
these exact keys, so what you get are these values:

```
$ curl -s https://explorer.janzeer.org/api/v1/info/sync
{"timestamp":1796826366715,"version":"1.1.0","payload":{"syncStatus":"SYNCHRONIZED","tipHeight":387243,"stagedBlocks":0,"targetHeight":387243,"peers":10}}

$ curl -s https://explorer.janzeer.org/api/v1/info/version
{"timestamp":1796826367254,"version":"1.1.0","payload":{"version":"0.1.16","apiVersion":"1.1.0","protocolVersion":"3.4.0"}}

$ curl -s https://explorer.janzeer.org/api/v1/info/update
{"timestamp":1796826367813,"version":"1.1.0","payload":{"currentVersion":"0.1.16","latestVersion":"0.1.16","updateAvailable":false,"url":"https://github.com/janzeerOrg/janzeer-node/releases/tag/v0.1.16","checkedAt":1796818299442,"enabled":true}}
```

That yields `sensor.janzeer_sync_status` = `SYNCHRONIZED`, tip and target
`387243`, `sensor.janzeer_peers` = `10`, `sensor.janzeer_version` = `0.1.16`,
`update_available` = `no`, and `binary_sensor.janzeer_node_healthy` = `on`
(tip moved inside the 3-minute window).

![Entity list rendered from the live payload](janzeer-entities.png)

## Entities

| Entity | Source |
|---|---|
| `sensor.janzeer_sync_status` (attributes: tip, target, peers) | `payload.syncStatus` |
| `sensor.janzeer_tip_height` | `payload.tipHeight` |
| `sensor.janzeer_target_height` | `payload.targetHeight` |
| `sensor.janzeer_peers` | `payload.peers` |
| `sensor.janzeer_staged_blocks` | `payload.stagedBlocks` |
| `sensor.janzeer_version` | `payload.version` |
| `sensor.janzeer_latest_version` | `payload.latestVersion` |
| `sensor.janzeer_update_available` | `payload.updateAvailable` |
| `binary_sensor.janzeer_node_healthy` | template, see below |

`binary_sensor.janzeer_node_healthy` is on only while all three hold: the node
reports `SYNCHRONIZED`, it has at least one peer, and its tip changed within the
last 3 minutes. The tip check is what catches a node that is up but stuck — a
stalled node can still report a stale `SYNCHRONIZED`.

## Automations

`janzeer_node_not_healthy` fires `notify.notify` once the node has been
unhealthy for 5 minutes, naming the sync state, the peer count and the tip. A
validator that misses its slots is ejected from the active set at the next
epoch boundary, so this is the alert worth wiring to your phone.

`janzeer_node_update_available` fires when the update endpoint reports a newer
release. Upgrade with the bundle's `./update.sh` (it verifies the release
signature), keep the `data/` directory, and restart.

Point both at a real notifier by replacing `notify.notify` with, for example,
`notify.mobile_app_your_phone`.

## Intervals and tuning

Sync data is polled every 15 s, the version every 5 min and the update check
every 15 min. Lower the first value only if you want a faster alert; the node
handles it fine. The 3-minute tip window and the 5-minute delay match a 15 s
block time with room for a slow write.

## Security

The node's REST API and actuator endpoints have no authentication. Keep port
7019 on your LAN, or put the node behind a reverse proxy with auth; publish only
the P2P port when you need peers. See the operator guide's
[Monitoring section](https://github.com/janzeerOrg/janzeer-docs/blob/master/en/operator-guide.md#monitoring--operations).

## Removing it

Delete `packages/janzeer.yaml` and the `janzeer_node_url` secret line, check the
configuration and restart.
