# Q2. Count Dominant Nodes in a Binary Tree

**Difficulty:** Medium
**Points:** 4 pt.
**Contest:** Weekly Contest 511

---

## Problem Statement

You are given the `root` of a complete binary tree.

A node `x` is called **dominant** if its value is equal to the maximum value among all nodes in the subtree rooted at `x`.

Return the number of dominant nodes in the tree.

---

## Examples

### Example 1

```text
        5
      /   \
     3     8
    / \   / \
   2   4 7   1

Input:  root = [5,3,8,2,4,7,1]
Output: 5

Explanation:
- The leaf nodes with values 2, 4, 7, and 1 are dominant.
- The node with value 8 is dominant because its value is the maximum value
  in its subtree [8, 7, 1].
- Thus, the answer is 5.
```

### Example 2

```text
          1
        /   \
       2     3
      / \
     1   2

Input:  root = [1,2,3,1,2]
Output: 4

Explanation:
- The leaf nodes with values 1, 2, and 3 are dominant.
- The node with value 2 whose subtree is [2, 1, 2] is dominant because its
  value is the maximum value in its subtree.
- Thus, the answer is 4.
```

---

## Constraints

```text
The number of nodes in the tree is in the range [1, 10^5].
1 <= Node.val <= 10^9
The tree is guaranteed to be a complete binary tree.
```

---

## Approach

This is solved with a **post-order DFS (bottom-up recursion)**. For every node, we need to know the maximum value in its *entire* subtree — and the only way to know that efficiently is to first process the children, then use their results to compute the current node's answer.

### Key Insight

- A node is **dominant** if its value equals the maximum value found anywhere in its own subtree (itself + left subtree + right subtree).
- **Every leaf node is automatically dominant** — since a leaf's subtree consists only of itself, its value is trivially the maximum of that subtree.
- To know a node's subtree maximum, we must already know the subtree maximums of its left and right children — this naturally leads to a **post-order traversal**: process left, then right, then use both results to evaluate the current node.

### Steps

1. Write a recursive DFS function that returns the **maximum value in the subtree rooted at the current node**.
2. At each node:
   - Recursively get the max value from the left subtree.
   - Recursively get the max value from the right subtree.
   - Compute `subtree_max = max(node.val, left_max, right_max)`.
   - If `node.val == subtree_max`, increment the dominant node counter.
3. Return `subtree_max` up to the parent call so it can be used in the comparison one level up.
4. Use an instance variable (or similar) to keep a running count, since the return value of the recursive function is reserved for passing the subtree maximum upward.

### Dry Run (Example 1)

```text
        5
      /   \
     3     8
    / \   / \
   2   4 7   1
```

| Node | Subtree Max | Dominant? |
|------|-------------|-----------|
| 2 (leaf) | 2 | ✅ |
| 4 (leaf) | 4 | ✅ |
| 7 (leaf) | 7 | ✅ |
| 1 (leaf) | 1 | ✅ |
| 3 | max(3,2,4) = 4 | ❌ (3 ≠ 4) |
| 8 | max(8,7,1) = 8 | ✅ |
| 5 (root) | max(5,4,8) = 8 | ❌ (5 ≠ 8) |

**Total dominant nodes = 5** (2, 4, 7, 1, 8) ✅ matches expected output.

---

## Python Code

```python
# Definition for a binary tree node.
# class TreeNode(object):
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution(object):
    def countDominantNodes(self, root):
        """
        :type root: Optional[TreeNode]
        :rtype: int
        """
        self.count = 0

        def dfs(node):
            if not node:
                return float('-inf')

            left_max = dfs(node.left)
            right_max = dfs(node.right)

            subtree_max = max(node.val, left_max, right_max)

            if node.val == subtree_max:
                self.count += 1

            return subtree_max

        dfs(root)
        return self.count
```

---

## Code Explanation (Function by Function)

### `countDominantNodes(self, root)`

The main entry point of the solution.

1. **`self.count = 0`** — initializes an instance-level counter to track how many dominant nodes have been found so far. An instance variable is used (instead of a local variable) because the recursive helper `dfs` needs to update this value across many nested calls, while its own return value is used for a different purpose (passing subtree maximums upward).
2. **`dfs(root)`** — kicks off the recursive traversal starting from the root node.
3. **`return self.count`** — after the full traversal completes, returns the total number of dominant nodes found.

### `dfs(node)` — the recursive helper

This function does two things at once: it **counts dominant nodes** as a side effect, and it **returns the maximum value in the subtree rooted at `node`** so the caller (its parent) can use that value.

1. **Base case — `if not node: return float('-inf')`**
   Handles the case where a child doesn't exist (i.e., `None`). Returning negative infinity ensures that a missing child never wrongly becomes the "maximum" when compared using `max()` in the parent call — it's always overridden by any real node value.

2. **`left_max = dfs(node.left)`**
   Recursively processes the left subtree first. This call returns the maximum value found anywhere within the left subtree, and as a side effect, increments `self.count` for any dominant nodes discovered there.

3. **`right_max = dfs(node.right)`**
   Same idea, but for the right subtree.

4. **`subtree_max = max(node.val, left_max, right_max)`**
   Combines the current node's own value with the maximums returned by both children to determine the maximum value across the *entire* subtree rooted at the current node.

5. **`if node.val == subtree_max: self.count += 1`**
   This is the actual dominance check. If the current node's value is equal to the maximum of its whole subtree, it qualifies as dominant, so the counter is incremented.

6. **`return subtree_max`**
   Passes the subtree maximum back up to the parent call, so the parent can include it in its own `max()` calculation — this is what makes the bottom-up (post-order) approach work.

---

## Complexity Analysis

**Time Complexity:** `O(n)`
Each node is visited exactly once during the DFS traversal.

**Space Complexity:** `O(h)`
Where `h` is the height of the tree, due to the recursion call stack. Since the tree is guaranteed to be a **complete binary tree**, its height is `O(log n)`, so recursion depth stays small even for `n` up to `10^5` (roughly 17 levels deep) — well within Python's default recursion limit.

---

## Key Takeaways

- When a problem asks about properties of an entire subtree (like "the maximum value in this subtree"), a **post-order DFS** that returns useful information up the call stack is usually the right pattern.
- Using `float('-inf')` as the base case return value is a clean way to make `None` children "disappear" in `max()` comparisons without needing extra `if` checks.
- Separating the **return value** (subtree maximum, needed for the recursive computation) from the **side-effect counter** (`self.count`, needed for the final answer) keeps the recursive function simple and single-purpose.
- The "complete binary tree" guarantee in the constraints is a hint that recursion depth won't be a concern, even though `n` can be as large as `10^5`.
