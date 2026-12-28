# 434. Number of Segments in a String

## Problem Statement

Given a string `s`, return the number of segments in the string.

A **segment** is defined as a contiguous sequence of non-space characters.

In simple words, count the number of words present in the given string.

## Example 1

**Input:**
```python
s = "Hello, my name is John"
```

**Output:**
```text
5
```

**Explanation:**

The five segments are:

```python
["Hello,", "my", "name", "is", "John"]
```

## Example 2

**Input:**
```python
s = "Hello"
```

**Output:**
```text
1
```

## Approach: Using Python split() Function

### Explanation

1. Use the `split()` function to divide the string into individual words.
2. The `split()` function automatically handles multiple spaces and removes leading and trailing whitespace.
3. Use the `len()` function to count the number of words.
4. Return the total count.

### Python Code

```python
class Solution:
    def countSegments(self, s: str) -> int:
        s = s.split()
        return len(s)
```

### Short Python Solution

```python
class Solution:
    def countSegments(self, s: str) -> int:
        return len(s.split())
```

## Dry Run

**Input:**
```python
s = "Hello, my name is John"
```

**Step 1: Split the string**

```python
s = s.split()
```

Result:

```python
['Hello,', 'my', 'name', 'is', 'John']
```

**Step 2: Count the elements**

```python
len(s)
```

Result:

```text
5
```

**Final Output:**
```text
5
```

## Complexity Analysis

Let `n` be the length of the input string.

- **Time Complexity:** O(n), because the split operation traverses the string.
- **Space Complexity:** O(n), because split creates a list containing the segments.

## Important Python Concepts Learned

- String Manipulation
- `split()` Function
- `len()` Function
- List Operations
- String Traversal
- Handling Multiple Spaces

## Key Takeaways

1. The `split()` function separates a string into individual words.
2. Calling `split()` without an argument handles multiple spaces automatically.
3. The `len()` function counts the number of segments.
4. There is no need to use `list()` because `split()` already returns a list.

## Problem Link

[LeetCode 434 – Number of Segments in a String](https://leetcode.com/problems/number-of-segments-in-a-string/)

## Conclusion

This is an easy string manipulation problem that demonstrates how Python's built-in `split()` and `len()` functions can be used together to count words efficiently.
