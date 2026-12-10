# 7. Cherry Pickup (Pattern: two simultaneous traversals)

## 1. Problem
N x N grid. Pick cherries going (0,0)->(N-1,N-1) (right/down), then return (left/up). 1 cherry once.

## 2. Why not two separate paths greedily
First path affects second.

## 3. State
Two people moving from start to end at same time.
`t = r1+c1 = r2+c2` (step count)
State: `dp[t][r1][r2]`, derive `c1=t-r1,c2=t-r2`.

## 4. Transition
4 moves: (down,down),(down,right),(right,down),(right,right)
If same cell count once.

## 5. Edge cases
- blocked path => 0
- start/end blocked
- one cell
- negative results for blocked states

## 6. Similar questions
- LC 741 Cherry Pickup
- LC 1463 Cherry Pickup II
- Collect max points by two robots
- Grid game with two players
