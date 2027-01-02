# 844. Backspace String Compare

**Difficulty:** Easy  
**Topics:** String, Stack, Two Pointers

## Problem Statement

Given two strings `s` and `t`, return `True` if both strings are equal after applying all backspace operations.

The character `#` represents a backspace, which removes the previous character.

If the text is empty, applying a backspace does nothing.

## Examples

### Example 1

**Input:**
```python
s = "ab#c"
t = "ad#c"
```

**Output:**
```python
True
```

**Explanation:**

- `s = "ab#c"` becomes `"ac"`.
- `t = "ad#c"` becomes `"ac"`.

Both strings are equal.

### Example 2

**Input:**
```python
s = "ab##"
t = "c#d#"
```

**Output:**
```python
True
```

**Explanation:**

Both strings become empty after applying backspaces.

### Example 3

**Input:**
```python
s = "a#c"
t = "b"
```

**Output:**
```python
False
```

**Explanation:**

- `s` becomes `"c"`.
- `t` remains `"b"`.

Both strings are different.

## Approach: Stack

We use a stack to simulate the behavior of a text editor.

A stack follows the **LIFO (Last In, First Out)** principle.

### Algorithm

1. Create an empty stack.
2. Traverse each character of the string.
3. If the character is not `#`, append it to the stack.
4. If the character is `#` and the stack is not empty, remove the last character using `pop()`.
5. Repeat the same process for both strings.
6. Compare the final stacks.
7. Return `True` if both stacks are equal; otherwise, return `False`.

## Python Solution

```python
class Solution:
    def backspaceCompare(self, s: str, t: str) -> bool:

        def build(string):

            stack = []

            for char in string:

                if char != '#':
                    stack.append(char)

                elif stack:
                    stack.pop()

            return stack

        return build(s) == build(t)
```

## Dry Run

**Input:**
```python
s = "ab#c"
t = "ad#c"
```

| Character | Stack S | Stack T |
|---|---|---|
| a | a | a |
| b / d | ab | ad |
| # | a | a |
| c | ac | ac |

**Final comparison:**

```python
['a', 'c'] == ['a', 'c']
```

**Output:**
```python
True
```

## Complexity Analysis

Let:
- n = length of string `s`.
- m = length of string `t`.

**Time Complexity: O(n + m)**

- We traverse both strings once.
- Each character is pushed or popped at most once.
- Comparing the final stacks takes linear time in the resulting string lengths.

**Space Complexity: O(n + m)**

- We use two stacks to store the processed characters.
- In the worst case, both strings contain no backspaces.

## Important Concepts Learned

- Stack data structure
- LIFO (Last In, First Out)
- String traversal
- Python `append()` and `pop()`
- Conditional statements
- Handling empty stacks
- Comparing processed strings

## Key Takeaways

1. Original string lengths cannot determine whether two strings are equal after backspaces.
2. A stack is useful for undoing or removing the most recently added character.
3. Always check whether the stack is empty before performing `pop()`.
4. Process both strings independently before comparing their final results.

## LeetCode Link

[844. Backspace String Compare](https://leetcode.com/problems/backspace-string-compare/)

**Follow-up:** Solve the problem using two pointers in O(n + m) time and O(1) extra space.
