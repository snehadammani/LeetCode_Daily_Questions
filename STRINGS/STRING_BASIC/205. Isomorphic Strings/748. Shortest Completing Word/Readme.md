# 748. Shortest Completing Word

**Difficulty:** Easy  
**Topic:** String, Hash Table, Dictionary  
**Language:** Python

## Problem Statement

Given a string `licensePlate` and a list of strings `words`, find the shortest word that contains all the alphabetic characters from the license plate.

### Important Conditions

1. Ignore numbers and spaces in the license plate.
2. Treat uppercase and lowercase letters as the same.
3. If a letter appears multiple times, the word must contain that letter at least the same number of times.
4. If multiple shortest words exist, return the first one in the list.

## Example 1

**Input:**
```python
licensePlate = "1s3 PSt"
words = ["step", "steps", "stripe", "stepple"]
```

**Output:**
```python
"steps"
```

**Explanation:**

The license plate contains:
- `s` = 2 times
- `p` = 1 time
- `t` = 1 time

The word `"steps"` contains all the required letters with the correct frequency.

Therefore, the answer is `"steps"`.

## Approach: Using Dictionary (Frequency Counting)

### Python Code

```python
class Solution:
    def shortestCompletingWord(self, licensePlate: str, words: List[str]) -> str:

        required = {}

        for ch in licensePlate.lower():
            if ch.isalpha():
                required[ch] = required.get(ch, 0) + 1

        result = ""

        for word in words:
            temp = {}

            for ch in word:
                temp[ch] = temp.get(ch, 0) + 1

            valid = True

            for ch in required:
                if temp.get(ch, 0) < required[ch]:
                    valid = False
                    break

            if valid:
                if result == "" or len(word) < len(result):
                    result = word

        return result
```

## Explanation

**Step 1: Count the required letters**

```python
required = {}

for ch in licensePlate.lower():
    if ch.isalpha():
        required[ch] = required.get(ch, 0) + 1
```

- Convert the license plate into lowercase.
- Use `isalpha()` to ignore numbers and spaces.
- Store each alphabet's frequency in a dictionary.

For `"1s3 PSt"`:

```python
required = {'s': 2, 'p': 1, 't': 1}
```

**Step 2: Count the characters in each word**

```python
temp = {}

for ch in word:
    temp[ch] = temp.get(ch, 0) + 1
```

This dictionary stores the frequency of every character in the current word.

**Step 3: Compare character frequencies**

```python
valid = True

for ch in required:
    if temp.get(ch, 0) < required[ch]:
        valid = False
        break
```

Check whether the current word contains every required character with sufficient frequency.

If any required character is missing or its frequency is insufficient, the word is invalid.

**Step 4: Find the shortest completing word**

```python
if valid:
    if result == "" or len(word) < len(result):
        result = word
```

- Store the first valid word.
- Replace it only when a shorter valid word is found.
- If two words have equal lengths, keep the first word.

**Step 5: Return the answer**

```python
return result
```

## Complexity Analysis

Let:
- `L` = Length of the license plate.
- `N` = Number of words.
- `M` = Maximum length of a word.

| Complexity | Value |
|---|---|
| Time Complexity | O(L + N × M) |
| Space Complexity | O(L + M) |

## Python Concepts Used

- Dictionary
- String traversal
- `lower()` – Converts characters into lowercase.
- `isalpha()` – Checks whether a character is an alphabet.
- `get()` – Retrieves a dictionary value with a default.
- `len()` – Calculates string length.
- Conditional statements (`if`, `else`)
- `break` – Stops the loop when a required character is missing.

## Key Takeaway

The main idea is to count the frequency of letters in the license plate and compare it with the frequency of letters in each word.

Select the shortest word that satisfies all the frequency requirements.

**Remember:** Frequency comparison is important because simply checking whether a character exists is not sufficient when a letter appears multiple times.
