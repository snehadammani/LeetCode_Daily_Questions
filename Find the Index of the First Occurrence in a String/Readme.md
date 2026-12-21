# LeetCode 28: Find the Index of the First Occurrence in a String

**Difficulty:** Easy  
**Topic:** String, String Slicing  
**Language:** Python

## Problem Statement

Given two strings `needle` and `haystack`, return the index of the first occurrence of `needle` in `haystack`.

If `needle` is not present in `haystack`, return `-1`.

## Examples

**Example 1:**

Input:
```python
haystack = "sadbutsad"
needle = "sad"
```

Output:
```python
0
```

Explanation: `"sad"` occurs at index 0 and index 6. The first occurrence is at index 0.

**Example 2:**

Input:
```python
haystack = "leetcode"
needle = "leeto"
```

Output:
```python
-1
```

Explanation: `"leeto"` is not present in `"leetcode"`.

## Approach: Using For Loop and String Slicing

1. Calculate the length of `haystack` and `needle`.
2. Use a `for` loop to check every possible starting position.
3. Extract a substring using string slicing.
4. Compare the extracted substring with `needle`.
5. If both strings match, return the current index.
6. If no match is found, return `-1`.

## Python Solution

```python
class Solution:
    def strStr(self, haystack: str, needle: str) -> int:

        for i in range(len(haystack) - len(needle) + 1):

            if haystack[i:i + len(needle)] == needle:
                return i

        return -1
```

## Understanding String Slicing

Syntax:

```python
string[start:end]
```

- `start`: Starting index (included).
- `end`: Ending index (excluded).

Example:

```python
word = "PYTHON"

print(word[1:4])
```

Output:
```text
YTH
```

In this problem:

```python
haystack[i:i + len(needle)]
```

This extracts a substring from `haystack` having the same length as `needle`.

For example:

```python
haystack = "hello"
needle = "ll"

haystack[2:2 + len(needle)]
```

Output:
```text
ll
```

Since the extracted substring matches `needle`, we return index `2`.

## Dry Run

Input:

```python
haystack = "sadbutsad"
needle = "sad"
```

| Index (i) | Extracted Substring | Comparison |
|---|---|---|
| 0 | sad | Match |
| 1 | adb | No Match |
| 2 | dbu | No Match |
| 3 | but | No Match |

At index `0`, the substring matches `needle`, so the function returns `0` immediately.

## Complexity Analysis

**Time Complexity:** O(n × m)

- `n` = Length of haystack.
- `m` = Length of needle.
- We check up to `n - m + 1` possible positions.
- Each substring comparison can take up to O(m).

**Space Complexity:** O(m) in the worst case for the temporary sliced substring.

## Key Concepts Learned

- Python strings
- String slicing
- `len()` function
- `for` loop
- String comparison using `==`
- Returning an index
- Time and space complexity

## Conclusion

This problem helped me understand how to search for a substring inside another string using a `for` loop and Python string slicing.

**Important Learning:**

`string[start:end]` includes the starting index but excludes the ending index.
