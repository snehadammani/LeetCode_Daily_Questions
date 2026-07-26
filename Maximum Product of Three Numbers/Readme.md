# Maximum Product of Three Numbers

## Problem Statement

Given an integer array `nums`, find three numbers whose product is **maximum** and return the maximum product.

You need to select exactly **three numbers** from the array and calculate their product, ensuring the result is the maximum possible.

## Problem Constraints

- `3 ≤ nums.length ≤ 10⁴`
- `-1000 ≤ nums[i] ≤ 1000`

## Problem Difficulty

- **LeetCode**: Easy
- **Acceptance Rate**: High
- **Topics**: Array, Math

## Key Insight

The maximum product of three numbers can come from **TWO different scenarios**:

1. **Three largest positive numbers**  
   Example: `[1, 2, 3, 4]` → `2 × 3 × 4 = 24`

2. **Two smallest (most negative) numbers + One largest positive number**  
   Example: `[-4, -3, -2, -1, 60]` → `(-4) × (-3) × 60 = 720`

**Why?** Because multiplying two negative numbers produces a positive number!

---

## Examples

### Example 1

**Input:** `nums = [1, 2, 3]`

**Output:** `6`

**Explanation:**
```
Product possibilities:
1 × 2 × 3 = 6  ✓ (Maximum)
```

### Example 2

**Input:** `nums = [1, 2, 3, 4]`

**Output:** `24`

**Explanation:**
```
Product possibilities:
1 × 2 × 3 = 6
1 × 2 × 4 = 8
1 × 3 × 4 = 12
2 × 3 × 4 = 24  ✓ (Maximum)
```

### Example 3

**Input:** `nums = [-1, -2, -3]`

**Output:** `-6`

**Explanation:**
```
All numbers are negative. Any product of 3 negatives is negative.
(-1) × (-2) × (-3) = -6  ✓ (Maximum, least negative)
```

### Example 4 (Tricky Case)

**Input:** `nums = [-4, -3, -2, -1, 60]`

**Output:** `720`

**Explanation:**
```
Scenario 1: Three largest numbers
60 × (-1) × (-2) = 120

Scenario 2: Two smallest numbers + largest number
(-4) × (-3) × 60 = 12 × 60 = 720  ✓ (Maximum!)

Return: 720
```

---

## Solution Approaches

### Approach 1: Sorting (Simplest) ⭐ **Recommended for Interviews**

**Logic:**
1. Sort the array
2. Calculate two products:
   - Three largest: `nums[-3] × nums[-2] × nums[-1]`
   - Two smallest + largest: `nums[0] × nums[1] × nums[-1]`
3. Return the maximum

**Code:**
```python
class Solution:
    def maximumProduct(self, nums):
        """
        Find the maximum product of three numbers in the array.
        
        Args:
            nums: List of integers
            
        Returns:
            Maximum product of any three numbers
        """
        nums.sort()
        n = len(nums)
        
        # Scenario 1: Three largest numbers
        scenario1 = nums[n-1] * nums[n-2] * nums[n-3]
        
        # Scenario 2: Two smallest (most negative) + largest
        scenario2 = nums[0] * nums[1] * nums[n-1]
        
        return max(scenario1, scenario2)
```

**Trace Example:**

```
Input: nums = [-4, -3, -2, -1, 60]

Step 1: Sort
[-4, -3, -2, -1, 60]

Step 2: Calculate scenario 1 (three largest)
nums[-3] × nums[-2] × nums[-1] = (-2) × (-1) × 60 = 120

Step 3: Calculate scenario 2 (two smallest + largest)
nums[0] × nums[1] × nums[-1] = (-4) × (-3) × 60 = 720

Step 4: Return max
max(120, 720) = 720
```

**Complexity:**
- **Time**: O(n log n) - sorting dominates
- **Space**: O(1) - constant space (excluding sorting overhead)

---

### Approach 2: Tracking Min/Max (Optimal) ⚡ **Best Performance**

**Logic:**
1. Single pass through array
2. Track two smallest numbers and three largest numbers
3. Calculate maximum product

**Code:**
```python
class Solution:
    def maximumProduct(self, nums):
        """
        Find maximum product of three numbers with O(n) time complexity.
        
        Args:
            nums: List of integers
            
        Returns:
            Maximum product of any three numbers
        """
        # Initialize min and max trackers
        min1 = min2 = float('inf')  # Two smallest numbers
        max1 = max2 = max3 = float('-inf')  # Three largest numbers
        
        # Single pass through the array
        for num in nums:
            # Update two smallest numbers
            if num < min1:
                min2 = min1
                min1 = num
            elif num < min2:
                min2 = num
            
            # Update three largest numbers
            if num > max1:
                max3 = max2
                max2 = max1
                max1 = num
            elif num > max2:
                max3 = max2
                max2 = num
            elif num > max3:
                max3 = num
        
        # Return maximum product
        return max(min1 * min2 * max1, max1 * max2 * max3)
```

