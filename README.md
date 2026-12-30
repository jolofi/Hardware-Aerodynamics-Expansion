# Reference voltage PCB and nosecone for the EEEBot

First-year group project at the University of Nottingham (team of 4). This repository holds my two parts: a small printed circuit board and a front nosecone.

## PCB (KiCad)

![3D view of the board](CPD%203d%20view.png)

- Two-layer board, 55 x 31 mm
- An 840 ohm / 560 ohm divider, designed to give about 2.0 V from a 5 V supply
- An LM358 op-amp wired as a unity-gain buffer after the divider
- One ceramic and one electrolytic capacitor for supply decoupling
- Screw terminal for VIN, VOUT and GND

## Nosecone (Autodesk Inventor)

A front nosecone with a swept main plane and endplates, 3D-printed and fitted to the robot. Its effect on airflow was not measured.

## Files

| File | What it is |
|---|---|
| `CPD schematic.kicad_sch` | Schematic |
| `CPD PCB kicad.kicad_pcb` | Board layout |
| `frontpartofcar2.ipt`, `frontpartofcar2.stl` | Nosecone CAD and print file |
