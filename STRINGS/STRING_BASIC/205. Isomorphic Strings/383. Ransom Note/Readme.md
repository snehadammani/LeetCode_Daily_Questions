# 383. Ransom Note

**Platform:** LeetCode  
**Difficulty:** Easy  
**Topics:** String, Hash Table, Counting

## Problem Link

https://leetcode.com/problems/ransom-note/

## Problem Statement

Given two strings `ransomNote` and `magazine`, return `True` if `ransomNote` can be constructed using the letters from `magazine`, otherwise return `False`.

Each letter in `magazine` can only be used once.

## Examples

### Example 1

**Input:**
```python
ransomNote = "a"
magazine = "b"
```

**Output:**
```python
False
```

**Explanation:**

Magazine does not contain the required character `a`.

### Example 2

**Input:**
```python
ransomNote = "aa"
magazine = "ab"
```

**Output:**
```python
False
```

**Explanation:**

RansomNote requires two `a` characters, but magazine contains only one.

### Example 3

**Input:**
```python
ransomNote = "aa"
magazine = "aab"
```

**Output:**
```python
True
```

**Explanation:**

Magazine contains two `a` characters, so we can construct the ransom note.

## Approach: Dictionary / Frequency Counting

We use a Python dictionary to count the frequency of each character in the `magazine` string.

### Steps

1. Create an empty dictionary called `count`.
2. Traverse the `magazine` string and count the frequency of each character.
3. Traverse the `ransomNote` string.
4. Check whether each required character is available in the dictionary.
5. If a character is unavailable, return `False`.
6. If available, decrease its frequency by one because each character can be used only once.
7. If all characters are successfully matched, return `True`.

## Python Solution

```python
class Solution:
    def canConstruct(self, ransomNote: str, magazine: str) -> bool:

        count = {}

        # Count characters in magazine
        for ch in magazine:
            count[ch] = count.get(ch, 0) + 1

        # Check characters required by ransomNote
        for ch in ransomNote:

            if count.get(ch, 0) == 0:
                return False

            count[ch] -= 1

        return True
```

## Dry Run

**Input:**
```python
ransomNote = "aab"
magazine = "baaac"
```

**Step 1: Count the magazine characters.**

```python
count = {
    "b": 1,
    "a": 3,
    "c": 1
}
```

**Step 2: Check ransomNote characters.**

| Character | Available Count | Action | Remaining Count |
|---|---:|---|---:|
| a | 3 | Use one a | 2 |
| a | 2 | Use one a | 1 |
| b | 1 | Use one b | 0 |

All required characters are available.

**Output:**
```python
True
```

## Complexity Analysis

Let:
- `n` = Length of magazine.
- `m` = Length of ransomNote.

- **Time Complexity:** `O(n + m)` – We traverse both strings once.
- **Space Complexity:** `O(1)` – The dictionary stores at most 26 different lowercase English letters.

## Key Concepts Learned

- Python Dictionaries
- Hash Tables
- Character Frequency Counting
- `get()` Dictionary Method
- `for` Loops
- Conditional Statements
- Frequency Updating

## Learning Outcome

This problem helped me understand how to use dictionaries for character frequency counting.

I learned how to:
- Count the occurrences of characters using `count.get(ch, 0) + 1`.
- Check character availability using dictionary lookups.
- Decrease character frequency using `count[ch] -= 1`.
- Ensure that each character is used only once.

**Preferred Approach:** Dictionary / Frequency Counting.
