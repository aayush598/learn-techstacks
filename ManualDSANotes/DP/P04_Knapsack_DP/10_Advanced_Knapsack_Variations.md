# 10. Advanced Knapsack Variations

## 1. Reconstruction
Store choice table or 2D dp and backtrack.

## 2. Exact fill
`dp[0]=0`, others `-inf`.

## 3. Count solutions
`+` instead of max.

## 4. Large W, small value
`dp[value]=min weight`.

## 5. Large value, small W
normal.

## 6. Meet-in-the-middle (LC 2035 / 1755)
split array into halves, enumerate subset sums, merge.

```python
def subset_sums(arr):
    res=[0]
    for x in arr:
        res += [v+x for v in res]
    return res
```

## 7. Similar questions
- LC 2035 Minimum Difference
- LC 1755 Closest Subsequence Sum
- LC 805 Split Array With Same Average
- LC 416/494/1049
- GFG knapsack variants

## 8. Edge cases
- negative numbers
- overflow
- duplicates
- empty
