# 1464. Maximum Product of Two Elements in an Array

**Difficulty:** Easy
**Topics:** Array, Sorting
**LeetCode Link:** https://leetcode.com/problems/maximum-product-of-two-elements-in-an-array/

## Problem Statement

Given the array of integers `nums`, you will choose two different indices `i` and `j` of that array.

Return the maximum value of:

```
(nums[i] - 1) * (nums[j] - 1)
```

### Constraints

```
2 <= nums.length <= 500
1 <= nums[i] <= 10^3
```

---

## Examples

### Example 1

**Input:**
```
nums = [3, 4, 5, 2]
```

**Output:**
```
12
```

**Explanation:** Choosing indices `i=1` and `j=2` (0-indexed) gives the maximum value:
`(nums[1]-1) * (nums[2]-1) = (4-1) * (5-1) = 3 * 4 = 12`

### Example 2

**Input:**
```
nums = [1, 5, 4, 5]
```

**Output:**
```
16
```

**Explanation:** Choosing indices `i=1` and `j=3` (0-indexed) gives the maximum value:
`(5-1) * (5-1) = 4 * 4 = 16`

### Example 3

**Input:**
```
nums = [3, 7]
```

**Output:**
```
12
```

**Explanation:** Only two elements exist, so they must both be chosen:
`(3-1) * (7-1) = 2 * 6 = 12`

---

## Intuition

The expression `(nums[i]-1) * (nums[j]-1)` increases monotonically as `nums[i]` and `nums[j]` increase (since all values are `≥ 1`, `nums[i]-1 ≥ 0`, so the product is never negative and grows with larger inputs).

That means the maximum product will **always** come from the **two largest values** in the array — there's no need to check every pair. We just need to find the largest and second-largest elements, which can be done in a single linear scan.

---

## Approach

1. Traverse the array once, keeping track of the **largest (`first`)** and **second-largest (`second`)** values seen so far.
2. For each number:
   - If it's greater than `first`, shift `first` into `second`, and update `first` to the new number.
   - Else if it's greater than `second`, update `second`.
3. Return `(first - 1) * (second - 1)`.

This avoids sorting the entire array and solves the problem in a single O(n) pass.

---

## Python Code

### Optimal — Single Pass (O(n))

```python
from typing import List

class Solution:
    def maxProduct(self, nums: List[int]) -> int:
        first = second = 0  # track two largest values

        for num in nums:
            if num > first:
                second = first
                first = num
            elif num > second:
                second = num

        return (first - 1) * (second - 1)
```

### Alternative — Sort-Based (O(n log n))

```python
from typing import List

class Solution:
    def maxProduct(self, nums: List[int]) -> int:
        nums.sort()
        return (nums[-1] - 1) * (nums[-2] - 1)
```

---

## Code Explanation

| Part | Purpose |
|---|---|
| `first = second = 0` | Initializes both trackers to `0`, safe since `nums[i] >= 1` guarantees any real value will be greater. |
| `if num > first:` | If the current number beats the largest seen so far, the old `first` becomes the new `second`, and `first` is updated. |
| `elif num > second:` | If it doesn't beat `first` but beats `second`, only `second` is updated. |
| `return (first - 1) * (second - 1)` | Once the largest two values are found, compute the final product directly. |

### Dry Run (Example 2)

```
nums = [1, 5, 4, 5]
```

| num | first | second |
|---|---|---|
| start | 0 | 0 |
| 1 | 1 | 0 |
| 5 | 5 | 1 |
| 4 | 5 | 4 |
| 5 | 5 | 5 |

Result: `(5-1) * (5-1) = 4 * 4 = 16` ✅

---

## Complexity Analysis

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Single pass (tracking top 2) | `O(n)` | `O(1)` |
| Sort-based | `O(n log n)` | `O(1)` (or `O(log n)` depending on sort implementation) |

The single-pass approach is optimal — it avoids sorting overhead entirely and finds the answer with just one linear scan comparing against the current top two values.

---

## How to Run

```bash
python3 solution.py
```

Example driver code to test:

```python
if __name__ == "__main__":
    sol = Solution()

    print(sol.maxProduct([3, 4, 5, 2]))  # Expected: 12
    print(sol.maxProduct([1, 5, 4, 5]))  # Expected: 16
    print(sol.maxProduct([3, 7]))        # Expected: 12
```

---

## License

This project is open source and available for educational use.
