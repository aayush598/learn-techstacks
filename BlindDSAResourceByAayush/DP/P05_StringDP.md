# P05 — String DP

## Pattern
Common states:
- `dp[i][j]` = answer for prefixes `s[:i], t[:j]`
- `dp[i][j]` = answer for substring `s[i..j]`

---

## 1) Longest Common Subsequence (LCS)

### Question
Find length of longest subsequence common to both strings.

### Input
`s1="abcde", s2="ace"`

### Output
`3` ("ace")

### Procedure
| i\j | "" | a | c | e |
|---|---:|---:|---:|---:|
|""|0|0|0|0|
|a|0|1|1|1|
|b|0|1|1|1|
|c|0|1|2|2|
|d|0|1|2|2|
|e|0|1|2|3|

```python
def longest_common_subsequence(s1, s2):
    n = len(s1)
    m = len(s2)

    # dp[i][j] = LCS length using first i chars of s1 and first j chars of s2
    dp = [[0] * (m + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if s1[i - 1] == s2[j - 1]:
                # characters match: take diagonal + 1
                dp[i][j] = 1 + dp[i - 1][j - 1]
            else:
                # skip one char from either string
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    return dp[n][m]


# Example
print(longest_common_subsequence("abcde", "ace"))  # 3
```

---

## 2) Longest Common Substring

### Question
Longest contiguous common string.

### Input
`s1="ABCDGH", s2="ACDGHR"`

### Output
`4` ("CDGH")

### Procedure
If mismatch reset to 0.

| i\j |A|C|D|G|H|R|
|---|---:|---:|---:|---:|---:|---:|
|A|1|0|0|0|0|0|
|B|0|0|0|0|0|0|
|C|0|2|0|0|0|0|
|D|0|0|3|0|0|0|
|G|0|0|0|4|0|0|
|H|0|0|0|0|5? wait|

For "ABCDGH" vs "ACDGHR": common "CDGH" length 4.

```python
def longest_common_substring(s1, s2):
    n = len(s1)
    m = len(s2)

    # dp[i][j] = length of common substring ending at i-1 and j-1
    dp = [[0] * (m + 1) for _ in range(n + 1)]
    best = 0

    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = 1 + dp[i - 1][j - 1]
                best = max(best, dp[i][j])
            else:
                dp[i][j] = 0  # substring must be contiguous

    return best


# Example
print(longest_common_substring("ABCDGH", "ACDGHR"))  # 4
```

---

## 3) Edit Distance

### Question
Minimum operations (insert, delete, replace) to convert `s1` to `s2`.

### Input
`s1="horse", s2="ros"`

### Output
`3`

### Procedure
| i\j |""|r|o|s|
|---|---:|---:|---:|---:|
|""|0|1|2|3|
|h|1|1|2|3|
|o|2|2|1|2|
|r|3|2|2|2|
|s|4|3|3|2|
|e|5|4|4|3|

```python
def edit_distance(s1, s2):
    n, m = len(s1), len(s2)
    dp = [[0] * (m + 1) for _ in range(n + 1)]
    for i in range(n + 1): dp[i][0] = i
    for j in range(m + 1): dp[0][j] = j
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = 1 + min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1])
    return dp[n][m]

print(edit_distance("horse","ros"))  # 3
```

---

## 4) Longest Palindromic Subsequence

### Question
Length of longest palindromic subsequence.

### Input
`s="bbbab"`

### Output
`4` ("bbbb")

### Procedure
Use LCS(s, reverse(s)) or interval DP.

|   |b|b|b|a|b|
|---|---:|---:|---:|---:|---:|
|b|1|2|3|3|4|
|b|0|1|2|2|3|
|b|0|0|1|1|3|
|a|0|0|0|1|1|
|b|0|0|0|0|1|

(interval DP result dp[0][4]=4)

```python
def lps(s):
    n = len(s)
    dp = [[0] * n for _ in range(n)]
    for i in range(n - 1, -1, -1):
        dp[i][i] = 1
        for j in range(i + 1, n):
            if s[i] == s[j]:
                dp[i][j] = 2 + (dp[i + 1][j - 1] if i + 1 <= j - 1 else 0)
            else:
                dp[i][j] = max(dp[i + 1][j], dp[i][j - 1])
    return dp[0][n - 1] if n else 0

print(lps("bbbab"))  # 4
```

---

## 5) Wildcard Matching

### Question
Match string `s` with pattern `p` where `?` matches one char and `*` matches any sequence.

### Input
`s="adceb", p="*a*b"`

### Output
`True`

### Procedure
`dp[i][j]` = s[:i] matches p[:j]

| i\j |""|*|a|*|b|
|---|---|---|---|---|---|
|""|T|T|F|F|F|
|a|F|T|T|T|F|
|d|F|T|F|T|F|
|c|F|T|F|T|F|
|e|F|T|F|T|F|
|b|F|T|F|T|T|

```python
def is_match_wildcard(s, p):
    n, m = len(s), len(p)
    dp = [[False] * (m + 1) for _ in range(n + 1)]
    dp[0][0] = True
    for j in range(1, m + 1):
        if p[j - 1] == '*':
            dp[0][j] = dp[0][j - 1]
    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if p[j - 1] == s[i - 1] or p[j - 1] == '?':
                dp[i][j] = dp[i - 1][j - 1]
            elif p[j - 1] == '*':
                dp[i][j] = dp[i][j - 1] or dp[i - 1][j]
    return dp[n][m]

print(is_match_wildcard("adceb","*a*b"))  # True
```

---

## 6) Word Break

### Question
Can string be segmented into dictionary words?

