# LeetCode 500 – Keyboard Row

## Problem Link
[Keyboard Row – LeetCode 500](https://leetcode.com/problems/keyboard-row/)

## Problem Description

Given an array of strings `words`, return the words that can be typed using letters from only one row of the American keyboard.

The keyboard has three rows:

- **First Row:** `qwertyuiop`
- **Second Row:** `asdfghjkl`
- **Third Row:** `zxcvbnm`

The comparison is case-insensitive. Uppercase and lowercase letters are treated as the same character.

## Example

**Input:**
```python
words = ["Hello", "Alaska", "Dad", "Peace"]
```

**Output:**
```python
["Alaska", "Dad"]
```

**Explanation:**
- `Hello` – Contains letters from multiple rows.
- `Alaska` – All letters belong to the second row.
- `Dad` – All letters belong to the second row.
- `Peace` – Contains letters from multiple rows.

Therefore, the answer is `["Alaska", "Dad"]`.

## Python Solution

```python
class Solution:
    def findWords(self, words):
        row1 = set("qwertyuiop")
        row2 = set("asdfghjkl")
        row3 = set("zxcvbnm")

        result = []

        for word in words:
            w = word.lower()

            if all(ch in row1 for ch in w):
                result.append(word)

            elif all(ch in row2 for ch in w):
                result.append(word)

            elif all(ch in row3 for ch in w):
                result.append(word)

        return result
```

## Approach: Sets and the all() Function

### Step 1: Create three keyboard rows

```python
row1 = set("qwertyuiop")
row2 = set("asdfghjkl")
row3 = set("zxcvbnm")
```

We use sets to store the characters of each keyboard row.

### Step 2: Create an empty result list

```python
result = []
```

This list stores the words that can be typed using only one keyboard row.

### Step 3: Iterate through each word

```python
for word in words:
    w = word.lower()
```

- `for word in words` takes each word one by one.
- `lower()` converts uppercase letters into lowercase.

### Step 4: Check whether all characters belong to one row

```python
if all(ch in row1 for ch in w):
    result.append(word)
```

Understanding the expression:

- `for ch in w` checks each character one by one.
- `ch in row1` checks whether the character exists in the first row.
- `all()` returns `True` only when every character satisfies the condition.
- `append()` adds the original word to the result list.

We repeat the same check for the second and third rows using `elif`.

### Step 5: Return the result

```python
return result
```

Returns all valid words.

## Dry Run

**Input:**
```python
words = ["Hello", "Alaska", "Dad", "Peace"]
```

| Word | Keyboard row | Valid? |
|---|---|---|
| Hello | Multiple rows | No |
| Alaska | Second row | Yes |
| Dad | Second row | Yes |
| Peace | Multiple rows | No |

**Final Output:**
```python
["Alaska", "Dad"]
```

## Important Python Concepts

### 1. set()

Creates a collection of unique elements.

```python
row1 = set("qwertyuiop")
```

### 2. lower()

Converts a string into lowercase.

```python
word = "Hello"
print(word.lower())
```

Output:
```text
hello
```

### 3. in Operator

Checks whether an element exists in a collection.

```python
'a' in row1
```

Returns `True` or `False`.

### 4. all() Function

Returns `True` if all conditions are True.

```python
all([True, True, True])   # True
all([True, False, True])  # False
```

### 5. append()

Adds an element to a list.

```python
result.append(word)
```

## Complexity Analysis

Let:
- `n` = number of words.
- `m` = maximum length of a word.

- **Time Complexity:** O(n × m), because we check characters in each word against the keyboard rows.
- **Space Complexity:** O(n × m) for storing the valid words in the result list, in the worst case. The three keyboard sets use constant space.

## Key Learning

This problem helps us understand:

- Python sets
- String methods (`lower()`)
- Membership operator (`in`)
- `all()` function
- `for` loops
- Conditional statements (`if`, `elif`)
- List methods (`append()`)
