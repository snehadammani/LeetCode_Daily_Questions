# Minimum Number of Pushes to Type Word II

**LeetCode Problem #3016** | Medium Difficulty

## Problem Statement

You are given a string `word` containing lowercase English letters.

Telephone keypads have keys mapped with distinct collections of lowercase English letters, which can be used to form words by pushing them. For example, the key `2` is mapped with `["a","b","c"]`, we need to push the key **one time** to type `"a"`, **two times** to type `"b"`, and **three times** to type `"c"`.

It is allowed to **remap the keys numbered 2 to 9** to distinct collections of letters. The keys can be remapped to any amount of letters, but each letter must be mapped to exactly one key.

**Goal**: Find the **minimum number of times the keys will be pushed** to type the string `word` after optimal remapping.

### Constraints
- `1 ≤ word.length ≤ 10^5`
- `word` consists of lowercase English letters
- Keys `1`, `*`, `#`, and `0` do not map to any letters
- Keys `2-9` can be remapped (8 available keys)

---

## Examples

### Example 1: Basic Case
```
Input: word = "abcde"
Output: 5

Explanation:
Optimal mapping:
  Key 2: a
  Key 3: b
  Key 4: c
  Key 5: d
  Key 6: e

Cost calculation:
  "a" → 1 push (1st position on key 2)
  "b" → 1 push (1st position on key 3)
  "c" → 1 push (1st position on key 4)
  "d" → 1 push (1st position on key 5)
  "e" → 1 push (1st position on key 6)
  
  Total: 1 + 1 + 1 + 1 + 1 = 5 ✓
```

### Example 2: Repeated Characters
```
Input: word = "xyzxyzxyzxyz"
Output: 12

Explanation:
Character frequencies: x:4, y:4, z:4

Optimal mapping:
  Key 2: x (1st position)
  Key 3: y (1st position)
  Key 4: z (1st position)

Cost calculation:
  "x" → 1 push × 4 occurrences = 4
  "y" → 1 push × 4 occurrences = 4
  "z" → 1 push × 4 occurrences = 4
  
  Total: 4 + 4 + 4 = 12 ✓

Note: Key 9 is unmapped (not necessary to use all keys)
```

### Example 3: Uneven Distribution
```
Input: word = "aabbccddeeffgghhiiiiii"
Output: 24

Explanation:
Character frequencies: a:2, b:2, c:2, d:2, e:2, f:2, g:2, h:2, i:6

Sorted by frequency (descending): i:6, a:2, b:2, c:2, d:2, e:2, f:2, g:2, h:2

Optimal mapping:
  Key 2: i(1st), a(2nd)
  Key 3: b(1st), c(2nd)
  Key 4: d(1st), e(2nd)
  Key 5: f(1st), g(2nd)
  Key 6: h(1st)
  Key 7: (unused)
  Key 8: (unused)
  Key 9: (unused)

Cost calculation:
  "i" → 1 push × 6 occurrences = 6
  "a" → 1 push × 2 occurrences = 2
  "b" → 1 push × 2 occurrences = 2
  "c" → 1 push × 2 occurrences = 2
  "d" → 1 push × 2 occurrences = 2
  "e" → 1 push × 2 occurrences = 2
  "f" → 1 push × 2 occurrences = 2
  "g" → 1 push × 2 occurrences = 2
  "h" → 2 pushes × 2 occurrences = 4 (2nd position on key 6)
  
  Total: 6 + 2 + 2 + 2 + 2 + 2 + 2 + 2 + 4 = 24 ✓
```

---

## Algorithm

### Approach: Greedy Assignment

The key insight is that **high-frequency letters should be assigned to low-cost positions**.

#### Cost Structure
```
┌─────────────────────────────────────┐
│ Position Assignment and Cost        │
├─────────────────────────────────────┤
│ Positions 0-7   (1st on each key)   │ Cost = 1
│ Positions 8-15  (2nd on each key)   │ Cost = 2
│ Positions 16-23 (3rd on each key)   │ Cost = 3
│ Positions 24-31 (4th on each key)   │ Cost = 4
│ ...and so on                        │
└─────────────────────────────────────┘
```

