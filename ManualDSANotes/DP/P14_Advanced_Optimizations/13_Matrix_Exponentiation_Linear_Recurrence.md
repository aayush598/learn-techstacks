# 13. Matrix Exponentiation / Linear Recurrence

## When
DP transition is linear and n is huge (10^18).
Example: `F(n)=F(n-1)+F(n-2)`.

## Method
Represent transition as matrix multiplication, compute power by binary exponentiation.

## Edge cases
- mod arithmetic.
- initial vector.
- large constant factors.

## Similar questions
- ways to climb stairs for huge n.
- count paths of length k in graph.
- linear recurrence optimization.
