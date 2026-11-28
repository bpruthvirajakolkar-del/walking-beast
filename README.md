# Theo Jansen Walking Robot

A desk-scale walking machine built from popsicle sticks and a small DC gear motor, based on Theo Jansen's famous *Strandbeest* linkage. A single rotating crank drives an 11-bar linkage per leg that turns circular motion into a smooth, flat-footed walk, with no gears or wheels touching the ground.

This repository holds the project's web page: a short write-up with build photos and a **live, animated model of one Jansen leg** that runs right in the browser.

> **Live demo:** open `theo-jansen-robot.html` in any browser, or see the GitHub Pages link below if it's enabled.

---

## Highlights

- **Live linkage simulation.** The leg is computed in real time from Jansen's standard link lengths and drawn as SVG. The dashed red curve is the exact path the foot traces.
- **Zero dependencies.** One self-contained HTML file with no frameworks, build step or internet connection needed. The photos are embedded in the file.
- **Works everywhere.** It adapts to phone screens, follows your system's light/dark mode, and respects *reduced motion* settings. A Play/Pause button controls the animation.

## The physical build

| | |
|---|---|
| **Mechanism** | Jansen linkage, 11 bars per leg |
| **Frame** | Popsicle sticks with skewer pivots |
| **Drive** | DC gear motor turning a crank |
| **Body** | Cardboard box holding the motor and wiring |
| **Tools** | Soldering iron, hot glue, oscilloscope, bench power supply |
| **Team** | 3 members |

## How it works

1. The motor turns a short **crank**.
2. The crank pushes and pulls a network of linked bars attached to fixed pivots on the body.
3. The bar lengths are tuned so the foot **lifts, swings forward, then presses down and stays flat** while it pushes back. That long flat stretch is what makes the body glide instead of bobbing.
4. Legs are set at different crank angles, so **at least one foot is always on the ground**.

### Link lengths used in the simulation

These are Jansen's published "holy numbers", in arbitrary units:

| a | b | c | d | e | f | g | h | i | j | k | l | m (crank) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 38 | 41.5 | 39.3 | 40.1 | 55.8 | 39.4 | 36.7 | 65.7 | 49 | 50 | 61.9 | 7.8 | 15 |

Each joint position is found with circle–circle intersection: every free joint sits where two bars of known length, hanging from two known points, meet. Stepping the crank angle from 0° to 360° traces out the foot path.

## Running it locally

No setup is needed:

```bash
git clone https://github.com/<username>/theo-jansen-robot.git
cd theo-jansen-robot
# then just open the file
start theo-jansen-robot.html      # Windows
open theo-jansen-robot.html       # macOS
xdg-open theo-jansen-robot.html   # Linux
```

## Publishing with GitHub Pages

1. Go to **Settings → Pages** in this repository.
2. Under *Build and deployment*, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and click **Save**.
3. After a minute, the page is live at
   `https://<username>.github.io/theo-jansen-robot/theo-jansen-robot.html`

*Tip:* rename the file to `index.html` and the shorter link `https://<username>.github.io/theo-jansen-robot/` works on its own.

## Project structure

```
.
├── theo-jansen-robot.html   # the whole site: text, styles, embedded photos, animation
└── README.md
```

## Credits

- **Built by** Pruthviraj Akolkar and team
- **Guided by** Prof. Kiran Wakchaure
- **Course:** Makerspace, Sanjivani University
- **Mechanism design:** [Theo Jansen](https://www.strandbeest.com/), Dutch kinetic artist and creator of the Strandbeest
