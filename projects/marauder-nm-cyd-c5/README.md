# Marauder board profile — RockBase NM-CYD-C5 (ESP32-C5)

A board profile that runs [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder)
on the **RockBase/NMTech NM-CYD-C5** — an ESP32-C5 "Cheap Yellow Display" that
mainline Marauder does not support. The ESP32-C5 is dual-band (2.4 **and** 5 GHz).

Full write-up — hardware ID, toolchain, the two build bugs, and verification —
is in the runbook:
[`../../docs/runbooks/porting-marauder-esp32-c5-cyd.md`](../../docs/runbooks/porting-marauder-esp32-c5-cyd.md).

## Flash the prebuilt firmware (no building required)

If you have this exact board, you can flash the ready-made binary in
[`firmware/`](firmware/) — no toolchain, no compiling.

> **This build is for the RockBase NM-CYD-C5 only.** Flashing it to a different
> ESP32/CYD board will not work and can leave the display blank. Confirm your
> chip first: `esptool --port <PORT> flash-id` should report **ESP32-C5**.

**1. Install esptool** (needs Python): `pip install esptool`

**2. (Optional) verify the download:**
```bash
cd firmware && sha256sum -c SHA256SUMS.txt
```

**3. Flash it** — single merged image, written at offset `0x0`:
```bash
esptool --chip esp32c5 --baud 921600 --before default_reset --after hard_reset \
  write_flash 0x0 firmware/esp32_marauder_v1.21.1_nm_cyd_c5.merged.bin
```
Replace nothing else — the port is auto-detected (or add `--port /dev/ttyUSB0`
/ `--port COMx`). The board enumerates over its CH340 USB-UART port. On reset it
boots straight into Marauder.

**No command line?** The merged image also works with a browser flasher
(e.g. [esptool-js](https://espressif.github.io/esptool-js/) or the Adafruit
WebSerial ESPTool): connect, add the `.merged.bin` at offset `0x0`, and flash.

## Responsible use

ESP32 Marauder is a Wi-Fi/BLE **security-research and education** tool. Only use
it on networks and devices you own or have explicit permission to test. You are
responsible for complying with local law.

## Hardware

| | |
|---|---|
| SoC | ESP32-C5 (RISC-V, Wi-Fi 6 dual-band 2.4/5 GHz, BLE 5) |
| Flash / PSRAM | 16 MB / 8 MB |
| Display | 2.8" 320×240 ST7789 |
| Touch | XPT2046 resistive (shared SPI bus) |
| USB | CH340 UART bridge |

## Files

- `User_Setup_nm_cyd_c5.h` — TFT_eSPI setup for the ST7789 panel (pins, driver,
  touch CS). Drop into the TFT_eSPI library and select it in `User_Setup_Select.h`.
- `nm_cyd_c5_configs.patch` — adds the `NM_CYD_C5` board profile to Marauder's
  `esp32_marauder/configs.h`. Apply from the Marauder repo root:
  `git apply nm_cyd_c5_configs.patch`

## Build

Requires the ESP32 Arduino core **3.3.4**, a C5-aware TFT_eSPI fork, and the
C5 core patches noted in the runbook.

```bash
arduino-cli compile \
  --fqbn esp32:esp32:esp32c5:FlashSize=16M,PartitionScheme=default_8MB,PSRAM=enabled \
  --build-property "compiler.cpp.extra_flags=-DNM_CYD_C5" \
  --output-dir build  esp32_marauder
```

## Flash

The C5 uses a bootloader offset of `0x2000` (not `0x1000`):

```bash
esptool --chip esp32c5 --baud 921600 --before default_reset --after hard_reset \
  write_flash -z 0x2000 bootloader.bin 0x8000 partitions.bin 0x10000 app.bin
```

## GPS (optional)

The profile enables GPS on the board's bottom UART header (GPIO4 = TX,
GPIO5 = RX), 9600-baud NMEA — compatible with ATGM336H / NEO-6M / NEO-M8N
modules. Wire module TX → GPIO5, module RX → GPIO4; swap the pair if it powers
up but never gets a fix.
