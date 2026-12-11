# 24. DP with Mandatory and Forbidden Choices

## Core concept
Some positions must be selected/skipped, some cannot be selected/skipped.

This changes transitions.

## Concepts
1. Mandatory selection / skip.
2. Forbidden selection.
3. Optional selection.
4. Multiple/consecutive mandatory positions.
5. Mandatory with adjacency restrictions.
6. Forbidden with adjacency restrictions.
7. Mandatory start/end.
8. At least/exactly one mandatory choice.
9. Multiple constraint satisfaction.
10. Impossible configurations.
11. Min/max optimization under restrictions.

## Modeling
```python
# forced[i] in { "must_take", "must_skip", "free" }
for i in range(n):
    for action in actions(i):
        if forced[i] == "must_take" and action != "take": continue
        if forced[i] == "must_skip" and action != "skip": continue
        # transition
```

For mandatory with adjacency, invalid states get `-INF` (max) or `+INF` (min).

## Edge cases
- mandatory adjacent elements but adjacency forbidden => impossible
- forced position out of range
- all forbidden => answer 0 / impossible depending on problem
- circular + mandatory/forbidden boundary

## Question bank
| # | Question | Difficulty |
|---|---|---|
| 1 | Maximum sum when certain positions must be selected. | Medium |
| 2 | Maximum sum when certain positions cannot be selected. | Easy |
| 3 | Maximum sum when first position must be selected. | Medium |
| 4 | Maximum sum when last position cannot be selected. | Medium |
| 5 | Maximum sum when at least one element from specified set must be selected. | Medium |
| 6 | Minimum cost when exactly one of mandatory positions must be selected. | Hard |
| 7 | Maximum sum when two consecutive positions mandatory but cannot both be selected. | Hard |
| 8 | Maximum score when some positions forbidden and others compulsory. | Hard |
| 9 | Minimum number of selected positions while satisfying mandatory conditions. | Hard |
| 10 | Determine whether valid selection exists under multiple constraints. | Hard |
| 11 | Maximum reward when every interval of K positions must contain at least one selection. | Hard |
| 12 | Optimal selection when mandatory/forbidden conditions change by position. | Hard |

## Common mistakes
- not returning "impossible" when constraints conflict
- applying forced rule after transition instead of during
- in max DP, using 0 for invalid state instead of -INF

## Identify
“must pick”, “cannot pick”, “required/blocked indices”, “at least one from set”.
