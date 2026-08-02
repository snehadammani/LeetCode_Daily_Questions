"""
Stone Game - LeetCode Problem
https://leetcode.com/problems/stone-game/

Alice and Bob play a game with piles of stones. There are an even number of piles 
arranged in a row, and each pile has a positive integer number of stones piles[i].

The objective is to end with the most stones. Alice starts first.
Each turn, a player takes the entire pile either from the beginning or from the end.

Return True if Alice wins, False otherwise.
"""


# ============================================================================
# SOLUTION 1: Mathematical Insight (Most Elegant - O(1))
# ============================================================================
class Solution1:
    """
    The key insight: Since there's an even number of piles and the total 
    number of stones is ODD, Alice can ALWAYS win!
    
    Why? Because Alice can choose to take all odd-indexed piles OR all 
    even-indexed piles, whichever has more stones. Since there's an even 
    number of piles, she can guarantee one strategy covers more than half.
    """
    def stoneGame(self, piles):
        """
        :type piles: List[int]
        :rtype: bool
        """
        return True


# ============================================================================
# SOLUTION 2: Dynamic Programming (Bottom-Up) - O(n²) time, O(n²) space
# ============================================================================
class Solution2:
    """
    DP Approach: 
    dp[i][j] = maximum advantage (score difference) the CURRENT player 
               can achieve when playing optimally on piles[i:j+1]
    
    Advantage = current_player_score - opponent_score
    
    If current player takes piles[i]:
        opponent plays optimally on piles[i+1:j+1] and gets advantage dp[i+1][j]
        so current player gets: piles[i] - dp[i+1][j]
    
    If current player takes piles[j]:
        opponent plays optimally on piles[i:j] and gets advantage dp[i][j-1]
        so current player gets: piles[j] - dp[i][j-1]
    
    Current player chooses the maximum: max(piles[i] - dp[i+1][j], piles[j] - dp[i][j-1])
    """
    def stoneGame(self, piles):
        """
        :type piles: List[int]
        :rtype: bool
        """
        n = len(piles)
        
        # dp[i][j] = max advantage current player can get from piles[i..j]
        dp = [[0] * n for _ in range(n)]
        
        # Base case: single pile
        for i in range(n):
            dp[i][i] = piles[i]
        
        # Fill the DP table
        # length: length of the subarray (2, 3, ..., n)
        for length in range(2, n + 1):
            for i in range(n - length + 1):
                j = i + length - 1
                # Current player takes either piles[i] or piles[j]
                # After taking, opponent plays optimally on remaining piles
                dp[i][j] = max(
                    piles[i] - dp[i+1][j],      # Take from left
                    piles[j] - dp[i][j-1]       # Take from right
                )
        
        # If dp[0][n-1] > 0, Alice wins
        return dp[0][n-1] > 0


# ============================================================================
# SOLUTION 3: Recursive with Memoization (Top-Down) - O(n²) time, O(n²) space
# ============================================================================
class Solution3:
    """
    Recursive approach with memoization.
    Helper function returns the maximum advantage (score difference) 
    a player can achieve on piles[i..j].
    """
    def stoneGame(self, piles):
        """
        :type piles: List[int]
        :rtype: bool
        """
        memo = {}
        
        def maxAdvantage(i, j):
            """
            Returns the maximum advantage (difference in scores) that 
            the current player can achieve playing optimally on piles[i..j]
            """
            if i > j:
                return 0
            
            if i == j:
                return piles[i]
            
            if (i, j) in memo:
                return memo[(i, j)]
            
            # Current player can take piles[i] or piles[j]
            # After taking, opponent plays optimally on remaining piles
            result = max(
                piles[i] - maxAdvantage(i + 1, j),    # Take from left
                piles[j] - maxAdvantage(i, j - 1)     # Take from right
            )
            
            memo[(i, j)] = result
            return result
        
        # If the advantage for Alice is > 0, she wins
        return maxAdvantage(0, len(piles) - 1) > 0


# ============================================================================
# SOLUTION 4: Alternative DP - Track Actual Scores (Clearer Logic)
# ============================================================================
class Solution4:
    """
    DP Approach:
    dp[i][j][0] = maximum stones Alice can get from piles[i..j] 
                  when it's her turn
    dp[i][j][1] = maximum stones Bob can get from piles[i..j] 
                  when it's his turn
    """
    def stoneGame(self, piles):
        """
        :type piles: List[int]
        :rtype: bool
        """
        n = len(piles)
        memo = {}
        
        def dp(i, j, is_alice_turn):
            """
            Returns the maximum stones the current player can get 
            from piles[i..j]
            """
            if i > j:
                return 0
            
            if (i, j, is_alice_turn) in memo:
                return memo[(i, j, is_alice_turn)]
            
            if is_alice_turn:
                # Alice's turn: she wants to maximize her score
                result = max(
                    piles[i] + dp(i + 1, j, False),      # Take from left
                    piles[j] + dp(i, j - 1, False)       # Take from right
                )
            else:
                # Bob's turn: he wants to maximize his score (minimize Alice's remaining)
                result = max(
                    piles[i] + dp(i + 1, j, True),       # Take from left
                    piles[j] + dp(i, j - 1, True)        # Take from right
                )
            
            memo[(i, j, is_alice_turn)] = result
            return result
        
        alice_score = dp(0, n - 1, True)
        total_score = sum(piles)
        bob_score = total_score - alice_score
        
        return alice_score > bob_score


# ============================================================================
# TEST CASES
# ============================================================================
def test():
    # Test all solutions
    solutions = [Solution1, Solution2, Solution3, Solution4]
    
    test_cases = [
        ([5, 3, 4, 5], True),
        ([3, 7, 2, 3], True),
        ([1, 100], True),
        ([100, 1, 1, 100], True),
    ]
    
    for idx, SolutionClass in enumerate(solutions, 1):
        print(f"\n{'='*60}")
        print(f"Solution {idx}: {SolutionClass.__doc__.split('(')[0].strip()}")
        print(f"{'='*60}")
        
        sol = SolutionClass()
        
        for piles, expected in test_cases:
            result = sol.stoneGame(piles)
            status = "✓ PASS" if result == expected else "✗ FAIL"
            print(f"{status} | Input: {piles} | Output: {result} | Expected: {expected}")


if __name__ == "__main__":
    test()


# ============================================================================
# COMPLEXITY COMPARISON
# ============================================================================
"""
SOLUTION 1 (Mathematical):
- Time Complexity:  O(1) - Instant, just returns True
- Space Complexity: O(1) - No extra space needed
- Pros: Simplest, fastest, most elegant
- Cons: Requires mathematical insight

SOLUTION 2 (DP - Bottom-Up):
- Time Complexity:  O(n²) - Fill (n×n) table
- Space Complexity: O(n²) - DP table
- Pros: Clear DP approach, easy to understand
- Cons: Extra space needed

SOLUTION 3 (Recursive with Memoization - Top-Down):
- Time Complexity:  O(n²) - Solve each subproblem once
- Space Complexity: O(n²) - Memoization dictionary + recursion stack
- Pros: Top-down approach, natural recursion
- Cons: Recursion overhead, stack space

SOLUTION 4 (DP with Actual Scores):
- Time Complexity:  O(n²)
- Space Complexity: O(n²)
- Pros: Clearer logic, tracks both players' scores
- Cons: More complex implementation

RECOMMENDED: Solution 1 for interviews (shows insight), 
             Solution 2 for learning (clear DP pattern)
"""
