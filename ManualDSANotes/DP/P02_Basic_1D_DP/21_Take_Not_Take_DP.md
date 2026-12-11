# 21. Take / Not Take DP (1D selection)

## Core concept
For each element/position decide:
- **Take** it (and gain/pay something, maybe with restriction)
- **Not take** it

General:
`dp[i] = opt(take(i), not_take(i))`

This is the base of House Robber, knapsack-style 1D, scheduling choices, delete/earn style decisions.

## State options
- `dp[i]` = best answer using prefix `0..i`
- `dp_take[i], dp_skip[i]` = answer ending at i with choice
- `dp[i][k]` = answer using prefix i with exactly/at most k picks

## Concepts to cover
1. Basic take/not-take.
2. Max/min sum selection.
3. Restrictions (adjacency/gap).
4. Mandatory/forbidden elements.
5. Negative/zero/duplicate values.
6. Min/max/exactly/at-most/at-least K selected.
7. Selection penalty or position-dependent reward.
8. Depends on previous choice.
9. Alternating decisions.
10. Reconstruction / multiple optimal answers.

## Transition templates
```python
# Non-adjacent max sum
# take i => nums[i] + dp[i-2]
# skip i => dp[i-1]
dp[i] = max(dp[i-1], nums[i] + (dp[i-2] if i>=2 else 0))
```

```python
# At most K selections (1D values, selection count dimension)
# dp[i][k] = max(dp[i-1][k], dp[i-2][k-1] + nums[i])
```

```python
# Must pick at least one (all negative case)
best = max(nums)  # if you must take one
# or initialize dp with -inf
```

## Question bank
| # | Question | Difficulty |
|---|---|---|
| 1 | Maximum sum obtainable by selecting elements with no restrictions. | Easy |
| 2 | Maximum sum when you cannot select adjacent elements. | Easy |
| 3 | Minimum sum of selected elements while selecting at least one element. | Medium |
| 4 | Maximum sum by selecting exactly K elements. | Medium |
| 5 | Maximum sum by selecting at most K elements. | Medium |
| 6 | Maximum sum by selecting at least K elements. | Medium |
| 7 | Maximum sum when at least one element must be selected. | Medium |
| 8 | Maximum sum when first and last cannot both be selected. | Medium |
| 9 | Minimum number of elements required to achieve sum at least X. | Medium |
| 10 | Maximum reward when selecting element blocks next two elements. | Medium |
| 11 | Maximum reward when selecting element blocks next K elements. | Medium |
| 12 | Maximum sum when selected elements must be separated by at least K positions. | Hard |
| 13 | Maximum sum when exactly one negative element must be selected. | Hard |
| 14 | Maximum sum when no more than two consecutive elements can be selected. | Hard |
| 15 | Maximum sum when every selected element has additional selection penalty. | Hard |
| 16 | Maximum reward when selection depends on previous selected element. | Hard |
| 17 | Minimum cost of selecting elements while satisfying multiple restrictions. | Hard |
| 18 | Return selected positions that produce maximum valid sum. | Hard |

## Variations to distinguish
| Variation | Meaning |
|---|---|
| Take/Not take | optimize selection |
| Must take | cannot return empty |
| Exactly K | fixed count |
| At most K | upper bound |
| At least K | lower bound |
| Gap K | distance restriction |
| Mandatory/Forbidden | forced decisions |

## Edge cases
- all negative + must select one => pick max element
- empty allowed? return 0
- k > available valid picks
- adjacent/gap constraints with small n
- reconstruction tie-breaking

## Common mistakes
- initializing to 0 when negative answers possible
- confusing "at least one" with "may be empty"
- wrong index when gap is k
- not handling circular boundary

## Practice checklist
- [ ] Can write state for exact-k selection.
- [ ] Can handle all-negative mandatory selection.
- [ ] Can reconstruct chosen indices.
