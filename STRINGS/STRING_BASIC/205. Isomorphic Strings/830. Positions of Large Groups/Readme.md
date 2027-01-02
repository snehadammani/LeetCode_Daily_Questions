# 830. Positions of Large Groups

**Difficulty:** Easy  
**Topic:** String, Two Pointers

## Problem Statement

Given a string `s` containing lowercase English letters, identify consecutive groups of the same character.

A group is considered **large** if it contains 3 or more consecutive characters.

Return the starting and ending indices (inclusive) of every large group in increasing order of their starting indices.

## Example 1

**Input:**
```python
s = "abbxxxxzzy"
```

**Output:**
```python
[[3, 6]]
```

**Explanation:**

The consecutive groups are:
- `a` → index 0 to 0
- `bb` → index 1 to 2
- `xxxx` → index 3 to 6
- `zz` → index 7 to 8
- `y` → index 9 to 9

Only `xxxx` contains at least 3 consecutive characters.

## Approach: Consecutive Counting (Two Pointers)

Instead of using a frequency dictionary, we track consecutive characters using two variables:

1. `start`: Stores the starting index of the current group.
2. `i`: Traverses the string to identify where the current group ends.

### Algorithm

1. Initialize an empty list `result` to store large group intervals.
2. Initialize `start = 0`.
3. Traverse the string starting from index 1.
4. Check whether the current character differs from the previous character or whether we have reached the end of the string.
5. If the group ends:
   - Calculate its length using `i - start`.
   - If the length is greater than or equal to 3, append `[start, i - 1]` to the result.
   - Update `start = i` to begin tracking the next group.
6. Return the result.

## Python Solution

```python
class Solution:
    def largeGroupPositions(self, s: str) -> list[list[int]]:

        result = []
        start = 0

        for i in range(1, len(s) + 1):

            if i == len(s) or s[i] != s[i - 1]:

                length = i - start

                if length >= 3:
                    result.append([start, i - 1])

                start = i

        return result
```

## Complexity Analysis

**Time Complexity: O(n)**

- We traverse the string only once.
- Each character is checked a constant number of times.
- Therefore, the time complexity is O(n), where n is the length of the string.

**Space Complexity: O(k)**

- `result` stores the intervals of large groups.
- If there are k large groups, the auxiliary output space is O(k).
- Apart from the result list, the algorithm uses O(1) extra space.

## Important Concepts Learned

- String traversal
- Consecutive character counting
- Two-pointer technique
- Tracking starting and ending indices
- Conditional statements
- List and `append()` operations

## Key Takeaway

When a problem asks us to identify consecutive repeated characters, a frequency dictionary may not be sufficient because it counts occurrences across the entire string.

Instead, use consecutive counting and track the starting and ending positions of each group.

**Remember:** Consecutive frequency and total frequency are different concepts.

## LeetCode Link

[830. Positions of Large Groups](https://leetcode.com/problems/positions-of-large-groups/)
