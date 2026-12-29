# 520. Detect Capital

**Platform:** LeetCode  
**Difficulty:** Easy  
**Topics:** String, String Manipulation

## Problem Statement

We define the usage of capitals in a word to be correct if one of the following conditions is satisfied:

1. All letters in the word are uppercase. Example: `"USA"`
2. All letters in the word are lowercase. Example: `"leetcode"`
3. Only the first letter is uppercase. Example: `"Google"`

Given a string `word`, return `True` if the usage of capitals is correct; otherwise, return `False`.

## Examples

**Example 1:**

Input:
```python
word = "USA"
```
Output:
```python
True
```
Explanation: All letters are uppercase.

**Example 2:**

Input:
```python
word = "FlaG"
```
Output:
```python
False
```
Explanation: Capital letters are used incorrectly.

**Example 3:**

Input:
```python
word = "Google"
```
Output:
```python
True
```
Explanation: Only the first letter is uppercase.

## Approach: Using Python String Methods

We can solve this problem using three built-in Python string methods:

- `isupper()` – Checks whether all characters are uppercase.
- `islower()` – Checks whether all characters are lowercase.
- `word[0].isupper()` – Checks whether the first character is uppercase.

### Python Solution

```python
class Solution:
    def detectCapitalUse(self, word: str) -> bool:

        if word.isupper():
            return True

        if word.islower():
            return True

        if word[0].isupper() and word[1:].islower():
            return True

        return False
```

## Explanation

1. First, check whether all characters are uppercase using `isupper()`.
2. Then, check whether all characters are lowercase using `islower()`.
3. Finally, check whether the first character is uppercase and all remaining characters are lowercase.
4. If none of these conditions is satisfied, return `False`.

## Complexity Analysis

- **Time Complexity:** `O(n)` – We check the characters of the string.
- **Space Complexity:** `O(n)` – String slicing creates a substring for the remaining characters.

## Key Concepts Learned

- String Manipulation
- Python String Methods
- Conditional Statements
- String Slicing
- Character Case Checking

## Important Python Functions

| Function | Description |
|---|---|
| `isupper()` | Checks if all letters are uppercase |
| `islower()` | Checks if all letters are lowercase |
| `capitalize()` | Converts the first letter to uppercase and remaining letters to lowercase |
| `word[0]` | Accesses the first character |
| `word[1:]` | Extracts the string from index 1 to the end |

## LeetCode Problem Link

https://leetcode.com/problems/detect-capital/

## Conclusion

This problem helps us understand Python string methods and conditional statements.

By checking three valid capitalization patterns, we can efficiently determine whether a word uses capital letters correctly.
