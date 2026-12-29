# 521. Longest Uncommon Subsequence I

**Platform:** LeetCode  
**Difficulty:** Easy  
**Topics:** String, Subsequence, Greedy

## Problem Statement

Given two strings `a` and `b`, return the length of the longest uncommon subsequence between them.

An uncommon subsequence is a string that is a subsequence of exactly one of the two given strings.

If no uncommon subsequence exists, return `-1`.

## Examples

**Example 1:**

Input:
```python
a = "aba"
b = "cdc"
```

Output:
```python
3
```

Explanation:

The string `"aba"` is a subsequence of `a` but not of `b`. Its length is 3.

**Example 2:**

Input:
```python
a = "aaa"
b = "bbb"
```

Output:
```python
3
```

Explanation:

Both strings are different, and each complete string is an uncommon subsequence of the other.

**Example 3:**

Input:
```python
a = "aaa"
b = "aaa"
```

Output:
```python
-1
```

Explanation:

Both strings are identical. Every subsequence of one string is also a subsequence of the other. Therefore, no uncommon subsequence exists.

## Approach: String Comparison

We can solve this problem using a simple conditional statement.

There are only two cases:

**Case 1: Both strings are equal**

If `a == b`, return `-1`.

This is because every subsequence of one string will also be a subsequence of the other.

**Case 2: Both strings are different**

If `a != b`, return the maximum length of the two strings.

Why?

The complete string itself is a subsequence of that string. Since the two strings are different, the longer complete string cannot be a subsequence of the shorter string.

Therefore, the answer is:

`max(len(a), len(b))`

## Python Solution

```python
class Solution:
    def findLUSlength(self, a: str, b: str) -> int:

        if a == b:
            return -1

        return max(len(a), len(b))
```

## Code Explanation

**Step 1: Compare both strings**

```python
if a == b:
    return -1
```

If both strings are identical, no uncommon subsequence exists.

**Step 2: Find the maximum length**

```python
return max(len(a), len(b))
```

If the strings are different, return the length of the longer string.

## Dry Run

Input:

```python
a = "aba"
b = "cdc"
```

| Operation | Result |
|---|---|
| `a == b` | False |
| `len(a)` | 3 |
| `len(b)` | 3 |
| `max(3, 3)` | 3 |

Output:

```python
3
```

## Complexity Analysis

- **Time Complexity:** `O(n + m)` – Comparing the strings takes time proportional to their lengths.
- **Space Complexity:** `O(1)` – We use only a constant amount of extra space.

Here, `n` and `m` represent the lengths of strings `a` and `b`.

## Key Concepts Learned

- String Comparison
- Subsequence
- Conditional Statements
- Python Built-in Functions
- `len()` and `max()`

## Important Python Functions

| Function | Purpose |
|---|---|
| `a == b` | Checks whether two strings are equal |
| `len(a)` | Returns the length of string `a` |
| `max(a, b)` | Returns the maximum value |

## LeetCode Problem Link

https://leetcode.com/problems/longest-uncommon-subsequence-i/

## Conclusion

This problem can be solved using a simple observation rather than generating all possible subsequences.

If both strings are equal, return `-1`. Otherwise, return the maximum length of the two strings.

It is a good example of how understanding the problem carefully can lead to a very simple solution.
