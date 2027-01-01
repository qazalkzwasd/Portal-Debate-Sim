[README.md](https://github.com/user-attachments/files/37081730/README.md)
# Portal Gravity Sim

Two portal mouths joined by a zero-length tunnel, in a uniform gravity field. Gravity is solved from general relativity's weak-field equations, so it passes through the portal the same way objects do.

## Files

| File | Open it to… |
|---|---|
| [portal.html](portal.html) | Run the 3D sim (needs an internet connection the first time, to load three.js). |
| [portal2d.html](portal2d.html) | Watch a 2D slice of the field change as bodies pass through. Works offline. |
| [guide.html](guide.html) | Read how it works, the equations, and experiments to try. |
| [portal_physics.tex](portal_physics.tex) | Get the write-up as a paper (compile with pdflatex or Overleaf). |

## Getting around (3D sim)

- **Drag** to rotate, **scroll** to zoom, **right-drag** to pan.
- **Look at** buttons jump to either face of either mouth, or edge-on.
- **Quick views** switch between ready-made combinations (Clean, Field flow, Topology, Stress, Distortion, Everything).
- The panel's **–** button collapses it; each section also folds.

| Key | Does |
|---|---|
| `1`–`5` | Switch experiment |
| `Space` | Pause / resume |
| `C` | Follow the block's frame |
| `L` | Field lines on / off |
| `F` | Flow particles on / off |
| `H` | Tunnel drawing on / off |
| `P` | Matching points on the two mouths |
| `G` | Rubber-sheet grid |
| `S` | Cycle what the slice shows |

## The experiments

1. **Vertical loop**: a block falls through the portal over and over.
2. **Moving portal**: mouth A drops over a resting block, and B sends it out sideways.
3. **Rope looped through the portal**: a closed loop that can't be pulled out.
4. **Straight pass-through**: the control; the speed in equals the speed out.
5. **Horizontal loop**: both mouths at one height, block on a frictionless floor.

## Panels

- **Experiment**
  - **Starting flux** chooses how the portal was built: *None* (neutral, the outside field untouched) or *Balanced* (no energy gained per lap).
  - **Block has mass / Block mass** decide whether the block's own gravity matters.
  - **Light pulse** sends light instead of a block.
  - **Mouths held in place** lets the mouths fall freely when off.
  - **Quality** trades speed for accuracy.
- **Field lines & flow**: where gravity points, traced through the portal. *Disturbance* shows only what the portal changes.
- **Curvature**: a slice through the scene showing field strength, potential (which sets clock rates) or tidal stretch. The rubber-sheet grid draws the potential as a dented sheet.
- **Tunnel drawing**: the tunnel pictured through an extra dimension. Its shape is only a drawing.
- **Readout**: the live numbers.
  - **Q** is the flux trapped in the tunnel: mouth A pulls like a mass +Q, B pushes like −Q.
  - **C** is the energy gained per lap, per unit mass.
  - **Energy balance** should stay near 0.
  - **Computing each frame** shows how much work each frame takes, which is why heavy views slow it down.
- **Show the checks** (in Readout): brings back the live verification, meaning seam continuity, the full energy ledger and the stated conditions.
- **Graphs**: energy, flux through each face, flux along the tunnel, and block speed.

## 2D field slice

- **Click** to drop a body, **shift-click** to throw one upward.
- The **starting-flux slider** sets which mouth attracts.
- **Steady drip** drops a body every 2 s, so you can watch traffic polarize the portal over time in the Q and C graph.

## Good first experiments

- Mode 1 with starting flux *None*: the block speeds up every lap, while the energy balance stays near 0.
- Mode 1, *Balanced*, block mass off: the block is trapped, bobbing between two still points. Turn mass on: after a while it breaks free.
- Mode 5 with a heavy block: it speeds up with no height difference at all, because its own flux builds up in the tunnel.

See [guide.html](guide.html) for why each of these happens.
