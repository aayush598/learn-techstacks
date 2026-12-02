# 28. Matrix Chain Multiplication

**Difficulty:** Medium | **Pattern:** Interval DP | **One-line idea:** choose the last split point that multiplies two already-solved chains; cost adds p[i-1]*p[k]*p[j].

## 1. Problem (simple words)

You are given the dimensions of a chain of matrices. Matrix i has size `p[i-1] x p[i]`, for i from 1 to n. So an array `p` of length n+1 describes n matrices.

You must multiply all matrices in order. You may add parentheses in any valid way. Different parenthesizations need different numbers of scalar multiplications.

Find the minimum number of scalar multiplications.

- Input: array p of length n+1.
- Output: minimum multiplication count.
- Constraints: n up to about 100 to 500. Dimensions up to about 1000.

Matrix multiplication is not commutative, so the order of matrices stays the same. Only the parentheses change.

## 2. Sample Input / Output

Example 1:

```text
Input: p = [10, 30, 5, 60]
Output: 4500
Explanation: Matrices are 10x30, 30x5, 5x60.
( (A1 A2) A3 ) costs 10*30*5 + 10*5*60 = 1500 + 3000 = 4500.
```

Example 2:

```text
Input: p = [1, 2, 3, 4]
Output: 18
Explanation: Matrices are 1x2, 2x3, 3x4.
( (A1 A2) A3 ) costs 1*2*3 + 1*3*4 = 6 + 12 = 18.
The other order costs 32, so the minimum is 18.
```

Example 3:

```text
Input: p = [5, 10]
Output: 0
Explanation: There is only one matrix, so no multiplication is needed.
```

Example 4:

```text
Input: p = [2, 3, 4, 5, 6]
Output: 124
Explanation: One optimal grouping gives 2*3*4 + 2*4*5 + 2*5*6 = 24 + 40 + 60 = 124.
```

## 3. Brute Force Idea

Try every way to put parentheses. The number of ways is the Catalan number, which grows roughly like 4^n / n^(3/2). Checking each grouping by simulation gives exponential time. Recursion without memoization repeats the same subchains many times, so interval DP is the standard fix.

## 4. Optimal Approach (step by step)

Pattern: interval DP over a chain of matrices.

Let `dp[i][j]` = minimum multiplications to multiply matrices i through j (1-indexed).

Base case:

- `dp[i][i] = 0`. A single matrix needs no multiplication.

Transition, for a chain of length 2 or more:

Choose the last split point k between i and j. This splits the chain into `i..k` and `k+1..j`. Both parts are already multiplied optimally, giving a matrix of size `p[i-1] x p[k]` and a matrix of size `p[k] x p[j]`. Multiplying these two costs `p[i-1] * p[k] * p[j]`.

```text
dp[i][j] = min over k in [i, j-1] of
           dp[i][k] + dp[k+1][j] + p[i-1] * p[k] * p[j]
```

Fill by increasing chain length, because each cell uses shorter chains. The answer is `dp[1][n]`.

Why it works: every parenthesization has a final multiplication that joins a left chain and a right chain. Trying all possible split points covers every parenthesization exactly once.

Dry run on p = [1, 2, 3, 4]:

| Chain | Length | Options | Best |
|-------|--------|---------|------|
| 1..2 | 2 | k=1: 0+0+1*2*3 = 6 | 6 |
| 2..3 | 2 | k=2: 0+0+2*3*4 = 24 | 24 |
| 1..3 | 3 | k=1: 0+24+1*2*4=32; k=2: 6+0+1*3*4=18 | 18 |

Answer `dp[1][3] = 18`.

Pseudo-code:

```text
for i in 1..n: dp[i][i] = 0
for length in 2..n:
  for i in 1..n-length+1:
    j = i + length - 1
    dp[i][j] = infinity
    for k in i..j-1:
      cost = dp[i][k] + dp[k+1][j] + p[i-1]*p[k]*p[j]
      dp[i][j] = min(dp[i][j], cost)
return dp[1][n]
```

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

| Time | Space | Reason |
|------|-------|--------|
| O(n^3) | O(n^2) | O(n^2) chains and each tries O(n) split points. The DP table is n by n. |

## 7. Edge Cases & Common Mistakes

- Only one matrix: answer 0. The `n <= 1` check handles it.
- Two matrices: only one split, the cost is `p[0]*p[1]*p[2]`.
- Off-by-one in dimensions: matrix i uses `p[i-1]` and `p[i]`, so a chain `i..j` has outer size `p[i-1] x p[j]`.
- The split loops over `k` from i to j-1. Do not use `j` as a split, because `k+1` would be out of range.
- Fill by length. A row-by-row scan can read uncomputed values.
- Use a large value for initialization, then replace it with the first candidate.
- In C++, use `long long`; the product can overflow 32-bit integers.
- The answer is not the product of all dimensions; parentheses change the cost a lot.

## 8. Pattern Family / Variations

- **Print the optimal parenthesization** - store the best split k in a separate table and print by recursion.
- **Minimum cost to cut a stick** - cutting a stick has cost equal to its length - reverse to the last cut and use interval DP.
- **Burst Balloons** - the score uses products of three values - same interval shape with a different cost term.
- **Minimum Score Triangulation of Polygon** - choose a triangle and solve both sides - cost is the product of the three vertices.
- **Optimal Binary Search Tree** - interval DP with a sum of frequencies as the extra cost - different base and prefix sums.
- **Stone Game / Merge Stones** - merging piles has a cost - interval DP, sometimes with a step size for K piles.
- **Palindrome Partitioning II** - not a chain product, but also uses two DP layers - compare the split ideas.
- **Reverse the problem: print the multiplication order** - reconstruct from the stored split table instead of computing the minimum again.
- **Matrix chain with a cost limit** - decide if a parenthesization exists under a budget - DP over cost, or memoized search with pruning.

## 9. Quick Revision Notes

- `dp[i][j]` = min cost for matrices i..j.
- Split at k: left `i..k`, right `k+1..j`.
- Cost term: `p[i-1] * p[k] * p[j]`.
- Base: single matrix costs 0.
- Fill by increasing chain length.
- Answer at `dp[1][n]`.

## 10. Interview Tips

- Say that the final multiplication splits the chain into two parts. This is the core insight.
- Write the dimension mapping clearly: matrix i is `p[i-1] x p[i]`.
- Draw the small table for p = [1, 2, 3, 4].
- Time budget: about 12 minutes. Test one matrix, two matrices, and the sample.
