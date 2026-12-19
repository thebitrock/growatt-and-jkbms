# Growatt SPF 6000 ES Plus and JK-PB BMS in Home Assistant (ESPHome)

**English** · [Українською](README.uk.md)

Two ESPHome configurations, one per device, each for an **M5Stack Atom Lite with the ATOMIC
RS485 Base** talking Modbus RTU:

| Folder | Device | Reads | Can change |
|---|---|---|---|
| [`growatt/`](growatt/) | Growatt **SPF 6000 ES Plus** off-grid inverter | about 60 values: PV, battery, grid input, output, generator, energy, faults, the inverter's settings | 13 settings of the inverter's display menu (output and charge priority, AC input mode, switch points, charge currents, cut-off, restarts, beeps) and its clock |
| [`jk-bms/`](jk-bms/) | **JK-PB** BMS (JK-PB2A16S20P), the host pack of a parallel set | 70 values: cells, current, temperatures, SOC, alarms, settings | 28 protection settings and the charge, discharge and balance switches |

Each folder has its own detailed README, in English and in Ukrainian: wiring, install,
every register with its scale, what each setting does, what is deliberately read only, and the
traps found on the way.

The two boards are independent: either works without the other. On the installation they were
written for, the BMS talks to the inverter over CAN by itself; the ESPHome boards only watch and
adjust.

```mermaid
flowchart LR
    HA["Home Assistant"] -- "ESPHome API (Wi-Fi)" --> G["Atom Lite<br/>growatt"]
    HA -- "ESPHome API (Wi-Fi)" --> J["Atom Lite<br/>jk-bms"]
    G -- "RS485, Modbus RTU<br/>9600 8N1, address 1" --> INV["Growatt SPF 6000 ES Plus"]
    J -- "RS485, Modbus RTU<br/>115200 8N1, address 0" --> BMS["JK-PB host pack"]
    BMS -- "CAN" --> INV
    BMS -- "BMS-to-BMS link" --> BMS2["JK-PB second pack"]
```

## Quick start

1. Get the YAML of the device you have ([`growatt/growatt.yaml`](growatt/growatt.yaml) or
   [`jk-bms/jk-bms.yaml`](jk-bms/jk-bms.yaml)) into your ESPHome folder.
2. Put the keys it needs into your own `secrets.yaml`. Nothing secret is in this repository: Wi-Fi,
   API encryption keys and OTA passwords are all `!secret` references.

   ```yaml
   wifi_ssid: "…"
   wifi_password: "…"
   growatt_api_encryption_key: "…"
   growatt_ota_password: "…"
   jk_bms1_api_encryption_key: "…"
   jk_bms1_ota_password: "…"
   ```

3. Build and flash with ESPHome 2026.12 or newer (2025.12.3 is the oldest the files accept).
4. Add the device in Home Assistant (ESPHome integration).
5. Read the device's README before changing any setting.

## Before you write anything

> [!WARNING]
> Both devices carry a house. A wrong setting on the inverter can move the house to a source that
> cannot carry it; a wrong setting on the BMS can weaken the battery's protection or switch the
> battery off. Both store every write at once.

- Change one value at a time and read it back: both devices can refuse or quietly revert a write
  they do not accept.
- Do not write settings on a timer from an automation (EEPROM wear, and a fight with whoever set
  them by hand).
- A transfer between battery and AC input can drop the inverter's output for a moment.

## Versions

| | |
|---|---|
| ESPHome | built with 2026.12; files require 2025.12.3 or newer |
| Growatt | SPF 6000 ES Plus, Modbus protocol V0.26 (SPF 3000–6000 ES PLUS) |
| JK-PB | JK-PB2A16S20P, hardware 15A, firmware 15.41; register map from firmware V19.30 |

## Related

- [thebitrock/jkbms](https://github.com/thebitrock/jkbms) — the full JK-PB protocol documentation
  (Modbus register map, Bluetooth, CAN, charge stages and SOC).
