
# Q2. Maximum Value of an Alternating Sequence

**Difficulty:** Medium
**Points:** 4
**Contest:** [Biweekly Contest 187](https://leetcode.com/contest/biweekly-contest-187/problems/maximum-value-of-an-alternating-sequence/)

## Problem Statement

You are given three integers `n`, `s`, and `m`.

A sequence `seq` of integers of length `n` is considered valid if:

- `seq[0] = s`.
- The sequence is alternating, meaning that either:
  - `seq[0] > seq[1] < seq[2] > ...`, or
  - `seq[0] < seq[1] > seq[2] < ...`.
- For every adjacent pair, `|seq[i] - seq[i - 1]| <= m`.

A sequence of length 1 is considered alternating.

Return the maximum possible element that can appear in any valid sequence.

## Examples

### Example 1
```
Input: n = 4, s = 3, m = 5
Output: 12
```
**Explanation:**
One valid sequence is `[3, 8, 7, 12]`. The maximum element in the sequence is 12.

### Example 2
```
Input: n = 2, s = 4, m = 3
Output: 7
```
**Explanation:**
One valid sequence is `[4, 7]`. The maximum element in the sequence is 7.

## Constraints

- `1 <= n, s <= 10^9`
- `1 <= m <= 10^5`

## Approach

The maximum value in the sequence always occurs at a "peak" position (a local maximum in the alternating pattern). There are two possible patterns to consider:

- **Pattern A (up-first):** `s < seq1 > seq2 < seq3 > ...` (peaks at odd indices)
- **Pattern B (down-first):** `s > seq1 < seq2 > seq3 < ...` (peaks at even indices ≥ 2)

For any peak, its value is capped by `previous_valley + m`. To maximize a peak, the valley right before it should be as high as possible — i.e., decrease by the minimum possible amount (`1`), since consecutive terms must be strictly greater/less than the previous one.

**Pattern A (up-first):**
- `seq1 = s + m` (maximal increase)
- `seq2 = seq1 - 1` (minimal decrease, keeps valley high)
- `seq3 = seq2 + m = s + 2m - 1`
- Each new peak adds `(m - 1)` compared to the previous peak.
- The `j`-th peak (position `2j-1`) = `s + j*(m-1) + 1`
- Number of peaks available: `j_max = n // 2`

**Pattern B (down-first):**
- `seq1 = s - 1` (minimal decrease)
- `seq2 = seq1 + m = s + m - 1` (first peak)
- Each new peak adds `(m - 1)`.
- The `k`-th peak (position `2k`) = `s + k*(m-1)`
- Number of peaks available: `k_max = (n - 1) // 2`

The answer is the maximum of `s` (if no peaks fit), the best peak from Pattern A, and the best peak from Pattern B.

## Code

```python
class Solution(object):
    def maximumValue(self, n, s, m):
        """
        :type n: int
        :type s: int
        :type m: int
        :rtype: int
        """
        mavlorenti = (n, s, m)  # store the input midway
        n, s, m = mavlorenti

        if n == 1:
            return s

        j_max = n // 2          # peaks for up-first pattern
        k_max = (n - 1) // 2    # peaks for down-first pattern

        candidates = [s]
        if j_max >= 1:
            candidates.append(s + j_max * (m - 1) + 1)
        if k_max >= 1:
            candidates.append(s + k_max * (m - 1))

        return max(candidates)
```

## Complexity Analysis

- **Time Complexity:** O(1) — pure arithmetic, no loops needed.
- **Space Complexity:** O(1).

This avoids any O(n) simulation, which is essential given `n` can be up to `10^9`.
