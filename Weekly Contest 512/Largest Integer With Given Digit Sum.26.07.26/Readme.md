# Largest Integer With Given Digit Sum

A greedy algorithm solution to find the largest integer with at most n digits whose sum of digits equals s.

## Problem Statement

Given two non-negative integers `n` and `s`, return the **largest integer** that has at most `n` digits and whose sum of digits is `s`. If no such integer exists, return `-1`.

### Constraints
- `1 <= n <= 5`
- `0 <= s <= 100`

## Examples

### Example 1
```
Input: n = 2, s = 9
Output: 90

Explanation: The largest integer with at most 2 digits that has a sum of digits of 9 is 90.
```

### Example 2
```
Input: n = 2, s = 19
Output: -1

Explanation: There is no integer with at most 2 digits that has a sum of digits of 19.
(Maximum possible sum with 2 digits is 9 + 9 = 18)
```

### Example 3
```
Input: n = 5, s = 0
Output: 0

Explanation: The only non-negative integer whose digits sum to 0 is 0.
```

## Approach

The solution uses a **greedy algorithm** to maximize the resulting integer:

1. **Check Feasibility**: Verify if it's possible to create a number with digit sum `s`
   - Maximum possible digit sum = `9 * n` (all digits are 9)
   - If `s > 9 * n`, return `-1`

2. **Handle Edge Case**: If `s == 0`, return `0`

3. **Greedy Placement**: To maximize the value, place the largest digits in the leftmost positions
   - Iterate from left to right (position 0 to n-1)
   - At each position, place `min(9, remaining_sum)`
   - This ensures we use the largest possible digit while ensuring we can still reach the target sum

4. **Convert to Integer**: Build the final number from the digit array

### Why This Works

- To maximize a number, we want larger digits on the left
- By greedily placing `min(9, remaining_sum)` at each position, we ensure:
  - Each digit is as large as possible at that position
  - We have exactly `s` as our final digit sum
  - The remaining positions can always accommodate the remaining sum

## Solution

```python
class Solution(object):
    def largestInteger(self, n, s):
        """
        :type n: int
        :type s: int
        :rtype: int
        """
        # Check if it's possible to have sum s with at most n digits
        # Maximum possible sum is 9*n (all digits are 9)
        if s > 9 * n:
            return -1
        
        # Special case: if sum is 0, the only number is 0
        if s == 0:
            return 0
        
        # Create an array to store digits (initialized to 0)
        digits = [0] * n
        
        # Greedily fill from left to right
        remaining_sum = s
        for i in range(n):
            # Place the maximum possible digit (min of 9 and remaining sum)
            digits[i] = min(9, remaining_sum)
            remaining_sum -= digits[i]
        
        # Convert digit array to integer
        result = 0
        for digit in digits:
            result = result * 10 + digit
        
        return result
```

## Detailed Walkthrough

### Example 1: n=2, s=9
```
Step 1: Check feasibility
  - s (9) <= 9*n (18) ✓

Step 2: Initialize
  - digits = [0, 0]
  - remaining_sum = 9

Step 3: Greedy fill
  - i=0: digits[0] = min(9, 9) = 9
          remaining_sum = 0
  - i=1: digits[1] = min(9, 0) = 0
          remaining_sum = 0

Step 4: Convert to integer
  - result = 90
```

### Example 2: n=2, s=19
```
Step 1: Check feasibility
  - s (19) > 9*n (18) ✗
  - Return -1
```

### Example 3: n=5, s=0
```
Step 1: Check feasibility
  - s (0) <= 9*n (45) ✓

Step 2: Handle edge case
  - s == 0, return 0
```

## Complexity Analysis

### Time Complexity
- **O(n)**: We iterate through the digit array once to fill it, and once more to convert to integer
- Total: O(n) + O(n) = O(n)

### Space Complexity
- **O(n)**: We store an array of n digits

## Edge Cases

| Case | Input | Output | Notes |
|------|-------|--------|-------|
| Sum too large | n=2, s=19 | -1 | Sum exceeds max possible (9*2=18) |
| Sum is zero | n=5, s=0 | 0 | Special case handled separately |
| Single digit max | n=1, s=9 | 9 | Uses all available sum |
| Single digit insufficient | n=1, s=10 | -1 | Sum exceeds max for single digit |
| Large n, small s | n=5, s=1 | 10000 | Fills leftmost position, rest zeros |

## How to Use

### Python
```python
solution = Solution()
print(solution.largestInteger(2, 9))    # Output: 90
print(solution.largestInteger(2, 19))   # Output: -1
print(solution.largestInteger(5, 0))    # Output: 0
print(solution.largestInteger(1, 9))    # Output: 9
print(solution.largestInteger(3, 15))   # Output: 960
```

### Testing
```bash
python -m pytest test_solution.py
```

## Alternative Approaches Considered

### Brute Force (Not Recommended)
- Generate all possible n-digit numbers and check if digit sum equals s
- Time: O(10^n) - Exponential and impractical

### Backtracking
- Try all combinations of digits
- Time: O(n * 9^n) - Still exponential

**Greedy is optimal** because placing the largest digits leftmost is always the best choice.

## Key Insights

1. **Greedy Choice Property**: At each position, choosing the maximum possible digit never prevents us from reaching the target sum
2. **Digit Constraint**: Each digit can be at most 9, so if remaining sum > 9, we must place 9 and continue
3. **Left-to-Right Processing**: Processing from left to right maximizes the number's magnitude
4. **Mathematical Correctness**: The sum of all placed digits will always equal s due to the greedy construction

## Related Problems

- [1672. Richest Customer Wealth](https://leetcode.com/problems/richest-customer-wealth)
- [2243. Calculate Digit Sum of a String](https://leetcode.com/problems/calculate-digit-sum-of-a-string)
- [1567. Maximum Length of Subarray With Positive Product](https://leetcode.com/problems/maximum-length-of-subarray-with-positive-product)

## Difficulty

- **Level**: Easy
- **Points**: 3 pt.
- **Topics**: Greedy, Math, String/Array Manipulation

## License

This solution is provided as-is for educational purposes.

## Contributing

Feel free to submit issues and enhancement requests!

---

**Last Updated**: 2024
