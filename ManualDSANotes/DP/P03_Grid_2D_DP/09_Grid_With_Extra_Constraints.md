# 9. Grid DP with Extra Constraints

## A) Obstacle elimination (LC 1293)
State `(r,c,k)` remaining removals. 0-1 BFS or DP.

## B) K turns / direction changes
State `(r,c,dir,turns)`.

## C) Exactly k moves
`dp[r][c][k]`.

## D) Minimum cost with toll and direction change penalty
state includes direction.

## E) Dungeon Game (LC 174)
reverse DP: `need[r][c]=max(1, min(need[r+1][c], need[r][c+1]) - dungeon[r][c])`.

## F) Paths with max k obstacles
DP count.

## G) Grid teleport / special cells
state includes teleport used.

## H) Probability in grid
Knight Probability in Chessboard (LC 688).

## Edge cases
- state too big
- use BFS when unweighted
- use Dijkstra when weighted
- reverse DP when "need at least" constraint
