# LeetCode 14: Longest Common Prefix

**Difficulty:** Easy  
**Topic:** Array, String, Sorting  
**Language:** Python

## Problem Statement

Write a function to find the longest common prefix string amongst an array of strings.

If there is no common prefix, return an empty string `""`.

A prefix is a sequence of characters that appears at the beginning of a string.

## Examples

### Example 1

**Input:**
```python
strs = ["flower", "flow", "flight"]
```

**Output:**
```python
"fl"
```

**Explanation:**

The first two characters `f` and `l` are common in all three strings.

### Example 2

**Input:**
```python
strs = ["dog", "racecar", "car"]
```

**Output:**
```python
""
```

**Explanation:**

There is no common prefix among the given strings.

## Approach: Sorting

We can solve this problem using the sorting technique.

### Logic

1. First, check whether the input list is empty. If it is empty, return `""`.
2. Sort the array of strings alphabetically using `sort()`.
3. Take the first and last strings after sorting.
4. Compare their characters one by one using indexing.
5. Use `min()` to find the length of the shorter string.
6. If characters match, add the character to the prefix.
7. If characters do not match, stop the loop using `break`.
8. Return the final common prefix.

**Why compare only the first and last strings?**

After lexicographical sorting, the first and last strings represent the two extremes. Their longest common prefix is also the common prefix of the entire array.

## Python Solution

```python
class Solution:
    def longestCommonPrefix(self, strs: list[str]) -> str:

        if not strs:
            return ""

        strs.sort()

        first = strs[0]
        last = strs[-1]

        prefix = ""

        for i in range(min(len(first), len(last))):

            if first[i] == last[i]:
                prefix += first[i]
            else:
                break

        return prefix
```

## Dry Run

**Input:**
```python
strs = ["flower", "flow", "flight"]
```

### Step 1: Sort the array

```python
strs.sort()
```

Sorted array:
```python
["flight", "flow", "flower"]
```

### Step 2: Get the first and last strings

```python
first = "flight"
last = "flower"
```

### Step 3: Compare characters

| Index | First | Last | Result | Prefix |
|---|---|---|---|---|
| 0 | f | f | Match | f |
| 1 | l | l | Match | fl |
| 2 | i | o | No match | Stop |

### Step 4: Return the result

**Output:**
```python
"fl"
```

## Python Functions and Methods Used

| Function / Method | Purpose |
|---|---|
| `len()` | Returns the length of a string. |
| `min()` | Returns the smallest value. |
| `range()` | Generates a sequence of index numbers. |
| `sort()` | Sorts the list in ascending order. |
| `break` | Stops the loop when characters differ. |
| `return` | Returns the final result. |

### Why use `min(len(first), len(last))`?

It finds the length of the shorter string so that we don't access an invalid index.

For example:

```python
first = "apple"
last = "application"

min(len(first), len(last))
```

Output:
```python
5
```

Therefore, we compare only indices `0` to `4`.

## Complexity Analysis

Let:
- `n` = Number of strings.
- `m` = Maximum length of a string.

| Complexity | Analysis |
|---|---|
| Time Complexity | O(n log n × m) |
| Space Complexity | Depends on Python's sorting implementation; the prefix requires O(m) space. |

Sorting takes O(n log n × m) time in the general case, and comparing the first and last strings takes O(m).

## Key Takeaways

- Sorting helps reduce the comparison to two strings.
- `strs[0]` accesses the first string.
- `strs[-1]` accesses the last string.
- `min()` prevents index-out-of-range errors.
- `break` stops comparison when characters differ.
- The final prefix is returned as a string.

## LeetCode

[Problem Link – LeetCode 14: Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/)

**Status:** Solved using Python (Sorting Approach).
