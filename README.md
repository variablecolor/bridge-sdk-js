# @variablecolor/bridge-sdk-js

A dependency-free TypeScript client for the **Bridge by Variable** dongle
server (`variable_dongle_server`). The server is a local process that speaks
newline-delimited JSON over TCP on port 9100 and owns the USB dongle and its
Bluetooth link to a Spectro instrument. This library speaks that protocol so
your app does not have to.

Protocol documentation: <https://bridge.vrbl.cloud>

## What is and is not included

**Included:** the wire protocol types, a promise-per-command client, and a
helper that launches the server process (or attaches to one already running).

**Not included:** the `variable_dongle_server` binary itself. You obtain it
with your Bridge dongle and ship it with your application; this library only
needs the path to it.

## Install

```bash
npm install github:variablecolor/bridge-sdk-js#v0.5.0
```

Node 20 or newer. Both ESM and CommonJS builds are published.

## Quickstart

```js
import { connectOrLaunch, resolveBinaryName } from "@variablecolor/bridge-sdk-js";
import path from "node:path";

const { client, server } = await connectOrLaunch({
  clientOptions: { onLog: (line) => console.log("[sdk]", line) },
  launch: {
    binaryPath: path.join(
      "/path/to/bin",
      resolveBinaryName(process.platform, process.arch),
    ),
    onLog: (line) => console.log("[server]", line),
  },
});

// Is the dongle plugged in?
console.log(await client.getDongle());

// Which instruments have a license installed?
const config = await client.getConfiguration();
console.log(config.serials);

// Connect one and scan.
const serial = config.serials[0];
await client.connectSpectro(serial);
const scan = await client.scan(serial);
console.log(scan.hex, scan.lab);

await client.disconnectSpectro(serial);
client.close();
// null when we attached to a server someone else started - do not kill it.
server?.kill();
```

`connectOrLaunch` tries to connect first and only spawns the server if nothing
answers on the port. When it returns `server: null` it attached to an existing
process; killing that is not yours to do.

## API

Every command method returns a promise that settles when the matching response
arrives, and takes an optional per-call timeout in milliseconds.

