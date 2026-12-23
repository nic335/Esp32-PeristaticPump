# Build notes

All sizes are in mm unless stated otherwise.

## Printing

| Setting | Value |
|---|---|
| Material | PETG or ASA. Do not use PLA, the motor gets warm. |
| Nozzle and layer | 0.4 nozzle, 0.2 layers |
| Walls and infill | 5 walls, 40% infill |
| Supports | None |
| Elephant foot compensation | On, about 0.15 |

Every file in `print/` already lies the right way up:

- Sun gear: hub down.
- Housing: back face down.
- Rollers: smooth end down, gear teeth up.
- Carrier plates: flat inner face down.
- Pillars: lying on one flat.
- Front cover: front face down.

Print a small test piece first with a 4.0 hole for the M3 inserts, a 5.0 hole for the pins and a 16.1 pocket for the 625 bearing. If one of them does not fit on your printer, adjust before you print the housing.

## Assembly

![Parts for each step](images/assembly-steps.png)

### 1. Sun gear on the motor
1. Melt the four M3 x 3 inserts into the hub, one at a time. Let each one cool before the next.
2. Clear any plastic out of the shaft hole.
3. Slide the gear on, hub toward the motor, with the flat in the hole on the flat of the shaft. Leave 2.4 between the hub and the motor face.
4. Put a drop of threadlocker on the four M3 x 4 screws. Tighten them gently in opposite pairs, a little at a time. The flat carries the torque, and the screws only stop the gear from sliding.

Do this before the motor goes in the housing, because you cannot reach these screws afterwards. Longer screws do not fit.

### 2. Housing on the motor
1. Melt four M3 x 5.7 inserts into the front face of the housing.
2. Bolt the housing to the motor from the inside with four M3 x 8 screws.
3. Press a 6805 bearing into the back of the housing.
4. Press the two 5 x 10 pins into the front face. About 5 stays above the surface. They centre the front cover, so do not leave them out.

### 3. Bearings in the rollers
Press one 625 bearing into each end of the three rollers.

### 4. Rotor
1. Melt an M3 x 5.7 insert into both ends of the three pillars.
2. Press the three 5 x 30 pins into one carrier plate.
3. On each pin, add a shim, a roller and another shim. All gear teeth go toward the motor.
4. Fit the pillars and the second plate, then six M3 x 8 screws.
5. Check that every roller spins freely.
6. Slide the rotor into the housing. Turn it slowly until the teeth mesh with the sun gear and the housing.

### 5. Hose
Lay the hose in from the front, around the rollers. Turn the rotor by hand while you work it in. Both ends leave from the same side.

### 6. Front cover
1. Press the second 6805 bearing into the cover.
2. Push the cover onto the two pins and the rotor. The ribs inside the cover hold the hose.
3. Fit four M3 x 10 screws. Tighten them in opposite pairs.

### 7. On the wall
Fix the pump with three #8 x 2 in wood screws, hoses pointing down. Two screws go at the top and one at the bottom. Put the top or bottom screws in a stud where you can, and use drywall anchors for the others.

## Changing the hose
Remove the four front screws and pull the cover off. Swap the hose and put the cover back. The motor and rotor stay in place.

## Tuning the squeeze
The gap between a 30.0 roller and the housing is 1.7, against two hose walls of 1.0 each. That is a 15% squeeze.

| Problem | Print these rollers | Gap |
|---|---|---|
| Hose leaks back or loses suction | 30.2 | 1.6 |
| Normal start point | 30.0 | 1.7 |
| Motor stalls or hose wears fast | 29.8 | 1.8 |

In the SolidCraft file the roller diameter is the parameter `roller_od`. The gear teeth do not change with it.

## What has been checked
Checked on the model:

- The gears turn without touching where they should not, and the only overlaps are the intended ones, such as inserts in their holes and the cover ribs on the hose.
- Every print file is a closed solid that sits flat on the bed.

Not checked: strength under load, motor torque with a real hose, flow, and hose life. The design assumes a motor shaft 24 long with a flat 15 long, so measure yours first.
