# Binary Search (Lower Bound: Half-Open Interval)

## When to Use

- Searching in a **sorted** array, or finding the **first index** that satisfies a condition.
- **Binary Search on Answer**: When the feasibility of an answer is monotonic (e.g., larger capacity/speed always works), and you need the minimum or maximum feasible value.

## Algorithm (Pseudocode)

```text
FUNCTION BinarySearchLowerBound(nums, target):
    left <- 0
    right <- length(nums)              // Half-open interval [left, right)

    WHILE left < right:
        mid <- left + (right - left) / 2
        IF nums[mid] >= target:        // Condition met; answer is at mid or to its left
            right <- mid               // Keep mid, shrink right boundary
        ELSE:
            left <- mid + 1            // mid is invalid, exclude it

    RETURN left                        // At termination left == right: first index >= target
```

## Python Solution

```python
def binary_search(nums: list[int], target: int) -> int:
    left, right = 0, len(nums)  # Half-open interval [left, right)
    while left < right:
        mid = left + (right - left) // 2
        if nums[mid] >= target:
            right = mid
        else:
            left = mid + 1
    return left  # Returns len(nums) if all elements are < target
```

## Complexity & Gotchas

- **Time Complexity:** `O(log n)`
- **Space Complexity:** `O(1)`
- **Gotchas:**
  - Sticking to `[left, right)` removes the guesswork around `left <= right` vs `left < right` and `right = mid - 1`.
  - To find the last index `< target`, use `binary_search(nums, target) - 1`.
  - For Binary Search on Answer, replace `nums[mid] >= target` with `is_feasible(mid)`.

## Classic Practice Problems

- 704. Binary Search
- 34. Find First and Last Position of Element in Sorted Array
- 875. Koko Eating Bananas
