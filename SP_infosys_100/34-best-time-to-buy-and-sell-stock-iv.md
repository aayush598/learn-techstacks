# 34. Best Time to Buy and Sell Stock IV

**Difficulty:** Hard | **Pattern:** Dynamic Programming (state machine) | **One-line idea:** Track the best cash after each buy and sell for up to k transactions.

## 1. Problem (simple words)

You get an array `prices`, where `prices[i]` is the stock price on day `i`.
You may complete at most `k` transactions. One transaction is: buy one share, then
sell it later. You must sell before you buy again (you can hold only one share at a
time). Find the maximum profit.

Input: integer `k` and array `prices`. Output: maximum profit.
Constraints: `n` up to 10^5, `k` up to 100 (sometimes up to n/2). Prices are positive.

## 2. Sample Input / Output

Example 1
```
Input: k = 2, prices = [2, 4, 1]
Output: 2
Explanation: Buy on day 0 at 2, sell on day 1 at 4, profit = 2.
```

Example 2
```
Input: k = 2, prices = [3, 2, 6, 5, 0, 3]
Output: 7
Explanation: Buy at 2 sell at 6 (profit 4), buy at 0 sell at 3 (profit 3), total 7.
```

Example 3
```
Input: k = 2, prices = [1, 2, 3, 4, 5]
Output: 4
Explanation: The whole rise from 1 to 5 gives 4 with one transaction.
```

## 3. Brute Force Idea

Try every way to pick up to `k` buy days and `k` sell days, keep the best.
This grows like `O(n^k)` or `O(n^2 * k)` with recursion. Too slow for large `n`.
We need to remember only the best cash after each transaction count.

## 4. Optimal Approach (step by step)

Pattern: **state machine DP**. For each transaction number `j` we keep two values:

| State | Meaning |
|-------|---------|
| `buy[j]` | max cash after buying for the j-th transaction (we hold a share) |
| `sell[j]` | max cash after selling the j-th transaction (we hold nothing) |

Transitions for each price `p`:
- `buy[j] = max(buy[j], sell[j-1] - p)` - either skip, or buy now using money from `j-1` sells.
- `sell[j] = max(sell[j], buy[j] + p)` - either skip, or sell now.

Why it works: every valid plan is a sequence buy, sell, buy, sell. The state keeps the
best cash for each number of completed transactions, so no plan is lost.

Special case: if `k >= n/2`, we can take every up move, so answer is the sum of all
positive day-to-day gains. This avoids a huge DP.

Dry run on sample 1, `k=2`, prices `[2,4,1]`:
- price 2: buy1=-2, sell1=0; buy2=-2, sell2=0
- price 4: sell1=2, sell2=2
- price 1: buy2=1, sell2 stays 2

Answer `sell[2] = 2`.

Pseudo-code:
```
buy[j] = max(buy[j], sell[j-1] - price)
sell[j] = max(sell[j], buy[j] + price)
```
Loop `j` from `k` down to 1 so each price is used once.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int maxProfit(int k, const vector<int>& prices) {
    int n = (int)prices.size();
    if (n == 0 || k == 0) return 0;

    if (k >= n / 2) {
        int profit = 0;
        for (int i = 1; i < n; ++i) {
            if (prices[i] > prices[i - 1]) profit += prices[i] - prices[i - 1];
        }
        return profit;
    }

    const int NEG = INT_MIN / 4;
    vector<int> buy(k + 1, NEG);
    vector<int> sell(k + 1, 0);

    for (int p : prices) {
        for (int j = k; j >= 1; --j) {
            buy[j] = max(buy[j], sell[j - 1] - p);
            sell[j] = max(sell[j], buy[j] + p);
        }
    }

    return sell[k];
}

int main() {
    cout << maxProfit(2, {2, 4, 1}) << "\n";
    cout << maxProfit(2, {3, 2, 6, 5, 0, 3}) << "\n";
    cout << maxProfit(2, {1, 2, 3, 4, 5}) << "\n";
    return 0;
}
```

Output:
```
2
7
4
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n * k) | O(k) | One pass over prices, loop over k transaction states. |

## 7. Edge Cases & Common Mistakes

- `k = 0`: no transaction allowed, answer 0.
- One day only: cannot buy and sell, answer 0.
- Prices always falling: answer 0, never force a trade.
- `k` larger than `n/2`: use the unlimited fast path, not a giant DP.
- Update `j` from high to low; otherwise one price is used twice.
- Use a very small sentinel for `buy`, not 0, so an invalid buy is not chosen.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Best Time to Buy and Sell Stock I** - only one transaction - keep the minimum price seen, update best profit.
- **Best Time to Buy and Sell Stock II** - unlimited transactions - add every positive daily gain.
- **Best Time to Buy and Sell Stock III** - at most 2 transactions - same DP with `k = 2`.
- **Best Time with Cooldown** - must rest one day after selling - use hold, sold, rest states.
- **Best Time with Transaction Fee** - pay a fee per sell - subtract the fee when selling.
- **Print the k best transactions** - need the actual days - store the chosen day for each state and backtrack.
- **Reverse problem: minimum loss** - find the smallest loss on one trade - keep max price seen and minimize `buy - later`.
- **Short selling allowed** - can sell first then buy - add absolute daily changes.
- **Exactly k transactions** - must use all k - initialize invalid states to `-inf` and require `sell[k]`.
- **Best Time with at most k and unlimited when k is large** - the exact fast path used above.

## 9. Quick Revision Notes

- Two arrays: `buy[j]` (holding) and `sell[j]` (free).
- `buy[j] = max(buy[j], sell[j-1] - p)` and `sell[j] = max(sell[j], buy[j] + p)`.
- Loop `j` downward to avoid using the same day twice.
- If `k >= n/2`, sum all positive gains.
- Answer is `sell[k]`; initialize `buy` with a very small value.

## 10. Interview Tips

- First say the brute force in one sentence, then jump to the two-state DP.
- Mention the `k >= n/2` optimization; interviewers like that you avoid `O(n*k)` when not needed.
- Explain the downward loop clearly to show you understand the state update order.
- Time budget: 5 minutes to explain, 10 minutes to code, 3 minutes for edge cases.
