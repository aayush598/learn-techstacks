# P03 — Sorting-Based Greedy

---

## 1) Minimum Waiting Time

### Question
Minimize total waiting time.

### Input
`[3,2,1,2,6]`

### Output
`17`

### Procedure
Sort ascending (shortest job first).

```python
def minimum_waiting_time(queries):
    queries.sort()
    total=0
    for i,d in enumerate(queries):
        total += d * (len(queries)-i-1)
    return total

print(minimum_waiting_time([3,2,1,2,6]))  # 17
```

---

## 2) Task Assignment (pair min with max)

### Question
Pair tasks to minimize max pair time.

### Input
`[6,3,2,7,5,5]`

### Output
`[(2,7),(3,6),(5,5)]` (indices in original concept)

```python
def task_assignment(tasks):
    indexed=sorted((t,i) for i,t in enumerate(tasks))
    res=[]
    i,j=0,len(indexed)-1
    while i<j:
        res.append((indexed[i][1], indexed[j][1]))
        i+=1; j-=1
    return res

print(task_assignment([6,3,2,7,5,5]))
```

---

## 3) Largest Perimeter Triangle

### Question
Largest perimeter of non-zero area triangle.

### Input
`[2,1,2]`

### Output
`5`

### Procedure
Sort desc and check `a < b+c`.

```python
def largest_perimeter(nums):
    nums.sort(reverse=True)
    for i in range(len(nums)-2):
        a,b,c = nums[i], nums[i+1], nums[i+2]
        if b+c > a:
            return a+b+c
    return 0

print(largest_perimeter([2,1,2]))  # 5
```

---

## 4) Min Absolute Difference Pairs

### Question
Pair sorted arrays/elements to minimize max difference (greedy matching).

### Input
`A=[1,4,5], B=[2,3,6]`

### Output
`1` max diff after sorting and pairing

```python
def min_max_pair_diff(A,B):
    A.sort(); B.sort()
    return max(abs(a-b) for a,b in zip(A,B))

print(min_max_pair_diff([1,4,5],[2,3,6]))  # 1
```

---

## 5) Two City Scheduling

### Question
Send n people to city A and n to city B with min cost.

### Input
`[[10,20],[30,200],[400,50],[30,20]]`

### Output
`110`

### Procedure
Sort by `costA-costB`.

| person | A-B | decision |
|---|---:|---|
|[10,20]|-10|A|
|[30,200]|-170|A|
|[30,20]|10|B|
|[400,50]|350|B|

```python
def two_city_sched_cost(costs):
    costs.sort(key=lambda x: x[0]-x[1])
    n=len(costs)//2
    return sum(costs[i][0] for i in range(n)) + sum(costs[i][1] for i in range(n,2*n))

print(two_city_sched_cost([[10,20],[30,200],[400,50],[30,20]]))  # 110
```

---

## 6) Sort by Ratio (knapsack density / unit cost)

### Question
Buy items with max value per cost under budget.

### Input
`items=[('a',60,10),('b',100,20),('c',120,30)], budget=50`

### Output
`240`

```python
def max_value_budget(items,budget):
    items.sort(key=lambda x:x[1]/x[2], reverse=True)
    val=0
    for _,v,c in items:
        take=min(c,budget)
        val+=v*take/c
        budget-=take
    return val

print(max_value_budget([('a',60,10),('b',100,20),('c',120,30)],50))  # 240.0
```
