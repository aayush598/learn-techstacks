# P08 — Stock Buy and Sell DP

## Pattern
State machine DP.
Common states: `hold` (have stock), `cash` (no stock), sometimes `cooldown`, transaction count `k`.

---

## 1) Stock I (one transaction)

### Question
Buy once and sell once. Max profit.

### Input
`prices=[7,1,5,3,6,4]`

### Output
`5` (buy at 1, sell at 6)

### Procedure
Track minimum price so far.

| day | price | min so far | profit |
|---:|---:|---:|---:|
|0|7|7|0|
|1|1|1|0|
|2|5|1|4|
|3|3|1|2|
|4|6|1|5|
|5|4|1|3|

```python
def stock_buy_sell_one(prices):
    min_price_so_far = float('inf')
    best_profit = 0

    for price in prices:
        min_price_so_far = min(min_price_so_far, price)
        profit_if_sell_today = price - min_price_so_far
        best_profit = max(best_profit, profit_if_sell_today)

    return best_profit


# Example
print(stock_buy_sell_one([7, 1, 5, 3, 6, 4]))  # 5
```

---

## 2) Stock II (unlimited transactions)

### Question
Buy/sell many times (hold at most 1 share). Max profit.

### Input
`prices=[7,1,5,3,6,4]`

### Output
`7` (1->5 profit 4, 3->6 profit 3)

### Procedure
DP states:
- `hold` = max profit while holding stock
- `cash` = max profit while not holding

| day | price | hold | cash |
|---:|---:|---:|---:|
|init|-|-inf|0|
|0|7|max(-inf,-7)=-7|max(0,-7+7)=0|
|1|1|max(-7,-1)=-1|max(0,-1+1)=0|
|2|5|max(-1,-5)=-1|max(0,-1+5)=4|
|3|3|max(-1,1)=1|max(4,1+3)=4|
|4|6|max(1,-2)=1|max(4,1+6)=7|
|5|4|max(1,3)=3|max(7,3+4)=7|

```python
def stock_unlimited(prices):
    hold = -10**18  # max profit when holding a stock
    cash = 0        # max profit when not holding

    for price in prices:
        buy_today = cash - price
        hold = max(hold, buy_today)

        sell_today = hold + price
        cash = max(cash, sell_today)

    return cash


# Example
print(stock_unlimited([7, 1, 5, 3, 6, 4]))  # 7
```

---

## 3) Stock III (at most 2 transactions)

### Question
At most 2 buy-sell transactions.

### Input
`prices=[3,3,5,0,0,3,1,4]`

### Output
`6` (buy 0 sell 3, buy 1 sell 4)

### Procedure
`buy1/sell1` for first transaction, `buy2/sell2` for second.

| price | buy1 | sell1 | buy2 | sell2 |
|---:|---:|---:|---:|---:|
|3|-3|0|-3|0|
|3|-3|0|-3|0|
|5|-3|2|-3|2|
|0|0|2|2|2|
|0|0|2|2|2|
|3|0|3|2|5|
|1|0|3|2|5|
|4|0|4|2|6|

```python
def stock_at_most_two(prices):
    buy1_cost = float('inf')
    profit_after_sell1 = 0
    buy2_cost = float('inf')
    profit_after_sell2 = 0

    for price in prices:
        buy1_cost = min(buy1_cost, price)
        profit_after_sell1 = max(profit_after_sell1, price - buy1_cost)

        # second buy uses profit from first sell
        buy2_cost = min(buy2_cost, price - profit_after_sell1)
        profit_after_sell2 = max(profit_after_sell2, price - buy2_cost)

    return profit_after_sell2


# Example
print(stock_at_most_two([3, 3, 5, 0, 0, 3, 1, 4]))  # 6
```

---

## 4) Stock IV (at most K transactions)

### Question
At most `k` transactions.

### Input
`k=2, prices=[2,4,1]`

### Output
`2`

### Procedure
DP arrays by transaction number.

```python
def stock_at_most_k_transactions(k, prices):
    n = len(prices)

    # if many transactions allowed, take every positive rise
    if k >= n // 2:
        profit = 0
        for i in range(1, n):
            if prices[i] > prices[i - 1]:
                profit += prices[i] - prices[i - 1]
        return profit

    buy_cost = [float('inf')] * (k + 1)
    sell_profit = [0] * (k + 1)

    for price in prices:
        for t in range(1, k + 1):
            buy_cost[t] = min(buy_cost[t], price - sell_profit[t - 1])
            sell_profit[t] = max(sell_profit[t], price - buy_cost[t])

    return sell_profit[k]


# Example
print(stock_at_most_k_transactions(2, [2, 4, 1]))  # 2
```

