# 6. Boolean Parenthesization

## 1. Problem
Expression with symbols T/F and operators &,|,^. Count ways to parenthesize so expression evaluates to True.

## 2. State
`dp[i][j][isTrue]` = ways for expression i..j to be isTrue.

## 3. Transition
Split at operator k:
leftTrue,leftFalse,rightTrue,rightFalse.
Combine based on operator.

```python
def countWays(s):
    n=len(s)
    # memoize (i,j,isTrue)
    from functools import lru_cache
    @lru_cache(None)
    def f(i,j,isTrue):
        if i>j: return 0
        if i==j:
            if isTrue: return 1 if s[i]=='T' else 0
            return 1 if s[i]=='F' else 0
        ways=0
        for k in range(i+1,j,2):
            lt=f(i,k-1,True); lf=f(i,k-1,False)
            rt=f(k+1,j,True); rf=f(k+1,j,False)
            if s[k]=='&':
                ways += lt*rt if isTrue else lt*rf+lf*rt+lf*rf
            elif s[k]=='|':
                ways += lt*rt+lt*rf+lf*rt if isTrue else lf*rf
            elif s[k]=='^':
                ways += lt*rf+lf*rt if isTrue else lt*rt+lf*rf
        return ways%1003
    return f(0,n-1,True)
```

## 4. Edge cases
- single T/F
- all &
- mod 1003 (GFG)
- long expression

## 5. Question bank
- GFG Boolean Parenthesization
- LC 241 Different Ways to Add Parentheses
- Expression evaluate to true
- Min/max value of expression
- Count ways to build expression

## 6. Pattern
Interval split at operators.
