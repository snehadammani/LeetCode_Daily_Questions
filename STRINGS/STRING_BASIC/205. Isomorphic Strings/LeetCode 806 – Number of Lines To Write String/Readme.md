# LeetCode 806 – Number of Lines To Write String

**Difficulty:** Easy  
**Topics:** Array, String, Simulation, Greedy  
**Language:** Python

## Problem Description

You are given a string `s` consisting of lowercase English letters and an array `widths` containing the pixel width of each alphabet.

Each line can contain a maximum of **100 pixels**.

Starting from the beginning of the string, write as many characters as possible on the current line without exceeding 100 pixels.

If adding the next character exceeds 100 pixels, start a new line.

Return an array containing:
- `result[0]`: Total number of lines.
- `result[1]`: Width of the last line.

## Approach: Simulation

We solve this problem by simulating the process of writing characters on different lines.

### Step 1: Initialize Variables

- `lines = 1`: Initially, we have one line.
- `current_width = 0`: Initially, the current line has zero pixels.

### Step 2: Iterate Through the String

Use a `for` loop to visit each character in the string.

### Step 3: Find the Character Index

```python
index = ord(ch) - ord('a')
```

The `ord()` function returns the ASCII/Unicode value of a character.

Subtracting `ord('a')` gives the character's index in the `widths` array.

For example:

- `a` → 0
- `b` → 1
- `c` → 2

### Step 4: Find Character Width

```python
char_width = widths[index]
```

Retrieve the pixel width of the current character.

### Step 5: Check the 100-Pixel Limit

```python
if current_width + char_width > 100:
    lines += 1
    current_width = char_width
else:
    current_width += char_width
```

- If the total width exceeds 100, start a new line and assign the current character's width to it.
- Otherwise, add the character's width to the existing line.

### Step 6: Return the Result

```python
return [lines, current_width]
```

Return the total number of lines and the width of the last line.

## Python Solution

```python
class Solution:
    def numberOfLines(self, widths: List[int], s: str) -> List[int]:

        lines = 1
        current_width = 0

        for ch in s:

            index = ord(ch) - ord('a')

            char_width = widths[index]

            if current_width + char_width > 100:
                lines += 1
                current_width = char_width

            else:
                current_width += char_width

        return [lines, current_width]
```

## Example

**Input:**

```python
widths = [10,10,10,10,10,10,10,10,10,10,
          10,10,10,10,10,10,10,10,10,10,
          10,10,10,10,10,10]

s = "abcdefghijklmnopqrstuvwxyz"
```

**Output:**

```python
[3, 60]
```

**Explanation:**

Every character requires 10 pixels.

- Line 1: `abcdefghij` → 100 pixels.
- Line 2: `klmnopqrst` → 100 pixels.
- Line 3: `uvwxyz` → 60 pixels.

Total lines = 3  
Last line width = 60 pixels.

## Complexity Analysis

Let `n` be the length of the string.

**Time Complexity: O(n)**

We traverse the string exactly once. Each character requires constant-time operations.

**Space Complexity: O(1)**

We use only a fixed number of variables (`lines`, `current_width`, `index`, and `char_width`). No additional data structure is required.

## Important Python Concepts Used

1. `for` loop – Iterates through each character.
2. `ord()` – Converts a character into its Unicode value.
3. Array indexing – Retrieves the character's width.
4. `if-else` – Checks whether the line exceeds the maximum capacity.
5. `+=` – Updates the number of lines or current width.

## Key Takeaway

This problem demonstrates **Simulation**.

Whenever a problem asks us to process elements sequentially while maintaining a fixed capacity or limit, consider using a running total and checking whether the next element can fit.

**Pattern to Remember:**

`Initialize → Iterate → Check Condition → Update → Return`

---

**LeetCode:** [806. Number of Lines To Write String](https://leetcode.com/problems/number-of-lines-to-write-string/)
