# LeetCode 58: Length of Last Word

**Difficulty:** Easy  
**Topic:** String, String Manipulation  
**Language:** Python

## Problem Statement

Given a string `s` consisting of words and spaces, return the length of the last word in the string.

A word is a maximal substring consisting of non-space characters only.

## Examples

### Example 1

**Input:**
```python
s = "Hello World"
```

**Output:**
```python
5
```

**Explanation:** The last word is `"World"`, which has 5 characters.

### Example 2

**Input:**
```python
s = "   fly me   to   the moon  "
```

**Output:**
```python
4
```

**Explanation:** The last word is `"moon"`, which has 4 characters.

### Example 3

**Input:**
```python
s = "luffy is still joyboy"
```

**Output:**
```python
6
```

**Explanation:** The last word is `"joyboy"`, which has 6 characters.

## My Initial Approach

Initially, I tried accessing the last character using negative indexing.

```python
class Solution:
    def lengthOfLastWord(self, s: str) -> int:
        a = s[-1]
        return len(a)
```

**Why was this incorrect?**

- `s[-1]` returns only the last character of the string.
- `len(a)` calculates the length of that single character.
- We need to find the complete last word and calculate its length.

## Approach 1: Using split()

Python provides a built-in `split()` method that separates a string into individual words.

### Python Solution

```python
class Solution:
    def lengthOfLastWord(self, s: str) -> int:

        a = s.split()

        last_word = a[-1]

        return len(last_word)
```

### Explanation

1. `s.split()` separates the string into individual words.
2. `a[-1]` accesses the last word using negative indexing.
3. `len(last_word)` calculates the length of the last word.
4. Return the calculated length.

### Understanding split()

Example:

```python
s = "Hello World"

a = s.split()

print(a)
```

**Output:**
```python
['Hello', 'World']
```

Now access the last word:

```python
last_word = a[-1]

print(last_word)
```

**Output:**
```text
World
```

Calculate its length:

```python
print(len(last_word))
```

**Output:**
```text
5
```

## Dry Run

**Input:**
```python
s = "   fly me   to   the moon  "
```

**Step 1:** Split the string.

```python
a = s.split()
```

Output:
```python
['fly', 'me', 'to', 'the', 'moon']
```

**Step 2:** Get the last word.

```python
last_word = a[-1]
```

Output:
```text
moon
```

**Step 3:** Calculate the length.

```python
len(last_word)
```

Output:
```text
4
```

**Final Answer:** `4`

## Approach 2: Using While Loop (Without split)

We can also solve this problem by traversing the string from right to left.

### Python Solution

```python
class Solution:
    def lengthOfLastWord(self, s: str) -> int:

        count = 0
        i = len(s) - 1

        # Skip trailing spaces
        while i >= 0 and s[i] == ' ':
            i -= 1

        # Count characters of the last word
        while i >= 0 and s[i] != ' ':
            count += 1
            i -= 1

        return count
```

### Explanation

1. Initialize `count = 0`.
2. Start from the last index of the string.
3. Skip all trailing spaces.
4. Count characters until a space is encountered.
5. Return the count.

## Complexity Analysis

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Using split() | O(n) | O(n) |
| Using while loop | O(n) | O(1) |

Here, `n` represents the length of the input string.

## Key Concepts Learned

- Python string manipulation.
- `split()` method.
- `len()` function.
- Negative indexing (`s[-1]`).
- Accessing the last element of a list.
- While loops.
- String traversal from right to left.
- Time and space complexity.

## Conclusion

In this problem, I learned how to find the length of the last word in a string using Python.

I understood that:

- `split()` separates a string into individual words.
- `[-1]` accesses the last element.
- `len()` calculates the number of characters.
- A `while` loop can solve the same problem without using `split()`.

**Important Learning:**

`split()` without arguments automatically handles multiple spaces and removes leading and trailing whitespace.
