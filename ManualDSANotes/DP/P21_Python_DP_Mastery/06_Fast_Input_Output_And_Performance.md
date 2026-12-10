# 6. Python Performance for DP

## Tips
- prefer iterative loops over recursion in deep cases
- local variables inside loops
- avoid function calls in inner loop
- use arrays/lists, not dict when dense
- use PyPy logic if available
- `bisect` for binary search
- `deque` for monotonic queue

## Fast input
```python
import sys
sys.set_int_max_str_digits(0)
input = sys.stdin.readline
```

## When Python is borderline
- O(n*m) with n*m=10^7 tight in Python
- move heavy loops to efficient structure / simplify
- consider PyPy

## Edge cases
- memory limit for 2D lists
- recursion in judges
