---
title: "Conway's Game of Life (3D)"
date: 2026-04-30
draft: false
summary: "Three-dimensional cellular automaton with Carter Bays' S5,6/B5 rules."
toc: true
---

Extends cellular automata to **three dimensions**. Uses Carter Bays' S5,6/B5 rule set,
where cells survive with 5–6 alive neighbors and are born with exactly 5.

{{< callout type="info" >}}
The example creates a **6-cell diagonal still life** in a 7×7×7 grid that remains stable
across 5 iterations. Every cell has exactly 5 alive Moore neighbors within the group.
{{< /callout >}}

## Running the Example

The example lives in [JCAL-examples](https://github.com/carmelolg/JCAL-examples), which depends on JCAL from Maven Central:

```bash
git clone https://github.com/carmelolg/JCAL-examples.git
cd JCAL-examples
mvn compile exec:java -Dexec.mainClass=io.github.carmelolg.jcal.examples.gameoflife3d.StillLifeRunner
```

---

## Full Code

**File:** [`gameoflife3d/CarterLifeRule.java`](https://github.com/carmelolg/JCAL-examples/blob/master/src/main/java/io/github/carmelolg/jcal/examples/gameoflife3d/CarterLifeRule.java)

```java
package io.github.carmelolg.jcal.examples.gameoflife3d;

import java.util.List;

import io.github.carmelolg.jcal.core.CellularAutomataRule;
import io.github.carmelolg.jcal.grid.Cell;
import io.github.carmelolg.jcal.grid.CellState;

/**
 * Carter Bays' 3D Life (S5,6/B5): an alive cell survives with 5 or 6 alive neighbours,
 * a dead cell is born with exactly 5.
 *
 * <p>{@link #STILL_LIFE} is a 6-cell pattern that never changes under this rule: each of its
 * cells has exactly 5 alive neighbours, and no dead cell around it has exactly 5. A compact
 * 2x2x2 block is not a still life: each of its cells has 7 alive neighbours, so it dies.
 */
public class CarterLifeRule extends CellularAutomataRule {

    public static final CellState DEAD = new CellState("dead", "0");
    public static final CellState ALIVE = new CellState("alive", "1");

    /** Coordinates {x, y, z} of the still life. */
    public static final List<int[]> STILL_LIFE = List.of(
            new int[]{3, 3, 3}, new int[]{3, 4, 3}, new int[]{4, 3, 3},
            new int[]{4, 4, 3}, new int[]{3, 3, 4}, new int[]{4, 4, 4});

    /** The still life as alive cells. */
    public static List<Cell> stillLife() {
        return STILL_LIFE.stream().map(c -> new Cell(ALIVE, c[0], c[1], c[2])).toList();
    }

    @Override
    public Cell transition(Cell cell, List<Cell> neighbors) {
        long alive = neighbors.stream().filter(n -> ALIVE.equals(n.getCurrentStatus())).count();
        boolean isAlive = ALIVE.equals(cell.getCurrentStatus());
        boolean nextAlive = isAlive ? alive == 5 || alive == 6 : alive == 5;
        return new Cell(nextAlive ? ALIVE : DEAD, cell.getCoordinates());
    }
}
```

**File:** [`gameoflife3d/StillLifeRunner.java`](https://github.com/carmelolg/JCAL-examples/blob/master/src/main/java/io/github/carmelolg/jcal/examples/gameoflife3d/StillLifeRunner.java)

```java
package io.github.carmelolg.jcal.examples.gameoflife3d;

import io.github.carmelolg.jcal.core.CellularAutomata;
import io.github.carmelolg.jcal.core.CellularAutomataConfiguration;
import io.github.carmelolg.jcal.neighborhood.NeighborhoodType;

/**
 * 3D grid on the console: a 7x7x7 cube seeded with the {@link CarterLifeRule#STILL_LIFE},
 * printing the alive cells after each generation. They never change.
 *
 * <p>A 3D grid needs only {@code setDimensions(x, y, z)}; Moore then resolves to the
 * 26-cell 3D neighbourhood.
 */
public final class StillLifeRunner {

    private StillLifeRunner() {}

    public static void main(String[] args) {
        CellularAutomataConfiguration config = new CellularAutomataConfiguration.CellularAutomataConfigurationBuilder()
                .setDimensions(7, 7, 7)
                .setTotalIterations(5)
                .setDefaultStatus(CarterLifeRule.DEAD)
                .setNeighborhoodType(NeighborhoodType.MOORE)
                .setInitialState(CarterLifeRule.stillLife())
                .build();

        CarterLifeRule rule = new CarterLifeRule();
        rule.addGenerationListener((generation, snapshot) -> {
            int[] sizes = snapshot.getDimensions().sizes();
            StringBuilder alive = new StringBuilder();
            for (int x = 0; x < sizes[0]; x++) {
                for (int y = 0; y < sizes[1]; y++) {
                    for (int z = 0; z < sizes[2]; z++) {
                        if (CarterLifeRule.ALIVE.equals(snapshot.getState(new int[]{x, y, z}))) {
                            alive.append(String.format(" (%d,%d,%d)", x, y, z));
                        }
                    }
                }
            }
            System.out.printf("Generation %d:%s%n", generation, alive);
        });
        rule.run(new CellularAutomata(config));
    }
}
```

## Key Concepts

- **Multi-dimensional grids:** Use `setDimensions(x, y, z)` for 3D, or `setDimensions(x, y, z, w)` for 4D.
- **CellGrid access:** Use `ca.getGrid()` to access the underlying grid and iterate all coordinates.
- **3D coordinates:** Cells store their position as an array (e.g., `[3, 3, 3]`).
- **Higher-dimensional rules:** Same executor pattern as 2D; neighborhoods extend to adjacent cells
  in all dimensions.

## See Also

- [Game of Life 2D](../game-of-life-2d/) — Two-dimensional version
- [Heat Diffusion](../heat-diffusion/) — Multi-valued states
- [3D and 4D Support](../../reference/3d-4d-support/) — In-depth guide to multi-dimensional automata
