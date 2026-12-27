# 344. Reverse String

**Platform:** LeetCode  
**Difficulty:** Easy  
**Topics:** String, Array, Two Pointers, Slicing

## Problem Link

https://leetcode.com/problems/reverse-string/

## Problem Statement

Write a function that reverses a string. The input string is given as an array of characters `s`.

You must reverse the input array by modifying it **in-place** with `O(1)` extra memory.

The function should not return anything.

## Examples

### Example 1

**Input:**
```python
s = ["h", "e", "l", "l", "o"]
```

**Output:**
```python
["o", "l", "l", "e", "h"]
```

### Example 2

**Input:**
```python
s = ["H", "a", "n", "n", "a", "h"]
```

**Output:**
```python
["h", "a", "n", "n", "a", "H"]
```

---

## Approach 1: String Slicing

### Explanation

Python provides a slicing technique to reverse a list using `[::-1]`.

- `s[::-1]` creates a new list in reverse order.
- `s[:]` selects the entire original list.
- Assigning `s[::-1]` to `s[:]` modifies the original list in-place.

### Python Code

```python
class Solution:
    def reverseString(self, s: list[str]) -> None:
        s[:] = s[::-1]
```

### Complexity Analysis

- **Time Complexity:** `O(n)` – Reversing the list takes linear time.
- **Space Complexity:** `O(n)` – Slicing creates a temporary reversed list.

**Note:** This approach modifies the original list but does not satisfy the problem's `O(1)` extra memory requirement.

---

## Approach 2: Two Pointers

### Explanation

We use two pointers to reverse the array without creating another list.

1. Initialize `left = 0` to point to the first element.
2. Initialize `right = len(s) - 1` to point to the last element.
3. Swap the elements at the left and right positions.
4. Move the left pointer forward.
5. Move the right pointer backward.
6. Continue until both pointers meet or cross.

### Python Code

```python
class Solution:
    def reverseString(self, s: list[str]) -> None:

        left = 0
        right = len(s) - 1

        while left < right:
            s[left], s[right] = s[right], s[left]

            left += 1
            right -= 1
```

### Complexity Analysis

- **Time Complexity:** `O(n)` – Each pair of elements is swapped once.
- **Space Complexity:** `O(1)` – Only two pointer variables are used.

---

## Comparison of Both Approaches

| Criteria | Slicing | Two Pointers |
|---|---|---|
| Time Complexity | O(n) | O(n) |
| Extra Space | O(n) | O(1) |
| Modifies Original List | Yes | Yes |
| Easy to Write | Yes | Yes |
| Satisfies Problem Constraints | No | Yes |

## Key Concepts Learned

- Python List Slicing
- Reverse Indexing `[::-1]`
- In-place Array Modification
- Two Pointer Technique
- Swapping Elements
- Time and Space Complexity

## Learning Outcome

This problem helped me understand two different ways to reverse a list in Python.

The slicing approach provides a simple Python shortcut, while the two-pointer approach is more memory-efficient and satisfies the in-place `O(1)` extra space requirement.

**Preferred Approach:** Two Pointers, because it satisfies all the problem constraints.
