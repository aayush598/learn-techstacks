# 16. Jump Game Variations

## 1. Jump Game I (can reach end?) LC 55
Greedy farthest.
```python
def canJump(nums):
    far=0
    for i,x in enumerate(nums):
        if i>far: return False
        far=max(far,i+x)
    return True
```
Edge cases: [0], [2,0,0], [0,1].

## 2. Jump Game II (min jumps) LC 45
```python
def jump(nums):
    ans=end=far=0
    for i in range(len(nums)-1):
        far=max(far,i+nums[i])
        if i==end:
            ans+=1; end=far
    return ans
```

## 3. Jump Game III (BFS/DFS) LC 1306
Can jump to i+arr[i], i-arr[i].

## 4. Jump Game IV (BFS with same values) LC 1345
Graph + value map.

## 5. Jump Game V (LC 1340)
Can jump to indices j where all between are lower.

## 6. Jump Game VI (LC 1696)
DP + deque, max score.

## 7. Jump Game VII (LC 1871)
Can move i+minJump..i+maxJump if s[j]=='0'.
Use prefix sums/BFS window.

## 8. Similar questions
- Frog jump
- Min steps to reach end
- Reach a number
- BFS shortest path in unweighted state graph

## 9. Pattern
- reachability -> greedy/BFS
- min jumps -> greedy BFS levels / DP
- max score with window -> DP+deque
- jump length depends on previous -> state (i,k)
