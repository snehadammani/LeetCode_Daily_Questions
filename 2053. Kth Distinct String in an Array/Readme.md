# 2053. Kth Distinct String in an Array

## Problem Statement

Given an array of strings `arr` and an integer `k`, return the kth distinct string present in the array.

A distinct string is a string that appears **exactly once** in the array.

The strings must be considered in their original order.

If there are fewer than `k` distinct strings, return an empty string `""`.

## Approach: Dictionary (HashMap)

1. Create an empty dictionary `freq` to store the frequency of each string.
2. Traverse the array and count the occurrences of every string.
3. Traverse the original array again to maintain the original order.
4. Check whether the frequency of the current string is equal to 1.
5. If it is distinct, decrease `k` by 1.
6. When `k` becomes 0, return the current string.
7. If no kth distinct string is found, return `""`.

## Python Code

```python
class Solution:
    def kthDistinct(self, arr: List[str], k: int) -> str:
        freq = {}

        for s in arr:
            freq[s] = freq.get(s, 0) + 1

        for s in arr:
            if freq[s] == 1:
                k -= 1

                if k == 0:
                    return s

        return ""
```

## Example 1

**Input:**
```python
arr = ["d", "b", "c", "b", "c", "a"]
k = 2
```

**Output:**
```python
"a"
```

**Explanation:**

- `"d"` appears once.
- `"b"` appears twice.
- `"c"` appears twice.
- `"a"` appears once.

The distinct strings are `["d", "a"]`.

The 2nd distinct string is `"a"`.

## Example 2

**Input:**
```python
arr = ["aaa", "aa", "a"]
k = 1
```

**Output:**
```python
"aaa"
```

**Explanation:**

All strings appear exactly once. Therefore, the first distinct string is `"aaa"`.

## Example 3

**Input:**
```python
arr = ["a", "b", "a"]
k = 3
```

**Output:**
```python
""
```

**Explanation:**

Only `"b"` appears exactly once. Since there is no 3rd distinct string, return an empty string.

## Complexity Analysis

Let `n` be the number of strings in the array.

- **Time Complexity:** O(n) — One traversal to count frequencies and another to find the kth distinct string.
- **Space Complexity:** O(n) — The dictionary stores the frequency of each unique string.

## Key Concepts

- Dictionary / HashMap
- Frequency Counting
- Array Traversal
- Conditional Statements
- Hash Table

## Important Python Functions

- `freq.get(s, 0)` – Returns the current frequency of a string or 0 if it does not exist.
- `freq[s] = freq.get(s, 0) + 1` – Increases the frequency of a string by 1.
- `k -= 1` – Decreases k by 1 whenever a distinct string is found.

## Conclusion

This problem can be efficiently solved using a dictionary to count the frequency of each string. By traversing the original array again, we maintain the insertion order and return the kth string that appears exactly once.