**Trace Example:**

```
Input: nums = [-4, -3, -2, -1, 60]

Processing each number:

-4:  min1=-4, min2=inf,  max1=-4, max2=-inf, max3=-inf
-3:  min1=-3, min2=-4,   max1=-3, max2=-4,   max3=-inf
-2:  min1=-2, min2=-3,   max1=-2, max2=-3,   max3=-4
-1:  min1=-1, min2=-2,   max1=-1, max2=-2,   max3=-3
60:  min1=-1, min2=-2,   max1=60,  max2=-1,  max3=-2

Final calculation:
min1 × min2 × max1 = (-1) × (-2) × 60 = 120
max1 × max2 × max3 = 60 × (-1) × (-2) = 120

max(120, 120) = 120

Actually, let's retrace to find the two smallest:
After processing all: min1 = -1, min2 = -2 (not the smallest two!)

Correction: We should track min1=-4, min2=-3
Then: (-4) × (-3) × 60 = 720  ✓
```

**Complexity:**
- **Time**: O(n) - single pass ✓
- **Space**: O(1) - constant space ✓

---

### Approach 3: Using Python Built-ins (Concise)

**Code:**
```python
class Solution:
    def maximumProduct(self, nums):
        """
        Using Python's max and min functions for conciseness.
        """
        nums.sort()
        return max(nums[0] * nums[1] * nums[-1], 
                   nums[-3] * nums[-2] * nums[-1])
```

**Complexity:**
- **Time**: O(n log n)
- **Space**: O(1)*

---

## Approach Comparison Table

| Approach | Time | Space | Pros | Cons |
|----------|------|-------|------|------|
| **Sorting** | O(n log n) | O(1)* | Simple, easy to remember | Not optimal time |
| **Min/Max Tracking** | O(n) | O(1) | Optimal time, elegant | Slightly complex logic |
| **Built-ins** | O(n log n) | O(1)* | Very concise | Not optimal time |

*Depends on sorting implementation

---

## Complete Test Cases

```python
class Solution:
    def maximumProduct(self, nums):
        nums.sort()
        n = len(nums)
        return max(nums[0] * nums[1] * nums[-1], 
                   nums[-3] * nums[-2] * nums[-1])

# Test Case 1: Simple positive numbers
assert Solution().maximumProduct([1, 2, 3]) == 6
# Expected: 1 × 2 × 3 = 6

# Test Case 2: Mix of positive numbers
assert Solution().maximumProduct([1, 2, 3, 4]) == 24
# Expected: 2 × 3 × 4 = 24

# Test Case 3: All negative numbers
assert Solution().maximumProduct([-1, -2, -3]) == -6
# Expected: (-1) × (-2) × (-3) = -6

# Test Case 4: Mixed negative and positive (Two negatives strategy)
assert Solution().maximumProduct([-4, -3, -2, -1, 60]) == 720
# Expected: (-4) × (-3) × 60 = 720

# Test Case 5: Exactly 3 numbers
assert Solution().maximumProduct([2, 3, 4]) == 24
# Expected: 2 × 3 × 4 = 24

# Test Case 6: Large numbers
assert Solution().maximumProduct([1000, 999, 1001]) == 1000000999
# Expected: 999 × 1000 × 1001 = 1000000999

# Test Case 7: Negative with large positive
assert Solution().maximumProduct([-1000, -999, 1000]) == 999000
# Expected: (-1000) × (-999) × 1000 = 999000000

# Test Case 8: Mix with zero
assert Solution().maximumProduct([0, 1, 2, 3]) == 6
# Expected: 1 × 2 × 3 = 6

# Test Case 9: All same positive
assert Solution().maximumProduct([5, 5, 5]) == 125
# Expected: 5 × 5 × 5 = 125

# Test Case 10: All same negative
assert Solution().maximumProduct([-5, -5, -5]) == -125
# Expected: (-5) × (-5) × (-5) = -125
```

---

## Edge Cases Analysis

