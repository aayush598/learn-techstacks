# P07 — Interval and Range DP

## Pattern
State: `dp[i][j]` = answer for interval/range `i..j`.
Try every split point `k`.

---

## 1) Matrix Chain Multiplication

### Question
Given matrix dimensions array `p` where matrix Ai is `p[i-1] x p[i]`, find minimum multiplication cost.

### Input
`p=[10,30,5,60]` (A1:10x30, A2:30x5, A3:5x60)

### Output
`4500`

### Procedure
Options:
- (A1A2)A3 = 10*30*5 + 10*5*60 = 1500 + 3000 = 4500
- A1(A2A3) = 30*5*60 + 10*30*60 = 9000 + 18000 = 27000

| interval | k split | cost | dp |
|---|---:|---:|---:|
|A1| - |0|0|
|A2| - |0|0|
|A3| - |0|0|
|A1A2|1|10*30*5=1500|1500|
|A2A3|2|30*5*60=9000|9000|
|A1A2A3|1 or 2|min(0+9000+10*30*60,1500+0+10*5*60)=4500|4500|

```python
def matrix_chain_multiplication(dimensions):
    # dimensions example: [10,30,5,60]
    # matrix 1: 10x30, matrix 2: 30x5, matrix 3: 5x60
    n = len(dimensions) - 1

    # dp[i][j] = minimum cost to multiply matrices i..j
    dp = [[0] * (n + 1) for _ in range(n + 1)]

    for length in range(2, n + 1):  # interval length
        for i in range(1, n - length + 2):
            j = i + length - 1
            dp[i][j] = float('inf')

            # try every split point
            for k in range(i, j):
                cost_left = dp[i][k]
                cost_right = dp[k + 1][j]
                cost_multiply = dimensions[i - 1] * dimensions[k] * dimensions[j]

                total_cost = cost_left + cost_right + cost_multiply
                dp[i][j] = min(dp[i][j], total_cost)

    return dp[1][n] if n >= 1 else 0


# Example
print(matrix_chain_multiplication([10, 30, 5, 60]))  # 4500
```

---

## 2) Minimum Cost to Cut a Stick

### Question
Stick length `n`, cuts at positions. Cost of cut = length of current stick piece. Min total cost.

### Input
`n=7, cuts=[1,3,4,5]`

### Output
`16`

### Procedure
Add 0 and n: `[0,1,3,4,5,7]`.
`dp[i][j]=min cost to do cuts between i and j`.

| i,j | interval | best k | cost |
|---|---|---:|---:|
|0,2|0..3|1|3|
|1,3|1..4|2|3|
|2,4|3..5|3|2|
|3,5|4..7|4|3|
|0,3|0..4|1|7|
|1,4|1..5|3|6|
|2,5|3..7|4|7|
|0,5|0..7|2|16|

```python
def min_cost_cut_stick(n, cuts):
    # add stick ends
    cuts = sorted([0] + cuts + [n])
    m = len(cuts)

    # dp[i][j] = minimum cost to cut between cuts[i] and cuts[j]
    dp = [[0] * m for _ in range(m)]

    for length in range(2, m):
        for i in range(0, m - length):
            j = i + length
            dp[i][j] = float('inf')

            for k in range(i + 1, j):
                left_cost = dp[i][k]
                right_cost = dp[k][j]
                current_cut_cost = cuts[j] - cuts[i]
                dp[i][j] = min(dp[i][j], left_cost + right_cost + current_cut_cost)

    return dp[0][m - 1]


# Example
print(min_cost_cut_stick(7, [1, 3, 4, 5]))  # 16
```

---

## 3) Burst Balloons

### Question
Burst balloon i gives `nums[left]*nums[i]*nums[right]`. Max coins.

### Input
`nums=[3,1,5,8]`

### Output
`167`

### Procedure
Add 1s: `[1,3,1,5,8,1]`. Choose last balloon `k` in interval.
One optimal order gives 167.

```python
def max_coins(nums):
    a = [1] + nums + [1]
    n = len(a)
    dp = [[0] * n for _ in range(n)]
    for L in range(2, n):
        for left in range(0, n - L):
            right = left + L
            for k in range(left + 1, right):
                dp[left][right] = max(dp[left][right],
                    dp[left][k] + dp[k][right] + a[left] * a[k] * a[right])
    return dp[0][n - 1]

print(max_coins([3,1,5,8]))  # 167
```

---

## 4) Palindrome Partitioning II

### Question
Minimum cuts to partition string into palindromes.

### Input
`s="aab"`

### Output
`1`

### Procedure
"aab" -> "aa" | "b" = 1 cut.

