# 23. DP with Penalties, Bonuses and Rewards

## Core concept
Each decision/transition gives reward, cost, penalty, or bonus.
`dp[i] = opt_j(dp[j] + value(j,i))`

Value can include:
- base reward
- transition cost
- penalty for repeat/skip/switch
- bonus for streak/threshold

## Concepts
1. Fixed/variable rewards and penalties.
2. Negative rewards.
3. Transition bonuses/penalties.
4. Position-dependent rewards.
5. Consecutive-selection penalties.
6. Switching penalties.
7. Delay/skip bonuses.
8. Repetition bonuses.
9. Cumulative/threshold-based effects.
10. Max reward with min cost / min penalty with min reward.
11. Reconstruction.

## Template
```python
# reward - penalty model
for i in range(n):
    for j in valid_prev(i):
        cand = dp[j] + gain(i) - penalty(j, i)
        dp[i] = max(dp[i], cand)
```

## Edge cases
- rewards can be negative (don't initialize to 0 blindly)
- penalty bigger than reward => better skip
- overflow in other languages
- threshold bonus off-by-one

## Question bank
| # | Question | Difficulty |
|---|---|---|
| 1 | Maximum total score when each position has reward. | Easy |
| 2 | Maximum score when skipping a position gives bonus. | Medium |
| 3 | Maximum reward when consecutive selections incur penalty. | Medium |
| 4 | Maximum score when switching between two decision types incurs cost. | Medium |
| 5 | Minimum cost when each jump has different penalty. | Medium |
| 6 | Maximum reward when every third selected element gives bonus. | Hard |
| 7 | Maximum score when reward depends on distance between selected positions. | Hard |
| 8 | Maximum reward when skipping consecutive positions increases next reward. | Hard |
| 9 | Minimum total penalty while satisfying minimum accumulated reward. | Hard |
| 10 | Maximum reward when penalties depend on previous two decisions. | Hard |
| 11 | Optimal sequence when every action has base reward and state-dependent bonus. | Hard |
| 12 | Maximum achievable score when rewards can be negative and penalties positive. | Hard |

## Common mistakes
- adding bonus/penalty at wrong time (on select vs on transition)
- not modeling "skip streak" state
- assuming reward always positive

## Identify
“bonus”, “penalty”, “switching cost”, “fee”, “discount after k moves”.
