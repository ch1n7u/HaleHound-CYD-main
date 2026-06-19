# HaleHound-CYD (Modified Edition)

**ESP32-DIV HaleHound Edition for Cheap Yellow Display**  
*Modified and Maintained by CH1N7U | Base Firmware v3.1.0*

[![PlatformIO](https://img.shields.io/badge/PlatformIO-Build-brightgreen.svg)](https://platformio.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Base Board](https://img.shields.io/badge/Board-ESP32%20%2F%20ESP32--S3-orange.svg)](https://github.com/JesseCHale/HaleHound-CYD)

---

## Overview

**HaleHound-CYD** is a multi-protocol offensive security toolkit built for the "Cheap Yellow Display" (CYD) platform. It ports the full ESP32-DIV offensive security suite to the CYD's touchscreen form factor, adding external CC1101 SubGHz, NRF24L01+PA+LNA 2.4GHz, and GPS radios via the CYD's breakout pins.

This version is a **modified derivative work** of the original project maintained by Jesse C. Hale. It introduces **native hardware support for the ESP32-S3 N16R8 Cheap Yellow Display** equipped with a 2.8" SPI TFT touch ILI9341 display. 

Every attack module from the original ESP32-DIV and HaleHound-CYD is present: full touchscreen navigation, EAPOL/PMKID capture, Karma attacks, wardriving with GPS logging, UART serial monitor, and OTA firmware updates from an SD card. All radios transmit at maximum power without safety nets.

---

## Modifications by CH1N7U

This fork introduces the following modifications and enhancements to the base project:

1. **Native ESP32-S3 Support (`CYD_S3`)**:
   - Added support for the S3 variant of the board (`esp32-s3-n16r8` environment in [platformio.ini](platformio.ini)).
   - Remapped the HSPI TFT, SPI Touch, and shared VSPI buses to S3-specific GPIO configurations.
   - Configured custom GPIO pins for external radios (CC1101, NRF24) and GPS modules matching the S3 dev board pinout.
2. **PlatformIO Default Build Targets**:
   - Configured PlatformIO to build for `esp32-s3-n16r8` by default, enabling S3 users to compile and flash out-of-the-box.
3. **Deconfliction Refinements**:
   - Handled S3 PSRAM configurations and SPI frequency mappings to maintain bus stability when SD card, NRF24, and CC1101 share the SPI interface.

---

## Hardware Compatibility

HaleHound-CYD supports the following board configurations:

| Board Model | MCU | Display Type | Touch Type | S3 Flag | Status |
|-------------|-----|--------------|------------|---------|--------|
| **ESP32-2432S028 (2.8")** | ESP32-D0WDQ6 | 2.8" ILI9341 (240x320) | XPT2046 Resistive | `CYD_28` | **Supported** (Original) |
| **ESP32-3248S035 (3.5")** | ESP32-D0WDQ6 | 3.5" ST7796 (320x480) | GT911 Capacitive | `CYD_35` | **Supported** (Experimental) |
| **ESP32-S3 N16R8 (2.8")** | ESP32-S3-WROOM-1 | 2.8" ILI9341 (240x320) | XPT2046 Resistive | `CYD_S3` | **Added by CH1N7U** |

### Feature Comparison: Original vs. S3 Modified Version

| Feature | Original ESP32 Edition (`CYD_28` / `CYD_35`) | Modified ESP32-S3 Edition (`CYD_S3`) |
|---------|----------------------------------------------------|--------------------------------------|
| **Processor** | Dual-core Tensilica LX6 (240 MHz) | Dual-core Tensilica LX7 (240 MHz, vector instructions) |
| **Flash Memory** | 4MB minimum (usually 4MB on standard CYD) | 16MB QIO |
| **PSRAM** | None or 4MB (board variant dependent) | 8MB OPI PSRAM |
| **SPI Buses** | HSPI (Display) + VSPI (Shared Radios) + SoftSPI (Touch) | HSPI (Display/Touch) + VSPI (Shared Radios) |
| **Backlight PWM Pin** | GPIO 21 (2.8") / GPIO 27 (3.5") | GPIO 6 |
| **Touch IRQ Pin** | GPIO 36 | 255 (Disabled to prevent interrupt storms) |

---

## Complete Wiring Guide

### SPI Bus Architecture

Due to the limited breakout pins on the CYD, the SD Card, CC1101, and NRF24L01 modules share the primary VSPI bus. Each device has a dedicated Chip Select (CS) pin. The firmware uses an SPI Manager (`spi_manager.cpp`) to handle mutual exclusion.

```
 ESP32/ESP32-S3 Shared VSPI Bus (SD Card, CC1101, NRF24)
 ┌────────────────────────────────────────────────────────┐
 │   SCK (Shared Clock)   ──────┬──────────┬──────────┐   │
 │   MOSI (Shared Master Out) ──┼──────┐   │          │   │
 │   MISO (Shared Master In)  ──┼──────┼───┼──────┐   │   │
 │                              │      │   │      │   │   │
 │                           ┌──┴──┐┌──┴──┐├──┴──┐┌──┴──┐ │
 │                           │ SD  ││N1101││NRF24││GPS  │ │
 │                           └─────┘└─────┘└─────┘└─────┘ │
 └────────────────────────────────────────────────────────┘
```

> [!IMPORTANT]
> Only **one** SPI device can be active at a time. The CS pins of inactive devices are automatically held HIGH (disabled) while the target device is pulled LOW (active) during transmission.

---

### Pin Reference Table

The following table maps the GPIO assignments for all supported board profiles defined in [cyd_config.h](cyd_config.h):

| GPIO Function | ESP32 CYD 2.8" (`CYD_28`) | ESP32 CYD 3.5" (`CYD_35`) | ESP32-S3 CYD 2.8" (`CYD_S3`) | Connector Type & Notes |
|---------------|:-------------------------:|:-------------------------:|:----------------------------:|------------------------|
| **BOOT Button** | GPIO 0 | GPIO 0 | GPIO 0 | Built-in (active LOW) |
| **TFT MISO** | GPIO 12 | GPIO 12 | GPIO 8 | HSPI Display Bus |
| **TFT MOSI** | GPIO 13 | GPIO 13 | GPIO 17 | HSPI Display Bus |
| **TFT SCLK** | GPIO 14 | GPIO 14 | GPIO 18 | HSPI Display Bus |
| **TFT CS** | GPIO 15 | GPIO 15 | GPIO 7 | HSPI Display Bus |
| **TFT DC** | GPIO 2 | GPIO 2 | GPIO 15 | HSPI Display Bus |
| **TFT RST** | -1 (EN Reset) | -1 (EN Reset) | GPIO 16 | Reset Line |
| **TFT Backlight** | GPIO 21 | GPIO 27 | GPIO 6 | Backlight PWM control |
| **Touch CS** | GPIO 33 | GPIO 21 (RST) | GPIO 4 | XPT2046 / GT911 |
| **Touch CLK** | GPIO 25 | GPIO 32 (SCL) | GPIO 18 (Shared) | SPI Clock / I2C Clock |
| **Touch MOSI** | GPIO 32 | GPIO 33 (SDA) | GPIO 17 (Shared) | SPI MOSI / I2C Data |
| **Touch MISO** | GPIO 39 | N/A | GPIO 8 (Shared) | SPI MISO |
| **Touch IRQ** | GPIO 36 | GPIO 25 (INT) | 255 (Disabled) | Interrupt Line |
| **Shared SCK** | GPIO 18 | GPIO 18 | GPIO 13 | Shared VSPI Clock |
| **Shared MOSI** | GPIO 23 | GPIO 23 | GPIO 12 | Shared VSPI MOSI |
| **Shared MISO** | GPIO 19 | GPIO 19 | GPIO 11 | Shared VSPI MISO |
| **SD Card CS** | GPIO 5 | GPIO 5 | GPIO 3 | Built-in MicroSD slot |
| **CC1101 CS** | GPIO 27 | GPIO 26 | GPIO 46 | CC1101 Chip Select |
| **CC1101 GDO0 (TX)**| GPIO 22 | GPIO 22 | GPIO 9 | CN1 Header / P3 Header |
| **CC1101 GDO2 (RX)**| GPIO 35 | GPIO 35 | GPIO 10 | P3 Header (Input Only) |
| **NRF24 CSN** | GPIO 4 | GPIO 4 | GPIO 14 | Repurposed RGB Red LED Pin |
| **NRF24 CE** | GPIO 16 | GPIO 16 | GPIO 21 | Repurposed RGB Green LED Pin |
| **NRF24 IRQ** | GPIO 17 | GPIO 17 | -1 (Disabled) | Repurposed RGB Blue Pin (Optional) |
| **GPS RX** | GPIO 3 | GPIO 3 | GPIO 39 | P1 RX Pin (Remapped UART2 RX) |
| **Serial Mon RX** | GPIO 3 / GPIO 26 | GPIO 3 / -1 | GPIO 43 / -1 | Shared RX / Speaker Pin |
| **Serial Mon TX** | GPIO 1 | GPIO 1 | GPIO 44 | Shared TX |
| **Battery ADC** | GPIO 34 | GPIO 34 | GPIO 34 | Analog divider check (GPIO34) |

> [!WARNING]
> Do not use pins **GPIO 6 through GPIO 11** on standard boards or equivalent strapping/flash SPI pins on the S3, as they are hardwired to the internal SPI flash chip. Accessing them will crash the MCU.

---

### Wiring Diagrams Placeholder

*(Refer to [radio_test.cpp](radio_test.cpp)'s built-in multi-page TFT diagrams for KiCad-style wiring traces on-screen).*

```
[ WIRING DIAGRAM GRAPHICS PLACEHOLDER ]
- NRF24 to CYD 2.8 / CYD S3 Connections
- CC1101 Red HW-863 Board Pinouts
- GT-U7 / NEO-6M GPS integration to P1 JST Connector
```

---

## Menu Tree

The menu system is optimized for touchscreen navigation. Tap the skull buttons in the 2x4 main grid to enter submenus:

```
HALEHOUND-CYD v3.1.0
│
├── WiFi 
│   ├── Packet Monitor ......... Real-time 802.11 frame capture and graph
│   ├── Beacon Spammer ......... Flood custom or random SSIDs
│   ├── WiFi Deauther .......... Targeted deauth frames (tap scanned AP)
│   ├── Probe Sniffer .......... Passive probe harvest with Evil Twin link
│   ├── WiFi Scanner ........... Scan APs -> Tap-to-Deauth or Clone (GARMR)
│   ├── Captive Portal ......... GARMR Evil Twin credential harvesting
│   ├── Station Scanner ........ Client device scanner & deauth handoff
│   ├── Auth Flood ............. 802.11 auth frame exhaustion attack
│   └── Back to Main Menu
│
├── Bluetooth
│   ├── BLE Jammer ............. Flood advertisement channels (Ch37/38/39)
│   ├── BLE Spoofer ............ iOS/Android/Windows/CHAOS pairing spam
│   ├── BLE Beacon ............. Custom iBeacon/Eddystone beacons
│   ├── Sniffer ................ Passive BLE traffic & RSSI analyzer
│   ├── BLE Scanner ............ Discovery list with details view
│   ├── WhisperPair ............ Google Fast Pair CVE-2025-36911 scanner
│   ├── AirTag Detect .......... Apple FindMy tracker scanner
│   ├── Stalkerware Detect ..... Multi-platform tracker detector (Google/Samsung/Tile/Chipolo)
│   └── Back to Main Menu
│
├── 2.4GHz (NRF24)
│   ├── Scanner ................ Continuous channel scanner (0-125)
│   ├── Spectrum Analyzer ...... Visual RF waterfall spectrum display
│   ├── WLAN Jammer ............ 2.4GHz broadband carrier wave jammer
│   ├── Proto Kill ............. Multi-protocol disruption sweep
│   └── Back to Main Menu
│
├── SubGHz (CC1101)
│   ├── Replay Attack .......... Record and replay ASK/OOK, 2-FSK signals
│   ├── Brute Force ............ Iterative code transmitter (fixed code)
│   ├── SubGHz Jammer .......... Wideband carrier sweep
│   ├── Spectrum Analyzer ...... Real-time SubGHz frequency activity
│   ├── Saved Profile .......... Load saved captures from SD
│   └── Back to Main Menu
│
├── SIGINT
│   ├── EAPOL Capture .......... Harvest WPA handshakes / PMKID
│   ├── Karma Attack ........... Respond to probe requests with matching SSIDs
│   ├── Wardriving ............. GPS-logged WiFi AP mapping
│   ├── Saved Captures ......... Browse collected handshakes on SD
│   └── Back to Main Menu
│
├── Tools
│   ├── Serial Monitor ......... UART terminal passthrough (P1 / Speaker)
│   ├── Update Firmware ........ OTA flash of .bin files from SD card
│   ├── Touch Calibrate ........ Interactive resistive touchscreen calibration
│   ├── GPS .................... NMEA parses, Fix state, Live sat view
│   ├── Radio Test ............. SPI connection diagnostics and wiring diagrams
│   └── Back to Main Menu
│
├── Settings
│   ├── Brightness ............. Backlight PWM percentage adjuster
│   ├── Screen Timeout ......... Inactivity screen sleep (30s to Never)
│   ├── Swap Colors ............ BGR to RGB panel toggle
│   ├── Invert Display ......... Invert screen colors
│   ├── Color Mode ............. Default, Colorblind (Deuteranopia), High Contrast
│   ├── Rotation ............... Orientation compensator (0°, 90°, 180°, 270°)
│   ├── Device Info ............ System specifications and statistics
│   └── Back to Main Menu
│
└── About
    └── Credits & armed systems overview
```

---

## Detailed Attack Modules

### WiFi Attacks
All WiFi attacks run on the ESP32's internal 2.4GHz radio at the maximum allowed transmission level (`esp_wifi_set_max_tx_power(82)` which equates to **+20.5 dBm**).
* **WiFi Scanner & Deauther Handoff**: Scanning for access points allows you to tap any target AP to clone it directly into the **GARMR Captive Portal** or hand it off to the **Deauther** which targets it on its exact broadcast channel.
* **Captive Portal (GARMR)**: Employs a custom captive portal layout (defined in [portal_pages.h](portal_pages.h)). Hijacks DNS requests and redirects them to credential harvesting templates.
* **Auth Flood**: Floods target access points with mock 802.11 authentication packets to overflow client association tables.

### Bluetooth Attacks
BLE attacks leverage the ESP32's built-in Bluetooth engine. 
* **Stalkerware Detect**: Continuous BLE scanner that parses packets for tracker signatures. Identifies Google Find My Device (UUID `0xFEAA`), Samsung SmartTag (UUID `0xFD5A`), Tile (UUID `0xFEED`), Chipolo (UUID `0xFE33`), and Apple AirTag (Manufacturer `0x004C` type `0x12`). Details include RSSI distance estimates, battery levels, status bytes, and time tracking.
* **WhisperPair (CVE-2025-36911)**: Scans for Fast Pair devices and initiates a GATT check to verify if the Key-Based Pairing characteristic is exposed outside pairing mode.
* **BLE Jammer**: Uses the NRF24's continuous carrier wave feature to flood BLE advertising channels (37, 38, 39) or connected data streams.

### NRF24 Attacks (2.4 GHz)
Requires an external NRF24L01+PA+LNA module wired to the shared SPI bus.
* **WLAN Jammer**: Sweeps channels 0-125 using a carrier wave command to block WiFi, BLE, and Zigbee bands.
* **Spectrum Analyzer**: Sweeps the 2.4GHz band and renders a real-time signal strength waterfall display.

### CC1101 Attacks (SubGHz)
Requires an external CC1101 module wired to the shared SPI bus.
* **Replay Attack**: Captures ASK/OOK or 2-FSK signals (e.g., 315 MHz, 433.92 MHz, 868 MHz) and replays them at maximum power (`setPA(12)`). Captures can be stored on the SD card.
* **Brute Force**: Iterates through fixed code spaces for older gate and garage door openers.

---

## SD Card Directory Structure

Formated as FAT32. The SD card is utilized for saving handshake captures, wardriving telemetry, and loading update binaries:

```
/sd/
├── eapol/             ← Hashcat/John compatible captures (.hc22000)
│   ├── target_ap_1.hc22000
│   └── ...
├── wardriving/        ← Wardrive CSV logs (latitude, longitude, RSSI, BSSID)
│   ├── wardrive_20260619.csv
│   └── ...
└── firmware/          ← OTA update bin folder
    └── halehound-s3.bin
```

---

## Build and Flash Guide

### 1. Build from Source (PlatformIO)

PlatformIO is the recommended environment for compiling and flashing the firmware (especially for the ESP32-S3 version).

**Prerequisites**:
- [PlatformIO Core/IDE](https://platformio.org/) installed on your machine.
- Python 3.10 to 3.13.

**Build and Upload Command**:
```bash
# S3 Target (Default env)
pio run -e esp32-s3-n16r8 --target upload

# Standard 2.8" Target (Uncomment standard env in platformio.ini first)
# pio run -e esp32-cyd --target upload
```

---

### 2. Flashing Pre-Compiled Binaries (Standard ESP32 Only)

For non-S3 boards, pre-compiled binaries are provided in the [flash_package/](flash_package/) directory.

#### Flash via ESP Web Flasher (Browser Method)
1. Open [esp.huhn.me](https://esp.huhn.me) in Chrome, Edge, or Opera.
2. Connect your Cheap Yellow Display to your PC using a micro-USB/USB-C data cable.
3. Click **Connect** and select the matching COM port.
4. **Single-File Method**:
   - Set the address to `0x0`
   - Select `HaleHound-CYD-FULL.bin` (or `HaleHound-CYD-HAT-FULL.bin` if using the NM-RF-Hat).
5. Click **Program** and wait for completion.

#### Flash via esptool (Command Line)
```bash
# Flashing standard FULL binary
esptool.py --chip esp32 --baud 460800 write_flash 0x0 flash_package/HaleHound-CYD-FULL.bin
```

---

## Screenshots & UI Reference Placeholder

```
[ SCREENSHOT PLACEHOLDER ]
- Splash Screen (Flaming Skull Background & Glitch Title)
- Main Grid Menu Layout (Resistive / Capacitive Touch Zones)
- Wardriving & GPS Satellite telemetry page
- Radio Test Tool Diagnostic and Block Diagram Output
```

---

## Changelog

### v3.1.0 (Current Release)
- **ESP32-S3 Hardware Integration**: Added default PlatformIO env `esp32-s3-n16r8` and pinout configuration mapping in `cyd_config.h` (introduced by CH1N7U).
- **Stalkerware Detect**: Added multi-platform BLE tracker scanner (Google FMDN, SmartTag, Tile, Chipolo, AirTag).
- **WhisperPair**: Exposed Fast Pair vulnerability GATT probing check.
- **Accessibility Color Mode**: Added Deuteranopia (blue/yellow) and High Contrast settings.
- **Invert Display**: Added setting to toggle native LCD inversion registers.
- **Bug Fixes**: Resolved EAPOL capture exit crashes; improved SPI arbitration.

---

## Credits & Acknowledgements

- **Original Project**: **HaleHound-CYD** by [Jesse C. Hale](https://github.com/JesseCHale).  
  *Based on HaleHound-CYD by Jesse C. Hale (https://github.com/JesseCHale/HaleHound-CYD)*
- **Original Firmware Core**: **ESP32-DIV** by CiferTech.
- **S3 Hardware Port**: Maintained and configured by **CH1N7U**.
- **Community Contributions**:
  - **Duggie**: Concept design for Stalkerware Detect, EAPOL exit path debug reports.

---

## License

This project is licensed under the MIT License.

```
Copyright (c) 2026 CH1N7U (ESP32-S3 Port & Modifications)
Copyright (c) 2026 Jesse C. Hale (HaleHound-CYD base project)
Copyright (c) 2023 CiferTech (Original ESP32-DIV)
```

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
