# Growatt SPF 6000 ES Plus over RS485 (ESPHome)

**English** · [Українською](README.uk.md) · [Back to the repository](../README.md)

[`growatt.yaml`](growatt.yaml) turns an M5Stack Atom Lite with the ATOMIC RS485 Base into a
Modbus RTU master for a **Growatt SPF 6000 ES Plus** off-grid inverter. It reads 54 values
(PV, battery, grid input, output, generator, energy counters, faults) and lets Home Assistant
change nine settings: the output and charge priorities, the AC input mode, the battery/mains
switch points, the AC and generator charge currents, the battery cut-off point and the buzzer.

The register numbers come from the Growatt off-grid Modbus protocol V0.26 (SPF 3000–6000 ES PLUS)
and were checked against this inverter. Where the inverter does something the protocol does not
say, this document says so.

- [Hardware and wiring](#hardware-and-wiring)
- [Install](#install)
- [Bus settings](#bus-settings)
- [What you can change](#what-you-can-change)
- [What is read only, and why](#what-is-read-only-and-why)
- [Everything it reads](#everything-it-reads)
- [Status codes](#status-codes)
- [Things that are not obvious](#things-that-are-not-obvious)
- [What was checked](#what-was-checked)
- [Sources](#sources)

## Hardware and wiring

| Part | Detail |
|---|---|
| Controller | M5Stack Atom Lite (ESP32-PICO), board `m5stack-atom`, framework ESP-IDF |
| RS485 | M5Stack ATOMIC RS485 Base: TX = GPIO19, RX = GPIO22 (direction is automatic) |
| Inverter side | The inverter's RS485 (Modbus) port: A to A, B to B, and GND if the cable has it |
| Serial format | 9600 baud, 8N1 |
| Modbus address | 1 (the inverter's default) |

## Install

1. Copy `growatt.yaml` to your ESPHome folder.
2. Add these keys to your `secrets.yaml` (the file stays on your machine; nothing secret is in
   this repository):

   ```yaml
   wifi_ssid: "…"
   wifi_password: "…"
   growatt_api_encryption_key: "…"   # 32 bytes, base64: esphome generates one for a new device
   growatt_ota_password: "…"
   ```

3. Build and flash. The first flash goes over USB; later ones over Wi-Fi.
   The file asks for ESPHome **2025.12.3 or newer** and was built with **2026.12**.
4. Home Assistant finds the device through the ESPHome integration. The entities are named
   after the `name:` fields below, e.g. `select.growatt_ac_output_source_mode`.

> [!NOTE]
> The device keeps the name `growatt` (`name_add_mac_suffix: false`). Renaming it changes
> every entity ID in Home Assistant.

## Bus settings

```yaml
modbus:
  send_wait_time: 250ms   # how long to wait for a reply (ESPHome's default became 2 s in 2026.7)
  turnaround_time: 300ms  # the pause between two requests
modbus_controller:
  update_interval: 7s     # every register is read every 7 s
```

The inverter is slow to answer. With a shorter pause between requests it starts to miss them.

## What you can change

Every write is a Modbus write to a **holding register**, and the inverter keeps the value after a
restart. Writes use function 0x10 (`use_write_multiple: true`); the inverter accepts it for single
registers. By the control notes the inverter quietly reverts a write it does not accept (for
example a switch point that breaks the rule below; not tried here), so **read the value back**
after a change: Home Assistant shows what the next poll returns.

| Register | Entity | Values | What it does |
|---|---|---|---|
| 1 | AC output source mode | SBU priority (0), Solar first (1), Utility first (2), SUB priority (3) | Where the house gets its power. **SBU**: solar, then battery; the inverter switches to the AC input only when the battery falls to register 37. **Utility first**: the house runs from the AC input (bypass), the battery waits. **SUB**: solar and the AC input together, the battery last. **Solar first**: solar, then the AC input. |
| 2 | Charge source | Solar first (0), Solar and Utility (1), Only Solar (2) | What may charge the battery. **Only Solar** blocks charging from the AC input — including from a generator. |
| 8 | AC input model | Appliance (0), UPS (1), Generator (2) | How strict the AC input is. **UPS**: narrow voltage window, fast transfer; the inverter drops the input below about 180 V. **Appliance**: wide window. **Generator**: for a generator. |
| 37 | Battery to mains working point | 5–100 %, step 1 | In SBU mode: below this state of charge the house moves to the AC input. Stored ×10 (40 % = 400). |
| 95 | Mains to battery operating point | 5–100 %, step 1 | In SBU mode: above this state of charge the house goes back to the battery. Stored ×10. Must be above register 37; by the control notes the inverter reverts a write that breaks this. |
| 38 | Maximum AC charge current | 0–80 A, step 5 | How much the inverter charges from the **grid** on its AC input. |
| 83 | Maximum generator charge current | 0–80 A, step 5 | The same limit **for a generator**. Register 38 does not limit generator charging. |
| 82 | Battery cut-off point | 5–50 %, step 1 | The state of charge at which the inverter stops discharging the battery. Stored ×10, by analogy with 37 and 95 — see [what was checked](#what-was-checked). |
| 22 | Buzzer | Off (0), On (1) | The inverter's beeper. |

Registers 37, 95 and 82 are percentages because the inverter talks to a lithium BMS. With a
lead-acid battery type they are voltages instead, and the ranges in the file do not fit.

> [!IMPORTANT]
> **A trap with register 37.** If the battery is kept charged by something other than the
> inverter (a separate charger holding, say, 90 %), and register 37 is at or above that level,
> SBU mode never leaves the AC input: the inverter thinks the battery is always low. Keep register
> 37 well below the level the other charger holds.

Each transfer between the battery and the AC input can drop the output for a moment. Equipment
without hold-up (a router, for example) may restart. Change these settings when that does not
matter.

## What is read only, and why

| Register | Why it is not writable here |
|---|---|
| 34 Max charge current | With a lithium BMS on CAN the inverter takes this from the BMS. On this installation it moved by itself (95 → 100 → 190 A). It is a sensor. |
| 39 Battery type | Changing it changes what registers 37, 82 and 95 mean. It is a sensor (`Battery type code`). |
| 35, 36 Bulk and float voltage | With a lithium BMS on CAN the BMS asks for the charge voltage itself; not exposed. |
| 0 Output on/off, 18 output voltage, 19 output frequency | One wrong write switches the house off or feeds it the wrong voltage. |
| 23–33 serial number, model, Modbus address, firmware update, factory reset; 99–101 energy reset, burn-in test; 106 BMS protocol | Never write these from Home Assistant. |

## Everything it reads

Input registers are read with function 0x04, holding registers with 0x03.
`Value = raw × factor`; `—` means the raw number.

| Register | Entity | Type | Unit | Value = raw |
|---|---|---|---|---|
| input 0 | System status code | U_WORD |  | — |
| input 1 | PV1 voltage | U_WORD | V | × 0.1 |
| input 2 | PV2 voltage | U_WORD | V | × 0.1 |
| input 3 | PV1 power | U_DWORD | W | × 0.1 |
| input 5 | PV2 power | U_DWORD | W | × 0.1 |
| input 7 | PV1 buck current | U_WORD | A | × 0.1 |
| input 8 | PV2 buck current | U_WORD | A | × 0.1 |
| input 9 | AC output power | U_DWORD | W | × 0.1 |
| input 11 | AC output apparent power | U_DWORD | VA | × 0.1 |
| input 13 | AC charge power | U_DWORD | W | × 0.1 |
| input 17 | Battery voltage | U_WORD | V | × 0.01 |
| input 18 | Battery SOC | U_WORD | % | — |
| input 19 | DC bus voltage | U_WORD | V | × 0.1 |
| input 20 | AC input voltage | U_WORD | V | × 0.1 |
| input 21 | AC input frequency | U_WORD | Hz | × 0.01 |
| input 22 | AC output voltage | U_WORD | V | × 0.1 |
| input 23 | AC output frequency | U_WORD | Hz | × 0.01 |
| input 25 | Inverter Temperature | U_WORD | °C | × 0.1 |
| input 26 | DC-DC temperature | U_WORD | °C | × 0.1 |
| input 27 | Load percent | U_WORD | % | × 0.1 |
| input 32 | MPPT1 temperature | U_WORD | °C | × 0.1 |
| input 33 | MPPT2 temperature | U_WORD | °C | × 0.1 |
| input 34 | AC output current | U_WORD | A | × 0.1 |
| input 35 | Battery to inverter current | U_WORD | A | × 0.1 |
| input 36 | AC input power | U_DWORD | W | × 0.1 |
| holding 34 | Maximum charge current | U_WORD | A | — |
| holding 39 | Battery type code | U_WORD |  | — |
| input 38 | AC input apparent power | U_DWORD | VA | × 0.1 |
| input 40 | Fault bits | U_WORD |  | — |
| input 41 | Warning bits | U_WORD |  | — |
| input 42 | Fault code | U_WORD |  | — |
| input 43 | Warning code | U_WORD |  | — |
| input 44 | DSP firmware | U_WORD |  | — |
| input 48 | PV energy today | U_DWORD | kWh | × 0.1 |
| input 50 | PV energy total | U_DWORD | kWh | × 0.1 |
| input 58 | AC charge energy total | U_DWORD | kWh | × 0.1 |
| input 60 | Battery discharge energy today | U_DWORD | kWh | × 0.1 |
| input 62 | Battery discharge energy total | U_DWORD | kWh | × 0.1 |
| input 64 | AC discharge energy today | U_DWORD | kWh | × 0.1 |
| input 66 | AC discharge energy total | U_DWORD | kWh | × 0.1 |
| input 68 | AC Charging Battery Current | U_WORD | A | × 0.1 |
| input 73 | Battery discharging power | S_DWORD | W | × 0.1 |
| input 75 | Battery discharging apparent power | S_DWORD | VA | × 0.1 |
| input 77 | Battery power | S_DWORD | W | × 0.1 |
| input 81 | MPPT fan speed | U_WORD | % | — |
| input 82 | Fan speed | U_WORD | % | — |
| input 83 | Total charge current | U_WORD | A | × 0.1 |
| input 84 | Total discharge current | U_WORD | A | × 0.1 |
| input 85 | Discharge energy today | U_DWORD | kWh | × 0.1 |
| input 87 | Discharge energy total | U_DWORD | kWh | × 0.1 |
| input 92 | Generator energy today | U_DWORD | kWh | × 0.1 |
| input 94 | Generator energy total | U_DWORD | kWh | × 0.1 |
| input 96 | Generator power | U_WORD | W | — |
| input 97 | Generator voltage | U_WORD | V | × 0.1 |

## Status codes

`System status code` (input register 0). The protocol lists 0–28; this inverter has been seen in
2 and 8–12.

| Code | Meaning | Code | Meaning |
|---|---|---|---|
| 0 | Standby | 15 | Generator charge |
| 1 | PV + grid supporting loads | 16 | Generator charge + generator bypass |
| 2 | Battery discharge | 17 | PV + generator charge |
| 3 | Fault | 18 | PV + generator charge + generator bypass |
| 4 | Firmware update | 19 | PV charge + generator bypass |
| 5 | PV charge | 20 | Generator bypass |
| 6 | AC charge | 21 | PV export to grid |
| 7 | Combined charge (PV + AC) | 22 | PV export to grid + loads |
| 8 | Combined charge + bypass | 23 | PV charge + export to grid |
| 9 | PV charge + bypass | 24 | PV charge + export to grid + loads |
| 10 | AC charge + bypass | 25 | Battery export to grid |
| 11 | Bypass (load from the AC input) | 26 | Battery export to grid + loads |
| 12 | PV charge + discharge | 27 | Battery + PV export to grid |
| 13 | PV discharge | 28 | Battery + PV export to grid + loads |
| 14 | PV + battery discharge | | |

A Home Assistant template that turns the code into text:

```yaml
template:
  - sensor:
      - name: "System status"
        state: >-
          {% set code = states('sensor.growatt_system_status_code') | float(-1) | int(-1) %}
          {{ {0:'Standby', 2:'Battery discharge', 3:'Fault', 5:'PV charge', 6:'AC charge',
              8:'Combined charge + bypass', 9:'PV charge + bypass', 10:'AC charge + bypass',
              11:'Bypass', 12:'PV charge + discharge'}.get(code, 'Code ' ~ code) }}
```

## Things that are not obvious

- **A generator on its own port is not seen as "the grid".** During a generator run the grid
  registers (input 20 voltage, 21 frequency, 36–39 power) read 0, and the status shows the *grid*
  codes 8–11, not the generator codes 15–20. The generator has its own input registers:
  92–93 energy today, 94–95 energy total, 96 power, 97 voltage. To tell "running on the generator"
  from "running on the grid", test for an AC-source status (6–11, 15–20) **and** no power on the
  grid input (input 36 below 50 W), or for a generator voltage over 100 V.
- **Register 83, not 38, limits charging from a generator.** On a run with register 38 at 30 A
  the inverter charged at 84–90 A — register 83 held 80 A.
- **"Only Solar" blocks generator charging.** The inverter then passes the generator through to
  the house (status 8–11) and charges the battery with under 250 W.
- **A weak grid on the AC input sags under the inverter's own load.** About 15 V per 2 kW on this
  installation. A decision "battery or bypass" taken on the input voltage must allow for it.
- **Energy counters can jump.** One bad read of a 32-bit counter looks like a reset to Home
  Assistant's statistics and leaves a huge spike. Temperatures can read 6553.4 °C (0xFFFF) for
  the same reason.
- **`skip_updates` no longer works** (ESPHome 2026.12). Every register is read every 7 s. To read
  something less often, put it on a second `modbus_controller` with the same address and a longer
  `update_interval`.

## What was checked

✔ = checked on this inverter, ○ = not yet.

| Item | |
|---|---|
| Reading all registers in the file | ✔ |
| Writing registers 1, 2, 8 (each option), 37, 95, 38, 83 and reading them back | ✔ |
| Register 37 → 40 % and 95 → 50 % in SBU: the house moved from bypass to battery within 30 s | ✔ |
| Register 83 as the generator charge limit | ✔ (80 A held, 84–90 A seen) |
| Generator registers 92–97 during a run | ○ (added after the last run) |
| Register 82: reads 5 % (raw 50). ×10 fits: the battery has run below 50 % on this inverter, so 50 % cannot be the cut-off | ✔ read, ○ write |
| Register 22: reads On | ✔ read, ○ write |

## Sources

- Growatt off-grid Modbus protocol V0.26, mirrored at
  <https://0xaha.github.io/Growatt_ModbusTCP/developer/protocol-offgrid/>
- Control notes for SPF 3000–6000 ES PLUS:
  <https://0xaha.github.io/Growatt_ModbusTCP/controls/entity-reference/>
- ESPHome Modbus controller: <https://esphome.io/components/modbus_controller/>
