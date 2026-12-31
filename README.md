# Jansen's walking mechanism

A simulation of the eight-link leg that Theo Jansen uses in his walking sculptures. One rotating crank drives the whole leg, and the foot traces a nearly flat path while it is on the ground.

![Animation of the linkage](JansenAnimation-ezgif.com-video-to-gif-converter.gif)

Course project for ME 232 Kinematics and Dynamics of Machines at IIT Bombay (2024), by Tejas Wandile, Dhruvi Modi and Rohan Kumar. I worked on the loop equations, the position analysis and the starting guess for the solver.

## What we found

- The foot moves in a nearly straight line for part of each step.
- It returns quickly through the air, so it spends less time off the ground.
- Acceleration changes sharply at the two ends of the step, which could cause wear.
- Changing any link length spoils the flat part of the path.

## Run it

```bash
pip install mechanism numpy matplotlib notebook
jupyter notebook Jansen_Linkage_ME232.ipynb
```

Skip the first code cell, which installs a local copy of the library, and delete the line `from vectors import Vector` in the next one.

## Files

| File | What it is |
|---|---|
| `Jansen_Linkage_ME232.ipynb` | Analysis and animation |
| `ME 232 KINEMATICS AND DYNAMICS OF MACHINES.pdf` | Report |
| `KDOM.SLDPRT` | SolidWorks part |

## Credit

The solver is the open-source [mechanism](https://github.com/gabemorris12/mechanism) package by Gabriel Morris (MIT license). The `mechanism` and `mechanism-master` folders are copies of it, not our work.
