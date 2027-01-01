# 278. First Bad Version

**Difficulty:** Easy  
**Topic:** Binary Search  
**Platform:** LeetCode  
**Problem Link:** https://leetcode.com/problems/first-bad-version/

## Problem Statement

You are given `n` versions of a product, numbered from `1` to `n`.

One version is the first bad version. Since every version is developed based on the previous version, all versions after the first bad version will also be bad.

You are given an API:

```python
isBadVersion(version)
```

It returns:
- `True` if the version is bad.
- `False` if the version is good.

Find the first bad version while minimizing the number of API calls.

## Example 1

**Input:**
```python
n = 5
bad = 4
```

**Output:**
```python
4
```

**Explanation:**

Versions 1, 2 and 3 are good, while versions 4 and 5 are bad.

Therefore, the first bad version is `4`.

## Example 2

**Input:**
```python
n = 1
bad = 1
```

**Output:**
```python
1
```

## Approach: Binary Search

### Why Binary Search?

We use Binary Search because the versions follow a **monotonic pattern**.

For example:

```text
Version:  1  2  3  4  5  6  7
Status:   G  G  G  B  B  B  B
```

Here:
- All versions before the first bad version are good.
- The first bad version and all versions after it are bad.

Instead of checking every version one by one, we eliminate half of the search space in every iteration.

### Algorithm

1. Initialize `left = 1` and `right = n`.
2. Calculate the middle index using:

   `mid = left + (right - left) // 2`

3. Check whether the middle version is bad.
4. If the middle version is bad:
   - Move `right = mid`.
   - The first bad version may be at mid or before it.
5. If the middle version is good:
   - Move `left = mid + 1`.
   - The first bad version must be after mid.
6. Continue until `left == right`.
7. Return `left`.

## Python Solution

```python
# The isBadVersion API is already defined.

class Solution:
    def firstBadVersion(self, n: int) -> int:

        left = 1
        right = n

        while left < right:

            mid = left + (right - left) // 2

            if isBadVersion(mid):
                right = mid

            else:
                left = mid + 1

        return left
```

## Dry Run

**Input:**
```python
n = 5
First Bad Version = 4
```

| Step | Left | Right | Mid | API Result |
|---|---:|---:|---:|---|
| 1 | 1 | 5 | 3 | False |
| 2 | 4 | 5 | 4 | True |

After the second iteration:

```python
left = 4
right = 4
```

Therefore:

**Output: 4**

## Complexity Analysis

**Time Complexity: O(log n)**

In every iteration, Binary Search eliminates approximately half of the remaining versions. Therefore, the number of API calls is logarithmic.

**Space Complexity: O(1)**

We use only three variables: `left`, `right` and `mid`. No additional data structure is required.

## Important Concepts Learned

1. Binary Search
2. Monotonic Properties
3. Finding the First Occurrence
4. Boundary Search
5. Optimizing API Calls

## Key Takeaway

Whenever a problem has an ordered search space and a monotonic condition such as:

```text
Good → Good → Good → Bad → Bad → Bad
```

Think about applying Binary Search to find the boundary efficiently.

**Remember:**
- If `mid` is bad → `right = mid`
- If `mid` is good → `left = mid + 1`

The final answer is `left`.
