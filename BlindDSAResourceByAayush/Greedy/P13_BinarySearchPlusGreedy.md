# P13 — Greedy with Binary Search

## Pattern
Binary search answer `x`, use greedy `can(x)` feasibility. Needs monotonicity.

---

## 1) Koko Eating Bananas

### Question
Minimum eating speed to finish within h hours.

### Input
`piles=[3,6,7,11], h=8`

### Output
`4`

```python
def min_eating_speed(piles,h):
    def can(k):
        return sum((p+k-1)//k for p in piles) <= h
    lo,hi=1,max(piles); ans=hi
    while lo<=hi:
        mid=(lo+hi)//2
        if can(mid): ans=mid; hi=mid-1
        else: lo=mid+1
    return ans

print(min_eating_speed([3,6,7,11],8))  # 4
```

---

## 2) Allocate Minimum Pages

### Question
Minimize maximum pages allocated to a student.

### Input
`pages=[12,34,67,90], students=2`

### Output
`113`

```python
def allocate_pages(pages,students):
    if students>len(pages): return -1
    def can(limit):
        s=1; cur=0
        for p in pages:
            if p>limit: return False
            if cur+p>limit: s+=1; cur=p
            else: cur+=p
        return s<=students
    lo,hi=max(pages),sum(pages); ans=hi
    while lo<=hi:
        mid=(lo+hi)//2
        if can(mid): ans=mid; hi=mid-1
        else: lo=mid+1
    return ans

print(allocate_pages([12,34,67,90],2))  # 113
```

---

## 3) Capacity To Ship Packages

### Question
Minimum ship capacity to ship within days.

### Input
`weights=[1,2,3,4,5,6,7,8,9,10], days=5`

### Output
`15`

```python
def ship_within_days(weights,days):
    def can(cap):
        d=1; cur=0
        for w in weights:
            if cur+w>cap: d+=1; cur=0
            cur+=w
        return d<=days
    lo,hi=max(weights),sum(weights); ans=hi
    while lo<=hi:
        mid=(lo+hi)//2
        if can(mid): ans=mid; hi=mid-1
        else: lo=mid+1
    return ans

print(ship_within_days([1,2,3,4,5,6,7,8,9,10],5))  # 15
```

---

## 4) Split Array Largest Sum

### Question
Split into k subarrays minimizing largest sum.

### Input
`nums=[7,2,5,10,8], k=2`

### Output
`18`

```python
def split_array(nums,k):
    def can(limit):
        parts=1; cur=0
        for x in nums:
            if cur+x>limit: parts+=1; cur=0
            cur+=x
        return parts<=k
    lo,hi=max(nums),sum(nums); ans=hi
    while lo<=hi:
        mid=(lo+hi)//2
        if can(mid): ans=mid; hi=mid-1
        else: lo=mid+1
    return ans

print(split_array([7,2,5,10,8],2))  # 18
```
