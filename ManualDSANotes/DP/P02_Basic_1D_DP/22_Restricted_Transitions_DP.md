# 22. DP with Restricted Transitions

## Core concept
Many predecessors are possible, but only some transitions are allowed.

`dp[i] = opt_{j in P(i)} (dp[j] + cost(j,i))`
`P(i)` = permitted predecessors.

Main challenge: identify valid transitions.

## Concepts
1. Fixed/variable predecessor restrictions.
2. Max/min distance restrictions.
3. Range-based predecessors.
4. Forbidden/mandatory predecessor positions.
5. Parity/value/index/modular restrictions.
6. Position-dependent transition rules.
7. Multiple transition categories.
8. Asymmetric transitions.
9. Conditional transition costs.
10. Eligibility based on previous decision / accumulated score.
11. Unreachable states.

## Template
```python
INF = 10**18
dp = [INF] * n
dp[0] = 0
for i in range(1, n):
    for j in range(i):
        if allowed(j, i):  # restriction check
            dp[i] = min(dp[i], dp[j] + cost(j, i))
# if dp[target] == INF: unreachable
```

## Edge cases
- no valid predecessor => unreachable
- min distance > max distance
- parity/mod conditions make target impossible
- cost negative? then shortest-path/DAG assumptions matter

## Question bank
| # | Question | Difficulty |
|---|---|---|
| 1 | Min cost when position i can be reached only from i-1 or i-2. | Easy |
| 2 | Max score when jumps cannot exceed K positions. | Medium |
| 3 | Min cost when only even-length jumps are permitted. | Medium |
| 4 | Max score when predecessor-current distance must be prime. | Medium |
| 5 | Min cost when predecessor must have smaller value than current. | Medium |
| 6 | Max reward when transitions allowed only between same parity positions. | Medium |
| 7 | Min cost when jump distance must be within interval [L,R]. | Medium |
| 8 | Max score when transitions between certain pairs are forbidden. | Medium |
| 9 | Max reward when transition allowed only if previous accumulated score satisfies condition. | Hard |
| 10 | Min cost when each position has different valid predecessor set. | Hard |
| 11 | Count valid sequences under multiple transition restrictions. | Hard |
| 12 | Optimal sequence when eligibility depends on last selected position. | Hard |
| 13 | Max reward when each transition must satisfy two mathematical conditions. | Hard |
| 14 | Min cost when transitions alternate between two rule sets. | Hard |
| 15 | Optimal path when allowed transitions change by current position. | Hard |

## Common mistakes
- forgetting to mark unreachable as INF/-INF
- using 0 for unreachable in min problems
- not checking all constraints before transition
- off-by-one in range `[i-R, i-L]`

## How to identify
“can move only if…”, “jump length must…”, “same parity/value rule”, “forbidden pairs”.
