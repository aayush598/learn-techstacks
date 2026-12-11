# P02 — Basic Greedy Patterns

---

## 1) Fractional Knapsack

### Question
Max value in knapsack where items can be broken.

### Input
`items=[(60,10),(100,20),(120,30)], W=50` as (value,weight)

### Output
`240.0`

### Procedure
Pick highest value/weight first.

| item | v/w | take | remaining W | value |
|---|---:|---:|---:|---:|
|(60,10)|6|full|40|60|
|(100,20)|5|full|20|160|
|(120,30)|4|20/30|0|240|

```python
def fractional_knapsack(items, W):
    items = sorted(items, key=lambda x: x[0]/x[1], reverse=True)
    val = 0.0
    for v,w in items:
        if W == 0: break
        take = min(w, W)
        val += v * take / w
        W -= take
    return val

print(fractional_knapsack([(60,10),(100,20),(120,30)], 50))  # 240.0
```

---

## 2) Assign Cookies

### Question
Each child has greed factor g, each cookie has size s. Max content children.

### Input
`g=[1,2,3], s=[1,1]`

### Output
`1`

### Procedure
Sort both; give smallest sufficient cookie.

| cookie | child greed | assigned |
|---:|---:|---:|
|1|1|yes|
|1|2|no|

```python
def find_content_children(g,s):
    g.sort(); s.sort()
    i=j=0
    while i < len(g) and j < len(s):
        if s[j] >= g[i]:
            i += 1
        j += 1
    return i

print(find_content_children([1,2,3],[1,1]))  # 1
```

---

## 3) Jump Game

### Question
Can reach last index?

### Input
`nums=[2,3,1,1,4]`

### Output
`True`

### Procedure
Track farthest reachable.

| i | nums[i] | farthest |
|---:|---:|---:|
|0|2|2|
|1|3|4|

```python
def can_jump(nums):
    far = 0
    for i,x in enumerate(nums):
        if i>far: return False
        far = max(far, i+x)
    return True

print(can_jump([2,3,1,1,4]))  # True
```

---

## 4) Jump Game II (minimum jumps)

### Question
Minimum jumps to reach end.

### Input
`nums=[2,3,1,1,4]`

### Output
`2`

### Procedure
Greedy BFS levels by current range.

| jump | current range | farthest |
|---:|---|---:|
|0|[0,0]|2|
|1|[1,2]|4|
|2|reached| |

```python
def jump(nums):
    jumps = 0
    cur_end = 0
    far = 0
    for i in range(len(nums)-1):
        far = max(far, i+nums[i])
        if i == cur_end:
            jumps += 1
            cur_end = far
    return jumps

print(jump([2,3,1,1,4]))  # 2
```

---

## 5) Gas Station

### Question
Find start index to complete circular route, or -1.

### Input
`gas=[1,2,3,4,5], cost=[3,4,5,1,2]`

### Output
`3`

### Procedure
If total gas < total cost impossible. Otherwise restart when tank goes negative.

| i | tank | total | start |
|---:|---:|---:|---:|
|0|-2|-2|1|
|1|-2|-4|2|
|2|-2|-6|3|
|3|3|-3|3|
|4|6|0|3|

```python
def can_complete_circuit(gas,cost):
    total=tank=start=0
    for i in range(len(gas)):
        diff = gas[i]-cost[i]
        total += diff
        tank += diff
        if tank < 0:
            start = i+1
            tank = 0
    return start if total >= 0 else -1

print(can_complete_circuit([1,2,3,4,5],[3,4,5,1,2]))  # 3
```

---

## 6) Candy

### Question
Children in line have ratings. Each gets >=1 candy, higher rating than neighbor gets more. Min candies.

### Input
`ratings=[1,0,2]`

### Output
`5` (2,1,2)

### Procedure
Left-to-right pass then right-to-left.

| ratings | left pass | right pass final |
|---|---|---|
|1,0,2|1,1,2|2,1,2|

```python
def candy(ratings):
    n=len(ratings)
    c=[1]*n
    for i in range(1,n):
        if ratings[i]>ratings[i-1]: c[i]=c[i-1]+1
    for i in range(n-2,-1,-1):
        if ratings[i]>ratings[i+1]: c[i]=max(c[i], c[i+1]+1)
    return sum(c)

print(candy([1,0,2]))  # 5
```

---

## 7) Boats to Save People

### Question
Each boat has limit. Min boats (max 2 people per boat).

### Input
`people=[3,2,2,1], limit=3`

### Output
`3`

### Procedure
Pair lightest with heaviest if possible.

| left | right | pair | boats |
|---:|---:|---|---:|
|1|3|1+2<=3|1|
|2|2|2+2>3 take 2|2|
|2|2|2|3|

```python
def num_rescue_boats(people, limit):
    people.sort()
    i,j=0,len(people)-1
    boats=0
    while i<=j:
        if people[i]+people[j]<=limit:
            i+=1
        j-=1
        boats+=1
    return boats

print(num_rescue_boats([3,2,2,1],3))  # 3
```

---

## 8) Minimum Arrows to Burst Balloons

### Question
Balloons are intervals on x-axis. Arrow shot vertically bursts all overlapping. Min arrows.

### Input
`points=[[10,16],[2,8],[1,6],[7,12]]`

### Output
`2`

### Procedure
Sort by end; shoot at end when no overlap.

```python
def find_min_arrow_shots(points):
    points.sort(key=lambda x:x[1])
    arrows=1
    end=points[0][1]
    for s,e in points[1:]:
        if s>end:
            arrows+=1
            end=e
    return arrows

print(find_min_arrow_shots([[10,16],[2,8],[1,6],[7,12]]))  # 2
```

---

## 9) Maximum Units on a Truck

### Question
Truck size, box types [count, unitsPerBox]. Max units.

### Input
`boxTypes=[[1,3],[2,2],[3,1]], truckSize=4`

### Output
`8`

```python
def maximum_units(boxTypes, truckSize):
    boxTypes.sort(key=lambda x:x[1], reverse=True)
    ans=0
    for count,units in boxTypes:
        take=min(count, truckSize)
        ans+=take*units
        truckSize-=take
        if truckSize==0: break
    return ans

print(maximum_units([[1,3],[2,2],[3,1]],4))  # 8
```

---

## 10) Max Length of Pair Chain

### Question
Pair [a,b] can follow [c,d] if b < c. Longest chain.

### Input
`[[1,2],[2,3],[3,4]]`

### Output
`2`

```python
def find_longest_chain(pairs):
    pairs.sort(key=lambda x:x[1])
    cur = -10**9
    ans=0
    for a,b in pairs:
        if a>cur:
            ans+=1; cur=b
    return ans

print(find_longest_chain([[1,2],[2,3],[3,4]]))  # 2
```
