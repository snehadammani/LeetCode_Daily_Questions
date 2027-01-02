# 1796. Second Largest Digit in a String

## Problem Statement

Given an alphanumeric string `s`, return the **second-largest numerical digit** that appears in the string.

If the second-largest distinct digit does not exist, return `-1`.

An alphanumeric string consists of lowercase English letters and digits.

**LeetCode:** [1796. Second Largest Digit in a String](https://leetcode.com/problems/second-largest-digit-in-a-string/)

**Difficulty:** Easy

**Language:** Python 3

## Example 1

**Input:**
```python
s = "dfa12321afd"
```

**Output:**
```python
2
```

**Explanation:**

The digits present in the string are `[1, 2, 3, 2, 1]`.

The distinct digits are `[1, 2, 3]`.

- Largest digit = 3
- Second-largest digit = 2

Therefore, the output is `2`.

## Example 2

**Input:**
```python
s = "abc1111"
```

**Output:**
```python
-1
```

**Explanation:**

The only distinct numerical digit is `1`.

There is no second-largest distinct digit, so return `-1`.

---

## Approach: Extract Digits and Find Two Largest Distinct Numbers

### Intuition

We need to find the second-largest distinct digit from a string containing both alphabets and numbers.

Instead of sorting the digits, we can maintain two variables:

- `largest`: Stores the largest digit found so far.
- `second`: Stores the second-largest distinct digit found so far.

### Steps

1. Create an empty list called `result`.
2. Traverse the string using a `for` loop.
3. Use `isdigit()` to check whether the current character is a numerical digit.
4. Convert the digit into an integer using `int()`.
5. Append the digit to the `result` list.
6. Initialize `largest` and `second` with `-1`.
7. Traverse the extracted digits.
8. If the current digit is greater than `largest`, update `second` with the previous largest and update `largest`.
9. Otherwise, if the current digit is smaller than `largest` but greater than `second`, update `second`.
10. Return `second`.

## Python Solution

```python
class Solution:
    def secondHighest(self, s: str) -> int:

        result = []

        for i in s:
            if i.isdigit():
                result.append(int(i))

        largest = -1
        second = -1

        for i in result:

            if i > largest:
                second = largest
                largest = i

            elif i < largest and i > second:
                second = i

        return second
```

## Dry Run

**Input:**
```python
s = "dfa12321afd"
```

### Step 1: Extract Numerical Digits

Using:

```python
for i in s:
    if i.isdigit():
        result.append(int(i))
```

After extracting digits:

```python
result = [1, 2, 3, 2, 1]
```

### Step 2: Initialize Variables

```python
largest = -1
second = -1
```

### Step 3: Find the Largest and Second-Largest Digits

| Current Digit (i) | Largest | Second | Explanation |
|---|---:|---:|---|
| 1 | 1 | -1 | First largest digit |
| 2 | 2 | 1 | Previous largest becomes second |
| 3 | 3 | 2 | Previous largest becomes second |
| 2 | 3 | 2 | Duplicate digit, no update |
| 1 | 3 | 2 | Smaller digit, no update |

### Final Result

```python
return second
```

**Output:**
```python
2
```

---

## Understanding Important Python Concepts

### 1. `isdigit()`

Checks whether a character is a numerical digit.

```python
"5".isdigit()  # True
"a".isdigit()  # False
```

### 2. `int()`

Converts a numerical string into an integer.

```python
i = "7"
print(int(i))
```

Output:
```text
7
```

### 3. `append()`

Adds an element to the end of a list.

```python
result = []
result.append(1)
result.append(2)
```

Output:
```python
[1, 2]
```

### 4. Maintaining Two Largest Distinct Values

When a new largest digit is found:

```python
second = largest
largest = i
```

When a digit is smaller than the largest but greater than the second:

```python
elif i < largest and i > second:
    second = i
```

This ensures that the two variables always store the two largest distinct digits found so far.

---

## Complexity Analysis

Let `n` be the length of the input string.

| Complexity | Value | Explanation |
|---|---|---|
| Time Complexity | O(n) | Two traversals of the string/digit list |
| Space Complexity | O(n) | Extra list stores the extracted digits |

## Key Concepts Learned

- String Traversal
- `for` Loop
- `isdigit()` Method
- Type Conversion using `int()`
- Python Lists
- `append()` Method
- Conditional Statements (`if`, `elif`)
- Finding the Largest and Second-Largest Distinct Elements
- Time and Space Complexity

## Important Takeaways

1. Always distinguish between characters and numerical values.
2. Use `isdigit()` to identify digits in a string.
3. Use `int()` to convert numerical characters into integers.
4. Maintain two variables to find the largest and second-largest distinct values without sorting.
5. Handle duplicate digits carefully.
6. Return `-1` when a second-largest distinct digit does not exist.

**Final Complexity:**
- Time: O(n)
- Space: O(n)

**Pattern:** String Traversal + Two Largest Distinct Elements
