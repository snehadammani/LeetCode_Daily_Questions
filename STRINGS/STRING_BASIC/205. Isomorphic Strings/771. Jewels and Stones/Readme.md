# 771. Jewels and Stones

**Difficulty:** Easy  
**Topic:** String, Hash Set  
**Language:** Python

## Problem Statement

You are given two strings:

- `jewels`: Represents the types of stones that are jewels.
- `stones`: Represents the stones you currently have.

Your task is to count how many stones in `stones` are also present in `jewels`.

**Important:** Letters are case-sensitive. For example, `'a'` and `'A'` are considered different characters.

## Example 1

**Input:**
```python
jewels = "aA"
stones = "aAAbbbb"
```

**Output:**
```python
3
```

**Explanation:**

- `'a'` is a jewel and appears once.
- `'A'` is a jewel and appears twice.
- `'b'` is not a jewel.

Total jewels = 1 + 2 = 3.

## Example 2

**Input:**
```python
jewels = "z"
stones = "ZZ"
```

**Output:**
```python
0
```

**Explanation:**

The jewel is lowercase `'z'`, but the stones contain uppercase `'Z'`. Since characters are case-sensitive, the answer is `0`.

## Approach: Using a Simple Loop

### Python Code

```python
class Solution:
    def numJewelsInStones(self, jewels: str, stones: str) -> int:
        count = 0

        for ch in stones:
            if ch in jewels:
                count += 1

        return count
```

## Explanation

**Step 1: Initialize the counter**

```python
count = 0
```

Initially, no jewels have been counted.

**Step 2: Traverse every stone**

```python
for ch in stones:
```

Visit each character in the `stones` string.

**Step 3: Check whether the stone is a jewel**

```python
if ch in jewels:
```

The `in` operator checks whether the current character exists in the `jewels` string.

**Step 4: Increase the count**

```python
count += 1
```

If the current stone is a jewel, increase the counter by one.

**Step 5: Return the result**

```python
return count
```

Return the total number of stones that are jewels.

## Dry Run

**Input:**
```python
jewels = "aA"
stones = "aAAbbbb"
```

| Character | Present in jewels? | Count |
|---|---|---:|
| a | Yes | 1 |
| A | Yes | 2 |
| A | Yes | 3 |
| b | No | 3 |
| b | No | 3 |
| b | No | 3 |
| b | No | 3 |

**Final Output:**
```python
3
```

## Complexity Analysis

Let:
- `J` = Length of the jewels string.
- `S` = Length of the stones string.

| Complexity | Value | Explanation |
|---|---|---|
| Time Complexity | O(J × S) | Each stone may require searching the jewels string. |
| Space Complexity | O(1) | Only one counter variable is used. |

## Python Concepts Used

- String traversal
- `for` loop
- Membership operator (`in`)
- Conditional statement (`if`)
- Counter variable
- Return statement

## Key Takeaway

The main idea is to traverse every character in the `stones` string and check whether it exists in the `jewels` string.

If the character exists, increase the counter.

**Remember:** Characters are case-sensitive, so uppercase and lowercase letters are treated differently.
