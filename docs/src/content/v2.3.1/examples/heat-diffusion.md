---
title: "Heat Diffusion"
date: 2026-04-30
draft: false
summary: "Multi-valued cell states and Von Neumann neighborhood heat propagation."
toc: true
---

Demonstrates how to use **multi-valued cell states** to model numeric quantities.
This automaton simulates heat spreading from hot cells to their neighbors using a Von Neumann
(4-directional) neighborhood.

{{< callout type="info" >}}
The example starts from three HOT cells on a 40×40 grid and evolves for 30 iterations,
writing `output/heatdiffusion/evolution.gif` and `final.png`. Grid size, sources and
iterations are in `src/main/resources/application.yml`. Heat spreads orthogonally
(not diagonally) to adjacent cells.
{{< /callout >}}

## Running the Example

The example lives in [JCAL-examples](https://github.com/carmelolg/JCAL-examples), which depends on JCAL from Maven Central:

```bash
git clone https://github.com/carmelolg/JCAL-examples.git
cd JCAL-examples
mvn compile exec:java -Dexec.mainClass=io.github.carmelolg.jcal.examples.heatdiffusion.Runner
```

---

## Full Code

**File:** [`heatdiffusion/HeatDiffusionRule.java`](https://github.com/carmelolg/JCAL-examples/blob/master/src/main/java/io/github/carmelolg/jcal/examples/heatdiffusion/HeatDiffusionRule.java)

```java
package io.github.carmelolg.jcal.examples.heatdiffusion;

import io.github.carmelolg.jcal.core.CellularAutomataRule;
import io.github.carmelolg.jcal.grid.Cell;
import io.github.carmelolg.jcal.grid.CellState;

import java.util.List;

/**
 * Hot cells stay hot. A warm cell becomes hot next to a hot one, and cools down without
 * other warm neighbours. A cold cell warms up next to a hot cell or two warm ones.
 */
public class HeatDiffusionRule extends CellularAutomataRule {

    static final CellState COLD = new CellState("cold", 0);
    static final CellState WARM = new CellState("warm", 1);
    static final CellState HOT = new CellState("hot", 2);

    @Override
    public Cell transition(Cell cell, List<Cell> neighbors) {
        long hot = neighbors.stream().filter(n -> HOT.equals(n.getCurrentStatus())).count();
        long warm = neighbors.stream().filter(n -> WARM.equals(n.getCurrentStatus())).count();

        CellState current = cell.getCurrentStatus();
        CellState next = current;
        if (WARM.equals(current)) {
            if (hot > 0) {
                next = HOT;
            } else if (warm < 1) {
                next = COLD;
            }
        } else if (COLD.equals(current) && (hot > 0 || warm >= 2)) {
            next = WARM;
        }

        return new Cell(next, cell.getCol(), cell.getRow());
    }
}
```

**File:** [`heatdiffusion/Runner.java`](https://github.com/carmelolg/JCAL-examples/blob/master/src/main/java/io/github/carmelolg/jcal/examples/heatdiffusion/Runner.java)

```java
package io.github.carmelolg.jcal.examples.heatdiffusion;

import io.github.carmelolg.jcal.core.CellularAutomata;
import io.github.carmelolg.jcal.core.CellularAutomataConfiguration;
import io.github.carmelolg.jcal.grid.Cell;
import io.github.carmelolg.jcal.grid.CellState;
import io.github.carmelolg.jcal.neighborhood.NeighborhoodType;
import io.github.carmelolg.jcal.examples.config.ApplicationProperties;
import io.github.carmelolg.jcal.examples.drawing.Drawing;
import io.github.carmelolg.jcal.examples.utils.PropertiesLoader;

import java.awt.Color;
import java.nio.file.Path;

public final class Runner {

  private Runner() {}

  public static void main(String[] args) {
    ApplicationProperties properties = PropertiesLoader.load();
    HeatDiffusionProperties heat = properties.getHeatdiffusion();

    CellularAutomataConfiguration config = new CellularAutomataConfiguration.CellularAutomataConfigurationBuilder()
        .setWidth(heat.getWidth())
        .setHeight(heat.getHeight())
        .setTotalIterations(heat.getTotalIterations())
        .setDefaultStatus(HeatDiffusionRule.COLD)
        .setNeighborhoodType(NeighborhoodType.VON_NEUMANN)
        .setInitialState(heat.getSeed().stream()
            .map(s -> new Cell(HeatDiffusionRule.HOT, s.getCol(), s.getRow()))
            .toList())
        .build();

    Path directory = Drawing.draw("heatdiffusion", new CellularAutomata(config), new HeatDiffusionRule(),
        Runner::color, properties.getOutput());

    System.out.println("Drawings written to " + directory.toAbsolutePath());
  }

  private static Color color(CellState state) {
    if (HeatDiffusionRule.HOT.equals(state)) {
      return new Color(0xE5383B);
    }
    if (HeatDiffusionRule.WARM.equals(state)) {
      return new Color(0xFFB703);
    }
    return new Color(0x14213D);
  }
}
```

## Key Concepts

- **Multi-valued states:** Integer values (0=cold, 1=warm, 2=hot) attached to state keys.
- **Von Neumann neighborhood:** 4 orthogonal neighbors (up, down, left, right).
- **State transition logic:** Complex rules based on neighbor counts of different state types.
- **Practical domain modeling:** Applicable to temperature, pressure, concentration, or other
  scalar quantities in cellular automata.

## See Also

- [Game of Life 2D](../game-of-life-2d/) — Two-state automaton
- [3D Game of Life](../game-of-life-3d/) — Three dimensions
- [Custom State Objects](../../reference/custom-state/) — Advanced state patterns
