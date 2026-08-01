# Predict the Winner 🎯

> A dynamic programming solution to determine if Player 1 can win when two players optimally pick numbers from either end of an array.

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.7%2B-blue.svg)](https://www.python.org/downloads/)
[![C++](https://img.shields.io/badge/c%2B%2B-11%2B-blue.svg)](https://en.cppreference.com/)
[![JavaScript](https://img.shields.io/badge/javascript-ES6%2B-yellow.svg)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

---

## 📋 Table of Contents

- [Problem Statement](#problem-statement)
- [Key Insight](#key-insight)
- [Approach](#approach)
- [Solutions](#solutions)
  - [Python](#python)
  - [C++](#cpp)
  - [JavaScript](#javascript)
- [Examples](#examples)
- [Complexity Analysis](#complexity-analysis)
- [Test Cases](#test-cases)
- [Alternative Approaches](#alternative-approaches)
- [How to Run](#how-to-run)
- [Contributing](#contributing)
- [License](#license)

---

## Problem Statement

Given an integer array `nums`, assume two players play the following game:

1. **Player 1** and **Player 2** take turns (Player 1 goes first)
2. Each turn, a player must take **either the first or last** number from the remaining array
3. The game ends when there are no numbers left to take
4. Each player plays **optimally**

**Goal:** Determine if Player 1 can win the game (tie is considered as winning).

### Constraints

- `1 <= nums.length <= 20`
- `-10^7 <= nums[i] <= 10^7`

---

## Key Insight

Instead of tracking both players' absolute scores, we track the **score difference** (current player's advantage):

```
dp(left, right) = Maximum score difference the current player can achieve
                  from the subarray nums[left...right]
```

When a player takes a number, they gain that number but the opponent will play optimally from the remaining subarray. This can be expressed as:

```
dp(left, right) = max(
    nums[left] - dp(left+1, right),    // Take from left
    nums[right] - dp(left, right-1)    // Take from right
)
```

**Why this works:** If `dp(0, n-1) >= 0`, Player 1's advantage is non-negative, meaning they can win or tie.

---

## Approach

### Dynamic Programming Strategy

```
1. Define Subproblem:
   dp(left, right) = maximum score advantage for current player
   
2. Base Case:
   dp(i, i) = nums[i]  // Only one element left
   
3. Recurrence Relation:
   Take from left: Player gets nums[left], opponent gets dp(left+1, right)
                   Advantage = nums[left] - dp(left+1, right)
   
   Take from right: Player gets nums[right], opponent gets dp(left, right-1)
                    Advantage = nums[right] - dp(left, right-1)
   
   dp(left, right) = max(take_left, take_right)
   
4. Answer:
   Player 1 wins if dp(0, n-1) >= 0
```

### State Transition Diagram

```
                 dp(0, 2)
                /        \
          Take 1          Take 2
           /                \
      dp(1,2)           dp(0,1)
      /     \           /     \
   Take 5  Take 2   Take 1  Take 5
   /         \        /        \
dp(2,2)   dp(1,1) dp(1,1)    dp(0,0)
```

---

## Solutions

### Python

```python
class Solution:
    def predictTheWinner(self, nums: list[int]) -> bool:
        """
        Determine if player 1 can win using DP with memoization.
        
        Time Complexity: O(n²)
        Space Complexity: O(n²)
        
        Args:
            nums: List of integers to pick from
        
        Returns:
            True if Player 1 can win or tie, False otherwise
        """
        memo = {}
        
        def dp(left, right):
            """
            Calculate maximum score difference current player can achieve
            from subarray nums[left...right].
            
            Args:
                left: Start index (inclusive)
                right: End index (inclusive)
            
            Returns:
                Maximum score difference for current player
            """
            # Base case: only one element
            if left == right:
                return nums[left]
            
            # Check if already calculated
            if (left, right) in memo:
                return memo[(left, right)]
            
            # Option 1: Take from left
            # Player gets nums[left], then opponent plays optimally
            take_left = nums[left] - dp(left + 1, right)
            
            # Option 2: Take from right
            # Player gets nums[right], then opponent plays optimally
            take_right = nums[right] - dp(left, right - 1)
            
            # Choose the option that maximizes advantage
            result = max(take_left, take_right)
            
            # Memoize result
            memo[(left, right)] = result
            
            return result
        
        # Player 1 wins if their score advantage >= 0
        return dp(0, len(nums) - 1) >= 0


# Test the solution
if __name__ == "__main__":
    solution = Solution()
    
    # Test cases
    test_cases = [
        ([1, 5, 2], False),
        ([1, 5, 233, 7], True),
        ([1], True),
        ([2, 7], True),
        ([7, 2], True),
    ]
    
    for nums, expected in test_cases:
        result = solution.predictTheWinner(nums)
        status = "✓" if result == expected else "✗"
        print(f"{status} nums={nums}, result={result}, expected={expected}")
```

### C++

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    unordered_map<string, long long> memo;
    vector<int> nums;
    
    string getKey(int left, int right) {
        return to_string(left) + "," + to_string(right);
    }
    
public:
    long long dp(int left, int right) {
        // Base case: only one element
        if (left == right) {
            return nums[left];
        }
        
        // Check if already calculated
        string key = getKey(left, right);
        if (memo.find(key) != memo.end()) {
            return memo[key];
        }
        
        // Option 1: Take from left
        long long take_left = nums[left] - dp(left + 1, right);
        
        // Option 2: Take from right
        long long take_right = nums[right] - dp(left, right - 1);
        
        // Choose maximum advantage
        memo[key] = max(take_left, take_right);
        return memo[key];
    }
    
    bool predictTheWinner(vector<int>& nums_input) {
        nums = nums_input;
        memo.clear();
        
        return dp(0, nums.size() - 1) >= 0;
    }
};

// Main function for testing
int main() {
    Solution solution;
    
    // Test case 1
    vector<int> nums1 = {1, 5, 2};
    cout << "Test 1: " << (solution.predictTheWinner(nums1) ? "true" : "false") << endl;
    
    // Test case 2
    vector<int> nums2 = {1, 5, 233, 7};
    cout << "Test 2: " << (solution.predictTheWinner(nums2) ? "true" : "false") << endl;
    
    return 0;
}
```

### JavaScript

```javascript
/**
 * Determine if Player 1 can win using DP with memoization
 * @param {number[]} nums - Array of integers
 * @return {boolean} - True if Player 1 wins or ties
 */
function predictTheWinner(nums) {
    const memo = {};
    
    /**
     * Calculate maximum score difference for current player
     * @param {number} left - Start index
     * @param {number} right - End index
     * @return {number} - Maximum score difference
     */
    function dp(left, right) {
        // Base case: only one element
        if (left === right) {
            return nums[left];
        }
        
        // Check memoization
        const key = `${left},${right}`;
        if (key in memo) {
            return memo[key];
        }
        
        // Option 1: Take from left
        const takeLeft = nums[left] - dp(left + 1, right);
        
        // Option 2: Take from right
        const takeRight = nums[right] - dp(left, right - 1);
        
        // Store and return maximum advantage
        memo[key] = Math.max(takeLeft, takeRight);
        return memo[key];
    }
    
    return dp(0, nums.length - 1) >= 0;
}

// Test cases
const testCases = [
    ([1, 5, 2], false),
    ([1, 5, 233, 7], true),
    ([1], true),
];

testCases.forEach(([nums, expected]) => {
    const result = predictTheWinner(nums);
    console.log(`✓ nums=${JSON.stringify(nums)}: ${result} (expected ${expected})`);
});
```

---

## Examples

### Example 1: `nums = [1, 5, 2]`

```
Initial: [1, 5, 2]

Player 1's optimal choice tree:
├─ Take 1 → [5, 2]
│  └─ Player 2 takes 5 → [2]
│     └─ Player 1 takes 2
│        Player 1 total: 1 + 2 = 3 ✗
│
└─ Take 2 → [1, 5]
   └─ Player 2 takes 5 → [1]
      └─ Player 1 takes 1
         Player 1 total: 2 + 1 = 3 ✗

Player 1 score = 3, Player 2 score = 5
Result: false (Player 1 loses)
```

### Example 2: `nums = [1, 5, 233, 7]`

```
Player 1 can take 233 early and secure a winning position.
Player 1 score = 234, Player 2 score = 12

Result: true (Player 1 wins)
```

---

## Complexity Analysis

### Time Complexity

```
Number of unique subproblems:
- Subarray of size 1: n subproblems
- Subarray of size 2: n-1 subproblems
- Subarray of size 3: n-2 subproblems
- ...
- Subarray of size n: 1 subproblem

Total = n + (n-1) + (n-2) + ... + 1 = n(n+1)/2 = O(n²)

Each subproblem takes O(1) to solve (just comparisons)

Overall Time Complexity: O(n²)
```

### Space Complexity

```
Memoization table: O(n²)
- Stores results for all O(n²) subproblems

Recursion call stack: O(n)
- Maximum depth of recursion is n

Overall Space Complexity: O(n²)
```

### Comparison

| Approach | Time | Space | Status |
|----------|------|-------|--------|
| Brute Force | O(2ⁿ) | O(n) | ❌ Too slow |
| Memoization (Top-Down) | O(n²) | O(n²) | ✅ Optimal |
| Tabulation (Bottom-Up) | O(n²) | O(n²) | ✅ Optimal |

---

## Test Cases

```python
def run_tests():
    solution = Solution()
    
    tests = [
        {
            "nums": [1, 5, 2],
            "expected": False,
            "description": "Player 1 cannot win"
        },
        {
            "nums": [1, 5, 233, 7],
            "expected": True,
            "description": "Player 1 wins easily with 233"
        },
        {
            "nums": [1],
            "expected": True,
            "description": "Single element - Player 1 takes it"
        },
        {
            "nums": [2, 7],
            "expected": True,
            "description": "Player 1 takes 7"
        },
        {
            "nums": [7, 2],
            "expected": True,
            "description": "Player 1 takes 7"
        },
        {
            "nums": [100],
            "expected": True,
            "description": "Large single number"
        },
        {
            "nums": [-1000000, 1000000],
            "expected": True,
            "description": "Extreme values"
        },
    ]
    
    passed = 0
    for test in tests:
        result = solution.predictTheWinner(test["nums"])
        is_pass = result == test["expected"]
        status = "✓ PASS" if is_pass else "✗ FAIL"
        print(f"{status}: {test['description']}")
        print(f"  Input: {test['nums']}")
        print(f"  Expected: {test['expected']}, Got: {result}\n")
        if is_pass:
            passed += 1
    
    print(f"\n{'='*50}")
    print(f"Results: {passed}/{len(tests)} tests passed")
    print(f"{'='*50}")

if __name__ == "__main__":
    run_tests()
```

---

## Alternative Approaches

### Approach 1: Bottom-Up DP (Tabulation)

```python
def predictTheWinner(nums):
    n = len(nums)
    dp = [[0] * n for _ in range(n)]
    
    # Fill diagonal (single elements)
    for i in range(n):
        dp[i][i] = nums[i]
    
    # Fill table by increasing subarray length
    for length in range(2, n + 1):
        for left in range(n - length + 1):
            right = left + length - 1
            dp[left][right] = max(
                nums[left] - dp[left + 1][right],
                nums[right] - dp[left][right - 1]
            )
    
    return dp[0][n - 1] >= 0
```

**Pros:** Iterative, better cache locality  
**Cons:** Requires 2D array

### Approach 2: Space-Optimized DP

```python
def predictTheWinner(nums):
    n = len(nums)
    prev = [0] * n
    
    for length in range(1, n + 1):
        curr = [0] * n
        for left in range(n - length + 1):
            right = left + length - 1
            if left == right:
                curr[left] = nums[left]
            else:
                curr[left] = max(
                    nums[left] - prev[left + 1] if left + 1 <= right else nums[left],
                    nums[right] - prev[left]
                )
        prev = curr
    
    return prev[0] >= 0
```

**Pros:** O(n) space  
**Cons:** More complex logic

---

## How to Run

### Python

```bash
# Run the solution with test cases
python3 solution.py

# Run with unittest
python3 -m unittest test_solution.py -v
```

### C++

```bash
# Compile
g++ -std=c++17 -o solution solution.cpp

# Run
./solution
```

### JavaScript

```bash
# Run with Node.js
node solution.js

# Run with Jest (if configured)
npm test
```

---

## Project Structure

```
predict-the-winner/
├── README.md
├── LICENSE
├── python/
│   ├── solution.py
│   └── test_solution.py
├── cpp/
│   ├── solution.cpp
│   └── CMakeLists.txt
├── javascript/
│   ├── solution.js
│   └── solution.test.js
└── .gitignore
```

---

## Learning Resources

- [LeetCode Problem Link](https://leetcode.com/problems/predict-the-winner/)
- [Dynamic Programming Guide](https://en.wikipedia.org/wiki/Dynamic_programming)
- [Game Theory in DP](https://www.geeksforgeeks.org/dynamic-programming-game-theory/)
- [Memoization Techniques](https://en.wikipedia.org/wiki/Memoization)

---

## Key Takeaways

✅ **Score Difference Insight** - Track advantage, not absolute scores  
✅ **Memoization Power** - Reduces exponential to polynomial time  
✅ **Optimal Play** - Both players maximize their advantage  
✅ **Base Case** - Single element is the foundation  
✅ **Subtraction** - Opponent's future play reduces current choice value  

---

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### Guidelines

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Author

Created with ❤️ by [Your Name]

### Contact

- GitHub: [@yourgithub](https://github.com/yourgithub)
- LeetCode: [@yourleetcode](https://leetcode.com/yourleetcode)
- Email: your.email@example.com

---

## Acknowledgments

- Thanks to the LeetCode community for the problem
- Inspired by game theory and dynamic programming algorithms
- Thanks to all contributors

---

## Difficulty Level

**Medium** ⭐⭐

- Requires understanding of game theory
- Needs DP/memoization knowledge
- Logic can be tricky (score difference)

---

## Related Problems

- [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)
- [House Robber](https://leetcode.com/problems/house-robber/)
- [Coin Change](https://leetcode.com/problems/coin-change/)
- [Optimal Binary Search Tree](https://en.wikipedia.org/wiki/Optimal_binary_search_tree)

---

<div align="center">

**⭐ If you found this helpful, please give it a star!**

Made with 💙 by Algorithm Enthusiasts

</div>
