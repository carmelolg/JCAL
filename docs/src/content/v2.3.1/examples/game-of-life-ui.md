---
title: "Conway's Game of Life (UI)"
date: 2026-05-22
draft: false
summary: "Real-time Swing visualisation of a 2D Game of Life with glider and blinker."
toc: true
---

Demonstrates the **JCAL Swing UI layer**: a 40×40 Game of Life grid rendered in real
time using `CellularAutomataUIRunner`. The initial pattern includes a classic **glider**
that moves diagonally and a **blinker** oscillator at the centre.

{{< callout type="info" >}}
The window updates after every generation. Each cell is rendered as a 14-pixel square:
**green** for alive cells, **black** for dead cells.
{{< /callout >}}

## Running the Example

The example lives in [JCAL-examples](https://github.com/carmelolg/JCAL-examples), which depends on JCAL from Maven Central:

```bash
git clone https://github.com/carmelolg/JCAL-examples.git
cd JCAL-examples
mvn compile exec:java -Dexec.mainClass=io.github.carmelolg.jcal.examples.ui.SimpleUiRunner
```

---

## Full Code

**File:** [`ui/SimpleUiRunner.java`](https://github.com/carmelolg/JCAL-examples/blob/master/src/main/java/io/github/carmelolg/jcal/examples/ui/SimpleUiRunner.java)

```java
package io.github.carmelolg.jcal.examples.ui;

import java.awt.Color;
import java.util.List;

import io.github.carmelolg.jcal.core.CellularAutomata;
import io.github.carmelolg.jcal.core.CellularAutomataConfiguration;
import io.github.carmelolg.jcal.examples.gameoflife.GameOfLifeConfiguration;
import io.github.carmelolg.jcal.examples.gameoflife.GameOfLifeRule;
import io.github.carmelolg.jcal.grid.Cell;
import io.github.carmelolg.jcal.neighborhood.NeighborhoodType;
import io.github.carmelolg.jcal.ui.CellularAutomataUIRunner;

/**
 * Game of Life in a live Swing window, using {@link CellularAutomataUIRunner}: one builder
 * call opens the window and runs the automaton on a background thread.
 *
 * <p>A <em>glider</em> moves diagonally from the top-left corner and a <em>blinker</em>
 * oscillates at the centre of a 40x40 grid. The run never ends: close the window to stop.
 *
 * @see AdvancedUiRunner for a window with your own controls
 */
public final class SimpleUiRunner {

    private SimpleUiRunner() {}

    public static void main(String[] args) {
        List<Cell> initialState = List.of(
                // glider
                new Cell(GameOfLifeConfiguration.ALIVE, 2, 1),
                new Cell(GameOfLifeConfiguration.ALIVE, 3, 2),
                new Cell(GameOfLifeConfiguration.ALIVE, 1, 3),
                new Cell(GameOfLifeConfiguration.ALIVE, 2, 3),
                new Cell(GameOfLifeConfiguration.ALIVE, 3, 3),
                // blinker
                new Cell(GameOfLifeConfiguration.ALIVE, 18, 20),
                new Cell(GameOfLifeConfiguration.ALIVE, 19, 20),
                new Cell(GameOfLifeConfiguration.ALIVE, 20, 20));

        CellularAutomataConfiguration config = new CellularAutomataConfiguration.CellularAutomataConfigurationBuilder()
                .setWidth(40)
                .setHeight(40)
                .setInfinite(true)
                .setDefaultStatus(GameOfLifeConfiguration.DEAD)
                .setInitialState(initialState)
                .setNeighborhoodType(NeighborhoodType.MOORE)
                .build();

        // start() returns at once; the open window keeps the program running.
        CellularAutomataUIRunner.create(new CellularAutomata(config), new GameOfLifeRule())
                .title("Game of Life - JCAL")
                .cellSize(14)
                .delay(80)
                .renderer(state -> GameOfLifeConfiguration.ALIVE.equals(state) ? Color.GREEN : Color.BLACK)
                .start();
    }
}
```

---

## Key Concepts

- **`CellularAutomataUIRunner`** — fluent façade that wires together the display,
  listener, and execution thread in a single call chain.
- **`CellRenderer`** — lambda mapping a `CellState` to a `java.awt.Color`.
- **Infinite mode** — `setInfinite(true)` runs until the thread is interrupted or the
  process exits.
- **Daemon thread** — `start()` returns at once and runs the evolution on a background
  daemon thread; the open window keeps the program running until you close it.

---

## See Also

- [Game of Life 2D](../game-of-life-2d/) — Console-only version of the same rule
- [UI Visualisation](../../reference/ui-visualization/) — Full reference for the UI layer
- [Generation Listeners](../../reference/generation-listener/) — Lower-level listener API