---

## 5) Stock with Cooldown

### Question
After selling, you must cooldown 1 day.

### Input
`prices=[1,2,3,0,2]`

### Output
`3` (buy1 sell2 cooldown buy0 sell2)

### Procedure
States: `hold`, `sold`, `rest`.

| day | price | hold | sold | rest |
|---:|---:|---:|---:|---:|
|0|1|-1|0|0|
|1|2|-1|1|0|
|2|3|-1|2|1|
|3|0|1|2|2|
|4|2|1|3|2|

```python
def stock_with_cooldown(prices):
    hold = -10**18  # holding stock
    sold = 0        # just sold today
    rest = 0        # doing nothing / cooldown

    for price in prices:
        previous_sold = sold

        sold = hold + price                 # sell today
        hold = max(hold, rest - price)      # buy today (only after rest)
        rest = max(rest, previous_sold)     # cooldown/rest

    return max(sold, rest)


# Example
print(stock_with_cooldown([1, 2, 3, 0, 2]))  # 3
```

---

## 6) Stock with Transaction Fee

### Question
Unlimited transactions but pay fee on each sell.

### Input
`prices=[1,3,2,8,4,9], fee=2`

### Output
`8`

### Procedure
| price | hold | cash |
|---:|---:|---:|
|1|-1|0|
|3|-1|0|
|2|-1|0|
|8|-1|5|
|4|1|5|
|9|1|8|

```python
def stock_with_fee(prices, fee):
    hold = -prices[0]  # bought first stock
    cash = 0           # no stock

    for price in prices[1:]:
        sell_today = hold + price - fee
        cash = max(cash, sell_today)

        buy_today = cash - price
        hold = max(hold, buy_today)

    return cash


# Example
print(stock_with_fee([1, 3, 2, 8, 4, 9], 2))  # 8
```

---

## 7) Exactly K Transactions (DP table form)

### Question
Max profit with exactly/at most k transactions.

### Input
`k=2, prices=[3,2,6,5,0,3]`

### Output
`7`

### Procedure
`dp[t][d]=max profit using at most t transactions till day d`.

| t\day |0(3)|1(2)|2(6)|3(5)|4(0)|5(3)|
|---:|---:|---:|---:|---:|---:|---:|
|0|0|0|0|0|0|0|
|1|0|0|4|4|4|4|
|2|0|0|4|4|4|7|

```python
def stock_at_most_k_table(k, prices):
    n = len(prices)
    if n == 0:
        return 0

    # quick case: unlimited transactions
    if k >= n // 2:
        profit = 0
        for i in range(1, n):
            if prices[i] > prices[i - 1]:
                profit += prices[i] - prices[i - 1]
        return profit

    # dp[t][day] = max profit using at most t transactions up to day
    dp = [[0] * n for _ in range(k + 1)]

    for t in range(1, k + 1):
        best_buy_state = -prices[0]  # max(dp[t-1][day] - prices[day])
        for day in range(1, n):
            do_nothing = dp[t][day - 1]
            sell_today = prices[day] + best_buy_state
            dp[t][day] = max(do_nothing, sell_today)

            best_buy_state = max(best_buy_state, dp[t - 1][day] - prices[day])

    return dp[k][n - 1]


# Example
print(stock_at_most_k_table(2, [3, 2, 6, 5, 0, 3]))  # 7
```

---

## 8) Stock with Minimum Holding Period / Mandatory Sell

### Question
Must hold at least 1 day after buy (sell not on same day) - standard; mandatory sell at end: return max profit but must be not holding at end.

### Input
`prices=[1,2,3,0,2]`

### Output
`3`

### Procedure
State machine enforces not-holding end by returning max(cash, sold).

```python
def stock_must_end_flat(prices):
    hold = -10**9  # holding stock
    cash = 0       # not holding stock

    for price in prices:
        sell_today = hold + price
        buy_today = cash - price

        new_cash = max(cash, sell_today)
        new_hold = max(hold, buy_today)

        hold, cash = new_hold, new_cash

    return cash  # must not hold stock at end


# Example
print(stock_must_end_flat([1, 2, 3, 0, 2]))  # 3
```
