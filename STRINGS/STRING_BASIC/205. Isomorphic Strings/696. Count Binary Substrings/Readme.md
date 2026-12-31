# 696. Count Binary Substrings

**Difficulty:** Easy  
**Language:** Python  
**Topics:** String, List, Two Pointers, Group Counting

## Problem Statement

Given a binary string `s`, return the number of non-empty substrings that have an equal number of `0`s and `1`s, where all the `0`s and all the `1`s are grouped consecutively.

Substrings that occur multiple times must be counted separately.

## Example 1

**Input:** `s = "00110011"`

**Output:** `6`

**Explanation:**

The valid substrings are:

`"0011", "01", "1100", "10", "0011", "01"`

## Example 2

**Input:** `s = "10101"`

**Output:** `4`

**Explanation:**

The valid substrings are:

`"10", "01", "10", "01"`

## Constraints

- 1 ≤ s.length ≤ 10⁵
- s[i] is either '0' or '1'.

## Approach: List + Consecutive Group Counting

The main idea is to count consecutive occurrences of each character and store them in a list.

### Steps

1. Initialize a list `groups = [1]` and `result = 0`.
2. Traverse the string starting from index 1.
3. If the current character is equal to the previous character, increase the last element of the list.
4. Otherwise, append `1` to the list to start a new group.
5. Traverse the groups list and calculate the minimum of every two adjacent groups.
6. Add the minimum values to the result.
7. Return the result.

## Python Solution

```python
class Solution:
    def countBinarySubstrings(self, s: str) -> int:
        groups = [1]
        result = 0

        for i in range(1, len(s)):
            if s[i] == s[i-1]:
                groups[-1] += 1
            else:
                groups.append(1)

        for i in range(1, len(groups)):
            result += min(groups[i], groups[i-1])

        return result
```

## Dry Run

**Input:** `s = "00110011"`

### First Loop: Group Counting

| Index | Current | Previous | Operation | Groups |
|---|---|---|---|---|
| Initial | - | - | Initialize | [1] |
| 1 | 0 | 0 | Increase | [2] |
| 2 | 1 | 0 | Append | [2,1] |
| 3 | 1 | 1 | Increase | [2,2] |
| 4 | 0 | 1 | Append | [2,2,1] |
| 5 | 0 | 0 | Increase | [2,2,2] |
| 6 | 1 | 0 | Append | [2,2,2,1] |
| 7 | 1 | 1 | Increase | [2,2,2,2] |

**Final groups:** `[2, 2, 2, 2]`

### Second Loop: Count Valid Substrings

| Index | Current Group | Previous Group | Minimum | Result |
|---|---|---|---|---|
| 1 | 2 | 2 | 2 | 2 |
| 2 | 2 | 2 | 2 | 4 |
| 3 | 2 | 2 | 2 | 6 |

**Final Output:** `6`

## Why Do We Use min()?

Consider the string `"00011"`.

- Consecutive zeros = 3
- Consecutive ones = 2

The possible valid substrings are `"01"` and `"0011"`.

Therefore, the number of valid substrings is:

`min(3, 2) = 2`

The smaller group determines how many equal-length binary substrings can be formed.

## Time and Space Complexity

| Complexity | Value | Explanation |
|---|---|---|
| Time Complexity | O(n) | Traversing the string and groups list |
| Space Complexity | O(n) | Extra list for storing group counts |

## Key Concepts Learned

- String traversal
- List indexing
- Negative indexing using `groups[-1]`
- List append() method
- min() function
- Consecutive character counting
- Time and space complexity

## Edge Cases

| Input | Output |
|---|---|
| "0" | 0 |
| "1111" | 0 |
| "01" | 1 |
| "00011" | 2 |
| "10101" | 4 |
| "00110011" | 6 |

## Conclusion

Instead of generating every possible substring, we count consecutive character groups and use the minimum of adjacent group lengths to calculate the total number of valid binary substrings efficiently.

## Problem Link

[LeetCode 696 - Count Binary Substrings](https://leetcode.com/problems/count-binary-substrings/)
