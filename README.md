# ESP32 Peristaltic Pump

A slim, wall-mounted, 3D-printed peristaltic pump driven by a standard NEMA 17 stepper motor. It uses a 10 mm OD, 8 mm ID hose, common bearings and pins, and M3 screws in heat-set inserts.

![Animated exploded view of the pump](docs/images/exploded.gif)

The front cover is drawn see-through so the inside shows. There is also a [full HD video](docs/exploded-view.mp4).

> **Status:** the mechanical design is complete, but it has not been printed or tested yet. This repository does not contain ESP32 firmware yet.

## How it works

The three hose rollers are also the planet gears of a 6:1 planetary gearbox. The motor turns the sun gear, and the rollers walk around a ring gear built into the housing while they squeeze the hose. Because the gearbox and the pump are the same parts, the pump stays slim.

| Assembled | Cut through the middle |
|---|---|
| ![Assembled pump](docs/images/assembled.png) | ![Section view](docs/images/section.png) |

![Exploded view with part names](docs/images/exploded-labelled.jpg)

## Specifications

| | |
|---|---|
| Motor | NEMA 17, 5 mm D shaft, 24 mm long |
| Gear ratio | 6:1 (sun 15, planets 3 x 30, ring 75, module 1) |
| Steps per rotor turn | 1200 full steps with a 200-step motor |
| Hose | 10 mm OD, 8 mm ID |
| Flow per rotor turn | under 11 mL (calculated upper limit, not measured) |
| Size without motor and hose | about 129 x 87 x 53 mm |
| Supports needed for printing | none |

## Hardware to buy

| Part | Quantity | Used for |
|---|---|---|
| NEMA 17 stepper motor | 1 | |
| 6805-2RS bearing, 25 x 37 x 7 | 2 | rotor |
| 625-2RS bearing, 5 x 16 x 5 | 6 | rollers |
| Dowel pin 5 x 30 | 3 | rollers |
| Dowel pin 5 x 10 | 2 | centring the front cover |
| Shim, 5 ID x 0.5 thick, about 9 OD | 6 | rollers |
| Heat-set insert M3 x 5.7 | 10 | 4 housing, 6 rotor |
| Heat-set insert M3 x 3 | 4 | sun gear |
| M3 x 4 socket head screw | 4 | sun gear |
| M3 x 8 socket head screw | 10 | 4 motor, 6 rotor |
| M3 x 10 socket head screw | 4 | front cover |
| #8 x 2 in wood screw | 3 | wall |
| Hose, 10 mm OD x 8 mm ID | as needed | |

## Parts to print

| Part | Quantity | File |
|---|---|---|
| Sun gear | 1 | [sun-gear_print-1.stl](print/stl/sun-gear_print-1.stl) |
| Housing | 1 | [housing_print-1.stl](print/stl/housing_print-1.stl) |
| Roller, 30.0 mm | 3 | [roller-30mm_print-3.stl](print/stl/roller-30mm_print-3.stl) |
| Carrier plate, rear | 1 | [carrier-plate-rear_print-1.stl](print/stl/carrier-plate-rear_print-1.stl) |
| Carrier plate, front | 1 | [carrier-plate-front_print-1.stl](print/stl/carrier-plate-front_print-1.stl) |
| Pillar | 3 | [pillar_print-3.stl](print/stl/pillar_print-3.stl) |
| Front cover | 1 | [front-cover_print-1.stl](print/stl/front-cover_print-1.stl) |

The same parts are in [print/3mf](print/3mf), grouped by assembly step with the right quantities. Use PETG or ASA, 0.2 mm layers, 5 walls and 40% infill. [Spare rollers](print/spare-rollers) at 29.8 and 30.2 mm let you loosen or tighten the squeeze on the hose.

## Assembly

![All parts laid out by assembly step](docs/images/assembly-steps.png)

1. **Sun gear on the motor.** Four M3 screws in heat-set inserts hold it on the D shaft.
2. **Housing on the motor**, with the rear bearing and the two locating pins.
3. **Bearings in the rollers.**
4. **Rotor.** Put the rollers between the two carrier plates and slide the rotor in.
5. **Hose** around the rollers.
6. **Front cover** with the front bearing.
7. **On the wall** with three screws, hoses pointing down.

The [build notes](docs/build-notes.md) have the details for each step, the print settings and how to tune the hose squeeze.

![Cutaway of the sun gear on the motor shaft](docs/images/sun-gear-cutaway.png)

## Files

| Folder | Contents |
|---|---|
| [cad](cad) | SolidCraft source file and a STEP file of the full assembly |
| [print](print) | 3MF and STL files, already in print position |
| [docs](docs) | Build notes and pictures |
