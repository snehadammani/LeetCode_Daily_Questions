# Q3. Transform Binary String Using Subsequence Sort

**Difficulty:** Medium
**Points:** 5 pt.
**Contest:** Weekly Contest 511

---

## Problem Statement

You are given a binary string `s`.

You are also given an array of strings `strs`, where each `strs[i]` has the **same** length as `s` and consists of characters `'0'`, `'1'`, and `'?'`. Each `'?'` can be replaced by either `'0'` or `'1'`.

You may perform the following operation any number of times (including zero):

- Choose any subsequence `sub` of `s`.
- Sort `sub` in **non-decreasing** order.
- Replace the chosen subsequence in `s` with the sorted `sub`, keeping all other characters unchanged.

Return a boolean array `ans`, where `ans[i]` is `true` if it's possible to replace all `'?'` in `strs[i]` with `'0'` or `'1'` and transform `s` into the resulting string using the allowed operation above, otherwise return `false`.

---

## Examples

### Example 1

```text
Input:  s = "101", strs = ["1?1","0?1","0?0"]
Output: [true, true, false]
```

| i | strs[i] | Replacement | Result | Reachable? |
|---|---------|-------------|--------|------------|
| 0 | "1?1" | ? → 0 | "101" | Matches `s` directly → true |
| 1 | "0?1" | ? → 1 | "011" | Select subsequence [0..2] of "101", sort it → "011" → true |
| 2 | "0?0" | ? → 0 or 1 | "000" or "010" | Not feasible → false |

### Example 2

```text
Input:  s = "1100", strs = ["0011","11?1","1?1?"]
Output: [true, false, true]
```

| i | strs[i] | Replacement | Result | Reachable? |
|---|---------|-------------|--------|------------|
| 0 | "0011" | - | "0011" | Select subsequence [0..3] of "1100", sort → "0011" → true |
| 1 | "11?1" | ? → 0 | "1101" | Not feasible → false |
| 2 | "1?1?" | both ? → 0 | "1010" | Select subsequence at indices [1,2] of "1100" → "10", sort → "01", so s = "1010" → true |

### Example 3

```text
Input:  s = "1010", strs = ["0011"]
Output: [true]

Explanation:
Select the subsequence at indices [0,2,3] of s -> "110".
Sort "110" to get "011", so s = "0011" = strs[0].
Thus, ans = [true].
```

---

## Constraints

```text
1 <= n == s.length <= 2000
s[i] is either '0' or '1'.
1 <= strs.length <= 2000
strs[i].length == n
strs[i] is either '0', '1', or '?'.
```

---

## Approach

The core challenge is figuring out exactly **what the operation is capable of achieving**, since applying it repeatedly to arbitrary subsequences seems complex at first glance.

### Key Insight #1 — The Operation Is One-Directional

Sorting a chosen subsequence in non-decreasing order places all `0`s before all `1`s within that subsequence. Applying this repeatedly has one crucial effect: **a `1` can only ever move to the right relative to other characters — it can never move to the left**.

Intuition: if a substring is already sorted (like `"01"`), it contains no inversion (no `1` appearing before a `0`), so choosing any subsequence of it and sorting will produce the exact same result — nothing changes. That means `"01"` can never turn into `"10"`.

However, `"10"` can become `"01"` — select the whole thing as the subsequence, sort it, and the `1` effectively moves right past the `0`. So `1`s can shift rightward, but never leftward.

### Key Insight #2 — Prefix Condition

Since `1`s can only move right (equivalently, `0`s can only move left), for any prefix of the string, the count of `0`s in that prefix can only **increase or stay the same** compared to the original — it can never decrease.

So a target string `t` is reachable from `s` **if and only if**, for every prefix length `j`:

```text
zeros(t[0..j)) >= zeros(s[0..j))
```

Along with the total zero count matching overall (which is automatically implied when `j = n`, the full length).

### Strategy for Handling `'?'` Characters

For each `strs[i]`, some positions are fixed (`'0'`/`'1'`) and some are `'?'`. We need to assign each `'?'` so that:

1. The **total zero count** matches `s`'s total zero count.
2. The **prefix condition** above holds at every position.

**Greedy strategy:** Compute how many additional zeros are needed (`needed = total_zeros(s) - fixed_zeros`), and assign those zeros to the **leftmost** `'?'` positions. Assign the remaining `'?'` positions as `'1'`.

**Why leftmost?** Placing zeros as early (as far left) as possible maximizes the zero-count in every prefix along the way, giving the best possible chance of satisfying the prefix condition everywhere. Placing them reactively (only when a prefix is about to fail) can miss the opportunity, since a `'?'` position that has already been passed can no longer be changed to `'0'`.

If `needed < 0` or `needed` exceeds the number of `'?'` characters available, the case is immediately infeasible.

---

## Python Code

