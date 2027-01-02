# 917. Reverse Only Letters

**Difficulty:** Easy  
**Platform:** LeetCode  
**Topics:** String, Two Pointers

## Problem Statement

Given a string `s`, reverse only the English letters in the string.

Follow these rules:

1. All English letters (uppercase and lowercase) must be reversed.
2. All non-English letters, including numbers and special characters, must remain at their original positions.

Return the modified string.

## Example 1

**Input:**
```python
s = "ab-cd"
```

**Output:**
```python
"dc-ba"
```

**Explanation:**

- Original letters: `a, b, c, d`
- Reversed letters: `d, c, b, a`
- The hyphen `-` remains at index 2.

## Example 2

**Input:**
```python
s = "a-bC-dEf-ghIj"
```

**Output:**
```python
"j-Ih-gfE-dCba"
```

**Explanation:**

Only English letters are reversed. All hyphens remain at their original positions.

## Example 3

**Input:**
```python
s = "Test1ng-Leet=code-Q!"
```

**Output:**
```python
"Qedo1ct-eeLg=ntse-T!"
```

## Approach: Two Pointer Technique

We use two pointers to reverse the English letters without changing the positions of special characters and numbers.

- `left`: Starts from the beginning of the string.
- `right`: Starts from the end of the string.

### Step 1: Convert the string into a list

```python
s = list(s)
```

Strings are immutable in Python, so converting the string into a list allows us to modify and swap characters.

### Step 2: Initialize two pointers

```python
left = 0
right = len(s) - 1
```

The left pointer starts at index 0, and the right pointer starts at the last index.

### Step 3: Run a while loop

```python
while left < right:
```

Continue until both pointers meet or cross each other.

### Step 4: Check the left character

```python
if not s[left].isalpha():
    left += 1
```

If the left character is not an English letter, move the left pointer forward.

### Step 5: Check the right character

```python
elif not s[right].isalpha():
    right -= 1
```

If the right character is not an English letter, move the right pointer backward.

### Step 6: Swap the characters

```python
else:
    s[left], s[right] = s[right], s[left]

    left += 1
    right -= 1
```

If both characters are English letters, swap them.

After swapping:
- Move `left` one position forward.
- Move `right` one position backward.

### Step 7: Convert the list back into a string

```python
return "".join(s)
```

The `join()` method combines all list elements into a single string.

## Python Solution

```python
class Solution:
    def reverseOnlyLetters(self, s: str) -> str:

        s = list(s)

        left = 0
        right = len(s) - 1

        while left < right:

            if not s[left].isalpha():
                left += 1

            elif not s[right].isalpha():
                right -= 1

            else:
                s[left], s[right] = s[right], s[left]

                left += 1
                right -= 1

        return "".join(s)
```

## Dry Run

**Input:**
```python
s = "ab-cd"
```

Initially:

```text
left = 0
right = 4

a b - c d
↑       ↑
```

**Iteration 1:**

- Left character = `a`
- Right character = `d`
- Both are letters, so swap them.

```text
d b - c a
```

Update pointers:

```python
left = 1
right = 3
```

**Iteration 2:**

- Left character = `b`
- Right character = `c`
- Both are letters, so swap them.

```text
d c - b a
```

Update pointers:

```python
left = 2
right = 2
```

Now `left < right` is false, so the loop stops.

**Final Output:**
```python
"dc-ba"
```

## Important Python Concepts

| Method / Operator | Purpose |
|---|---|
| `list(s)` | Converts a string into a list |
| `isalpha()` | Checks whether a character is an alphabet |
| `not` | Reverses a Boolean condition |
| `left += 1` | Moves the left pointer forward |
| `right -= 1` | Moves the right pointer backward |
| Swapping | Exchanges two characters |
| `"".join(s)` | Converts a list into a string |

## Common Mistake

Incorrect:
```python
right += 1
```

Correct:
```python
right -= 1
```

**Explanation:**

The right pointer must move towards the left after swapping. Using `right += 1` moves it outside the required range and can cause an IndexError.

## Complexity Analysis

Let `n` be the length of the input string.

**Time Complexity: O(n)**

- Converting the string into a list takes O(n).
- The two-pointer traversal takes O(n).
- Joining the list into a string takes O(n).

**Space Complexity: O(n)**

- We create a list containing all characters of the input string.

## Key Takeaways

1. Use the Two Pointer Technique when reversing elements from opposite ends.
2. Use `isalpha()` to identify English letters.
3. Skip special characters and numbers without changing their positions.
4. Swap only when both pointers point to English letters.
5. Move the left pointer forward and the right pointer backward.

**Important concept to remember:**

Two Pointer Technique is useful for problems involving reversing strings, checking palindromes, and processing arrays from both ends.
