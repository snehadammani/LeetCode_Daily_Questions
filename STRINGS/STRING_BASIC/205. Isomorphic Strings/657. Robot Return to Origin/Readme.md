# 657. Robot Return to Origin

## Problem Statement

A robot starts at position `(0, 0)` on a 2D plane.

Given a string `moves` representing the robot's movements, determine whether the robot returns to its starting position after completing all moves.

The robot can move in four directions:

- `U` – Up
- `D` – Down
- `L` – Left
- `R` – Right

Return `True` if the robot returns to the origin; otherwise, return `False`.

## Approach: Using String Count()

1. Count the number of `U` (Up) movements.
2. Count the number of `D` (Down) movements.
3. Count the number of `L` (Left) movements.
4. Count the number of `R` (Right) movements.
5. Check whether the number of Up and Down movements is equal.
6. Check whether the number of Left and Right movements is equal.
7. If both conditions are true, return `True`. Otherwise, return `False`.

## Python Code

```python
class Solution:
    def judgeCircle(self, moves: str) -> bool:

        up = moves.count('U')
        down = moves.count('D')
        left = moves.count('L')
        right = moves.count('R')

        if up == down and left == right:
            return True

        return False
```

## Example 1

**Input:**
```python
moves = "UD"
```

**Output:**
```python
True
```

**Explanation:**

- The robot moves Up once.
- The robot moves Down once.

Both movements cancel each other, so the robot returns to the origin `(0, 0)`.

## Example 2

**Input:**
```python
moves = "LL"
```

**Output:**
```python
False
```

**Explanation:**

The robot moves Left twice and never moves Right.

Therefore, it does not return to the origin.

## Example 3

**Input:**
```python
moves = "UDLR"
```

**Output:**
```python
True
```

**Explanation:**

- Up = 1, Down = 1
- Left = 1, Right = 1

All opposite movements cancel each other, so the robot returns to the origin.

## Complexity Analysis

Let `n` be the length of the moves string.

- **Time Complexity:** O(n) – The four `count()` operations traverse the string.
- **Space Complexity:** O(1) – Only a fixed number of variables are used.

## Important Python Concepts

| Concept | Explanation |
|---|---|
| `count()` | Counts the occurrences of a character in a string |
| `==` | Checks whether two values are equal |
| `and` | Checks whether both conditions are true |
| `return True` | Returns True when the robot reaches the origin |
| `return False` | Returns False when the robot does not reach the origin |

## Key Concepts

- String Manipulation
- String Counting
- Conditional Statements
- Logical Operators
- Basic Mathematics

## Conclusion

This problem can be solved using Python's `count()` function.

The main idea is that opposite movements cancel each other:

- Up (U) cancels Down (D).
- Left (L) cancels Right (R).

If the number of opposite movements is equal, the robot returns to its original position `(0, 0)`.
