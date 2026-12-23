# 2262. Total Appeal of a String

**Difficulty:** Hard
**Link:** https://leetcode.com/problems/total-appeal-of-a-string/

## Problem

The **appeal** of a string is the number of distinct characters in it. Given a string `s`, return the total appeal of all of its substrings.

| Input | Output |
|---|---|
| `"abbca"` | `28` |
| `"code"` | `20` |

**Constraints:** `1 <= s.length <= 10^5`, lowercase English letters only.

## Approach: Contribution of Each Character

Checking every substring is too slow. Instead, keep `cur`, the total appeal of all substrings ending at index `i`.

Adding `s[i]` increases the appeal only for substrings that start after its previous occurrence. So:

```
cur   += i - last[s[i]]     (last = -1 if not seen yet)
total += cur
```

## Dry Run: `"abbca"`

| i | ch | last seen | Added | cur | total |
|---|---|---|---|---|---|
| 0 | a | -1 | 1 | 1 | 1 |
| 1 | b | -1 | 2 | 3 | 4 |
| 2 | b | 1 | 1 | 4 | 8 |
| 3 | c | -1 | 4 | 8 | 16 |
| 4 | a | 0 | 4 | 12 | 28 |

## Solution (Python 3)

```python
class Solution:
    def appealSum(self, s: str) -> int:
        last = {}
        cur = 0
        total = 0

        for i, ch in enumerate(s):
            cur += i - last.get(ch, -1)
            total += cur
            last[ch] = i

        return total
```

## Functions Used

No library import is needed.

| Function | What it does | Why we use it |
|---|---|---|
| `{}` (dict) | Stores key-value pairs | Remembers each character's last index |
| `enumerate(s)` | Gives index and character | We need both |
| `last.get(ch, -1)` | Returns the value, or -1 if missing | Handles first appearance |

## Complexity

- **Time:** O(n)
- **Space:** O(1) (at most 26 letters)
