# 1260. Shift 2D Grid

## Problem Statement

You are given an **m × n** 2D grid and an integer `k`. Your task is to shift the grid `k` times.

In one shift operation:

- Every element at `grid[i][j]` moves to `grid[i][j + 1]`.
- The last element of each row moves to the first column of the next row.
- The last element of the last row moves to the first position of the grid.

Return the grid after applying the shift operation `k` times.

---

## Example 1

### Input

```text
grid = [[1,2,3],
        [4,5,6],
        [7,8,9]]

k = 1
```

### Output

```text
[[9,1,2],
 [3,4,5],
 [6,7,8]]
```

### Explanation

Original Grid

```text
1 2 3
4 5 6
7 8 9
```

After one shift

```text
9 1 2
3 4 5
6 7 8
```

---

## Example 2

### Input

```text
grid =
[[3,8,1,9],
 [19,7,2,5],
 [4,6,11,10],
 [12,0,21,13]]

k = 4
```

### Output

```text
[[12,0,21,13],
 [3,8,1,9],
 [19,7,2,5],
 [4,6,11,10]]
```

---

## Example 3

### Input

```text
grid = [[1,2,3],
        [4,5,6],
        [7,8,9]]

k = 9
```

### Output

```text
[[1,2,3],
 [4,5,6],
 [7,8,9]]
```

### Explanation

The grid contains 9 elements. After 9 shifts, every element returns to its original position.

---

# Constraints

- `m == grid.length`
- `n == grid[i].length`
- `1 <= m <= 50`
- `1 <= n <= 50`
- `-1000 <= grid[i][j] <= 1000`
- `0 <= k <= 100`

---

# Approach

Instead of shifting the grid one step at a time, we can simplify the problem using the following steps:

1. Convert the 2D grid into a 1D array.
2. Rotate the array to the right by `k` positions.
3. Convert the rotated array back into a 2D grid.

Since shifting a flattened array is much easier than shifting a 2D grid, this approach is efficient and easy to implement.

---

# Python Solution

```python
class Solution(object):
    def shiftGrid(self, grid, k):
        m = len(grid)
        n = len(grid[0])

        arr = []

        # Flatten the grid
        for row in grid:
            arr.extend(row)

        size = len(arr)
        k %= size

        # Rotate the array
        arr = arr[-k:] + arr[:-k]

        ans = []
        idx = 0

        # Convert back to 2D grid
        for i in range(m):
            row = []
            for j in range(n):
                row.append(arr[idx])
                idx += 1
            ans.append(row)

        return ans
```

---

# Dry Run

### Input

```text
grid =
1 2 3
4 5 6
7 8 9

k = 1
```

### Step 1: Flatten the Grid

```text
[1,2,3,4,5,6,7,8,9]
```

---

### Step 2: Rotate Right by 1

```text
[9,1,2,3,4,5,6,7,8]
```

---

### Step 3: Convert Back to Grid

```text
9 1 2
3 4 5
6 7 8
```

Final Answer

```text
[[9,1,2],
 [3,4,5],
 [6,7,8]]
```

---

# Test Cases

### Test Case 1

```text
Input:
grid = [[1,2,3],[4,5,6],[7,8,9]]
k = 1

Output:
[[9,1,2],[3,4,5],[6,7,8]]
```

---

### Test Case 2

```text
Input:
grid = [[1],[2],[3],[4],[7],[6],[5]]
k = 23

Output:
[[6],[5],[1],[2],[3],[4],[7]]
```

---

### Test Case 3

```text
Input:
grid = [[1,2],[3,4]]
k = 2

Output:
[[3,4],[1,2]]
```

---

### Test Case 4

```text
Input:
grid = [[5]]
k = 100

Output:
[[5]]
```

---

# Algorithm

1. Find the number of rows (`m`) and columns (`n`).
2. Flatten the 2D grid into a single list.
3. Compute the effective shift using:

```python
k %= len(arr)
```

4. Rotate the list to the right.

```python
arr = arr[-k:] + arr[:-k]
```

5. Fill the rotated values back into a new 2D grid.
6. Return the final grid.

---

# Time Complexity

| Operation | Complexity |
|-----------|------------|
| Flatten Grid | **O(m × n)** |
| Rotate Array | **O(m × n)** |
| Rebuild Grid | **O(m × n)** |

### Overall Time Complexity

```text
O(m × n)
```

---

# Space Complexity

```text
O(m × n)
```

A separate array is used to store all the grid elements.

---

# Code Explanation

## Step 1: Flatten the Grid

```python
arr = []

for row in grid:
    arr.extend(row)
```

The 2D grid is converted into a 1D list.

Example

```text
1 2 3
4 5 6
7 8 9
```

becomes

```text
[1,2,3,4,5,6,7,8,9]
```

---

## Step 2: Reduce Extra Shifts

```python
k %= len(arr)
```

If there are `9` elements and `k = 23`

```text
23 % 9 = 5
```

Only 5 shifts are required instead of 23.

---

## Step 3: Rotate the Array

```python
arr = arr[-k:] + arr[:-k]
```

Example

```text
Before:
[1,2,3,4,5,6,7,8,9]
```

After one shift

```text
[9,1,2,3,4,5,6,7,8]
```

---

## Step 4: Convert Back to a Grid

```python
for i in range(m):
    row = []
    for j in range(n):
        row.append(arr[idx])
        idx += 1
    ans.append(row)
```

The rotated array is reconstructed into an `m × n` matrix.

---

# Why This Approach Works

Instead of repeatedly shifting every element one position at a time, we:

- Convert the matrix into a linear array.
- Perform a single array rotation.
- Rebuild the matrix.

This avoids unnecessary repeated operations and provides an efficient solution.

---

# Key Takeaways

- ✔️ Convert the 2D grid into a 1D array.
- ✔️ Use modulo (`k % total_elements`) to eliminate unnecessary shifts.
- ✔️ Rotate the array using Python slicing.
- ✔️ Reconstruct the rotated array back into a 2D grid.
- ✔️ Overall complexity is **O(m × n)**.

---

## Author

**Sneha D**

Python | Data Structures & Algorithms | LeetCode Solutions | GeeksforGeeks Solutions
