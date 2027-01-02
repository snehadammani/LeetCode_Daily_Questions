# 859. Buddy Strings

**Difficulty:** Easy  
**Topics:** String, Hash Set, Two Pointers

## Problem Statement

Given two strings `s` and `goal`, return `True` if we can swap exactly two characters in string `s` to make it equal to `goal`.

A swap means selecting two different indices and exchanging the characters at those positions.

If no such swap is possible, return `False`.

## Examples

### Example 1

**Input:**
```python
s = "ab"
goal = "ba"
```

**Output:**
```python
True
```

**Explanation:**

Swapping the characters at indices 0 and 1 changes `"ab"` into `"ba"`.

### Example 2

**Input:**
```python
s = "ab"
goal = "ab"
```

**Output:**
```python
False
```

**Explanation:**

Both strings are already equal, but swapping `a` and `b` produces `"ba"`.

There are no duplicate characters to make a swap without changing the string.

### Example 3

**Input:**
```python
s = "aa"
goal = "aa"
```

**Output:**
```python
True
```

**Explanation:**

Both characters are identical. Swapping them keeps the string unchanged.

## Approach: Mismatch Indices and Set

We use a set to identify duplicate characters and a list to store mismatched positions.

### Algorithm

1. Check whether the lengths of both strings are equal. If not, return `False`.
2. If both strings are already equal:
   - Convert the string into a set.
   - If the set length is smaller than the original string length, duplicate characters exist.
   - Return `True` if duplicates exist; otherwise, return `False`.
3. If the strings are different:
   - Create an empty list called `mismatch`.
   - Traverse both strings using a loop.
   - Store the indices where the characters are different.
4. Check whether exactly two mismatched positions exist.
   - If not, return `False`.
5. Extract the two mismatched indices.
6. Check whether exchanging the characters at these positions makes both strings equal.
7. Return the comparison result.

## Python Solution

```python
class Solution:
    def buddyStrings(self, s: str, goal: str) -> bool:

        if len(s) != len(goal):
            return False

        if s == goal:
            return len(set(s)) < len(s)

        mismatch = []

        for i in range(len(s)):

            if s[i] != goal[i]:
                mismatch.append(i)

        if len(mismatch) != 2:
            return False

        i, j = mismatch

        return s[i] == goal[j] and s[j] == goal[i]
```

## Dry Run

**Input:**
```python
s = "ab"
goal = "ba"
```

### Step 1: Check string lengths

Both strings have length 2.

### Step 2: Check whether strings are equal

```python
s == goal
```

Result: `False`.

### Step 3: Find mismatched indices

| Index | s | goal | Mismatch |
|---|---|---|---|
| 0 | a | b | Yes |
| 1 | b | a | Yes |

Mismatch list:

```python
mismatch = [0, 1]
```

### Step 4: Extract indices

```python
i, j = mismatch
```

Therefore:
```python
i = 0
j = 1
```

### Step 5: Check swapping condition

```python
s[i] == goal[j] and s[j] == goal[i]
```

```python
'a' == 'a' and 'b' == 'b'
```

Both conditions are `True`.

**Final Output:**
```python
True
```

## Complexity Analysis

Let `n` be the length of the string.

**Time Complexity: O(n)**

- Checking string lengths takes O(1).
- Creating a set takes O(n).
- Finding mismatched positions takes O(n).
- Comparing the two mismatched characters takes O(1).

Therefore, overall time complexity is O(n).

**Space Complexity: O(n)**

- The set can store up to n unique characters.
- The mismatch list can store up to n indices in the worst case.

Therefore, auxiliary space complexity is O(n).

## Important Concepts Learned

- String comparison
- Python sets
- Finding duplicate characters
- Index-based traversal
- Storing mismatched indices
- Multiple assignment
- Conditional statements
- Swapping two characters

## Key Takeaways

1. Different string lengths always mean the answer is `False`.
2. If both strings are equal, at least one duplicate character is necessary to perform a swap without changing the string.
3. If strings are different, exactly two positions must mismatch.
4. The two mismatched characters must be interchangeable.
5. One swap cannot fix more than two mismatched positions.

## LeetCode Link

[859. Buddy Strings](https://leetcode.com/problems/buddy-strings/)
