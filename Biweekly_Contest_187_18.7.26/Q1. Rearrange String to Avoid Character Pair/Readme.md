
# Q1. Rearrange String to Avoid Character Pair

**Difficulty:** Easy
**Points:** 3
**Contest:** [Biweekly Contest 187](https://leetcode.com/contest/biweekly-contest-187/problems/rearrange-string-to-avoid-character-pair/)

## Problem Statement

You are given a string `s` and two distinct lowercase English letters `x` and `y`.

Rearrange the characters of `s` to construct a new string `t` such that:

- `t` is a permutation of `s`.
- Every occurrence of `y` appears before every occurrence of `x` in `t`.

Return any valid string `t`.

A permutation is a rearrangement of all the characters of a string.

## Examples

### Example 1
```
Input: s = "aabc", x = "a", y = "c"
Output: "cbaa"
```
**Explanation:**
The string `"cbaa"` is a permutation of `"aabc"`, and every occurrence of `'c'` appears before every occurrence of `'a'`.

### Example 2
```
Input: s = "dcab", x = "d", y = "b"
Output: "cabd"
```
**Explanation:**
The string `"cabd"` is a permutation of `"dcab"`, and every occurrence of `'b'` appears before every occurrence of `'d'`.

### Example 3
```
Input: s = "axe", x = "o", y = "x"
Output: "axe"
```
**Explanation:**
The string `"axe"` is already valid. Since `'o'` does not occur in the string, the required condition is automatically satisfied.

## Constraints

- `1 <= s.length <= 100`
- `s` consists of lowercase English letters.
- `x` and `y` are lowercase English letters.
- `x != y`

## Approach

Since the only constraint is that all `y`'s must come before all `x`'s, and every other character is unconstrained, the answer can be built in three blocks:

1. All occurrences of `y`
2. All other characters (anything that isn't `x` or `y`), in any order
3. All occurrences of `x`

This trivially satisfies the condition because block 1 is entirely before block 3, and block 2 has no ordering constraint.

## Code

```python
class Solution(object):
    def rearrangeString(self, s, x, y):
        """
        :type s: str
        :type x: str
        :type y: str
        :rtype: str
        """
        count_x = s.count(x)
        count_y = s.count(y)
        others = [c for c in s if c != x and c != y]

        return y * count_y + ''.join(others) + x * count_x
```

## Complexity Analysis

- **Time Complexity:** O(n) — a few linear passes over the string (`count`, list comprehension, join).
- **Space Complexity:** O(n) — for the `others` list and the resulting string.
