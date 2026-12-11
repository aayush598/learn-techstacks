# P07 — Array and Sequence Greedy

---

## 1) Maximum Subarray (Kadane)

### Question
Max contiguous sum.

### Input
`[-2,1,-3,4,-1,2,1,-5,4]`

### Output
`6`

```python
def max_subarray(nums):
    cur=best=nums[0]
    for x in nums[1:]:
        cur=max(x,cur+x)
        best=max(best,cur)
    return best

print(max_subarray([-2,1,-3,4,-1,2,1,-5,4]))  # 6
```

---

## 2) Partition Labels

### Question
Partition string into as many parts as possible so each letter appears in at most one part.

### Input
`"ababcbacadefegdehijhklij"`

### Output
`[9,7,8]`

```python
def partition_labels(s):
    last={c:i for i,c in enumerate(s)}
    res=[]; start=end=0
    for i,c in enumerate(s):
        end=max(end,last[c])
        if i==end:
            res.append(end-start+1); start=i+1
    return res

print(partition_labels("ababcbacadefegdehijhklij"))  # [9,7,8]
```

---

## 3) Non-decreasing Array

### Question
Can make array non-decreasing by modifying at most one element?

### Input
`[4,2,3]`

### Output
`True`

```python
def check_possibility(nums):
    changed=False
    for i in range(1,len(nums)):
        if nums[i]<nums[i-1]:
            if changed: return False
            changed=True
            if i>=2 and nums[i]<nums[i-2]: nums[i]=nums[i-1]
    return True

print(check_possibility([4,2,3]))  # True
```

---

## 4) Wiggle Subsequence

### Question
Longest wiggle up/down subsequence length.

### Input
`[1,7,4,9,2,5]`

### Output
`6`

```python
def wiggle_max_length(nums):
    if len(nums)<2: return len(nums)
    up=down=1
    for i in range(1,len(nums)):
        if nums[i]>nums[i-1]: up=down+1
        elif nums[i]<nums[i-1]: down=up+1
    return max(up,down)

print(wiggle_max_length([1,7,4,9,2,5]))  # 6
```

---

## 5) Minimum Moves to Make Array Equal II

### Question
Minimum moves to make all equal (inc/dec by 1).

### Input
`[1,2,3]`

### Output
`2`

```python
def min_moves2(nums):
    nums.sort(); m=nums[len(nums)//2]
    return sum(abs(x-m) for x in nums)

print(min_moves2([1,2,3]))  # 2
```

---

## 6) Max Chunks To Make Sorted

### Question
Max chunks so sorting chunks then concatenating gives sorted array.

### Input
`[1,0,2,3,4]`

### Output
`4`

```python
def max_chunks_to_sorted(arr):
    ans=mx=0
    for i,x in enumerate(arr):
        mx=max(mx,x)
        if mx==i: ans+=1
    return ans

print(max_chunks_to_sorted([1,0,2,3,4]))  # 4
```
