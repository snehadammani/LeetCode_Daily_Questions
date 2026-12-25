# 672. Bulb Switcher II

**Difficulty:** Medium  
**Platform:** LeetCode  
**Topics:** Bit Manipulation, XOR, Enumeration, Set, Math

## 🔗 Problem Link

[LeetCode 672 – Bulb Switcher II](https://leetcode.com/problems/bulb-switcher-ii/)

## Problem Statement

There is a room with `n` bulbs labeled from 1 to n. Initially, all bulbs are turned ON.

There are four buttons:

1. **Button 1:** Flips all bulbs.
2. **Button 2:** Flips all bulbs with even labels (2, 4, 6...).
3. **Button 3:** Flips all bulbs with odd labels (1, 3, 5...).
4. **Button 4:** Flips bulbs at positions 1, 4, 7, 10... (j = 3k + 1).

Given two integers `n` and `presses`, return the number of different possible bulb configurations after exactly `presses` button presses.

## Examples

### Example 1

**Input:**
```python
n = 1
presses = 1
```

**Output:**
```text
2
```

**Explanation:**

Possible configurations:
- [0] – Button 1
- [1] – Button 2, Button 3 or Button 4

### Example 2

**Input:**
```python
n = 2
presses = 1
```

**Output:**
```text
3
```

**Explanation:**

Possible configurations:
- [0, 0]
- [1, 0]
- [0, 1]

### Example 3

**Input:**
```python
n = 3
presses = 1
```

**Output:**
```text
4
```

**Explanation:**

Possible configurations:
- [0, 0, 0]
- [1, 0, 1]
- [0, 1, 0]
- [0, 1, 1]

## Approach: Bit Manipulation + Enumeration + Set

### Key Observation

Pressing the same button twice brings the bulbs back to their original state.

Therefore, only the parity of each button press matters:

- Even presses: No net change.
- Odd presses: The button's flipping operation remains.

There are four buttons, so we can check:

```python
2 ** 4 = 16
```

possible combinations.

We use a set to store only unique bulb configurations.

### Python Solution

```python
class Solution:
    def flipLights(self, n: int, presses: int) -> int:

        bulbs = min(n, 6)
        ans = set()

        for mask in range(16):

            b1 = mask & 1
            b2 = (mask >> 1) & 1
            b3 = (mask >> 2) & 1
            b4 = (mask >> 3) & 1

            count = b1 + b2 + b3 + b4

            if count > presses:
                continue

            if (presses - count) % 2 != 0:
                continue

            state = []

            for i in range(1, bulbs + 1):

                flip = b1

                if i % 2 == 0:
                    flip ^= b2
                else:
                    flip ^= b3

                if (i - 1) % 3 == 0:
                    flip ^= b4

                state.append(1 ^ flip)

            ans.add(tuple(state))

        return len(ans)
```

## Code Explanation

### 1. Limit the number of bulbs

```python
bulbs = min(n, 6)
```

The flipping patterns repeat every 6 positions. Therefore, checking the first 6 bulbs is sufficient.

### 2. Create a set

```python
ans = set()
```

Stores unique bulb configurations and automatically removes duplicates.

### 3. Generate all button combinations

```python
for mask in range(16):
```

There are 16 possible combinations because four buttons each have two parity states.

### 4. Extract button states

```python
b1 = mask & 1
b2 = (mask >> 1) & 1
b3 = (mask >> 2) & 1
b4 = (mask >> 3) & 1
```

Bit manipulation identifies which buttons are pressed an odd number of times.

### 5. Check the exact number of presses

```python
count = b1 + b2 + b3 + b4

if count > presses:
    continue

if (presses - count) % 2 != 0:
    continue
```

Ensures that the selected combination can be achieved using exactly the given number of presses.

### 6. Calculate bulb configurations

```python
flip = b1

if i % 2 == 0:
    flip ^= b2
else:
    flip ^= b3

if (i - 1) % 3 == 0:
    flip ^= b4
```

Uses XOR to combine the effects of the four buttons.

### 7. Store unique configurations

```python
state.append(1 ^ flip)
ans.add(tuple(state))
```

Stores the final state of each bulb and adds the configuration to the set.

### 8. Return the answer

```python
return len(ans)
```

Returns the number of distinct configurations.

## Concepts Learned

- Bit Manipulation
- XOR (`^`) Operator
- Bitwise AND (`&`)
- Right Shift (`>>`)
- Set Data Structure
- Enumeration
- Mathematical Observation
- Parity (Odd and Even)

## Time and Space Complexity

| Complexity | Value |
|---|---|
| Time Complexity | O(1) |
| Space Complexity | O(1) |

We check only 16 combinations and at most 6 bulbs.

## Key Takeaways

1. Pressing the same button twice cancels its effect.
2. We only need to consider odd/even button press counts.
3. Bit manipulation helps generate all possible button combinations.
4. XOR is useful for flipping binary states.
5. Sets help eliminate duplicate configurations.

**Important Learning:** This problem demonstrates how mathematical observations and bit manipulation can reduce a seemingly large search space to just 16 combinations.

---

**Problem:** [LeetCode 672 – Bulb Switcher II](https://leetcode.com/problems/bulb-switcher-ii/)
