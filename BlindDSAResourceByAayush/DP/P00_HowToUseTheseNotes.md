# P00 — How To Use These DP Notes

## Goal
Use these notes to solve DP problems by pattern, not by memorizing solutions.

## For every problem, follow this fixed method

### Step 1: Identify DP signal
DP is likely when:
- same subproblem repeats
- answer asks for minimum/maximum/count/possible
- choices are made step by step
- future depends on current state

### Step 2: Define state
Write one clear line:
- `dp[i] = ...`
- `dp[i][j] = ...`
- `dp[i][w] = ...`

### Step 3: Write transition
Ask: "How can I reach this state?"
Example: `dp[i] = dp[i-1] + dp[i-2]`

### Step 4: Set base cases
Smallest valid inputs.

### Step 5: Decide order
Compute states only after their dependencies are ready.

### Step 6: Return answer
Sometimes `dp[n]`, sometimes `max(dp)`, sometimes `dp[n][target]`.

## Example (how to think)

### Question
Count ways to climb `n=4` stairs when you can take 1 or 2 steps.

### Input
`n = 4`

### Output
`5`

### Procedure
State: `dp[i] = ways to reach step i`

| i | comes from i-1 | comes from i-2 | dp[i] |
|---|---:|---:|---:|
| 0 | - | - | 1 |
| 1 | dp[0]=1 | - | 1 |
| 2 | dp[1]=1 | dp[0]=1 | 2 |
| 3 | dp[2]=2 | dp[1]=1 | 3 |
| 4 | dp[3]=3 | dp[2]=2 | 5 |

```python
def climb_stairs(n: int) -> int:
    # dp[i] = ways to reach step i
    dp = [0] * (n + 1)
    dp[0] = 1
    if n >= 1:
        dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]

print(climb_stairs(4))  # 5
```

## Common mistake checklist
- wrong base case
- wrong state meaning
- wrong loop order (especially knapsack)
- using greedy when choices affect future
- forgetting impossible states (`inf` / `-inf` / `False`)
