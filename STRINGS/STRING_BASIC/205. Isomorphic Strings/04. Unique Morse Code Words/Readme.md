# 804. Unique Morse Code Words

**Difficulty:** Easy  
**Topic:** String, Array, Hash Set  
**Language:** Python

## Problem Statement

Given a list of words, convert each word into its Morse code representation and return the total number of unique Morse code transformations.

Each English alphabet has a specific Morse code consisting of dots (`.`) and dashes (`-`).

**Important:** If multiple words produce the same Morse code transformation, count it only once.

## Example 1

**Input:**
```python
words = ["gin", "zen", "gig", "msg"]
```

**Output:**
```python
2
```

**Explanation:**

The Morse code transformations are:

| Word | Morse Code |
|---|---|
| gin | `--...-.` |
| zen | `--...-.` |
| gig | `--...--.` |
| msg | `--...--.` |

There are only two unique Morse code transformations.

## Approach: Using List and Set

### Python Code

```python
class Solution:
    def uniqueMorseRepresentations(self, words: List[str]) -> int:

        morse = [".-", "-...", "-.-.", "-..", ".", "..-.",
                 "--.", "....", "..", ".---", "-.-", ".-..",
                 "--", "-.", "---", ".--.", "--.-", ".-.",
                 "...", "-", "..-", "...-", ".--", "-..-",
                 "-.--", "--.."]

        result = []

        for word in words:
            code = ""

            for ch in word:
                index = ord(ch) - ord('a')
                code += morse[index]

            result.append(code)

        return len(set(result))
```

## Explanation

**Step 1: Store all Morse codes**

```python
morse = [".-", "-...", "-.-.", "-..", ".", "..-.",
         "--.", "....", "..", ".---", "-.-", ".-..",
         "--", "-.", "---", ".--.", "--.-", ".-.",
         "...", "-", "..-", "...-", ".--", "-..-",
         "-.--", "--.."]
```

This list contains the Morse code representations of all 26 English alphabets.

**Step 2: Create an empty result list**

```python
result = []
```

This list stores the Morse code transformation of each word.

**Step 3: Traverse every word**

```python
for word in words:
    code = ""
```

Take one word at a time and initialize an empty string to store its Morse code.

**Step 4: Convert each character into Morse code**

```python
for ch in word:
    index = ord(ch) - ord('a')
    code += morse[index]
```

- `ord(ch)` converts a character into its Unicode number.
- `ord('a')` gives the starting reference value.
- Subtracting them gives the character's index in the Morse list.
- `morse[index]` retrieves the corresponding Morse code.
- `code +=` joins the Morse code to the current word's transformation.

For example:

```python
ch = 'g'

index = ord('g') - ord('a')
index = 6
```

Therefore:

```python
morse[6] = "--."
```

**Step 5: Store the transformation**

```python
result.append(code)
```

After converting a complete word, add its Morse code to the result list.

**Step 6: Count unique transformations**

```python
return len(set(result))
```

- `set(result)` removes duplicate transformations.
- `len()` counts the remaining unique transformations.

## Dry Run

**Input:**

```python
words = ["gin", "zen", "gig", "msg"]
```

After converting all words:

```python
result = [
    "--...-.",
    "--...-.",
    "--...--.",
    "--...--."
]
```

After removing duplicates:

```python
set(result) = {
    "--...-.",
    "--...--."
}
```

Final answer:

```python
len(set(result)) = 2
```

**Output:**
```python
2
```

## Alternative Approach: Using Set Directly

Instead of storing all transformations in a list, we can directly add unique transformations to a set.

```python
class Solution:
    def uniqueMorseRepresentations(self, words: List[str]) -> int:

        morse = [".-", "-...", "-.-.", "-..", ".", "..-.",
                 "--.", "....", "..", ".---", "-.-", ".-..",
                 "--", "-.", "---", ".--.", "--.-", ".-.",
                 "...", "-", "..-", "...-", ".--", "-..-",
                 "-.--", "--.."]

        result = set()

        for word in words:
            code = ""

            for ch in word:
                index = ord(ch) - ord('a')
                code += morse[index]

            result.add(code)

        return len(result)
```

## Complexity Analysis

Let:
- `N` = Number of words.
- `M` = Maximum length of a word.

| Complexity | Value |
|---|---|
| Time Complexity | O(N × M) |
| Space Complexity | O(N × M) |

The Morse code list has a fixed size of 26, so its space complexity is O(1).

## Python Concepts Used

- List and Set
- Nested `for` loops
- String concatenation (`+=`)
- `ord()` – Converts a character into its Unicode number.
- `append()` – Adds an element to a list.
- `add()` – Adds an element to a set.
- `set()` – Removes duplicate elements.
- `len()` – Counts the number of elements.

## Key Takeaway

The main idea is to convert every word into its Morse code representation and use a set to count only unique transformations.

**Remember:** A set automatically removes duplicates, making it useful for problems involving unique elements.
