# 1406. Stone Game III

**Difficulty:** Hard  
**Topic:** Dynamic Programming (Game Theory)

---

# 📌 Problem Statement

Alice and Bob are playing a game with a row of stones.

Each stone has an integer value given in the array `stoneValue`.

- Alice starts the game first.
- On every turn, a player can take **1, 2, or 3 stones** from the **beginning** of the remaining row.
- The player's score is the sum of the values of the stones they take.
- Both players play **optimally**, meaning they always make the best possible move.

Your task is to determine the winner.

Return

- `"Alice"` if Alice wins.
- `"Bob"` if Bob wins.
- `"Tie"` if both players end with the same score.

---

# ❓What Do We Need To Solve?

We need to determine **which player will win if both players always play optimally**.

At every turn, a player has three choices:

- Take 1 stone
- Take 2 stones
- Take 3 stones

Each choice changes the remaining game.

Since both players always make the best decision, we need to simulate the **best possible strategy**, not just the highest immediate score.

This is why the problem is solved using **Dynamic Programming (Game Theory)**.

---

# Example 1

```text
Input:

stoneValue = [1,2,3,7]
```

### Game

Alice has three choices

Take 1

```
Alice = 1
Remaining = [2,3,7]
```

Take 2

```
Alice = 3
Remaining = [3,7]
```

Take 3

```
Alice = 6
Remaining = [7]
```

Bob will always choose the move that maximizes his own score.

No matter what Alice does, Bob wins.

Output

```text
Bob
```

---

# Example 2

```text
Input

stoneValue = [1,2,3,-9]
```

If Alice takes

```
1
```

Bob takes

```
2+3=5
```

Alice gets

```
-9
```

Alice loses.

If Alice takes

```
1+2
```

Bob takes

```
3
```

Alice gets

```
-9
```

Alice loses.

If Alice takes

```
1+2+3

=6
```

Bob is forced to take

```
-9
```

Final

```
Alice = 6

Bob = -9
```

Output

```text
Alice
```

---

# Example 3

```text
Input

stoneValue = [1,2,3,6]
```

Best strategy

Alice takes

```
1+2+3

=6
```

Bob gets

```
6
```

Both scores become equal.

Output

```text
Tie
```

---

# 💡 Approach

Instead of calculating Alice's score and Bob's score separately,

we calculate the **score difference**.

Define

```python
dp[i]
```

as

> **Maximum score difference the current player can achieve starting from index `i`.**

---

## Transition

At every index we have three choices

Take

- 1 stone
- 2 stones
- 3 stones

Suppose

Current player collects

```
take
```

Opponent starts from

```
i+1

or

i+2

or

i+3
```

Opponent's best advantage is

```
dp[next]
```

Therefore,

Current Player's advantage becomes

```
take - dp[next]
```

Hence,

```
dp[i] = max(
    take1 - dp[i+1],
    take2 - dp[i+2],
    take3 - dp[i+3]
)
```

We compute this from **right to left**.

---

# Python Solution

```python
class Solution(object):
    def stoneGameIII(self, stoneValue):
        n = len(stoneValue)

        # dp[i] stores the maximum score difference
        # the current player can achieve
        dp = [0] * (n + 1)

        # Fill the DP table from right to left
        for i in range(n - 1, -1, -1):

            take = 0
            dp[i] = float("-inf")

            # Try taking 1, 2, or 3 stones
            for k in range(3):

                if i + k < n:
                    take += stoneValue[i + k]

                    dp[i] = max(
                        dp[i],
                        take - dp[i + k + 1]
                    )

        # Decide the winner
        if dp[0] > 0:
            return "Alice"
        elif dp[0] < 0:
            return "Bob"
        else:
            return "Tie"
```

---

# Dry Run

```
stoneValue

[1,2,3,7]
```

Initially

```
dp = [0,0,0,0,0]
```

Fill from right to left.

| Index | Stones Remaining | Take 1 | Take 2 | Take 3 | dp[i] |
|------:|------------------|--------:|--------:|--------:|------:|
|3|7|7|NA|NA|7|
|2|3 7|-4|10|NA|10|
|1|2 3 7|-8|-2|12|12|
|0|1 2 3 7|-11|-7|-1|-1|

Final DP

```
[-1,12,10,7,0]
```

Since

```
dp[0] < 0
```

Winner

```
Bob
```

---

# Code Explanation

## Step 1

```python
n = len(stoneValue)
```

Store the length of the array.

---

## Step 2

```python
dp = [0] * (n + 1)
```

Create a DP array.

`dp[i]` stores

> Maximum score difference the current player can achieve from index `i`.

---

## Step 3

```python
for i in range(n-1,-1,-1):
```

We compute DP from **right to left** because every state depends on future states.

---

## Step 4

```python
take = 0
```

Stores the total score obtained by taking stones.

---

## Step 5

```python
for k in range(3):
```

Try all three possible moves.

- Take 1
- Take 2
- Take 3

---

## Step 6

```python
take += stoneValue[i+k]
```

Accumulate the score of the stones taken.

---

## Step 7

```python
dp[i] = max(
    dp[i],
    take - dp[i+k+1]
)
```

Current player's score

minus

Opponent's best future score difference.

Choose the move that gives the maximum advantage.

---

## Step 8

After filling the DP array,

check

```python
dp[0]
```

If

```
dp[0] > 0
```

Alice wins.

If

```
dp[0] < 0
```

Bob wins.

Otherwise,

Tie.

---

# Time Complexity

At every index,

we try at most **3 moves**.

```
O(3 × n)
```

Since **3 is constant**

```
Time Complexity = O(n)
```

---

# Space Complexity

We store one DP array.

```
dp = [0] * (n+1)
```

Therefore

```
Space Complexity = O(n)
```

---

# Key Takeaways

- This is a **Game Theory Dynamic Programming** problem.
- Instead of tracking Alice's score and Bob's score separately, store the **maximum score difference** the current player can achieve.
- Each player has three choices:
  - Take 1 stone
  - Take 2 stones
  - Take 3 stones
- Use the recurrence:

```
dp[i] = max(
    take - dp[next]
)
```

- Compute the DP table from **right to left**.
- Finally:
  - `dp[0] > 0` → Alice wins
  - `dp[0] < 0` → Bob wins
  - `dp[0] == 0` → Tie

---

# Reference

- **LeetCode 1406 - Stone Game III:** https://leetcode.com/problems/stone-game-iii/
