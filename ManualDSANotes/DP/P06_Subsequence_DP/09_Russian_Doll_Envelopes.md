# 9. Russian Doll Envelopes

## 1. Problem
Envelopes (w,h). One fits if w1<w2 and h1<h2. Max nesting.

## 2. Sort + LIS
Sort width asc, height desc for tie. LIS on heights.

```python
import bisect
def maxEnvelopes(envelopes):
    envelopes.sort(key=lambda x:(x[0], -x[1]))
    tails=[]
    for w,h in envelopes:
        i=bisect.bisect_left(tails,h)
        if i==len(tails): tails.append(h)
        else: tails[i]=h
    return len(tails)
```

## 3. Edge cases
- same width cannot nest: [5,4],[5,5]
- same height cannot nest
- [1,1],[1,1],[1,1] => 1
- unsorted input

## 4. Question bank
- LC 354 Russian Doll Envelopes
- LC 1691 Max Height by Stacking Cuboids
- Box stacking
- Building bridges
- LIS 2D
