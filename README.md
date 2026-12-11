# Marstek Jupiter C Plus — Modbus RTU/TCP field notes

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Lordodin838/marstek-jupiter-c-plus-modbus?label=License" alt="License"></a>
  <img src="https://img.shields.io/badge/registers-65%20of%2065536%20in%20use-blue" alt="65 of 65536 addresses in use">
  <img src="https://img.shields.io/badge/firmware-142.37.213.110-informational" alt="Firmware 142.37.213.110">
  <img src="https://img.shields.io/badge/access-read--only-brightgreen" alt="Read-only">
  <a href="https://github.com/Lordodin838/ha-marstek-jupiter-c-plus"><img src="https://img.shields.io/badge/Home%20Assistant-integration-41BDF5?logo=homeassistant&logoColor=white" alt="Home Assistant integration"></a>
</p>

<p align="center">
  <b>🇬🇧 English</b> · <a href="README.de.md">🇩🇪 Deutsch</a>
</p>

Read-only Modbus documentation for the **Marstek Jupiter C Plus** (800 W balcony
storage, 4 PV strings), gathered by scanning the register space of one physical
device over several days and cross-checking every value against a second,
independent data path.

This repository exists because Marstek publishes no register documentation and no
firmware changelogs. Everything here was measured, not read off a datasheet.
Where a reading is a guess, it says so.

**Contains three registers that are not in any public register map**, plus
corrections to the boundaries of the known data block.

