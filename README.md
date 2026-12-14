# Water Jug Problem

A Python solution to the classic **Water Jug Problem** using **Breadth-First Search (BFS)** to find the shortest sequence of operations to measure a target volume.

## Problem Statement

Given two jugs with capacities `A` and `B` (initially empty) and a desired target volume `T`, determine the steps needed so that either jug contains `T` liters of water.

### Allowed Operations
- Fill Jug A completely
- Fill Jug B completely
- Empty Jug A
- Empty Jug B
- Pour water from Jug A into Jug B until A is empty or B is full
- Pour water from Jug B into Jug A until B is empty or A is full

## Approach

- **Breadth-First Search (BFS):** Explores states `(jug_a, jug_b)` level by level to guarantee the shortest path to a state where `jug_a == target` or `jug_b == target`.
- **Visited Set:** Tracks seen `(jug_a, jug_b)` pairs to avoid revisiting states and infinite loops.
- **Feasibility Check:** Ensures the target is non-negative, does not exceed `max(A, B)`, and is divisible by `gcd(A, B)`.

## How to Run

Open a terminal in the project folder and run:

```bash
python water_jug.py