### Input
`s="leetcode", wordDict=["leet","code"]`

### Output
`True`

### Procedure
`dp[i]` = can form first i chars.

| i | prefix | dp[i] |
|---:|---|---:|
|0|""|True|
|4|"leet"|True|
|8|"leetcode"|True|

```python
def word_break(s, wordDict):
    ws = set(wordDict)
    n = len(s)
    dp = [False] * (n + 1)
    dp[0] = True
    for i in range(1, n + 1):
        for j in range(i):
            if dp[j] and s[j:i] in ws:
                dp[i] = True
                break
    return dp[n]

print(word_break("leetcode",["leet","code"]))  # True
```

---

## 7) Palindrome Partitioning II (minimum cuts)

### Question
Minimum cuts needed so every part is palindrome.

### Input
`s="aab"`

### Output
`1` ("aa"|"b")

### Procedure
palindrome table then dp cuts.

| i | prefix | min cuts dp[i] |
|---:|---|---:|
|0|a|0|
|1|aa|0|
|2|aab|1|

```python
def min_cut_palindrome(s):
    n = len(s)
    pal = [[False] * n for _ in range(n)]
    for i in range(n - 1, -1, -1):
        for j in range(i, n):
            pal[i][j] = (s[i] == s[j]) and (j - i < 2 or pal[i + 1][j - 1])
    dp = [10**9] * n
    for i in range(n):
        if pal[0][i]:
            dp[i] = 0
        else:
            for j in range(1, i + 1):
                if pal[j][i]:
                    dp[i] = min(dp[i], dp[j - 1] + 1)
    return dp[n - 1] if n else 0

print(min_cut_palindrome("aab"))  # 1
```

---

## 8) Shortest Common Supersequence

### Question
Length of shortest string that has both `s1` and `s2` as subsequences.

### Input
`s1="abac", s2="cab"`

### Output
`5` ("cabac")

### Procedure
SCS length = `n + m - LCS`.

|   | value |
|---|---:|
|len(s1)|4|
|len(s2)|3|
|LCS("abac","cab")|2|
|SCS|5|

```python
def lcs_len(a,b):
    n,m=len(a),len(b)
    dp=[[0]*(m+1) for _ in range(n+1)]
    for i in range(1,n+1):
        for j in range(1,m+1):
            dp[i][j]=dp[i-1][j-1]+1 if a[i-1]==b[j-1] else max(dp[i-1][j],dp[i][j-1])
    return dp[n][m]

def scs_length(a,b):
    return len(a)+len(b)-lcs_len(a,b)

print(scs_length("abac","cab"))  # 5
```

---

## 9) Distinct Subsequences

### Question
Count how many times `t` appears as subsequence in `s`.

### Input
`s="rabbbit", t="rabbit"`

### Output
`3`

### Procedure
`dp[i][j]` ways using `s[:i]` to form `t[:j]`.

```python
def num_distinct(s,t):
    n,m=len(s),len(t)
    dp=[[0]*(m+1) for _ in range(n+1)]
    for i in range(n+1): dp[i][0]=1
    for i in range(1,n+1):
        for j in range(1,m+1):
            dp[i][j]=dp[i-1][j]
            if s[i-1]==t[j-1]:
                dp[i][j]+=dp[i-1][j-1]
    return dp[n][m]

print(num_distinct("rabbbit","rabbit"))  # 3
```

---

## 10) Interleaving String

### Question
Can `s3` be formed by interleaving `s1` and `s2`?

### Input
`s1="aabcc", s2="dbbca", s3="aadbbcbcac"`

### Output
`True`

### Procedure
`dp[i][j]` = can form `s1[:i]+s2[:j]`.

```python
def is_interleave(s1,s2,s3):
    n,m=len(s1),len(s2)
    if n+m!=len(s3): return False
    dp=[[False]*(m+1) for _ in range(n+1)]
    dp[0][0]=True
    for i in range(n+1):
        for j in range(m+1):
            if i>0 and dp[i-1][j] and s1[i-1]==s3[i+j-1]: dp[i][j]=True
            if j>0 and dp[i][j-1] and s2[j-1]==s3[i+j-1]: dp[i][j]=True
    return dp[n][m]

print(is_interleave("aabcc","dbbca","aadbbcbcac"))  # True
```

---

## 11) Longest Palindromic Substring

### Question
Return longest palindromic substring.

### Input
`s="babad"`

### Output
`"bab"` (or "aba")

### Procedure
Interval DP table `pal[i][j]`.

```python
def longest_pal_substring(s):
    n=len(s)
    if n==0: return ""
    dp=[[False]*n for _ in range(n)]
    start=0; best=1
    for i in range(n): dp[i][i]=True
    for i in range(n-1,-1,-1):
        for j in range(i+1,n):
            if s[i]==s[j] and (j-i==1 or dp[i+1][j-1]):
                dp[i][j]=True
                if j-i+1>best:
                    start=i; best=j-i+1
    return s[start:start+best]

print(longest_pal_substring("babad"))  # bab
```

---

## 12) Regular Expression Matching ('.' and '*')

### Question
Match string with regex where `.` any char, `*` zero or more of previous.

### Input
`s="aab", p="c*a*b"`

### Output
`True`

### Procedure
`dp[i][j]` match `s[:i], p[:j]`.

```python
def is_match_regex(s,p):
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
                dp[i][j]=dp[i][j-2]
                if p[j-2]=='.' or p[j-2]==s[i-1]:
                    dp[i][j]=dp[i][j] or dp[i-1][j]
    return dp[n][m]

print(is_match_regex("aab","c*a*b"))  # True
```
