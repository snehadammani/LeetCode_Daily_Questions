# 3894. Traffic Signal Color

## Problem Statement

You are given an integer `timer` representing the remaining time (in seconds) on a traffic signal.

The traffic signal follows these rules:

- If `timer == 0`, return `"Green"`.
- If `timer == 30`, return `"Orange"`.
- If `30 < timer <= 90`, return `"Red"`.
- Otherwise, return `"Invalid"`.

## Examples

### Example 1

**Input:**
```python
timer = 60
```

**Output:**
```python
"Red"
```

**Explanation:**

Since `60` is greater than `30` and less than or equal to `90`, the signal is `"Red"`.

### Example 2

**Input:**
```python
timer = 5
```

**Output:**
```python
"Invalid"
```

**Explanation:**

Since `5` does not satisfy any of the given conditions, the signal is `"Invalid"`.

## Approach: Conditional Statements

We use `if-elif-else` statements to check the timer value against the given conditions.

1. Check whether the timer is `0`. If true, return `"Green"`.
2. Check whether the timer is `30`. If true, return `"Orange"`.
3. Check whether the timer is between `31` and `90`. If true, return `"Red"`.
4. If none of the conditions match, return `"Invalid"`.

## Python Solution

```python
class Solution:
    def trafficSignal(self, timer: int) -> str:
        if timer == 0:
            return "Green"
        elif timer == 30:
            return "Orange"
        elif timer > 30 and timer <= 90:
            return "Red"
        else:
            return "Invalid"
```

## Complexity Analysis

- **Time Complexity:** `O(1)` – Only a fixed number of conditional checks are performed.
- **Space Complexity:** `O(1)` – No additional data structures are used.

## Key Concepts

- Conditional Statements
- If-Elif-Else
- Comparison Operators
- Basic Python Programming

## Learning Outcome

This problem helps practice conditional statements and logical operators in Python to solve simple decision-making problems.
