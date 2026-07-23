# 3513. Number of Unique XOR Triplets I

**Difficulty:** Medium
**Link:** [LeetCode - Number of Unique XOR Triplets I](https://leetcode.com/problems/number-of-unique-xor-triplets-i/)

## Problem Statement

You are given an integer array `nums` of length `n`, where `nums` is a **permutation** of the numbers in the range `[1, n]`.

A **XOR triplet** is defined as the XOR of three elements `nums[i] XOR nums[j] XOR nums[k]` where `i <= j <= k`.

Return the number of **unique** XOR triplet values from all possible triplets `(i, j, k)`.

## Examples

### Example 1
```
Input:  nums = [1,2]
Output: 2
```
**Explanation:**

| (i, j, k) | Computation | Result |
|---|---|---|
| (0, 0, 0) | 1 XOR 1 XOR 1 | 1 |
| (0, 0, 1) | 1 XOR 1 XOR 2 | 2 |
| (0, 1, 1) | 1 XOR 2 XOR 2 | 1 |
| (1, 1, 1) | 2 XOR 2 XOR 2 | 2 |

Unique XOR values: `{1, 2}` → Output: `2`

### Example 2
```
Input:  nums = [3,1,2]
Output: 4
```
**Explanation:** Among the possible triplets:

| (i, j, k) | Computation | Result |
|---|---|---|
| (0, 0, 0) | 3 XOR 3 XOR 3 | 3 |
| (0, 0, 1) | 3 XOR 3 XOR 1 | 1 |
| (0, 0, 2) | 3 XOR 3 XOR 2 | 2 |
| (0, 1, 2) | 3 XOR 1 XOR 2 | 0 |

Unique XOR values: `{0, 1, 2, 3}` → Output: `4`

## Constraints
- `1 <= n == nums.length <= 10^5`
- `1 <= nums[i] <= n`
- `nums` is a permutation of integers from `1` to `n`.

## Approach

Since indices only need to satisfy `i <= j <= k` (not strict inequality), the chosen values are **allowed to repeat**. This naturally splits all triplets into two cases:

### Case A — Indices not all distinct
If two of the three indices coincide, those two values XOR to `0` and cancel out, leaving just a **single element** value. So this case only ever produces values already present in `nums`, i.e. `{1, 2, ..., n}`.

### Case B — All three indices distinct (`i < j < k`)
This produces `a XOR b XOR c` for three genuinely different values `a, b, c` drawn from `1..n`.

The final answer is the **union** of the values reachable in Case A and Case B.

### Bounding Case B
Let `b = n.bit_length()` (number of bits needed to represent `n`), and `limit = (1 << b) - 1`.

Every value in `1..n` fits within `b` bits, so any XOR combination of such values is also strictly less than `2^b`, i.e. `<= limit`. This gives an upper bound on Case B.

### Case B achieves every value up to the bound
For `n >= 3`, it can be shown (and verified by brute force on small cases) that **every** integer in `[0, limit]` is achievable as the XOR of some 3 distinct values from `1..n`. There are always enough "independent" values available in the permutation to construct any target pattern of bits.

### Combining the cases
Since `limit >= n` always holds, the single-value set `{1, ..., n}` from Case A is already contained within `[0, limit]`. So for `n >= 3`:

```
answer = limit + 1 = 2^b = 1 << n.bit_length()
```

### Edge Cases
Distinct triplets cannot be formed when `n < 3`, so these are handled separately:
- `n == 1` → only possible triplet is `(0, 0, 0)` → answer is `1`
- `n == 2` → only single-value results are reachable → answer is `2`

### Verifying against the examples
- `n = 2` → answer `2` (matches Example 1)
- `n = 3` → `bit_length(3) = 2` → `1 << 2 = 4` (matches Example 2)

## Solution (Python)

```python
class Solution(object):
    def uniqueXorTriplets(self, nums):
        """
        :type nums: List[int]
        :rtype: int
        """
        n = len(nums)
        if n == 1:
            return 1
        if n == 2:
            return 2
        return 1 << n.bit_length()
```

## Complexity Analysis

| Metric | Complexity |
|---|---|
| Time Complexity | O(1) — depends only on `n = len(nums)`, no iteration over `nums` needed |
| Space Complexity | O(1) |

## Sample Runs

```
Input:  nums = [1, 2]        Output: 2
Input:  nums = [3, 1, 2]     Output: 4
Input:  nums = [1]           Output: 1
Input:  nums = [4, 2, 1, 3]  Output: 8   (n=4, bit_length=3, 1<<3=8)
```
