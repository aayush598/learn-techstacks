# P06 — Two Pointers + Greedy

---

## 1) Two Sum II / Pair with target

### Question
Find pair in sorted array with sum target.

### Input
`nums=[1,2,3,4,6], target=6`

### Output
`(2,4)`

```python
def pair_sum(nums,target):
    i,j=0,len(nums)-1
    while i<j:
        s=nums[i]+nums[j]
        if s==target: return (nums[i],nums[j])
        if s<target: i+=1
        else: j-=1
    return None

print(pair_sum([1,2,3,4,6],6))  # (2,4)
```

---

## 2) Container With Most Water

### Question
Max water area.

### Input
`[1,8,6,2,5,4,8,3,7]`

### Output
`49`

```python
def max_area(h):
    i,j=0,len(h)-1; ans=0
    while i<j:
        ans=max(ans, min(h[i],h[j])*(j-i))
        if h[i]<h[j]: i+=1
        else: j-=1
    return ans

print(max_area([1,8,6,2,5,4,8,3,7]))  # 49
```

---

## 3) Squares of Sorted Array

### Question
Return sorted squares.

### Input
`[-4,-1,0,3,10]`

### Output
`[0,1,9,16,100]`

```python
def sorted_squares(nums):
    n=len(nums); res=[0]*n
    i,j=0,n-1; k=n-1
    while i<=j:
        if abs(nums[i])>abs(nums[j]): res[k]=nums[i]*nums[i]; i+=1
        else: res[k]=nums[j]*nums[j]; j-=1
        k-=1
    return res

print(sorted_squares([-4,-1,0,3,10]))
```

---

## 4) Valid Palindrome

### Question
Check palindrome ignoring non-alnum.

### Input
`"A man, a plan, a canal: Panama"`

### Output
`True`

```python
def is_palindrome(s):
    i,j=0,len(s)-1
    while i<j:
        while i<j and not s[i].isalnum(): i+=1
        while i<j and not s[j].isalnum(): j-=1
        if s[i].lower()!=s[j].lower(): return False
        i+=1; j-=1
    return True

print(is_palindrome("A man, a plan, a canal: Panama"))  # True
```

---

## 5) Remove Duplicates from Sorted Array

### Question
In-place unique count.

### Input
`[0,0,1,1,1,2,2,3,3,4]`

### Output
`5`

```python
def remove_duplicates(nums):
    if not nums: return 0
    k=1
    for i in range(1,len(nums)):
        if nums[i]!=nums[i-1]: nums[k]=nums[i]; k+=1
    return k

nums=[0,0,1,1,1,2,2,3,3,4]
k=remove_duplicates(nums)
print(k, nums[:k])  # 5 [0,1,2,3,4]
```

---

## 6) Minimize Maximum Pair Sum

### Question
Pair numbers to minimize maximum pair sum.

### Input
`[3,5,2,3]`

### Output
`7`

```python
def min_pair_sum(nums):
    nums.sort()
    i,j=0,len(nums)-1
    ans=0
    while i<j:
        ans=max(ans, nums[i]+nums[j]); i+=1; j-=1
    return ans

print(min_pair_sum([3,5,2,3]))  # 7
```