#### Why This Works
- We have **8 keys** (2-9) available
- Each key can hold multiple letters (on different positions)
- Pressing key i once gets the 1st letter, twice gets the 2nd, thrice gets the 3rd, etc.
- **Greedy Principle**: Assign the most frequent letters to the cheapest positions

#### Algorithm Steps

```
1. Count frequency of each character in word
   frequency = {"a": 2, "b": 3, "c": 1, ...}

2. Sort frequencies in descending order
   sorted_freq = [3, 2, 2, 1, ...]

3. Assign each frequency to positions sequentially
   For position i:
     - Cost = (i // 8) + 1
     - Total cost += frequency[i] × Cost

4. Return total cost
```

---

## Solution Code

```python
class Solution:
    def minimumPushes(self, word: str) -> int:
        from collections import Counter
        
        # Step 1: Count frequency of each letter
        freq = Counter(word)
        
        # Step 2: Sort frequencies in descending order
        # (most frequent letters should get lowest cost positions)
        frequencies = sorted(freq.values(), reverse=True)
        
        # Step 3: Calculate total cost
        total_cost = 0
        for i, count in enumerate(frequencies):
            # Cost is determined by which "slot" this letter goes to
            # Slot formula: i // 8 (since we have 8 keys)
            # Cost = slot + 1 (slot 0 costs 1, slot 1 costs 2, etc.)
            cost = (i // 8) + 1
            total_cost += count * cost
        
        return total_cost
```

### Alternative Implementation (More Explicit)

```python
class Solution:
    def minimumPushes(self, word: str) -> int:
        # Count frequency of each character
        char_count = {}
        for char in word:
            char_count[char] = char_count.get(char, 0) + 1
        
        # Sort by frequency in descending order
        frequencies = sorted(char_count.values(), reverse=True)
        
        total_pushes = 0
        for index, freq in enumerate(frequencies):
            # Each set of 8 characters costs one more push
            # Characters 0-7 cost 1, 8-15 cost 2, 16-23 cost 3, etc.
            pushes_per_char = (index // 8) + 1
            total_pushes += freq * pushes_per_char
        
        return total_pushes
```

---

## Complexity Analysis

| Aspect | Complexity | Explanation |
|--------|-----------|-------------|
| **Time** | O(n + k log k) | O(n) to count frequencies, O(k log k) to sort where k ≤ 26 unique letters |
| **Space** | O(k) | Counter stores k unique letters (k ≤ 26, so O(1) space effectively) |

### Detailed Breakdown
- **Counting frequencies**: O(n) where n = length of word
- **Sorting**: O(k log k) where k = number of unique letters (max 26)
- **Calculating cost**: O(k) to iterate through sorted frequencies
- **Total**: O(n + k log k) ≈ O(n) since k is bounded by 26

---

## Detailed Walkthrough

### Example: "aabbccddeeffgghhiiiiii"

#### Step 1: Count Frequencies
```
Letter | Count
-------|------
a      | 2
b      | 2
c      | 2
d      | 2
e      | 2
f      | 2
g      | 2
h      | 2
i      | 6
-------|------
Total  | 22
```

#### Step 2: Sort in Descending Order
```
Sorted frequencies: [6, 2, 2, 2, 2, 2, 2, 2, 2]
                    (i) (a) (b) (c) (d) (e) (f) (g) (h)
```

#### Step 3: Calculate Cost for Each Position
```
Position | Index | Key | Slot # | Cost | Frequency | Total
---------|-------|-----|--------|------|-----------|------
   0     |   0   |  2  |   0    |  1   |     6     |  6
   1     |   1   |  3  |   0    |  1   |     2     |  2
   2     |   2   |  4  |   0    |  1   |     2     |  2
   3     |   3   |  5  |   0    |  1   |     2     |  2
   4     |   4   |  6  |   0    |  1   |     2     |  2
   5     |   5   |  7  |   0    |  1   |     2     |  2
   6     |   6   |  8  |   0    |  1   |     2     |  2
   7     |   7   |  9  |   0    |  1   |     2     |  2
   8     |   8   |  2  |   1    |  2   |     2     |  4
---------|-------|-----|--------|------|-----------|------
                                          Total = 24 ✓
```

