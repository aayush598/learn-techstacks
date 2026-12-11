# P23 — Greedy Edge Cases and Testing

---

## 1) Empty / single element
```python
def can_jump(nums):
    far=0
    for i,x in enumerate(nums):
        if i>far: return False
        far=max(far,i+x)
    return True
print(can_jump([]))   # True (empty)
print(can_jump([0]))  # True
```

## 2) Already sorted / reverse sorted
```python
print(sorted([3,2,1]))  # [1,2,3]
```

## 3) Ties
```python
intervals=[(1,2),(1,2),(2,3)]
intervals.sort(key=lambda x:(x[1],x[0]))
print(intervals)
```

## 4) Impossible case
```python
def min_jumps(nums):
    if len(nums)<=1: return 0
    jumps=cur_end=far=0
    for i in range(len(nums)-1):
        far=max(far,i+nums[i])
        if i==cur_end:
            jumps+=1; cur_end=far
            if cur_end<=i: return -1
    return jumps
print(min_jumps([0,2,3]))  # -1
```

## 5) Negative/zero values
```python
print(max([ -5,-2,-3 ]))  # -2
```

## 6) Counterexample testing
Always try to break greedy with: non-canonical coins, weighted intervals, 0/1 knapsack.

```python
# greedy fails
coins=[1,3,4]; amount=6
# greedy picks 4,1,1 not 3,3
print('counterexample:', coins, amount)
```
