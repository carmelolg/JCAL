---
title: "Getting Started"
date: 2026-04-30
draft: false
summary: "Install JCAL and run your first cellular automaton in minutes."
weight: 20
toc: true
---

## Prerequisites

- **Java 16 or later** (JCAL is compiled with `--release 16`)
- **Maven 3.x** (or any build tool that supports Maven repositories)

---

## Installation

### Maven

JCAL is on **Maven Central**: no extra repository or credentials needed.

```xml
<dependency>
  <groupId>io.github.carmelolg</groupId>
  <artifactId>jcal</artifactId>
  <version>2.3.0</version>
</dependency>
```

### Gradle

```groovy
implementation 'io.github.carmelolg:jcal:2.3.0'
```

### Logging

JCAL logs through `slf4j-api` only. Add the SLF4J binding you prefer, for example:

```xml
<dependency>
  <groupId>org.slf4j</groupId>
  <artifactId>slf4j-simple</artifactId>
  <version>2.0.13</version>
</dependency>
```

Without a binding JCAL still works, but its log messages are dropped.

---

## Quick Start: Conway's Game of Life

The following example implements **Conway's Game of Life** — the most famous two-state
2D cellular automaton. It demonstrates all four steps of the JCAL workflow:

1. Define the possible **states**.
2. Specify the **initial condition**.
3. **Configure** the grid.
4. **Implement** the transition rule.

### Step 1 — Define States

```java
CellState dead  = new CellState("dead",  "0");
CellState alive = new CellState("alive", "1");
```

`CellState` holds a `key` (String) and a `value` (any Object). Two statuses are
equal when both fields are equal.

### Step 2 — Specify the Initial Condition

```java
// A "blinker" — three vertically-aligned live cells
List<Cell> seed = Arrays.asList(
    new Cell(alive, 5, 4),
    new Cell(alive, 5, 5),
    new Cell(alive, 5, 6)
);
```

Every cell not listed here starts in the default (dead) state.

### Step 3 — Configure the Grid

```java
CellularAutomataConfiguration config = new CellularAutomataConfigurationBuilder()
    .setWidth(10)
    .setHeight(10)
    .setTotalIterations(2)
    .setDefaultStatus(dead)
    .setNeighborhoodType(NeighborhoodType.MOORE)
    .setInitialState(seed)
    .build();
```

See [Configuration Reference](../../reference/configuration/) for all available options.

### Step 4 — Implement the Transition Rule

Extend `CellularAutomataRule` and implement `transition`. JCAL calls this method
**once per cell per generation**; return a new `Cell` with the cell's next state.

```java
public class GameOfLifeRule extends CellularAutomataRule {

    @Override
    public Cell transition(Cell cell, List<Cell> neighbors) {
        CellState dead  = new CellState("dead",  "0");
        CellState alive = new CellState("alive", "1");

        long aliveCount = neighbors.stream()
            .filter(n -> n.getCurrentStatus().equals(alive))
            .count();

        boolean isAlive = cell.getCurrentStatus().equals(alive);
        Cell next = new Cell(dead, cell.getCol(), cell.getRow());

        if (!isAlive && aliveCount == 3) {
            next.setCurrentStatus(alive);           // birth
        } else if (isAlive && (aliveCount == 2 || aliveCount == 3)) {
            next.setCurrentStatus(alive);           // survival
        }
        // otherwise the cell stays/becomes dead

        return next;
    }
}
```

### Step 5 — Run

```java
CellularAutomata ca = new CellularAutomata(config);
GameOfLifeRule rule = new GameOfLifeRule();
ca = rule.run(ca);
System.out.println(ca);
```

`CellularAutomata.toString()` renders the grid using each status's `toString()` value.
The blinker will have rotated 90° after one generation (2 iterations = back to start).

---

## Next Steps

- [Implementing a Rule](../../reference/implementing-a-rule/) — deeper dive into the rule pattern.
- [Configuration Reference](../../reference/configuration/) — all available builder options.
- [Custom State Objects](../../reference/custom-state/) — model richer state with custom Java classes.
- [3D and 4D Support](../../reference/3d-4d-support/) — run simulations in higher dimensions.
- [Generation Listeners](../../reference/generation-listener/) — react to every generation with callbacks.
- [UI Visualisation](../../reference/ui-visualization/) — render your automaton in real time with Swing.
- [GIF Export](../../reference/gif-export/) — save the evolution as an animated GIF.
