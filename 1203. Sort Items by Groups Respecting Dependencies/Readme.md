# 1203. Sort Items by Groups Respecting Dependencies

Sort `n` items so that items of the same group are contiguous and every item appears after all items in its `beforeItems` list.

- **Difficulty:** Hard
- **Platform:** LeetCode
- **Approach:** Two-level topological sort (Kahn's algorithm) on an item graph and a group graph

## Problem Statement

There are `n` items, each belonging to zero or one of `m` groups. `group[i]` is the group of item `i` (`-1` if none). `beforeItems[i]` lists all items that must come before item `i`.

Return a sorted list of items such that:

1. Items of the same group are next to each other.
2. All `beforeItems` constraints are respected.

Return any valid solution, or an empty list if none exists.

### Examples

```
Input:  n = 8, m = 2, group = [-1,-1,1,0,0,1,0,-1],
        beforeItems = [[],[6],[5],[6],[3,6],[],[],[]]
Output: [6,3,4,1,5,2,0,7]   (any valid ordering is accepted)

Input:  n = 8, m = 2, group = [-1,-1,1,0,0,1,0,-1],
        beforeItems = [[],[6],[5],[6],[3],[],[4],[]]
Output: []   (4 -> 6 -> 3 -> 4 forms a cycle)
```

### Constraints

- `1 <= m <= n <= 3 * 10^4`
- `group.length == beforeItems.length == n`
- `-1 <= group[i] <= m - 1`
- `0 <= beforeItems[i].length <= n - 1`
- `0 <= beforeItems[i][j] <= n - 1`
- `i != beforeItems[i][j]`
- `beforeItems[i]` has no duplicates

## Approach

1. **Remove the `-1` special case:** give every ungrouped item its own unique group (`m, m+1, ...`).
2. **Build two graphs:**
   - Item graph: edge `b -> i` for each `b` in `beforeItems[i]`.
   - Group graph: edge `group[b] -> group[i]` whenever `group[b] != group[i]`.
3. **Topologically sort both** with Kahn's algorithm. If either has a cycle, return `[]`.
4. **Combine:** bucket items by group following the item order, then concatenate the buckets following the group order.

Note: never add same-group edges to the group graph, otherwise self-loops cause false cycle detection.

## Solution

```python
from collections import defaultdict, deque

class Solution:
    def sortItems(self, n: int, m: int, group: list[int], beforeItems: list[list[int]]) -> list[int]:
        # Give ungrouped items their own unique group
        for i in range(n):
            if group[i] == -1:
                group[i] = m
                m += 1

        item_graph = [[] for _ in range(n)]
        item_indeg = [0] * n
        group_graph = [[] for _ in range(m)]
        group_indeg = [0] * m

        for i in range(n):
            for b in beforeItems[i]:
                item_graph[b].append(i)
                item_indeg[i] += 1
                if group[b] != group[i]:
                    group_graph[group[b]].append(group[i])
                    group_indeg[group[i]] += 1

        def topo(graph, indeg, size):
            q = deque(x for x in range(size) if indeg[x] == 0)
            order = []
            while q:
                u = q.popleft()
                order.append(u)
                for v in graph[u]:
                    indeg[v] -= 1
                    if indeg[v] == 0:
                        q.append(v)
            return order if len(order) == size else []  # cycle => []

        item_order = topo(item_graph, item_indeg, n)
        group_order = topo(group_graph, group_indeg, m)
        if not item_order or not group_order:
            return []

        members = defaultdict(list)
        for item in item_order:
            members[group[item]].append(item)

        res = []
        for g in group_order:
            res.extend(members[g])
        return res
```

## Dry Run (Example 1)

After step 1: `m = 5`, `group = [2,3,1,0,0,1,0,4]`.

| `i` | `beforeItems[i]` | Item edge | Group edge |
|---|---|---|---|
| 1 | [6] | 6 -> 1 | 0 -> 3 |
| 2 | [5] | 5 -> 2 | none (same group) |
| 3 | [6] | 6 -> 3 | none (same group) |
| 4 | [3, 6] | 3 -> 4, 6 -> 4 | none (same group) |

Item topo order: `[0,5,6,7,2,1,3,4]`. Group topo order: `[0,1,2,4,3]`.

| Group | Members |
|---|---|
| 0 | [6, 3, 4] |
| 1 | [5, 2] |
| 2 | [0] |
| 4 | [7] |
| 3 | [1] |

Result: `[6,3,4,5,2,0,7,1]`. It differs from the sample output but is valid, since any correct ordering is accepted.

## Complexity

| | Complexity |
|---|---|
| Time | `O(n + m + E)`, where `E` is the total length of all `beforeItems` lists |
| Space | `O(n + m + E)` for the graphs |

## Usage

```python
sol = Solution()
print(sol.sortItems(8, 2, [-1,-1,1,0,0,1,0,-1],
                    [[],[6],[5],[6],[3,6],[],[],[]]))  # a valid ordering
print(sol.sortItems(8, 2, [-1,-1,1,0,0,1,0,-1],
                    [[],[6],[5],[6],[3],[],[4],[]]))   # []
```
