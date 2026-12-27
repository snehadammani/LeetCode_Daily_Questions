# 345. Reverse Vowels of a String

**Platform:** LeetCode  
**Difficulty:** Easy  
**Topics:** String, Two Pointers

## Problem Link

https://leetcode.com/problems/reverse-vowels-of-a-string/

## Problem Statement

Given a string `s`, reverse only all the vowels in the string and return it.

The vowels are `a`, `e`, `i`, `o`, and `u`. They can appear in both uppercase and lowercase and may occur multiple times.

All consonants and other characters must remain in their original positions.

## Examples

### Example 1

**Input:**
```python
s = "IceCreAm"
```

**Output:**
```python
"AceCreIm"
```

**Explanation:**

The vowels are `['I', 'e', 'e', 'A']`.

After reversing the vowels, the string becomes `"AceCreIm"`.

### Example 2

**Input:**
```python
s = "leetcode"
```

**Output:**
```python
"leotcede"
```

**Explanation:**

The vowels are `['e', 'e', 'o', 'e']`.

After reversing the vowels, the string becomes `"leotcede"`.

## Approach: Two Pointers

We use two pointers to reverse only the vowels.

1. Initialize a string containing all vowels, including uppercase and lowercase.
2. Convert the input string into a list because Python strings are immutable.
3. Initialize `left` at the beginning and `right` at the end.
4. If the left character is not a vowel, move the left pointer forward.
5. If the right character is not a vowel, move the right pointer backward.
6. If both characters are vowels, swap them.
7. Continue until both pointers meet or cross.
8. Convert the list back into a string using `join()`.

## Python Solution

```python
class Solution:
    def reverseVowels(self, s: str) -> str:

        vowels = "aeiouAEIOU"

        s = list(s)

        left = 0
        right = len(s) - 1

        while left < right:

            if s[left] not in vowels:
                left += 1

            elif s[right] not in vowels:
                right -= 1

            else:
                s[left], s[right] = s[right], s[left]

                left += 1
                right -= 1

        return "".join(s)
```

## Complexity Analysis

- **Time Complexity:** `O(n)` – Both pointers traverse the string at most once.
- **Space Complexity:** `O(n)` – Converting the string into a list requires additional space.

## Key Concepts Learned

- String Manipulation
- Two Pointer Technique
- Python Lists
- String Immutability
- Swapping Elements
- `join()` Function
- Conditional Statements

## Learning Outcome

This problem helped me understand how to use the Two Pointer technique to reverse selected characters in a string while maintaining the original positions of other characters.

It also improved my understanding of Python string immutability, list conversion, and character swapping.

**Preferred Approach:** Two Pointers.
