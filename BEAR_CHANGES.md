# Bear Extruder Calibration Changes (ported to Prusa Firmware 3.14.1)

This tree is **official Prusa Firmware v3.14.1** with the minimal Bear Lab calibration
modifications from [BEARCAL_3.10.1_f19c3a](https://github.com/bear-lab-3d/Prusa-Firmware/releases/tag/BEARCAL_3.10.1_f19c3a).

Intended for **Bear extruder 0.7.0-alpha+** on **MK2.5S / MK3S(+)**. Use at your own risk.

## Why

The Bear extruder is slightly taller than the stock MK2.5S/MK3S extruder. These changes
let self-test and XYZ/Z calibration succeed. They also keep alternative hotend fans at
full speed (stock firmware can throttle them to 50%, which can damage some fans and
reduce cooling).

## Changes

### 1. Z axis length — `calibrate_z_auto` (Marlin)

In older Prusa firmware this was an if/else in `Marlin_main.cpp` (`+2.0` for MK3, `+9.0`
otherwise). Bear always used `+2.0` (MK3 / Bear extruder height).

In **3.14.1** that logic is a per-variant macro. Stock MK3S uses `9`; this build sets
MK3S variants to **`2`**:

- `Firmware/variants/MK3S.h`
- `Firmware/variants/MK3S-E3DREVO.h`
- `Firmware/variants/MK3S-E3DREVO_HF_60W.h`

```c
#define Z_MAX_POS_XYZ_CALIBRATION_CORRECTION 2
```

`Marlin_main.cpp` already does:

```c
current_position[Z_AXIS] = Z_MAX_POS + Z_MAX_POS_XYZ_CALIBRATION_CORRECTION;
```

### 2. Z axis length — `lcd_calibrate_z_end_stop_manual` (ultralcd)

In `Firmware/ultralcd.cpp`, stock firmware uses `Z_MAX_POS-3.f` for MK2/MK2.5 and
`Z_MAX_POS+4.f` for MK3/MK3S (and MK2.5S). Bear always uses the MK2.5 value:

```c
current_position[Z_AXIS] = Z_MAX_POS-3.f;
```

### 3. Alternative hotend fan

In MK3S variant configs, silent alt-fan PWM is raised from 128 to full speed:

```c
#define EXTRUDER_ALTFAN_SPEED_SILENT 255
```

## Compatibility notes (from Bear Lab)

- Compatible with Bear extruder on MK2.5S/MK3S (original or Bear frame).
- Not aimed at MK2.5/MK3 (non-S); use stock firmware for those with Bear extruder.
- Not compatible with MK2(S).

## Credits

- [Prusa Research](https://github.com/prusa3d/Prusa-Firmware) — base firmware
- [Bear Lab](https://github.com/bear-lab-3d/Prusa-Firmware) — calibration patches
