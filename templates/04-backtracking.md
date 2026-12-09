# Backtracking (DFS)

## When to Use

- Exhaustively generating all valid candidates: **Subsets**, **Combinations**, and **Permutations**.
- Constraint satisfaction and grid/board path search (e.g., N-Queens, Word Search).

## Algorithm (Pseudocode)

```text
FUNCTION Backtrack(start, path, choices, res):
    // 1. Record result (every call for subsets; at base case for combinations/permutations)
    APPEND COPY(path) TO res

    // 2. Explore available choices
    FOR i FROM start TO length(choices) - 1:
        IF i > start AND choices[i] == choices[i - 1]:
            CONTINUE                       // Skip duplicates on the same level (requires sorted input)

        APPEND choices[i] TO path          // Make choice
        Backtrack(i + 1, path, choices, res)
        POP LAST FROM path                 // Undo choice (backtrack)
```

## Python Solution

```python
def subsets(nums: list[int]) -> list[list[int]]:
    res = []
    path = []

    def backtrack(start: int) -> None:
        res.append(path[:])  # Always copy path; never append the reference directly

        for i in range(start, len(nums)):
            # If nums has duplicates and you need unique subsets, sort nums first and enable:
            # if i > start and nums[i] == nums[i - 1]: continue
            path.append(nums[i])  # Choose
            backtrack(i + 1)      # Explore (pass i instead of i + 1 if reuse is allowed)
            path.pop()            # Unchoose

    backtrack(0)
    return res


def permute(nums: list[int]) -> list[list[int]]:
    res = []
    path = []
    used = [False] * len(nums)

    def backtrack() -> None:
        if len(path) == len(nums):
            res.append(path[:])
            return

        for i in range(len(nums)):
            if used[i]:
                continue
            used[i] = True
            path.append(nums[i])
            backtrack()
            path.pop()
            used[i] = False

    backtrack()
    return res
```

## Complexity & Gotchas

- **Time Complexity:** `O(n * 2^n)` for subsets/combinations, `O(n * n!)` for permutations
- **Space Complexity:** `O(n)` recursion stack and `path` (excluding output)
- **Gotchas:**
  - Always copy the list (`path[:]` or `path.copy()`) before appending to `res`.
  - **Standard deduplication pattern:** sort `nums` first, then skip with `if i > start and nums[i] == nums[i - 1]: continue` (or for permutations with duplicates: `if i > 0 and nums[i] == nums[i - 1] and not used[i - 1]: continue`).

## Classic Practice Problems

- 78. Subsets
- 39. Combination Sum
- 46. Permutations
