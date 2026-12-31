# 1791. Find Center of Star Graph

**Difficulty:** Easy  
**Topic:** Graph Theory  
**Language:** Python

## Problem Statement

Given an undirected star graph with `n` nodes and `n-1` edges, find and return the center node.

A star graph is a graph in which one center node is directly connected to every other node.

## Example 1

**Input:**
```python
edges = [[1, 2], [2, 3], [4, 2]]
```

**Output:**
```python
2
```

**Explanation:**

Node `2` is connected to every other node, so it is the center.

## Approach: Using List Unpacking and Membership Operator

### Python Code

```python
class Solution:
    def findCenter(self, edges: List[List[int]]) -> int:
        a, b = edges[0]

        if a in edges[1]:
            return a
        return b
```

### Explanation

1. `a, b = edges[0]`: Extract the two nodes from the first edge using list unpacking.
2. `if a in edges[1]`: Check whether the first node is present in the second edge.
3. `return a`: If the condition is true, `a` is the common node and therefore the center.
4. `return b`: Otherwise, `b` must be the common node and is returned as the center.

### Dry Run

**Input:**
```python
edges = [[1, 2], [2, 3], [4, 2]]
```

| Step | Operation | Result |
|---|---|---|
| 1 | `a, b = edges[0]` | `a = 1`, `b = 2` |
| 2 | `a in edges[1]` | `1 in [2, 3]` |
| 3 | Condition | False |
| 4 | `return b` | `2` |

**Output:**
```python
2
```

## Why Does This Approach Work?

In a star graph, the center node is present in every edge.

Therefore, the first two edges must have one common node. By checking whether `a` exists in the second edge, we can identify the center. If it does not exist, `b` must be the center.

There is no need to traverse all the edges.

## Complexity Analysis

- **Time Complexity:** O(1) – Only the first two edges are checked.
- **Space Complexity:** O(1) – Only two variables are used.

## Python Concepts Used

- List indexing
- Multiple variable assignment (unpacking)
- Membership operator (`in`)
- Conditional statements (`if`)
- Return statement

## Key Takeaway

For a valid star graph, comparing only the first two edges is sufficient to find the center node because the center is their only common node.
