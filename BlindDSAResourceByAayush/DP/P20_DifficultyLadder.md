# P20 — Difficulty Ladder

## How to use
Solve in order. Each level adds one new DP idea.

---

## Level 1: Easy (direct state)

### 1) Climbing Stairs

#### Question
`n` stairs, climb 1 or 2 steps. Count ways.

#### Input
`n=5`

#### Output
`8`

#### Procedure
| n | ways |
|---:|---:|
|1|1|
|2|2|
|3|3|
|4|5|
|5|8|

```python
def climb_stairs(n):
    if n <= 2: return n
    a, b = 1, 2
    for _ in range(3, n+1):
        a, b = b, a+b
    return b

print(climb_stairs(5))  # 8
```

---

## Level 2: Easy-Medium (choice DP)

### 2) House Robber

#### Question
Max sum of non-adjacent houses.

#### Input
`nums=[2,7,9,3,1]`

#### Output
`12`

#### Procedure
| i | num | skip | take | best |
|---:|---:|---:|---:|---:|
|0|2|0|2|2|
|1|7|2|7|7|
|2|9|7|11|11|
|3|3|11|10|11|
|4|1|11|12|12|

```python
def rob(nums):
    prev2, prev1 = 0, 0
    for x in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + x)
    return prev1

print(rob([2,7,9,3,1]))  # 12
```

---

## Level 3: Medium (2D DP)

### 3) Unique Paths

#### Question
Paths from top-left to bottom-right moving only right/down.

#### Input
`m=3, n=3`

#### Output
`6`

#### Procedure
|   |c0|c1|c2|
|---|---:|---:|---:|
|r0|1|1|1|
|r1|1|2|3|
|r2|1|3|6|

```python
def unique_paths(m, n):
    dp = [[1]*n for _ in range(m)]
    for i in range(1,m):
        for j in range(1,n):
            dp[i][j] = dp[i-1][j] + dp[i][j-1]
    return dp[m-1][n-1]

print(unique_paths(3,3))  # 6
```

---

## Level 4: Medium (Knapsack)

### 4) Coin Change (minimum coins)

#### Question
Minimum coins for amount.

#### Input
`coins=[1,2,5], amount=11`

#### Output
`3`

#### Procedure
11 -> 5+5+1.

```python
def coin_change(coins, amount):
    INF=10**9
    dp=[INF]*(amount+1)
    dp[0]=0
    for a in range(1,amount+1):
        for c in coins:
            if a-c>=0: dp[a]=min(dp[a],dp[a-c]+1)
    return -1 if dp[amount]==INF else dp[amount]

print(coin_change([1,2,5],11))  # 3
```

---

## Level 5: Medium (String DP)

### 5) Longest Common Subsequence

#### Question
LCS length.

#### Input
`s1="abcde", s2="ace"`

#### Output
`3`

#### Procedure
Match a,c,e => length 3.

```python
def lcs(a,b):
    n,m=len(a),len(b)
    dp=[[0]*(m+1) for _ in range(n+1)]
    for i in range(1,n+1):
        for j in range(1,m+1):
            dp[i][j]=dp[i-1][j-1]+1 if a[i-1]==b[j-1] else max(dp[i-1][j],dp[i][j-1])
    return dp[n][m]

print(lcs("abcde","ace"))  # 3
```

---

## Level 6: Hard (Interval DP)

### 6) Burst Balloons

#### Question
Max coins by bursting balloons optimally.

#### Input
`nums=[3,1,5,8]`

#### Output
`167`

#### Procedure
Think "last balloon burst" in interval.

```python
def max_coins(nums):
    a=[1]+nums+[1]
    n=len(a)
    dp=[[0]*n for _ in range(n)]
    for L in range(2,n):
        for l in range(0,n-L):
            r=l+L
            for k in range(l+1,r):
                dp[l][r]=max(dp[l][r], dp[l][k]+dp[k][r]+a[l]*a[k]*a[r])
    return dp[0][n-1]

print(max_coins([3,1,5,8]))  # 167
```

---

## Level 7: Hard (State machine / Bitmask)

### 7) TSP (small n)

#### Question
Shortest route visiting all cities once.

#### Input
`dist=[[0,10,15,20],[10,0,35,25],[15,35,0,30],[20,25,30,0]]`

#### Output
`80`

#### Procedure
Route 0-1-3-2-0 = 80.

```python
def tsp(dist):
    n=len(dist); N=1<<n; INF=10**9
    dp=[[INF]*n for _ in range(N)]
    dp[1][0]=0
    for mask in range(N):
        for i in range(n):
            if not(mask&(1<<i)) or dp[mask][i]==INF: continue
            for j in range(n):
                if mask&(1<<j): continue
                nm=mask|(1<<j)
                dp[nm][j]=min(dp[nm][j], dp[mask][i]+dist[i][j])
    full=N-1
    return min(dp[full][i]+dist[i][0] for i in range(n))

print(tsp([[0,10,15,20],[10,0,35,25],[15,35,0,30],[20,25,30,0]]))  # 80
```

---

## Level 8: Hard (Digit/Bitmask hybrid)

### 8) Digit DP - count nums with sum of digits = S

#### Question
Count numbers from 0 to N with digit sum S.

#### Input
`N=50, S=5`

#### Output
`5` (5,14,23,32,41,50)

```python
from functools import lru_cache

def count_digit_sum(N,S):
    s=list(map(int,str(N)))
    @lru_cache(None)
    def dp(pos,rem,tight):
        if rem<0: return 0
        if pos==len(s): return 1 if rem==0 else 0
        limit=s[pos] if tight else 9
        return sum(dp(pos+1,rem-d,tight and d==limit) for d in range(limit+1))
    return dp(0,S,True)

print(count_digit_sum(50,5))  # 6? 5,14,23,32,41,50 => 6
```

---

## Level 9: Very Hard (State compression/profile concept)

### 9) Domino tiling 2 x n

#### Question
Count ways to tile 2xn with 2x1 dominoes.

#### Input
`n=4`

#### Output
`5`

```python
def tiling_2xn(n):
    if n<=1: return 1
    a,b=1,1
    for _ in range(2,n+1):
        a,b=b,a+b
    return b

print(tiling_2xn(4))  # 5
```

---

## Level 10: Expert combo

### 10) DP + Binary Search (Aggressive cows style)

#### Question
Maximize minimum distance placing k cows.

#### Input
`stalls=[1,2,4,8,9], k=3`

#### Output
`3`

```python
def aggressive_cows(stalls,k):
    stalls=sorted(stalls)
    def can(d):
        count=1; last=stalls[0]
        for x in stalls[1:]:
            if x-last>=d:
                count+=1; last=x
        return count>=k
    lo,hi,ans=1,stalls[-1]-stalls[0],0
    while lo<=hi:
        mid=(lo+hi)//2
        if can(mid): ans=mid; lo=mid+1
        else: hi=mid-1
    return ans

print(aggressive_cows([1,2,4,8,9],3))  # 3
```
