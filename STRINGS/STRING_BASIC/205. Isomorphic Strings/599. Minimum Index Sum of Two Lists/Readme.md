# 599. Minimum Index Sum of Two Lists

## Problem Statement

Given two arrays of strings `list1` and `list2`, find the common strings that have the minimum index sum.

A common string is a string that appears in both lists.

**Index Sum = Index in list1 + Index in list2**

If multiple common strings have the same minimum index sum, return all of them in any order.

## Approach: Nested Loops

1. Create an empty list `result` to store the answer.
2. Initialize `min_sum` with infinity using `float('inf')`.
3. Use the first loop to traverse `list1`.
4. Use the second loop to traverse `list2`.
5. Check whether the current strings are equal.
6. If they are equal, calculate their index sum using `i + j`.
7. If the current sum is smaller than `min_sum`, update the minimum sum and replace the result list.
8. If the current sum is equal to `min_sum`, append the string to the result list.
9. Return the result.

## Python Code

```python
class Solution:
    def findRestaurant(self, list1: List[str], list2: List[str]) -> List[str]:

        result = []
        min_sum = float('inf')

        for i in range(len(list1)):
            for j in range(len(list2)):

                if list1[i] == list2[j]:

                    total = i + j

                    if total < min_sum:
                        min_sum = total
                        result = [list1[i]]

                    elif total == min_sum:
                        result.append(list1[i])

        return result
```

## Example 1

**Input:**
```python
list1 = ["Shogun", "Tapioca Express", "Burger King", "KFC"]
list2 = ["Piatti", "The Grill at Torrey Pines",
         "Hungry Hunter Steakhouse", "Shogun"]
```

**Output:**
```python
["Shogun"]
```

**Explanation:**

"Shogun" is the only common string.

Its index sum is:

0 + 3 = 3

Therefore, the answer is `["Shogun"]`.

## Example 2

**Input:**
```python
list1 = ["Shogun", "Tapioca Express", "Burger King", "KFC"]
list2 = ["KFC", "Shogun", "Burger King"]
```

**Output:**
```python
["Shogun"]
```

**Explanation:**

The common strings and their index sums are:

- KFC = 3 + 0 = 3
- Shogun = 0 + 1 = 1
- Burger King = 2 + 2 = 4

The minimum index sum is 1.

Therefore, the answer is `["Shogun"]`.

## Example 3

**Input:**
```python
list1 = ["happy", "sad", "good"]
list2 = ["sad", "happy", "good"]
```

**Output:**
```python
["sad", "happy"]
```

**Explanation:**

The common strings and their index sums are:

- happy = 0 + 1 = 1
- sad = 1 + 0 = 1
- good = 2 + 2 = 4

Both "happy" and "sad" have the same minimum index sum.

Therefore, return both strings.

## Complexity Analysis

Let `n` be the length of `list1` and `m` be the length of `list2`.

- **Time Complexity:** O(n × m) because we compare every element of the first list with every element of the second list.
- **Space Complexity:** O(1) auxiliary space, excluding the result list.

## Important Python Concepts

| Concept | Explanation |
|---|---|
| `range(len(list1))` | Iterates through the indexes of list1 |
| `range(len(list2))` | Iterates through the indexes of list2 |
| `list1[i] == list2[j]` | Checks whether two strings are equal |
| `i + j` | Calculates the index sum |
| `float('inf')` | Represents infinity |
| `result = [list1[i]]` | Replaces the previous result |
| `result.append()` | Adds another matching string |

## Key Concepts

- Nested Loops
- Array Traversal
- String Comparison
- Minimum Value
- Conditional Statements
- List Operations

## Conclusion

This problem can be solved using nested loops by comparing every string in both lists.

Whenever a common string is found, calculate its index sum and compare it with the current minimum sum.

If the sum is smaller, update the result. If the sum is equal, append the string.

This approach is beginner-friendly and helps understand nested loops, index positions, and minimum-value comparison.
