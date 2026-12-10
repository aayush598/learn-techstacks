# 7. Wildcard and Regex Matching

## 1. Wildcard Matching (LC 44)
`?` matches one char. `*` matches empty or any sequence.

```python
def isMatch(s,p):
    n,m=len(s),len(p)
    dp=[[False]*(m+1) for _ in range(n+1)]
    dp[0][0]=True
    for j in range(1,m+1):
        if p[j-1]=='*': dp[0][j]=dp[0][j-1]
    for i in range(1,n+1):
        for j in range(1,m+1):
            if p[j-1]==s[i-1] or p[j-1]=='?':
                dp[i][j]=dp[i-1][j-1]
            elif p[j-1]=='*':
                dp[i][j]=dp[i][j-1] or dp[i-1][j]
    return dp[n][m]
```
`dp[i][j-1]` => '*' empty, `dp[i-1][j]` => '*' consumes s[i-1].

## 2. Regular Expression Matching (LC 10)
`.` matches one char. `x*` zero or more of x.

```python
def isMatch(s,p):
    n,m=len(s),len(p)
    dp=[[False]*(m+1) for _ in range(n+1)]
    dp[0][0]=True
    for j in range(2,m+1):
        if p[j-1]=='*': dp[0][j]=dp[0][j-2]
    for i in range(1,n+1):
        for j in range(1,m+1):
            if p[j-1]=='.' or p[j-1]==s[i-1]:
                dp[i][j]=dp[i-1][j-1]
            elif p[j-1]=='*':
                dp[i][j]=dp[i][j-2]  # zero
                if p[j-2]=='.' or p[j-2]==s[i-1]:
                    dp[i][j]=dp[i][j] or dp[i-1][j] # one/more
    return dp[n][m]
```

## 3. Edge cases
- s empty, p = "a*b*c*"
- p="*"
- p="*****"
- "aa" vs "a"
- "ab" vs ".*"
- "aab" vs "c*a*b"
- trailing mismatch

## 4. Question bank
- LC 10 Regular Expression Matching
- LC 44 Wildcard Matching
- GFG Wildcard Pattern Matching
- File matching/glob patterns
- SQL LIKE simplified
- Word pattern II (backtracking)

## 5. Difference
| | ? | * | . | x* |
|---|---|---|---|---|
| wildcard | one char | any seq | no | no |
| regex | no | zero+ of prev | one char | zero+ of prev |
