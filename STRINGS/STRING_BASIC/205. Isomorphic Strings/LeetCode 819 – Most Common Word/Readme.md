# LeetCode 819 – Most Common Word

**Difficulty:** Easy  
**Topics:** String, Hash Table, Dictionary, Regular Expression  
**Language:** Python

## Problem Description

Given a string `paragraph` and an array of banned words `banned`, return the most frequently occurring word that is not present in the banned list.

### Important Conditions

- Words are case-insensitive.
- The answer must be returned in lowercase.
- Punctuation should be ignored.
- Banned words must not be counted.
- There is guaranteed to be at least one valid word.
- The answer is guaranteed to be unique.

## Approach: Hash Map + String Processing

We solve this problem using a dictionary to count word frequencies and a set to efficiently check banned words.

### Step 1: Convert the Paragraph into Words

```python
words = re.findall(r'[a-z]+', paragraph.lower())
```

- `lower()` converts all characters into lowercase.
- `re.findall()` extracts words from the paragraph.
- `[a-z]+` matches one or more consecutive lowercase English letters.
- Punctuation is automatically ignored.

### Step 2: Convert Banned Words into a Set

```python
banned_set = set(banned)
```

A set allows efficient membership checking.

For example:

```python
banned = ["hit", "the"]

banned_set = {"hit", "the"}
```

### Step 3: Count Word Frequencies

```python
count = {}

for word in words:

    if word not in banned_set:

        count[word] = count.get(word, 0) + 1
```

- Iterate through every extracted word.
- Skip the word if it exists in the banned set.
- Use `count.get(word, 0)` to retrieve its existing frequency.
- Increase the frequency by one.

### Step 4: Find the Most Frequent Word

```python
return max(count, key=count.get)
```

The `max()` function finds the dictionary key with the highest associated value.

For example:

```python
count = {
    "bob": 1,
    "ball": 2,
    "far": 1
}
```

Output:

```python
"ball"
```

Because `ball` has the highest frequency.

## Python Solution

```python
import re

class Solution:
    def mostCommonWord(self, paragraph: str, banned: List[str]) -> str:

        words = re.findall(r'[a-z]+', paragraph.lower())

        banned_set = set(banned)

        count = {}

        for word in words:

            if word not in banned_set:

                count[word] = count.get(word, 0) + 1

        return max(count, key=count.get)
```

## Example 1

**Input:**

```python
paragraph = "Bob hit a ball, the hit BALL flew far after it was hit."
banned = ["hit"]
```

**Output:**

```python
"ball"
```

**Explanation:**

After converting to lowercase and removing punctuation, the words are extracted.

The word `hit` occurs 3 times but is banned.

The word `ball` occurs 2 times and is not banned.

Therefore, the answer is `ball`.

## Example 2

**Input:**

```python
paragraph = "a."
banned = []
```

**Output:**

```python
"a"
```

**Explanation:**

The punctuation is ignored, leaving only the word `a`.

Since there are no banned words, `a` is the most frequent valid word.

## Complexity Analysis

Let:

- `n` = Length of the paragraph.
- `m` = Number of banned words.

**Time Complexity: O(n + m)**

- Extracting words: O(n).
- Creating the banned set: O(m).
- Counting frequencies: O(n) average.
- Finding the maximum frequency: O(n).

**Space Complexity: O(n + m)**

- Extracted words require O(n) space.
- Banned set requires O(m) space.
- Frequency dictionary requires O(n) space.

## Important Python Concepts Used

| Concept | Purpose |
|---|---|
| `lower()` | Converts text into lowercase |
| `re.findall()` | Extracts words using regular expressions |
| `set()` | Stores banned words for efficient lookup |
| Dictionary | Stores word-frequency pairs |
| `get()` | Retrieves dictionary values with a default |
| `max()` | Finds the key with the highest frequency |

## Key Takeaways

1. Use string processing to normalize text.
2. Use regular expressions to extract words and ignore punctuation.
3. Use a set to check whether a word is banned.
4. Use a dictionary to calculate word frequency.
5. Use `max(count, key=count.get)` to find the most frequent word.

### Pattern to Remember

**String Processing → Set Membership → Dictionary Frequency Counting → Maximum Frequency**

---

**LeetCode Problem:** [819. Most Common Word](https://leetcode.com/problems/most-common-word/)
