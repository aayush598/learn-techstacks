# 14. SOS DP / Fast Transforms

## SOS DP
Sum over subsets:
`F[mask] = sum(A[sub] for sub subset of mask)` in O(n*2^n).

## Subset convolution
`C[mask]=sum_{sub subset mask} A[sub]*B[mask^sub]`.

## FWHT
XOR/AND/OR convolution for certain DP/counting.

## Edge cases
- dimension n small (<=20-23).
- mod inverse in transforms.
