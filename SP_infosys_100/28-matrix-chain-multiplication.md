# 28. Matrix Chain Multiplication

**Difficulty:** Medium | **Pattern:** Interval DP (table for ranges) | **One-line idea:** Try every possible last split in a chain of matrices and pick the split with smallest multiplication cost.

## 1. Problem (simple words)

You have matrices in a fixed order. You must multiply them in that same order. Matrix multiplication is allowed in different grouping ways by putting brackets differently.

Different bracket grouping can change the total work. Multiplying a matrix of size `A x B` with `B x C` costs `A * B * C` simple multiplications.

**Real-life example:** Imagine packing items through several machines in fixed order. You can decide which pair of machine groups to combine first. The order of machines stays same, but grouping changes total effort.

**What we need to return:** The minimum number of simple multiplications needed.

**Input/constraints in plain words:**
- Array `p` has `n+1` numbers.
- Matrix `i` has size `p[i-1] x p[i]`.
- `n` can be up to about 100-500 in common versions.
- We can change brackets, but not matrix order.

## 2. Sample Input / Output

Example 1:

```text
Input: p = [10, 30, 5, 60]
Output: 4500
Explanation: Matrices are 10x30, 30x5, 5x60.
Best grouping: ((A1 A2) A3) = 10*30*5 + 10*5*60 = 4500.
```

Example 2:

```text
Input: p = [1, 2, 3, 4]
Output: 18
Explanation: Best grouping gives 18, other grouping gives 32.
```

Example 3:

```text
Input: p = [5, 10]
Output: 0
Explanation: Only one matrix, no multiplication needed.
```

## 3. Brute Force Idea

Try every possible way to put brackets. The number of ways grows very fast (Catalan number). For larger `n`, this becomes too slow. Many subchains are solved again and again.

## 4. Optimal Approach (step by step)

### The simple idea

Split the chain into two parts at some point `k`. Solve left part, solve right part, then multiply the two resulting matrices. Try all split points and choose the cheapest. DP means remembering best answers for ranges in a table.

### Real-life analogy

Imagine combining small teams into one big team in fixed order. You can first form two sub-teams, then merge them. You try all possible split points to find the least total effort.

### Step-by-step procedure

1. **Understand matrix sizes.** Matrix `i` is `p[i-1] x p[i]`.
2. **Define table.** `dp[i][j]` = minimum cost to multiply matrices `i` to `j`.
3. **Base case.** `dp[i][i] = 0` because one matrix needs no multiplication.
4. **Fill by chain length.** Solve length 2, then 3, etc.
5. **Try split point `k`.** For chain `i..j`, split into `i..k` and `k+1..j`. Cost is `dp[i][k] + dp[k+1][j] + p[i-1]*p[k]*p[j]`.
6. **Take minimum.** `dp[1][n]` is the answer.

### Small example: see data change

Example 2: `p = [1,2,3,4]`, matrices A1=1x2, A2=2x3, A3=3x4.

| Step | Chain | Split k | Cost calculation | Best | What happened |
|------|-------|---------|------------------|------|---------------|
| 1 | A1..A2 | 1 | 0 + 0 + 1*2*3 = 6 | 6 | Only one split |
| 2 | A2..A3 | 2 | 0 + 0 + 2*3*4 = 24 | 24 | Only one split |
| 3 | A1..A3 | 1 | 0 + 24 + 1*2*4 = 32 | 32 | Group as (A1)(A2A3) |
| 4 | A1..A3 | 2 | 6 + 0 + 1*3*4 = 18 | 18 | Better: ((A1A2)A3) |

### Pseudo-code

```text
n = number of matrices
for i in 1..n: dp[i][i] = 0

for length from 2 to n:
  for i from 1 to n-length+1:
    j = i + length - 1
    dp[i][j] = infinity
    for k from i to j-1:
      cost = dp[i][k] + dp[k+1][j] + p[i-1]*p[k]*p[j]
      dp[i][j] = min(dp[i][j], cost)

return dp[1][n]
```

### Why this is easy to remember

- **Last merge split:** every grouping has one final multiplication.
- **Cost of last merge:** `rows of left * common * cols of right`.
- **Try all splits.** Pick cheapest.
- **Small chains first.** Big chains depend on them.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

long long matrixChainOrder(const vector<int>& p) {
    int n = (int)p.size() - 1; // number of matrices
    if (n <= 1) return 0;

    const long long INF = (long long)4e18;
    vector<vector<long long>> dp(n + 1, vector<long long>(n + 1, 0));

    for (int len = 2; len <= n; ++len) {
        for (int i = 1; i + len - 1 <= n; ++i) {
            int j = i + len - 1;
            dp[i][j] = INF;
            for (int k = i; k < j; ++k) {
                long long cost = dp[i][k] + dp[k + 1][j] +
                                 1LL * p[i - 1] * p[k] * p[j];
                if (cost < dp[i][j]) dp[i][j] = cost;
            }
        }
    }

    return dp[1][n];
}

int main() {
    cout << matrixChainOrder({10, 30, 5, 60}) << "\n";
    cout << matrixChainOrder({1, 2, 3, 4}) << "\n";
    cout << matrixChainOrder({5, 10}) << "\n";
    cout << matrixChainOrder({2, 3, 4, 5, 6}) << "\n";
    return 0;
}
```

Output:

```text
4500
18
0
124
```

## 6. Complexity

| Time | Space | Why in plain words |
|------|-------|--------------------|
| O(n^3) | O(n^2) | We check about n^2 chains, and each chain tries n split points. |

## 7. Edge Cases & Common Mistakes

- **One matrix:** answer is 0.
- **Two matrices:** only one way, cost is `p[0]*p[1]*p[2]`.
- **Dimension mapping:** matrix `i` is `p[i-1] x p[i]`. This is a common confusion.
- **Split range:** `k` goes from `i` to `j-1`.
- **Integer overflow:** use 64-bit integer for cost.
- **Fill order:** by increasing chain length.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Burst Balloons** - similar interval split DP, different score formula.
- **Minimum Cost to Cut a Stick** - last cut gives interval DP.
- **Minimum Score Triangulation of Polygon** - choose split and pay triangle cost.
- **Optimal Binary Search Tree** - interval DP with frequency cost.
- **Stone Merge / Merge Stones** - merge intervals with cost.
- **Palindrome Partitioning II** - split string, different cost/check.
- **Boolean Parenthesization** - count ways to get true/false by grouping.
- **Printing brackets** - store split point to reconstruct answer.

## 9. Quick Revision Notes

- `dp[i][j]` = min cost for matrices `i..j`.
- Split at `k`: left `i..k`, right `k+1..j`.
- Merge cost: `p[i-1]*p[k]*p[j]`.
- Base: `dp[i][i]=0`.
- Answer: `dp[1][n]`.

## 10. Interview Tips

- Clearly explain dimension array `p`.
- State the "last multiplication" split idea.
- Draw the small 3-matrix example.
- Test one matrix and two matrices.
