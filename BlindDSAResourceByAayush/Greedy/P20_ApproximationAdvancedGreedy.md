# P20 — Approximation and Advanced Greedy

---

## 1) Set Cover (greedy approximation)

### Question
Cover all elements with minimum sets.

### Input
`universe={1,2,3,4,5}, sets=[{1,2,3},{2,4},{3,4},{4,5}]`

### Output
`3` sets approx

```python
def set_cover(universe,sets):
    universe=set(universe); sets=[set(s) for s in sets]
    chosen=[]
    while universe:
        best=max(sets, key=lambda s: len(s & universe))
        if not (best & universe): break
        chosen.append(best)
        universe -= best
    return chosen

res=set_cover({1,2,3,4,5}, [{1,2,3},{2,4},{3,4},{4,5}])
print(len(res), res)
```

---

## 2) Max Coverage with K sets

### Question
Choose k sets to cover max elements.

### Input
`sets=[{1,2},{2,3},{3,4}], k=2`

### Output
covers `{1,2,3,4}`

```python
def max_coverage(sets,k):
    sets=[set(s) for s in sets]; covered=set(); chosen=[]
    for _ in range(k):
        best=max(sets, key=lambda s: len(s-covered))
        chosen.append(best); covered |= best
    return covered

print(max_coverage([{1,2},{2,3},{3,4}],2))  # {1,2,3,4}
```

---

## 3) Local Search / Approx idea

### Question
Greedy gives feasible near-optimal solution; verify by bounds.

### Input
concept

### Output
understand approximation ratio

```python
# Set cover greedy has log(n) approximation ratio (classic result)
print('Greedy set cover: good practical approx, not always exact')
```
