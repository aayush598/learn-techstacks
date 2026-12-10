# 2. Stirling / Catalan / Bell (Combinatorial DP)

## A) Catalan numbers
`C0=1, Cn = sum(Ci*Cn-1-i)`.
Questions:
- valid parentheses count (LC 22 generation, count is Catalan)
- unique BSTs (LC 96)
- full binary trees (LC 894)
- triangulations / polygon partitions
- non-crossing chords

DP:
```python
def numTrees(n):
    dp=[0]*(n+1); dp[0]=dp[1]=1
    for nodes in range(2,n+1):
        for root in range(1,nodes+1):
            dp[nodes]+=dp[root-1]*dp[nodes-root]
    return dp[n]
```

## B) Stirling numbers of 2nd kind S(n,k)
ways to partition n distinct items into k non-empty groups.
`S(n,k)=k*S(n-1,k)+S(n-1,k-1)`.

## C) Bell numbers
total partitions of n distinct items.
`B(n+1)=sum(C(n,j)*B(j))`.

## D) nCr DP (Pascal triangle)
`C(n,r)=C(n-1,r-1)+C(n-1,r)`.

## Edge cases
- n=0
- mod
- big integers
- k>n

## Question bank
- LC 96 Unique BSTs
- LC 22 Generate Parentheses
- LC 894 All Possible Full Binary Trees
- LC 241 Different Ways to Add Parentheses
- GFG Count ways to partition set
- GFG nCr
- GFG Bell Numbers
- GFG Catalan Number
