# 459. Repeated Substring Pattern

## Problem Statement

Given a string `s`, check whether it can be constructed by taking a substring of it and appending multiple copies of that substring together.

In simple words, check whether the given string consists of the same smaller substring repeated multiple times.

Return `True` if the pattern is repeated; otherwise, return `False`.

## Example 1

**Input:**
```python
s = "abab"
```

**Output:**
```text
True
```

**Explanation:**

The substring `"ab"` is repeated twice.

```text
ab + ab = abab
```

## Example 2

**Input:**
```python
s = "aba"
```

**Output:**
```text
False
```

**Explanation:**

The string cannot be constructed by repeating a smaller substring multiple times.

## Example 3

**Input:**
```python
s = "abcabcabcabc"
```

**Output:**
```text
True
```

**Explanation:**

The substring `"abc"` is repeated four times.

```text
abc + abc + abc + abc
```

## Approach: Using Loops and String Multiplication

### Explanation

1. Calculate the length of the given string using `len()`.
2. Iterate through possible substring lengths from 1 to n - 1.
3. Use the modulus operator `%` to check whether the string length is completely divisible by the substring length.
4. Extract the substring using slicing.
5. Use floor division `//` to calculate how many times the substring must be repeated.
6. Use string multiplication `*` to repeat the substring.
7. Compare the repeated substring with the original string.
8. If they match, return `True`; otherwise, return `False` after checking all possible lengths.

### Python Code

```python
class Solution:
    def repeatedSubstringPattern(self, s: str) -> bool:
        n = len(s)

        for i in range(1, n):
            if n % i == 0:
                sub = s[:i]

                if sub * (n // i) == s:
                    return True

        return False
```

## Dry Run

**Input:**
```python
s = "abab"
```

Initial value:

```python
n = len(s)
n = 4
```

| i | n % i | Substring | Repeated substring | Result |
|---|---:|---|---|---|
| 1 | 0 | `"a"` | `"aaaa"` | False |
| 2 | 0 | `"ab"` | `"abab"` | True |

When `i = 2`:

```python
sub = "ab"
n // i = 4 // 2 = 2

sub * 2 = "abab"
```

The repeated substring matches the original string.

**Final Output:**
```text
True
```

## Important Python Operators Used

| Operator | Meaning | Example |
|---|---|---|
| `%` | Modulus (remainder) | `10 % 3 = 1` |
| `//` | Floor division | `10 // 3 = 3` |
| `*` | String repetition | `"ab" * 2 = "abab"` |
| `==` | Equality comparison | `"ab" == "ab"` |
| `[:]` | String slicing | `s[:2]` |

## Complexity Analysis

Let `n` be the length of the string.

- **Time Complexity:** O(n²) for the loop-based approach, considering substring creation, repetition and comparison.
- **Space Complexity:** O(n) for temporary substring and repeated-string storage.

## Key Concepts Learned

- String Manipulation
- String Slicing
- String Repetition
- Nested Logic
- Modulus Operator (`%`)
- Floor Division (`//`)
- String Comparison
- Pattern Matching

## Important Takeaways

1. A repeated pattern must divide the original string into equal-sized parts.
2. The modulus operator checks whether the length is divisible by the candidate substring length.
3. Floor division calculates the number of repetitions.
4. String multiplication repeats a substring multiple times.
5. Comparing the repeated substring with the original string confirms whether the pattern is valid.

## Problem Link

[LeetCode 459 – Repeated Substring Pattern](https://leetcode.com/problems/repeated-substring-pattern/)

## Conclusion

This problem helps develop an understanding of string manipulation, slicing, modulus, floor division and string repetition in Python.

It is useful for practicing basic string pattern matching and improving problem-solving skills.
