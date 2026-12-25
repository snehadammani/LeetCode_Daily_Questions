# 205. Isomorphic Strings

**LeetCode Problem:** [205. Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/)

**Difficulty:** Easy  
**Topics:** String, Hash Table, Dictionary

## Problem Description

Given two strings `s` and `t`, determine whether they are isomorphic.

Two strings are isomorphic if the characters in `s` can be replaced to get `t`, while preserving the order of characters.

**Conditions:**
- Each character must always map to the same character.
- No two different characters can map to the same character.
- A character can map to itself.

## Examples

**Example 1:**

```python
s = "egg"
t = "add"
```

Output:
```text
True
```

Explanation:
- e → a
- g → d

**Example 2:**

```python
s = "f11"
t = "b23"
```

Output:
```text
False
```

Explanation:

Character `1` maps to both `2` and `3`, which is not allowed.

**Example 3:**

```python
s = "paper"
t = "title"
```

Output:
```text
True
```

## Approach: First Occurrence Index Using Dictionaries

I used two dictionaries to store the first occurrence index of each character in both strings.

- `m1`: Stores characters from the first string and their first occurrence indices.
- `m2`: Stores characters from the second string and their first occurrence indices.

### Algorithm

1. Initialize two empty dictionaries, `m1` and `m2`.
2. Iterate through both strings using a `for` loop and `range(len(s1))`.
3. Check whether the current character exists in its respective dictionary.
4. If the character is not present, store its first occurrence index.
5. Compare the first occurrence indices of both characters.
6. If the indices are different, return `False`.
7. If all positions satisfy the condition, return `True`.

## Python Solution

```python
def areIsomorphic(s1, s2):
    m1 = {}
    m2 = {}

    for i in range(len(s1)):

        # Store first occurrence index of s1 character
        if s1[i] not in m1:
            m1[s1[i]] = i

        # Store first occurrence index of s2 character
        if s2[i] not in m2:
            m2[s2[i]] = i

        # Compare first occurrence indices
        if m1[s1[i]] != m2[s2[i]]:
            return False

    return True


if __name__ == "__main__":
    s1 = "aab"
    s2 = "xxy"

    if areIsomorphic(s1, s2):
        print("true")
    else:
        print("false")
```

## Dry Run

Input:

```python
s1 = "aab"
s2 = "xxy"
```

| Index | s1[i] | s2[i] | m1 | m2 |
|---|---|---|---|---|
| 0 | a | x | {'a': 0} | {'x': 0} |
| 1 | a | x | {'a': 0} | {'x': 0} |
| 2 | b | y | {'a': 0, 'b': 2} | {'x': 0, 'y': 2} |

All first occurrence indices match.

Output:

```text
True
```

## Python Concepts Used

| Concept | Purpose |
|---|---|
| Function (`def`) | Define reusable logic |
| Dictionary (`{}`) | Store character-index mappings |
| For loop | Iterate through the strings |
| `range()` | Generate index positions |
| `len()` | Calculate string length |
| String indexing (`[]`) | Access individual characters |
| `if` condition | Check conditions |
| `not in` | Check whether a character exists |
| `!=` | Compare two values |
| `return` | Return Boolean results |

## Complexity Analysis

**Time Complexity: O(n)**

- We traverse the strings once.
- Dictionary lookup and insertion take O(1) average time.
- Therefore, the overall time complexity is O(n).

**Space Complexity: O(k)**

- Two dictionaries are used to store distinct characters.
- `k` represents the number of distinct characters.
- For a fixed ASCII character set, auxiliary space is bounded by the character set size.

## Key Learning

- Understanding dictionary operations in Python.
- Using hash tables to solve string problems.
- Comparing character patterns using first occurrence indices.
- Applying efficient O(n) solutions to string problems.

---

**LeetCode:** [Solve Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/)
