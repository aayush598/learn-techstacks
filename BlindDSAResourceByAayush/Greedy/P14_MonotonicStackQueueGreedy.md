# P14 — Monotonic Stack / Queue + Greedy

---

## 1) Next Greater Element

### Question
For each element find next greater to right.

### Input
`[2,1,2,4,3]`

### Output
`[4,2,4,-1,-1]`

```python
def next_greater(nums):
    res=[-1]*len(nums); st=[]
    for i,x in enumerate(nums):
        while st and nums[st[-1]]<x:
            res[st.pop()]=x
        st.append(i)
    return res

print(next_greater([2,1,2,4,3]))  # [4,2,4,-1,-1]
```

---

## 2) Daily Temperatures

### Question
Days until warmer temperature.

### Input
`[73,74,75,71,69,72,76,73]`

### Output
`[1,1,4,2,1,1,0,0]`

```python
def daily_temperatures(temps):
    res=[0]*len(temps); st=[]
    for i,t in enumerate(temps):
        while st and temps[st[-1]]<t:
            j=st.pop(); res[j]=i-j
        st.append(i)
    return res

print(daily_temperatures([73,74,75,71,69,72,76,73]))
```

---

## 3) Largest Rectangle in Histogram

### Question
Largest rectangle area.

### Input
`[2,1,5,6,2,3]`

### Output
`10`

```python
def largest_rectangle_area(h):
    st=[]; ans=0; h=h+[0]
    for i,x in enumerate(h):
        while st and h[st[-1]]>x:
            height=h[st.pop()]
            left=st[-1]+1 if st else 0
            ans=max(ans, height*(i-left))
        st.append(i)
    return ans

print(largest_rectangle_area([2,1,5,6,2,3]))  # 10
```

---

## 4) Sliding Window Maximum (monotonic deque)

### Question
Max in each window k.

### Input
`nums=[1,3,-1,-3,5,3,6,7], k=3`

### Output
`[3,3,5,5,6,7]`

```python
from collections import deque

def max_sliding_window(nums,k):
    dq=deque(); ans=[]
    for i,x in enumerate(nums):
        while dq and dq[0]<=i-k: dq.popleft()
        while dq and nums[dq[-1]]<=x: dq.pop()
        dq.append(i)
        if i>=k-1: ans.append(nums[dq[0]])
    return ans

print(max_sliding_window([1,3,-1,-3,5,3,6,7],3))
```

---

## 5) Asteroid Collision

### Question
Simulate asteroid collisions.

### Input
`[5,10,-5]`

### Output
`[5,10]`

```python
def asteroid_collision(ast):
    st=[]
    for a in ast:
        alive=True
        while alive and a<0 and st and st[-1]>0:
            if st[-1] < -a: st.pop(); continue
            elif st[-1] == -a: st.pop()
            alive=False
        if alive: st.append(a)
    return st

print(asteroid_collision([5,10,-5]))  # [5,10]
```
