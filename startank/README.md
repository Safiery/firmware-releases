# STAR-Tank firmware

Builds for STAR-Tank level sensors, which update over Bluetooth LE using MCUmgr/SMP against
MCUboot — a different mechanism entirely from Scotty's Wi-Fi upload.

STAR-Tank firmware is **variant-specific**: a sensor runs either the fuel or the water build, and
nothing in the advertisement says which. Converting between them is legitimate and the app supports
it, but it is a deliberate act and the app confirms it first.

The app currently reads its STAR-Tank manifest from a separate host. Moving it here is a change to
`FIRMWARE_MANIFEST_URL` in the app build, not a code change — see `startankOTA.md` in
`Safiery/Safiery-Connect`.

## Files here

| File | Variant | SHA-256 of the zip | MCUboot image hash |
|---|---|---|---|
| `StarTankFuelOTA.zip` | Fuel | `9f0ee3dbf7249558b8aaf7946d387226757444aec175e2a0493f200832c3c970` | `eb2cd2d116501d6e289e99ff957f0a243b416332a2d03001bfd509a015298c5e` |
| `StarTankWaterOTA.zip` | Water | `4f3803a4cc8aa79ef0897d2716608167488a47056a76077a71d9f5734fe07aec` | `998109a16869ec0fc549868f5f9be467f23189480f7cb242e2e5b4f3428b9d33` |
| `app_update_7m.bin` | Water, up to 7 m | `23e1cd7f9755460f62caf938eead768feb9fb8233926944dce022d55406702e6` | `e5338882d13a681fff0cc208dc96fb0222c0ff6802271dbfd3351d564d0d5685` |

**These are test builds, not production firmware.** Both were built from StarTank firmware
`ea91b64` in August 2026 (the fuel build from a working tree with uncommitted changes) and are the
same files the app's current test manifest serves. Every image reports MCUboot version `0.0.0+0`,
so a sensor's firmware is identified by the image hash above, not by a version. Factory sensors run
a different build. There is no manifest in this folder yet, so the app does not download these from
here.

**`app_update_7m.bin` is water firmware that supports a measurement range of up to 7 m.** It is a
bare signed MCUboot image (built 11 November 2026, version `0.0.0+0`), signed with the same key as
the two test builds above, so sensors running those accept it. It is not a zip package, so it can
be flashed with a tool such as nRF Connect Device Manager; the app's update flow expects a zip
package with its manifest and does not use this file.
