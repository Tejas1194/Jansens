# Jansen's walking mechanism

A simulation of the eight-link leg that Theo Jansen uses in his walking sculptures. One rotating crank drives the whole leg, and the foot traces a nearly flat path while it is on the ground.

![Animation of the linkage](images/jansen_animation.gif)

Course project for ME 232 Kinematics and Dynamics of Machines at IIT Bombay (2024), by Tejas Wandile, Dhruvi Modi and Rohan Kumar. I worked on the loop equations, the position analysis and the starting guess for the solver.

## What we found

- The foot moves in a nearly straight line for part of each step.
- It returns quickly through the air, so it spends less time off the ground.
- Acceleration changes sharply at the two ends of the step, which could cause wear.
- Changing any link length spoils the flat part of the path.

## Run it

```bash
pip install mechanism numpy matplotlib notebook
jupyter notebook jansen_linkage.ipynb
```

## Files

| File | What it is |
|---|---|
| `jansen_linkage.ipynb` | Analysis and animation |
| `docs/report.pdf` | Report |
| `images/` | Animation and figure |
| `cad/` | SolidWorks part |

## Credit

The solver is the open-source [mechanism](https://github.com/gabemorris12/mechanism) package by Gabriel Morris (MIT license).

The slides and the original copy of the solver are on the `archive` branch.
