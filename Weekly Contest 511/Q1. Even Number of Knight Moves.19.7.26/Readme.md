

# Q1. Even Number of Knight Moves

**Difficulty:** Easy
**Points:** 3 pt.
**Contest:** Weekly Contest 511

---

## Problem Statement

You are given two integer arrays `start` and `target`, where each array is of the form `[x, y]` representing a cell on a standard 8 x 8 chessboard.

Return `true` if a knight can move from `start` to `target` in an **even** number of moves. Otherwise, return `false`.

**Note:** A valid knight move consists of moving two squares in one direction and one square perpendicular to it. There are eight possible moves from any given cell.

---

## Examples

### Example 1

```text
Input:  start = [1,1], target = [2,2]
Output: true

Explanation:
One possible sequence of moves is (1,1) -> (3,2) -> (2,4) -> (4,3) -> (2,2).
The knight reaches the target in 4 moves, which is even. Thus, the answer is true.
```

### Example 2

```text
Input:  start = [4,5], target = [6,6]
Output: false

Explanation:
It is impossible to reach target = [6,6] from start = [4,5] in an even number of moves.
Thus, the answer is false.
```

---

## Constraints

```text
start.length == target.length == 2
0 <= start[i], target[i] <= 7
```

---

## Approach

This is a **chessboard-coloring / parity** problem — it doesn't require BFS or any actual pathfinding. It can be solved in O(1).

### Key Insight

Every knight move changes `x + y` by an **odd** amount, since a move is always "2 squares in one direction + 1 square perpendicular" (2 + 1 = 3, which is odd — and all valid combinations of ±2/±1 sum to an odd magnitude).

This means **every single knight move flips the chessboard color** of the cell the knight is standing on (like moving from a white square to a black square, or vice versa).

The color of a cell can be determined with:

```text
color = (x + y) % 2
```

- `0` → one color (say white)
- `1` → the other color (say black)

### Why This Solves the Problem

- If `start` and `target` are on the **same color**, any valid path between them will always take an **even number of moves** — no matter how long or winding the path is, because each move flips the color, and to end on the same color you need an even number of flips.
- If `start` and `target` are on **different colors**, any valid path will always take an **odd number of moves**.

This parity is a fixed property of the two cells — the knight has no freedom to choose whether it arrives in an even or odd number of moves. So instead of simulating any moves, we simply compare the colors of `start` and `target`.

### Verifying with the Examples

**Example 1:** `start=[1,1]` → sum = 2 (even) | `target=[2,2]` → sum = 4 (even) → same color → `true` ✅

**Example 2:** `start=[4,5]` → sum = 9 (odd) | `target=[6,6]` → sum = 12 (even) → different color → `false` ✅

Both match the expected outputs.

---

## Python Code

```python
class Solution(object):
    def canReach(self, start, target):
        """
        :type start: List[int]
        :type target: List[int]
        :rtype: bool
        """
        return (start[0] + start[1]) % 2 == (target[0] + target[1]) % 2
```

---

## Code Explanation (Function by Function)

### `canReach(self, start, target)`

This is the only function needed to solve the problem — a single-line, constant-time check.

**Step-by-step breakdown:**

1. **`start[0] + start[1]`** — adds the x and y coordinates of the `start` cell to get its coordinate sum.
2. **`% 2`** — takes the sum modulo 2, which tells us the "color" of the cell: `0` for one color, `1` for the other. This is exactly how chessboard coloring works — cells where `x + y` is even are one color, and cells where `x + y` is odd are the other.
3. **`target[0] + target[1]`** and **`% 2`** — the same calculation is repeated for the `target` cell to get its color.
4. **`==`** — compares the two colors.
   - If they're **equal**, the knight needs an even number of moves to travel between them → return `True`.
   - If they're **different**, the knight needs an odd number of moves → return `False`.

There is no loop, no recursion, and no data structure involved — the function directly returns the result of a single boolean comparison.

---

## Complexity Analysis

**Time Complexity:** `O(1)`
Only a fixed number of arithmetic operations are performed, regardless of the board size or distance between cells.

**Space Complexity:** `O(1)`
No extra data structures are used.

---

## Submission Result

```text
Status: Accepted
Testcases Passed: 999 / 999
Runtime: 0 ms
Memory: 12.42 MB
```

The 0 ms runtime confirms the solution runs in constant time — no simulation or search was necessary once the parity insight was applied.

---

## Key Takeaways

- Recognizing a **chessboard coloring / parity pattern** can turn a seemingly graph-search problem (BFS on knight moves) into an O(1) math check.
- A knight always changes the color of its square with every move — this is a useful invariant to remember for any "knight moves" style problem.
- Even though the board is small enough (8x8) that brute-force BFS would also work and pass, understanding the underlying parity avoids unnecessary computation and is the more elegant solution.
