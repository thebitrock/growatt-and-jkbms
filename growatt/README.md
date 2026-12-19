# Growatt SPF 6000 ES Plus over RS485 (ESPHome)

**English** · [Українською](README.uk.md) · [Back to the repository](../README.md)

[`growatt.yaml`](growatt.yaml) turns an M5Stack Atom Lite with the ATOMIC RS485 Base into a
Modbus RTU master for a **Growatt SPF 6000 ES Plus** off-grid inverter. It reads about 60 values
(PV, battery, grid input, output, generator, energy counters, faults, the inverter's settings) and
lets Home Assistant change 13 settings of the inverter's display menu and set its clock.

The register numbers come from the Growatt off-grid Modbus protocol V0.26 (SPF 3000–6000 ES PLUS)
and were checked against this inverter. Where the inverter does something the protocol does not
say, this document says so.

- [Hardware and wiring](#hardware-and-wiring)
- [Install](#install)
- [Bus settings and polling](#bus-settings-and-polling)
- [What you can change](#what-you-can-change)
- [Why every changeable setting is read alone](#why-every-changeable-setting-is-read-alone)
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

## Bus settings and polling

```yaml
modbus:
  send_wait_time: 400ms   # a 45-register answer takes about 115 ms at 9600 baud
  turnaround_time: 300ms  # the pause between two requests
```

Four `modbus_controller`s share the one bus and the one inverter (address 1), each with its own pace:

| Controller | Every | What | Requests |
|---|---|---|---|
| `growatt` | 7 s | input 0–44: status, PV, powers, voltages, SOC, temperatures | 1 |
| `growatt_mid` | 15 s | input 48–88 (energy counters, battery power, fans) and 92–97 (generator) | 2 |
| `growatt_slow` | 120 s | holding registers that are only looked at: 0–50 and 97–108 | 2 |
| `growatt_set` | 120 s | the settings that can be changed, each read on its own | 13 |

That is about 24 requests a minute. The first version of this file sent 16 requests every 7 s —
137 a minute — and re-read the settings as often as the readings.

Measured on this inverter with the probe buttons at the end of the file:

- 45 registers come back in one answer in about 115 ms on a free bus;
- a read may cross the 44/45 boundary (40–50 answered for input and for holding registers);
- holding registers 0–108 are settings; from 109 up they mirror the input registers.

After any write (function 0x10 or 0x06) both settings controllers are polled again two seconds
later, so the entity shows what the inverter kept, not what was typed.

Two guards against bad values: a temperature outside −40…150 °C is dropped (0xFFFF reads as
6553.5 °C), and an "energy total" that falls or jumps by more than 50 kWh is dropped (and accepted
after 20 refusals in a row, in case the new level is the true one).

Known side effect: when the 13 settings reads fall right in front of a fast poll, that poll comes
about 4 s late — seen three times in 14 minutes, one of them after a write. Shorten
`turnaround_time` or lengthen the settings pace if that matters to you.

## What you can change

The rows follow the inverter's own display menu (user manual, version 1.0). Every write is a
Modbus write to a **holding register** with function 0x10 (`use_write_multiple: true`), and the
inverter keeps the value after a restart.

| Program | Register | Entity | Values | What it does |
|---|---|---|---|---|
| 01 | 1 | AC output source mode | SBU priority (0), Solar first (1), Utility first (2), SUB priority (3) | Where the house gets its power. **SBU**: solar, then battery; the AC input only when the battery falls to program 12. **Solar first**: solar and battery; the AC input when there is no sun or the battery fell to program 12. **Utility first**: the AC input carries the house; solar may only charge. **SUB**: as seen here, solar fills the battery first, then feeds the house, and the AC input adds what is missing; the battery only with no AC input. |
| 03 | 8 | AC input model | Appliance (0), UPS (1), Generator (2) | The accepted input voltage: UPS 170–280 V, Appliance 90–280 V, Generator for a diesel set. |
| 06 | 20 | Overload restart | Restart (0), No restart (1), Switch to utility (2) | What to do after an overload. ○ |
| 07 | 21 | Overtemperature restart | Restart (0), No restart (1) | Whether to start again after an over-temperature. ○ |
| 11 | 38 | Maximum AC charge current | 0–80 A, step 5 | How much the inverter charges from the **grid** on its AC input. |
| 12 | 37 | Battery to mains working point | 6–95 %, step 1 | SBU and Solar first: at this state of charge the house moves to the AC input. Stored ×10. |
| 13 | 95 | Mains to battery operating point | 10–100 %, step 1 | At this state of charge the house goes back to the battery. Stored ×10. Keep it above program 12. |
| 14 | 2 | Charge source | Solar first (0), Solar and Utility (1), Only Solar (2) | What may charge the battery. **Only Solar** blocks charging from the AC input — and from a generator. |
| 15 | 22 | Buzzer | Off (0), On (1) | The inverter's beeper. ○ |
| 17 | 107 | Beep on source loss | Off (0), On (1) | Beeps while the primary source is interrupted. ○ |
| 18 | 96 | Overload bypass | Disabled (0), Enabled (1) | In battery mode, go over to the AC input on an overload. ○ |
| 21 | 82 | Battery cut-off point | 5–50 %, step 1 | Below this the inverter stops discharging the battery. Stored ×10. |
| 37–42 | 45–50 | Set inverter clock (button) | — | Writes year, month, day, hour, minute, second from Home Assistant's time. |
| — | 83 | Maximum generator charge current | 0–80 A, step 5 | The charge limit **for a generator**; program 11 does not limit it. Not in the manual's menu. |

○ = the register and its values rest on the protocol's names and on a reading that fits; they were
not checked against the inverter's display. Programs 12, 13 and 21 are percentages because the
inverter talks to a lithium BMS; with a lead-acid battery type they are voltages and the ranges in
the file do not fit.

> [!IMPORTANT]
> **A trap with program 12.** If the battery is kept charged by something other than the
> inverter (a separate charger holding, say, 90 %), and program 12 is at or above that level,
> SBU never leaves the AC input: the inverter thinks the battery is always low. Keep program 12
> well below the level the other charger holds.

Each transfer between the battery and the AC input can drop the output for a moment. Equipment
without hold-up (a router, for example) may restart.

## Why every changeable setting is read alone

ESPHome joins neighbouring registers into one read. For an entity inside such a joined read it
works the **write** address out from the entity's offset in the span — so a slip in that
arithmetic lands the write on a neighbour. The settings of this inverter sit next to registers
30–33: the Modbus address, the firmware-update trigger and two resets.

So each changeable setting is on the controller `growatt_set` with `reuse_previous_range: false`
and nothing else in its read; its write can only go to its own register. The read-only registers
are joined freely. If you add a setting, keep it that way:

```yaml
select:
  - platform: modbus_controller
    modbus_controller_id: growatt_set   # the settings pace
    name: "Overload bypass"
    address: 96
    reuse_previous_range: false         # alone in its read: a write lands on 96 and nowhere else
    value_type: U_WORD
    use_write_multiple: true
    optionsmap:
      "Disabled": 0
      "Enabled": 1
```

Checked on the wire: «Maximum AC charge current» written 30 → 25 → 30 with a probe after each
write — register 38 moved, 37 and 39 did not.

## What is read only, and why

| Program | Register | Entity | Why it is not writable here |
|---|---|---|---|
| 02 | 34 | Maximum charge current | With a lithium BMS on CAN the BMS sets it (190 A here). |
| 04 | 97 | Power saving mode | When on, the inverter drops its output at a very low load. |
| 05 | 39 | Battery type | Changes what programs 12, 13 and 21 mean. |
| 08, 09 | 18, 19 | Output voltage setting, Output frequency setting | Standby only; a wrong value feeds the house the wrong voltage. |
| 19, 20 | 35, 36 | Bulk charge voltage, Float charge voltage | The BMS sets them. |
| 28 | 30 | Modbus address | Changing it cuts this board off. |
| 36 | 106 | BMS protocol | L01–L50 RS485, L51–L99 CAN. |
| 43 | 108 | Battery equalization | Flooded and user-defined batteries only. |
| 49, 50 | 3–6 ? | Holding register 3…6 | Utility charging time and AC output time. Outside the window of program 50 the inverter does not power the house; how the hours are coded was not confirmed (they read 1, 0, 0, 0). |
| — | 0 | AC output | Output on/off. One wrong write switches the house off. |
| — | 9–14 | Inverter firmware | Two version strings (100.08 / 101.07 here). |
| — | 45–50 | Inverter clock | Read here, set with the button above. |

Not found: program 16 (backlight) and 23 (AC output mode). Never write registers 23–33 (serial
number, model, Modbus address, firmware update, resets) or 99–101 from Home Assistant.

## Everything it reads

Input registers are read with function 0x04, holding registers with 0x03.
`Value = raw × factor`; `—` means the raw number. Battery type, power saving, output voltage and
frequency, BMS protocol, equalization, AC output, the clock and the firmware are also given as
text by template sensors.

| Register | Entity | Type | Unit | Value = raw | Read every |
|---|---|---|---|---|---|
| input 0 | System status code | U_WORD |  | — | 7 s |
| input 1 | PV1 voltage | U_WORD | V | × 0.1 | 7 s |
| input 2 | PV2 voltage | U_WORD | V | × 0.1 | 7 s |
| input 3 | PV1 power | U_DWORD | W | × 0.1 | 7 s |
| input 5 | PV2 power | U_DWORD | W | × 0.1 | 7 s |
| input 7 | PV1 buck current | U_WORD | A | × 0.1 | 7 s |
| input 8 | PV2 buck current | U_WORD | A | × 0.1 | 7 s |
| input 9 | AC output power | U_DWORD | W | × 0.1 | 7 s |
| input 11 | AC output apparent power | U_DWORD | VA | × 0.1 | 7 s |
| input 13 | AC charge power | U_DWORD | W | × 0.1 | 7 s |
| input 17 | Battery voltage | U_WORD | V | × 0.01 | 7 s |
| input 18 | Battery SOC | U_WORD | % | — | 7 s |
| input 19 | DC bus voltage | U_WORD | V | × 0.1 | 7 s |
| input 20 | AC input voltage | U_WORD | V | × 0.1 | 7 s |
| input 21 | AC input frequency | U_WORD | Hz | × 0.01 | 7 s |
| input 22 | AC output voltage | U_WORD | V | × 0.1 | 7 s |
| input 23 | AC output frequency | U_WORD | Hz | × 0.01 | 7 s |
| input 25 | Inverter Temperature | U_WORD | °C | × 0.1 | 7 s |
| input 26 | DC-DC temperature | U_WORD | °C | × 0.1 | 7 s |
| input 27 | Load percent | U_WORD | % | × 0.1 | 7 s |
| input 32 | MPPT1 temperature | U_WORD | °C | × 0.1 | 7 s |
| input 33 | MPPT2 temperature | U_WORD | °C | × 0.1 | 7 s |
| input 34 | AC output current | U_WORD | A | × 0.1 | 7 s |
| input 35 | Battery to inverter current | U_WORD | A | × 0.1 | 7 s |
| input 36 | AC input power | U_DWORD | W | × 0.1 | 7 s |
| holding 34 | Maximum charge current | U_WORD | A | — | 120 s |
| holding 39 | Battery type code | U_WORD |  | — | 120 s |
| input 38 | AC input apparent power | U_DWORD | VA | × 0.1 | 7 s |
| input 40 | Fault bits | U_WORD |  | — | 7 s |
| input 41 | Warning bits | U_WORD |  | — | 7 s |
| input 42 | Fault code | U_WORD |  | — | 7 s |
| input 43 | Warning code | U_WORD |  | — | 7 s |
| input 44 | DSP firmware | U_WORD |  | — | 7 s |
| input 48 | PV energy today | U_DWORD | kWh | × 0.1 | 15 s |
| input 50 | PV energy total | U_DWORD | kWh | × 0.1 | 15 s |
| input 58 | AC charge energy total | U_DWORD | kWh | × 0.1 | 15 s |
| input 60 | Battery discharge energy today | U_DWORD | kWh | × 0.1 | 15 s |
| input 62 | Battery discharge energy total | U_DWORD | kWh | × 0.1 | 15 s |
| input 64 | AC discharge energy today | U_DWORD | kWh | × 0.1 | 15 s |
| input 66 | AC discharge energy total | U_DWORD | kWh | × 0.1 | 15 s |
| input 68 | AC Charging Battery Current | U_WORD | A | × 0.1 | 15 s |
| input 73 | Battery discharging power | S_DWORD | W | × 0.1 | 15 s |
| input 75 | Battery discharging apparent power | S_DWORD | VA | × 0.1 | 15 s |
| input 77 | Battery power | S_DWORD | W | × 0.1 | 15 s |
| input 81 | MPPT fan speed | U_WORD | % | — | 15 s |
| input 82 | Fan speed | U_WORD | % | — | 15 s |
| input 83 | Total charge current | U_WORD | A | × 0.1 | 15 s |
| input 84 | Total discharge current | U_WORD | A | × 0.1 | 15 s |
| input 85 | Discharge energy today | U_DWORD | kWh | × 0.1 | 15 s |
| input 87 | Discharge energy total | U_DWORD | kWh | × 0.1 | 15 s |
| input 92 | Generator energy today | U_DWORD | kWh | × 0.1 | 15 s |
| input 94 | Generator energy total | U_DWORD | kWh | × 0.1 | 15 s |
| input 96 | Generator power | U_WORD | W | — | 15 s |
| input 97 | Generator voltage | U_WORD | V | × 0.1 | 15 s |
| holding 3 | Holding register 3 | U_WORD |  | — | 120 s |
| holding 4 | Holding register 4 | U_WORD |  | — | 120 s |
| holding 5 | Holding register 5 | U_WORD |  | — | 120 s |
| holding 6 | Holding register 6 | U_WORD |  | — | 120 s |
| holding 30 | Modbus address | U_WORD |  | — | 120 s |
| holding 35 | Bulk charge voltage | U_WORD | V | × 0.1 | 120 s |
| holding 36 | Float charge voltage | U_WORD | V | × 0.1 | 120 s |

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
- **SUB fills the battery before it feeds the house.** With the battery at 95 % and 2.1–2.4 kW of
  sun, 1.8–2.2 kW went into the battery and the grid carried most of the house.
- **In the line modes the house gets the grid's voltage.** A weak grid sags under the inverter's
  own load — about 15 V per 2 kW here — and the house saw 194–200 V; in SBU it gets the
  inverter's 230 V.
- **Holding registers from 109 up are not settings**: they mirror the input registers.
- **Energy counters can jump.** One bad read of a 32-bit counter looks like a reset to Home
  Assistant's statistics. The guard in this file drops such a value.
- **`skip_updates` no longer works** (ESPHome 2026.12). To read something less often, put it on
  another `modbus_controller` with the same address and a longer `update_interval` — as here.

## What was checked

✔ = checked on this inverter, ○ = not yet.

| Item | |
|---|---|
| Reading all registers in the file; every value compared before and after the change of polling | ✔ |
| 45 registers in one answer, a read across 44/45, the mirror above 108 | ✔ |
| Ten minutes of the board's log: no Modbus exception, no "device offline" | ✔ |
| Missed polls, from the gaps between readings in Home Assistant's history: none; three polls about 4 s late in 14 minutes | ✔ |
| Writing programs 01, 03, 14 (each option), 12, 13, 11 and register 83, read back | ✔ |
| Program 11 written 30 → 25 → 30 with a probe after each: register 38 moved, 37 and 39 did not | ✔ |
| Program 17 written Off and back On, confirmed by the re-read two seconds after the write | ✔ |
| Program 12 → 40 % and 13 → 50 % in SBU: the house moved from the AC input to the battery within 30 s | ✔ |
| Register 83 as the generator charge limit | ✔ (80 A held, 84–90 A seen) |
| The clock button: pressed, no exception; the clock was already right, so the effect is unproven | ○ |
| Programs 06, 07, 15, 17, 18 against the inverter's display | ○ |
| Writing programs 06, 07, 18 and 21 | ○ |
| Generator registers 92–97 during a run | ○ |

## Sources

- Growatt off-grid Modbus protocol V0.26, mirrored at
  <https://0xaha.github.io/Growatt_ModbusTCP/developer/protocol-offgrid/>
- Control notes for SPF 3000–6000 ES PLUS:
  <https://0xaha.github.io/Growatt_ModbusTCP/controls/entity-reference/>
- Growatt SPF 6000 ES PLUS user manual, version 1.0 (the display menu)
- ESPHome Modbus controller: <https://esphome.io/components/modbus_controller/>
