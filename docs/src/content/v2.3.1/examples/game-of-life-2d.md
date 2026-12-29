---
title: "Conway's Game of Life (2D)"
date: 2026-04-30
draft: false
summary: "Classic two-state 2D cellular automaton with Moore neighborhood."
toc: true
---

The classic two-state 2D cellular automaton. Demonstrates the four core steps:
1. Define cell states
2. Create an initial configuration
3. Build the grid
4. Implement the transition rule

{{< callout type="info" >}}
The example runs a **blinker** pattern (three horizontally-aligned cells) for 2 iterations.
After one generation, the blinker rotates 90°; after two, it returns to its starting state.
{{< /callout >}}

## Running the Example

The example lives in [JCAL-examples](https://github.com/carmelolg/JCAL-examples), which depends on JCAL from Maven Central:

```bash
git clone https://github.com/carmelolg/JCAL-examples.git
cd JCAL-examples
mvn compile exec:java -Dexec.mainClass=io.github.carmelolg.jcal.examples.quickstart.Runner
```

---

## Full Code

**File:** [`quickstart/Runner.java`](https://github.com/carmelolg/JCAL-examples/blob/master/src/main/java/io/github/carmelolg/jcal/examples/quickstart/Runner.java)

```java
package io.github.carmelolg.jcal.examples.quickstart;

import java.util.List;

import io.github.carmelolg.jcal.core.CellularAutomata;
import io.github.carmelolg.jcal.core.CellularAutomataConfiguration;
import io.github.carmelolg.jcal.core.CellularAutomataConfiguration.CellularAutomataConfigurationBuilder;
import io.github.carmelolg.jcal.core.CellularAutomataRule;
import io.github.carmelolg.jcal.grid.Cell;
import io.github.carmelolg.jcal.grid.CellState;
import io.github.carmelolg.jcal.grid.GridSnapshot;
import io.github.carmelolg.jcal.neighborhood.NeighborhoodType;

/**
 * Minimal Game of Life in one file, printed to the console.
 *
 * <p>The four steps needed to run any automaton:
 * <ol>
 *   <li>Define the cell states ({@link CellState}).</li>
 *   <li>Build the configuration ({@link CellularAutomataConfiguration}).</li>
 *   <li>Write the transition rule by extending {@link CellularAutomataRule}.</li>
 *   <li>Register a listener and call {@link CellularAutomataRule#run(CellularAutomata)}.</li>
 * </ol>
 *
 * <p>The initial pattern is a <em>blinker</em>: three cells in a row that alternate between
 * horizontal and vertical, so after 2 generations it is back where it started.
 */
public final class Runner {

    // Step 1: the cell states. A state has a key (identity) and a value (here, what is printed).
    static final CellState DEAD = new CellState("dead", "0");
    static final CellState ALIVE = new CellState("alive", "1");

    private Runner() {}

    public static void main(String[] args) {
        // Step 2: the configuration. Cells not listed in the initial state get the default status.
        CellularAutomataConfiguration config = new CellularAutomataConfigurationBuilder()
                .setWidth(10)
                .setHeight(10)
                .setTotalIterations(2)
                .setDefaultStatus(DEAD)
                .setInitialState(List.of(
                        new Cell(ALIVE, 5, 4),
                        new Cell(ALIVE, 5, 5),
                        new Cell(ALIVE, 5, 6)))
                .setNeighborhoodType(NeighborhoodType.MOORE)
                .build();

        // Step 3: the rule (see GameOfLifeRule below).
        CellularAutomata automata = new CellularAutomata(config);
        CellularAutomataRule rule = new GameOfLifeRule();

        // Step 4: the listener receives an immutable snapshot after each generation.
        rule.addGenerationListener((generation, snapshot) ->
                System.out.printf("Generation %d:%n%s%n", generation, print(snapshot)));
        rule.run(automata);
    }

    static String print(GridSnapshot snapshot) {
        int cols = snapshot.getDimensions().getSize(0);
        int rows = snapshot.getDimensions().getSize(1);
        StringBuilder text = new StringBuilder();
        for (int row = 0; row < rows; row++) {
            for (int col = 0; col < cols; col++) {
                text.append(snapshot.getState(col, row).getValue()).append(' ');
            }
            text.append('\n');
        }
        return text.toString();
    }

    /**
     * Conway's rule (B3/S23): a dead cell with exactly 3 alive neighbours is born, an alive
     * cell with 2 or 3 alive neighbours survives, every other cell dies or stays dead.
     */
    static class GameOfLifeRule extends CellularAutomataRule {

        @Override
        public Cell transition(Cell cell, List<Cell> neighbors) {
            long alive = neighbors.stream().filter(n -> ALIVE.equals(n.getCurrentStatus())).count();
            boolean isAlive = ALIVE.equals(cell.getCurrentStatus());
            boolean nextAlive = alive == 3 || (isAlive && alive == 2);
            return new Cell(nextAlive ? ALIVE : DEAD, cell.getCol(), cell.getRow());
        }
    }
}
```

## Key Concepts

- **States:** Two boolean states (dead/alive) with string keys and display values.
- **Neighborhoods:** Uses Moore neighborhood (8 adjacent cells).
- **Configuration:** Finite grid (10×10), 2 iterations, default state (dead).
- **Rule:** Classic Conway rules encoded in `transition`.

## See Also

- [Heat Diffusion](../heat-diffusion/) — Multi-valued states
- [3D Game of Life](../game-of-life-3d/) — Three dimensions
- [Implementing a Rule](../../reference/implementing-a-rule/) — Detailed executor documentation
