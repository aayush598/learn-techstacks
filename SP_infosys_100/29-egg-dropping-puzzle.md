# 29. Egg Dropping Puzzle

**Difficulty:** Hard | **Pattern:** DP with minimax | **One-line idea:** for each floor x, drop an egg; the worst case is max(egg breaks below, egg survives above), and we choose the x that minimizes this worst case.

## 1. Problem (simple words)

You have `eggs` identical eggs and a building with `floors` floors. There is some highest floor from which an egg can be dropped without breaking. Floors above it break eggs; floors at or below it do not.

You need to find the minimum number of drops needed in the worst case to determine that critical floor.

- Input: number of eggs and number of floors.
- Output: minimum number of drops in the worst case.
- Constraints: eggs up to about 100, floors up to about 10^4 in easy versions; the O(eggs * floors^2) DP is fine for floors up to a few hundred.

If an egg does not break, you can use it again. If it breaks, you lose it.

## 2. Sample Input / Output

Example 1:

```text
Input: eggs = 1, floors = 2
Output: 2
Explanation: With one egg you must test floor 1, then floor 2. So 2 drops.
```

Example 2:

```text
Input: eggs = 2, floors = 6
Output: 3
Explanation: Drop from floor 3. If it breaks, use the second egg on floors 1-2.
If it survives, test floors 5-6. Three drops are enough in the worst case.
```

Example 3:

```text
Input: eggs = 2, floors = 10
Output: 4
Explanation: The classic answer for 2 eggs and 10 floors is 4 drops.
```

Example 4:

```text
Input: eggs = 3, floors = 14
Output: 4
Explanation: With 3 eggs, 4 drops can cover up to 14 floors.
```

## 3. Brute Force Idea

Try dropping from every floor recursively. For a drop at floor x, the worst case is 1 plus the worse of two subproblems: the egg breaks (eggs-1, x-1 floors) or the egg survives (eggs, floors-x floors). Without memoization the same states repeat and the time becomes exponential. With a DP table it is polynomial, but a naive table is O(eggs * floors^2).

## 4. Optimal Approach (step by step)

Pattern: DP with a minimax choice.

Let `dp[e][f]` = minimum drops needed in the worst case with e eggs and f floors.

Base cases:

- `dp[e][0] = 0`: zero floors need zero drops.
- `dp[0][f]` is not used; with zero eggs we cannot test. The code starts e from 1.
- `dp[1][f] = f`: with one egg, you must test from the bottom one floor at a time.
- `dp[e][1] = 1` for e >= 1: one floor needs one drop.

Transition:

For each floor x from 1 to f, drop an egg at x.

- If it breaks, the critical floor is below x: `dp[e-1][x-1]`.
- If it survives, the critical floor is at or above x: `dp[e][f-x]`.
- The worst case for this choice is `1 + max(breaks, survives)`.
- Choose x that gives the minimum over all choices.

```text
dp[e][f] = 1 + min over x in [1, f] of
           max(dp[e-1][x-1], dp[e][f-x])
```

Why it works: every strategy's first drop is at some floor x. Whatever happens, the remaining problem is one of the two subproblems, and an adversary picks the worse one. Taking the minimum over x gives the best guaranteed number of drops.

Dry run for eggs = 2, floors = 6:

| Drop floor x | Breaks: dp[1][x-1] | Survives: dp[2][6-x] | Worst |
|--------------|-------------------|----------------------|-------|
| 1 | 0 | dp[2][5] = 3 | 3 |
| 2 | 1 | dp[2][4] = 3 | 3 |
| 3 | 2 | dp[2][3] = 2 | 2 |
| 4 | 3 | dp[2][2] = 2 | 3 |
| 5 | 4 | dp[2][1] = 1 | 4 |
| 6 | 5 | 0 | 5 |

Minimum worst is 2, so `dp[2][6] = 1 + 2 = 3`.

Pseudo-code:

```text
for f in 1..floors: dp[1][f] = f
for e in 2..eggs:
  for f in 1..floors:
    dp[e][f] = infinity
    for x in 1..f:
      worst = 1 + max(dp[e-1][x-1], dp[e][f-x])
      dp[e][f] = min(dp[e][f], worst)
return dp[eggs][floors]
```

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

| Time | Space | Reason |
|------|-------|--------|
| O(eggs * floors^2) | O(eggs * floors) | For each egg and floor, every drop floor x is tried. Space is the full table. |

Two optimizations exist:

- With binary search on x, the time becomes O(eggs * floors * log floors) because the worst-case function is monotonic in x.
- With the reverse DP "given e eggs and d drops, how many floors can we cover", the time becomes O(eggs * drops), where drops is the answer.

## 7. Edge Cases & Common Mistakes

- Zero floors: answer 0. Handle it before indexing.
- Zero eggs: undefined for positive floors; return 0 or handle as invalid input.
- One egg: answer equals the number of floors.
- More eggs than floors: the answer is at most ceil(log2(floors + 1)), but the DP still works; it just wastes extra eggs.
- The max is inside, the min is outside: `min over x of max(break, survive)`. Swapping them is a common bug.
- Add the `+1` for the current drop exactly once.
- The two subproblems are not symmetric: breaking uses one fewer egg and fewer floors; surviving uses the same eggs and the remaining floors.
- Use `INT_MAX` for initialization, then replace it.

## 8. Pattern Family / Variations

- **Egg dropping with a cost per drop** - each drop has a different cost - the DP adds the drop cost instead of 1 and minimizes total cost.
- **Find the critical floor, not just the count** - reconstruct the drop floors from the DP choices.
- **Reverse the problem: given d drops and e eggs, find the maximum floors testable** - `floors(e, d) = floors(e-1, d-1) + floors(e, d-1) + 1`, which is much faster.
- **Two eggs only** - answer is the smallest d with d*(d+1)/2 >= floors - use the formula or binary search.
- **Unlimited eggs** - answer is ceil(log2(floors + 1)) - binary search style.
- **Guessing a number with higher/lower feedback and a cost per guess** - same minimax DP as egg dropping.
- **Broken calculator style minimax** - choose an action, adversary picks the worst outcome - general minimax DP.
- **Balls and bins with a limited number of tests** - related to group testing; use information-theoretic bounds plus DP.
- **Egg dropping with probabilities** - minimize expected drops instead of worst case - replace max with an expectation weighted by break probability.

## 9. Quick Revision Notes

- `dp[e][f]` = min worst-case drops with e eggs and f floors.
- Try every first drop x.
- Worst case for x: `1 + max(dp[e-1][x-1], dp[e][f-x])`.
- Take the minimum over x.
- Base: one egg gives f drops; zero floors gives 0.
- Reverse DP: `floors(e, d) = floors(e-1, d-1) + floors(e, d-1) + 1`.

## 10. Interview Tips

- Explain the minimax idea: we choose x, the worst case chooses break or survive.
- State the two subproblems clearly. Interviewers check that breaking reduces eggs but surviving does not.
- Mention the binary search or reverse DP optimization after the O(eggs * floors^2) version.
- Time budget: about 15 minutes. Test one egg and zero floors.
