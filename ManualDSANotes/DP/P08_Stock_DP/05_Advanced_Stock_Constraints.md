# 5. Advanced Stock Constraints

## Question bank
- LC 121 one transaction
- LC 122 unlimited
- LC 123 at most 2
- LC 188 at most k
- LC 309 cooldown
- LC 714 fee
- Exact k transactions
- At least k transactions
- Multiple stocks (portfolio DP)
- With tax/cooldown/fee combo
- Short selling allowed? (different)
- Buy/sell with holding limit

## Pattern
State machine DP:
`dp[day][hold][k][cooldown]` then compress.

## Edge cases
- k > n/2
- negative profit => 0
- cooldown > 1
- mandatory sell at end
