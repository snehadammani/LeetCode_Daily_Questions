# 2060. Check if an Original String Exists Given Two Encoded Strings

**Difficulty:** Hard | **Topics:** String, Dynamic Programming, Memoization

[Problem link](https://leetcode.com/problems/check-if-an-original-string-exists-given-two-encoded-strings/)

## Problem

A string is encoded by splitting it into substrings and replacing some of them with their lengths. Given two encoded strings `s1` and `s2`, return `true` if some original string could produce both.

**Constraints:** length of each is 1 to 40, only lowercase letters and digits `1-9`, at most 3 consecutive digits.

## Approach

We never build the original string. We use two pointers and one value:

`diff` = characters covered by `s1` − characters covered by `s2`

A number stands for that many unknown characters, which can match anything.

| State | Action |
|---|---|
| Digit in `s1` | Try each prefix of the digit block, `diff += num` |
| Digit in `s2` | Try each prefix of the digit block, `diff -= num` |
| `diff > 0` | A letter in `s2` fills one unknown: `diff -= 1` |
| `diff < 0` | A letter in `s1` fills one unknown: `diff += 1` |
| `diff == 0` | Both letters must be equal |
| Both strings finished | Answer is `diff == 0` |

Trying every prefix matters because `"123"` can mean 123, 1+23, 12+3 or 1+2+3.

## Solution

```python
from functools import lru_cache

class Solution:
    def possiblyEquals(self, s1: str, s2: str) -> bool:
        n, m = len(s1), len(s2)

        @lru_cache(None)
        def dp(i, j, diff):
            if i == n and j == m:
                return diff == 0

            # digits in s1
            if i < n and s1[i].isdigit():
                num, k = 0, i
                while k < n and s1[k].isdigit():
                    num = num * 10 + int(s1[k])
                    k += 1
                    if dp(k, j, diff + num):
                        return True
                return False

            # digits in s2
            if j < m and s2[j].isdigit():
                num, k = 0, j
                while k < m and s2[k].isdigit():
                    num = num * 10 + int(s2[k])
                    k += 1
                    if dp(i, k, diff - num):
                        return True
                return False

            if diff > 0:
                return j < m and dp(i, j + 1, diff - 1)
            if diff < 0:
                return i < n and dp(i + 1, j, diff + 1)

            return i < n and j < m and s1[i] == s2[j] and dp(i + 1, j + 1, 0)

        return dp(0, 0, 0)
```

## Dry Run: `s1 = "a2c"`, `s2 = "3c"`

| Step | i | j | diff | What happens | New diff |
|---|---|---|---|---|---|
| 1 | 0 (`a`) | 0 (`3`) | 0 | Digit in `s2`: 0 − 3 | −3 |
| 2 | 0 (`a`) | 1 (`c`) | −3 | `a` fills one unknown | −2 |
| 3 | 1 (`2`) | 1 (`c`) | −2 | Digit in `s1`: −2 + 2 | 0 |
| 4 | 2 (`c`) | 1 (`c`) | 0 | `c == c`, move both | 0 |
| 5 | end | end | 0 | Return `True` | |

## Complexity

`diff` stays within about ±1000.

- **Time:** O(n × m × D × 3), where D ≈ 2000 is the range of `diff`
- **Space:** O(n × m × D)
