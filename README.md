<p align="center">
  <img src="design/MOTOR_TRIFASICO/exports/banner.jpg" alt="Three-Phase-Inverter" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/KiCad-10.0-314cb0" alt="KiCad 10">
  <img src="https://img.shields.io/badge/layout-in%20progress-e07b16" alt="Layout in progress">
</p>

# Three Phase Inverter

This project implements a three-phase inverter circuit using power electronics components. The design allows for the conversion of DC power to three-phase AC power, which is commonly used in industrial applications and motor drives.


## Technical Specifications

- **Power stage:** three half-bridges, 6× IRF840 MOSFETs (TO-220), bulk electrolytic capacitors on the DC bus, bridge-rectifier input
- **Gate drive:** 3× IR2110 high/low-side drivers with bootstrap supply
- **Isolation:** 6× PC817 optocouplers between the MCU PWM signals and the drivers, with separate logic (`GND_L`) and power (`GND_P`) grounds
- **Control:** STM32H523 firmware in [`code/THREE_PHASE_INVERTER/`](code/THREE_PHASE_INVERTER/) (CubeMX + CMake)


<table>
  <tr>
    <th align="center">Schematic Render</th>
    <th align="center">PCB 3D Render (raytraced)</th>
  </tr>
  <tr>
    <td align="center">
      <img src="design/MOTOR_TRIFASICO/exports/schematic.svg" width="420" alt="KiCad schematic">
    </td>
    <td align="center">
      <img src="design/MOTOR_TRIFASICO/exports/render_3d.png" width="420" alt="KiCad PCB 3D render">
    </td>
  </tr>
</table>


<table>
  <tr>
    <th align="center">Top Copper</th>
    <th align="center">Bottom Copper</th>
  </tr>
  <tr>
    <td align="center">
      <img src="design/MOTOR_TRIFASICO/exports/PCB_top.svg" width="420" alt="Top copper routing">
    </td>
      <td align="center">
      <img src="design/MOTOR_TRIFASICO/exports/PCB_bottom.svg" width="420" alt="Bottom copper routing">
    </td>

  </tr>
</table>

## Directory structure
```

├── code
│   ├── image.png
│   ├── readme.md
│   └── THREE_PHASE_INVERTER
│       ├── Core
│       │   ├── Inc
│       │   │   ├── main.h
│       │   └── Src
│       │       ├── main.c
│       │       ├── syscalls.c
│       │       ├── sysmem.c
│       │       └── system_stm32h5xx.c
├── design
│   ├── KicadLib
│   │   ├── Motor_3Phase.kicad_sym
│   │   └── STM32-Pill
│   ├── MOTOR_TRIFASICO
│   │   ├── MOTOR_TRIFASICO.kicad_pcb
│   │   ├── MOTOR_TRIFASICO.kicad_pro
│   │   ├── MOTOR_TRIFASICO.kicad_sch
│   │   ├── README.md
│   │   └── sym-lib-table
│   ├── MOTOR_TRIFASICO_RevE_referencia.png
│   └── Xport.py
└── README.md
```



## Layout status (Dec 2026 review)

There are no fabrication files or CI checks yet: 9 courtyard overlaps remain, listed below. The review pass fixed every connectivity problem without adding jumpers or using F.Cu. The board is still routed on B.Cu only.

- **Q1 gate was not connected.** The R8 → Q1 gate segment was missing; phases B and C had theirs. It was added at the same 0.5 mm width as the other gate traces.
- **GND_P clearance.** The diagonal GND_P link between U7 pins 11 and 13 passed 0.25 mm from pin 12 (`LIN`), under the 0.4 mm `Power` clearance. It is now routed as an L around the pin.
- **Pours rearranged so every net is one piece (4 unconnected items → 0).** `GND_L` (MCU/opto LED side) and `GND_P` (driver/power side) stay isolated by the PC817s as designed. The problem was that each net was broken up inside itself:
  - **`GND_L`** was in 3 pieces, so the phase-1/2 opto LEDs (R22–R25) had no return to J7. The `GND_P` pour covered the whole board with a higher priority, so it ate into the logic strip. `GND_L` now has the higher priority inside its own outline (the strip left of the optos), and it fills as one piece.
  - **`+VBUS`** was in 3 pieces, because the U_OUT/M_OUT output traces cut the bus into bands on a single layer. The two overlapping `+VBUS` zones were merged into one, and that zone now also runs down the free right-hand margin *behind* J2/J4, entering each phase band from the right. The redundant tail of the track that grounded H4 was removed: it crossed that margin, and H4 already sits in the `GND_P` pour.
  - **`GND_P`** keeps a strip along the board edge, outside `+VBUS`. That strip ties the bridge rectifier / bus-cap band to the bottom band. The last two splits were at the IR2110 output pins: the U_OUT/M_OUT/L_OUT trace leaves pin 5, and the only gap for the pour was blocked by pin 4. Pin 4 of the IR2110 is **NC** (no internal connection), so on U8 and U9 it is tied to `GND_P` and the pour flows through it.
- **Note for future edits.** Pin 4 is a *hidden* no-connect pin in the KiCad symbol, so that tie exists only on the PCB. Schematic parity reports it as two `net_conflict` warnings, which are expected. If you run *Update PCB from Schematic*, set U8/U9 pin 4 back to `GND_P` afterwards, or the `GND_P` split comes back. Note also that the pours keep the original 0.5 mm zone clearance. If the bus is mains-rectified, consider a larger clearance between `+VBUS` and the J2/J4 output pads.

Still open:

- **Courtyard overlaps.** 9 overlaps in the resistor stacks next to each IR2110 (2.54 mm pitch with 2.5 mm bodies). They can be built but are very tight.
- **ERC.** The errors come from the Pill symbol, whose pins are all typed as inputs. That is a symbol issue, not a wiring one.

To reproduce: `kicad-cli pcb drc --schematic-parity --refill-zones design/MOTOR_TRIFASICO/MOTOR_TRIFASICO.kicad_pcb`. It reports 0 unconnected items, and only the 9 courtyard errors remain.

## Credit
Built as coursework with 
- [Das Reyes (DasReyxr)](https://github.com/DasReyxr) 
- [Kevin Lara (Gyonyu)](https://github.com/Gyonyu) 
- [Iker Garcia (IKGB105)](https://github.com/IKGB105)
