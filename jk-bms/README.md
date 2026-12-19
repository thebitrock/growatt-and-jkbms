# JK-PB BMS over RS485 (ESPHome)

**English** · [Українською](README.uk.md) · [Back to the repository](../README.md)

[`jk-bms.yaml`](jk-bms.yaml) turns an M5Stack Atom Lite with the ATOMIC RS485 Base into a
Modbus RTU master for a **JK-PB** battery management board ("JK Inverter BMS"). It reads the
cells, current, temperatures, SOC and alarms, and lets Home Assistant **change 28 protection
settings** and switch charging, discharging and balancing.

It was written for two 16S LiFePO4 packs with **JK-PB2A16S20P** boards (hardware 15A,
firmware 15.41) in a parallel set behind a Growatt inverter. The full protocol is documented
separately: **[thebitrock/jkbms](https://github.com/thebitrock/jkbms)** (register map, Modbus
rules, Bluetooth, charge stages and SOC). This document covers what the config does with it.

> [!WARNING]
> This board protects a large battery. A wrong setting can weaken the protection or switch the
> battery — and the house — off. Every accepted write is stored in the BMS's EEPROM at once.
> Read [Before you change a setting](#before-you-change-a-setting) first.

- [Hardware and wiring](#hardware-and-wiring)
- [Install](#install)
- [Which pack it reads: address 0](#which-pack-it-reads-address-0)
- [Bus settings and polling](#bus-settings-and-polling)
- [Before you change a setting](#before-you-change-a-setting)
- [What you can change](#what-you-can-change)
- [What is read only, and why](#what-is-read-only-and-why)
- [Everything it reads](#everything-it-reads)
- [Byte addresses: the trap behind every write](#byte-addresses-the-trap-behind-every-write)
- [What was checked](#what-was-checked)

## Hardware and wiring

| Part | Detail |
|---|---|
| Controller | M5Stack Atom Lite (ESP32-PICO), board `m5stack-atom`, framework ESP-IDF |
| RS485 | M5Stack ATOMIC RS485 Base: TX = GPIO19, RX = GPIO22 |
| BMS side | An RS485 port of the BMS set to protocol **1 (Modbus RTU)**: A to A, B to B |
| Serial format | 115200 baud, 8N1 |
| Modbus address | The pack address set by the DIP switches — here **0** (see below) |

The BMS has two serial ports and a CAN port; each has its own protocol number. On this
installation the first serial port is protocol 1 (this board), CAN is protocol 3 (the Growatt
inverter) and the second serial port links the packs of the parallel set.

## Install

1. Copy `jk-bms.yaml` to your ESPHome folder.
2. Add these keys to your `secrets.yaml`:

   ```yaml
   wifi_ssid: "…"
   wifi_password: "…"
   jk_bms1_api_encryption_key: "…"   # 32 bytes, base64
   jk_bms1_ota_password: "…"
   ```

3. Check the substitutions at the top of the file:

   ```yaml
   substitutions:
     name: jk-bms            # the device name in ESPHome and Home Assistant
     pack2_name: "Pack 1"    # the prefix of every entity name
     addr_pack2: "0"         # the Modbus address = the pack address (DIP switches)
     modbus_controller_update_interval: "7s"
   ```

   The internal IDs say `pack2`/`bms2` for history: the file once read two packs. Only the
   names that Home Assistant shows come from `pack2_name`.
4. Build and flash (ESPHome **2025.12.3 or newer**; built with **2026.12**, which has
   `expect_broadcast_write_response`, used below).

## Which pack it reads: address 0

A JK pack answers Modbus only at its own pack address. In a parallel set the pack with address 0
(all DIP switches off) is the **host**: it collects the other packs over the BMS-to-BMS link and
reports the set to the inverter. The host also answers Modbus at address 0.

Address 0 is the broadcast address in standard Modbus, so ESPHome refuses it unless told:

```yaml
modbus_controller:
  - id: bms2
    address: 0
    allow_broadcast_read: true              # read address 0 like any other
```

and every write entity carries `expect_broadcast_write_response: true`, so ESPHome waits for the
BMS's reply instead of sending the write as a fire-and-forget broadcast.

**This board therefore reads and writes the host pack only.** The second pack (address 1) is not
on this wire: polling address 1 here gave no answer at all. Its settings are not changed by this
board. Values such as SOC and current are the host pack's own, not the set's.

## Bus settings and polling

```yaml
modbus:
  send_wait_time: 250ms   # how long to wait for a reply (ESPHome's default became 2 s in 2026.7)
  turnaround_time: 50ms   # the pause after a reply; at 20 ms this BMS missed every second request
```

Two controllers poll the same address:

| Controller | Every | What |
|---|---|---|
| `bms2` | 7 s | Telemetry (0x1200–0x12FC), the function bits (0x1114) |
| `bms2_slow` | 98 s | Settings (0x1000–0x1084), the MOS switches, RCV/RFV time (0x1504) |

ESPHome 2026.12 removed `skip_updates`; a second controller with a longer interval is how a group
of registers is read less often now. After a change, the new value shows at the next slow poll
(up to 98 s) — the entity shows the written value at once, the poll confirms it.

## Before you change a setting

- **Every accepted write goes to EEPROM at once.** Do not drive these numbers from an automation
  on a timer.
- **The voltage thresholds form a chain.** The JK protocol notes say the BMS refuses a write that
  breaks it; that was not tried on this firmware, and the ranges in Home Assistant do not check
  the chain — keep it yourself:

  ```
  power-off < UVP < SOC 0 % < UVP recovery < OVP recovery < SOC 100 % < RCV < OVP
  ```

  To raise a group, write from the top (OVP first). To lower a group, write from the bottom
  (power-off first). If the BMS refuses a write, the device log shows the error and the next poll
  brings the old value back — so check the value after the next poll.
- **Turning discharging off cuts power to the load.** If the inverter runs the house from this
  battery, the house goes dark.
- **Only the host pack changes.** Packs in a parallel set should normally have the same
  protection settings. Set the other pack to match (with its own app or board).
- **The ranges in the file are this installation's guard rails** for a 16S LiFePO4 pack — a typo
  such as 36.5 instead of 3.65 is refused by Home Assistant before it reaches the BMS. They are
  narrower than the BMS's own limits. Widen them in the YAML if your pack needs it.
- There is no authentication on the bus. Anyone who can reach the board's API can change these
  settings; keep the API encrypted (the key in `secrets.yaml`).

## What you can change

All settings are `number` entities in Home Assistant's *Configuration* category, shown as an
input box, not a slider. Each is read and written at its own address with function 0x10 (two
registers for a 32-bit value).

### Cell voltages

| Address | Entity | Range here | What it does |
|---|---|---|---|
| 0x100C | Pack 1 cell OVP | 3.400–3.750 V | Over-voltage protection: if any cell is above it, the **charge** MOS turns off. |
| 0x1010 | Pack 1 cell OVPR | 3.300–3.600 V | OVP recovery: charging returns when all cells are below it. |
| 0x1020 | Pack 1 cell RCV | 3.350–3.650 V | Requested charge voltage per cell; the BMS asks the inverter for RCV × cell count. |
| 0x1024 | Pack 1 cell RFV | 3.300–3.500 V | Float voltage per cell, asked for after the RCV time when float mode is on. |
| 0x1018 | Pack 1 sOC-100% | 3.300–3.600 V | When the highest cell stays at or above it, SOC is set to 100 %. Also the gate for the change to float. |
| 0x101C | Pack 1 sOC-0% | 2.500–3.200 V | The voltage that counts as 0 %. |
| 0x1008 | Pack 1 cell UVPR | 2.600–3.300 V | UVP recovery: discharging returns when all cells are above it. |
| 0x1004 | Pack 1 cell UVP | 2.500–3.200 V | Under-voltage protection: if any cell is below it, the **discharge** MOS turns off. |
| 0x1028 | Pack 1 system power off | 2.300–3.000 V | Below it the board switches itself off to protect the cells. |
| 0x1000 | Pack 1 smart sleep | 2.500–3.650 V | Smart-sleep voltage (sleep itself is a function bit, not changed here). |

The charge stages (Bulk, Absorption, Float, Re-Bulk) and how RCV, RFV and SOC 100 % act together
are explained in
[How the BMS charges](https://github.com/thebitrock/jkbms/blob/main/docs/charging-and-soc.md).

### Balancing

| Address | Entity | Range here | What it does |
|---|---|---|---|
| 0x1084 | Pack 1 start balance | 3.000–3.600 V | Balancing runs only when the cells are above this voltage… |
| 0x1014 | Pack 1 start balance trigger | 0.003–0.100 V | …and the spread (highest − lowest cell) is above this. |
| 0x1048 | Pack 1 max balance current | 0.3–2.0 A | The balancer's current limit. |

### Currents and delays

| Address | Entity | Range here | What it does |
|---|---|---|---|
| 0x102C | Pack 1 continued charge current | 1–200 A | Charge over-current limit. |
| 0x1030 | Pack 1 charge OCP delay | 2–600 s | How long the charge current may stay above the limit before the charge MOS turns off. |
| 0x1034 | Pack 1 charge OCPR time | 2–600 s | After how long charging turns back on by itself. |
| 0x1038 | Pack 1 continued discharge current | 1–200 A | Discharge over-current limit. |
| 0x103C | Pack 1 discharge OCP delay | 10–600 s | How long the discharge current may stay above the limit. |
| 0x1040 | Pack 1 discharge OCPR time | 2–600 s | After how long discharging turns back on. |
| 0x1044 | Pack 1 sCPR time | 2–600 s | Recovery time after a short circuit. |

### Temperatures

| Address | Entity | Range here | What it does |
|---|---|---|---|
| 0x104C / 0x1050 | Pack 1 charge OTP / OTPR | 30–100 °C | Charging stops above OTP and returns below OTPR. |
| 0x1054 / 0x1058 | Pack 1 discharge OTP / OTPR | 30–100 °C | The same for discharging. |
| 0x105C / 0x1060 | Pack 1 charge UTP / UTPR | 0–20 °C | Charging stops below UTP and returns above UTPR. **The floor is 0 °C on purpose: LiFePO4 must not be charged below freezing** (the BMS itself would accept −45 °C). |
| 0x1064 / 0x1068 | Pack 1 mOS OTP / OTPR | 50–110 °C | MOSFET over-temperature and its recovery. |

Each pair must keep protection beyond recovery (OTP > OTPR, UTP < UTPR).

### Switches

| Address | Entity | Values | What it does |
|---|---|---|---|
| 0x1070 | Pack 1 charging | Off / On | The charge MOS. Off: the battery takes no charge. |
| 0x1074 | Pack 1 discharging | Off / On | The discharge MOS. **Off cuts power to the load.** |
| 0x1078 | Pack 1 balancing | Off / On | The balancer. |

These are `select` entities. In Home Assistant it is worth wrapping "discharging" in a template
switch or a script that asks for confirmation.

## What is read only, and why

| Address | Value | Why not writable |
|---|---|---|
| 0x107C | Battery capacity | **Any write resets SOC** to a rough guess from the cell voltage, even writing the same value. |
| 0x106C | Cell count | A wrong value raises the "cell quantity" alarm. |
| 0x1080 | SCP delay | Its unit does not match the protocol notes (reads 1500 here, the notes give 0–50 µs). Not understood, so not writable. |
| 0x1088–0x1104 | Wire resistance | Calibration; writing a slot past the cell count switched the MOS off for a second in a test. |
| 0x1114 | Function bits (heating, float mode, sleep…) | A bit field where only some bits are writable; float mode is read as a binary sensor. |
| 0x1504 | RCV / RFV time | Two values packed into one register. |
| 0x1600–0x1637 | Commands (calibration, shutdown, presets, factory reset) | Several cannot be undone. Never exposed. |

The **passcode** registers (0x1470…) are not read at all: an earlier version of this file
published the BMS passcode as a text sensor, visible to every Home Assistant user.

## Everything it reads

`Value = raw × factor`; `—` means the raw number. Addresses are JK byte addresses (next section).

| Address | Entity | Type | Unit | Value = raw | Polled every |
|---|---|---|---|---|---|
| 0x106C | Pack 1 cell count | U_DWORD |  | — | 98 s |
| 0x107C | Pack 1 battery capacity | U_DWORD | Ah | × 0.001 | 98 s |
| 0x1080 | Pack 1 sCP delay | U_DWORD | uS | — | 98 s |
| 0x1200 | Pack 1 cell voltage 1 | U_WORD | V | × 0.001 | 7 s |
| 0x1202 | Pack 1 cell voltage 2 | U_WORD | V | × 0.001 | 7 s |
| 0x1204 | Pack 1 cell voltage 3 | U_WORD | V | × 0.001 | 7 s |
| 0x1206 | Pack 1 cell voltage 4 | U_WORD | V | × 0.001 | 7 s |
| 0x1208 | Pack 1 cell voltage 5 | U_WORD | V | × 0.001 | 7 s |
| 0x120A | Pack 1 cell voltage 6 | U_WORD | V | × 0.001 | 7 s |
| 0x120C | Pack 1 cell voltage 7 | U_WORD | V | × 0.001 | 7 s |
| 0x120E | Pack 1 cell voltage 8 | U_WORD | V | × 0.001 | 7 s |
| 0x1210 | Pack 1 cell voltage 9 | U_WORD | V | × 0.001 | 7 s |
| 0x1212 | Pack 1 cell voltage 10 | U_WORD | V | × 0.001 | 7 s |
| 0x1214 | Pack 1 cell voltage 11 | U_WORD | V | × 0.001 | 7 s |
| 0x1216 | Pack 1 cell voltage 12 | U_WORD | V | × 0.001 | 7 s |
| 0x1218 | Pack 1 cell voltage 13 | U_WORD | V | × 0.001 | 7 s |
| 0x121A | Pack 1 cell voltage 14 | U_WORD | V | × 0.001 | 7 s |
| 0x121C | Pack 1 cell voltage 15 | U_WORD | V | × 0.001 | 7 s |
| 0x121E | Pack 1 cell voltage 16 | U_WORD | V | × 0.001 | 7 s |
| 0x1246 | Pack 1 delta cell voltage | U_WORD | V | × 0.001 | 7 s |
| 0x1248 | Pack 1 max voltage cell number | U_WORD |  | — | 7 s |
| 0x1248 | Pack 1 min voltage cell number | U_WORD |  | — | 7 s |
| 0x124A | Pack 1 cell 1 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x124C | Pack 1 cell 2 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x124E | Pack 1 cell 3 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x1250 | Pack 1 cell 4 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x1252 | Pack 1 cell 5 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x1254 | Pack 1 cell 6 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x1256 | Pack 1 cell 7 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x1258 | Pack 1 cell 8 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x125A | Pack 1 cell 9 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x125C | Pack 1 cell 10 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x125E | Pack 1 cell 11 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x1260 | Pack 1 cell 12 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x1262 | Pack 1 cell 13 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x1264 | Pack 1 cell 14 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x1266 | Pack 1 cell 15 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x1268 | Pack 1 cell 16 wire resistance | U_WORD | Ω | × 0.001 | 7 s |
| 0x128A | Pack 1 mosfet temperature | S_WORD | °C | × 0.1 | 7 s |
| 0x1290 | Pack 1 total voltage | U_DWORD | V | × 0.001 | 7 s |
| 0x1294 | Pack 1 power | S_DWORD | W | × 0.001 | 7 s |
| 0x1298 | Pack 1 charging power | S_DWORD | W | × 0.001 | 7 s |
| 0x1298 | Pack 1 discharging power | S_DWORD | W | × 0.001 | 7 s |
| 0x1298 | Pack 1 current | S_DWORD | A | × 0.001 | 7 s |
| 0x1298 | Pack 1 charging current | S_DWORD | A | × 0.001 | 7 s |
| 0x1298 | Pack 1 discharging current | S_DWORD | A | × 0.001 | 7 s |
| 0x129C | Pack 1 temperature sensor 1 | S_WORD | °C | × 0.1 | 7 s |
| 0x129E | Pack 1 temperature sensor 2 | S_WORD | °C | × 0.1 | 7 s |
| 0x12A0 | Pack 1 alarms bitmask | U_DWORD |  | — | 7 s |
| 0x12A4 | Pack 1 balance current | S_WORD | A | — | 7 s |
| 0x12A6 | Pack 1 state of charge | U_WORD | % | — | 7 s |
| 0x12A8 | Pack 1 capacity remaining derived | U_DWORD | Ah | × 0.001 | 7 s |
| 0x12AC | Pack 1 actual battery capacity | U_DWORD | Ah | × 0.001 | 7 s |
| 0x12B0 | Pack 1 charging cycles | U_DWORD |  | — | 7 s |
| 0x12B4 | Pack 1 total charging cycle capacity | U_DWORD | Ah | × 0.001 | 7 s |
| 0x12B8 | Pack 1 state of health | U_WORD | % | lambda | 7 s |
| 0x12BC | Pack 1 total runtime in seconds | U_DWORD | s | — | 7 s |
| 0x12C4 | Pack 1 disacharge OCPR left | U_WORD | s | — | 7 s |
| 0x12C6 | Pack 1 disacharge SCPR left | U_WORD |  | — | 7 s |
| 0x12C8 | Pack 1 charge OCPR left | U_WORD | s | — | 7 s |
| 0x12CA | Pack 1 charge SCPR left | U_WORD | s | — | 7 s |
| 0x12CC | Pack 1 uVPR left | U_WORD | s | — | 7 s |
| 0x12CE | Pack 1 oVPR left | U_WORD | s | — | 7 s |
| 0x12E6 | Pack 1 heating current | S_WORD | A | × 0.001 | 7 s |
| 0x12F8 | Pack 1 temperature sensor 3 | S_WORD | °C | × 0.1 | 7 s |
| 0x12FA | Pack 1 temperature sensor 4 | S_WORD | °C | × 0.1 | 7 s |
| 0x12FC | Pack 1 temperature sensor 5 | S_WORD | °C | × 0.1 | 7 s |
| 0x1504 | Pack 1 rCV Time | U_WORD | h | × 0.1 | 98 s |
| 0x1504 | Pack 1 rFV Time | U_WORD | h | × 0.1 | 98 s |
| 0x1114 | Pack 1 charging float mode | bit 9 |  | — | 7 s |

## Byte addresses: the trap behind every write

JK addresses are **byte offsets**: a 16-bit register covers 2 address units and a 32-bit value
covers 4. The settings are at 0x1000, 0x1004, 0x1008… and a read of N registers at address A
returns the words at A, A+2, A+4…

ESPHome counts in registers. For reading that is harmless: the file reads one block at 0x1000
and picks each value by its **byte** `offset`. But for a write ESPHome computes the address as
*block start + offset ÷ 2* — 2 bytes short of the field. A write of "cell UVP" (byte offset 4)
would go to 0x1002, which the BMS refuses, and in other cases it could land on the neighbouring
field.

So every writable setting in this file is a separate entity **at its own address**, with
`reuse_previous_range: false`, so ESPHome reads it on its own and writes exactly there:

```yaml
number:
  - platform: modbus_controller
    modbus_controller_id: bms2_slow
    id: bms2_cell_uvp
    name: "${pack2_name} cell UVP"
    address: 0x1004                 # the JK byte address of the field
    value_type: U_DWORD             # 2 registers
    reuse_previous_range: false     # its own read; never inside the shared block
    use_write_multiple: true        # function 0x10, as the BMS requires
    expect_broadcast_write_response: true
    multiply: 1000                  # V in Home Assistant, mV in the BMS
```

Do not move a writable setting into the shared block with an `offset`. ESPHome's `auto` range
joining would also read the wrong bytes for it (it treats 0x1004 as 4 *registers* = 8 bytes into
the block).

## What was checked

✔ = checked on this installation, ○ = not yet.

| Item | |
|---|---|
| Reading telemetry and settings from the host pack at address 0 | ✔ |
| The register map of firmware V19 fits firmware 15.41 for reading (all settings read sane values) | ✔ |
| Address 1 not reachable on this wire | ✔ |
| The config builds with ESPHome 2026.12 and runs on the board | ✔ |
| All 28 settings read back through their own addresses with the same values the shared block gave | ✔ |
| A write through this board: balance trigger 10 → 11 → 10 mV, each kept across the next polls (seen in Home Assistant's state; the board's log prints two decimals) | ✔ |
| The BMS answers a write at address 0 (no timeout or retry with `expect_broadcast_write_response`) | ✔ |
| Writes of the other settings and of the switches | ○ — same path, not each tried |
| Whether the second pack follows a change of the host | ○ |
