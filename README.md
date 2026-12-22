# Marlin 2.1.3 for the Sidewinder X2: Linear Advance + Input Shaping + M600

> **⚠️ Calibrate your own printer.** The probe offset (`M851 Z-1.86`), input shaping, pressure
> advance and flow values below were measured on one specific X2. Don't copy the Z offset: a wrong
> value can drive the nozzle into the bed. Run the probe-offset wizard after flashing.
>
> Unofficial build, for the Artillery Ruby board only. Flash at your own risk.

Download: `firmware.bin` from the [latest release](https://github.com/gleparc/SidewinderX2-Marlin-2.1.3/releases/latest).

Built 2026-12-05 from the MarlinBuilds 2.1.3 Sidewinder X2 `Config.h`, PlatformIO
`env:Artillery_Ruby`: RAM 35.1%, flash 43.8%. Files are in `Sidewinder-X2-2.1.3/`:

The firmware was built with assistance from Claude Opus 5.5

| File | What |
|---|---|
| `Config.h` | The full config (Marlin 2.1.3 reads only this file; Configuration*.h are ignored) |
| `firmware.bin` (+ `.sha256`) | Current build, sha256 `d3b5bb40…638fd5` |
| `patches/M997-dfu-print-guard.diff` | M997 refuses during a print, turns heaters off, reboots into DFU |
| `patches/G30-legacy-report.diff` | G30 reports and ends like 2.1.2, so the TFT probe-offset wizard works |

## Changes from the MarlinBuilds config

| Setting | Change | Why |
|---|---|---|
| Z2_DRIVER_TYPE, G34 (Z_STEPPER_AUTO_ALIGN) | removed | The Ruby drives both Z motors from one driver |
| LIN_ADVANCE | on, default K 0.05 | Linear advance |
| INPUT_SHAPING_X / _Y | on, default 40 Hz / 0.15 | Input shaping (ZV) |
| SHAPING_MIN_FREQ | 15 Hz | Lets M593 accept 15–40 Hz for calibration |
| SHAPING_MAX_STEPRATE | 30000 | Smaller shaping buffer (≈375 mm/s of X+Y) |
| ADVANCED_PAUSE_FEATURE, NOZZLE_PARK_FEATURE, FILAMENT_LOAD_UNLOAD_GCODES | on | M600, M701/M702 |
| HEATER_0_MAXTEMP / BED_MAXTEMP | 255 / 140 (stock 275 / 150) | X2 spec: highest settable target 240 / 130 °C |
| ENABLE_LEVELING_AFTER_G28 | on | Saved mesh is active after every G28 |
| SDSUPPORT, HOST_STATUS_NOTIFICATIONS | off | The X2's SD slot is on the TFT. Leaving them on froze the TFT probe-offset wizard |
| G30 (patch) | 2.1.2 report format, no move to probed point | The BTT TFT probe-offset wizard needs both |
| M997 (patch) | print guard + DFU entry | Safe one-command flashing |

Motion defaults are the same as Artillery stock 2.0.9.1: max accel 2000/2000/100/10000,
print 800, travel 2000, retract 10000, max speed 300/300/50/60, JD 0.032, S-curve on.
Steps/mm 80/80/400/445 (stock 80.121/80.121/402/445).

## Building from source

The firmware is Marlin [2.1.3](https://github.com/MarlinFirmware/Marlin/tree/2.1.3)
(commit `1f3bcf2`) plus the two patches and `Config.h`. With PlatformIO installed, from this repo's root:

```
git clone --depth 1 -b 2.1.3 https://github.com/MarlinFirmware/Marlin.git
cd Marlin
git apply ../Sidewinder-X2-2.1.3/patches/*.diff
cp ../Sidewinder-X2-2.1.3/Config.h Marlin/
pio run -e Artillery_Ruby
```

The result is `.pio/build/Artillery_Ruby/firmware.bin`.

## Flashing from OctoPi linux (need dfu-util installed)

1. Send `M997` (OctoPrint disconnects; `lsusb` shows `0483:df11`).
2. `sudo dfu-util -a 0 -s 0x08000000:leave -D firmware.bin`
3. Power-cycle. (Power-cycling also cancels DFU mode.)

`M502` resets to the compiled defaults above and **loses the calibration below**. After a
reflash or `M502`, re-send the calibration block and `M500`.

---

# Calibration results (2026-12-13)

All tuned on this firmware with OrcaSlicer, PLA at 210 °C.

| What | Value | How it was found |
|---|---|---|
| Probe offset | X 27.25, Y −12.80, **Z −1.86** | TFT probe-offset wizard |
| Input shaping X | **49 Hz** | Orca frequency tower 15–110 Hz, best at 21.70 mm |
| Input shaping Y | **38 Hz** | same tower, best at 14.54 mm |
| Damping X / Y | **0.08** | Orca damping tower, best at 12.20 mm on both |
| Junction deviation | **0.032** | Was 0.25 in the Orca profile and caused layer shifts |
| Pressure advance (K) | **0.065** | Orca pressure-advance test |
| Max accel X / Y | 2000 (3000 tested clean) | 3500 + JD 0.25 shifted layers |
| Travel speed | 150–200 mm/s | |

To store it on the printer (and after any reflash or `M502`):

```
M851 Z-1.86
M593 X F49 D0.08
M593 Y F38 D0.08
M900 K0.065
M205 J0.032
M500
```

Check with `M503`. Redo input shaping after mechanical changes (belts, eccentric nuts,
head/extruder). Recheck PA if accelerations change a lot. A bed mesh: `G28`, `G29`, `M500`.

---

# OrcaSlicer settings

Printer **Artillery Sidewinder X2 0.4 nozzle - Best**, filament **Artillery Generic PLA -
Calibrated**. Backups: the `.orca_printer` files in the Windows share.

## Printer settings → Motion ability

| Setting | Value |
|---|---|
| Emit limits to G-code | on (Orca's limits replace the printer's at print start) |
| Resonance avoidance | off (not needed with input shaping) |
| Emit input shaping | on, ZV, X 49 Hz / Y 38 Hz, damping 0.08 / 0.08 |
| Max speed X / Y / Z / E | 200 / 200 / 12 / 60 mm/s |
| Max accel X / Y / Z | 2000 / 2000 / 200 |
| Max accel E | 2000 (5000 suggested, stock is 10000) |
| Max accel extruding / retracting / travel | 2000 / 2000 (5000 suggested) / 2000 |
| Max junction deviation | 0.032 |

X can go to 3000 (tested clean). Y moves the heavy bed on TMC2100 drivers: keep it at 2000
if a layer ever shifts. Process accelerations above these limits are capped to them.

## Filament: Artillery Generic PLA - Calibrated

| Setting | Value |
|---|---|
| Nozzle | 210 °C (first and other layers) |
| Bed (High Temp / PEI) | 70 °C |
| Flow ratio | 0.93 (see the `M221 S95` note below) |
| Pressure advance | on, 0.065 (adaptive off) |
| Max volumetric speed | 10 mm³/s (was 8.1) |
| Retraction override | length 0.3 mm, retract on layer change off, wipe off |
| Fan | 100% from layer 2 |

## Printer settings → Machine G-code

### Machine start G-code

```
; Initial setups
G90 ; absolute coordinates
M83 ; relative extrusion
M200 D0 ; disable volumetric E
M220 S100 ; reset speed factor
M221 S100 ; reset extrusion factor

; Heating: bed to temp, nozzle warm but not oozing while probing
M140 S[bed_temperature_initial_layer_single]
M104 S150
M190 S[bed_temperature_initial_layer_single]

; Home and level
G28 ; home all axes
@BEDLEVELVISUALIZER
G29 ; probe the bed (turns the mesh on)
M420 S1 Z3 ; mesh on, fade out by 3 mm

; Final heating
G1 Z5 F3000
G1 X10 Y0.5 F6000 ; park at prime start
M109 S[nozzle_temperature_initial_layer]
M190 S[bed_temperature_initial_layer_single]

; Prime line
G1 Z0.25 F600
G1 X100 Y0.5 E10 F1200 ; first line
G1 X100 Y1.1 F3000 ; step over one line width
G1 X10 Y1.1 E10 F1200 ; second line, next to the first
G1 Z0.6 F600 ; lift so the first travel doesn't drag the line
M221 S{if layer_height<0.075}100{else}95{endif}
```

Changes from the old start G-code (2026-12-13):
- **Prime line fixed.** It used `E15` / `E30`, written for absolute extrusion, but `M83` makes
  E relative: 45 mm of filament instead of about 11, and about 20 mm³/s on the second line
  (twice what the hotend can melt). Now 10 mm per line at F1200 (about 5 mm³/s).
- **Second prime line sits next to the first** (Y0.5 → Y1.1) instead of on top of it (0.3 mm apart).
- **Removed `M900 K0.12` and `M900 W… H… D…`.** PA comes from the filament (0.065), and
  W/H/D does nothing in 2.1.3.
- **Probes at 150 °C** so the nozzle doesn't ooze on the bed during `G29`, then heats to print
  temperature at the prime position.
- **Removed `G1 Z3` before `G28`** (homing lifts Z itself) and the `G92 E0` lines (no effect with relative E).

Notes:
- `M221 S95` (95% extrusion for layers ≥ 0.075 mm) stays. The flow ratio 0.93 was calibrated
  with it, so real flow is 0.93 × 0.95 ≈ 0.88. If you ever remove the line, set flow ratio to about 0.88.
- To start faster, use the saved mesh: delete `@BEDLEVELVISUALIZER` and `G29`, keep
  `M420 S1 Z3` (the mesh saved with `M500` is used). Only if the bed is consistent.
- If the first layer is slightly too squished after the switch to probing at 150 °C, adjust with
  `M290 Z+0.02` during the first layer.

### Machine end G-code

```
G4 ; wait for moves to finish
G1 E-2 F2400 ; retract to reduce oozing

; Anti-stringing wiggle
G91 ; relative coordinates
G1 X1 Y1 F1200
G90 ; back to absolute before the Z move

; Raise nozzle and present bed
{if layer_z < printable_height}G1 Z{min(layer_z+120, printable_height)} F600{endif} ; lift to 120 mm above the print
G1 X10 Y290 F6000 ; nozzle back-left, bed forward

; Reset print setting overrides
M200 D0 ; disable volumetric E
M220 S100 ; reset speed factor
M221 S100 ; reset extrusion factor

; Shut down
M106 S0 ; fan off
M104 S0 ; hotend off
M140 S0 ; bed off
M150 P0 ; LED off (delete to keep the light on)
M85 S0 ; idle timeout off
M84 ; motors off
```

Changes from the old end G-code (2026-12-13):
- **Z lift fixed.** `G90` came after the Z move, so it ran in relative mode and moved *up by*
  layer height + 120 mm (a 100 mm print ended at Z 320, tall prints hit the 400 mm limit).
  `G90` now comes first, and the lift runs at F600.
- **Bed is presented:** `G1 X10 Y290` brings the bed forward.
- **Removed `z_offset`** from the lift (that's Orca's offset; the firmware applies `M851 Z-1.86`).
- **Retract 2 mm** instead of 0.5 mm, and removed `G92 E0` (no effect with relative E).
- `M84` turns off Z too; fine on the X2, the lead screws hold the gantry.

### Other G-code fields

| Field | Value | Why |
|---|---|---|
| Change filament G-code | `M600` | Was empty. Colour changes from the layer slider: parks, unloads, waits for "continue" on the TFT/OctoPrint |
| Layer change G-code | `;AFTER_LAYER_CHANGE` / `;[layer_z]` | Comments only, fine |

## Calibration with Orca (how it was done)

1. Frequency tower: **Calibration → Input Shaping → Frequency**, ZV, 15–110 Hz.
   Read the height of the cleanest band on each face, then find the `M593 F…` line for that
   layer in the G-code (about 1.6 Hz per mm on this tower).
2. Damping tower: **Calibration → Input Shaping → Damping** with the frequencies above; the
   tower sweeps 0.003–0.40 (about 0.0067 per mm).
3. Pressure advance: **Calibration → Pressure advance** at the everyday accelerations.
4. Keep JD at 0.032 during the tests. At 0.25 the towers shifted layers.

---

# Credits and license

- [Marlin Firmware](https://github.com/MarlinFirmware/Marlin) by the Marlin contributors.
- Base `Config.h` from MarlinBuilds (config credits: thisiskeithb, Artillery 3D).

Licensed under the GNU GPL v3, like Marlin. See [LICENSE](LICENSE).
