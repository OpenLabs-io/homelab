# Porting ESP32 Marauder to an unsupported ESP32-C5 "CYD" board

**Date solved:** 2026-12-10

## Goal

I picked up a RockBase/NMTech **NM-CYD-C5** — a "Cheap Yellow Display" clone
built on the **ESP32-C5**. The C5 is Espressif's first dual-band part: it does
**2.4 GHz and 5 GHz Wi-Fi**, where the classic ESP32 is 2.4 GHz only. I wanted
the latest [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder)
Wi-Fi/BLE analysis firmware running on it, with the display, touch, and 5 GHz
scanning all working.

The catch: **mainline Marauder has no profile for this board.** Its C5 targets
are a Waveshare 3.5" panel, a LilyGo dongle, and bare dev kits — none match this
board's 2.8" 320×240 ST7789 panel with resistive touch. The board's own vendor
docs are written for a *different* firmware (Bruce). So this was a port, not a
config toggle.

## What the board actually is

Confirmed against the silicon, not the listing. With nothing driving the screen
yet, a dark panel is expected — so I talked to the chip directly instead of
trusting the box:

```bash
esptool --port /dev/ttyUSB0 flash-id
# Chip type: ESP32-C5 (revision v1.0)
# Features:  Wi-Fi 6 (dual-band), BT 5 (LE), 802.15.4, 240MHz, 8MB PSRAM
# Flash:     16MB
```

A healthy chip response is proof the board is fine; the blank display just means
no firmware is lighting it. The USB side enumerates through a **CH340 bridge**
(`/dev/ttyUSB0`), not the C5's native USB — worth knowing for the flash step.

> The serial port is `root:dialout`. Rather than add my user to `dialout` and
> re-login, I ran esptool (and later the flasher) from a throwaway root
> container with the device mapped in — no host changes:
> `docker run --rm --device=/dev/ttyUSB0 python:3.11-slim sh -c "pip install -q esptool && python -m esptool ..."`

## The toolchain (the parts that are easy to get wrong)

The C5 only exists in the **ESP32 Arduino core 3.x** line (I pinned **3.3.4**,
the version Marauder's CI uses for C5). On top of that, two patches the stock
core needs for the C5 link to succeed:

```bash
# add the linker flag the C5 build needs
sed -i 's/compiler.c.elf.extra_flags=/compiler.c.elf.extra_flags=-Wl,-zmuldefs /' platform.txt
# the C5 arduino-libs are built without exceptions
sed -i 's/-fexceptions/-fno-exceptions/g'  .../esp32-arduino-libs/**/cpp_flags
```

And the display library has to be a **C5-aware fork of TFT_eSPI** — stock
TFT_eSPI has no ESP32-C5 processor support, so the panel never initializes.

## Writing the board profile

Two pieces. First a TFT_eSPI `User_Setup` for this panel — ST7789, shared SPI
bus, backlight and touch CS per the vendor's published pinout
([`../../projects/marauder-nm-cyd-c5/User_Setup_nm_cyd_c5.h`](../../projects/marauder-nm-cyd-c5/User_Setup_nm_cyd_c5.h)):

```c
#define ST7789_DRIVER
#define TFT_MISO 2   // display, touch and SD all share one FSPI bus
#define TFT_MOSI 7
#define TFT_SCLK 6
#define TFT_CS  23
#define TFT_DC  24
#define TFT_RST -1   // display reset tied to the chip reset
#define TFT_BL  25
#define TOUCH_CS 1
```

Second, a new `NM_CYD_C5` board profile in Marauder's `configs.h`: the
resistive-touch CYD feature set, built for the C5 radio. The full patch is at
[`../../projects/marauder-nm-cyd-c5/nm_cyd_c5_configs.patch`](../../projects/marauder-nm-cyd-c5/nm_cyd_c5_configs.patch).
The key flags:

```c
#define HAS_CYD_TOUCH      // XPT2046 resistive touch path
#define HAS_CYD_PORTRAIT   // 240x320 portrait geometry
#define HAS_DUAL_BAND      // the whole point — 5 GHz
#define HAS_PSRAM          // 8 MB PSRAM
#define HAS_NIMBLE_2
#define HAS_IDF_3
```

## Two bugs the port hit

Both were conflicts from combining feature flags that no existing board combines
(a C5 radio *and* a classic-CYD resistive display).

**1. SD interface — a member that was never declared.**

```
error: class 'SDInterface' does not have any field named '_cs'
```

`SDInterface` declares its SPI members under mutually exclusive `#if`s: the
`HAS_CYD_TOUCH` path uses a shared-bus `spiExt`, while the `HAS_C5_SD` path uses
`_spi`/`_cs`. I had defined **both** flags, so the header took the touch branch
(declaring `spiExt`) while the C5 constructor still referenced `_spi`/`_cs`.
Fix: drop `HAS_C5_SD` and let SD ride the shared `spiExt` path — which actually
matches this board, where display, touch, and SD are all on one bus.

**2. A `#define` that clobbered an `enum`.**

```
configs.h: error: expected identifier before numeric constant
   #define SPI_SCK 6
```

The error pointing at my own `#define` was the tell: GCC blames the macro's
definition when the *expansion* breaks code elsewhere. The CYD SD path declares
its pins as an enum derived from the SD macros —
`enum { SPI_SCK = SD_SCK, ... }` — so `#define SPI_SCK 6` rewrote that into
`enum { 6 = SD_SCK }`. Fix: don't define those three; the code already derives
them from `SD_SCK`/`SD_MISO`/`SD_MOSI`.

## Build & flash

```bash
arduino-cli compile \
  --fqbn esp32:esp32:esp32c5:FlashSize=16M,PartitionScheme=default_8MB,PSRAM=enabled \
  --build-property "compiler.cpp.extra_flags=-DNM_CYD_C5" \
  --output-dir build  esp32_marauder
```

The C5 flashes at non-default offsets — **bootloader at `0x2000`**, not `0x1000`:

```bash
esptool --chip esp32c5 --baud 921600 --before default_reset --after hard_reset \
  write_flash -z 0x2000 bootloader.bin 0x8000 partitions.bin 0x10000 app.bin
```

## Verify

Flashed clean, verified, booted straight into Marauder: display crisp and
correctly oriented, resistive touch navigating menus, and — the point of the
whole exercise — a Wi-Fi scan showing **5 GHz channels (36–165) alongside the
2.4 GHz 1/6/11**. Dual-band confirmed on real hardware.

A nice tell that the port's memory config took: Marauder's status bar shows both
a `D:` (internal DRAM) and `P:` (PSRAM) usage figure — the second line only
appears when `HAS_PSRAM` is set, so seeing `P:` at all confirms the 8 MB PSRAM
is recognized.

## Lesson

When you combine two feature sets that upstream never combines, the compiler
errors show up far from the cause. The SD member error was a *declaration* masked
by flag precedence; the enum error was a macro clobbering an identifier, which
GCC reports at the `#define`, not the use. Read the "in expansion of macro …"
notes — they point at the real site. And always ID the silicon with esptool
before trusting what a board is sold as; "C5" vs plain ESP32 is the difference
between a one-line config and a full port.

---

*Board config and the full `configs.h` patch:
[`projects/marauder-nm-cyd-c5/`](../../projects/marauder-nm-cyd-c5/).*
