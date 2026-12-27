# 387. First Unique Character in a String

**Platform:** LeetCode  
**Difficulty:** Easy  
**Topics:** String, Hash Table, Counting

## Problem Link

https://leetcode.com/problems/first-unique-character-in-a-string/

## Problem Statement

Given a string `s`, find the first non-repeating character in it and return its index.

If no unique character exists, return `-1`.

A non-repeating character is a character that appears exactly once in the string.

## Examples

### Example 1

**Input:**
```python
s = "leetcode"
```

**Output:**
```python
0
```

**Explanation:**

The character `'l'` at index `0` appears only once, making it the first unique character.

### Example 2

**Input:**
```python
s = "loveleetcode"
```

**Output:**
```python
2
```

**Explanation:**

The character `'v'` at index `2` is the first character that appears only once.

### Example 3

**Input:**
```python
s = "aabb"
```

**Output:**
```python
-1
```

**Explanation:**

Every character appears more than once, so there is no unique character.

## Approach: Dictionary / Frequency Counting

We use a Python dictionary to count how many times each character appears in the string.

### Steps

1. Create an empty dictionary called `count`.
2. Traverse the string and count the frequency of each character.
3. Traverse the original string again using its indexes.
4. Check whether the frequency of the current character is exactly `1`.
5. If the frequency is `1`, return its index.
6. If no unique character is found, return `-1`.

## Python Solution

```python
class Solution:
    def firstUniqChar(self, s: str) -> int:

        count = {}

        # Step 1: Count each character
        for ch in s:
            count[ch] = count.get(ch, 0) + 1

        # Step 2: Find the first unique character
        for i in range(len(s)):
            if count[s[i]] == 1:
                return i

        # Step 3: If no unique character exists
        return -1
```

## Dry Run

**Input:**
```python
s = "loveleetcode"
```

### Step 1: Count character frequencies

```python
count = {
    'l': 2,
    'o': 2,
    'v': 1,
    'e': 4,
    't': 1,
    'c': 1,
    'd': 1
}
```

### Step 2: Find the first unique character

| Index | Character | Frequency | Action |
|---|---|---:|---|
| 0 | l | 2 | Continue |
| 1 | o | 2 | Continue |
| 2 | v | 1 | Return index 2 |

**Output:**
```python
2
```

## Complexity Analysis

Let `n` be the length of the input string.

- **Time Complexity:** `O(n)` – We traverse the string twice, once for counting and once for finding the first unique character.
- **Space Complexity:** `O(1)` – The dictionary stores at most 26 different lowercase English letters.

## Key Concepts Learned

- Python Dictionaries
- Hash Tables
- Character Frequency Counting
- `get()` Dictionary Method
- String Traversal
- Indexing using `range(len(s))`
- Conditional Statements

## Learning Outcome

This problem helped me understand how to use dictionaries to count character frequencies and identify the first non-repeating character.

I learned how to:
- Count character occurrences using `count.get(ch, 0) + 1`.
- Traverse a string using indexes.
- Check whether a character appears exactly once.
- Return the index of the first unique character.

**Preferred Approach:** Dictionary / Frequency Counting.
