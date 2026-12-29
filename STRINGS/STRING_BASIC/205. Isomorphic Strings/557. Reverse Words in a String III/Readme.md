# 557. Reverse Words in a String III

**Difficulty:** Easy  
**Topic:** String, Two Pointers

## Problem Description

Given a string `s`, reverse the order of characters in each word within a sentence while preserving the original order of words and whitespace.

## Example 1

**Input:**
```python
s = "Let's take LeetCode contest"
```

**Output:**
```python
"s'teL ekat edoCteeL tsetnoc"
```

**Explanation:**

- "Let's" becomes "s'teL"
- "take" becomes "ekat"
- "LeetCode" becomes "edoCteeL"
- "contest" becomes "tsetnoc"

## Example 2

**Input:**
```python
s = "Mr Ding"
```

**Output:**
```python
"rM gniD"
```

## Python Solution

```python
class Solution:
    def reverseWords(self, s: str) -> str:
        words = s.split()

        result = []

        for word in words:
            result.append(word[::-1])

        return " ".join(result)
```

## Approach

1. Use `split()` to divide the sentence into individual words.
2. Create an empty list called `result`.
3. Iterate through each word using a `for` loop.
4. Use `[::-1]` to reverse each word.
5. Use `append()` to store each reversed word.
6. Use `" ".join(result)` to combine all reversed words into a sentence.

## Python Concepts Used

| Function / Method | Purpose |
|---|---|
| `split()` | Splits a sentence into words. |
| `[::-1]` | Reverses a string. |
| `append()` | Adds an element to a list. |
| `" ".join()` | Combines words using spaces. |

## Complexity Analysis

- **Time Complexity:** O(n) – We process every character in the string.
- **Space Complexity:** O(n) – We use additional space to store the reversed words and result.

Here, `n` represents the length of the input string.

## Key Learning

- String slicing and reversing.
- Splitting strings into words.
- Iterating through a list using a `for` loop.
- Joining list elements into a single string.

**Conclusion:** This problem helps understand Python string manipulation using `split()`, slicing (`[::-1]`), `append()`, and `join()`.
