# P12 — Probability and Expectation DP

## Pattern
`dp[state]` stores probability or expected value.
Use when result depends on random choices.

---

## 1) Knight Probability in Chessboard

### Question
Knight starts at `(r,c)` on `n x n` board, makes `k` moves. Probability it stays on board.

### Input
`n=3, k=2, row=0, col=0`

### Output
`0.0625`

### Procedure
From (0,0), 8 knight moves: only 2 stay on board (to (1,2),(2,1)) in first move. Then each of those has 2 valid out of 8.
`dp[r][c][step] = probability on board`.
After 1 move: 2/8. After 2 moves: (2/8)*(2/8)=4/64=0.0625.

```python
def knight_probability(n, k, row, col):
    moves = [(2,1),(2,-1),(-2,1),(-2,-1),(1,2),(1,-2),(-1,2),(-1,-2)]
    dp = [[0.0] * n for _ in range(n)]
    dp[row][col] = 1.0
    for _ in range(k):
        new = [[0.0] * n for _ in range(n)]
        for r in range(n):
            for c in range(n):
                if dp[r][c] == 0:
                    continue
                for dr, dc in moves:
                    nr, nc = r + dr, c + dc
                    if 0 <= nr < n and 0 <= nc < n:
                        new[nr][nc] += dp[r][c] / 8.0
        dp = new
    return sum(sum(rowv) for rowv in dp)

print(round(knight_probability(3,2,0,0), 6))  # 0.0625
```

---

## 2) Dice Roll Target Sum (count/probability base)

### Question
Count ways to get `target` using `d` dice with `f` faces.

### Input
`d=2, f=6, target=7`

### Output
`6`

### Procedure
| sum | ways |
|---:|---:|
|2|1|
|3|2|
|4|3|
|5|4|
|6|5|
|7|6|
|8|5|...

```python
def num_rolls_to_target(d, f, target):
    MOD = 10**9 + 7
    dp = [0] * (target + 1)
    dp[0] = 1
    for _ in range(d):
        new = [0] * (target + 1)
        for s in range(target + 1):
            if dp[s] == 0: continue
            for face in range(1, f + 1):
                if s + face <= target:
                    new[s + face] = (new[s + face] + dp[s]) % MOD
        dp = new
    return dp[target]

print(num_rolls_to_target(2,6,7))  # 6
```

---

## 3) Soup Servings (probability DP)

### Question
Two soups A and B. Each operation serves one of 4 random options equally. Return probability A becomes empty first + half probability both empty same time.

### Input
`n=50`

### Output
`0.625`

### Procedure (scaled by 25 ml units)
States (a,b): (0,b)=1, (0,0)=0.5, (a,0)=0.
From (2,2) [50ml/25]: average of 4 transitions gives 0.625.

```python
from functools import lru_cache

def soup_servings(n):
    if n >= 5000:
        return 1.0
    n = (n + 24) // 25

    @lru_cache(None)
    def dp(a, b):
        if a <= 0 and b <= 0: return 0.5
        if a <= 0: return 1.0
        if b <= 0: return 0.0
        return 0.25 * (dp(a-4,b) + dp(a-3,b-1) + dp(a-2,b-2) + dp(a-1,b-3))

    return dp(n, n)

print(soup_servings(50))  # 0.625
```
