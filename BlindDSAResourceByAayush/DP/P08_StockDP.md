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
def stock_1(prices):
    min_price = 10**18
    ans = 0
    for p in prices:
        min_price = min(min_price, p)
        ans = max(ans, p - min_price)
    return ans

print(stock_1([7,1,5,3,6,4]))  # 5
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
def stock_2(prices):
    hold = -10**18
    cash = 0
    for p in prices:
        hold = max(hold, cash - p)   # buy
        cash = max(cash, hold + p)   # sell
    return cash

print(stock_2([7,1,5,3,6,4]))  # 7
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
def stock_3(prices):
    buy1 = buy2 = float('inf')
    sell1 = sell2 = 0
    for p in prices:
        buy1 = min(buy1, p)
        sell1 = max(sell1, p - buy1)
        buy2 = min(buy2, p - sell1)
        sell2 = max(sell2, p - buy2)
    return sell2

print(stock_3([3,3,5,0,0,3,1,4]))  # 6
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
def stock_4(k, prices):
    n = len(prices)
    if k >= n // 2:
        return sum(max(0, prices[i] - prices[i-1]) for i in range(1, n))
    buy = [float('inf')] * (k + 1)
    sell = [0] * (k + 1)
    for p in prices:
        for t in range(1, k + 1):
            buy[t] = min(buy[t], p - sell[t - 1])
            sell[t] = max(sell[t], p - buy[t])
    return sell[k]

print(stock_4(2,[2,4,1]))  # 2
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
def stock_cooldown(prices):
    hold = -10**18
    sold = 0
    rest = 0
    for p in prices:
        prev_sold = sold
        sold = hold + p
        hold = max(hold, rest - p)
        rest = max(rest, prev_sold)
    return max(sold, rest)

print(stock_cooldown([1,2,3,0,2]))  # 3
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
def stock_fee(prices, fee):
    hold = -prices[0]
    cash = 0
    for p in prices[1:]:
        cash = max(cash, hold + p - fee)
        hold = max(hold, cash - p)
    return cash

print(stock_fee([1,3,2,8,4,9], 2))  # 8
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
def stock_at_most_k(k, prices):
    n=len(prices)
    if n==0: return 0
    if k>=n//2:
        return sum(max(0,prices[i]-prices[i-1]) for i in range(1,n))
    dp=[[0]*n for _ in range(k+1)]
    for t in range(1,k+1):
        best=-prices[0]
        for d in range(1,n):
            dp[t][d]=max(dp[t][d-1], prices[d]+best)
            best=max(best, dp[t-1][d]-prices[d])
    return dp[k][n-1]

print(stock_at_most_k(2,[3,2,6,5,0,3]))  # 7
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
def stock_mandatory_flat(prices):
    hold=-10**9
    cash=0
    for p in prices:
        new_cash=max(cash, hold+p)  # can sell => flat
        new_hold=max(hold, cash-p)  # can buy
        hold,cash=new_hold,new_cash
    return cash  # mandatory flat

print(stock_mandatory_flat([1,2,3,0,2]))  # 3
```
