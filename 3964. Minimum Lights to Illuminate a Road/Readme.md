# 3964. Minimum Lights to Illuminate a Road

## Problem Statement

You are given an integer array `lights` of length `n`, representing positions from `0` to `n - 1` on a road.

For each position `i`:

- If `lights[i] = v`, where `v > 0`, a working bulb exists at position `i`.
- This bulb illuminates positions from `max(0, i - v)` to `min(n - 1, i + v)`.
- If `lights[i] = 0`, there is no working bulb at that position.

You can install additional bulbs at any position.

Each additional bulb illuminates:
- One position to its left.
- Its own position.
- One position to its right.

**Goal:** Return the minimum number of additional bulbs required to make every position on the road visible.

## Example 1

**Input:**
```python
lights = [0, 0, 0, 0]
```

**Output:**
```text
2
```

**Explanation:**

1. Install an additional bulb at position 1. It illuminates positions `[0, 1, 2]`.
2. Install another bulb at position 3. It illuminates positions `[2, 3]`.

Now all positions are visible.

Minimum additional bulbs required = **2**.

## Example 2

**Input:**
```python
lights = [0, 0, 0, 2, 0]
```

**Output:**
```text
1
```

**Explanation:**

The existing bulb at position 3 has a range of 2.

It illuminates positions `[1, 2, 3, 4]`.

Only position 0 remains dark.

Install an additional bulb at position 1 to illuminate positions `[0, 1, 2]`.

Minimum additional bulbs required = **1**.

## Approach: Greedy Algorithm + Difference Array

### Step 1: Calculate Existing Bulb Coverage

Traverse the array and identify all existing working bulbs.

For every working bulb:

```python
left = max(0, i - lights[i])
right = min(n - 1, i + lights[i])
```

These values represent the illuminated interval.

Use a Difference Array to efficiently record the coverage of existing bulbs.

### Step 2: Identify Visible Positions

Calculate the prefix sum of the difference array.

If the coverage count at a position is greater than zero, that position is already illuminated.

Otherwise, it needs additional illumination.

### Step 3: Install Additional Bulbs Using Greedy

Traverse the road from left to right.

- Find the first position that is not visible.
- Install a new bulb at the next position (`i + 1`), if possible.
- The new bulb illuminates its left, current and right positions.
- Mark these positions as visible.
- Increase the additional bulb count.

Repeat until every position is visible.

### Python Code

```python
class Solution:
    def minLights(self, lights):
        n = len(lights)

        diff = [0] * (n + 1)

        # Mark existing bulb coverage
        for i in range(n):
            if lights[i] > 0:
                left = max(0, i - lights[i])
                right = min(n - 1, i + lights[i])

                diff[left] += 1
                diff[right + 1] -= 1

        # Find already visible positions
        covered = [False] * n
        count = 0

        for i in range(n):
            count += diff[i]
            covered[i] = count > 0

        # Greedy placement of additional bulbs
        ans = 0

        for i in range(n):
            if not covered[i]:
                ans += 1

                pos = min(i + 1, n - 1)

                left = max(0, pos - 1)
                right = min(n - 1, pos + 1)

                for j in range(left, right + 1):
                    covered[j] = True

        return ans
```

**Note:** Use the exact method name required by your coding platform.

## Complexity Analysis

Let `n` be the length of the input array.

- **Time Complexity:** O(n)
  - Finding existing bulb coverage takes O(n).
  - Calculating prefix sums takes O(n).
  - Greedy placement takes O(n), as each new bulb marks at most three positions.

- **Space Complexity:** O(n)
  - Difference array and coverage array require O(n) space.

## Important Concepts Learned

- Array Traversal
- Greedy Algorithm
- Difference Array
- Prefix Sum
- Interval Coverage
- Range Calculation
- Array Manipulation
- Time and Space Complexity

## Key Takeaways

1. Existing bulbs can illuminate multiple positions depending on their range.
2. Difference Arrays help efficiently calculate overlapping illumination ranges.
3. Greedy placement helps minimize the number of additional bulbs.
4. Always try to maximize the coverage of each additional bulb.

## Problem Link

[LeetCode 3964 – Minimum Lights to Illuminate a Road](https://leetcode.com/problems/minimum-lights-to-illuminate-a-road/)

## Conclusion

This problem demonstrates how the Greedy Algorithm and Difference Array technique can be combined to solve a road illumination problem efficiently.

It is a useful problem for understanding interval coverage and greedy optimization.
