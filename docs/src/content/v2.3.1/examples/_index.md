---
title: "Examples"
weight: 40
---

Runnable examples live in a separate project, **[JCAL-examples](https://github.com/carmelolg/JCAL-examples)**, which depends on
JCAL from Maven Central. Since 2.3.1 they are no longer shipped inside the library jar.

```bash
git clone https://github.com/carmelolg/JCAL-examples.git
cd JCAL-examples
mvn compile exec:java -Dexec.mainClass=io.github.carmelolg.jcal.examples.quickstart.Runner
```

The pages below walk through the main ones:

- **[Game of Life 2D](game-of-life-2d/)** — Classic Conway's Game of Life with Moore neighborhood.
- **[Heat Diffusion](heat-diffusion/)** — Multi-valued states and heat propagation with Von Neumann neighborhood.
- **[Game of Life 3D](game-of-life-3d/)** — Three-dimensional cellular automaton with Carter Bays' rules.
- **[Game of Life UI](game-of-life-ui/)** — Real-time Swing visualisation with glider and blinker patterns.

All the examples:

| Example | Main class (`io.github.carmelolg.jcal.examples.`…) | Output |
|---------|------------------------------------------------------|--------|
| Game of Life in one file | `quickstart.Runner` | Console |
| Game of Life, Gosper glider gun | `gameoflife.Runner` | GIF + PNG |
| Heat diffusion | `heatdiffusion.Runner` | GIF + PNG |
| 3D Life | `gameoflife3d.Runner` | GIF + PNG, one tile per Z-slice |
| 3D still life (Carter Bays) | `gameoflife3d.StillLifeRunner` | Console |
| Epidemic (SIR) | `epidemic.Runner` | Console |
| Simple window | `ui.SimpleUiRunner` | Swing window |
| Window with controls | `ui.AdvancedUiRunner` | Swing window |
| 3D window | `ui.Life3DUiRunner` | Swing window, one panel per Z-slice |
