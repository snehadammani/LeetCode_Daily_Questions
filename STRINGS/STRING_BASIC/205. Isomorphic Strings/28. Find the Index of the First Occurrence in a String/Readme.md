# 28. Find the Index of the First Occurrence in a String

**Difficulty:** Easy  
**Topics:** String, Two Pointers, String Matching

## Problem Statement

Given two strings `needle` and `haystack`, return the index of the first occurrence of `needle` in `haystack`, or `-1` if `needle` is not part of `haystack`.

## Example 1

**Input:**
```python
haystack = "sadbutsad"
needle = "sad"
```

**Output:**
```python
0
```

**Explanation:**

The substring `"sad"` occurs at index `0` and index `6`. The first occurrence is at index `0`.

## Example 2

**Input:**
```python
haystack = "leetcode"
needle = "leeto"
```

**Output:**
```python
-1
```

**Explanation:**

The substring `"leeto"` does not occur in `"leetcode"`.

---

## Approach 1: Using Built-in find() Function

### Logic

1. Use Python's `find()` function to search for the needle inside haystack.
2. It returns the starting index of the first occurrence.
3. If the substring is not found, it automatically returns `-1`.

### Python Code

```python
class Solution:
    def strStr(self, haystack: str, needle: str) -> int:
        return haystack.find(needle)
```

---

## Approach 2: Using in Operator and index()

### Logic

1. Check whether `needle` exists inside `haystack` using the `in` operator.
2. If found, use `index()` to get its first occurrence.
3. Otherwise, return `-1`.

### Python Code

```python
class Solution:
    def strStr(self, haystack: str, needle: str) -> int:

        if needle in haystack:
            return haystack.index(needle)

        return -1
```

---

## Approach 3: Brute Force Using For Loop

### Logic

1. Calculate the lengths of both strings.
2. Iterate through all possible starting positions in `haystack`.
3. Extract a substring using slicing.
4. Compare the extracted substring with `needle`.
5. If both match, return the current index.
6. If no match is found, return `-1`.

### Python Code

```python
class Solution:
    def strStr(self, haystack: str, needle: str) -> int:

        for i in range(len(haystack) - len(needle) + 1):

            if haystack[i:i + len(needle)] == needle:
                return i

        return -1
```

### Dry Run

**Input:**
```python
haystack = "sadbutsad"
needle = "sad"
```

| Index (i) | Substring | Comparison |
|---|---|---|
| 0 | sad | Match |
| 1 | adb | No Match |
| 2 | dbu | No Match |
| 3 | but | No Match |
| 4 | uts | No Match |
| 5 | tsa | No Match |
| 6 | sad | Match |

**Output:** `0`

The first match occurs at index `0`, so the function immediately returns `0`.

---

## Approach 4: Using Two Pointers

### Logic

1. Initialize the lengths of both strings.
2. Use `i` to represent the starting position in haystack.
3. Use `j` to compare characters in needle.
4. If characters match, increment `j`.
5. If all characters match, return `i`.
6. Otherwise, move to the next starting position.
7. If no match is found, return `-1`.

### Python Code

```python
class Solution:
    def strStr(self, haystack: str, needle: str) -> int:

        n = len(haystack)
        m = len(needle)

        for i in range(n - m + 1):

            j = 0

            while j < m and haystack[i + j] == needle[j]:
                j += 1

            if j == m:
                return i

        return -1
```

---

## Approach 5: KMP Algorithm

**KMP (Knuth-Morris-Pratt)** is an advanced string-matching algorithm.

It uses an LPS (Longest Prefix Suffix) array to avoid unnecessary repeated comparisons.

**Time Complexity:** O(n + m)  
**Space Complexity:** O(m)

---

## Complexity Analysis

Let:
- `n` = Length of haystack.
- `m` = Length of needle.

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| find() | O(n × m) worst case | O(1) auxiliary |
| in + index() | O(n × m) worst case | O(1) auxiliary |
| Brute Force | O(n × m) | O(m) for slicing |
| Two Pointers | O(n × m) | O(1) |
| KMP | O(n + m) | O(m) |

*Note: Actual built-in string-search performance can be better than the general worst-case bound.*

## Key Concepts Learned

- String searching.
- Substring comparison.
- Python `find()` function.
- Python `index()` function.
- `in` operator.
- String slicing.
- For loops and while loops.
- Two-pointer technique.
- Pattern matching.
- KMP algorithm.

## Important Python Functions

```python
haystack.find(needle)       # Returns first index or -1

haystack.index(needle)      # Returns first index or raises ValueError

needle in haystack          # Checks whether substring exists

haystack[0:3]               # Extracts substring from index 0 to 2
```

## Key Takeaway

This problem teaches how to search for a substring inside another string.

The brute-force approach helps understand the actual searching process, while KMP introduces an optimized pattern-matching technique.
