# 34. Best Time to Buy and Sell Stock IV

**Difficulty:** Hard | **Pattern:** Dynamic Programming (state machine) | **One-line idea:** Track the best money after each buy and each sell, for up to `k` transactions.

## 1. Problem (simple words)

You are given stock prices for each day and a number `k`. You can do at most `k` transactions. One transaction means: buy once, then sell later. You can hold only one stock at a time, so you must sell before buying again. Find the maximum profit.

**Real-life example:** Imagine buying and selling a collectible over many days. You can do only a few trades (`k` times). You want to pick buy/sell days to earn the most.

**What we need to return:** The maximum profit possible.

**Input/constraints in plain words:**
- `k` = maximum number of buy-sell transactions.
- `prices[i]` = price on day `i`.
- Buy before sell in one transaction.
- No overlapping transactions (sell first, then buy again).
- If `k` is very large, we should use a shortcut.

## 2. Sample Input / Output

Example 1
```
Input: k = 2, prices = [2, 4, 1]
Output: 2
Explanation: Buy at 2, sell at 4, profit = 2.
```

Example 2
```
Input: k = 2, prices = [3, 2, 6, 5, 0, 3]
Output: 7
Explanation: Buy at 2 sell at 6 (4), buy at 0 sell at 3 (3), total 7.
```

Example 3
```
Input: k = 2, prices = [1, 2, 3, 4, 5]
Output: 4
Explanation: Buy at 1 and sell at 5 in one transaction gives 4.
```

## 3. Brute Force Idea

Try every possible set of buy and sell days with at most `k` transactions. Check that each buy comes before sell and transactions do not overlap. This creates too many choices and is very slow.

## 4. Optimal Approach (step by step)

### The simple idea

For each transaction number `j` (1st, 2nd, ... kth), keep two numbers:
- `buy[j]`: best money after buying in transaction `j` (you are holding stock).
- `sell[j]`: best money after selling in transaction `j` (you are free).

When we see a new price, we update these states. This is a "state machine" in DP (Dynamic Programming, a way to remember the best answer for situations we have already seen). Think of it as two wallets for each transaction.

### Real-life analogy

Imagine you have k trade coupons. For each coupon, you track: "best balance if I just bought" and "best balance if I just sold". Each day the price changes, and you decide whether to act or wait.

### Step-by-step procedure

1. **Handle empty/small cases.** If there are no prices or `k == 0`, return `0`.
2. **Shortcut when `k` is very large.** If `k >= n/2`, you can trade as many times as useful. Add every positive price increase.
   - Why: with enough trades, you can capture every upward move.
3. **Create arrays.** `buy[0..k] = very small number`, `sell[0..k] = 0`.
   - Why very small for buy? So an impossible buy is not chosen by mistake.
4. **For each price `p`, update transactions from `k` down to `1`.**
   - `buy[j] = max(buy[j], sell[j-1] - p)` (keep old buy, or buy now using money after j-1 sells).
   - `sell[j] = max(sell[j], buy[j] + p)` (keep old sell, or sell now).
5. **Go downward for j.** This makes sure one day's price is not used twice in the same pass.
6. **Return `sell[k]`.** Best profit after up to k completed sells.

### Small example: see data change

Example 1: `k=2`, `prices=[2,4,1]`.

| Step | Price | buy1, sell1 | buy2, sell2 | What happened |
|------|-------|-------------|-------------|---------------|
| Start | - | -INF, 0 | -INF, 0 | No trades yet. |
| 1 | 2 | -2, 0 | -2, 0 | Can buy at 2. Selling gives no profit. |
| 2 | 4 | -2, 2 | 0, 2 | Sell transaction 1 at 4 gives profit 2. buy2 becomes 2-2=0. |
| 3 | 1 | -1, 2 | 1, 2 | Buying at 1 is cheaper, but selling at 1 is worse; sell2 stays 2. |

Answer is `sell2 = 2`.

### Pseudo-code

```text
if k == 0 or prices empty: return 0
if k >= n/2:
    return sum of all positive day-to-day increases

buy[1..k] = -very_large
sell[1..k] = 0

for price in prices:
    for j from k down to 1:
        buy[j] = max(buy[j], sell[j-1] - price)
        sell[j] = max(sell[j], buy[j] + price)

return sell[k]
```

### Why this is easy to remember

- **Two states per transaction:** bought (holding) and sold (free).
- **Buy uses previous sell:** `sell[j-1] - price`.
- **Sell uses current buy:** `buy[j] + price`.
- **Loop j downward** to avoid using same day twice.
- **Big k shortcut:** if you can trade often, take every up move.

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

| Time | Space | Reason in plain words |
|------|-------|------------------------|
| O(n * k) | O(k) | For each price, we update `k` transactions. We keep only buy/sell arrays. |

## 7. Edge Cases & Common Mistakes

- `k == 0` or empty prices: answer `0`.
- Prices always going down: answer `0`.
- `k >= n/2`: use the sum-of-positive-gains shortcut.
- Do not loop `j` upward; it can reuse the same day.
- `buy` should start very negative, not `0`.
- One day only means no complete transaction.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Best Time to Buy and Sell Stock I** - only 1 transaction - track minimum price so far.
- **Best Time to Buy and Sell Stock II** - unlimited transactions - sum every positive gain.
- **Best Time to Buy and Sell Stock III** - at most 2 transactions - same DP with `k=2`.
- **Best Time with Cooldown** - wait one day after sell - add a rest state.
- **Best Time with Transaction Fee** - pay fee on sell - subtract fee in sell formula.
- **Print the transactions** - store choices and backtrack.
- **Minimum loss on one trade** - reverse goal, keep max seen.
- **Short selling allowed** - different rules; can use absolute moves if allowed.
- **Exactly k transactions** - initialize invalid states to very negative.
- **Large k optimization** - same shortcut used here.

## 9. Quick Revision Notes

- `buy[j] = max(buy[j], sell[j-1] - price)`.
- `sell[j] = max(sell[j], buy[j] + price)`.
- Update `j` from `k` down to `1`.
- If `k >= n/2`, sum positive differences.
- Answer is `sell[k]`.

## 10. Interview Tips

- Start with the two states: holding and not holding.
- Explain the big-`k` shortcut; it shows good judgment.
- Clearly explain why the inner loop goes downward.
- Test falling prices, one day, and `k=0`.
