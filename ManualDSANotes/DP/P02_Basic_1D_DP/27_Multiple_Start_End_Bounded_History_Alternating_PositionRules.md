# 27. Multiple Starts/Ends, Bounded History, Alternating, Position-Dependent Rules

## A) Multiple starting points and endpoints
State may start from any valid index and/or end anywhere.

### Concepts
- multiple starts/ends
- required intermediate checkpoints
- best start/end
- independent start costs/end rewards
- unreachable endpoints

### Template
```python
INF=10**18
dp=[INF]*n
for s in starts:
    dp[s]=start_cost(s)
for i in range(n):
    for j in prevs(i):
        if dp[j]<INF: dp[i]=min(dp[i], dp[j]+cost(j,i))
ans=min(dp[e]+end_reward(e) for e in ends)
```

### Questions
1. Min cost to reach end starting from any of first three positions. (Medium)
2. Max score starting anywhere, ending at last. (Medium)
3. Max score when both start and end unrestricted. (Medium)
4. Min cost when path must pass through specified position. (Medium)
5. Max reward when one of several starts must be chosen. (Medium)
6. Max reward when path must visit two required positions in order. (Hard)
7. Min cost among all valid start/end combinations. (Hard)
8. Max score when each start has different initial reward. (Hard)
9. Count optimal sequences when multiple starts allowed. (Hard)
10. Best path when several checkpoints must be visited in order. (Hard)

---

## B) DP with bounded history / limited memory
Current decision depends on last few decisions only.

### State examples
- `dp[i][last]`
- `dp[i][last1][last2]` (or encode)
- `dp[i][consec_count]`
- `dp[i][skip_streak]`

### Concepts
last 1/2/K decisions, limited consecutive selects/skips, forbidden recent patterns, alternating patterns, state compression.

### Questions
1. Max score when three consecutive positions cannot all be selected. (Medium)
2. Max score when no more than K consecutive positions can be skipped. (Hard)
3. Max reward when same action cannot occur in previous two positions. (Hard)
4. Count sequences with no three consecutive identical decisions. (Medium)
5. Min cost when current jump cannot equal previous two jumps. (Hard)
6. Max sum when at least one position must be skipped in every window of K. (Hard)
7. Count valid sequences avoiding given recent decision patterns. (Hard)
8. Max reward when bonus depends on last three decisions. (Hard)
9. Optimal sequence when previous K decisions determine allowed actions. (Hard)
10. Min changes to avoid prohibited decision sequence. (Hard)

---

## C) Alternating choices and signs
Selection/operation must alternate.

### State
`dp[i][0/1]` where 0=last type A, 1=last type B.

### Template
```python
# alternating pick/skip or +/-
up = down = 0
for x in arr:
    up, down = max(up, down + x), max(down, up - x)
```
(Use exact form per problem.)

### Questions
1. Maximum alternating sum of subsequence. (Medium)
2. Max sum of sequence alternating between even and odd elements. (Medium)
3. Max score when positive and negative selections must alternate. (Medium)
4. Min cost when two operation types must alternate. (Medium)
5. Count valid sequences with alternating decision categories. (Medium)
6. Max reward with exactly K alternations. (Hard)
7. Min changes to make sequence alternate between two categories. (Hard)
8. Max alternating sum when certain positions cannot be selected. (Hard)
9. Max score when alternation must begin with specified category. (Hard)
10. Max reward when alternating decisions also have transition penalties. (Hard)

---

## D) Position-dependent rules
Allowed choices/costs change by index.

### Concepts
index-dependent jumps/costs/rewards/penalties, periodic rules, thresholds, special indices, parity/mod/primes, phases.

### Template
```python
for i in range(n):
    for choice in allowed_choices(i):  # depends on i
        dp_next = dp_cur + reward(i, choice)
```

### Questions
1. Min cost when each position permits different jump lengths. (Medium)
2. Max score when odd and even positions have different rewards. (Medium)
3. Count ways when jump rules change after position K. (Medium)
4. Min cost when every third position has special transition rule. (Medium)
5. Max reward when prime-indexed positions provide bonus. (Hard)
6. Min cost when allowed operations change periodically. (Hard)
7. Max score when rules change after specific number of selections. (Hard)
8. Count valid sequences when each position has different permitted decisions. (Hard)
9. Optimal path when transition rules have multiple phases. (Hard)
10. Max reward when position-dependent rules and previous-choice restrictions combine. (Hard)

## Common mistakes
- forgetting start initialization for multiple starts
- history state too big (compress)
- alternating state off by one
- using global rule when rule depends on index

## Edge cases
- no valid start/end
- checkpoint unreachable
- K larger than n
- all positions same category