| Method | Command | Resolves when |
|---|---|---|
| `getDongle()` | `GetDongle` | `GetDongle` — dongle status, firmware, id, Bridge serial (`dongle_serial`, server 0.8.3+) |
| `getConfiguration()` | `GetConfiguration` | `GetConfiguration` — licensed serials and their device types |
| `installLicense(path, overwrite?)` | `CopyLicense` | `CopyLicense` — reports which serial the file was for |
| `deleteLicense(serial)` | `DeleteLicense` | `DeleteLicense` |
| `deleteAllLicenses()` | `DeleteLicense` with `delete_all` | `DeleteLicense` — every license is removed |
| `connectSpectro(serial)` | `Connect` | `DeviceConnected` — not the `Connect` ack |
| `disconnectSpectro(serial)` | `Disconnect` | `DeviceDisconnected` for that serial, including the `vi-connection-lost` the server tags a requested disconnect with; rejects on an errored `Disconnect` |
| `scan(serial, timeout?, lab?, options?)` | `Scan` | `Scan` — one reading |
| `multiModeScan(serial)` | `MultiModeScan` | `MultiModeScan` — one reading per color batch in the license (see [Multi-mode scans](#multi-mode-scans)) |
| `setCalibration(serial, scans)` | `SetCalibration` | `calibration_result: "success"` |
| `verify(serial, deviceType, white, second, third)` | `Verify` | `Verify` — per-tile `de` and `is_within_tolerance` |
| `startBluetoothDiscovery()` / `stopBluetoothDiscovery()` | discovery | the acknowledgement |
| `shutdownServer()` | `Shutdown` | nothing — fire and forget |
| `requestShutdown()` | `Shutdown` | the socket closing, which is the server's only acknowledgement |

Unsolicited events are callbacks on the constructor options, not promises:
`onButtonPress`, `onDongleStatus`, `onDeviceConnected`, `onDeviceDisconnected`,
`onDiscoveredPeripheral`, `onError`, `onClose`, `onReconnect`, `onLog`.

`onDeviceDisconnected(serial, errorCode)` gets the server's reason when there is
one. `vi-connection-lost` is a dropped link. `vi-unlicensed-device-disconnected`
(server 0.8.1+) means the server found the device still linked at startup with
no license installed and disconnected it: install the license, then connect.
Any `connectSpectro`, `scan`, `multiModeScan`, `setCalibration`, `verify` or
`disconnectSpectro` still waiting on that serial rejects with a
`DongleCommandError` whose `code` is `vi-unlicensed-device-disconnected`. The
server normally refuses those commands for an unlicensed serial up front
(`vi-missing-license`, `vi-bluetooth-device-not-connected`), so this only
catches one already in flight when the event arrives.

### Errors

A command that fails rejects with a `DongleCommandError` whose `code` is the
server's `error_code` — for example `vi-missing-license`,
`vi-bluetooth-device-not-connected`, `vi-invalid-parameters`. There is no
success boolean to inspect: a resolved promise means the command succeeded.

When the server sends one of its richer failures it also includes a sentence
explaining it, which lands on `.detail` and in `.message`:

```js
try {
  await client.installLicense("/Volumes/BRIDGE/SP3-0001.kpag");
} catch (error) {
  error.code;   // "vi-invalid-parameters"
  error.detail; // "invalid file path: stat /Volumes/...: no such file or directory"
}
```

Failures that happen on the air rather than in the request arrive on a
different event — a refused `Connect`, a pair that never completes, a link
lost mid-scan — and the client surfaces all of them as the same rejection
rather than waiting out your timeout.

### Pass scans around whole

`setCalibration` and `verify` take back the scan objects `scan()` returned. The
server re-derives colour from `sense_values`, `gloss` and `uv` rather than
trusting the `lab` you send, and a Spectro 3 calibration is rejected with
`vi-invalid-parameters` if the white scan's `gloss` is missing. Do not reshape
or trim a scan before handing it back.

### Calibration differs by instrument

Calibration is driven by your app: you collect the scans, the server judges
them.

**Spectro 1** (`device_type: "spectro"`) — three placements on the tiles that
ship with the instrument:

```js
await client.setCalibration(serial, { white, green, blue });
```

**Spectro 3** (`device_type: "spectro 3"`) — close the shutter for the first
scan, then the two reference tiles:

```js
await client.setCalibration(serial, {
  white: capScan,      // shutter closed
  white_tile: whiteTileScan,
  blue: blueTileScan,
});
```

A quick Spectro 3 calibration is the cap scan alone: `{ white: capScan }`.

`verify` names its tiles differently again — Spectro 1 uses `green`/`blue`
while Spectro 3 uses `white_tile_verification`/`blue_tile_verification` — so
pass the device type and the method picks the spelling:

```js
const result = await client.verify(serial, "spectro 3", capScan, whiteTileScan, blueTileScan);
// result.white, result.white_tile, result.blue_tile → { de, is_within_tolerance, scan }
```

### Scan modes and reference

`scan()` takes an optional fourth argument. The keys are the wire names:

```js
await client.scan(serial, undefined, undefined, { measurement_mode: "m2" }); // 45/0°: m0–m3
await client.scan(serial, undefined, undefined, { specular_mode: "excluded" }); // d/8°: SCI/SCE
await client.scan(serial, undefined, undefined, { reference_id: "batch-7" });
```

`measurement_mode` and `specular_mode` are mutually exclusive. The type allows
only one of them, and a call that sends both throws `TypeError` before
anything is sent. A device that does not support the requested mode scans in
one it does. The server reads `reference_id`, not the `reference` key shown in
the protocol docs. When a mode is set, the server ignores `reference_id`.

### Multi-mode scans

`multiModeScan()` takes one physical scan and returns a reading for each color
batch in the device's license, sorted by `batch`. Batches containing `$$` are
left out. How many come back depends on the device and its license, so pick a
reading by its `batch`, not its position:

```js
const readings = await client.multiModeScan(serial);
const m2 = readings.find((reading) => reading.batch === "cm2-2");
```

Only `cm2-0` (M0) to `cm2-3` (M3), on a Spectro 3 or Color Muse 3, carry a
`measurement_mode`. The specular batches `s1-1` (specular excluded) and `s1-2`
(specular included) have none.

Servers up to 0.8.1 return one reading per measurement mode instead: no `s1-*`
readings, and an empty array for any device other than a Spectro 3 or Color
Muse 3.

### Reconnecting

By default a dropped socket stays closed and `onClose` fires. Pass `reconnect`
to have the client reopen it:

```js
const client = new DongleClient({
  reconnect: { initialDelayMs: 500, maxDelayMs: 10_000 }, // or `true` for these defaults
  onReconnect: () => console.log("socket back"),
});
```

Retries back off exponentially and continue until one succeeds or you call
`close()`. If you call `close()`, `shutdownServer()` or `requestShutdown()`,
the client does not reconnect. Commands that were in flight when the socket
dropped still reject, so retry them yourself.

### The five-second scan window

An instrument needs about five seconds between scans. `scan()` and
`multiModeScan()` throw `ScanThrottleError` — before anything is sent —when
called inside that window, and `client.scanCooldownMs()` tells you how long is
left, which is what you want for a countdown in your UI.

## License

MIT. See [LICENSE](LICENSE).
