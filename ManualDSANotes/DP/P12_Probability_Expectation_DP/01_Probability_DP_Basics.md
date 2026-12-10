# 1. Probability DP Basics

## State
`dp[state]` = probability of reaching/winning from state.

## Rules
- probabilities in [0,1]
- sum outgoing probabilities = 1
- base states must be clear (absorbing states)

## Edge cases
- floating precision.
- impossible states.
- cycles need equations/value iteration (rare in basic DP).
