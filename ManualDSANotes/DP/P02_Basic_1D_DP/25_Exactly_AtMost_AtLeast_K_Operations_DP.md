# 25. DP with Exactly K / At Most K / At Least K Operations

## Core concept
Normal 1D state tracks position `i`; restricted version also tracks how many times action used.
State: `dp[i][k]` or `dp[i][used]`.

## Types
- Exactly K selections/jumps/ops
- At most K
- At least K
- Exactly K special ops
- At most K skips

## State meanings
- `dp[i][k]` = best answer using prefix `0..i` with exactly k picks
- `dp[i][k]` = min cost to reach i in exactly k jumps
- use `-INF/+INF` for impossible

## Transitions
```python
# select exactly K non-adjacent-like elements (example shape)
# dp[i][k] = max(dp[i-1][k], dp[i-2][k-1] + a[i])
```

```python
# exactly K jumps to reach end
# dp[i][k] = min(dp[j][k-1] + cost(j,i))
```

At most K: answer `max(dp[n][0..K])`.
At least K: answer `max(dp[n][K..n])` or compute `total - bad`.

## Edge cases
- k == 0
- k > n or k > possible
- all negative with exact k
- impossible exact count
- 0-based/1-based k dimension

## Question bank
| # | Question | Difficulty |
|---|---|---|
| 1 | Maximum sum by selecting exactly K elements. | Medium |
| 2 | Maximum sum by selecting at most K elements. | Medium |
| 3 | Minimum cost by making exactly K jumps. | Medium |
| 4 | Count ways to reach N using exactly K jumps. | Medium |
| 5 | Maximum reward when at most K long jumps allowed. | Medium |
| 6 | Minimum cost when exactly two special operations must be performed. | Hard |
| 7 | Maximum score when exactly K positions must be skipped. | Hard |
| 8 | Minimum operations when no more than K expensive operations can be used. | Hard |
| 9 | Maximum reward when at least K selections must be made. | Hard |
| 10 | Count valid sequences using exactly K special decisions. | Hard |
| 11 | Minimum cost when exactly K operations of one type and L of another required. | Hard |
| 12 | Maximum score when total special operations limited and consecutive use prohibited. | Hard |

## Common mistakes
- confusing exactly vs at most
- not initializing impossible states
- wrong loop order (k before/after i depending on reuse)
- missing `k==0` base

## Identify
“exactly k”, “at most k”, “at least k”, “limited special jumps”.
