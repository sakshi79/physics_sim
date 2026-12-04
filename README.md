# physics_sim: 2D physics simulations, two ways

Python implementations of simulations from Matthias Müller's [Ten Minute Physics](http://matthiasmueller.info/tenMinutePhysics) tutorials. Each simulation is written twice:

- **From scratch:** the physics is implemented by hand with NumPy, and Pygame draws it.
- **On a physics engine:** the same scene is rebuilt on [Pymunk](http://www.pymunk.org/) (Chipmunk2D).

Writing both versions shows what a physics engine actually does for you: integration, collision detection and contact resolution. 

## Demos

<table>
<tr>
<td align="center" width="50%"><img src="cannonball.gif" width="100%" alt="Cannonball simulation"><br><sub>Cannonball</sub></td>
<td align="center" width="50%"><img src="billiard.gif" width="100%" alt="Billiard simulation"><br><sub>Billiard</sub></td>
</tr>
</table>

---

## Setup

```bash
pip install numpy pygame pymunk
```

## Simulations

| Simulation | From scratch (NumPy) | Pymunk |
|---|---|---|
| Cannonball | `python cannonball2d.py` | `python cannonball2d_pymunk.py` |
| Billiard | `python billiard.py` | `python billiard_pymunk.py` |

## Controls

| Key | Action | Applies to |
|---|---|---|
| `R` | Reset the simulation | All |
| `D` | Enter physics debug mode | Pymunk versions |
| `↑` / `↓` | Change the coefficient of restitution between the balls | Billiard |

---

## Blog

I wrote a three-part series on simulating physics with Pymunk and Pygame on [Medium](https://medium.com/@sakshi77).

## Acknowledgements

The simulations follow Matthias Müller's [Ten Minute Physics](http://matthiasmueller.info/tenMinutePhysics) tutorials; the Pymunk versions are my own rebuilds on a physics engine.
