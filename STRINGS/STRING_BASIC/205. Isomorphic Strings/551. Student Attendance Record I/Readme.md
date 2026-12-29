# 551. Student Attendance Record I

**Difficulty:** Easy  
**Topics:** String, Counting

## Problem Description

You are given a string `s` representing a student's attendance record.

The string contains three characters:

- `A` – Absent
- `L` – Late
- `P` – Present

A student is eligible for an attendance award if both conditions are satisfied:

1. The student has fewer than 2 absences in total.
2. The student is never late for 3 or more consecutive days.

Return `True` if the student is eligible; otherwise, return `False`.

## Example 1

**Input:**
```python
s = "PPALLP"
```

**Output:**
```python
True
```

**Explanation:**

- Number of absences (`A`) = 1.
- Three consecutive late days (`LLL`) do not exist.
- Both conditions are satisfied.

## Example 2

**Input:**
```python
s = "PPALLL"
```

**Output:**
```python
False
```

**Explanation:**

- Number of absences (`A`) = 1.
- Three consecutive late days (`LLL`) exist.
- The second condition is not satisfied.

## Python Solution

```python
class Solution:
    def checkRecord(self, s: str) -> bool:
        return s.count('A') < 2 and 'LLL' not in s
```

## Approach

We solve this problem using Python's built-in string methods and the logical AND operator.

**Step 1: Count absences**

```python
s.count('A') < 2
```

- `count('A')` counts the total number of absent days.
- `< 2` checks whether the student has fewer than two absences.
- The condition is True only when there are 0 or 1 absences.

**Step 2: Check consecutive late days**

```python
'LLL' not in s
```

- Checks whether three consecutive `L` characters are absent.
- If `LLL` exists, the condition returns False.
- Otherwise, it returns True.

**Step 3: Combine both conditions**

```python
condition1 and condition2
```

The AND operator returns True only when both conditions are satisfied.

## Dry Run

**Input:**
```python
s = "PPALLP"
```

| Condition | Evaluation | Result |
|---|---|---|
| Fewer than 2 absences | `1 < 2` | True |
| No 3 consecutive L | `'LLL' not in s` | True |
| Final result | `True and True` | True |

**Final Output:**
```python
True
```

## Important Python Concepts

| Concept | Meaning |
|---|---|
| `count('A')` | Counts occurrences of A |
| `< 2` | Checks whether the count is less than 2 |
| `'LLL' in s` | Checks whether LLL exists |
| `'LLL' not in s` | Checks whether LLL does not exist |
| `and` | Both conditions must be True |
| `return` | Returns the final result |

## Complexity Analysis

**Time Complexity:** O(n)

- `count('A')` takes O(n) time.
- Checking `'LLL' not in s` takes O(n) time.
- Overall time complexity is O(n).

**Space Complexity:** O(1)

- No additional data structures are used.
- Only a constant amount of extra space is required.

## Key Takeaway

This problem can be solved using two simple conditions:

1. `s.count('A') < 2`
2. `'LLL' not in s`

Combine both conditions using the `and` operator.

**LeetCode Problem:** [551. Student Attendance Record I](https://leetcode.com/problems/student-attendance-record-i/)
