# 1. State Machine DP

## Idea
Model valid transitions as finite states.

## Questions
- Stock problems
- LC 552 Student Attendance Record II
- LC 801 Minimum Swaps To Make Sequences Increasing
- LC 926 Flip String to Monotone Increasing
- DFA validation/counting
- Paint fence

## Template
`dp[i][state] = ways/min cost to reach state at i`.

## Edge cases
- initial state
- forbidden transitions
- mod counts
