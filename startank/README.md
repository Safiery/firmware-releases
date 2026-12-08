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

**These are the production fuel and water builds** (corrected 7 December 2026: an earlier note here
called them test builds, which was wrong). Both were built from StarTank firmware `ea91b64`. Every
image reports MCUboot version `0.0.0+0`, so a sensor's firmware is identified by the image hash
above, not by a version.

**The water firmware for a measurement range of up to 7 m was removed on 8 December 2026.** On
bench tests that day it reported no measurement (distance 0, quality 0) on five sensors straight
after it was installed, whether installed by the Safiery Connect app or by nRF Connect Device
Manager from the original file. Two of the sensors later started measuring; the others did not,
including after the range was set to large and after a sleep and wake. The build (MCUboot image hash
`e5338882d13a681fff0cc208dc96fb0222c0ff6802271dbfd3351d564d0d5685`, "StarTank version 2.0.5") stays
in this repository's history. It is not offered to customers until a corrected build is published.

## Manifest

`manifest.json` lists the customer options for the Safiery Connect app, as channel `production`:

| Option in the app | Variant in the manifest | File |
|---|---|---|
| Standard water firmware | `water` | `StarTankWaterOTA.zip` |
| Fuel firmware | `fuel` | `StarTankFuelOTA.zip` |

The app can also offer a third option, `water-extended` (water firmware with an extended range).
It is not listed while no working build exists, and the app hides the option when it is not listed.
The app reads this manifest only once its `FIRMWARE_MANIFEST_URL` points here (see `startankOTA.md`
in `Safiery/Safiery-Connect`).
