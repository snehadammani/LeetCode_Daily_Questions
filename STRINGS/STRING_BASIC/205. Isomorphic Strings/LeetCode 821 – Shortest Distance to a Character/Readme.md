# LeetCode 821 – Shortest Distance to a Character

**Difficulty:** Easy  
**Topics:** String, Array, Two Pointers  
**Language:** Python

## Problem Description

Given a string `s` and a character `c` that occurs in the string, return an array of integers where each element represents the shortest distance from the current index to the closest occurrence of character `c`.

The distance between two indices `i` and `j` is calculated using the absolute difference:

`abs(i - j)`

### Important Conditions

- The character `c` is guaranteed to be present in the string.
- The answer array must have the same length as the input string.
- Every position must contain the minimum distance to the nearest occurrence of `c`.

## Approach 1: Brute Force

For every index in the string:

1. Initialize the minimum distance as infinity.
2. Check every other index in the string.
3. If the character at that index matches `c`, calculate the distance.
4. Update the minimum distance.
5. Append the minimum distance to the answer array.

### Python Solution

```python
class Solution:
    def shortestToChar(self, s: str, c: str) -> List[int]:

        answer = []

        for i in range(len(s)):

            min_distance = float('inf')

            for j in range(len(s)):

                if s[j] == c:

                    distance = abs(i - j)

                    min_distance = min(min_distance, distance)

            answer.append(min_distance)

        return answer
```

### Complexity Analysis

- **Time Complexity:** O(n²) – Nested loops check every index against every other index.
- **Space Complexity:** O(n) – The answer array stores n distances.

## Approach 2: Two-Pass Traversal (Optimized)

We can optimize the solution using two traversals of the string.

The closest occurrence of character `c` can be either on the left or on the right.

Therefore, we calculate distances in two directions.

### Step 1: Initialize the Answer Array

```python
n = len(s)

answer = [n] * n
```

Initialize the answer array with `n`, which acts as a placeholder larger than any valid distance.

### Step 2: Left-to-Right Traversal

```python
prev = -n

for i in range(n):

    if s[i] == c:
        prev = i

    answer[i] = i - prev
```

- `prev` stores the previous occurrence of character `c`.
- When we find `c`, update `prev` with the current index.
- Calculate the distance from the current index to the previous occurrence.

This pass finds the nearest occurrence on the left side.

### Step 3: Right-to-Left Traversal

```python
next_pos = 2 * n

for i in range(n - 1, -1, -1):

    if s[i] == c:
        next_pos = i

    answer[i] = min(answer[i], next_pos - i)
```

- `next_pos` stores the next occurrence of character `c` from the right.
- Traverse the string backwards.
- Calculate the distance to the next occurrence.
- Compare it with the distance calculated in the first pass.
- Store the smaller distance.

### Step 4: Return the Answer

```python
return answer
```

Return the array containing the shortest distance for every index.

## Optimized Python Solution

```python
class Solution:
    def shortestToChar(self, s: str, c: str) -> List[int]:

        n = len(s)

        answer = [n] * n

        # First pass: Left to Right
        prev = -n

        for i in range(n):

            if s[i] == c:
                prev = i

            answer[i] = i - prev

        # Second pass: Right to Left
        next_pos = 2 * n

        for i in range(n - 1, -1, -1):

            if s[i] == c:
                next_pos = i

            answer[i] = min(answer[i], next_pos - i)

        return answer
```

## Example 1

**Input:**

```python
s = "loveleetcode"
c = "e"
```

**Output:**

```python
[3, 2, 1, 0, 1, 0, 0, 1, 2, 2, 1, 0]
```

**Explanation:**

The character `e` occurs at indices 3, 5, 6 and 11.

For each index, we calculate the distance to its nearest occurrence of `e`.

For example:

- Index 0: Distance = |0 - 3| = 3.
- Index 4: Distance = min(|4 - 3|, |4 - 5|) = 1.
- Index 9: Distance = |9 - 11| = 2.

Therefore, the final answer is:

`[3, 2, 1, 0, 1, 0, 0, 1, 2, 2, 1, 0]`

## Example 2

**Input:**

```python
s = "aaab"
c = "b"
```

**Output:**

```python
[3, 2, 1, 0]
```

**Explanation:**

The character `b` occurs at index 3.

The distances are:

- Index 0 → 3
- Index 1 → 2
- Index 2 → 1
- Index 3 → 0

## Complexity Analysis

Let `n` be the length of the string.

| Operation | Time Complexity |
|---|---|
| Initialize answer array | O(n) |
| Left-to-right traversal | O(n) |
| Right-to-left traversal | O(n) |

**Overall Time Complexity: O(n)**

We traverse the string twice, and each traversal takes O(n) time.

**Space Complexity: O(n)**

We use an answer array of size n. The additional auxiliary space, excluding the answer array, is O(1).

## Important Python Concepts Used

| Concept | Purpose |
|---|---|
| `len()` | Finds the length of the string |
| `range()` | Traverses indices |
| `range(n-1, -1, -1)` | Traverses backwards |
| `float('inf')` | Represents infinity in brute force |
| `abs()` | Calculates absolute distance |
| `min()` | Finds the smaller distance |
| `prev` | Tracks the previous occurrence of c |
| `next_pos` | Tracks the next occurrence of c |

## Key Takeaways

1. The nearest occurrence of a character can be on either side.
2. Brute force checks every index against every other index.
3. Two directional traversals help optimize the solution.
4. The first traversal calculates distances from the left.
5. The second traversal calculates distances from the right.
6. The `min()` function selects the shortest distance.

### Pattern to Remember

**Initialize → Left-to-Right Traversal → Right-to-Left Traversal → Find Minimum → Return Answer**

---

**LeetCode Problem:** [821. Shortest Distance to a Character](https://leetcode.com/problems/shortest-distance-to-a-character/)
