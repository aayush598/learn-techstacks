# 10. Advanced Interval DP

## Question bank

### A) Remove Boxes (LC 546)
`dp(l,r,k)` k same-color boxes attached to r.

### B) Strange Printer (LC 664)
`dp(i,j)=dp(i,j-1)+1` or merge with same char.

### C) Zuma Game (LC 488) (search+memo)

### D) Minimum Cost to Merge Stones (LC 1000)

### E) Count Different Palindromic Subsequences (LC 730)

### F) Encode String with Shortest Length (LC 471)

### G) Burst Balloons

### H) Minimum Window Subsequence (not interval DP)

## Edge cases
- 3D state memory
- repeated chars
- circular intervals: duplicate array `arr+arr`

## Pattern
If removing/merging one element affects equal elements elsewhere, include count state.
