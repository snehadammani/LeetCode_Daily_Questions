# LeetCode 409 – Longest Palindrome

## Problem Link
[Longest Palindrome – LeetCode 409](https://leetcode.com/problems/longest-palindrome/)

## Problem Description

Given a string `s` consisting of lowercase and uppercase English letters, return the length of the longest palindrome that can be built using those letters.

A palindrome is a string that reads the same forward and backward.

**Important:** Letters are case-sensitive. For example, `A` and `a` are treated as different characters.

## Examples

**Example 1:**

Input:
```python
s = "abccccdd"
```

Output:
```python
7
```

Explanation:

One possible longest palindrome is `"dccaccd"`, which has a length of 7.

**Example 2:**

Input:
```python
s = "a"
```

Output:
```python
1
```

Explanation:

The longest palindrome is `"a"`.

## Python Solution

```python
class Solution:
    def longestPalindrome(self, s: str) -> int:
        freq = {}

        for ch in s:
            freq[ch] = freq.get(ch, 0) + 1

        length = 0
        odd = False

        for count in freq.values():
            if count % 2 == 0:
                length += count
            else:
                length += count - 1
                odd = True

        if odd:
            length += 1

        return length
```

## Approach: Frequency Counting Using a Dictionary

The main idea is to count how many times each character appears in the string.

### Step 1: Create an empty dictionary

```python
freq = {}
```

The dictionary stores each character and its frequency.

### Step 2: Count character frequencies

```python
for ch in s:
    freq[ch] = freq.get(ch, 0) + 1
```

- `for ch in s` iterates through each character.
- `freq.get(ch, 0)` gets the current frequency of the character.
- `+ 1` increases its frequency.

For `"abccccdd"`, the dictionary becomes:

```python
{'a': 1, 'b': 1, 'c': 4, 'd': 2}
```

### Step 3: Initialize variables

```python
length = 0
odd = False
```

- `length` stores the maximum palindrome length.
- `odd` tracks whether at least one character has an odd frequency.

### Step 4: Check even and odd frequencies

```python
for count in freq.values():
    if count % 2 == 0:
        length += count
    else:
        length += count - 1
        odd = True
```

**If frequency is even:**

Use all occurrences.

Example: Frequency 4 → Use all 4 characters.

**If frequency is odd:**

Use `count - 1` characters to make an even number.

Examples:
- Frequency 5 → Use 4.
- Frequency 3 → Use 2.
- Frequency 1 → Use 0.

Set `odd = True` because an odd-frequency character can be used in the middle.

### Step 5: Add one character in the middle

```python
if odd:
    length += 1
```

A palindrome can contain one character in the middle when its length is odd.

Even if multiple characters have odd frequencies, we can use only one extra character in the middle.

### Step 6: Return the answer

```python
return length
```

## Dry Run

Input:

```python
s = "abccccdd"
```

Frequency dictionary:

```python
{'a': 1, 'b': 1, 'c': 4, 'd': 2}
```

| Character | Frequency | Type | Characters used |
|---|---:|---|---:|
| a | 1 | Odd | 0 |
| b | 1 | Odd | 0 |
| c | 4 | Even | 4 |
| d | 2 | Even | 2 |

Total length after checking frequencies:

```python
length = 6
odd = True
```

Since `odd` is True, add one character in the middle:

```python
length = 6 + 1
```

Final Output:

```python
7
```

## Important Python Concepts Used

1. **Dictionary (`{}`):** Stores characters and their frequencies.
2. **`get()` method:** Retrieves a dictionary value with a default value.
3. **`for` loop:** Iterates through characters and frequency values.
4. **`values()`:** Returns all values from a dictionary.
5. **Modulo (`%`):** Checks whether a number is even or odd.
6. **Boolean variable:** Tracks whether an odd frequency exists.

## Complexity Analysis

Let `n` be the length of the input string.

- **Time Complexity:** O(n), because we traverse the string to count frequencies and then traverse the frequency values.
- **Space Complexity:** O(1), because the string contains only English uppercase and lowercase letters, so the frequency dictionary can contain at most 52 distinct characters.

## Key Learning

Remember these palindrome rules:

- Even frequency → Use all occurrences.
- Odd frequency → Use `count - 1` occurrences.
- If at least one odd frequency exists → Add one character in the middle.

This problem helps you understand dictionary frequency counting, the modulo operator, and palindrome construction.
