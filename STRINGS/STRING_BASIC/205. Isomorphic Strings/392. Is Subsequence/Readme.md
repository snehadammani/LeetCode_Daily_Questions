# 392. Is Subsequence

## Problem Link
[LeetCode – 392. Is Subsequence](https://leetcode.com/problems/is-subsequence/)

## Problem Description
Given two strings `s` and `t`, return `true` if `s` is a subsequence of `t`, or `false` otherwise.

A subsequence is a string that can be formed by deleting some (or no) characters from the original string without changing the order of the remaining characters.

## Approach: Two Pointers

We use two pointers:
- `i` tracks the current character in string `s`.
- `j` tracks the current character in string `t`.

### Algorithm
1. Initialize both pointers to `0`.
2. Traverse string `t` using pointer `j`.
3. If `s[i] == t[j]`, move pointer `i` forward.
4. Always move pointer `j` forward.
5. If `i` reaches the length of `s`, all characters of `s` were found in order. Return `True`.
6. Otherwise, return `False`.

## Python Solution

```python
class Solution:
    def isSubsequence(self, s: str, t: str) -> bool:
        i = 0
        j = 0

        while i < len(s) and j < len(t):
            if s[i] == t[j]:
                i += 1

            j += 1

        return i == len(s)
```

## Example 1

**Input:**
```text
s = "abc"
t = "ahbgdc"
```

**Output:**
```text
true
```

**Explanation:**

- `a` is found in `t`.
- `b` is found after `a`.
- `c` is found after `b`.

Therefore, `"abc"` is a subsequence of `"ahbgdc"`.

## Example 2

**Input:**
```text
s = "axc"
t = "ahbgdc"
```

**Output:**
```text
false
```

**Explanation:**

The character `x` is not found in the required order, so `s` is not a subsequence of `t`.

## Time and Space Complexity

- **Time Complexity:** `O(n)` where `n` is the length of string `t`.
- **Space Complexity:** `O(1)` because we use only two pointers.

## Key Concepts Learned

- Two Pointers Technique
- String Traversal
- Subsequence
- While Loop
- Character Comparison

## Important Note

A subsequence does not need to be continuous. Characters can be skipped, but their original order must remain unchanged.
