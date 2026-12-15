# 1992. Find All Groups of Farmland

Find the top-left and bottom-right corners of every rectangular group of farmland in a binary matrix.

**Difficulty:** Medium | **Topic:** Array, Matrix | **Link:** [LeetCode 1992](https://leetcode.com/problems/find-all-groups-of-farmland/)

## Problem Statement

You are given a 0-indexed `m x n` binary matrix `land` where `0` is forested land and `1` is farmland.

Farmland forms rectangular groups, and no two groups are four-directionally adjacent. For each group, return `[r1, c1, r2, c2]`, where `(r1, c1)` is the top-left corner and `(r2, c2)` is the bottom-right corner. Return the groups in any order, or an empty array if there is no farmland.

### Examples

**Example 1**

```
Input:  land = [[1,0,0],[0,1,1],[0,1,1]]
Output: [[0,0,0,0],[1,1,2,2]]
```

**Example 2**

```
Input:  land = [[1,1],[1,1]]
Output: [[0,0,1,1]]
```

**Example 3**

```
Input:  land = [[0]]
Output: []
```

### Constraints

- `m == land.length`, `n == land[i].length`
- `1 <= m, n <= 300`
- `land` contains only `0`s and `1`s
- Groups of farmland are rectangular

## Approach

Since groups are rectangles and never touch each other, every group has exactly one top-left corner. A cell `(i, j)` is a top-left corner if:

- `land[i][j] == 1`
- the cell above is `0`, or `i == 0`
- the cell to the left is `0`, or `j == 0`

Once a corner is found:

1. Walk down while `land[r + 1][j] == 1` to get `r2`.
2. Walk right while `land[i][c + 1] == 1` to get `c2`.
3. Add `[i, j, r2, c2]` to the answer.

No DFS/BFS, no visited array, and no modification of the input is needed.

## Dry Run (Example 1)

`land = [[1,0,0],[0,1,1],[0,1,1]]`

| Cell | Value | Up | Left | Top-left? | Action |
|------|-------|----|------|-----------|--------|
| (0,0) | 1 | none | none | Yes | r2 = 0, c2 = 0, add `[0,0,0,0]` |
| (0,1) | 0 | - | - | No | skip |
| (0,2) | 0 | - | - | No | skip |
| (1,0) | 0 | - | - | No | skip |
| (1,1) | 1 | 0 | 0 | Yes | r2 = 2, c2 = 2, add `[1,1,2,2]` |
| (1,2) | 1 | 0 | 1 | No | left is farmland, skip |
| (2,1) | 1 | 1 | 0 | No | up is farmland, skip |
| (2,2) | 1 | 1 | 1 | No | skip |

Output: `[[0,0,0,0],[1,1,2,2]]`

## Solution

### Python

```python
class Solution:
    def findFarmland(self, land: list[list[int]]) -> list[list[int]]:
        m, n = len(land), len(land[0])
        ans = []

        for i in range(m):
            for j in range(n):
                if (land[i][j] == 1
                        and (i == 0 or land[i - 1][j] == 0)
                        and (j == 0 or land[i][j - 1] == 0)):
                    r, c = i, j
                    while r + 1 < m and land[r + 1][j] == 1:
                        r += 1
                    while c + 1 < n and land[i][c + 1] == 1:
                        c += 1
                    ans.append([i, j, r, c])

        return ans
```

### C++

```cpp
class Solution {
public:
    vector<vector<int>> findFarmland(vector<vector<int>>& land) {
        int m = land.size(), n = land[0].size();
        vector<vector<int>> ans;

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (land[i][j] == 1 &&
                    (i == 0 || land[i-1][j] == 0) &&
                    (j == 0 || land[i][j-1] == 0)) {

                    int r = i, c = j;
                    while (r + 1 < m && land[r+1][j] == 1) r++;
                    while (c + 1 < n && land[i][c+1] == 1) c++;

                    ans.push_back({i, j, r, c});
                }
            }
        }
        return ans;
    }
};
```

## Complexity

| | Complexity | Reason |
|---|---|---|
| Time | `O(m * n)` | Each cell gets an O(1) check; the extension walks stay inside groups, so total work is bounded by the number of cells |
| Space | `O(1)` | Extra space, excluding the output list |

## Edge Cases

- No farmland (e.g. `[[0]]`) returns `[]`.
- A single-cell group returns `[i, j, i, j]`.
- A full grid of `1`s returns one group `[0, 0, m-1, n-1]`.
- If groups were irregular (non-rectangular), DFS/BFS would be needed instead.
