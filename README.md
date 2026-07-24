# srne-scc-esphome

ESPHome configuration for reading data from SRNE MPPT Solar Charge Controllers (SCCs) over BLE, with support for PIN-protected pairing.

This is known to work with SRNE-based controllers sold under various brands including VEVOR, and likely others that share the same SRNE Bluetooth protocol.

## Features

- Connects to up to two SCC controllers simultaneously (labelled "Roof" and "Ground" — rename to suit your setup)
- Supports PIN-protected BLE pairing (required on newer built-in Bluetooth adapters)
- Exposes a full set of sensors per controller: battery, PV, load voltage/current/power, temperatures, daily and total energy stats, charging status
- Load output switch control
- Each controller appears as a sub-device in Home Assistant

## Hardware

Tested on an **M5Stack AtomS3U** (ESP32-S3). Any ESP32 with BLE support and sufficient flash should work — adjust the `esp32:` block accordingly.

## Setup

1. Copy `srne-scc-ble.yaml` and `scc_utilities.h` into your ESPHome config directory.
2. Copy `secrets.yaml.example` to `secrets.yaml` (if you don't already have one) and fill in your values.
3. Edit the `substitutions` block in `srne-scc-ble.yaml`:
   - Set `ble_mac_roof` and `ble_mac_ground` to the BLE MAC addresses of your controllers.
   - If you only have one controller, remove the Ground SCC sections.
4. If your controller does **not** require a PIN, remove the `on_passkey_request` blocks and the `io_capability: keyboard_only` line.
5. Flash to your ESP32 via the ESPHome dashboard or CLI.

## PIN Pairing

Some SRNE controllers with built-in Bluetooth require a numeric PIN to pair (set during first connection via the SRNE/Renogy BT app). This config handles that automatically using ESPHome's `on_passkey_request` callback.

**Important:** `io_capability: keyboard_only` in the `esp32_ble:` block is required to trigger the passkey exchange. Without it, the device will attempt "Just Works" pairing which these controllers reject.

The PIN is stored in `secrets.yaml` as `srne_scc_ble_pin`.

## Attribution

The BLE communication protocol and initial ESPHome implementation are based on [renogy-bt-esphome](https://github.com/mavenius/renogy-bt-esphome) by [@mavenius](https://github.com/mavenius).

This fork adds:
- PIN/passkey-based BLE pairing support
- Dual-controller support via a shared C++ parse helper (`scc_utilities.h`)
- ESPHome sub-device grouping so each controller appears as its own device in Home Assistant
- Generic SRNE/SCC labelling (not Renogy-specific)