```python
def min_palindrome_cuts(s):
    n = len(s)
    pal = [[False] * n for _ in range(n)]
    for i in range(n - 1, -1, -1):
        for j in range(i, n):
            pal[i][j] = (s[i] == s[j]) and (j - i < 2 or pal[i + 1][j - 1])
    dp = [0] * n
    for i in range(n):
        if pal[0][i]:
            dp[i] = 0
        else:
            dp[i] = 10**9
            for j in range(1, i + 1):
                if pal[j][i]:
                    dp[i] = min(dp[i], dp[j - 1] + 1)
    return dp[n - 1]

print(min_palindrome_cuts("aab"))  # 1
```

---

## 5) Boolean Parenthesization

### Question
Count ways to parenthesize boolean expression so it evaluates to True.

### Input
`s="T|T&F^T"`

### Output
`4`

### Procedure
Split at operators.
For `T|T&F^T`, total true ways = 4.

```python
from functools import lru_cache

def count_true_parenthesization(s):
    @lru_cache(None)
    def solve(i, j, is_true):
        if i > j:
            return 0
        if i == j:
            if is_true:
                return 1 if s[i] == 'T' else 0
            return 1 if s[i] == 'F' else 0
        ways = 0
        for k in range(i + 1, j, 2):
            lt = solve(i, k - 1, True)
            lf = solve(i, k - 1, False)
            rt = solve(k + 1, j, True)
            rf = solve(k + 1, j, False)
            if s[k] == '&':
                ways += lt * rt if is_true else lt * rf + lf * rt + lf * rf
            elif s[k] == '|':
                ways += lt * rt + lt * rf + lf * rt if is_true else lf * rf
            elif s[k] == '^':
                ways += lt * rf + lf * rt if is_true else lt * rt + lf * rf
        return ways
    return solve(0, len(s) - 1, True)

print(count_true_parenthesization("T|T&F^T"))  # 4
```

---

## 6) Egg Dropping

### Question
Find minimum trials in worst case with `e` eggs and `f` floors.

### Input
`e=2, f=10`

### Output
`4`

### Procedure
Try dropping from floor x:
- breaks => check below with e-1 eggs, x-1 floors
- not breaks => check above with e eggs, f-x floors
worst case = 1 + max(break, no_break)

```python
from functools import lru_cache

def egg_drop(e, f):
    @lru_cache(None)
    def dp(eggs, floors):
        if floors == 0 or floors == 1:
            return floors
        if eggs == 1:
            return floors
        ans = float('inf')
        # linear for clarity; binary search optimization possible
        for x in range(1, floors + 1):
            ans = min(ans, 1 + max(dp(eggs - 1, x - 1), dp(eggs, floors - x)))
        return ans
    return dp(e, f)

print(egg_drop(2, 10))  # 4
```

---

## 7) Minimum Score Triangulation of Polygon

### Question
Triangulate convex polygon with minimum score product.

### Input
`values=[1,2,3]`

### Output
`6`

### Procedure
`dp[i][j]=min score for polygon i..j`.

```python
def min_score_triangulation(values):
    n=len(values)
    dp=[[0]*n for _ in range(n)]
    for L in range(3,n+1):
        for i in range(n-L+1):
            j=i+L-1
            dp[i][j]=10**9
            for k in range(i+1,j):
                dp[i][j]=min(dp[i][j], dp[i][k]+dp[k][j]+values[i]*values[k]*values[j])
    return dp[0][n-1]

print(min_score_triangulation([1,2,3]))  # 6
```

---

## 8) Stone Game (interval game)

### Question
Max score difference first player can get.

### Input
`piles=[5,3,4,5]`

### Output
`1` (Alex wins)

### Procedure
`dp[i][j]=max(current-first-other) for interval`.

```python
def stone_game_score(piles):
    n=len(piles)
    dp=[[0]*n for _ in range(n)]
    for i in range(n): dp[i][i]=piles[i]
    for L in range(2,n+1):
        for i in range(n-L+1):
            j=i+L-1
            dp[i][j]=max(piles[i]-dp[i+1][j], piles[j]-dp[i][j-1])
    return dp[0][n-1]

print(stone_game_score([5,3,4,5]))  # 1
```

---

## 9) Merge Stones (minimum cost)

### Question
Merge adjacent piles; merging cost is sum. Min total cost (k=2).

### Input
`stones=[3,2,4,1]`

### Output
`20`

### Procedure
Prefix sums + interval split.

```python
def min_merge_stones(stones):
    n=len(stones)
    pref=[0]*(n+1)
    for i in range(n): pref[i+1]=pref[i]+stones[i]
    dp=[[0]*n for _ in range(n)]
    for L in range(2,n+1):
        for i in range(n-L+1):
            j=i+L-1
            dp[i][j]=10**9
            for k in range(i,j):
                dp[i][j]=min(dp[i][j], dp[i][k]+dp[k+1][j]+pref[j+1]-pref[i])
    return dp[0][n-1]

print(min_merge_stones([3,2,4,1]))  # 20
```
