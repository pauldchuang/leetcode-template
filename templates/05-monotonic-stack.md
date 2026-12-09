# Monotonic Stack

## When to Use

- Finding the **Next Greater Element** or **Next Smaller Element** to the left or right of each element.
- Largest rectangle in a histogram, daily temperatures, and trapping rain water.

## Algorithm (Pseudocode)

```text
FUNCTION NextGreaterElement(nums):
    n <- length(nums)
    ans <- array of size n filled with -1
    stack <- empty Stack               // Stores indices; values remain monotonically decreasing

    FOR i FROM 0 TO n - 1:
        WHILE stack IS NOT EMPTY AND nums[TOP(stack)] < nums[i]:
            prev_idx <- POP(stack)
            ans[prev_idx] <- nums[i]   // nums[i] is the first greater element to the right
        PUSH i ONTO stack

    RETURN ans
```

## Python Solution

```python
def next_greater_element(nums: list[int]) -> list[int]:
    ans = [-1] * len(nums)
    stack = []  # Stores indices; corresponding values are monotonically decreasing

    for i, num in enumerate(nums):
        while stack and nums[stack[-1]] < num:
            prev_idx = stack.pop()
            ans[prev_idx] = num  # For distance instead of value, use i - prev_idx
        stack.append(i)
    return ans
```

## Complexity & Gotchas

- **Time Complexity:** `O(n)` (each index is pushed and popped at most once)
- **Space Complexity:** `O(n)`
- **Gotchas:**
  - Store **indices** rather than values on the stack so you can both compute distances (`i - prev_idx`) and write back to `ans[prev_idx]`.
  - **Monotonicity rule of thumb:** to find the next **greater** element, keep the stack **decreasing** from bottom to top (pop when a larger value arrives); to find the next **smaller** element, keep it **increasing**.
  - For circular arrays, iterate `range(2 * n)` and index with `i % n`.

## Classic Practice Problems

- 739. Daily Temperatures
- 496. Next Greater Element I
- 84. Largest Rectangle in Histogram
