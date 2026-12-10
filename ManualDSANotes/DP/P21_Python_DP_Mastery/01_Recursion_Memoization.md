# 1. Python Recursion and Memoization

## lru_cache / cache
```python
from functools import lru_cache

@lru_cache(None)
def dp(i, j):
    if i==0: return 0
    return ...
```
Python 3.9+: `from functools import cache`.

## Recursion limit
```python
import sys
sys.setrecursionlimit(10**7)
```
Still risky for deep recursion in Python; prefer iterative for 10^6.

## Dict memo for complex keys
```python
memo={}
def f(i,j,state):
    key=(i,j,state)
    if key in memo: return memo[key]
    ...
```

## Edge cases
- mutable args not hashable for lru_cache
- clear cache between test cases: `f.cache_clear()`
- recursion depth
- default mutable argument bug

## When to use
Top-down good when states sparse.