> **Just want the sensors in Home Assistant?**
> Take the ready-made integration instead:
> **[ha-marstek-jupiter-c-plus](https://github.com/Lordodin838/ha-marstek-jupiter-c-plus)** — installable through HACS,
> set up in the UI, no YAML. This repository is the documentation behind it.

## Contents

- [Status](#status) — what was measured, on which device and firmware
- [New findings](#new-findings) — three registers and a second unit address no other map has
- [Corrections to the known map](#corrections-to-the-known-map)
- [Full register map](#full-register-map) — every address with a confidence level
- [What's in here](#whats-in-here) — scanner, Home Assistant package, dumps
- [Credits](#credits)

---

## Status

| | |
|---|---|
| Device | Jupiter C Plus, 800 W (device type register `0x0025` = 0) |
| Firmware | `142.37.213.110` (EMS 142 / BMS 37 / MPPT 213 / INV 110) |
| Also verified on | `138.37.213.110` — register map byte-for-byte identical |
| Transport | RS485 → Elfin EE11 → Modbus TCP, unit 1 (also answers on **11**, see below), 115200 Bd |
| Function codes | FC3 (read holding registers) only. **FC1, FC2 and FC4 are not supported** — exception 1, so there are no coils and no discrete inputs. FC17 and FC43 are ignored entirely — with the gateway transparent too, so there is no plain-text device identification |
| Address space | **Fully searched**: all 65 536 addresses one by one, 65 of them in use ([full search](#corrections-to-the-known-map), 30 Sep 2026) |
| Scope | Read-only. Nothing in this repository writes to the device |
| Sample size | One device. Treat everything as "confirmed on one unit" |
| Jupiter E | Marstek's own table covers C and E together (device type 3–5), so this map is expected to hold there too — not measured on an E |

---

## New findings

The first three are the reason this repository exists; the fourth came out of
the protocol probe on 29 September 2026. None of them appear in
[danielrahn/marstek-jupiter-c-plus](https://github.com/danielrahn/marstek-jupiter-c-plus),
which is otherwise the best public map for this device.

### `0x0011` — fault code

Holds the same fault code the device reports over the cloud/MQTT path, **as a
decimal number of the hexadecimal code printed in the manual.**

That conversion is the whole trick, and it is easy to miss:

```
register 0x0011 = 1062   ->   1062 decimal = 0x426   ->   manual: fault 426
```

Confirmed by running the Modbus register and the cloud fault code side by side
through a fault event: in 4 of 4 polls that fell inside the fault window, the
register read 1062 while the cloud reported 426. The single miss was a 3-minute
fault window that fell between two polls — a sampling gap, not a disagreement.

This matters because it gives a **completely cloud-independent alarm path**. The
manufacturer's own app and the MQTT bridge both depend on Marstek's servers; this
register does not.

`0` means no fault. See [`docs/fault-codes.md`](docs/fault-codes.md) for the decode table.

### `0x1100`–`0x1105` — MAC address, as ASCII

Six registers, two ASCII characters each, giving twelve hex digits:

```
0x1100  0x6134  "a4"
0x1101  0x6331  "c1"
0x1102  0x3338  "38"
0x1103  0x3966  "9f"
0x1104  0x3262  "2b"
0x1105  0x3765  "7e"
                 -> a4c1389f2b7e  ->  A4:C1:38:9F:2B:7E
```

Verified against the Bluetooth address the device advertises. Note these are the
*characters* `"a4"`, not the *value* `0xA4` — the registers hold text.

### `0x1200`–`0x1205` — communication module firmware, as ASCII

Same encoding, twelve digits, a build date stamp:

```
-> 202512040647   ->  2025-12-04, build 0647
```

This is the **communication module's** firmware, which is versioned separately
from the four version numbers at `0x001B`–`0x001F`. It does not change when the
EMS firmware is updated, so it is the only way to notice that Marstek has
silently shipped a new comms module build.

### Unit ID 11 — the same device under a second address

The Jupiter answers on **unit 1 and unit 11**. A sweep of all unit IDs from 1
to 247 found exactly these two, with unit 1 answering before and after the
sweep as a control. Reading the same blocks from both side by side:

| | unit 1 | unit 11 |
|---|---|---|
| MAC `0x1100`–`0x1105` | the device's MAC | identical, all 12 characters |
| Comms module `0x1200`–`0x1205` | `202512040647` | `202512040647` |
| Versions `0x001B`–`0x001F` | 11 142 110 213 37 | identical |
| Function codes 1, 2, 4, 17, 43 | as in Status above | identical |

Live values differed only as measurements two seconds apart do. It is one
device with two names, not a second component. Why 11, and whether it relates
to the writable device ID at `0x4004`, is not known — finding out would mean
writing to the device.

**Why it matters: do not put another device at address 11 on the same RS485
bus.** Two devices answering the same request overlay their frames, and the
result is exactly the kind of wrong value that sends you looking for a gateway
problem.

---

## Corrections to the known map

Measured against the previously published boundaries:

| Claim | Finding |
|---|---|
| Data block runs to `0x0027` | **True, and it runs further still: to `0x002A`.** 42 registers, no holes |
| `0x0028` onward mirrors the block | **No.** `0x0028`–`0x002A` are registers of their own, values `1`, `0`, `1` |
| — | **`0x0026`–`0x0029` answer only after ~3.6 s.** Every other register takes ~0.2 s |

The third point explains why the opposite stood here until 29 September. An
RS485 gateway with an automatic Modbus timeout gives up before 3.6 s; the four
registers then look dead, and `0x002A` behind them looks like an isolated loner.
Only with a fixed 5000 ms on the gateway did the answers come through —
measured three times, after the same time every time. What the four mean is
open; [the register map](docs/register-map.md#the-slow-registers-0x00260x0029)
has the values and what follows for a client.

**Correction.** An earlier version of this section said the data block ended at
`0x0025`, that `0x0026`–`0x0029` did not exist, and that `0x002A` was isolated.
That was a measurement error caused by the short gateway timeout, not a finding
about the device.

The stray values older maps and the 18 September dump showed at these
addresses (`800` at `0x0028`) are still wrong: they are the late answer landing
on the *next* request. See [`docs/gateway.md`](docs/gateway.md); this failure
mode is the single biggest source of wrong data in this setup, and it does not
announce itself.

**Nothing missed.** On 30 September 2026 all 65 536 addresses were read one at
a time, a little over six hours. Exactly 65 are in use: `0x0001`–`0x002A`,
`0x1000`–`0x100A`, `0x1100`–`0x1105` and `0x1200`–`0x1205`. All others answer
"does not exist". The earlier coarse sweep could only find blocks, not loners —
now those are ruled out as well.

---

## Full register map

See [`docs/register-map.md`](docs/register-map.md) — every address, what it holds,
scaling, and an explicit confidence level for each entry
(**confirmed** / **plausible** / **unknown**).

Two registers remain genuinely unidentified after several days of observation:

- **`0x0023`** — narrow band, 35–39. Ruled out: battery current, battery voltage,
  SoC, and a second internal temperature — between September and December it moved
  by 1 while the temperature register swung 20 K.
- **`0x0012`** — stands at 0 permanently. Plausibly a second alarm/warning code
  next to `0x0011`, unproven.

If you have a Jupiter C Plus, comparing these two against a known load or fault
would settle them. Issues welcome.

---

## What's in here

```
docs/register-map.md      Complete register map with confidence levels
docs/fault-codes.md       Fault code table, hex ↔ decimal
docs/gateway.md           RS485 gateway setup and the three device quirks
                          that shape everything else
tools/regscan.py          Dependency-free register scanner and differ
tools/vollsuche.py        Every one of the 65 536 addresses, resumable
                          (German output, like the reference dump)
tools/fakejupiter.py      Simulated device for testing the tools
homeassistant/            Example Home Assistant package (native modbus:)
dumps/                    Reference register dump, firmware 142
```

### `tools/regscan.py`

Standard library only, no pymodbus. It builds Modbus TCP frames by hand
specifically so it can validate transaction IDs itself — which is exactly where
cheap RS485-to-Ethernet gateways fail. Reads every value three times and accepts
only a majority verdict; anything else is flagged, not silently used.

```bash
python3 regscan.py --label before-update      # snapshot
python3 regscan.py --sweep                    # also sweep 0x0000-0xFFFF
python3 regscan.py --diff before-update.json  # compare against a snapshot
python3 regscan.py --rtu                      # Modbus RTU over TCP
python3 regscan.py --probe                    # what else does it answer?
python3 vollsuche.py --host 192.168.1.50      # every address on its own, ~6 h
```

`0x0026`–`0x0029` need a fixed Modbus timeout of at least 4500 ms on the
gateway and `--timeout 6`; otherwise the four show up as dead in the dump.

`--probe` asks the device about the things a register scan cannot reach: other
function codes (coils and discrete inputs are a **separate address space** --
that holding registers exist says nothing about them), the two identification
calls that return manufacturer strings, and which unit IDs answer at all. Read-
only throughout; FC8 is left out deliberately, because its sub-functions include
restarting the communications module.

Every run prints a tally of *why* reads were discarded, so a change to the
setup can be judged by a number rather than an impression;
`--benchmark` does that measurement in minutes instead of hours. `--rtu`
speaks raw RTU frames instead of Modbus TCP, which takes the protocol
conversion away from the gateway — an option for when those counters rise, not
a default. [`docs/gateway.md`](docs/gateway.md#if-you-ever-need-it-take-the-conversion-away-from-the-gateway)
explains what it does and does not catch, and records a measured baseline.

**Take a snapshot before every firmware update.** Marstek ships no changelogs, and
register addresses have demonstrably moved between device generations elsewhere in
the Marstek range. A before/after diff is the only reliable statement about *your*
device.

### `homeassistant/`

A working package for Home Assistant's native `modbus:` integration: all confirmed
registers as sensors, plus a template sensor that decodes `0x0011` into plain text.

The scan intervals in it are not arbitrary — they are prime numbers, deliberately.
[`docs/gateway.md`](docs/gateway.md#why-prime-scan-intervals) explains why that
turned out to matter more than any other single setting.

---

## Credits

- **[danielrahn/marstek-jupiter-c-plus](https://github.com/danielrahn/marstek-jupiter-c-plus)**
  — the base register map this work started from, and the RS485 wiring notes
  (including that pin 3 / +5 V does not appear to be live).
- **[Issue #1 there](https://github.com/danielrahn/marstek-jupiter-c-plus/issues/1)**
  — cell voltages `0x0020`/`0x0021` and the suspected temperature register
  `0x000E`, reported by Lordodin838. Both carried over into the map here.
- **[retris83-ger/Marstek-Jupiter-C-Plus-Modbus-ESPHome](https://github.com/retris83-ger/Marstek-Jupiter-C-Plus-Modbus-ESPHome)**
  — ESPHome implementation for the same device.
- **[stevedee78/Marstek-Jupiter-E-Modbus-ESPhome](https://github.com/stevedee78/Marstek-Jupiter-E-Modbus-ESPhome)**
  — carries a photograph of Marstek's own register table, which covers the
  Jupiter C and E together. It is where the meanings of `0x1009`, `0x100A`, the
  device type codes and the write registers `0x4000`–`0x4004` in this repository
  come from.
- **[h6s/Marstek-Jupiter-E_ioBroker](https://github.com/h6s/Marstek-Jupiter-E_ioBroker)**
  — ESPHome configuration for the Jupiter E, same addresses.
- The Marstek threads on **photovoltaikforum.com**, where fault code 426 has its
  own thread titled, fittingly, "Fehlercode 426, der Unbekannte".

## License

MIT — see [LICENSE](LICENSE).

## Disclaimer

Measurements from a single device. Modbus register addresses can change with
firmware. Nothing here writes to the device, but if you build on it and start
writing: take a snapshot first, and understand that an 800 W inverter tied to your
house wiring is not a thing to poke blindly.
