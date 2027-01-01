# 824. Goat Latin

**Difficulty:** Easy  
**Platform:** LeetCode  
**Topic:** String, Simulation

## Problem Description

Given a string `sentence` consisting of words separated by spaces, convert the sentence into Goat Latin according to the following rules:

1. If a word starts with a vowel (`a`, `e`, `i`, `o`, `u`), append `"ma"` to the end.
2. If a word starts with a consonant, remove its first letter, append that letter to the end, and then append `"ma"`.
3. Add one extra `'a'` to the end of each word according to its position in the sentence, starting from 1.

Return the converted sentence.

## Approach: String Manipulation

1. Use `split()` to divide the sentence into individual words.
2. Iterate through each word using `enumerate(words, 1)` to get its position starting from 1.
3. Check whether the first character is a vowel using `word[0].lower() in "aeiou"`.
4. If it is a vowel, append `"ma"` to the word.
5. Otherwise, use `word[1:] + word[0] + "ma"` to move the first character to the end and append `"ma"`.
6. Append `"a" * index` to add the required number of `'a'` characters.
7. Store each converted word in the result list.
8. Use `" ".join(result)` to combine all words into the final sentence.

## Python Solution

```python
class Solution:
    def toGoatLatin(self, sentence: str) -> str:

        words = sentence.split()
        result = []

        for index, word in enumerate(words, 1):

            if word[0].lower() in "aeiou":
                new_word = word + "ma"

            else:
                new_word = word[1:] + word[0] + "ma"

            new_word += "a" * index

            result.append(new_word)

        return " ".join(result)
```

## Example 1

**Input:**
```python
sentence = "I speak Goat Latin"
```

**Output:**
```python
"Imaa peaksmaaa oatGmaaaa atinLmaaaaa"
```

**Explanation:**

- `I` starts with a vowel → `Imaa`
- `speak` starts with a consonant → `peaksmaaa`
- `Goat` starts with a consonant → `oatGmaaaa`
- `Latin` starts with a consonant → `atinLmaaaaa`

## Example 2

**Input:**
```python
sentence = "The quick brown fox"
```

**Output:**
```python
"heTmaa uickqmaaa rownbmaaaa oxfmaaaaa"
```

## Important Python Concepts

| Function / Syntax | Purpose |
|---|---|
| `split()` | Splits a sentence into words |
| `enumerate(words, 1)` | Iterates with an index starting from 1 |
| `word[0]` | Accesses the first character |
| `word[1:]` | Returns the word excluding its first character |
| `lower()` | Converts a character into lowercase |
| `"a" * index` | Repeats the letter 'a' |
| `append()` | Adds an element to a list |
| `" ".join(result)` | Joins words with spaces |

## Complexity Analysis

Let `n` be the length of the input sentence.

- **Time Complexity:** O(n) – We traverse the sentence and process each character once overall.
- **Space Complexity:** O(n) – We store the converted words in the result list.

## Key Takeaway

This problem teaches string manipulation, slicing, iteration, conditional statements, and string concatenation.

**Remember:** Use `word[1:] + word[0]` to move the first character of a word to its last position.
