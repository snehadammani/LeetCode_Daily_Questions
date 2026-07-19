# 1081. Smallest Subsequence of Distinct Characters

**Difficulty:** Medium
**LeetCode:** [Smallest Subsequence of Distinct Characters](https://leetcode.com/problems/smallest-subsequence-of-distinct-characters/)

---

## Problem Statement

Given a string `s`, return the lexicographically smallest subsequence that contains every distinct character exactly once, while preserving the relative order of characters in `s`.

---

## Examples

### Example 1

```text
Input:  s = "bcabc"
Output: "abc"

Explanation:
Distinct characters are {a, b, c}.
The smallest subsequence containing all of them is "abc".
```

### Example 2

```text
Input:  s = "cbacdcbc"
Output: "acdb"

Explanation:
"acdb" is the smallest lexicographical answer containing all distinct characters exactly once.
```

---

## Constraints

```text
1 <= s.length <= 1000
s consists of lowercase English letters.
```

---

## Test Cases

| # | Input | Output |
|---|-------|--------|
| 1 | `"bcabc"` | `"abc"` |
| 2 | `"cbacdcbc"` | `"acdb"` |
| 3 | `"abcd"` | `"abcd"` |
| 4 | `"aaaa"` | `"a"` |
| 5 | `"ecbacba"` | `"eacb"` |
| 6 | `"leetcode"` | `"letcod"` |

---

## Approach

This is solved using a **Greedy + Monotonic Stack** strategy — the same core pattern used for LeetCode 316 (Remove Duplicate Letters).

**Core idea:** build the answer character by character using a stack. Before adding a new character, check whether it's smaller than the character currently on top of the stack. If it is, and that top character will appear again later in the string, pop it — we can safely add it back afterward, and doing so now gives a smaller result.

Three data structures make this possible:

- **Last Occurrence Map** — records the last index of every character in `s`. This tells us whether a character we're about to remove from the stack will show up again later (safe to remove) or not (must keep it).
- **Monotonic Stack** — builds the final answer in increasing lexicographic order whenever possible.
- **Visited Set** — ensures each character is included exactly once, since we may encounter the same character multiple times.

### Dry Run: `s = "cbacdcbc"`

| i | char | action | stack |
|---|------|--------|-------|
| 0 | c | push | `c` |
| 1 | b | `c` > `b`, last(c)=7 > 1 → pop `c`; push `b` | `b` |
| 2 | a | `b` > `a`, last(b)=6 > 2 → pop `b`; push `a` | `a` |
| 3 | c | `a` < `c` → push | `a, c` |
| 4 | d | `c` < `d` → push | `a, c, d` |
| 5 | c | already visited → skip | `a, c, d` |
| 6 | b | `d` > `b`, but last(d)=4 (not > 6) → can't pop `d`; push `b` | `a, c, d, b` |
| 7 | c | already visited → skip | `a, c, d, b` |

**Result:** `"acdb"` ✅

---

## Python Solution

```python
class Solution:
    def smallestSubsequence(self, s: str) -> str:

        # Store the last occurrence of every character
        last = {}
        for i, ch in enumerate(s):
            last[ch] = i

        stack = []
        visited = set()

        for i, ch in enumerate(s):

            # Skip if already included
            if ch in visited:
                continue

            # Remove larger characters if they appear again later
            while (
                stack and
                ch < stack[-1] and
                last[stack[-1]] > i
            ):
                visited.remove(stack.pop())

            stack.append(ch)
            visited.add(ch)

        return "".join(stack)
```

---

## Code Walkthrough

### 1. Store the Last Occurrence

```python
last = {}
for i, ch in enumerate(s):
    last[ch] = i
```

Records the last index at which each character appears.

```text
s = "cbacdcbc"

Last Occurrence:
c → 7
b → 6
a → 2
d → 4
```

This tells us whether it's safe to pop a character off the stack — if it reappears later, we can remove it now and re-add it in the correct position afterward.

### 2. Initialize the Stack and Visited Set

```python
stack = []
visited = set()
```

- `stack` builds the running answer.
- `visited` guarantees each character is added only once.

### 3. Traverse the String

```python
for i, ch in enumerate(s):
```

Process each character left to right.

### 4. Skip Already-Included Characters

```python
if ch in visited:
    continue
```

If the character is already part of the answer, skip it — each distinct character appears exactly once.

### 5. Pop Larger Characters When Safe

```python
while (
    stack and
    ch < stack[-1] and
    last[stack[-1]] > i
):
    visited.remove(stack.pop())
```

This is the greedy core of the algorithm. Pop the top of the stack only if:

1. The stack isn't empty.
2. The current character is lexicographically smaller than the top.
3. The top character occurs again later in `s`.

### 6. Push the Current Character

```python
stack.append(ch)
visited.add(ch)
```

Add the character to the answer and mark it visited.

### 7. Return the Result

```python
return "".join(stack)
```

Join the stack into the final answer string.

---

## Complexity Analysis

**Time Complexity:** `O(n)`
Each character is pushed onto the stack at most once and popped at most once.

**Space Complexity:** `O(n)`
The stack, visited set, and last-occurrence map together require linear extra space (bounded by 26 for lowercase letters in practice).

---

## Key Takeaways

- Use a **greedy** strategy to build the smallest possible answer.
- Use a **monotonic stack** to maintain the current best subsequence.
- Use a **last-occurrence map** to know whether it's safe to remove a character.
- Use a **visited set** to avoid duplicate characters in the result.
- Each character is processed at most twice (one push, one pop), keeping the algorithm linear.
- This is the same core pattern as **LC 316: Remove Duplicate Letters** — worth remembering as a reusable template.
