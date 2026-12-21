# LeetCode 125: Valid Palindrome

**Difficulty:** Easy
**Topics:** String, Two Pointers
**Language:** Python

## Problem Statement

A phrase is a palindrome if, after converting all uppercase letters into lowercase letters and removing all non-alphanumeric characters, it reads the same forward and backward.

Alphanumeric characters include:

- English letters (a-z, A-Z)
- Numbers (0-9)

Return `True` if the given string is a palindrome; otherwise, return `False`.

## Examples

### Example 1

**Input:**

```python
s = "A man, a plan, a canal: Panama"
```

**Output:**

```python
True
```

**Explanation:**

After removing spaces and special characters and converting to lowercase:

`amanaplanacanalpanama`

It reads the same forward and backward.

### Example 2

**Input:**

```python
s = "race a car"
```

**Output:**

```python
False
```

**Explanation:**

After cleaning the string:

`raceacar`

It is not the same when reversed.

### Example 3

**Input:**

```python
s = " "
```

**Output:**

```python
True
```

**Explanation:**

After removing non-alphanumeric characters, the string becomes empty. An empty string is considered a palindrome.

## My Initial Approach

Initially, I tried using `strip()`, `lower()`, and string slicing.

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        a = s.strip()
        b = a.lower()
        rev = b[::-1]

        if b == rev:
            print("True")
        else:
            print("False")
```

### Why Was This Incorrect?

1. `strip()` only removes spaces from the beginning and end of a string.
2. It does not remove spaces or special characters from the middle.
3. `print()` displays the result, but LeetCode expects a returned Boolean value.

## Approach 1: Using isalnum() and String Slicing

### Python Solution

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:

        a = ""

        for i in s:
            if i.isalnum():
                a += i.lower()

        rev = a[::-1]

        if a == rev:
            return True
        else:
            return False
```

### Explanation

1. Create an empty string `a`.
2. Traverse the original string using a `for` loop.
3. Use `isalnum()` to check whether the character is a letter or number.
4. Convert valid characters to lowercase using `lower()`.
5. Add the characters to the new string.
6. Reverse the cleaned string using `[::-1]`.
7. Compare the original cleaned string with the reversed string.
8. Return `True` if both strings match; otherwise, return `False`.

### Understanding Important Python Functions

**1. isalnum()**

Checks whether a character is alphanumeric.

```python
print("a".isalnum())  # True
print("5".isalnum())  # True
print("@".isalnum())  # False
print(" ".isalnum())  # False
```

**2. lower()**

Converts uppercase characters into lowercase.

```python
s = "HELLO"

print(s.lower())
```

Output:

```text
hello
```

**3. String Slicing [::-1]**

Reverses a string.

```python
s = "python"

print(s[::-1])
```

Output:

```text
nohtyp
```

## Dry Run

**Input:**

```python
s = "A man, a plan, a canal: Panama"
```

**Step 1: Remove non-alphanumeric characters and convert to lowercase.**

```text
amanaplanacanalpanama
```

**Step 2: Reverse the cleaned string.**

```text
amanaplanacanalpanama
```

**Step 3: Compare both strings.**

```python
a == rev
```

Output:

```python
True
```

**Final Answer:** `True`

## Approach 2: Two Pointers

The two-pointer technique checks characters from both ends of the string without creating another cleaned string.

### Python Solution

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:

        left = 0
        right = len(s) - 1

        while left < right:

            if not s[left].isalnum():
                left += 1

            elif not s[right].isalnum():
                right -= 1

            elif s[left].lower() != s[right].lower():
                return False

            else:
                left += 1
                right -= 1

        return True
```

### Explanation

1. Initialize `left = 0` and `right = len(s) - 1`.
2. Start comparing characters from both ends.
3. Skip non-alphanumeric characters using `isalnum()`.
4. Convert both characters to lowercase before comparison.
5. If the characters are different, return `False`.
6. If they match, move both pointers towards the center.
7. If all comparisons match, return `True`.

## Complexity Analysis

Let `n` be the length of the input string.

| Approach                    | Time Complexity | Space Complexity |
| --------------------------- | --------------- | ---------------- |
| Using isalnum() and slicing | O(n)            | O(n)             |
| Two Pointers                | O(n)            | O(1)             |

## Key Concepts Learned

- Python string manipulation.
- `isalnum()` method.
- `lower()` method.
- String slicing (`[::-1]`).
- `for` loops.
- `while` loops.
- Boolean return values (`True` and `False`).
- Two-pointer technique.
- Time and space complexity.

## Conclusion

In this problem, I learned how to check whether a string is a palindrome after removing spaces and special characters and converting uppercase letters into lowercase.

I practised two approaches:

1. Using `isalnum()`, `lower()`, and string slicing.
2. Using the two-pointer technique.

**Important Learning:**

A palindrome reads the same forward and backward after applying the required string transformations.

The two-pointer approach is space-efficient because it does not require creating an additional cleaned string.
