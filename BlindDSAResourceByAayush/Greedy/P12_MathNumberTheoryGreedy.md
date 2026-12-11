# P12 — Mathematical and Number-Theory Greedy

---

## 1) Minimum Coins (canonical system)

### Question
Minimum coins for amount in canonical system (Indian/US-like).

### Input
`coins=[1,2,5,10], amount=28`

### Output
`[10,10,5,2,1]`

```python
def min_coins_canonical(coins,amount):
    coins=sorted(coins, reverse=True)
    res=[]
    for c in coins:
        while amount>=c:
            res.append(c); amount-=c
    return res

print(min_coins_canonical([1,2,5,10],28))
```

---

## 2) Maximize Sum of Array After K Negations

### Question
Flip sign of smallest element k times.

### Input
`nums=[4,2,3], k=1`

### Output
`5`

```python
import heapq

def largest_sum_after_k_negations(nums,k):
    heapq.heapify(nums)
    for _ in range(k):
        heapq.heapreplace(nums, -nums[0])
    return sum(nums)

print(largest_sum_after_k_negations([4,2,3],1))  # 5
```

---

## 3) Minimum Moves to Equal Array

### Question
Min increments to make all equal (increment n-1 elements).

### Input
`[1,2,3]`

### Output
`3`

```python
def min_moves(nums):
    return sum(nums)-len(nums)*min(nums)

print(min_moves([1,2,3]))  # 3
```

---

## 4) Patching Array

### Question
Minimum numbers to add so all sums 1..n can be formed.

### Input
`nums=[1,3], n=6`

### Output
`1` (add 2)

```python
def min_patches(nums,n):
    miss=1; i=0; patches=0
    while miss<=n:
        if i<len(nums) and nums[i]<=miss:
            miss+=nums[i]; i+=1
        else:
            miss+=miss; patches+=1
    return patches

print(min_patches([1,3],6))  # 1
```

---

## 5) Integer Replacement

### Question
Min operations to reduce n to 1 (if even /2, if odd +1 or -1).

### Input
`n=8`

### Output
`3`

```python
def integer_replacement(n):
    ans=0
    while n!=1:
        if n%2==0: n//=2
        elif n==3 or n%4==1: n-=1
        else: n+=1
        ans+=1
    return ans

print(integer_replacement(8))  # 3
```
