# 541. Reverse String II

**Difficulty:** Easy  
**Topic:** String, Two Pointers, Simulation

## Problem Description

Given a string `s` and an integer `k`, reverse the first `k` characters for every `2k` characters counting from the start of the string.

Follow these rules:

1. If fewer than `k` characters remain, reverse all of them.
2. If at least `k` but fewer than `2k` characters remain, reverse the first `k` characters and leave the remaining characters unchanged.
3. Repeat the process for every `2k` characters.

## Example 1

**Input:**
```python
s = "abcdefg"
k = 2
```

**Output:**
```python
"bacdfeg"
```

**Explanation:**

- `2 * k = 4`
- First group: `abcd` → `bacd`
- Second group: `efg` → `feg`

Final result: `bacdfeg`

## Example 2

**Input:**
```python
s = "abcd"
k = 2
```

**Output:**
```python
"bacd"
```

**Explanation:**

- `2 * k = 4`
- Reverse the first 2 characters: `ab` → `ba`
- Keep the remaining characters `cd` unchanged.

Final result: `bacd`

## Python Solution

```python
class Solution:
    def reverseStr(self, s: str, k: int) -> str:

        s = list(s)

        for i in range(0, len(s), 2*k):
            s[i:i+k] = s[i:i+k][::-1]

        return "".join(s)
```

## Approach

1. Convert the given string into a list because strings are immutable in Python.
2. Use a `for` loop with `range(0, len(s), 2*k)` to process each group of `2k` characters.
3. Use slicing `s[i:i+k]` to select the first `k` characters of each group.
4. Use `[::-1]` to reverse the selected characters.
5. Replace the original characters with the reversed characters.
6. Use `"".join(s)` to convert the list back into a string.

## Dry Run

**Input:**
```python
s = "abcdefg"
k = 2
```

| Iteration | i | Selected characters | After reversing |
|---|---:|---|---|
| 1 | 0 | ab | bacdefg |
| 2 | 4 | ef | bacdfeg |

**Final Output:**
```python
"bacdfeg"
```

## Important Python Concepts

| Concept | Meaning |
|---|---|
| `list(s)` | Converts string into a list |
| `len(s)` | Returns the length of the string |
| `range(0, len(s), 2*k)` | Moves through the string in steps of `2*k` |
| `s[i:i+k]` | Selects the first `k` characters |
| `[::-1]` | Reverses the selected characters |
| `"".join(s)` | Converts the list back into a string |

## Complexity Analysis

**Time Complexity:** `O(n)`

- The loop processes approximately `n / (2k)` groups.
- Each group reverses at most `k` characters.
- Overall, the time complexity is `O(n)`.

**Space Complexity:** `O(n)`

- Converting the string into a list requires `O(n)` extra space.

## Key Takeaway

Remember this simple logic:

- First `k` characters → Reverse.
- Next `k` characters → Keep unchanged.
- Repeat for every `2k` characters.

**LeetCode Problem:** [541. Reverse String II](https://leetcode.com/problems/reverse-string-ii/)
