# P24 — Greedy Difficulty Ladder

## Level 1
- Assign cookies
- Lemonade change
- Can place flowers

## Level 2
- Activity selection
- Fractional knapsack
- Jump game

## Level 3
- Jump game II
- Gas station
- Non-overlapping intervals

## Level 4
- Meeting rooms II / min platforms
- Task scheduler
- Candy

## Level 5
- Job sequencing with deadlines
- IPO
- Course schedule III

## Level 6
- Minimum refueling stops
- Split array largest sum (binary+greedy)
- Remove K digits

## Example ladder problem

### Question
Min arrows to burst balloons.

### Input
`[[10,16],[2,8],[1,6],[7,12]]`

### Output
`2`

```python
def min_arrows(points):
    points.sort(key=lambda x:x[1])
    ans=1; end=points[0][1]
    for s,e in points[1:]:
        if s>end: ans+=1; end=e
    return ans

print(min_arrows([[10,16],[2,8],[1,6],[7,12]]))  # 2
```
