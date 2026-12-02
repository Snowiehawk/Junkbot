# Hoverboard controller engineering log

Last updated: 2026-12-01 (Mountain time)

## Scope and status

Junkbot is evaluating a salvaged three-phase BLDC hoverboard hub motor and its original controller as a candidate robotic actuator. Reuse existing open-source firmware rather than implement motor control from scratch. This log records operator-reported measurements and results from the local Codex diagnostic handoffs; it is not an independent electrical certification.

**Current state: firmware backed up; replacement build review-only; no replacement firmware flashed; motor movement not yet tested.** The open blocker is electrical compatibility verification. Keep the controller and probe unpowered pending the next passive measurement session. Do not treat this record as approval to flash or energize the motor.

Related actuator experiment: [issue #1](https://github.com/Snowiehawk/Junkbot/issues/1).

## Hardware inventory

| Item | Identification |
| --- | --- |
| Motor | Salvaged three-phase permanent-magnet outrunner hub motor, with Hall feedback; exact electrical rating and torque unknown |
| Controller under test | Master LC-TWO-SYS-V4.2 20200803 (revision read by operator); Gen2.3.1 / former Gen2.7 is the working upstream layout |
| MCU | GigaDevice GD32E230C8T6, Cortex-M23 |
| Gate drivers | U6, U7, U8: EG2131, markings verified in macro photos |
| Phase locations | U6 near JP1 (green), U7 near JP2 (blue), U8 near JP3 (yellow); physical phase associations still require electrical verification |
| Current shunt | R44 marked 3R5m, nominally 3.5 mΩ; gain and calibration unverified |
| Original battery | 7S1P lithium-ion; nominal 25.9 V for 3.7 V cells; original battery disconnected during controller tests |
| Programmer | Raspberry Pi Zero W Rev 1.1, OpenOCD native bcm2835gpio |
| Bench supply | Korad KD3005D, configured 24 V / 0.100 A limit for logic/debug tests; not a motor test rating |

The secondary controller is not qualified by measurements on the master. Preserve it as an unmodified reference.

## 2026-11-30: SWD wiring and controller power

Operator-reported unpowered resistance checks:

| Probe pair | Reading |
| --- | --- |
| Meter probes touching | 0 Ω |
| Pad A to MCU pin 48 (VDD) | 0 Ω |
| Pad A to MCU pin 36 (reported) | 0 Ω; unexpected connection, not resolved |
| Pad A to pad D | OL |
| Pad B to MCU pin 37 (PA14/SWCLK) | 0.1 Ω |
| Pad C to MCU pin 34 (PA13/SWDIO) | 0.1 Ω |
| Pad D to MCU pin 47 (VSS) | 0 Ω |
| Original black battery terminal to pad D | 0 Ω |

Controller input measured 24 V before startup; logic initially measured 0 V. A momentary press of the original power-button contacts latched power on. Logic supply measured 3.325 V and later 3.328 V.

Verified programming connections (Pi component-side view, square pin 1 upper left; controller letters are endpoint labels rather than physical ordering):

```text
 1 (square)       2
 3                4
 5                6 GND   ---- pad D
 ...              ...
23 SWCLK         24 SWDIO ---- pad C
 | 
 +---------------------------- pad B

Pi 23 = BCM GPIO11; Pi 24 = BCM GPIO8.
Controller pad A = logic supply, not connected to Pi.
```

Pi and controller independently powered during SWD; motors and original battery disconnected. No reset line used.

### Signal integrity investigation

| Configuration | Outcome |
| --- | --- |
| Breadboard, 100 kHz | Debug connection failed (ABORT / SELECT) |
| Breadboard, 10 kHz | Intermittently identified MCU; corrupted DPIDR aborted guarded read |
| Breadboard, 5/2/1 kHz | Some clean ID runs, but repeated failures/parity errors |
| Direct leads about 20 cm | Still unreliable; best recorded trial 38/48 correct ID pairs |
| Direct leads under 5 cm, Pi-side joints resoldered | 48/48 at 2 kHz, 64/64 at 5 kHz, 64/64 in each of three fresh 10 kHz sessions |

The final rework resolved observed instability. Lead length and solder quality changed together; exact root cause not isolated. Configured clock rate was not independently measured. Successful configuration used a transient Pi-side SWDIO pull-up request, not independently measured.

## 2026-11-30: Factory firmware preservation

Completed two matching, nonblank 65,536-byte application-flash reads from 0x08000000–0x0800FFFF. Both copies verified by SHA-256 on the Pi and after transfer to Windows. These were two reads within one halted debug session. No erase, unlock, unprotect, flash write, or debugger-issued reset occurred.

| Identity/protection check | Reported result |
| --- | --- |
| DPIDR | 0x0BF11477 |
| CPUID | 0x411CD200 (Cortex-M23 r1p0) |
| MEM-AP | AHB5 at index 0 |
| DBG_ID | 0x19090410 |
| Density | 0x00080040 (64 KiB flash, 8 KiB SRAM) |
| FMC_OBSTAT | 0xFFFFFF00; guarded protection/error bits clear |

Protection preflight and capture each completed 64 exact ID pairs and eight agreeing protection reads. Backup covers application flash only, not option bytes, OTP or factory ROM; restoration has not been demonstrated. No further application-flash read is required for this checkpoint.

**Private evidence:** Original binaries, hashes, raw diagnostic logs, local paths and photographs are retained locally. Do not upload proprietary factory firmware to this public repository.

## 2026-12-01: Replacement firmware and macro review

- Upstream: [Hoverboard Firmware Hack Gen2.x](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x) and [GD32 source](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x-GD32).
- Source revision staged during provisioning: `a9e22602b0d85b42a1a931b7e046cd9e31274587` (do not assume this identifies the exact final candidate without its local build manifest).
- Review-only candidate: Target 3 / Layout 1, 7S, standalone UART. Clean rebuild reproduced candidate binary. Motor-output interlock prevents gate PWM output even upon ARM command; offline tests do not establish electrical safety. No flashing.
- Reviewed 14 macro photographs at original 9600 × 5400 resolution. Driver marking and PCB identity established; several traces are hidden.
- Factory timer CHCTL2 = 0xDDD; candidate = 0x777. Neither value alone establishes physical routing or gate timing. Upstream [routing discussion](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/issues/16#issuecomment-1709605500) and [reported damage with a test binary](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/issues/16#issuecomment-2850715233) motivate independent verification.
- Factory samples ADC channels 8, 7, 6 and 4. Candidate expects PA6 for current and PA4 for pack voltage. Full circuit, gain and offset unverified.
- Factory Hall bit order PB11 / PC14 / PA1; candidate reverses outer bits. Socket mapping, phase correspondence and motor alignment remain unverified.
- Factory and candidate use PB6 TX / PB7 RX for USART0 in offline boot analysis; factory also enables USART1 on PA2/PA3. Connector routing and electrical levels are unknown.

### Step 0: Unpowered discharge check

Both sources physically disconnected. Initial battery input 292.6 mV and logic 0.3 V; subsequent readings 266 mV at input and 0.3 mV at logic. Operator discharged residual input charge with a 10 Ω resistor at verified sub-0.3 V input, then reported 0 V and a 1.1 mV rebound on the meter. Step 0 accepted for that session only. Reverify zero voltage before any future resistance session; do not use a low-ohm discharge resistor on a live rail.

### A1: U6 green-phase gate-input routing (completed)

Corrected resistance readings reported by operator on 2026-12-01. An earlier set in millivolts was taken in the wrong meter mode and is excluded from resistance evidence.

| Probe pair | Measured resistance |
| --- | --- |
| Probe baseline | 0 Ω |
| U6 pin 4 to pad D | 0 Ω |
| PA10 to HIN | OL |
| PA10 to LIN | 0.3 Ω |
| PB15 to HIN | 0.3 Ω |
| PB15 to LIN | OL |

**Measured routing: PA10 to LIN; PB15 to HIN.** This agrees with the upstream swapped high/low routing report for this phase. OL means beyond meter range in this setup, not proof of absolute isolation. This establishes the tested connections only, not output waveforms or motor readiness. U7 and U8 remain unverified.

## 2026-12-01: Offline comparison and minimum measurement queue

Source: operator-provided Codex controller verification handoff, dated 2026-12-01. These are reported offline results; no hardware was contacted, no new meter readings were taken, and no firmware was flashed during this review.

### Upstream comparison

- [Pinned upstream Gen2.3.1 hardware reference](https://github.com/RoboDurden/Hoverboard-Firmware-Hack-Gen2.x/tree/5b5bef733ab71459dd623b49e348eb4010ab6499/target_3%3DGD32E230/v1_%28ex2.7%29) contains a 4,096-byte public factory fragment. Offline comparison with the beginning of the private backup found 4,091 matching bytes and five differing offsets: 0x0168, 0x085C, 0x0862, 0x0A28 and 0x0A2C. Supports closely related factory firmware, not full-image equivalence. The fragment ends before the relevant timer, ADC, Hall and UART routines; the upstream Dummy image is not a factory reference.
- Combined, gate-driver, Hall/UART, op-amp and power/sense drawings were reviewed. A1 agrees with the upstream CH2 main/complementary routing. Other routes are predictions until measured.
- EG2131 HIN is active high and LIN is active low. A1 establishes U6 PA10 / CH2 main to LIN (pin 3) and PB15 / CH2 complementary to HIN (pin 2). This supports the candidate's intended off-state logic for U6, but interlocking can also suppress simultaneous on requests. Neither CHCTL2 word (factory 0xDDD; candidate 0x777) nor a truth table establishes actual gate timing.
- The ADC, Hall and UART uncertainties documented above remain open. The review-only binary remains interlocked and is not approved for flashing or drive operation.

### Photo-tool experiment

| Tool | Reported experiment and outcome |
| --- | --- |
| PRISM | Screened all 14 original 9600 × 5400 images; representative front/rear reconstruction; native-resolution A1 spot tests missed both known connections. Not suitable as continuity evidence in this case. |
| PCB ReTrace | Accepted 12/28 front and 3/15 rear photo overlaps. Useful for view alignment, not electrical continuity proof. |

Both tools ran locally. No photos were uploaded by the review, and no inferred connection was promoted to measured status. Retain the original images and raw comparison logs privately.

### Revised passive bench queue (not yet performed)

Replaces the earlier 28–37-reading estimate with **19 first-pass individual resistance readings in the clean case**, including six gate-input readings. Excludes the two fresh rail-voltage safety checks and one shorted-probe baseline. Additional readings are conditional on ambiguity. A1 is complete and must not be repeated.

Before the next meter session: disconnect Pi and bench power, battery, motors and UART adapter. Verify both input and logic rails remain near 0 V in DC-voltage mode. Record the shorted-probe baseline once in resistance mode. Use the private oriented photo checklist (NEXT-UNPOWERED-CHECKS.html). Do not infer physical probe locations from connector color.

| Group | Predicted connection checks (not measured yet) | First-pass readings |
| --- | --- | ---: |
| A2 / U7 blue | PB14 (U1 pin 27) → HIN; PA9 (U1 pin 30) → LIN; PB14 → LIN (cross/isolation) | 3 |
| A3 / U8 yellow | PB13 (U1 pin 26) → HIN; PA8 (U1 pin 29) → LIN; PB13 → LIN (cross/isolation) | 3 |
| Driver phase routing | Three VS-to-phase-post checks | 3 |
| Analog sense paths | Three targeted analog screens | 3 |
| Hall socket | Four signal/return matches | 4 |
| UART socket | Three TX/RX/return matches | 3 |
| Total | Clean-case passive first pass only | 19 |

For A2/A3 the two intended paths should be clearly direct low-ohm readings; cross readings should show no direct connection. If any intended path is missing/ambiguous or the cross reads low or drifts, also measure the other cross (main timer pin → HIN) for that driver and report all results. Record actual steady resistance with units, OL or drifting, not only beeps. Stop on unexpected readings and investigate rather than assume the phase pattern.

Separate release checks remain mandatory: actual startup/gate switching timing, voltage/current calibration, motor Hall-to-phase alignment, and UART levels/protocol. Passing passive checks does not authorize powered drive tests. No power-up, flash, erase, unlock, unprotect, reset, safety guard bypass or hardware modification is authorized by this documentation.

### A2 and A3: U7/U8 gate-input measurements (completed)

Operator-reported resistance readings, 2026-12-01. Both boards unplugged, supply and logic rails reported near zero before testing. Meter shorted-probe baseline: 0.2 Ω. Values below are raw reported meter readings (not baseline-subtracted).

| Driver | Probe pair | Reading |
| --- | --- | --- |
| U7 blue | U1 pin 27 (PB14) to HIN | 0 Ω |
| U7 blue | U1 pin 27 (PB14) to LIN | OL |
| U7 blue | U1 pin 30 (PA9) to LIN | 0 Ω |
| U8 yellow | U1 pin 26 (PB13) to HIN | 0 Ω |
| U8 yellow | U1 pin 26 (PB13) to LIN | OL |
| U8 yellow | U1 pin 29 (PA8) to LIN | 0 Ω |

All six match predicted first-pass paths. No conditional extra cross readings required under the revised checklist. The reported zero-ohm readings indicate direct low-resistance connections at this meter's resolution, not literal zero conductor resistance. Together with A1, the measured connections support complementary timer outputs to HIN and main timer outputs to LIN across U6/U7/U8. This verifies input routes only, not phase-post continuity, gate timing, or permission to energize the bridge.

13 first-pass resistance checks remain: three VS-to-phase-post, three analog screens, four Hall signal/return matches, and three UART TX/RX/return matches. Extra tests remain conditional on unexpected results. No flash or powered tests authorized.

Operator measurement presentation preference: group by physical gate-driver chip first and MCU physical pin number second; identify gate-driver inputs by HIN/LIN. Supply oriented annotated diagrams of exact physical points.

### B: Gate-driver VS-to-phase-post measurements (completed)

Operator-reported raw resistance readings, 2026-12-01, same unpowered session as A2/A3 (shorted-probe baseline reported as 0.2 Ω). EG2131 VS is pin 6.

| Probe pair | Reading |
| --- | --- |
| U6 VS to JP1 (green) | 0.2 Ω |
| U7 VS to JP2 (blue) | 0.2 Ω |
| U8 VS to JP3 (yellow) | 0 Ω |

All three are consistent with direct low-resistance connections at the meter's resolution. Phase-post routing is confirmed for the measured VS connections on the master PCB. This does not establish MOSFET gate timing or motor Hall/phase alignment.

**Remaining passive queue: 10 first-pass readings** (three analog screens, four Hall signal/return matches, three UART TX/RX/return matches). Additional tests remain conditional on ambiguity. No powered testing or firmware changes authorized.

## Current checkpoint and next work

- [x] Identify controller and MCU.
- [x] Establish repeatable SWD communication.
- [x] Preserve and verify factory application flash.
- [x] Compile interlocked upstream-based review candidate.
- [x] Complete high-resolution board photo review.
- [x] Record A1 gate input routing.
- [x] Offline review: upstream diagrams and partial factory comparison; PRISM and PCB ReTrace evaluated against A1. No inferred routes accepted as measured.
- [x] Reduce and prioritize the passive bench queue: 19 clean-case individual resistance readings including six A2/A3 checks (plus rail safety and baseline checks; conditional extras if ambiguous). See revised queue above.
- [x] Confirm rails discharged and baseline; complete A2 and A3. All six readings match predictions. Do not repeat A1/A2/A3.
- [x] Complete Step B: three VS-to-phase-post checks; all match.
- [ ] Complete remaining 10 first-pass passive analog, Hall and UART checks. No results yet.
- [ ] Validate electrical timing, protection calibration, UART voltage and Hall/phase alignment with separately approved test plans.
- [ ] Obtain explicit authorization before flashing or motor testing.

## Recordkeeping protocol

Use this version-controlled file as the canonical shared measurement log for the controller workstream. Append dated observations after each test group, preserve raw values and units, identify the board and conditions, and distinguish observed, inferred and unknown. Record failed experiments rather than silently replacing them. Keep private originals and proprietary firmware outside GitHub. Codex and ChatGPT should read this file before requesting previously recorded measurements, and update it after verified results. Do not turn a proposed test into a completed check without evidence.

This log does not replace a safety gate or authorize hardware changes.
