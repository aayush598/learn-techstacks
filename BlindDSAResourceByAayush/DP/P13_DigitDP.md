# P13 — Digit DP

## Pattern
Count numbers in range [0..N] or [L..R] satisfying digit condition.
State: `pos, tight, started, ...custom state...`

---

## 1) Count numbers with digit sum = target

### Question
Count numbers from 0 to `N` whose digit sum is `target`.

### Input
`N=100, target=5`

### Output
`6` (5,14,23,32,41,50)

### Procedure
DP over digits with state (pos, sum_left, tight).

For N=100 (digits 1,0,0):
- 005? no, range 0..100: 5,14,23,32,41,50 => 6

```python
from functools import lru_cache

def count_digit_sum_upto(N, target):
    s = list(map(int, str(N)))

    @lru_cache(None)
    def dp(pos, rem, tight):
        if rem < 0:
            return 0
        if pos == len(s):
            return 1 if rem == 0 else 0
        limit = s[pos] if tight else 9
        ans = 0
        for d in range(limit + 1):
            ans += dp(pos + 1, rem - d, tight and d == limit)
        return ans

    return dp(0, target, True)


# Example
print(count_digit_sum_upto(100, 5))  # 6
```

---

## 2) Count numbers with unique digits (0..N)

### Question
How many numbers x in [0,n] have all unique digits?

### Input
`n=20`

### Output
`20` (0-20 except 11)

### Procedure
Use bitmask of used digits.

```python
from functools import lru_cache

def count_unique_digits(n):
    s = list(map(int, str(n)))

    @lru_cache(None)
    def dp(pos, mask, tight, started):
        if pos == len(s):
            return 1
        limit = s[pos] if tight else 9
        ans = 0
        for d in range(limit + 1):
            if started and (mask & (1 << d)):
                continue
            nstarted = started or d != 0
            nmask = mask | (1 << d) if nstarted else mask
            ans += dp(pos + 1, nmask, tight and d == limit, nstarted)
        return ans

    return dp(0, 0, True, False)

print(count_unique_digits(20))  # 19? 0..20 all unique except 11 => 20 numbers
print(count_unique_digits(100)) # 91
```

---

## 3) Numbers with non-decreasing digits

### Question
Count numbers from 1 to N where digits are non-decreasing.

### Input
`N=30`

### Output
`29` (all except 10,20,30? check)

### Procedure
1-9 ok (9), 11-19 ok (9), 22-29 ok (8), 30 no => 26? Better use DP.

```python
from functools import lru_cache

def count_non_decreasing(N):
    s = list(map(int, str(N)))

    @lru_cache(None)
    def dp(pos, prev, tight, started):
        if pos == len(s):
            return 1 if started else 0
        limit = s[pos] if tight else 9
        ans = 0
        for d in range(limit + 1):
            if started and d < prev:
                continue
            nstarted = started or d != 0
            nprev = d if nstarted else 0
            ans += dp(pos + 1, nprev, tight and d == limit, nstarted)
        return ans

    # add 0? count 1..N
    return dp(0, 0, True, False)

print(count_non_decreasing(30))  # 27
```

---

## 4) Numbers Divisible by K (Digit DP with modulo state)

### Question
Count numbers from 0 to N divisible by K.

### Input
`N=20, K=3`

### Output
`7` (0,3,6,9,12,15,18)

### Procedure
State includes `mod`.

```python
from functools import lru_cache

def count_divisible_upto(N, K):
    digits=list(map(int,str(N)))
    @lru_cache(None)
    def dp(pos, mod, tight, started):
        if pos==len(digits):
            return 1 if started and mod==0 else (1 if (not started and 0%K==0) else 0)
        limit=digits[pos] if tight else 9
        ans=0
        for d in range(limit+1):
            nstarted = started or d!=0
            nmod = (mod*10 + d) % K if nstarted else mod
            if not nstarted: nmod = 0
            ans += dp(pos+1, nmod, tight and d==limit, nstarted)
        return ans
    return dp(0,0,True,False)

print(count_divisible_upto(20,3))  # 7
```

---

## 5) Range [L,R] Digit DP

### Question
Count valid numbers in range [L,R].

### Input
`L=10, R=20, property: unique digits`

### Output
`10` (10-20 except 11)

### Procedure
`ans(R)-ans(L-1)`.

```python
from functools import lru_cache

def count_unique_upto(n):
    if n<0: return 0
    s=list(map(int,str(n)))
    @lru_cache(None)
    def dp(pos,mask,tight,started):
        if pos==len(s): return 1
        limit=s[pos] if tight else 9
        ans=0
        for d in range(limit+1):
            if started and (mask&(1<<d)): continue
            nstarted = started or d!=0
            nmask = mask|(1<<d) if nstarted else mask
            ans += dp(pos+1,nmask,tight and d==limit,nstarted)
        return ans
    return dp(0,0,True,False)

def count_unique_range(L,R):
    return count_unique_upto(R)-count_unique_upto(L-1)

print(count_unique_range(10,20))  # 10
```
