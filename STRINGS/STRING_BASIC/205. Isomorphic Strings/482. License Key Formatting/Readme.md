# LeetCode 482 – License Key Formatting

## Problem Link
[License Key Formatting – LeetCode 482](https://leetcode.com/problems/license-key-formatting/)

## Problem Description
You are given a license key string `s` containing alphanumeric characters and dashes (`-`), and an integer `k`.

The string must be reformatted by:
1. Removing all existing dashes.
2. Converting all lowercase letters into uppercase.
3. Dividing the characters into groups of length `k`.
4. The first group can contain fewer than `k` characters, but it must contain at least one character if the string is not empty.
5. Groups must be separated by a dash (`-`).

## Python Solution

```python
class Solution:
    def licenseKeyFormatting(self, s: str, k: int) -> str:
        s = s.replace("-", "").upper()

        first = len(s) % k
        result = []

        if first:
            result.append(s[:first])

        for i in range(first, len(s), k):
            result.append(s[i:i+k])

        return "-".join(result)
```

## Approach: String Manipulation and Slicing

**Step 1: Remove dashes and convert to uppercase**

```python
s = s.replace("-", "").upper()
```

- `replace("-", "")` removes all dashes.
- `upper()` converts lowercase letters into uppercase.

**Step 2: Calculate the first group size**

```python
first = len(s) % k
```

The modulo operator (`%`) gives the remainder. This tells us how many characters should be in the first group.

**Step 3: Add the first group**

```python
if first:
    result.append(s[:first])
```

If the remainder is not zero, add the shorter first group.

**Step 4: Create the remaining groups**

```python
for i in range(first, len(s), k):
    result.append(s[i:i+k])
```

- `range(first, len(s), k)` moves forward by `k` positions.
- `s[i:i+k]` extracts `k` characters from the string.
- `append()` adds each group to the result list.

**Step 5: Join groups using dashes**

```python
return "-".join(result)
```

This combines all groups with a dash between them.

## Example Dry Run

**Input:**

```python
s = "2-5g-3-J"
k = 2
```

After removing dashes and converting to uppercase:

```text
s = "25G3J"
```

Calculate the first group size:

```text
len(s) = 5
first = 5 % 2 = 1
```

First group:

```text
"2"
```

Remaining loop:

```python
for i in range(1, 5, 2):
```

| Iteration | i | s[i:i+k] |
|---|---:|---|
| 1 | 1 | 5G |
| 2 | 3 | 3J |

Result list:

```python
["2", "5G", "3J"]
```

Final output:

```text
"2-5G-3J"
```

## Important Python Concepts Used

- `replace()` – Removes existing dashes.
- `upper()` – Converts characters to uppercase.
- `%` – Finds the remainder.
- `range(start, stop, step)` – Generates index positions.
- String slicing – Extracts a part of a string.
- `append()` – Adds an element to a list.
- `join()` – Combines list elements into a string.

## Complexity Analysis

- **Time Complexity:** O(n), where n is the length of the input string.
- **Space Complexity:** O(n), for the cleaned string and result list.

## Key Learning

Remember this loop pattern:

```python
for i in range(0, len(s), k):
    print(s[i:i+k])
```

It is useful whenever you need to divide a string into groups of size `k`.
