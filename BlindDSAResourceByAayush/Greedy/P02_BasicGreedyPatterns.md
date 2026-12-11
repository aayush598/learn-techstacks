# P02 — Basic Greedy Patterns (Easy)

These are common beginner greedy problems. For each one, the key is: make the best choice now and prove why it is safe.

---

## 1) Fractional Knapsack

### Question
You have a bag with capacity `W`.
Each item has `value` and `weight`.
You can take full item or a fraction of an item.
Get maximum total value.

### Why greedy works
If we can break items, always take the item that gives more value per 1 kg first.

### Input
`items=[(60,10),(100,20),(120,30)]` as `(value, weight)`, `W=50`

### Output
`240.0`

### Procedure
| item | value/weight | take | remaining capacity | total value |
|---|---:|---:|---:|---:|
| (60,10) | 6 | full 10 | 40 | 60 |
| (100,20) | 5 | full 20 | 20 | 160 |
| (120,30) | 4 | 20 out of 30 | 0 | 240 |

```python
def fractional_knapsack(items, capacity):
    # sort by value per weight (best first)
    items_sorted = sorted(items, key=lambda item: item[0] / item[1], reverse=True)

    total_value = 0.0
    remaining_capacity = capacity

    for value, weight in items_sorted:
        if remaining_capacity == 0:
            break

        take_weight = min(weight, remaining_capacity)
        total_value += value * (take_weight / weight)
        remaining_capacity -= take_weight

    return total_value


# Example
print(fractional_knapsack([(60, 10), (100, 20), (120, 30)], 50))  # 240.0
```

---

## 2) Assign Cookies

### Question
Each child has a greed factor `g[i]` (minimum cookie size needed).
Each cookie has size `s[j]`.
A cookie can be given to at most one child.
Maximize number of content children.

### Why greedy works
Give smallest possible cookie that satisfies a child.
This saves bigger cookies for greedier children.

### Input
`g=[1,2,3], s=[1,1]`

### Output
`1`

```python
def find_content_children(greed, cookie_sizes):
    greed.sort()
    cookie_sizes.sort()

    child = 0
    cookie = 0

    while child < len(greed) and cookie < len(cookie_sizes):
        if cookie_sizes[cookie] >= greed[child]:
            # cookie is enough for this child
            child += 1
        cookie += 1

    return child


# Example
print(find_content_children([1, 2, 3], [1, 1]))  # 1
```

---

## 3) Jump Game (Can reach end?)

### Question
`nums[i]` means maximum jump length from index `i`.
Can you reach the last index?

### Easy explanation
Track the farthest index we can reach so far.
If current index is beyond farthest, we are stuck.

### Input
`nums=[2,3,1,1,4]`

### Output
`True`

```python
def can_jump(nums):
    farthest = 0

    for i, jump in enumerate(nums):
        if i > farthest:
            return False  # cannot reach this index
        farthest = max(farthest, i + jump)

    return True


# Example
print(can_jump([2, 3, 1, 1, 4]))  # True
```

---

## 4) Jump Game II (Minimum jumps)

### Question
Same array, but return minimum number of jumps to reach last index.

### Easy explanation
Think in levels/ranges.
From current range, find how far next jump can go.

### Input
`nums=[2,3,1,1,4]`

### Output
`2`

```python
def min_jumps(nums):
    jumps = 0
    current_end = 0   # end of current jump range
    farthest = 0      # farthest we can reach

    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])

        if i == current_end:
            jumps += 1
            current_end = farthest

    return jumps


# Example
print(min_jumps([2, 3, 1, 1, 4]))  # 2
```

---

## 5) Gas Station

### Question
There are gas stations in a circle.
`gas[i]` is gas you get at station `i`.
`cost[i]` is gas needed to go to next station.
Return starting station index to complete circle, else `-1`.

### Easy explanation
- If total gas < total cost, impossible.
- If tank becomes negative at `i`, start cannot be between old start and `i`; try `i+1`.

### Input
`gas=[1,2,3,4,5], cost=[3,4,5,1,2]`

### Output
`3`

