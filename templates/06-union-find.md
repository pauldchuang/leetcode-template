# Union-Find (Disjoint Set Union)

## When to Use

- Dynamic connectivity queries and merging disjoint sets.
- Counting **connected components**.
- Detecting **cycles** in an undirected graph, or implementing Kruskal's Minimum Spanning Tree algorithm.

## Algorithm (Pseudocode)

```text
CLASS UnionFind(n):
    parent <- [0, 1, ..., n - 1]
    rank <- array of size n filled with 0
    count <- n

    FUNCTION Find(x):
        IF parent[x] != x:
            parent[x] <- Find(parent[x])    // Path compression
        RETURN parent[x]

    FUNCTION Union(x, y):
        rx <- Find(x)
        ry <- Find(y)
        IF rx == ry:
            RETURN FALSE                    // Already connected (cycle in undirected graph)

        IF rank[rx] < rank[ry]:             // Union by rank
            SWAP(rx, ry)
        parent[ry] <- rx
        IF rank[rx] == rank[ry]:
            rank[rx] <- rank[rx] + 1

        count <- count - 1
        RETURN TRUE
```

## Python Solution

```python
class UnionFind:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.count = n  # Number of connected components

    def find(self, x: int) -> int:
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # Path compression
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False  # Already connected (indicates a cycle)
        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        if self.rank[rx] == self.rank[ry]:
            self.rank[rx] += 1
        self.count -= 1
        return True
```

## Complexity & Gotchas

- **Time Complexity:** Nearly `O(1)` amortized per `find` and `union` (`O(α(n))`, inverse Ackermann function)
- **Space Complexity:** `O(n)`
- **Gotchas:**
  - Always check connectivity with `uf.find(x) == uf.find(y)`, **never** `uf.parent[x] == uf.parent[y]` (path compression may not have run on `x` or `y` yet).
  - If nodes are 1-indexed (`1..n`), either initialize `UnionFind(n + 1)` (accounting for the unused `0` node in `count`) or shift inputs by `-1`.

## Classic Practice Problems

- 547. Number of Provinces
- 684. Redundant Connection
- 200. Number of Islands (can also be solved with Union-Find)
