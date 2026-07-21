# Solution — 3499. Maximize Active Section with Trade I

## Approach

Augment `s` with `'1'` at both ends: `t = '1' + s + '1'`. Break `t` into contiguous blocks of same character.

A valid trade requires picking an **interior** `'1'`-block (one that has a `'0'`-block immediately before *and* after it — i.e. not the very first or last block of `t`, since those are the augmented boundaries). 

**Why:** converting that `'1'`-block to `'0'` merges its two neighboring `'0'`-blocks into one big block. Converting that merged block back to `'1'` gives a net gain of `leftZeroLen + rightZeroLen` (the cost of losing the middle `'1'`-block cancels out, since it's re-gained when the merged block flips to `1`).

So:

```
answer = count_of_ones(s) + max(leftZeroLen + rightZeroLen)
```
over every interior `'1'`-block, or just `count_of_ones(s)` if no such block exists.

### Verification on examples
- `"0100"` → blocks `1,0,1,0,1` → interior `1` between zeros of len 1 and 2 → gain 3 → `1+3=4` ✅
- `"1000100"` → blocks `11,000,1,00,1` → interior `1` between zeros len 3,2 → gain 5 → `2+5=7` ✅
- `"01010"` → best interior gain = 2 → `2+2=4` ✅
- `"01"` → no interior `1`-block → `1` ✅

**Complexity:** O(n) time, O(n) space (or O(1) extra if streamed).

## Code

```python
class Solution(object):
    def maxActiveSectionsAfterTrade(self, s):
        """
        :type s: str
        :rtype: int
        """
        t = '1' + s + '1'
        n = len(t)
        
        # Build run-length blocks: list of (char, length)
        blocks = []
        i = 0
        while i < n:
            j = i
            while j < n and t[j] == t[i]:
                j += 1
            blocks.append((t[i], j - i))
            i = j
        
        total_ones = s.count('1')
        max_gain = 0
        
        # Check interior '1' blocks (not first, not last block)
        for idx in range(1, len(blocks) - 1):
            ch, length = blocks[idx]
            if ch == '1':
                left_ch, left_len = blocks[idx - 1]
                right_ch, right_len = blocks[idx + 1]
                if left_ch == '0' and right_ch == '0':
                    gain = left_len + right_len
                    if gain > max_gain:
                        max_gain = gain
        
        return total_ones + max_gain
```

### Trace on `s = "1000100"`
- `t = "110001001"` → blocks: `('1',2), ('0',3), ('1',1), ('0',2), ('1',1)`
- Interior `'1'`-block at index 2 (length 1), neighbors are `'0'`(3) and `'0'`(2) → gain = 5
- `total_ones = 2` → answer = `2 + 5 = 7` ✅

### Complexity
- **Time:** O(n) — single pass to build blocks, single pass to evaluate gains.
- **Space:** O(n) — for the blocks list (can be reduced to O(1) with a streaming approach if needed).
