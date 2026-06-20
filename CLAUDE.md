# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an **Arduino/ESP32 project** that emulates a DCF77 radio time signal (German standard, 77.5 kHz carrier). An ESP32 fetches the current time via NTP, encodes it into the DCF77 pulse format, and outputs it on a configurable GPIO pin. Nearby DCF77-compatible clocks/weather stations receive and synchronize to this signal.

## Build & Flash

There is no Makefile or PlatformIO config. Build and upload using **Arduino IDE 1.8+**:

1. Open `DFC77_ESP32/DFC77_ESP32.ino` in Arduino IDE — the IDE automatically loads all 5 `.ino` tabs.
2. Install ESP32 board support via Boards Manager (`https://dl.espressif.com/dl/package_esp32_index.json`).
3. Select board: **ESP32 Dev Module** (or Wemos D1 Mini32).
4. Upload via USB at 115200 baud.
5. Monitor serial output at **115200 baud** for debug output.

No external libraries beyond the ESP32 Arduino core are required (`WiFi.h`, `Ticker.h`, `time.h` are all included with the ESP32 board package).

## Required Setup Before Compiling

Create `DFC77_ESP32/credentials.h` (not in repo) with:

```cpp
const char* ssid = "YourSSID";
const char* password = "YourPassword";
```

Alternatively, hardcode credentials directly in `DFC77_ESP32.ino` (lines ~22–23).

## Key Configuration (`DFC77_ESP32.ino`)

| Constant | Default | Purpose |
|---|---|---|
| `ANTENNAPIN` | `15` | GPIO for DCF77 signal output (connect antenna wire here) |
| `LEDBUILTIN` | `5` | GPIO for status LED (inverted logic for Wemos boards) |
| `CONTINUOUSMODE` | commented out | Uncomment for 24/7 operation (reboots every 6 h for NTP resync) |
| `minuteToWakeUp` | `55` | Minute to wake from deep sleep (cron mode) |
| `minuteToSleep` | `8` | Minute to re-enter deep sleep (cron mode) |
| `hoursToWakeUp[]` | `{0,1,2,3}` | Hours of day the transmitter is active (cron mode) |
| `ntpServer` | `"es.pool.ntp.org"` | NTP server |
| `TZ_INFO` | CET/CEST | POSIX timezone string |

Note: The README mentions pin 5 as antenna, but the code defines `ANTENNAPIN = 15`. Trust the code.

## Architecture

The project is split across 5 `.ino` files in `DFC77_ESP32/`:

| File | Responsibility |
|---|---|
| `DFC77_ESP32.ino` | `setup()`, `CodeTime()`, `DcfOut()`, `Bin2Bcd()` — core DCF77 encoding & output |
| `WiFi.ino` | `WiFi_on()` / `WiFi_off()` — connect/disconnect with power management |
| `NTP.ino` | `getNTP()` — time sync with retry loop |
| `SHOW_TIME.ino` | `show_time()` — serial debug output |
| `SLEEP_CRON.ino` | `cronCheck()`, `sleepForMinutes()` — deep-sleep scheduling |

**Execution model:** `loop()` is empty. Everything is driven by a `Ticker` interrupt firing every 100 ms, which calls `DcfOut()`. `setup()` syncs to a second boundary before attaching the Ticker to ensure phase alignment.

**DCF77 encoding (`CodeTime()`):** Populates the 60-element `impulseArray[]` with pulse widths (0 = no pulse, 1 = 100 ms / binary 0, 2 = 200 ms / binary 1) for the *next* minute. Time fields use BCD encoding via `Bin2Bcd()`. Parity bits sit at positions 28 (minutes), 35 (hours), and 58 (date).

**Power modes:**
- *Cron mode* (default): transmits during a configurable window each day, sleeps otherwise via ESP32 deep sleep.
- *Continuous mode* (`#define CONTINUOUSMODE`): runs 24/7, reboots every 6 hours to re-sync NTP.
- There is a 10-minute grace period after reset (`onTimeAfterReset = 600000 ms`) during which cron sleep is suppressed.
