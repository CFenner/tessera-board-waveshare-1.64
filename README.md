# Tessera Waveshare ESP32-S3 Touch AMOLED 1.64

An ESPHome package for the Waveshare ESP32-S3-Touch-AMOLED-1.64, using Tessera's shared firmware. The board definition is kept here so it can be shared independently while the board is not in Tessera's released board catalog.

## Preferred setup: Tessera New screen

When this board is available in your installed Tessera app, prefer the guided
setup: click **+**, choose **New screen**, then **I have another screen** and
search for **Waveshare 1.64**. The wizard creates the screen profile and guides
you through building and installing it. See Tessera's
[New screen guide](https://github.com/MaxGramser/homeassistant_espscreen/blob/main/docs/EASY_SETUP.md).

This standalone repository does not add a board to the app's catalog. The
released app does not list the Waveshare 1.64 yet, so use the manual ESPHome
package below unless your installed app already includes this board.

The standalone package defaults to V1.1. The current board definition does not
offer a separate PCB-revision choice, so a V1 board needs the GPIO9 override
described below.

## Product photos

These illustrative front and PCB photos are loaded from the
[BerryBase product listing][berrybase]. They are not revision-specific, so
check the board's printed version marking below.

[![Front of the Waveshare ESP32-S3-Touch-AMOLED-1.64](https://www.berrybase.de/media/6e/61/ba/1775580710/WaveshareESP32-S3R8AMOLEDTouch-Display164240MHz280x45616MBFlash6-Achsen-IMU37V-376900.webp?ts=1775580710)][berrybase]
[![PCB view of the Waveshare ESP32-S3-Touch-AMOLED-1.64](https://www.berrybase.de/media/e0/c0/d9/1775580712/WaveshareESP32-S3R8AMOLEDTouch-Display164240MHz280x45616MBFlash6-Achsen-IMU37V-376904.webp?ts=1775580712)][berrybase]

## Choose the correct PCB version

Check the version silkscreen printed on the PCB. Waveshare identifies the
marking location as the visual difference:

| PCB marking | LCD chip select | Package to use |
| --- | --- | --- |
| `V1`, marking at the top of the PCB | GPIO9 | Base package plus the V1 override |
| `V1.1`, marking on the right side near the pin headers | GPIO46 | Base package only |

Use the printed revision, not just the product listing or the board's general
appearance. Both versions are sold as the same product, but their LCD chip
select pins differ. The default package uses V1.1's GPIO46 and has been tried
on that revision. V1's GPIO9 setting is provided as an override, but has not
been tried on V1 hardware.

Waveshare's documentation has [photos and the V1/V1.1 pin tables][versions].
The V1.1 design also moves the IMU interrupt pin, but this package reads the
QMI8658 over I2C and does not configure that interrupt.

## AMOLED behavior

This display has no LED backlight. Tessera changes its brightness by sending a
command to the AMOLED panel. By default, the screen goes dark after 60 seconds
of inactivity, with both daytime and night standby brightness set to 0%. This
is expected behavior and helps limit OLED wear. The BOOT button toggles
standby, and wake-on-movement is enabled by default.

A screen that has already saved its own settings keeps those values, so its
standby timeout or brightness may differ from these defaults.

## Manual ESPHome package setup

Add this to an ESPHome device YAML, keeping your existing `esphome:`, `api:`, `ota:` and `wifi:` sections:

```yaml
packages:
  screen:
    url: https://github.com/CFenner/tessera-board-waveshare-1.64
    ref: main
    files:
      - packages/waveshare164.yaml
    refresh: 0s
```

The same package block is available in [installers/waveshare164.yaml](installers/waveshare164.yaml).

Only if the PCB is marked `V1`, include the alternate chip-select override:

```yaml
packages:
  screen:
    url: https://github.com/CFenner/tessera-board-waveshare-1.64
    ref: main
    files:
      - packages/waveshare164.yaml
      - packages/waveshare164-v1.yaml
    refresh: 0s
```

Use `ref: main` to follow the latest board changes. A tag pins this repository's board files, but the package currently takes Tessera's shared firmware from its `main` branch. To pin that too, set `GITHUB_REF` in `packages/waveshare164.yaml` to a compatible Tessera release ref.

The package gets Tessera's shared firmware, features, fonts, and component from `MaxGramser/homeassistant_espscreen` on its `main` branch.

## Board details

- ESP32-S3R8, 16 MB flash, and 8 MB PSRAM
- 456 × 280 CO5300 AMOLED over QSPI
- FT3168 capacitive touch, with QMI8658 motion sensor on I2C
- Battery voltage input on GPIO4 through a 1:3 divider
- V1.1 display chip select on GPIO46; V1 uses GPIO9

See [Waveshare's board documentation](https://www.waveshare.com/wiki/ESP32-S3-Touch-AMOLED-1.64) for hardware details. The screen's layout and firmware behavior are provided by Tessera.

[versions]: https://docs.waveshare.com/ESP32-S3-Touch-AMOLED-1.64#v1
[berrybase]: https://www.berrybase.de/waveshare-esp32-s3r8-amoled-touch-display-1-64-240mhz-280x456-16mb-flash-6-achsen-imu-3-7v
