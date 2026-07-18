# Q4. Minimum Cost to Convert String III

**Difficulty:** Hard
**Points:** 6
**Contest:** [Biweekly Contest 187](https://leetcode.com/contest/biweekly-contest-187/problems/minimum-cost-to-convert-string-iii/)

## Problem Statement

You are given two strings, `source` and `target`.

You are also given a 2D string array `rules`, where `rules[i] = [patterni, replacementi]`, and an integer array `costs`, where `costs[i]` is the base cost of applying `rules[i]`. Both arrays have the same length. Additionally, `patterni` and `replacementi` have the same length.

You may apply any rule any number of times. Each rule application works as follows:

- Choose an index `l` such that the range of positions from `l` to `l + patterni.length - 1` exists in the current string and none of these positions has been used in a previous rule application.
- For each index `j`, the character `patterni[j]` must either be equal to the current character at position `l + j`, or be `'*'`.
- Replace the characters in this range with `replacementi`. The replacement is used exactly as given and does not contain wildcards.
- The cost of this rule application is `costs[i]` plus the number of `'*'` characters in `patterni`.
- Once a character position has been used in a rule application, it cannot be used in any later rule application.

Since every `patterni` and `replacementi` have the same length, character positions are preserved after every rule application.

Return the minimum total cost required to transform `source` into `target`. If it is impossible, return -1.

## Examples

### Example 1
```
Input: source = "hello", target = "world", rules = [["he","wo"],["llo","rld"]], costs = [3,4]
Output: 7
```
**Explanation:**
- Apply `rules[0]` to replace `"he"` with `"wo"` at cost 3 → `"wollo"`.
- Apply `rules[1]` to replace `"llo"` with `"rld"` at cost 4 → `"world"`.
- Total cost: `3 + 4 = 7`.

### Example 2
```
Input: source = "cat", target = "dog", rules = [["c*t","dog"]], costs = [2]
Output: 3
```
**Explanation:**
- Apply `rules[0]` to replace `"cat"` with `"dog"`. The wildcard `'*'` matches `'a'`, adding 1 to the base cost 2.
- Total cost: `2 + 1 = 3`.

### Example 3
```
Input: source = "test", target = "next", rules = [["*e*t","next"]], costs = [4]
Output: 6
```
**Explanation:**
- Apply `rules[0]` to replace `"test"` with `"next"`. The two wildcards match `'t'` and `'s'`, adding 2 to the base cost 4.
- Total cost: `4 + 2 = 6`.

### Example 4
```
Input: source = "ab", target = "bc", rules = [["a*","bd"]], costs = [9]
Output: -1
```
**Explanation:**
No sequence of rule applications can transform `source` into `target`, so the answer is -1.

## Constraints

- `1 <= source.length, target.length <= 5000`
- `source` and `target` consist of lowercase English letters.
- `1 <= rules.length == costs.length <= 200`
- `rules[i] = [patterni, replacementi]`
- `1 <= patterni.length == replacementi.length <= 20`
- `patterni` contains at least one lowercase English letter and at most 5 `'*'` characters.
- `replacementi` contains only lowercase English letters.
- `1 <= costs[i] <= 1000`

## Approach

Think of this as splitting `source`/`target` into a sequence of aligned blocks, where each block is either:

1. **A single untouched character** — valid only if `source[i] == target[i]` (cost 0), or
2. **A block matched by some rule** — length `L = len(pattern)`, where `pattern` matches `source[start:start+L]` (respecting wildcards) and `replacement == target[start:start+L]` exactly. Cost = `rule_cost + number_of_wildcards_used`.

Since rule applications can't overlap and every position must be "explained" (either skipped or covered by exactly one rule), this becomes a DP over prefix length:

```
dp[i] = minimum cost to make source[0:i] match target[0:i]
```

**Transitions for `dp[i]`:**
- If `source[i-1] == target[i-1]`: `dp[i] = min(dp[i], dp[i-1])`
- For every rule with pattern length `L <= i`: if `target[i-L:i] == replacement` and `pattern` matches `source[i-L:i]` (wildcards match anything), then `dp[i] = min(dp[i], dp[i-L] + cost + wildcard_count)`

Answer = `dp[n]` (or `-1` if unreachable).

**Optimization — avoid slow inner loops:**
- Precompile each `pattern` into a regex (`*` → `.`, other chars literal). Regex matching runs in C, so it's fast even with `L` up to 20.
- Group rules by length `L`. For each `i`, compute `target[i-L:i]` once per length, then only run the regex match if `replacement == target[i-L:i]` — this prunes most candidates instantly via cheap string equality.

This keeps the work close to `O(n * rules)` with very cheap per-check cost, well within limits for `n <= 5000`, `rules <= 200`.

## Code

```python
import re
from collections import defaultdict

class Solution(object):
    def minCost(self, source, target, rules, costs):
        """
        :type source: str
        :type target: str
        :type rules: List[List[str]]
        :type costs: List[int]
        :rtype: int
        """
        vornelipta = (source, target, rules, costs)  # store the input midway
        source, target, rules, costs = vornelipta

        n = len(source)
        if len(target) != n:
            return -1

        # Group compiled rules by pattern length
        rules_by_len = defaultdict(list)
        for (pat, rep), cost in zip(rules, costs):
            L = len(pat)
            extra = pat.count('*')
            regex = re.compile(''.join('.' if c == '*' else re.escape(c) for c in pat))
            rules_by_len[L].append((regex, rep, cost + extra))

        INF = float('inf')
        dp = [INF] * (n + 1)
        dp[0] = 0

        for i in range(1, n + 1):
            best = INF
            # Option 1: leave source[i-1] untouched
            if source[i - 1] == target[i - 1] and dp[i - 1] < best:
                best = dp[i - 1]

            # Option 2: apply some rule ending at position i
            for L, rule_list in rules_by_len.items():
                if L > i:
                    continue
                start = i - L
                if dp[start] == INF:
                    continue
                tgt_sub = target[start:i]
                for regex, rep, cost in rule_list:
                    if rep == tgt_sub and regex.match(source, start, i):
                        cand = dp[start] + cost
                        if cand < best:
                            best = cand

            dp[i] = best

        return dp[n] if dp[n] < INF else -1
```

## Complexity Analysis

- **Time Complexity:** `O(n * R)` where `R` is the total number of rules (≤200), with each check being cheap string/regex comparisons (`O(L)` in C, `L ≤ 20`). Roughly ~5000 × 200 = 1,000,000 cheap operations — fast in practice due to the `rep == tgt_sub` pruning before the regex call.
- **Space Complexity:** `O(n)` for the `dp` array, plus `O(sum of rule lengths)` for compiled regexes.
