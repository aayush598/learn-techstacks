# 3. Derangements / Inclusion-Exclusion

## Derangement
No element appears in original position.
`D(n)=(n-1)*(D(n-1)+D(n-2))`, D(0)=1,D(1)=0.

Questions:
- hat check problem
- count permutations with no fixed points
- LC 634 Find the Derangement of An Array

## Inclusion-exclusion + DP
Count objects satisfying none/some constraints.
Example: count numbers with certain digits, arrange with forbidden positions.

## Edge cases
- n=0
- mod inverse
- overflow

## Question bank
- LC 634
- GFG Derangement
- Count permutations with restrictions
- Poor pigs / combinatorial counting
- Eulerian numbers (advanced)
