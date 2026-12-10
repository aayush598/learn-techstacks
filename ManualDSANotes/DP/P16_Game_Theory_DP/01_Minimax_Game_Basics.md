# 1. Minimax / Game DP Basics

## Idea
If both play optimally:
- current player maximizes own result
- opponent also maximizes own result (which minimizes current in zero-sum view)

## State
`dp[state] = win/lose or max score difference from state`.

## Questions
- Can I Win (LC 464)
- Nim Game (LC 292)
- Divisor Game (LC 1025)
- Predict the Winner (LC 486)
- Stone Game
- Cat and Mouse (graph game)

## Edge cases
- draw
- cycles (need memo + visited/gray states)
- normal vs misere play
- both optimal
