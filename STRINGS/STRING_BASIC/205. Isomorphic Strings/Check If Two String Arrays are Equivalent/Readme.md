# 1662. Check If Two String Arrays are Equivalent

**Difficulty:** Easy  
**Topic:** Array, String

## Problem Statement

Given two string arrays `word1` and `word2`, return `True` if the two arrays represent the same string, and `False` otherwise.

A string is represented by an array if the array elements concatenated in order form the string.

## Example 1

**Input:**
```python
word1 = ["ab", "c"]
word2 = ["a", "bc"]
```

**Output:**
```python
True
```

**Explanation:**

Both arrays form the same string `"abc"`.

## Example 2

**Input:**
```python
word1 = ["a", "cb"]
word2 = ["ab", "c"]
```

**Output:**
```python
False
```

**Explanation:**

The first array forms `"acb"` and the second forms `"abc"`. They are different.

## Approach: String Concatenation Using For Loop

1. Initialize two empty strings, `s1` and `s2`.
2. Iterate through `word1` and append each element to `s1`.
3. Iterate through `word2` and append each element to `s2`.
4. Compare both strings using the `==` operator.
5. Return `True` if both strings are equal; otherwise, return `False`.

## Python Solution

```python
class Solution:
    def arrayStringsAreEqual(self, word1: List[str], word2: List[str]) -> bool:

        s1 = ""
        s2 = ""

        for w in word1:
            s1 += w

        for w in word2:
            s2 += w

        return s1 == s2
```

## Dry Run

**Input:**
```python
word1 = ["ab", "c"]
word2 = ["a", "bc"]
```

| Step | s1 | s2 |
|---|---|---|
| Initial | "" | "" |
| First element | "ab" | "a" |
| Second element | "abc" | "abc" |

**Final Comparison:**
```python
"abc" == "abc"
```

**Output:** `True`

## Complexity Analysis

Let:
- `N` = Total number of characters in `word1`.
- `M` = Total number of characters in `word2`.

- **Time Complexity:** O(N + M) for the intended linear concatenation approach.
- **Space Complexity:** O(N + M) for storing the resulting strings.

*Note: Repeated string concatenation with `+=` can take additional time due to string immutability in Python. Using `"".join()` is generally more efficient.*

## Key Concepts Learned

- String concatenation using `+=`.
- Iterating through lists using `for` loops.
- Comparing strings using the `==` operator.
- Understanding string immutability.
- Converting an array of strings into a single string.

## Alternative Python Solution

Using the built-in `join()` function:

```python
class Solution:
    def arrayStringsAreEqual(self, word1: List[str], word2: List[str]) -> bool:
        s1 = "".join(word1)
        s2 = "".join(word2)

        return s1 == s2
```

**Key Takeaway:** Two string arrays are equivalent if concatenating their elements in order produces exactly the same string.