#### Step 4: Mapping Visualization
```
Key 2: [i(1st position: 1 push), a(2nd position: 2 pushes)]
Key 3: [b(1st position: 1 push), c(2nd position: 2 pushes)]
Key 4: [d(1st position: 1 push), e(2nd position: 2 pushes)]
Key 5: [f(1st position: 1 push), g(2nd position: 2 pushes)]
Key 6: [h(1st position: 1 push)]
Key 7: [empty]
Key 8: [empty]
Key 9: [empty]
```

---

## Edge Cases

### Case 1: Single Character
```python
word = "a"
Output: 1
Explanation: Single 'a' requires 1 push
```

### Case 2: All Same Character
```python
word = "aaaa"
Output: 4
Explanation: 4 occurrences × 1 push per character = 4
All go on the same key (1st position)
```

### Case 3: Maximum Unique Characters (26 letters)
```python
word = "abcdefghijklmnopqrstuvwxyz"
Output: 26 + 26
Explanation:
  Positions 0-7 (8 chars): 8 × 1 = 8
  Positions 8-15 (8 chars): 8 × 2 = 16
  Positions 16-23 (8 chars): 8 × 3 = 24
  Wait... let me recalculate:
  
  We have 26 unique letters, each appearing once.
  Sorted: [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]
  
  Positions 0-7 (8 chars): 8 × 1 = 8
  Positions 8-15 (8 chars): 8 × 2 = 16
  Positions 16-23 (8 chars): 8 × 3 = 24
  
  Total: 8 + 16 + 24 = 48
```

### Case 4: Empty String (if applicable)
```python
word = ""
Output: 0
Explanation: No characters to type
```

### Case 5: Very Long Single Character
```python
word = "a" * 100000
Output: 100000
Explanation: All on same key, 1st position, 100000 pushes
```

---

## Test Cases

```python
class TestSolution:
    def __init__(self):
        self.solution = Solution()
    
    def test_example1(self):
        assert self.solution.minimumPushes("abcde") == 5
        print("✓ Example 1 passed")
    
    def test_example2(self):
        assert self.solution.minimumPushes("xyzxyzxyzxyz") == 12
        print("✓ Example 2 passed")
    
    def test_example3(self):
        assert self.solution.minimumPushes("aabbccddeeffgghhiiiiii") == 24
        print("✓ Example 3 passed")
    
    def test_single_char(self):
        assert self.solution.minimumPushes("a") == 1
        print("✓ Single character test passed")
    
    def test_all_same(self):
        assert self.solution.minimumPushes("aaaa") == 4
        print("✓ All same character test passed")
    
    def test_two_chars(self):
        # "ab" -> a:1, b:1 -> costs 1 + 1 = 2
        assert self.solution.minimumPushes("ab") == 2
        print("✓ Two characters test passed")
    
    def test_frequency_priority(self):
        # "aab" -> a:2, b:1 -> a gets position 0 (cost 1), b gets position 1 (cost 1)
        # Total: 2*1 + 1*1 = 3
        assert self.solution.minimumPushes("aab") == 3
        print("✓ Frequency priority test passed")
    
    def run_all(self):
        self.test_example1()
        self.test_example2()
        self.test_example3()
        self.test_single_char()
        self.test_all_same()
        self.test_two_chars()
        self.test_frequency_priority()
        print("\n✓✓✓ All tests passed! ✓✓✓")

# Run tests
if __name__ == "__main__":
    tester = TestSolution()
    tester.run_all()
```

### Run Output
```
✓ Example 1 passed
✓ Example 2 passed
✓ Example 3 passed
✓ Single character test passed
✓ All same character test passed
✓ Two characters test passed
✓ Frequency priority test passed

✓✓✓ All tests passed! ✓✓✓
```

---

## Why Greedy Works

### Proof by Exchange Argument

Suppose we have an optimal assignment where a character with **higher frequency** is assigned to a **higher-cost position** than a character with **lower frequency**.

