# 884. Uncommon Words from Two Sentences

**Difficulty:** Easy  
**Platform:** LeetCode  
**Topic:** String, Array, List, Counting

## Problem Statement

Given two sentences `s1` and `s2`, return a list of all uncommon words.

A word is considered uncommon if:
- It appears exactly once in its own sentence.
- It does not appear in the other sentence.

The answer can be returned in any order.

## Example 1

**Input:**
```python
s1 = "this apple is sweet"
s2 = "this apple is sour"
```

**Output:**
```python
["sweet", "sour"]
```

**Explanation:**

- `this`, `apple`, and `is` appear in both sentences.
- `sweet` appears only once in `s1`.
- `sour` appears only once in `s2`.

Therefore, the uncommon words are `sweet` and `sour`.

## Example 2

**Input:**
```python
s1 = "apple apple"
s2 = "banana"
```

**Output:**
```python
["banana"]
```

**Explanation:**

- `apple` appears twice in `s1`, so it is not uncommon.
- `banana` appears exactly once in `s2` and does not appear in `s1`.

Therefore, the answer is `["banana"]`.

## Approach: Using split() and count()

### Step 1: Split both sentences

Use the `split()` method to convert both sentences into lists of words.

```python
s1 = s1.split()
s2 = s2.split()
```

### Step 2: Create an empty result list

```python
result = []
```

This list stores all uncommon words.

### Step 3: Traverse the first sentence

```python
for i in s1:
    if s1.count(i) == 1 and i not in s2:
        result.append(i)
```

Check two conditions:

1. `s1.count(i) == 1`: The word appears exactly once in the first sentence.
2. `i not in s2`: The word does not exist in the second sentence.

If both conditions are true, add the word to the result.

### Step 4: Traverse the second sentence

```python
for i in s2:
    if s2.count(i) == 1 and i not in s1:
        result.append(i)
```

Apply the same logic to the second sentence.

### Step 5: Return the result

```python
return result
```

## Python Solution

```python
class Solution:
    def uncommonFromSentences(self, s1: str, s2: str) -> list[str]:

        s1 = s1.split()
        s2 = s2.split()

        result = []

        for i in s1:
            if s1.count(i) == 1 and i not in s2:
                result.append(i)

        for i in s2:
            if s2.count(i) == 1 and i not in s1:
                result.append(i)

        return result
```

## Important Python Concepts Used

| Function / Operator | Purpose |
|---|---|
| `split()` | Converts a sentence into a list of words |
| `count()` | Counts how many times an element occurs |
| `in` | Checks whether an element exists |
| `not in` | Checks whether an element does not exist |
| `append()` | Adds an element to a list |

## Common Mistake

Incorrect:
```python
result.append(s1[i])
```

Correct:
```python
result.append(i)
```

**Why?**

When using `for i in s1`, the variable `i` already contains the actual word, not its index.

For example:
```python
for i in ["apple", "banana"]:
    print(i)
```

Output:
```text
apple
banana
```

Therefore, use `result.append(i)` directly.

## Complexity Analysis

Let:
- `n` = Number of words in the first sentence.
- `m` = Number of words in the second sentence.

**Time Complexity:** O(n² + m² + nm)

- `count()` takes O(n) or O(m).
- Membership checking in a list takes O(m) or O(n).
- Both sentences are traversed.

**Space Complexity:** O(n + m)

- Splitting both sentences creates two lists.
- The result list can contain up to n + m words.

## Key Takeaway

The most important condition in this problem is:

```python
s1.count(i) == 1 and i not in s2
```

A word must satisfy both conditions to be uncommon.

**Remember:** A word appearing only in one sentence is not necessarily uncommon. It must also appear exactly once in that sentence.
