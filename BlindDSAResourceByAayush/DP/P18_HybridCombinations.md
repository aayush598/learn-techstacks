# P18 — Hybrid Combinations

## Pattern
Real problems often combine DP with another technique.

---

## 1) DP + Binary Search (LIS O(n log n))

### Question
LIS length fast.

### Input
`nums=[10,9,2,5,3,7,101,18]`

### Output
`4`

### Procedure
Binary search finds replacement position in `tails`.

```python
import bisect

def lis(nums):
    tails = []
    for x in nums:
        i = bisect.bisect_left(tails, x)
        if i == len(tails): tails.append(x)
        else: tails[i] = x
    return len(tails)

print(lis([10,9,2,5,3,7,101,18]))  # 4
```

---

## 2) DP + Bitmask (TSP)

### Question
Minimum route visiting all cities.

### Input
`dist=[[0,10,15,20],[10,0,35,25],[15,35,0,30],[20,25,30,0]]`

### Output
`80`

### Procedure
mask tracks visited cities, dp[mask][i] best ending at i.

```python
def tsp(dist):
    n = len(dist)
    N = 1 << n
    INF = 10**9
    dp = [[INF]*n for _ in range(N)]
    dp[1][0] = 0
    for mask in range(N):
        for i in range(n):
            if not (mask & (1<<i)) or dp[mask][i]==INF: continue
            for j in range(n):
                if mask & (1<<j): continue
                nm = mask | (1<<j)
                dp[nm][j] = min(dp[nm][j], dp[mask][i] + dist[i][j])
    full = N-1
    return min(dp[full][i] + dist[i][0] for i in range(n))

print(tsp([[0,10,15,20],[10,0,35,25],[15,35,0,30],[20,25,30,0]]))  # 80
```

---

## 3) DP + Graph (DAG longest path)

### Question
Longest path in DAG.

### Input
`n=4, edges=[(0,1,3),(0,2,2),(1,2,1),(1,3,4),(2,3,2)], src=0`

### Output
`7` (0->1->3)

### Procedure
Topo order then relax edges.

```python
from collections import deque

def longest_dag(n, edges, src):
    g=[[] for _ in range(n)]
    indeg=[0]*n
    for u,v,w in edges:
        g[u].append((v,w)); indeg[v]+=1
    q=deque([i for i in range(n) if indeg[i]==0])
    topo=[]
    while q:
        u=q.popleft(); topo.append(u)
        for v,_ in g[u]:
            indeg[v]-=1
            if indeg[v]==0: q.append(v)
    dp=[-10**9]*n; dp[src]=0
    for u in topo:
        if dp[u]==-10**9: continue
        for v,w in g[u]: dp[v]=max(dp[v],dp[u]+w)
    return max(dp)

print(longest_dag(4,[(0,1,3),(0,2,2),(1,2,1),(1,3,4),(2,3,2)],0)) # 7
```

---

## 4) DP + Knapsack + Reconstruction

### Question
Subset sum with reconstruction.

### Input
`arr=[3,34,4,12,5,2], target=9`

### Output
`(True,[4,5])`

```python
def subset_with_path(arr,target):
    dp={0:[]}
    for x in arr:
        for s,path in list(dp.items()):
            ns=s+x
            if ns<=target and ns not in dp:
                dp[ns]=path+[x]
    return (target in dp, dp.get(target,[]))

print(subset_with_path([3,34,4,12,5,2],9))  # (True, [4, 5])
```

---

## 5) DP + Binary Search (Minimum capacity / Koko style)

### Question
Minimum speed/capacity to finish within limit.

### Input
`piles=[3,6,7,11], h=8`

### Output
`4`

```python
def min_eating_speed(piles,h):
    def can(k):
        return sum((p+k-1)//k for p in piles) <= h
    lo,hi=1,max(piles)
    ans=hi
    while lo<=hi:
        mid=(lo+hi)//2
        if can(mid): ans=mid; hi=mid-1
        else: lo=mid+1
    return ans

print(min_eating_speed([3,6,7,11],8))  # 4
```

---

## 6) DP + Prefix Sum

### Question
Number of subarrays with sum k (count DP).

### Input
`nums=[1,1,1], k=2`

### Output
`2`

```python
def subarray_sum(nums,k):
    from collections import defaultdict
    cnt=defaultdict(int); cnt[0]=1
    s=ans=0
    for x in nums:
        s+=x
        ans+=cnt[s-k]
        cnt[s]+=1
    return ans

print(subarray_sum([1,1,1],2))  # 2
```

---

## 7) DP + Monotonic Queue

### Question
Max sum subarray length <= k.

### Input
`arr=[10,-2,3,-5,7], k=2`

### Output
`13`

```python
from collections import deque

def max_sum_len_k(arr,k):
    n=len(arr)
    pref=[0]
    for x in arr: pref.append(pref[-1]+x)
    dq=deque([0])
    ans=-10**18
    for i in range(1,n+1):
        while dq and dq[0] < i-k: dq.popleft()
        ans=max(ans,pref[i]-pref[dq[0]])
        while dq and pref[dq[-1]]>=pref[i]: dq.pop()
        dq.append(i)
    return ans

print(max_sum_len_k([10,-2,3,-5,7],2))  # 13
```

---

## 8) Digit DP + Bitmask

### Question
Count numbers <= N with all unique digits.

### Input
`N=20`

### Output
`20`

```python
from functools import lru_cache

def unique_digits_upto(N):
    s=list(map(int,str(N)))
    @lru_cache(None)
    def dp(pos,mask,tight,started):
        if pos==len(s): return 1
        limit=s[pos] if tight else 9
        ans=0
        for d in range(limit+1):
            if started and (mask&(1<<d)): continue
            ns=started or d!=0
            nm = mask|(1<<d) if ns else mask
            ans+=dp(pos+1,nm,tight and d==limit,ns)
        return ans
    return dp(0,0,True,False)

print(unique_digits_upto(20))  # 20
```

---

## 9) Tree DP + Knapsack (concept)

### Question
Select nodes in tree with total weight limit (knapsack on subtree).

### Input
small tree

### Output
max value

```python
# concept: merge child knapsack arrays into parent
def merge(a,b):
    c=[-10**9]*(len(a)+len(b)-1)
    for i,va in enumerate(a):
        for j,vb in enumerate(b): c[i+j]=max(c[i+j],va+vb)
    return c

print(merge([0,5],[0,3,6]))  # [0, 8, 11, 6] style
```

---

## 10) DP + Matrix Exponentiation

### Question
Count ways for large n.

### Input
`n=10^18` style

### Output
use mat pow

```python
MOD=10**9+7
def mul(A,B):
    return [[sum(A[i][k]*B[k][j] for k in range(len(B)))%MOD for j in range(len(B[0]))] for i in range(len(A))]
def mpow(M,p):
    R=[[1 if i==j else 0 for j in range(len(M))] for i in range(len(M))]
    while p:
        if p&1: R=mul(R,M)
        M=mul(M,M); p//=2
    return R
print(mpow([[1,1],[1,0]],5)[0][0])  # F(6)=8
```