**Example**: Let's say:
- Character A with frequency 5 is at position 8 (cost = 2)
- Character B with frequency 3 is at position 0 (cost = 1)

**Current cost**: 5×2 + 3×1 = 13

**After swapping**:
- Character A at position 0 (cost = 1)
- Character B at position 8 (cost = 2)

**New cost**: 5×1 + 3×2 = 11

Since 11 < 13, we found a better assignment by swapping. This contradicts the assumption that the original was optimal.

**Therefore**: In an optimal solution, characters must be sorted by frequency in descending order and assigned to positions in order of increasing cost.

---

## Key Takeaways

1. **Greedy is Optimal**: When costs increase uniformly, assigning high-frequency items to low-cost positions minimizes total cost

2. **Frequency Sorting**: The problem reduces to counting frequencies and sorting them efficiently

3. **Mathematical Pattern**: Cost follows a clear pattern: positions 0-7 cost 1, positions 8-15 cost 2, etc.

4. **Space Efficiency**: Only tracking 26 possible characters makes this O(1) space (effectively)

5. **Counter Usage**: Python's `Counter` from collections module simplifies frequency counting

---

## How to Use

### Local Testing
```bash
# Save solution to solution.py
python solution.py
```

### Running Tests
```bash
# If you have test file
python test_solution.py
```

### LeetCode Submission
1. Copy the `minimumPushes` method
2. Paste into LeetCode editor
3. Run and Submit

```python
class Solution:
    def minimumPushes(self, word: str) -> int:
        from collections import Counter
        freq = Counter(word)
        frequencies = sorted(freq.values(), reverse=True)
        total_cost = 0
        for i, count in enumerate(frequencies):
            cost = (i // 8) + 1
            total_cost += count * cost
        return total_cost
```

---

## Problem Resources

- **LeetCode Link**: https://leetcode.com/problems/minimum-number-of-pushes-to-type-word-ii/
- **Difficulty**: Medium
- **Topics**: Greedy, Hash Table, Counting, Sorting
- **Similar Problems**:
  - Rearrange Characters to Make Target String
  - Minimum Operations to Make Array Equal
  - Task Scheduler

---

## Interview Tips

1. **Clarify the problem**: Ensure you understand the keypad layout and cost structure
2. **Think aloud**: Explain why greedy approach works
3. **Start simple**: Begin with small examples before optimizing
4. **Optimize step-by-step**: Move from brute force to greedy solution
5. **Discuss tradeoffs**: Explain why frequency-based sorting is optimal

### Interview Question Variations
- "What if we had 10 keys instead of 8?"
- "What if different keys had different costs?"
- "How would you optimize for memory?"
- "Can you solve it without sorting?"

---

## Complexity Comparison

### Brute Force Approach (❌ Not recommended)
```python
# Try all possible permutations - O(26!)
# Time: O(26! × n)
# Space: O(26)
```

### Optimized Greedy Approach (✓ Recommended)
```python
# Count and sort - O(n + k log k)
# Time: O(n + 26 log 26) ≈ O(n)
# Space: O(26) ≈ O(1)
```

**Why Greedy is Better**: 
- Exponential vs Linear time complexity
- Provably optimal by exchange argument
- Easy to implement and understand

---

## Related Problems

| Problem | Difficulty | Concept |
|---------|-----------|---------|
| Task Scheduler | Medium | Greedy + Frequency Sorting |
| Reorganize String | Medium | Greedy + Max Heap |
| Distribute Candies to People | Easy | Math |
| Maximum Product Word Length | Medium | Bitmask DP |

---

## Author Notes

This problem beautifully demonstrates the power of **greedy algorithms** combined with **frequency analysis**. The key insight that high-frequency items should get low-cost slots applies to many real-world scenarios like:
- Cache optimization
- Load balancing
- Resource allocation
- Huffman coding

---

## License

MIT License - Feel free to use and modify for learning purposes!

---

## Contributing

Found a better approach or have suggestions? Feel free to contribute!

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

---

## Feedback

If this solution helped you or you have questions, please star ⭐ the repository!
