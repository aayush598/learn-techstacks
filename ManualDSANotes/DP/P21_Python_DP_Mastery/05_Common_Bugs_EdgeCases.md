# 5. Common Bugs and Edge Cases

## Bugs
- wrong base case
- off-by-one index
- wrong loop order (0/1 vs unbounded)
- using `[[0]*m]*n`
- recursion depth
- not handling impossible states
- forgetting mod
- integer division issues
- comparing wrong states in LIS (strict/non-strict)
- no path answer

## Edge case checklist
- empty input
- size 1
- all same
- all negative
- zeros
- max constraints
- duplicates
- answer overflow

## Debug method
- print small dp table
- test smallest cases manually
- compare brute force for small n
