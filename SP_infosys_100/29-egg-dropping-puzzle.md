# 29. Egg Dropping Puzzle

**Difficulty:** Hard | **Pattern:** DP with minimax (best choice in worst case) | **One-line idea:** Try dropping an egg from every floor, prepare for the worst outcome, and pick the floor that gives the smallest worst-case drops.

## 1. Problem (simple words)

You have some eggs and a building with some floors. There is a critical floor: from this floor and below, egg does not break; above it, egg breaks.

You want to find this critical floor in the minimum number of drops, but you must think about the **worst case** (bad luck).

**Real-life example:** Imagine testing how strong a phone screen is by dropping it from different heights. If it breaks, you lose that test phone. You want a smart plan that works even with bad luck.

**What we need to return:** The minimum number of drops needed in the worst case.

**Input/constraints in plain words:**
- `eggs` = number of eggs.
- `floors` = number of floors.
- If egg breaks, it is gone.
- If egg does not break, you can reuse it.
- We need a guaranteed answer, not average luck.

## 2. Sample Input / Output

Example 1:

```text
Input: eggs = 1, floors = 2
Output: 2
Explanation: With one egg, test floor 1 then floor 2.
```

Example 2:

```text
Input: eggs = 2, floors = 6
Output: 3
Explanation: A smart plan can guarantee answer in 3 drops.
```

Example 3:

```text
Input: eggs = 2, floors = 10
Output: 4
Explanation: Classic result is 4 drops.
```

Example 4:

```text
Input: eggs = 3, floors = 14
Output: 4
Explanation: More eggs help reduce drops.
```

## 3. Brute Force Idea

Try every possible dropping strategy. For each drop, egg can break or survive, creating many branches. This grows very fast and repeats same states. We need to remember results for `(eggs, floors)` states.

## 4. Optimal Approach (step by step)

### The simple idea

Let `dp[e][f]` be the minimum drops needed with `e` eggs and `f` floors in worst case. If we drop from floor `x`:

- Egg breaks: check below, `dp[e-1][x-1]`.
- Egg survives: check above, `dp[e][f-x]`.
- Worst case is `max` of these two. We choose `x` with minimum worst case. DP means remembering small answers in a table.

### Real-life analogy

You choose a test height. Bad luck may break the phone or not. A safe plan prepares for the worse outcome. So you pick the height where the worse outcome is still as small as possible.

### Step-by-step procedure

1. **Make table.** `dp[e][f]` for eggs and floors.
2. **Base cases.** `dp[e][0]=0`, `dp[1][f]=f`, `dp[e][1]=1` for `e>=1`.
3. **For each state `(e,f)`, try every floor `x`.**
4. **Calculate worst case for `x`.** `worst = 1 + max(dp[e-1][x-1], dp[e][f-x])`.
5. **Take minimum over all `x`.** That is `dp[e][f]`.
6. **Answer is `dp[eggs][floors]`.**

### Small example: see data change

Example 2: `eggs=2, floors=6`.

| Drop floor x | If breaks: dp[1][x-1] | If survives: dp[2][6-x] | Worst case | What happened |
|--------------|------------------------|--------------------------|------------|---------------|
| 1 | 0 | 3 | 1 + max(0,3)=4 | Too risky above |
| 2 | 1 | 3 | 1 + max(1,3)=4 | Still bad above |
| 3 | 2 | 2 | 1 + max(2,2)=3 | Balanced, best |
| 4 | 3 | 2 | 1 + max(3,2)=4 | Bad below |
| 6 | 5 | 0 | 1 + max(5,0)=6 | Very bad below |

So answer is 3.

### Pseudo-code

```text
for f in 0..floors: dp[1][f] = f
for e in 2..eggs:
  for f in 1..floors:
    dp[e][f] = infinity
    for x in 1..f:
      worst = 1 + max(dp[e-1][x-1], dp[e][f-x])
      dp[e][f] = min(dp[e][f], worst)

return dp[eggs][floors]
```

### Why this is easy to remember

- **Break or survive:** only two outcomes.
- **Worst case uses max.** Bad luck decides.
- **Best plan uses min.** We choose the best floor.
- **One egg means linear.** Must test from bottom up.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int eggDrop(int eggs, int floors) {
    if (eggs <= 0 || floors <= 0) return 0;

    vector<vector<int>> dp(eggs + 1, vector<int>(floors + 1, 0));

    for (int f = 1; f <= floors; ++f) dp[1][f] = f;

    for (int e = 2; e <= eggs; ++e) {
        for (int f = 1; f <= floors; ++f) {
            dp[e][f] = INT_MAX;
            for (int x = 1; x <= f; ++x) {
                int worst = 1 + max(dp[e - 1][x - 1], dp[e][f - x]);
                dp[e][f] = min(dp[e][f], worst);
            }
        }
    }

    return dp[eggs][floors];
}

int main() {
    cout << eggDrop(1, 2) << "\n";
    cout << eggDrop(2, 6) << "\n";
    cout << eggDrop(2, 10) << "\n";
    cout << eggDrop(3, 14) << "\n";
    cout << eggDrop(2, 0) << "\n";
    return 0;
}
```

Output:

```text
2
3
4
4
0
```

## 6. Complexity

| Time | Space | Why in plain words |
|------|-------|--------------------|
| O(eggs * floors^2) | O(eggs * floors) | For every egg-floor state, we try dropping from every floor. |

There are faster methods, but this table version is clear for learning.

## 7. Edge Cases & Common Mistakes

- **Zero floors:** answer 0.
- **One floor:** answer 1 (if you have at least one egg).
- **One egg:** must go floor by floor, answer is `floors`.
- **Max/min confusion:** inside is `max` (worst case), outside is `min` (best choice).
- **Forget +1:** current drop counts as one move.
- **Survive case uses same eggs:** `dp[e][f-x]`, not `e-1`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Egg Drop with 2 eggs** - has a math shortcut, but DP also works.
- **Super Egg Drop (optimized)** - reverse DP by drops count for faster result.
- **Guess Number Higher or Lower II** - minimax DP: minimize worst cost.
- **Burst Balloons / MCM** - also try split points, but different cost rule.
- **Stone Game minimax problems** - choose move assuming opponent/bad case.
- **Minimum path with worst-case risk** - similar min-of-max thinking.
- **Binary search optimization for egg drop** - optimize the `x` choice.
- **Resource-limited testing** - limited tests/items, find guaranteed plan.

## 9. Quick Revision Notes

- `dp[e][f]` = min worst-case drops.
- Try every floor `x`.
- Break: `dp[e-1][x-1]`. Survive: `dp[e][f-x]`.
- `dp[e][f] = min(1 + max(break, survive))`.
- One egg => `f` drops.

## 10. Interview Tips

- Clearly say "worst case", so `max` is needed.
- Explain why survive keeps same egg count.
- Mention faster reverse DP as follow-up.
- Test 1 egg and 0 floors.
