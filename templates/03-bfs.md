# BFS (Breadth-First Search / Shortest Path)

## When to Use

- Shortest path or minimum number of steps in an **unweighted graph** or **grid**.
- Level-order traversal of trees and multi-source spreading problems (e.g., Rotting Oranges).

## Algorithm (Pseudocode)

```text
FUNCTION BFS(grid, start_r, start_c, target_r, target_c):
    queue <- empty Queue
    visited <- empty Set

    ENQUEUE (start_r, start_c, 0) INTO queue
    ADD (start_r, start_c) TO visited     // Mark visited immediately on enqueue

    WHILE queue IS NOT EMPTY:
        (r, c, steps) <- DEQUEUE(queue)
        IF (r, c) == (target_r, target_c):
            RETURN steps

        FOR EACH (dr, dc) IN [(1,0), (-1,0), (0,1), (0,-1)]:
            nr <- r + dr
            nc <- c + dc
            IF (nr, nc) IS IN BOUNDS AND NOT IN visited AND grid[nr][nc] IS WALKABLE:
                ADD (nr, nc) TO visited
                ENQUEUE (nr, nc, steps + 1) INTO queue

    RETURN -1
```

## Python Solution

```python
from collections import deque


def bfs_grid(grid: list[list[int]], start_r: int, start_c: int) -> int:
    rows, cols = len(grid), len(grid[0])
    if grid[start_r][start_c] == 1:
        return -1

    queue = deque([(start_r, start_c, 0)])  # (row, col, steps)
    visited = {(start_r, start_c)}

    while queue:
        r, c, steps = queue.popleft()
        if (r, c) == (rows - 1, cols - 1):
            return steps

        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if (
                0 <= nr < rows
                and 0 <= nc < cols
                and (nr, nc) not in visited
                and grid[nr][nc] == 0
            ):
                visited.add((nr, nc))  # Key: mark visited upon enqueue
                queue.append((nr, nc, steps + 1))
    return -1
```

## Complexity & Gotchas

- **Time Complexity:** `O(R * C)` for grids, or `O(V + E)` for graphs
- **Space Complexity:** `O(R * C)` or `O(V)`
- **Gotchas:**
  - **Always mark nodes as `visited` when enqueuing**, never when dequeuing. Otherwise, multiple nodes on the same level will push the same neighbor into the queue repeatedly, causing TLE or MLE.
  - When you need level-by-level processing, loop `for _ in range(len(queue)):` to process one full level at a time.

## Classic Practice Problems

- 102. Binary Tree Level Order Traversal
- 200. Number of Islands
- 994. Rotting Oranges