```python
def can_complete_circuit(gas, cost):
    total_difference = 0
    tank = 0
    start_index = 0

    for i in range(len(gas)):
        diff = gas[i] - cost[i]
        total_difference += diff
        tank += diff

        # cannot reach i+1 from current start
        if tank < 0:
            start_index = i + 1
            tank = 0

    if total_difference >= 0:
        return start_index
    return -1


# Example
print(can_complete_circuit([1, 2, 3, 4, 5], [3, 4, 5, 1, 2]))  # 3
```

---

## 6) Candy

### Question
Children stand in a line with ratings.
Rules:
- each child gets at least 1 candy
- child with higher rating than neighbor must get more candy than that neighbor
Return minimum total candies.

### Easy explanation
Do two passes:
- left to right: satisfy left neighbor rule
- right to left: satisfy right neighbor rule

### Input
`ratings=[1,0,2]`

### Output
`5` (candies `[2,1,2]`)

```python
def candy(ratings):
    n = len(ratings)
    candies = [1] * n

    # left to right
    for i in range(1, n):
        if ratings[i] > ratings[i - 1]:
            candies[i] = candies[i - 1] + 1

    # right to left
    for i in range(n - 2, -1, -1):
        if ratings[i] > ratings[i + 1]:
            candies[i] = max(candies[i], candies[i + 1] + 1)

    return sum(candies)


# Example
print(candy([1, 0, 2]))  # 5
```

---

## 7) Boats to Save People

### Question
Each boat has weight limit and can carry at most 2 people.
Find minimum number of boats.

### Easy explanation
Try to pair the lightest person with the heaviest person.
If they cannot fit together, the heaviest must go alone.

### Input
`people=[3,2,2,1], limit=3`

### Output
`3`

```python
def num_rescue_boats(people, limit):
    people.sort()
    left = 0
    right = len(people) - 1
    boats = 0

    while left <= right:
        if people[left] + people[right] <= limit:
            left += 1  # light person also fits
        right -= 1     # heavy person always boards
        boats += 1

    return boats


# Example
print(num_rescue_boats([3, 2, 2, 1], 3))  # 3
```

---

## 8) Minimum Arrows to Burst Balloons

### Question
Each balloon is an interval `[start, end]`.
An arrow shot at x bursts all balloons where `start <= x <= end`.
Find minimum arrows.

### Easy explanation
Sort by end.
Shoot arrow at the end of first balloon.
Use same arrow while next balloon starts before/at this end.

### Input
`points=[[10,16],[2,8],[1,6],[7,12]]`

### Output
`2`

```python
def min_arrows_to_burst(points):
    points.sort(key=lambda interval: interval[1])

    arrows = 1
    arrow_position = points[0][1]

    for start, end in points[1:]:
        if start > arrow_position:
            arrows += 1
            arrow_position = end

    return arrows


# Example
print(min_arrows_to_burst([[10, 16], [2, 8], [1, 6], [7, 12]]))  # 2
```

---

## 9) Maximum Units on a Truck

### Question
Truck can carry `truckSize` boxes.
Each box type is `[numberOfBoxes, unitsPerBox]`.
Pick boxes to maximize total units.

### Input
`boxTypes=[[1,3],[2,2],[3,1]], truckSize=4`

### Output
`8`

```python
def maximum_units(box_types, truck_size):
    # take box types with more units per box first
    box_types.sort(key=lambda x: x[1], reverse=True)

    total_units = 0
    remaining = truck_size

    for box_count, units_per_box in box_types:
        take_boxes = min(box_count, remaining)
        total_units += take_boxes * units_per_box
        remaining -= take_boxes

        if remaining == 0:
            break

    return total_units


# Example
print(maximum_units([[1, 3], [2, 2], [3, 1]], 4))  # 8
```

---

## 10) Maximum Length of Pair Chain

### Question
You are given pairs `[a,b]`.
Pair `[c,d]` can come after `[a,b]` if `b < c`.
Find longest chain length.

### Easy explanation
Same as activity selection: choose pair that ends earliest.

### Input
`[[1,2],[2,3],[3,4]]`

### Output
`2`

```python
def find_longest_chain(pairs):
    pairs.sort(key=lambda p: p[1])

    current_end = -10**9
    chain_length = 0

    for start, end in pairs:
        if start > current_end:
            chain_length += 1
            current_end = end

    return chain_length


# Example
print(find_longest_chain([[1, 2], [2, 3], [3, 4]]))  # 2
```
