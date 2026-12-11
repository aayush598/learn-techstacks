# P16 — Game Theory DP

## Pattern
Two players play optimally.
State: `dp[i][j]` = best result current player can get from interval/state.

---

## 1) Predict the Winner

### Question
Players can pick from either end of array. Can player 1 win or tie?

### Input
`nums=[1,5,2]`

### Output
`False`

### Procedure
`dp[i][j]` = max score difference current player can achieve over opponent.

| interval | dp |
|---|---:|
|[1]|1|
|[5]|5|
|[2]|2|
|[1,5]|4|
|[5,2]|3|
|[1,5,2]|-2|

Player 1 difference -2 => loses.

```python
def predict_the_winner(nums):
    n = len(nums)
    dp = [[0] * n for _ in range(n)]
    for i in range(n):
        dp[i][i] = nums[i]
    for L in range(2, n + 1):
        for i in range(n - L + 1):
            j = i + L - 1
            dp[i][j] = max(nums[i] - dp[i + 1][j], nums[j] - dp[i][j - 1])
    return dp[0][n - 1] >= 0

print(predict_the_winner([1,5,2]))  # False
```

---

## 2) Stone Game

### Question
Even number of piles, Alex picks first from either end. Can Alex win?

### Input
`piles=[5,3,4,5]`

### Output
`True`

### Procedure
Same interval DP. For this problem Alex can always win when even piles, but DP proves it.

```python
def stone_game(piles):
    n = len(piles)
    dp = [[0] * n for _ in range(n)]
    for i in range(n):
        dp[i][i] = piles[i]
    for L in range(2, n + 1):
        for i in range(n - L + 1):
            j = i + L - 1
            dp[i][j] = max(piles[i] - dp[i + 1][j], piles[j] - dp[i][j - 1])
    return dp[0][n - 1] > 0

print(stone_game([5,3,4,5]))  # True
```

---

## 3) Nim Game (DP intuition + math)

### Question
`n` stones, each move remove 1-3. Both optimal. Can first player win?

### Input
`n=4`

### Output
`False`

### Procedure
| n | can win |
|---:|---:|
|1|True|
|2|True|
|3|True|
|4|False (any move leaves 1-3 to opponent)|
|5|True|
|6|True|

Pattern: lose when multiple of 4.

```python
def can_win_nim(n):
    dp = [False] * (max(n, 3) + 1)
    dp[1] = dp[2] = dp[3] = True
    for i in range(4, n + 1):
        dp[i] = not dp[i - 1] or not dp[i - 2] or not dp[i - 3]
    return dp[n]

print(can_win_nim(4))  # False
print(can_win_nim(5))  # True
```

---

## 4) Minimax DP

### Question
Two players pick numbers from ends to maximize own score. Return score difference.

### Input
`[3,9,1,2]`

### Output
`7`

```python
def minimax_diff(nums):
    n=len(nums)
    dp=[[0]*n for _ in range(n)]
    for i in range(n): dp[i][i]=nums[i]
    for L in range(2,n+1):
        for i in range(n-L+1):
            j=i+L-1
            dp[i][j]=max(nums[i]-dp[i+1][j], nums[j]-dp[i][j-1])
    return dp[0][n-1]

print(minimax_diff([3,9,1,2]))  # 7
```

---

## 5) Grundy / Nim XOR

### Question
Nim piles: who wins if both optimal?

### Input
`piles=[3,4,5]`

### Output
`True` (first wins)

```python
def nim_winner(piles):
    x=0
    for p in piles: x^=p
    return x!=0

print(nim_winner([3,4,5]))  # True
```

---

## 6) Take-away Game DP

### Question
Can first player force win with allowed moves {1,3,4} from n stones?

### Input
`n=5`

### Output
`True`

```python
def take_away_win(n, moves=(1,3,4)):
    dp=[False]*(n+1)
    for i in range(1,n+1):
        dp[i]=any(i-m>=0 and not dp[i-m] for m in moves)
    return dp[n]

print(take_away_win(5))  # True
```
