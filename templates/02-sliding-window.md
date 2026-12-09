# Sliding Window (Variable-Size Window)

## When to Use

- Finding the longest, shortest, or count of **contiguous subarrays** or **substrings** that satisfy a constraint.
- The condition must be monotonic (expanding the right boundary moves the window toward/past the limit; shrinking the left boundary restores validity).

## Algorithm (Pseudocode)

```text
FUNCTION SlidingWindow(nums, limit):
    left <- 0
    window_state <- 0                  // Running sum, frequency map, etc.
    ans <- 0

    FOR right FROM 0 TO length(nums) - 1:
        // 1. Expand window by adding nums[right]
        ADD nums[right] TO window_state

        // 2. Shrink left boundary while window is invalid
        WHILE window_state IS INVALID (e.g. > limit):
            REMOVE nums[left] FROM window_state
            left <- left + 1

        // 3. Update answer once valid (for shortest window, update inside WHILE)
        ans <- MAX(ans, right - left + 1)

    RETURN ans
```

## Python Solution

```python
from collections import defaultdict


def longest_subarray(nums: list[int], k: int) -> int:
    left = 0
    window_sum = 0
    ans = 0

    for right, val in enumerate(nums):
        window_sum += val  # 1. Expand right

        while window_sum > k:  # 2. Shrink left while invalid
            window_sum -= nums[left]
            left += 1

        ans = max(ans, right - left + 1)  # 3. Update longest length
    return ans


def longest_substring_without_repeating(s: str) -> int:
    left = 0
    freq = defaultdict(int)
    ans = 0

    for right, ch in enumerate(s):
        freq[ch] += 1

        while freq[ch] > 1:
            freq[s[left]] -= 1
            left += 1

        ans = max(ans, right - left + 1)
    return ans
```

## Complexity & Gotchas

- **Time Complexity:** `O(n)` (`left` and `right` each move at most `n` times)
- **Space Complexity:** `O(1)` or `O(k)` (size of the frequency map)
- **Gotchas:**
  - For **longest** subarray/substring: update `ans` outside the `while` loop after the window is valid.
  - For **shortest** subarray/substring: keep shrinking inside `while` while the window is still valid, and update `ans = min(ans, right - left + 1)` inside the `while` loop.

## Classic Practice Problems

- 3. Longest Substring Without Repeating Characters
- 209. Minimum Size Subarray Sum
- 76. Minimum Window Substring
