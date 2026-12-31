# 796. Rotate String

**Difficulty:** Easy  
**Topic:** String  
**Language:** Python

## Problem Statement

Given two strings `s` and `goal`, return `True` if `s` can become `goal` after performing some number of left rotations.

A left rotation means moving the first character of the string to the last position.

### Example

**Input:**
```python
s = "abcde"
goal = "cdeab"
```

**Output:**
```python
True
```

**Explanation:**

After rotating the string twice:

```text
abcde → bcdea → cdeab
```

The resulting string matches `goal`, so we return `True`.

## Approach 1: Using String Concatenation (Recommended)

### Python Code

```python
class Solution:
    def rotateString(self, s: str, goal: str) -> bool:

        if len(s) != len(goal):
            return False

        if goal in s + s:
            return True

        return False
```

### Explanation

**Step 1: Check the lengths**

```python
if len(s) != len(goal):
    return False
```

Both strings must have the same length to be rotations of each other.

**Step 2: Concatenate the original string**

```python
s + s
```

Joining the original string with itself creates a string containing all possible rotations.

For example:

```python
s = "abcde"

s + s = "abcdeabcde"
```

**Step 3: Check whether the goal exists**

```python
if goal in s + s:
    return True
```

The `in` operator checks whether `goal` is present inside the concatenated string.

If it exists, `goal` is a valid rotation of `s`.

**Step 4: Return False**

```python
return False
```

If the goal is not found, it is not a valid rotation.

## Dry Run

**Input:**

```python
s = "abcde"
goal = "cdeab"
```

| Step | Operation | Result |
|---|---|---|
| 1 | `len(s) == len(goal)` | True |
| 2 | `s + s` | `abcdeabcde` |
| 3 | `goal in s + s` | True |
| 4 | Return | True |

**Output:**

```python
True
```

## Approach 2: Using a Loop

### Python Code

```python
class Solution:
    def rotateString(self, s: str, goal: str) -> bool:

        for i in range(len(s)):
            s = s[1:] + s[0]

            if s == goal:
                return True

        return False
```

### Explanation

- `s[1:]` takes all characters except the first character.
- `s[0]` takes the first character.
- `+` joins both parts together.
- `if s == goal` checks whether the rotated string matches the target.

Example:

```python
s = "abcde"

s[1:] + s[0]
```

Output:

```python
"bcdea"
```

## Complexity Analysis

Let `n` be the length of the string.

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| String Concatenation | O(n) | O(n) |
| Loop Rotation | O(n²) | O(n) |

## Python Concepts Used

- String concatenation (`+`)
- String slicing (`s[1:]`)
- String indexing (`s[0]`)
- Membership operator (`in`)
- `len()` function
- Conditional statements
- For loop

## Key Takeaway

The easiest way to identify whether one string is a rotation of another is to concatenate the original string with itself.

```python
goal in s + s
```

Always check that both strings have equal lengths first.

**Remember:** Joining a string with itself contains all possible rotations of that string.
