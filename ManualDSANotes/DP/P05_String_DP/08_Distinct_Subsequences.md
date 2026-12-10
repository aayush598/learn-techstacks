# 8. Distinct Subsequences

## 1. Distinct Subsequences (LC 115)
Count how many subsequences of s equal t.

```python
def numDistinct(s,t):
    n,m=len(s),len(t)
    dp=[[0]*(m+1) for _ in range(n+1)]
    for i in range(n+1): dp[i][0]=1
    for i in range(1,n+1):
        for j in range(1,m+1):
            dp[i][j]=dp[i-1][j]
            if s[i-1]==t[j-1]: dp[i][j]+=dp[i-1][j-1]
    return dp[n][m]
```

## 2. Edge cases
- t empty => 1
- s empty, t non-empty => 0
- t longer => 0
- all same chars: "aaaaa","aaa" => C(5,3)=10
- large answer

## 3. Question bank

### A) LC 115 Distinct Subsequences
### B) Count distinct subsequences of a string (GFG)
Different: count unique subsequences in one string.
Use: `dp[i]=2*dp[i-1] - dp[last[s[i]]-1]`.
Edge cases: duplicates, empty subsequence counted?

### C) LC 940 Distinct Subsequences II
count unique non-empty subsequences.

### D) Number of matching subsequences (LC 792)
many words against s.

### E) LC 1987 Number of Unique Good Subsequences
binary strings.

### F) Count subsequences of type a^i b^j c^k (GFG)
state machine DP.

```python
a=ab=abc=0
for ch in s:
    if ch=='a': a = 2*a + 1
    elif ch=='b': ab = 2*ab + a
    elif ch=='c': abc = 2*abc + ab
```

### G) Count subsequences with product < K
array variant.

## 4. Pattern
- "how many times t appears in s" => 2D DP
- "count unique subsequences" => subtract duplicates
- "pattern a^i b^j c^k" => finite state counters