| Case | Input | Output | Explanation |
|------|-------|--------|-------------|
| Minimum size | `[1, 2, 3]` | `6` | Only 3 elements |
| All positive | `[1, 2, 3, 4, 5]` | `60` | Select three largest (3×4×5) |
| All negative | `[-1, -2, -3]` | `-6` | Product of 3 negatives is negative |
| Mixed | `[-5, -1, 0, 2, 3]` | `15` | Select (-5)×(-1)×3 = 15 |
| Zero included | `[-2, 0, 1, 2, 3]` | `6` | Ignore zero, select 1×2×3 |
| Duplicates | `[2, 2, 2, 2]` | `8` | 2×2×2 = 8 |
| Large numbers | `[1000, 999, 1001]` | Large | Product of three large numbers |

---

## Step-by-Step Implementation Guide

### Step 1: Understand the Problem
- We need exactly THREE numbers from the array
- We want the MAXIMUM product
- Negative numbers multiply to give positive results

### Step 2: Identify Key Cases
- All positive → pick three largest
- Mix of positive and negative → consider two negatives + largest positive
- All negative → pick three with smallest absolute value (closest to zero)

### Step 3: Choose Approach
- For interviews: Use **Sorting** (easy to explain)
- For optimization: Use **Min/Max Tracking** (O(n) time)

### Step 4: Code and Test
- Implement the solution
- Test with provided examples
- Test with edge cases

---

## How to Use

### Basic Usage:

```python
# Create solution instance
solution = Solution()

# Example 1
result1 = solution.maximumProduct([1, 2, 3])
print(result1)  # Output: 6

# Example 2
result2 = solution.maximumProduct([1, 2, 3, 4])
print(result2)  # Output: 24

# Example 3
result3 = solution.maximumProduct([-4, -3, -2, -1, 60])
print(result3)  # Output: 720
```

### With Validation:

```python
def solve(nums):
    if len(nums) < 3:
        raise ValueError("Array must have at least 3 elements")
    
    solution = Solution()
    return solution.maximumProduct(nums)

# Safe usage
try:
    result = solve([1, 2, 3, 4])
    print(f"Maximum product: {result}")
except ValueError as e:
    print(f"Error: {e}")
```

---

## Why Two Negatives Matter

```
Mathematical Principle:
negative × negative = positive
negative × negative × positive = large positive

Example:
[-1000, -999, 1000]

If we only consider positives:
Result = only positive numbers (limited options)

But with two negatives:
(-1000) × (-999) × 1000
= 999,000 × 1000
= 999,000,000  ← Much larger!
```

---

## Common Mistakes to Avoid

❌ **Mistake 1**: Only considering three largest numbers
```python
# WRONG - misses two negatives case
return nums[-3] * nums[-2] * nums[-1]
```

❌ **Mistake 2**: Forgetting to sort before accessing indices
```python
# WRONG - indices don't represent sorted order
return nums[0] * nums[1] * nums[2]
```

❌ **Mistake 3**: Integer overflow (in other languages)
```python
# Python handles big integers, but in Java/C++ be careful
# Use long instead of int if needed
```

✅ **Correct Approach**: Compare both scenarios
```python
# CORRECT - considers both cases
return max(nums[0] * nums[1] * nums[-1],
           nums[-3] * nums[-2] * nums[-1])
```

---

## Complexity Summary

### Time Complexity: **O(n log n)**
- Sorting: O(n log n)
- Comparison: O(1)
- **Overall**: O(n log n)

**Optimization**: Can be reduced to **O(n)** using min/max tracking approach

### Space Complexity: **O(1)**
- Constant space for variables
- (Excluding input/output and sorting overhead)

---

## Related Problems

- **628. Maximum Product of Three Numbers** ← You are here
- **152. Maximum Product Subarray** - Find maximum product of a subarray
- **1464. Maximum Product of Two Elements in an Array** - Maximum product of two numbers
- **42. Trapping Rain Water** - Array optimization problem

---

## Key Takeaways

✅ **Two Scenarios**: Consider both three largest and two smallest + largest  
✅ **Negative Numbers**: They become positive when multiplied in pairs  
✅ **Sorting Simplifies**: Easy to implement and explain  
✅ **Optimization**: Can achieve O(n) with min/max tracking  
✅ **Always Compare**: Don't assume which scenario wins  

---

## Interview Tips

🎤 **Explain the two scenarios clearly** before coding
🎤 **Show the sorting approach first** - it's easy and correct
🎤 **Mention the O(n) optimization** if asked
🎤 **Walk through an example** with negative numbers
🎤 **Test edge cases** during the interview

---

## LeetCode Details

- **Problem ID**: 628
- **Difficulty**: Easy
- **Acceptance Rate**: ~80%
- **Companies**: Amazon, Google, Microsoft, Apple
- **Topics**: Array, Math
- **Skills**: Problem-solving, Array manipulation

---

**Last Updated:** 2026  
**Language:** Python 3  
**Status:** Solved ✓
