# Register map — Marstek Jupiter C Plus

*[Deutsche Fassung: register-map.de.md](register-map.de.md)*

Firmware `142.37.213.110`, identical on `138.37.213.110`.
All registers are **holding registers, read with FC3**. FC4 (input registers) is
not supported — the device answers exception 1.

Word order for 32-bit values is **big endian, high word first**. No byte or word
swap is needed.

## Confidence levels

| Level | Meaning |
|---|---|
| **confirmed** | Cross-checked against an independent source (cloud/MQTT path, a second meter, or an arithmetic identity), or self-evidently correct |
| **plausible** | Behaves consistently with the stated meaning over days of observation, but nothing independent confirms it |
| **unknown** | Responds, value recorded, meaning not established |

---

## Data block `0x0001`–`0x002A`

| Addr | Meaning | Type | Scale | Unit | Confidence |
|---|---|---|---|---|---|
| `0x0001` | PV1 voltage | u16 | 0.1 | V | confirmed |
| `0x0002` | PV1 current | u16 | 0.1 | A | confirmed |
| `0x0003` | PV1 power | u16 | 1 | W | confirmed |
| `0x0004` | PV2 voltage | u16 | 0.1 | V | confirmed |
| `0x0005` | PV2 current | u16 | 0.1 | A | confirmed |
| `0x0006` | PV2 power | u16 | 1 | W | confirmed |
| `0x0007` | PV3 voltage | u16 | 0.1 | V | confirmed |
| `0x0008` | PV3 current | u16 | 0.1 | A | confirmed |
| `0x0009` | PV3 power | u16 | 1 | W | confirmed |
| `0x000A` | PV4 voltage | u16 | 0.1 | V | confirmed |
| `0x000B` | PV4 current | u16 | 0.1 | A | confirmed |
| `0x000C` | PV4 power | u16 | 1 | W | confirmed |
| `0x000D` | Grid power | **i16** | 1 | W | confirmed |
| `0x000E` | Temperature (internal/ambient) | **i16** | 0.1 | °C | plausible — goes below zero, see below |
| `0x000F` | Battery voltage | u16 | 0.1 | V | confirmed |
| `0x0010` | Battery SoC | u16 | 1 | % | confirmed |
| `0x0011` | **Fault code** | u16 | 1 | — | confirmed — [see below](#0x0011--fault-code) |
| `0x0012` | Suspected second alarm/warning code | i16 | 1 | — | unknown |
| `0x0013`+`0x0014` | Daily generation | u32 | 0.01 | kWh | confirmed |
| `0x0015`+`0x0016` | Monthly generation | u32 | 0.01 | kWh | confirmed |
| `0x0017`+`0x0018` | Daily grid feed-in | u32 | 0.01 | kWh | confirmed |
| `0x0019`+`0x001A` | Monthly grid feed-in | u32 | 0.01 | kWh | confirmed |
| `0x001B` | Device ID | u16 | 1 | — | confirmed |
| `0x001C` | EMS firmware version | u16 | 1 | — | confirmed |
| `0x001D` | INV firmware version | u16 | 1 | — | confirmed |
| `0x001E` | MPPT firmware version | u16 | 1 | — | confirmed |
| `0x001F` | BMS firmware version | u16 | 1 | — | confirmed |
| `0x0020` | Cell voltage, maximum | u16 | 0.001 | V | confirmed |
| `0x0021` | Cell voltage, minimum | u16 | 0.001 | V | confirmed |
| `0x0022` | Screen firmware version | u16 | 1 | — | confirmed |
| `0x0023` | — | u16 | ? | ? | **unknown** — [see below](#0x0023--unidentified) |
| `0x0024` | — | u16 | ? | ? | unknown, constant 0 — see the note below |
| `0x0025` | Device type (`0` here; full list [below](#device-type-0x0025)) | u16 | 1 | — | confirmed |
| `0x0026` | — | u16 | ? | ? | unknown, usually `1` — **answers only after ~3.6 s**, [see below](#the-slow-registers-0x00260x0029) |
| `0x0027` | — | u16 | ? | ? | unknown, always `0` so far — slow like `0x0026` |
| `0x0028` | — | u16 | ? | ? | unknown, usually `1`, occasionally drops to `0` — slow like `0x0026` |
| `0x0029` | — | u16 | ? | ? | unknown, always `0` so far — slow like `0x0026` |
| `0x002A` | — | u16 | ? | ? | unknown, constant `1` over days |

The block has no holes: 42 registers from `0x0001` to `0x002A`, and `0x002B` is
the first address that does not exist. Shown by the
[full search](#everything-else) and by block reads across the former "gap"
(`0x0020`–`0x0027` and `0x0023`–`0x002A`, each in one piece).

**`0x000D` is signed.** Reading it as u16 gives nonsense the moment the device
imports rather than exports. The sign convention follows the CT: positive means
power flowing in the direction the clamp counts as import. Marstek's own table
lists it as u16 as well — it is not.

**`0x000E` is signed too.** In summer this is invisible, the value never drops
below zero. On 24 November 2026 the raw value was `65506`: as i16 that is −30,
times 0.1 = **−3.0 °C**; as u16 it would be 6550.6 °C. A value that follows frost
points to ambient rather than internal temperature — still not confirmed on a
second device, so the status stays "plausible".

**`0x0020` × 16 ≈ `0x000F`.** That identity is what confirms both: 16 cells in
series, maximum cell voltage times 16 tracks the pack voltage across the whole
range.

**There is no DC battery power register.** Battery power has to be derived
(PV power minus grid power, or pack voltage times a current you do not have here).

**Depth of discharge / SoC floor is not exposed on Modbus.** Firmware 140+ added a
settable discharge limit, but it is reachable only through the app and the
cloud/MQTT path. Nothing appeared in the register map across a 138 → 142 update —
confirmed by a byte-for-byte diff of a full register dump taken before and after.

**`0x0024` is not the pack count.** The EMS firmware strings name a total and an
online pack count (`total_b`, `online_b`). This device reports one battery pack
over its HTTP/cloud path, so a Modbus register standing at 0 can be neither. A
count of *additional* packs beyond the built-in one would fit; that is only
testable on a unit with expansion packs.

### Device type `0x0025`

Marstek's official table lists six values, covering both the Jupiter C and the
Jupiter E. The device measured for this repository reads `0`.

| Value | Device |
|---|---|
| 0 | Jupiter C 800 W |
| 1 | Jupiter C 1000 W |
| 2 | Jupiter C 600 W |
| 3 | Jupiter E 800 W |
| 4 | Jupiter E 1000 W |
| 5 | Jupiter E 600 W |

That the same table covers both models is the reason to expect this register map
to hold for the Jupiter E as well — **expect**, not know: nothing here was
measured on an E. Readings from an E are welcome as an issue.

---

## The slow registers `0x0026`–`0x0029`

These four do answer — but only after **about 3.6 s**, where every other
register is back in about 0.2 s. Measured three times, the same each time:

| Measurement | `0x0026` | `0x0027` | `0x0028` | `0x0029` | Response time |
|---|---|---|---|---|---|
| 29 Sep 2026, single probe | 1 | 0 | 1 | 0 | ~3.6 s |
| 29 Sep 2026, three reads per address | 1 1 1 | 0 0 0 | 1 1 **0** | 0 0 0 | 3.6–3.7 s |
| 30 Sep 2026, full search | 1 | 0 | 1 | 0 | 3.65–3.69 s |

Unit 11 gives `1 0 1 0` as well. Since 30 September Home Assistant reads the four
once a minute; that same evening `0x0026` and `0x0028` dropped to `0` together
for one minute and came back together. That looks like status bits; a handful of
changes does not support more.

**Why they were taken for dead for so long.** The gateway has to wait longer
than the device takes. The EE11 with `Modbus TimeOut` on *Auto* gives up before
that — the client gets nothing back, and the device is still busy with its late
answer for another 2–3 s. Same with a fixed 1000 ms. Only a fixed **5000 ms**
lets the answer through ([measurements](gateway.md#measured-timing)). The same
late answer is also the most likely source of the phantom values earlier maps
and the 18 September dump showed here: it lands on the *next* request.

**What this means for a client.** Reading up to `0x0025` is unaffected. Anyone
who needs `0x0026`–`0x0029` sets the gateway to a fixed ≥ 4500 ms, their own
timeout above that, polls them rarely, and never in the same block as fast
measurements — every request touching one of the four holds the bus for 3.6 s.

---

## Status block `0x1000`–`0x100A`

| Addr | Meaning | Value seen | Confidence |
|---|---|---|---|
| `0x1000` | status flag | 1 | unknown |
| `0x1001` | status flag | 1 and **2** | unknown |
| `0x1002` | status flag | 1 | unknown |
| `0x1003` | status flag | 1 | unknown |
| `0x1004` | PV1 working status | 0/1 | confirmed |
| `0x1005` | PV2 working status | 0/1 | confirmed |
| `0x1006` | PV3 working status | 0/1 | confirmed |
| `0x1007` | PV4 working status | 0/1 | confirmed |
| `0x1008` | Inverter working status | 0/1 | confirmed |
| `0x1009` | **Charge/discharge permission** | 0 and 1 | plausible — [see below](#0x1009-and-0x100a--the-official-table) |
| `0x100A` | **Allowable discharge power** | 0 | plausible — [see below](#0x1009-and-0x100a--the-official-table) |

`0x1001` has been seen holding **2**, not just 0 or 1. Whatever this block is, it
is not purely boolean, so do not map it blindly onto binary sensors the way
`0x1004`–`0x1008` can be. `0x1001` changes over time and nobody has worked out what it
carries. `0x1009` and `0x100A` have a documented meaning in Marstek's own
table — see below.

The PV status flags follow daylight exactly (all four at 0 at night), which is
what confirms them.

`0x100B`–`0x10FF`: no response.

---

### `0x1009` and `0x100A` — the official table

Marstek's own register table — the one shipped with the Jupiter E and
photographed in
[stevedee78/Marstek-Jupiter-E-Modbus-ESPhome](https://github.com/stevedee78/Marstek-Jupiter-E-Modbus-ESPhome)
— gives both of these a meaning:

| Addr | Official name | Notes from the table |
|---|---|---|
| `0x1009` | charge and discharge marker | MSB: 1 = charging allowed, 0 = no charging. LSB: 1 = discharging allowed, 0 = no discharging. Example value `0x11` = "chargeable and dischargeable" |
| `0x100A` | allowable discharge power | in W, "maximum current permissible battery discharge" |

Two caveats before anyone maps these onto entities:

**The bit layout is not settled.** The table says MSB and LSB, but its own
example `0x11` fits *nibbles* (`0x10` charge, `0x01` discharge), not bytes
(`0x0100` / `0x0001`). Both readings are consistent with what was measured here
(0 and 1), because a full battery that may discharge but not charge reads 1
either way. Decode defensively until someone logs a full charge cycle.

**`0x100A` reading 0 is a measurement, not a dead register.** It stood at 0
throughout the observation period. With the discharge permission at 0 that is
plausible, but a non-zero value has not been seen here, so the scaling is
unverified.

---

## MAC address `0x1100`–`0x1105`

Example device, address `A4:C1:38:9F:2B:7E`:

| Addr | Content | ASCII |
|---|---|---|
| `0x1100` | `0x6134` | `a4` |
| `0x1101` | `0x6331` | `c1` |
| `0x1102` | `0x3338` | `38` |
| `0x1103` | `0x3966` | `9f` |
| `0x1104` | `0x3262` | `2b` |
| `0x1105` | `0x3765` | `7e` |

Twelve ASCII characters, lower-case hex, high byte first within each register.
Assembled: `a4c1389f2b7e` → `A4:C1:38:9F:2B:7E`.

Confirmed against the Bluetooth address the device advertises — that
cross-check is what makes this register certain rather than merely plausible.

`0x1106`–`0x11FF`: no response.

---

## Communication module firmware `0x1200`–`0x1205`

Same encoding: twelve ASCII digits, assembling to a build stamp.

```
202512040647   ->   2025-12-04, build 0647
```

Versioned **separately** from `0x001B`–`0x001F` and unchanged by an EMS firmware
update. The only way to detect a new comms module build.

`0x1206`–`0x13FF`: no response.

---

## Write registers `0x4000`+

`0x4000`–`0x43FF` return no data on FC3. **Not probed by writing** — everything in
this repository is read-only by design, and probing write registers on a
grid-tied inverter is a good way to find out what an undocumented write does.

Marstek's own table documents five of them, for function code `0x06`:

| Addr | Official name | Values from the table |
|---|---|---|
| `0x4000` | surplus power feed-in | 0 = off, 1 = on |
| `0x4001` | reset the jupiter | 1 = reset |
| `0x4002` | select EMS mode | 0 = internal EMS, 1 = external EMS (RS485) |
| `0x4003` | set the grid-connected power | range 30–800 W |
| `0x4004` | set the Device ID | range `0x08`–`0xF7` |

Documented is not the same as working: in the Home Assistant community forum a
Jupiter C Plus owner reports that writes to `0x4003` are
[ignored](https://community.home-assistant.io/t/marstek-jupiter-c-plus-modbus-tcp-rs485-write-commands-ignored-register-16387/1021269),
via FC06 and FC16, including after switching `0x4002`. The table also marks part
of its content as "not supported at the moment"; which part is not legible in
the available photograph.

---

## Everything else

**Full search on 30 September 2026**: all 65 536 addresses read one at a time
with FC3, unit 1, EE11 fixed at 5000 ms, 6 h 15 min
([`tools/vollsuche.py`](../tools/vollsuche.py)). Result:

| | Addresses |
|---|---|
| with a value | **65** — exactly the ranges on this page: `0x0001`–`0x002A`, `0x1000`–`0x100A`, `0x1100`–`0x1105`, `0x1200`–`0x1205` |
| exception 2 ("does not exist") | 65 465 |
| no answer at first, exception 2 on the retry | 6 — network or gateway dropouts, not registers |

For FC3 and unit 1 the map is therefore **complete**. Outside the four ranges
there is no readable holding register, and no loner between dead neighbours
either — which the earlier coarse sweep with 8-register probes could not look
for. The write registers `0x4000`+ are not among the 65: read, they return
exception 2.

### Other function codes

`regscan.py --probe`, 29 September 2026 through the EE11 in Modbus mode,
repeated on 1 October 2026 with `--rtu` and the EE11 transparent — same result:

| Code | Result |
|---|---|
| FC1 read coils | exception 1 — **no coils** |
| FC2 read discrete inputs | exception 1 — **no discrete inputs** |
| FC4 read input registers | exception 1 |
| FC17 report server id | no answer |
| FC43/14 device identification | no answer |

Coils and discrete inputs are separate address spaces; that holding registers
exist says nothing about them. Now it is measured: the device offers holding
registers and nothing else.

**FC17 and FC43 are ignored by the device itself.** In transparent mode the EE11
only passes raw RTU frames through; FC1, FC2 and FC4 came back that way as
exception 1 with a valid checksum, FC17 and FC43 stayed silent. So there is no
plain-text device identification — model and firmware are only in `0x0025` and
`0x001B`–`0x001F`.

**Correction.** This used to say the converter most likely swallowed FC17 and
FC43, because a Modbus stack that rejects unknown functions with exception 1
usually does so for all of them. This one does not.

### Unit IDs

The device answers on unit **1 and 11**, one device under two addresses. See
[the README](../README.md#unit-id-11--the-same-device-under-a-second-address).

---

## `0x0011` — fault code

The register holds the **decimal value of the hexadecimal fault code** printed in
the manual:

| Register reads | Hex | Manual calls it |
|---|---|---|
| `0` | — | no fault |
| `1028` | `0x404` | grid-side overheat protection |
| `1062` | `0x426` | *undocumented — gap between 422 and 440 in the manual* |
| `1483` | `0x5CB` | network anomaly |

Full table: [fault-codes.md](fault-codes.md).

Evidence: during a fault event, the Modbus register and the cloud fault code were
logged side by side. In 4 of 4 polls inside the fault window the register read
1062 while the cloud reported 426. One 3-minute fault window produced no matching
Modbus sample — it fell between two 10-minute polls. A sampling gap, not a
contradiction. Poll this faster than 60 s if you want to catch short faults.

## `0x0023` — unidentified

Observed band 35–39, narrow and slow-moving. Ruled out by direct comparison:

- **not battery current** — does not track charge/discharge transitions
- **not battery voltage** — does not track `0x000F`
- **not SoC** — does not track `0x0010`
- **not a second temperature** — see the three-month comparison below

The EMS firmware strings name two internal temperatures (`temp_1`, `temp_2`)
while Modbus exposes only one, which made this register the obvious candidate for
the second. Three months of logging rule that out. From September to December the
temperature register `0x000E` fell from a monthly mean of 20.8 °C to 0.9 °C and
covered −6 °C to +53 °C over that span; `0x0023` read `35` on 19 September 2026
and `36` on 11 December 2026. No scaling makes a temperature sit still through a
20 K seasonal swing.

An earlier version of this page argued instead that the value jumped from ~51 to
~37 across the 138 → 142 firmware update, and that a physical measurement should
not do that. That rested on a single reading taken on firmware 138 and was stated
more firmly than the evidence allowed. The temperature comparison above is the
one that holds.

What remains: a counter, an internal state code, or a calibration value.

If you have this device: reporting the value alongside your pack temperature and
cell count would help.
