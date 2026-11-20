# Candidate actuator: hoverboard BLDC hub motor + holding brake

**Status:** Exploratory design candidate, **not yet qualified**  
**Tracking:** [Issue #1](https://github.com/Snowiehawk/Junkbot/issues/1)  
**Git branch:** `design/hoverboard-bldc-holding-brake`  
**Relationship to baseline:** Evaluate alongside brushed motors, custom gearing, and other actuator options. Do not replace or degrade existing designs until experiments support it.

## Concept

A salvaged self-balancing hoverboard wheel usually contains a three-phase permanent-magnet BLDC outrunner whose rotating shell forms the wheel. Use the hub motor for motion, add position feedback and suitable field-oriented motor control (FOC), and use a mechanically engaged holding brake to support stationary gravity loads without continuous motor current.

Preferred initial brake concept: **spring-applied, electrically released, normally engaged**. Also compare a low-cost disk-and-caliper brake with an actuator that is fail-safe on power loss. Distinguish *holding* braking from dynamic/service braking: a holding brake should engage only after the axis is sufficiently stationary unless it has a verified dynamic braking rating.

### Operating sequence

1. Validate position and torque sensors, supply, and brake state. Motor supports the gravitational load.
2. Confirm adequate motor torque is available, then energize/release the holding brake.
3. Command trajectory using closed-loop joint-position control and current/velocity limits.
4. Decelerate to near zero speed and settle at target while motor continues supporting load.
5. Apply holding brake and verify via brake-state sensor and/or a bounded proof-load test.
6. Reduce motor torque/current only after positive hold confirmation.
7. To move again, reestablish motor support torque **before** releasing the brake.
8. On shutdown, power loss, or fault, prefer fail-engaged braking and controlled recovery; verify the system still cannot fall under credible single faults. On restart, reconcile absolute joint position.

**Engineering caveat:** A mechanically held position can shift by brake compliance, drivetrain backlash or frictional slip. Never infer exact joint pose solely from the motor rotor Hall signals. Evaluate an output-side encoder.

## Torque framework

For a horizontal 0.50 m lever and 2 kg payload, ignoring the arm's own mass:

```text
tau_payload = m * g * r
            = 2.0 kg * 9.81 m/s^2 * 0.50 m
            = 9.81 N*m at the shoulder
```

The 3 kg stretch payload raises *payload-only* shoulder torque to **14.715 N·m** at 0.50 m. These are **lower bounds**, not design ratings. Add arm/link self-weight, motor/gearbox mass distribution, tool weight, friction, acceleration, emergency events, dynamic factor, and an appropriate safety margin. Each joint requires its own free-body diagram.

An example 350 W at 350 rpm computes `tau = P / omega ≈ 9.55 N·m`, but **does not establish** that any hoverboard motor can deliver that point continuously, at stall or at low speed. Characterize the actual motor and cooling configuration.

For a reduction stage, estimate motor-side torque demand by joint torque divided by gear ratio and efficiency. Brake capacity depends on placement: motor-side brakes benefit from reduction but allow output backlash, while output-side brakes need the full joint holding torque and tend to constrain pose more directly. Account for brake slip, gear failure and thermal limits.

## Minimum sufficient decomposition and measurement gates

| Gate | Task | Measurable output / exit criteria |
| --- | --- | --- |
| 0 | Define candidate and instrumented fixture | Motor identity, dimensions, wheel radius, safe mounting and electrical interlocks |
| 1 | Characterize motor | Phase resistance, back-EMF / Kv, pole count if measurable, Hall map, current/torque/speed traces, winding temperature vs time |
| 2 | Compute joint loads | Shoulder and elbow torque budgets (static and dynamic), gear ratio range, bearing loads and brake required holding torque |
| 3 | Prove controlled motion | Compatible BLDC inverter + FOC or equivalent, closed-loop joint encoder; controlled motion under light load with repeatable stops |
| 4 | Qualify brake alone | Static hold torque, slip, commanded engagement/disengagement times, release power, thermal behavior, spring power-off hold |
| 5 | Integrate motor, brake and gearing | Safe handoff both directions; measured idle-hold input power, backlash, position drift and restart after loss of power |
| 6 | Compare candidates | Cost, usable torque, mass, packaging, speed, efficiency, temperature, safety, maintainability, printability vs existing paths |
| 7 | Go/no-go decision | Document evidence and remaining limitations; advance only if full target and safe operation are supported |

Each gate should include a photo or diagram of the fixture, a bill of materials with costs, instrument calibration or uncertainty, raw results, and a short pass/fail narrative. Do **not** set arbitrary torque success criteria before the joint load study is complete.

## Candidate equipment and existing technology to investigate

- Salvaged hoverboard BLDC wheel and matching driver or documented compatible third-party FOC hardware.
- **VESC-compatible** controllers or **ODrive** for controllable BLDC/FOC experiments; check exact current, voltage, Hall, encoder and firmware compatibility before purchase.
- Output-side absolute encoder for joint position, with mechanical index/homing backup when appropriate.
- Commercial spring-applied electromagnetic holding brake as the benchmark, compared with a mechanically actuated disk/caliper prototype.
- Bench fixture with rigid load path, load cell or calibrated lever-and-weights, current sensing, winding temperature sensing, hard stops, power cutoff and restraint/catch.

A commercial spring-applied brake may cost more than the salvaged motor; record the complete system cost. Evaluate gearbox options even if the motor seems torquey, because moving and accelerating arm links is different from simply holding a load.

## Failure modes to explicitly test

- Abrupt power removal during a stationary hold, and during a controlled low-speed move.
- Insufficient motor torque before brake release, or premature motor-current reduction before brake engagement.
- Brake mechanically slips, overheats or releases inadvertently.
- Controller restarts with stale position estimate; joint moves while brake is engaged.
- Gear tooth breakage, coupler looseness, output bearing overload, electrical short or driver overcurrent.
- Brake engages at speed, applies shock loads or damages gearing.
- Repeated start-stop cycles create more heat or position error than expected.

**Do not** support a full arm or place people under a load during initial tests. Prototype brake alone is not a safety-rated device; use physical stops, restraints and a protected test rig.

## Working decisions

- **Selected for investigation:** Hoverboard BLDC + mechanical holding brake as a parallel candidate.
- **Not selected yet:** Specific motor, controller, gearbox ratio, encoder, brake, placement, or target brake torque rating.
- **Next action:** Obtain/identify a salvaged hoverboard motor and build a safe characterization fixture. Start with a small load and an instrumented torque test.

Keep [Issue #1](https://github.com/Snowiehawk/Junkbot/issues/1) updated with actual measurements, not assumed motor specifications.
