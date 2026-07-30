# Minimum Number of Pushes to Type Word I

## Problem Statement

You are given a string `word` consisting of **distinct lowercase English letters**.

A telephone keypad contains **8 usable keys (2 to 9)**, and each key can be assigned any number of distinct letters. The first letter assigned to a key requires **1 push**, the second requires **2 pushes**, the third requires **3 pushes**, and so on.

Your task is to remap the letters to the keys such that the total number of pushes required to type the given word is minimized.

Return the minimum number of pushes needed.

---

## Examples

### Example 1

**Input**

```text
word = "abcde"
```

**Output**

```text
5
```

**Explanation**

Since there are 8 available keys, each of the five letters can be placed as the first letter on a different key.

```
a → 1 push
b → 1 push
c → 1 push
d → 1 push
e → 1 push
```

Total pushes = **5**

---

### Example 2

**Input**

```text
word = "xycdefghij"
```

**Output**

```text
12
```

**Explanation**

The first 8 letters require one push each, while the remaining 2 letters require two pushes each.

```
8 × 1 + 2 × 2 = 12
```

---

## Approach

There are **8 available keys (2 to 9)**.

To minimize the total number of pushes:

- Assign the first **8 letters** as the first character on each key (1 push each).
- Assign the next **8 letters** as the second character on each key (2 pushes each).
- Assign the next **8 letters** as the third character on each key (3 pushes each).
- Continue similarly if needed.

Since all letters in the word are distinct, only the length of the word matters.

For the `i-th` letter (0-indexed), the required pushes are:

```text
(i // 8) + 1
```

Sum this value for every character in the word.

---

## Algorithm

1. Initialize the answer as `0`.
2. Traverse every character in the word.
3. For each position `i`, calculate the required pushes as:

   ```
   (i // 8) + 1
   ```

4. Add the value to the answer.
5. Return the final answer.

---

## Complexity Analysis

- **Time Complexity:** `O(n)`
- **Space Complexity:** `O(1)`

where `n` is the length of the word.

---

## Python Solution

```python
class Solution(object):
    def minimumPushes(self, word):
        """
        :type word: str
        :rtype: int
        """
        ans = 0

        for i in range(len(word)):
            ans += (i // 8) + 1

        return ans
```

---

## Key Concepts

- Greedy Algorithm
- Simulation
- Mathematical Observation

---

## Takeaways

- Since there are exactly **8 usable keys**, every group of **8 letters** shares the same push count.
- The first 8 letters cost **1 push**, the next 8 cost **2 pushes**, and so on.
- Because every character in the input is distinct, the arrangement depends only on the number of letters, not on their order.
- This greedy observation leads to an optimal **O(n)** solution with constant extra space.
```
