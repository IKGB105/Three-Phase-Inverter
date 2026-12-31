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

The PCB is still a work in progress (the last log entry is "add zones"), so there are no fabrication files or CI checks yet. A review pass fixed two real defects:

- **Q1 gate was not connected.** The R8 → Q1 gate segment was missing; phases B and C had theirs. Without it the high-side MOSFET of phase A would float. The segment was added on B.Cu at the same 0.5 mm width as the other gate traces.
- **GND_P clearance.** The diagonal GND_P link between U7 pins 11 and 13 passed 0.25 mm from pin 12 (`LIN`), under the 0.4 mm `Power` clearance. It is now routed as an L around the pin.

Still open, for the team to decide:

- **Split pours.** `+VBUS`, `GND_P` and `GND_L` are each split into islands that are not connected to each other (4 unconnected items in DRC). For example, the phase-C `+VBUS` region (C22/C27/C28/Q5) does not reach the phase-A/B region. Joining them is a current-capacity decision, not a cosmetic one.
- **Courtyard overlaps.** 9 overlaps in the resistor stacks next to each IR2110 (2.54 mm pitch with 2.5 mm bodies). These can be built but are very tight.
- **ERC.** The errors come from the Pill symbol, whose pins are all typed as inputs. That is a symbol issue, not a wiring one.

To reproduce: `kicad-cli pcb drc --refill-zones design/MOTOR_TRIFASICO/MOTOR_TRIFASICO.kicad_pcb`.

## Credit
Built as coursework with 
- [Das Reyes (DasReyxr)](https://github.com/DasReyxr) 
- [Kevin Lara (Gyonyu)](https://github.com/Gyonyu) 
- [Iker Garcia (IKGB105)](https://github.com/IKGB105)
