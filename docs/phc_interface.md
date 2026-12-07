# Hypertherm Sensor PHC interface

This interface retains the external Hypertherm Sensor PHC for initial-height
sensing, ignition, pierce timing, and torch height. LinuxCNC remains responsible
for XY motion and for requesting a PHC cycle. No LinuxCNC Z axis, THCAD, or
QtPlasmaC components are added.

## Current software architecture

`burny_7i97t_test.ini` loads the existing MesaCT-generated `main.hal`, the
existing `io.hal`, and then `phc.hal`. The existing configuration uses
`hm2_eth` at `10.10.10.10`, two joints (X/Y), two PID loops, two encoder inputs,
and two bipolar PWM analog outputs. Those paths are unchanged.

The 7i97T isolated I/O names used here are:

| Physical terminal | HostMot2 HAL pin | Function |
| --- | --- | --- |
| TB5 OUT0 | `hm2_7i97.0.ssr.00.out-00` | PHC Cycle Start |
| TB5 OUT1 | `hm2_7i97.0.ssr.00.out-01` | PHC Auto Disable / Corner Hold |
| TB5 IN8 | `hm2_7i97.0.inmux.00.input-08` | PHC Motion Ready |
| TB5 IN9 | `hm2_7i97.0.inmux.00.input-09` | PHC Error or Breakaway |
| TB5 IN10 | `hm2_7i97.0.inmux.00.input-10` | PHC Retract Complete |

The output naming is consistent with the 7i97/7i97T HostMot2 SSR module. The
input module and inputs 0–3 are already present in this configuration; inputs
8–10 and SSR outputs 0–1 were not assigned by the existing HAL files.

## Signal behavior

`M64 P0` sets `motion.digital-out-00`, which becomes `phc-cycle-start-request`.
That request reaches OUT0 only while `motion.motion-enabled` is true. `M65 P0`
releases it. The same pattern maps `M64/M65 P1` to OUT1 and
`phc-auto-disable-request`.

PHC inputs are exposed as both named HAL signals and LinuxCNC motion inputs:

| Motion pin | PHC signal | M66 channel |
| --- | --- | --- |
| `motion.digital-in-00` | `phc-motion-ready` | `P0` |
| `motion.digital-in-01` | `phc-error` | `P1` |
| `motion.digital-in-02` | `phc-retract-complete` | `P2` |

The current HAL assumes active-high Mesa input pins. This is a software
assumption only: verify each input with a meter and HAL Show after wiring. If an
input is active-low, use the corresponding `input-08-not`, `input-09-not`, or
`input-10-not` pin in `phc.hal`. The PHC Error/Breakaway meaning and active state
also depend on the PHC DIP-switch configuration.

## Example sequence

See `phc_example.ngc`. It first checks that Error is inactive and stale Motion
Ready is low, asserts Cycle Start, waits for a Motion rising edge, and only then
executes XY motion. It releases Cycle Start before waiting for Retract Complete.
`#5399 < 0` is treated as an M66 timeout. The sample contains a prominent
warning: run it only with plasma ignition physically disabled during software
commissioning.

LinuxCNC 2.9 defines `L1` as a rising-edge wait and `L3` as a wait for a HIGH
state. Therefore `M66 P0 L1 Q10` waits for a Motion Ready rising edge and
`M66 P2 L3 Q10` waits for Retract Complete high. Timeout values are examples and
must be adjusted to the actual PHC and process.

## Corner hold

OUT1 is provided as a manually commanded Auto Disable / Corner Hold output. No
automatic corner detector or feed-override coupling is installed. Do not tie it
to axis velocity or feed override until the PHC manual and the machine behavior
have been verified. A future strategy may assert `M64 P1` around known slow
corner blocks and release it with `M65 P1`.

## Static and commissioning checks

1. Confirm the backup in `backup_pre_phc_20261207/` and inspect the diff before
   loading LinuxCNC.
2. With the plasma source disabled and ignition physically prevented, load the
   configuration and run `halcmd show pin` / `halcmd show net`.
3. Confirm `ssr.00.out-00` and `ssr.00.out-01` are FALSE at startup, Machine OFF,
   E-stop, reset, and shutdown.
4. With the PHC disconnected from ignition, issue `M64 P0`/`M65 P0` and observe
   the OUT0 indicator and the named `phc-cycle-start` signal. Repeat for P1.
5. Toggle the PHC Motion, Error, and Retract outputs using a controlled
   non-firing test and verify `input-08`, `input-09`, and `input-10` transitions.
   Confirm whether the `-not` variants are required.
6. Run the sample with a simulated or physically inhibited PHC and verify M66
   success and timeout behavior. Confirm `#5399` reporting in the Axis status.
7. Test program abort, feed hold, Machine OFF, E-stop, Mesa Ethernet loss, and
   restart. Confirm the PHC hardware interlock independently removes lifter and
   ignition permission.

The existing configuration does not expose a program-abort status pin to HAL,
and this small interface does not guess one. An abort while the machine remains
enabled must therefore be tested explicitly; before production, add and verify
an abort-state interlock (or an equivalent hardware interlock) that drops PHC
Cycle Start independently of G-code cleanup. The PHC hardware interlock and
plasma-source safety chain remain the final protection for abort, E-stop, and
communication-loss cases.

The hardware interlock remains a safety circuit. Software outputs must not
replace it, and this interface is not production-safe until wiring, polarity,
PHC DIP settings, optocoupler current, E-stop behavior, and the complete plasma
start/transfer chain have been measured on the actual machine.
