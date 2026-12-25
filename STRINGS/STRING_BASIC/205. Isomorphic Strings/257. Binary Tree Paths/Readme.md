# 257. Binary Tree Paths

**LeetCode Problem:** [257. Binary Tree Paths](https://leetcode.com/problems/binary-tree-paths/)

**Difficulty:** Easy  
**Topics:** Binary Tree, Depth First Search (DFS), Recursion, Tree Traversal

## Problem Description

You are given the root of a binary tree.

Return all root-to-leaf paths in any order.

A leaf is a node that has no children (neither left nor right child).

## Examples

**Example 1:**

Input:
```python
root = [1, 2, 3, None, 5]
```

Output:
```python
["1->2->5", "1->3"]
```

Explanation:

There are two root-to-leaf paths:
- 1 → 2 → 5
- 1 → 3

**Example 2:**

Input:
```python
root = [1]
```

Output:
```python
["1"]
```

Explanation:

The root itself is a leaf node because it has no children.

## Approach: Depth First Search (DFS) Using Recursion

I used DFS (Depth First Search) to traverse the binary tree and find all root-to-leaf paths.

The algorithm explores one branch completely before moving to another branch.

### Algorithm

1. Create an empty list `result` to store all root-to-leaf paths.
2. Define a recursive function `dfs(node, path)`.
3. Check whether the current node is `None`. If yes, return.
4. Convert the current node value into a string and add it to the current path.
5. Check whether the current node is a leaf (both left and right children are missing).
6. If it is a leaf, append the completed path to `result` and return.
7. Otherwise, add the `"->"` separator to the path.
8. Recursively explore the left child.
9. Recursively explore the right child.
10. Start DFS from the root and return the result list.

## Python Solution

```python
class Solution:
    def binaryTreePaths(self, root: TreeNode | None) -> list[str]:

        result = []

        def dfs(node, path):

            if not node:
                return

            path += str(node.val)

            if not node.left and not node.right:
                result.append(path)
                return

            path += "->"

            dfs(node.left, path)
            dfs(node.right, path)

        dfs(root, "")

        return result
```

## Dry Run

Input:

```python
root = [1, 2, 3, None, 5]
```

Binary Tree:

```text
       1
      / \
     2   3
      \
       5
```

**Step 1:** Start from root node 1.

```python
path = "1"
```

**Step 2:** Traverse left to node 2.

```python
path = "1->2"
```

**Step 3:** Traverse the right child of node 2, which is node 5.

```python
path = "1->2->5"
```

Node 5 is a leaf, so append the path.

```python
result = ["1->2->5"]
```

**Step 4:** Backtrack to root node 1 and explore its right child, node 3.

```python
path = "1->3"
```

Node 3 is a leaf, so append the second path.

```python
result = ["1->2->5", "1->3"]
```

Final Output:

```python
["1->2->5", "1->3"]
```

## Python Concepts Used

| Concept | Purpose |
|---|---|
| Class | Organizes the solution |
| Function (`def`) | Defines reusable logic |
| Recursion | Calls DFS repeatedly |
| List (`[]`) | Stores all root-to-leaf paths |
| `append()` | Adds completed paths to the list |
| `str()` | Converts node values into strings |
| `+=` | Adds node values and separators to paths |
| `if` condition | Checks conditions |
| `not` | Checks missing nodes and children |
| `and` | Checks whether both children are missing |
| `return` | Stops execution or returns a result |
| `.val` | Accesses the current node value |
| `.left` | Accesses the left child |
| `.right` | Accesses the right child |

## Important Concepts Learned

- Understanding the Binary Tree data structure.
- Identifying root, parent, child, and leaf nodes.
- Accessing nodes using `.val`, `.left`, and `.right`.
- Understanding Depth First Search (DFS).
- Applying recursion to traverse a binary tree.
- Building root-to-leaf paths using strings.
- Using backtracking to explore different branches.

## Complexity Analysis

**Time Complexity: O(N × H)**

- `N` represents the number of nodes.
- `H` represents the height of the binary tree.
- Every node is visited once.
- Constructing and copying path strings takes up to O(H) per node.

**Space Complexity: O(N × H)**

- The result list stores all root-to-leaf paths.
- The recursive DFS call stack uses up to O(H) space.
- The auxiliary recursion space is O(H), excluding the returned result.

## Key Learning

This problem helped me understand:

1. Binary Tree fundamentals.
2. DFS (Depth First Search).
3. Recursion and base conditions.
4. Leaf node identification.
5. Creating and storing root-to-leaf paths.
6. Tree traversal using Python.

---

**LeetCode:** [257. Binary Tree Paths](https://leetcode.com/problems/binary-tree-paths/)
