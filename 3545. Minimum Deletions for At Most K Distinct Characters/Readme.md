# 3545. Minimum Deletions for At Most K Distinct Characters

**Difficulty:** Easy | **Topics:** Hash Table, Counting, Sorting, Greedy

[Problem link](https://leetcode.com/problems/minimum-deletions-for-at-most-k-distinct-characters/)

## Problem

Given a lowercase string `s` and an integer `k`, delete as few characters as possible so that at most `k` distinct letters remain. Return the number of deletions.

## Examples

| Input | Output | Reason |
|---|---|---|
| `s = "abc", k = 2` | `1` | Remove any one letter |
| `s = "aabb", k = 2` | `0` | Already 2 distinct letters |
| `s = "yyyzz", k = 1` | `2` | Remove both `z` |

## Constraints

- `1 <= s.length <= 16`
- `1 <= k <= 16`
- `s` has only lowercase English letters

## Approach (Greedy)

A letter disappears only when **all** its copies are deleted, so remove the letters that appear the fewest times.

1. Count each letter.
2. Sort the counts in ascending order.
3. Find how many letter types must go: `max(0, distinct - k)`.
4. Add up that many of the smallest counts.

## Solution

```python
from collections import Counter

class Solution:
    def minDeletion(self, s: str, k: int) -> int:
        freq = sorted(Counter(s).values())
        remove = max(0, len(freq) - k)
        return sum(freq[:remove])
```

## Dry Run: `s = "aaabbc"`, `k = 1`

Sorted counts: `[1, 2, 3]` (c, b, a). Letter types to remove: `3 - 1 = 2`.

| Step | Removed | Total deletions | String left |
|---|---|---|---|
| Start | - | 0 | `aaabbc` |
| 1 | `c` | 1 | `aaabb` |
| 2 | `b` | 3 | `aaa` |

**Answer:** `3`

## Complexity

- **Time:** `O(n + d log d)`, where `n` is the string length and `d` is the number of distinct letters (at most 26)
- **Space:** `O(d)`
