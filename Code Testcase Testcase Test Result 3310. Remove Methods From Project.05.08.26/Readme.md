# Remove Methods From Project

## Problem Statement

You are maintaining a software project that contains **`n` methods**, numbered from **`0` to `n - 1`**.

A 2D array **`invocations`** is given, where:

```text
invocations[i] = [a, b]
```

means that **method `a` invokes (calls) method `b`**.

A bug has been found in method **`k`**.

Since the bug may propagate through method calls, **method `k` and every method that can be reached from `k` (directly or indirectly) are considered suspicious**.

Your task is to remove all suspicious methods **only if it is safe to do so**.

A group of suspicious methods can be removed **only when no method outside the suspicious group invokes any method inside the suspicious group**.

If at least one non-suspicious method calls a suspicious method, removing them would break the project, so **no methods should be removed**.

Return an array containing all the remaining methods after the removal.

If removing the suspicious methods is not possible, return **all methods**.

---

## Examples

### Example 1

### Input

```text
n = 4
k = 1
invocations = [[1,2],[0,1],[3,2]]
```

### Output

```text
[0,1,2,3]
```

### Explanation

Starting from method **1**, we can reach:

```text
1 → 2
```

Suspicious methods are:

```text
{1,2}
```

However,

```text
0 → 1
3 → 2
```

Methods **0** and **3** are not suspicious, but they invoke suspicious methods.

Therefore, the suspicious methods **cannot be removed**, so all methods remain.

---

### Example 2

### Input

```text
n = 5
k = 0
invocations = [[1,2],[0,2],[0,1],[3,4]]
```

### Output

```text
[3,4]
```

### Explanation

Starting from method **0**, we reach:

```text
0 → 1 → 2
```

Suspicious methods are:

```text
{0,1,2}
```

No non-suspicious method invokes any suspicious method.

Therefore, these methods can be removed.

Remaining methods are:

```text
[3,4]
```

---

### Example 3

### Input

```text
n = 3
k = 2
invocations = [[1,2],[0,1],[2,0]]
```

### Output

```text
[]
```

### Explanation

The graph forms a cycle:

```text
2 → 0 → 1 → 2
```

All methods become suspicious.

Since every method belongs to the suspicious group, removing them is valid.

No methods remain.

---

## Constraints

```text
1 <= n <= 10^5
0 <= k < n
0 <= invocations.length <= 2 × 10^5
invocations[i] = [ai, bi]
0 <= ai, bi < n
ai != bi
```

---

# Approach

The problem can be solved in **two phases**.

### Phase 1: Identify Suspicious Methods

Treat the methods and invocations as a **directed graph**.

* Each method is a node.
* Each invocation is a directed edge.

Start a **DFS (or BFS)** from the buggy method `k`.

Every method reachable from `k` is marked as **suspicious**.

---

### Phase 2: Verify Whether Removal is Possible

Traverse every invocation.

If there exists an edge:

```text
Safe Method  ----->  Suspicious Method
```

then removing the suspicious methods would leave the safe method calling a deleted method.

Therefore, **no methods can be removed**, and the answer is every method.

Otherwise, return every method that is **not suspicious**.

---

# Algorithm

1. Build an adjacency list from the invocation list.
2. Perform DFS/BFS starting from method `k`.
3. Store every reachable method in a `suspicious` set.
4. Traverse every invocation.
5. If a non-suspicious method invokes a suspicious one, return all methods.
6. Otherwise, return all non-suspicious methods.

---

# Python Code

```python
from collections import defaultdict

class Solution:
    def remainingMethods(self, n, k, invocations):
        graph = defaultdict(list)

        for u, v in invocations:
            graph[u].append(v)

        suspicious = set()

        def dfs(node):
            if node in suspicious:
                return

            suspicious.add(node)

            for nxt in graph[node]:
                dfs(nxt)

        dfs(k)

        for u, v in invocations:
            if u not in suspicious and v in suspicious:
                return list(range(n))

        ans = []

        for i in range(n):
            if i not in suspicious:
                ans.append(i)

        return ans
```

---

# Dry Run

### Input

```text
n = 5
k = 0

invocations =
[
 [0,1],
 [0,2],
 [1,2],
 [3,4]
]
```

### Step 1: Build Graph

```text
0 → 1
↓
2

1 → 2

3 → 4
```

---

### Step 2: DFS from Method 0

Visited methods:

```text
0
↓
1
↓
2
```

Suspicious methods:

```text
{0,1,2}
```

---

### Step 3: Check Incoming Edges

Check every invocation:

```text
0 → 1   ✔
0 → 2   ✔
1 → 2   ✔
3 → 4   ✔
```

No safe method points to a suspicious method.

---

### Step 4: Return Remaining Methods

Remaining methods:

```text
[3,4]
```

---

# Complexity Analysis

### Time Complexity

* Building the graph: **O(E)**
* DFS/BFS traversal: **O(V + E)**
* Checking all invocations: **O(E)**

Overall:

```text
O(V + E)
```

where:

* `V = n` (number of methods)
* `E = invocations.length`

---

### Space Complexity

* Adjacency list: **O(V + E)**
* Visited (Suspicious) set: **O(V)**

Overall:

```text
O(V + E)
```

---

# Key Takeaways

* Model the methods and invocations as a **directed graph**.
* Use **DFS/BFS** to identify all suspicious methods starting from the buggy method.
* Before removing them, ensure **no safe method invokes a suspicious method**.
* If such an invocation exists, **no methods can be removed**; otherwise, remove all suspicious methods.
* This approach runs in **O(V + E)** time, making it efficient for the given constraints.
