# 3842. Toggle Light Bulbs

## Problem Description

You are given an array `bulbs` containing integers between 1 and 100.

There are 100 light bulbs, and initially all bulbs are switched OFF.

For every element in the array:

- If the corresponding bulb is OFF, switch it ON.
- If the corresponding bulb is ON, switch it OFF.

Return the list of bulb numbers that are ON after processing all elements, sorted in ascending order.

## Example 1

**Input:**
```python
bulbs = [10, 30, 20, 10]
```

**Output:**
```python
[20, 30]
```

**Explanation:**

- Bulb 10 is switched ON.
- Bulb 30 is switched ON.
- Bulb 20 is switched ON.
- Bulb 10 is switched OFF.

Finally, bulbs 20 and 30 remain ON.

## Example 2

**Input:**
```python
bulbs = [100, 100]
```

**Output:**
```python
[]
```

**Explanation:**

Bulb 100 is switched ON and then OFF. Therefore, no bulbs remain ON.

## Approach: Using Set

A Python set is used to keep track of the bulbs that are currently ON.

1. Initialize an empty set.
2. Traverse each bulb in the input array.
3. If the bulb already exists in the set, remove it.
4. Otherwise, add it to the set.
5. Finally, sort the set and return the result.

## Python Solution

```python
class Solution:
    def toggleLightBulbs(self, bulbs: list[int]) -> list[int]:
        b = set()

        for i in bulbs:
            if i in b:
                b.remove(i)
            else:
                b.add(i)

        return sorted(b)
```

## Complexity Analysis

- **Time Complexity:** `O(n + k log k)` on average, where `n` is the number of input elements and `k` is the number of bulbs that remain ON.
- **Space Complexity:** `O(k)`, where `k` is the number of bulbs stored in the set.

## Key Concepts Learned

- Python Sets
- Conditional Statements (`if-else`)
- Set Operations (`add()` and `remove()`)
- Sorting using `sorted()`
- Array Traversal
- Toggle Operations
- Odd and Even Frequency

## Important Observation

A bulb's final state depends on how many times it appears in the input array:

- Even occurrences → Bulb OFF.
- Odd occurrences → Bulb ON.

This is because every occurrence toggles the bulb's state.

## Conclusion

The problem can be efficiently solved using a Python set. Each bulb is added when it is OFF and removed when it is ON.

Sorting the final set gives the required ascending order.

## Problem Link

[LeetCode – 3842. Toggle Light Bulbs](https://leetcode.com/problems/toggle-light-bulbs/)
