# P17 — Automaton and Advanced State DP

## Pattern
State is not just index; it can be (index, last_char/mode/mask/profile).
Useful for string construction and state-machine transitions.

---

## 1) Valid strings with no "aaa" pattern

### Question
Count strings of length n made of 'a','b' with no three 'a' in a row.

### Input
`n=3`

### Output
`7`

### Procedure
State = number of trailing 'a's (0,1,2).

| n | end0(b) | end1(a) | end2(aa) | total |
|---:|---:|---:|---:|---:|
|0|1|0|0|1|
|1|1|1|0|2|
|2|2|1|1|4|
|3|4|2|1|7|

Valid n=3: aab,aba,abb,baa,bab,bba,bbb.

```python
def strings_no_aaa(n):
    end0, end1, end2 = 1, 0, 0  # n=0
    for _ in range(n):
        end0, end1, end2 = end0 + end1 + end2, end0, end1
    return end0 + end1 + end2

print(strings_no_aaa(3))  # 7
```

---

## 2) Student Attendance Record II

### Question
Count records of length n with letters A/L/P: no 2+ 'A' total and no 3 consecutive 'L'.

### Input
`n=2`

### Output
`8`

### Procedure
State: (A_count 0/1, trailing_L 0/1/2).

For n=2: PP,AP,PA,LP,PL,AL,LA,LL => 8.

```python
def check_record(n):
    MOD = 10**9 + 7
    # dp[a][l] = ways with a A's and l trailing L's
    dp = [[0] * 3 for _ in range(2)]
    dp[0][0] = 1
    for _ in range(n):
        new = [[0] * 3 for _ in range(2)]
        for a in range(2):
            for l in range(3):
                val = dp[a][l]
                if val == 0: continue
                # add P
                new[a][0] = (new[a][0] + val) % MOD
                # add A
                if a == 0:
                    new[1][0] = (new[1][0] + val) % MOD
                # add L
                if l < 2:
                    new[a][l + 1] = (new[a][l + 1] + val) % MOD
        dp = new
    return sum(sum(row) for row in dp) % MOD

print(check_record(2))  # 8
```

---

## 3) KMP failure-function DP idea

### Question
Build LPS (longest proper prefix which is also suffix) array for pattern.

### Input
`pattern="ababcab"`

### Output
`[0,0,1,2,0,1,2]`

### Procedure
| i | char | lps[i] | meaning |
|---:|---|---:|---|
|0|a|0| |
|1|b|0| |
|2|a|1|"a"|
|3|b|2|"ab"|
|4|c|0| |
|5|a|1|"a"|
|6|b|2|"ab"|

```python
def build_lps(p):
    lps = [0] * len(p)
    length = 0
    i = 1
    while i < len(p):
        if p[i] == p[length]:
            length += 1
            lps[i] = length
            i += 1
        elif length != 0:
            length = lps[length - 1]
        else:
            lps[i] = 0
            i += 1
    return lps

print(build_lps("ababcab"))  # [0,0,1,2,0,1,2]
```

---

## 4) Finite State Machine DP (vowel/consonant rule example)

### Question
Count strings of length n with no two vowels adjacent (alphabet simplified: V,C).

### Input
`n=2`

### Output
`3` (CC,CV,VC)

```python
def no_adjacent_vowels(n):
    # state 0: ends with consonant, state 1: ends with vowel
    c,v=1,1
    for _ in range(2,n+1):
        c,v = c+v, c
    return c+v

print(no_adjacent_vowels(2))  # 3
```

---

## 5) Aho-Corasick / Forbidden Pattern DP (concept)

### Question
Count binary strings of length n not containing "11".

### Input
`n=3`

### Output
`5` (000,001,010,100,101)

```python
def count_no_pattern(n, forbidden="11"):
    # simple automaton states = length of matched prefix
    m=len(forbidden)
    # build prefix transitions
    from functools import lru_cache
    @lru_cache(None)
    def next_state(state, ch):
        s = forbidden[:state] + ch
        for k in range(min(len(s), m), -1, -1):
            if forbidden.startswith(s[len(s)-k:]): return k
        return 0
    @lru_cache(None)
    def dp(i,state):
        if state==m: return 0
        if i==n: return 1
        ans=0
        for ch in '01':
            ns=next_state(state,ch)
            if ns!=m: ans+=dp(i+1,ns)
        return ans
    return dp(0,0)

print(count_no_pattern(3,'11'))  # 5
```

---

## 6) DP with Modular Constraint (remainder state)

### Question
Count binary strings of length n whose value mod 3 is 0.

### Input
`n=2`

### Output
`2` (00,11)

```python
def count_mod3_binary(n):
    dp=[0,0,0]
    dp[0]=1  # empty
    for _ in range(n):
        new=[0,0,0]
        for r in range(3):
            new[(2*r)%3]+=dp[r]      # append 0
            new[(2*r+1)%3]+=dp[r]    # append 1
        dp=new
    return dp[0]

print(count_mod3_binary(2))  # 2
```
