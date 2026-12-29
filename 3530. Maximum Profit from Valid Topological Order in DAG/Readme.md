# 3530. Maximum Profit from Valid Topological Order in DAG

**Platform:** LeetCode  
**Difficulty:** Hard  
**Topics:** Dynamic Programming, Bitmask DP, Graph, Topological Sorting

## Problem Statement

You are given a Directed Acyclic Graph (DAG) with `n` nodes labeled from `0` to `n-1`, represented by an array `edges`, where `edges[i] = [u, v]` indicates a directed edge from node `u` to node `v`.

Each node has an associated score given in an array `score`.

We need to process all nodes in a valid topological order. Each node is assigned a 1-based position.

The profit is calculated as:

`Profit = score[node] * position`

Return the maximum possible total profit among all valid topological orderings.

## Example

**Input:**
```python
n = 3
edges = [[0, 1], [0, 2]]
score = [1, 6, 3]
```

**Output:**
```python
25
```

**Explanation:**

The optimal topological order is `[0, 2, 1]`.

| Node | Position | Score | Profit |
|---|---:|---:|---:|
| 0 | 1 | 1 | 1 |
| 2 | 2 | 3 | 6 |
| 1 | 3 | 6 | 18 |

Total Profit = 1 + 6 + 18 = **25**.

## Approach: Bitmask Dynamic Programming

Since `n <= 22`, we can use Bitmask DP to explore valid node orderings efficiently.

### 1. Prerequisite Mask

Create an array `pre` to store the prerequisites of every node.

```python
pre = [0] * n

for u, v in edges:
    pre[v] |= (1 << u)
```

### 2. DP Initialization

Use a DP array of size `2^n`.

`dp[mask]` represents the maximum profit after processing the nodes represented by the bitmask.

```python
dp = [-1] * (1 << n)
dp[0] = 0
```

### 3. Calculate Position

The next node's position is:

```python
pos = mask.bit_count() + 1
```

### 4. Check Valid Nodes

A node can be selected if:
- It has not already been processed.
- All its prerequisite nodes have already been processed.

```python
if mask & (1 << i) == 0:
    if (pre[i] & mask) == pre[i]:
```

### 5. Update DP

Calculate the new profit and update the DP state:

```python
new_mask = mask | (1 << i)

profit = dp[mask] + score[i] * pos

dp[new_mask] = max(dp[new_mask], profit)
```

## Python Solution

```python
class Solution:
    def maxProfit(self, n: int, edges: List[List[int]], score: List[int]) -> int:

        pre = [0] * n

        for u, v in edges:
            pre[v] |= (1 << u)

        dp = [-1] * (1 << n)
        dp[0] = 0

        for mask in range(1 << n):

            if dp[mask] == -1:
                continue

            pos = mask.bit_count() + 1

            for i in range(n):

                if mask & (1 << i) == 0:

                    if (pre[i] & mask) == pre[i]:

                        new_mask = mask | (1 << i)

                        profit = dp[mask] + score[i] * pos

                        dp[new_mask] = max(dp[new_mask], profit)

        return dp[(1 << n) - 1]
```

## Complexity Analysis

- **Time Complexity:** `O(n * 2^n)` – We iterate through all possible bitmasks and check each node.
- **Space Complexity:** `O(2^n)` – The DP array stores the maximum profit for every possible subset of processed nodes.

## Key Concepts Learned

- Bitmask Dynamic Programming
- Topological Sorting
- Directed Acyclic Graph (DAG)
- Prerequisite Tracking
- State Transitions
- Python Bitwise Operators

## Important Python Functions

| Expression | Meaning |
|---|---|
| `1 << i` | Represents node `i` as a bit |
| `mask & (1 << i)` | Checks whether node `i` is processed |
| `mask | (1 << i)` | Adds node `i` to the mask |
| `mask.bit_count()` | Counts the number of processed nodes |

## LeetCode Problem Link

https://leetcode.com/problems/maximum-profit-from-valid-topological-order-in-dag/

## Conclusion

This problem demonstrates how Bitmask Dynamic Programming can be combined with graph prerequisites to find the optimal topological ordering.

Instead of generating every possible ordering, we store the maximum profit for each processed-node combination and build the optimal answer efficiently.
