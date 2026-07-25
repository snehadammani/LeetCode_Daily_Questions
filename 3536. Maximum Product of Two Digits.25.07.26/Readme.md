"""
Maximum Product of Two Digits
LeetCode 3536

Problem: Given a positive integer n, return the maximum product 
of any two digits in n.
"""

# ============================================================================
# APPROACH 1: SORTING (Most Straightforward)
# ============================================================================
class Solution1:
    def maximumProduct(self, n: int) -> int:
        """
        Extract all digits, sort in descending order, 
        multiply the two largest.
        
        Time Complexity: O(d log d) where d is number of digits (max 10)
        Space Complexity: O(d) for storing digits
        """
        digits = sorted(str(n), reverse=True)
        return int(digits[0]) * int(digits[1])


# ============================================================================
# APPROACH 2: SINGLE PASS - FIND TWO MAXIMUMS (Most Efficient)
# ============================================================================
class Solution2:
    def maximumProduct(self, n: int) -> int:
        """
        Single pass through digits to find two maximum values.
        
        Time Complexity: O(d) where d is number of digits
        Space Complexity: O(d)
        """
        digits = [int(d) for d in str(n)]
        
        max1 = max2 = 0  # Store two maximum values
        
        for digit in digits:
            if digit >= max1:
                max2 = max1      # Shift max1 to max2
                max1 = digit     # Update max1
            elif digit > max2:
                max2 = digit     # Update max2
        
        return max1 * max2


# ============================================================================
# APPROACH 3: USING HEAPQ (Alternative)
# ============================================================================
import heapq

class Solution3:
    def maximumProduct(self, n: int) -> int:
        """
        Use heapq.nlargest to find two largest digits.
        
        Time Complexity: O(d log k) where k=2
        Space Complexity: O(d)
        """
        digits = [int(d) for d in str(n)]
        max1, max2 = heapq.nlargest(2, digits)
        return max1 * max2


# ============================================================================
# TEST CASES
# ============================================================================
def test_solution():
    solutions = [Solution1(), Solution2(), Solution3()]
    
    test_cases = [
        (31, 3),      # [3, 1] -> 3 * 1 = 3
        (22, 4),      # [2, 2] -> 2 * 2 = 4
        (124, 8),     # [1, 2, 4] -> 4 * 2 = 8
        (99, 81),     # [9, 9] -> 9 * 9 = 81
        (10, 0),      # [1, 0] -> 1 * 0 = 0
        (123456789, 72),  # [1,2,3,4,5,6,7,8,9] -> 9 * 8 = 72
        (1000000000, 0),  # [1,0,0,...] -> 1 * 0 = 0
    ]
    
    for i, solution in enumerate(solutions, 1):
        print(f"\n{'='*60}")
        print(f"Testing Solution {i}: {solution.__class__.__name__}")
        print(f"{'='*60}")
        
        passed = 0
        for n, expected in test_cases:
            result = solution.maximumProduct(n)
            status = "✓ PASS" if result == expected else "✗ FAIL"
            print(f"{status} | n={n:>10} | Expected: {expected:>3} | Got: {result:>3}")
            if result == expected:
                passed += 1
        
        print(f"\nPassed: {passed}/{len(test_cases)}")


# ============================================================================
# EXPLANATION & COMPLEXITY ANALYSIS
# ============================================================================
"""
WHY SORTING IS THE BEST APPROACH:
1. Since we want the MAXIMUM product, we need the two LARGEST digits
2. The constraint is small (n ≤ 10^9 means max 10 digits)
3. Sorting is O(d log d) which is effectively O(1) with d ≤ 10

COMPLEXITY COMPARISON:
┌────────────────┬──────────────┬─────────────┐
│   Approach     │ Time         │ Space       │
├────────────────┼──────────────┼─────────────┤
│ Sorting        │ O(d log d)   │ O(d)        │
│ Two Pass       │ O(d)         │ O(d)        │
│ Heap           │ O(d log 2)   │ O(d)        │
└────────────────┴──────────────┴─────────────┘

KEY INSIGHTS:
• We only care about the TWO LARGEST digits
• All other digits are irrelevant
• Time complexity is dominated by digit extraction (O(log n))
• Space complexity is dominated by digit storage (O(log n))
"""

if __name__ == "__main__":
    test_solution()
