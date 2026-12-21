# 1108. Defanging an IP Address

**Difficulty:** Easy  
**Platform:** LeetCode  
**Topic:** String, String Manipulation  
**Language:** Python 3

## 🔗 Problem Link

[LeetCode – 1108. Defanging an IP Address](https://leetcode.com/problems/defanging-an-ip-address/)

## 📌 Problem Statement

Given a valid IPv4 IP address, return a defanged version of that IP address.

A defanged IP address replaces every period (`.`) with `[.]`.

## 📝 Examples

**Example 1:**

Input:
```text
address = "1.1.1.1"
```

Output:
```text
"1[.]1[.]1[.]1"
```

**Example 2:**

Input:
```text
address = "255.100.50.0"
```

Output:
```text
"255[.]100[.]50[.]0"
```

## 💡 Approach: Using a For Loop

1. Create an empty string called `result`.
2. Iterate through each character of the given IP address using a `for` loop.
3. Check whether the current character is a dot (`.`).
4. If it is a dot, append `[.]` to the result.
5. Otherwise, append the original character.
6. Return the final result.

## 💻 Python Solution

```python
class Solution:
    def defangIPaddr(self, address: str) -> str:

        result = ""

        for i in address:
            if i == ".":
                result += "[.]"
            else:
                result += i

        return result
```

## 🔍 Dry Run

Input:
```text
address = "1.1.1.1"
```

| Character | Condition | Result |
|---|---|---|
| 1 | Not a dot | 1 |
| . | Dot found | 1[.] |
| 1 | Not a dot | 1[.]1 |
| . | Dot found | 1[.]1[.] |
| 1 | Not a dot | 1[.]1[.]1 |
| . | Dot found | 1[.]1[.]1[.] |
| 1 | Not a dot | 1[.]1[.]1[.]1 |

Final Output:
```text
1[.]1[.]1[.]1
```

## ⏱️ Complexity Analysis

**Time Complexity:** O(n)

We traverse each character of the IP address exactly once.

**Space Complexity:** O(n)

We create a new string to store the defanged IP address.

Here, `n` represents the length of the input IP address.

## 📚 Python Concepts Used

- Strings
- For Loop
- If-Else Conditions
- String Concatenation
- Return Statement

## ✅ Key Learning

This problem helps understand how to traverse a string character by character and replace specific characters using a `for` loop.

## 🔗 Practice More

[LeetCode – Defanging an IP Address](https://leetcode.com/problems/defanging-an-ip-address/)

---

**Status:** Solved ✅  
**Difficulty:** Easy
