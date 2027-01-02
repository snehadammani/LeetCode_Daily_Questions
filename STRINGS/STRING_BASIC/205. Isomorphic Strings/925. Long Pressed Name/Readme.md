# 925. Long Pressed Name

**Difficulty:** Easy  
**Platform:** LeetCode  
**Topics:** String, Two Pointers

## Problem Statement

Given two strings `name` and `typed`, determine whether `typed` could be the result of typing `name` when some characters might have been long pressed.

A long-pressed character can appear multiple times consecutively.

Return `True` if `typed` is a valid long-pressed version of `name`; otherwise, return `False`.

### Important Conditions

1. All characters of `name` must appear in `typed`.
2. Characters must maintain their original order.
3. A character can appear multiple times due to long pressing.
4. Extra characters are allowed only when they repeat the previous character.

## Example 1

**Input:**
```python
name = "alex"
typed = "aaleex"
```

**Output:**
```python
True
```

**Explanation:**

- `a` is long pressed.
- `e` is long pressed.
- All characters appear in the correct order.

Therefore, the output is `True`.

## Example 2

**Input:**
```python
name = "saeed"
typed = "ssaaedd"
```

**Output:**
```python
False
```

**Explanation:**

The original name contains two consecutive `e` characters, but the typed string contains only one `e`.

Therefore, the output is `False`.

## Approach: Two Pointer Technique

We use two pointers to compare the characters of both strings.

- `i` points to the current character in `name`.
- `j` points to the current character in `typed`.

### Step 1: Initialize two pointers

```python
i = 0
j = 0
```

Both pointers start at index 0.

### Step 2: Traverse the typed string

```python
while j < len(typed):
```

We continue until all characters in `typed` have been checked.

### Step 3: Check whether both characters match

```python
if i < len(name) and name[i] == typed[j]:
    i += 1
    j += 1
```

If both characters match, move both pointers forward.

The condition `i < len(name)` ensures that we don't access an index outside the name string.

### Step 4: Check for a long-pressed character

```python
elif j > 0 and typed[j] == typed[j-1]:
    j += 1
```

If the current character does not match the expected character in `name`, check whether it is the same as the previous character in `typed`.

If it is the same, it is considered a long press.

Move only the `j` pointer forward.

### Step 5: Return False if neither condition matches

```python
else:
    return False
```

If the current character is neither a valid match nor a repeated character, the typed string is invalid.

### Step 6: Check whether all name characters were matched

```python
return i == len(name)
```

After traversing `typed`, check whether the `i` pointer has reached the end of `name`.

If yes, return `True`; otherwise, return `False`.

## Python Solution

```python
class Solution:
    def isLongPressedName(self, name: str, typed: str) -> bool:

        i = 0
        j = 0

        while j < len(typed):

            if i < len(name) and name[i] == typed[j]:
                i += 1
                j += 1

            elif j > 0 and typed[j] == typed[j-1]:
                j += 1

            else:
                return False

        return i == len(name)
```

## Dry Run

**Input:**

```python
name = "alex"
typed = "aaleex"
```

Initially:

```text
i = 0
j = 0
```

| Step | name[i] | typed[j] | Condition | Pointer movement |
|---|---|---|---|---|
| 1 | a | a | Characters match | i++, j++ |
| 2 | l | a | Same as previous typed character | j++ |
| 3 | l | l | Characters match | i++, j++ |
| 4 | e | e | Characters match | i++, j++ |
| 5 | x | e | Same as previous typed character | j++ |
| 6 | x | x | Characters match | i++, j++ |

At the end:

```python
i = 4
j = 6
```

Now check:

```python
i == len(name)
4 == 4
```

**Output:**
```python
True
```

## Important Python Concepts

| Concept | Purpose |
|---|---|
| `len()` | Returns the length of a string |
| `name[i]` | Accesses a character using its index |
| `typed[j]` | Accesses the current typed character |
| `typed[j-1]` | Accesses the previous typed character |
| `i += 1` | Moves the name pointer forward |
| `j += 1` | Moves the typed pointer forward |
| `and` | Checks whether both conditions are true |
| `return False` | Stops when typing is invalid |

## Complexity Analysis

Let `n` be the length of `name` and `m` be the length of `typed`.

**Time Complexity: O(m)**

- We traverse the typed string only once.
- Each iteration moves the `j` pointer forward.
- Each character is processed at most once.

**Space Complexity: O(1)**

- We use only two pointer variables.
- No additional data structures are created.

## Key Takeaways

1. Use two pointers to compare two strings.
2. Maintain the original character order.
3. A long-pressed character must be a repetition of the previous typed character.
4. Move both pointers when characters match.
5. Move only the typed pointer when a valid long press occurs.
6. Finally, check whether all characters of the original name have been matched.

## Common Interview Question

**Q. Why do we use `typed[j] == typed[j-1]`?**

**Answer:** We use this condition to identify whether the current typed character is a repeated character caused by long pressing. If it matches the previous typed character, we can skip it without moving the name pointer.

**Q. Why do we check `i == len(name)` at the end?**

**Answer:** Because even if we finish traversing the typed string, some characters of the original name might still be unmatched. This condition ensures that every character of the original name has been successfully typed.
