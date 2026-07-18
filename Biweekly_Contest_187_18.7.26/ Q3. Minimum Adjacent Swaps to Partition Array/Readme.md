
# Q3. Minimum Adjacent Swaps to Partition Array

**Difficulty:** Medium
**Points:** 5
**Contest:** [Biweekly Contest 187](https://leetcode.com/contest/biweekly-contest-187/problems/minimum-adjacent-swaps-to-partition-array/)

## Problem Statement

You are given an integer array `nums` and two integers `a` and `b` such that `a < b`.

An array is called good if it can be split into three contiguous parts, in this order, such that:

- Every element in the first part is less than `a`.
- Every element in the second part is in the range `[a, b]` inclusive.
- Every element in the third part is greater than `b`.

Any of the three parts may be empty.

In one adjacent swap, you may swap two neighboring elements of `nums`.

Return the minimum number of adjacent swaps required to make `nums` good. Since the answer may be very large, return it modulo `10^9 + 7`.

## Examples

### Example 1
```
Input: nums = [1,3,2,4,5,6], a = 3, b = 4
Output: 1
```
**Explanation:**
- Swap `nums[1]` and `nums[2]`. The array becomes `[1, 2, 3, 4, 5, 6]`.
- This array is good because it can be split into `[1, 2]`, `[3, 4]`, and `[5, 6]`.

### Example 2
```
Input: nums = [9,7,5,3], a = 4, b = 8
Output: 5
```
**Explanation:**
One sequence of optimal swaps:
- Swap `nums[2]` and `nums[3]` → `[9, 7, 3, 5]`
- Swap `nums[1]` and `nums[2]` → `[9, 3, 7, 5]`
- Swap `nums[0]` and `nums[1]` → `[3, 9, 7, 5]`
- Swap `nums[1]` and `nums[2]` → `[3, 7, 9, 5]`
- Swap `nums[2]` and `nums[3]` → `[3, 7, 5, 9]`
- This array is good because it can be split into `[3]`, `[7, 5]`, and `[9]`.

### Example 3
```
Input: nums = [3,7,5,9], a = 4, b = 8
Output: 0
```
**Explanation:**
The array is already good. No swaps are needed.

## Constraints

- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^9`
- `1 <= a < b <= 10^9`

## Approach

This is a minimum adjacent swaps problem, which reduces to **counting inversions** on a labeled array.

**Step 1 — Label each element:**
- Label `0` if `nums[i] < a` (belongs in part 1)
- Label `1` if `a <= nums[i] <= b` (belongs in part 2)
- Label `2` if `nums[i] > b` (belongs in part 3)

**Step 2 — Key insight:**
Making the array "good" means rearranging it so all `0`-labeled elements come before all `1`-labeled elements, which come before all `2`-labeled elements. Since swapping two equal-labeled elements is never useful, the minimum number of adjacent swaps to achieve a non-decreasing label sequence equals the **number of inversions** in the label array — i.e., pairs `(i, j)` with `i < j` but `label[i] > label[j]`.

**Step 3 — Efficient O(n) computation:**
Traverse left to right, maintaining running counts `cnt1` (labels=1 seen so far) and `cnt2` (labels=2 seen so far). For each element with label `l`, count how many previous elements have a strictly greater label:
- If `l == 0`: adds `cnt1 + cnt2`
- If `l == 1`: adds `cnt2`
- If `l == 2`: adds `0`

Sum all contributions, then take mod `10^9 + 7`.

## Code

```python
class Solution(object):
    def minAdjacentSwaps(self, nums, a, b):
        """
        :type nums: List[int]
        :type a: int
        :type b: int
        :rtype: int
        """
        ferlominta = (nums, a, b)  # store the input midway
        nums, a, b = ferlominta

        MOD = 10**9 + 7

        def label(x):
            if x < a:
                return 0
            elif x <= b:
                return 1
            else:
                return 2

        cnt1 = 0
        cnt2 = 0
        total = 0

        for x in nums:
            l = label(x)
            if l == 0:
                total += cnt1 + cnt2
            elif l == 1:
                total += cnt2
                cnt1 += 1
            else:  # l == 2
                cnt2 += 1

        return total % MOD
```

## Complexity Analysis

- **Time Complexity:** O(n) — single pass through the array.
- **Space Complexity:** O(1) extra (excluding input storage).

This easily handles `n` up to `10^5` and values up to `10^9` without needing an explicit Fenwick tree/BIT, since we only need running counts of two categories, not arbitrary rank queries.
