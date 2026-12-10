# 1. Digit DP Template

## State
`dp[pos][tight][started][...state...]`

## Template idea
```python
from functools import lru_cache

def count_upto(x):
    s=list(map(int,str(x)))
    @lru_cache(None)
    def f(pos,tight,started,state):
        if pos==len(s): return 1 if valid(state,started) else 0
        limit=s[pos] if tight else 9
        ans=0
        for d in range(0,limit+1):
            ans+=f(pos+1, tight and d==limit, started or d!=0, new_state(state,d,started))
        return ans
    return f(0,True,False,init)
```

Range: `count_upto(R)-count_upto(L-1)`.

## Edge cases
- L=0.
- leading zeros.
- tight flag.
