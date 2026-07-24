# 3514. Number of Unique XOR Triplets II

| | |
|---|---|
| **Difficulty** | Medium |
| **Topics** | Array, Bit Manipulation, Hash Table |
| **Platform** | LeetCode |

---

## 📋 Problem Statement

You are given an integer array `nums`.

A **XOR triplet** is defined as the XOR of three elements `nums[i] XOR nums[j] XOR nums[k]` where `i <= j <= k`.

Return the number of **unique XOR triplet values** from all possible triplets `(i, j, k)`.

### Constraints

| Constraint | Value |
|---|---|
| `nums.length` | `1 <= nums.length <= 1500` |
| `nums[i]` | `1 <= nums[i] <= 1500` |

---

## 📝 Examples

### Example 1

**Input:** `nums = [1, 3]`
**Output:** `2`

| Triplet (i, j, k) | Computation | Result |
|---|---|---|
| (0, 0, 0) | 1 ^ 1 ^ 1 | 1 |
| (0, 0, 1) | 1 ^ 1 ^ 3 | 3 |
| (0, 1, 1) | 1 ^ 3 ^ 3 | 1 |
| (1, 1, 1) | 3 ^ 3 ^ 3 | 3 |

Unique values: `{1, 3}` → **Output: 2**

### Example 2

**Input:** `nums = [6, 7, 8, 9]`
**Output:** `4`

Unique triplet XOR values: `{6, 7, 8, 9}` → **Output: 4**

---

## 💡 Key Insight

Since `i <= j <= k` allows repeated indices (e.g. `i = j = k`), and XOR is commutative, the achievable triplet values only depend on the **distinct values** present in `nums` — not their positions. So the problem reduces to:

> Find all distinct values of `a ^ b ^ c` where `a, b, c` are drawn (with repetition) from the set of unique values in `nums`.

Because every `nums[i] <= 1500`, any XOR of up to three such values fits within 11 bits (max value < 2048), keeping all intermediate sets small and bounded.

---

## 🔍 Algorithm / Approach

| Step | Description |
|---|---|
| 1 | Build `A` = set of distinct values from `nums` |
| 2 | Build `B` = set of all pairwise XORs `a ^ b` for `a, b ∈ A` (repetition allowed, e.g. `a ^ a = 0`) — represents any 2 chosen elements |
| 3 | Build `C` = set of all `b ^ a` for `b ∈ B`, `a ∈ A` — represents combining a pair-XOR with a third element, i.e. the full triplet `a ^ b ^ c` |
| 4 | Return `len(C)` — the count of distinct triplet XOR values |

**Why this works:** Any triplet `(i, j, k)` picks 3 values (with possible repeats) from `A`. Since `a ^ b ^ c = (a ^ b) ^ c`, and `(a ^ b) ∈ B`, `c ∈ A`, every triplet value is captured exactly once in `C`.

---

## ✅ Solution (Python)

```python
class Solution(object):
    def uniqueXorTriplets(self, nums):
        """
        :type nums: List[int]
        :rtype: int
        """
        A = list(set(nums))
        n = len(A)

        # Step 1: all pairwise XORs (with repetition, i <= j)
        B = set()
        for i in range(n):
            for j in range(i, n):
                B.add(A[i] ^ A[j])

        # Step 2: combine pairwise XORs with a third element
        C = set()
        for b in B:
            for a in A:
                C.add(a ^ b)

        return len(C)
```

---

## 🧩 Code Explanation

| Code Line | Explanation |
|---|---|
| `A = list(set(nums))` | Deduplicates the array — only distinct values matter since indices can repeat |
| `n = len(A)` | Number of distinct values, used to bound the loops |
| `for i in range(n): for j in range(i, n):` | Nested loop starting `j` from `i` (not `0`) so that `a ^ a` (same index chosen twice) is included |
| `B.add(A[i] ^ A[j])` | Adds every pairwise XOR to set `B` — models any 2 elements chosen (with repetition) |
| `for b in B: for a in A:` | Iterates over every 2-element XOR combined with every single element |
| `C.add(a ^ b)` | Adds the full 3-element XOR combination, modeled as `(pair) ^ (single)` |
| `return len(C)` | `C` now holds every distinct achievable triplet XOR value — its size is the answer |

---

## ⏱️ Time and Space Complexity

Let `V` = number of unique values in `nums` (`V <= 1500`), and `W` = size of `B` (bounded by `2048`, since XOR of two values ≤ 1500 stays under 2¹¹ = 2048).

| Complexity | Value | Notes |
|---|---|---|
| **Time — Build `B`** | `O(V²)` | Up to ~1,125,000 operations for `V = 1500` |
| **Time — Build `C`** | `O(W × V)` | Up to ~2048 × 1500 ≈ 3,072,000 operations |
| **Total Time** | `O(V² + V·W)` | Comfortably fits within limits for `V ≤ 1500` |
| **Space** | `O(V + W)` | For storing sets `A`, `B`, and `C` (each bounded by ~2048 elements) |

---

## 🔗 Reference

[LeetCode — 3514. Number of Unique XOR Triplets II](https://leetcode.com/problems/number-of-unique-xor-triplets-ii/)
