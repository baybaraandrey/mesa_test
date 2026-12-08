# X-axis PID tuning — iteration 2

This note records the analysis performed before changing tuning values. The
configuration was not given a new `FF1` or `MAX_OUTPUT` because no measured
steady-state voltage/velocity pair was supplied.

## Backup made first

The pre-change working files are in:

`../backup_pid_iter2_20261208/`

It contains `burny_7i97t_test.ini`, `main.hal`, `io.hal`, and `phc.hal`.

## Current X configuration

| Item | Current value |
|---|---:|
| `P`, `I`, `D` | `1`, `0`, `0` |
| `FF0`, `FF1`, `FF2` | `0`, `0`, `0` |
| `BIAS`, `DEADBAND` | `0`, `0` |
| `MAX_OUTPUT` | `1` |
| `MAX_VELOCITY` | `20` mm/s (1200 mm/min) |
| `MAX_ACCELERATION` | `20` mm/s² |
| `FERROR`, `MIN_FERROR` | `5`, `1` mm |
| `ENCODER_SCALE` | `-1688` |
| `ANALOG_SCALE_MAX` | `10` |

Y values and the current PHC include state were not changed.

## Wiring and limits verified from the files

- `main.hal` loads `pid.x` and sets `pid.x.maxoutput` from
  `[JOINT_0]MAX_OUTPUT`.
- `joint.0.motor-pos-cmd` is connected to `pid.x.command`; Mesa encoder
  position is connected to both `joint.0.motor-pos-fb` and `pid.x.feedback`.
- `pid.x.output` is connected directly to
  `hm2_7i97.0.pwmgen.00.value`; there is no intervening software limiter.
- `pwmgen.00.scale=10` converts the arbitrary HAL value to duty-cycle
  command (`value/scale`), and offset mode makes zero command 50% duty cycle.
  With a correctly calibrated ±10 V analog interface, this is approximately
  1 output unit = 1 V. The PID component itself is not intrinsically a
  voltage controller; the voltage interpretation comes from this downstream
  scaling and the electrical calibration.
- `FF1` is loaded into `pid.x.FF1`. LinuxCNC PID applies it to the derivative
  of commanded position (commanded speed), which is mm/s here.
- Encoder filter is enabled (`encoder.00.filter=1`), quadrature mode is
  selected (`counter-mode=0`), and the configured scale remains `-1688`.

The static files cannot prove encoder polarity or motor/command polarity. With
the drive inhibited, verify that a known positive command produces the expected
sign at `pid.x.command` and that the encoder position/velocity sign agrees with
it when the axis is moved by a safe, independent method. Do not change the
encoder scale during this check.

## No numerical FF1 or MAX_OUTPUT yet

For a constant-speed capture, use the average signed command voltage `V_m` and
the average signed encoder velocity `v_m` during the same steady-state window:

```text
FF1 = V_m / v_m                 [V/(mm/s)]
V_required_at_20 = 20 * FF1    [V]
```

Equivalently, `V_required_at_20 = V_m * (20 / v_m)`. A numerical result cannot
be calculated from the INI alone. The example values in older calibration notes
are examples, not measurements for this machine.

After the voltage is measured, propose (do not blindly apply):

```text
MAX_OUTPUT_proposed = min(10, V_required_at_20 * verified_margin)
```

`verified_margin` must be selected only after the CMC drive's safe input range,
mechanical clearance, current limit, and independent hardware inhibit are
verified. Until then, the working values remain `FF1=0` and `MAX_OUTPUT=1`.

## HAL Scope setup

`autosave.halscope` was prepared with these channels on `servo-thread`:

1. `joint.0.vel-cmd`
2. `joint.0.motor-pos-cmd`
3. `joint.0.motor-pos-fb`
4. `joint.0.f-error`
5. `joint.0.f-error-lim`
6. `pid.x.output`
7. `pid.x.saturated`
8. `pid.x.saturated-count`
9. `hm2_7i97.0.encoder.00.velocity`
10. `hm2_7i97.0.packet-error-level`
11. `hm2_7i97.0.packet-error`

The requested `hm2_7i97.0.packet-error-total` name is not provided by the
installed LinuxCNC 2.9 `hm2_eth` documentation. `packet-error-level` is the
available cumulative/recent error-level indication, while `packet-error` marks
the most recent cycle. Confirm names on the target installation with:

```bash
halcmd show pin hm2_7i97.0
halcmd show pin pid.x
halcmd show pin joint.0
```

Before any powered test, confirm the capture is live and record the following
without moving the machine:

```bash
halcmd getp pid.x.maxoutput
halcmd getp hm2_7i97.0.pwmgen.00.scale
halcmd getp hm2_7i97.0.encoder.00.scale
```

For the controlled operator test, record `V_m`, `v_m`, the sign in both
directions, peak `pid.x.output`, whether `pid.x.saturated` becomes true, and
the maximum following error. Do not start a physical move until the independent
drive inhibit/E-stop chain has been verified and the test area is clear.

## Expected response

At `MAX_OUTPUT=1`, the PID output can only request approximately ±1 V under
the calibrated scaling, so a 20 mm/s command may saturate and accumulate
following error even with `P=1`. Adding a measured FF1 should provide the
steady-state velocity command and reduce constant-speed following error. A
larger MAX_OUTPUT may be needed only if the measured voltage required at
20 mm/s exceeds the present limit and the drive/mechanics are proven safe.

## Rollback

No X tuning value was changed in this iteration. To restore the complete
pre-iteration files, copy the files from `backup_pid_iter2_20261208` back to
the configuration directory with LinuxCNC stopped, then restart and verify the
values with `halcmd`. Restore `autosave.halscope` separately if the expanded
scope channel list is not wanted.

## Existing real-time/communication issue

The last local LinuxCNC run logged `Unexpected realtime delay on task 0 with
period 1000000` and multiple joint following-error messages. LinuxCNC itself
advised running the Latency Test and resolving that condition before powered
tuning. This is separate from PID parameter selection. Also check the Mesa
Ethernet `packet-error`/`packet-error-level` channels during a live run; this
environment has not established a live hardware session for this analysis.