```python
class Solution(object):
    def transformStr(self, s, strs):
        """
        :type s: str
        :type strs: List[str]
        :rtype: List[bool]
        """
        totalSourceZeros = s.count('0')
        n = len(s)

        # Prefix zero-count array for s
        sZerosPrefix = [0] * (n + 1)
        for i in range(n):
            sZerosPrefix[i + 1] = sZerosPrefix[i] + (1 if s[i] == '0' else 0)

        ans = []
        for t in strs:
            fixedZeros = t.count('0')
            questions = t.count('?')
            neededFromQ = totalSourceZeros - fixedZeros

            # Quick feasibility check on total zero count
            if neededFromQ < 0 or neededFromQ > questions:
                ans.append(False)
                continue

            qAssigned = 0
            targetZeros = 0
            possible = True

            for i in range(n):
                ch = t[i]
                if ch == '0':
                    isZero = True
                elif ch == '1':
                    isZero = False
                else:  # '?'
                    if qAssigned < neededFromQ:
                        isZero = True
                        qAssigned += 1
                    else:
                        isZero = False

                if isZero:
                    targetZeros += 1

                if targetZeros < sZerosPrefix[i + 1]:
                    possible = False
                    break

            ans.append(possible)

        return ans
```

---

## Code Explanation (Function by Function)

### `transformStr(self, s, strs)`

The single function that solves the entire problem, processing each string in `strs` independently.

1. **`totalSourceZeros = s.count('0')`**
   Counts the total number of `0`s in `s`. This is the target zero-count that every valid transformation of a `strs[i]` string must also have.

2. **`sZerosPrefix` array construction**
   Builds a prefix-sum array where `sZerosPrefix[i+1]` holds the number of `0`s in `s[0..i]` (inclusive). This lets us look up "how many zeros are in this prefix of `s`" in O(1) time instead of recomputing it for every check.

3. **Main loop — `for t in strs:`**
   Processes each candidate string independently and appends `True` or `False` to `ans`.

4. **`fixedZeros = t.count('0')`** and **`questions = t.count('?')`**
   Counts the already-fixed `0`s in `t`, and counts how many `'?'` wildcard positions are available to work with.

5. **`neededFromQ = totalSourceZeros - fixedZeros`**
   Calculates exactly how many of the `'?'` positions must become `'0'` so that the total zero count in `t` matches `s`'s total zero count.

6. **Feasibility short-circuit — `if neededFromQ < 0 or neededFromQ > questions:`**
   - If `neededFromQ` is negative, `t` already has more fixed zeros than `s` has in total — impossible to fix.
   - If `neededFromQ` exceeds the number of available `'?'` positions, there aren't enough wildcards to reach the required zero count.
   - In either case, this string is immediately marked `False` and the loop moves to the next candidate without further checks.

7. **Inner loop — assigning `'?'` and checking the prefix condition:**
   - **`if ch == '0'` / `elif ch == '1'`** — fixed characters are treated as-is.
   - **`else` (the `'?'` case)** — assigns `'0'` to this position as long as the needed zero quota (`neededFromQ`) hasn't been used up yet (`qAssigned < neededFromQ`), always preferring the **leftmost** available `'?'` positions first, since the loop processes `t` left to right. Once the quota is filled, remaining `'?'` positions are treated as `'1'`.
   - **`targetZeros`** keeps a running count of zeros placed so far in the candidate string.
   - **`if targetZeros < sZerosPrefix[i+1]: possible = False; break`** — this is the core validity check. If at any prefix position the candidate string has *fewer* zeros so far than `s` did at the same prefix, the required rightward-only movement of `1`s can't achieve this configuration, so it's marked infeasible and the loop exits early.

8. **`ans.append(possible)`**
   Records the final feasibility result for this particular `strs[i]`.

---

## Complexity Analysis

**Time Complexity:** `O(n × m)`
Where `n = len(s)` and `m = len(strs)`. Each candidate string requires an O(n) prefix-condition scan. Given the constraints (`n, m ≤ 2000`), the worst case is about 4 × 10⁶ operations, which comfortably runs within time limits.

**Space Complexity:** `O(n)`
For the prefix-sum array of `s`. Each candidate string is processed with only a constant amount of extra tracking state.

---

## Key Takeaways

- The hardest part of this problem isn't the code — it's recognizing that "sort any subsequence" repeatedly applied is equivalent to a **one-directional rearrangement rule** (here, zeros can only move left / ones can only move right).
- Once that invariant is identified, the problem reduces to a simple **prefix-count comparison**, which is a very common pattern for "can I rearrange A into B under some monotonic constraint" problems.
- When filling in wildcard (`'?'`) characters under a prefix constraint, always prefer a **proactive greedy assignment** (fill the required resource as early/leftmost as possible) rather than a **reactive one** (only fill it in when a check is about to fail) — the reactive approach can miss opportunities that have already passed.
