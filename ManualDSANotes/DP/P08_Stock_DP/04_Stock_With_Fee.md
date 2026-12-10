# 4. Stock With Transaction Fee (LC 714)

## 1. Code
```python
def maxProfit(prices, fee):
    cash=0; hold=-prices[0]
    for p in prices[1:]:
        cash=max(cash, hold+p-fee)
        hold=max(hold, cash-p)
    return cash
```

## 2. Edge cases
- fee 0 => stock II
- fee huge => 0
- fee on buy side: `hold=max(hold,cash-p-fee)`

## 3. Similar questions
- LC 714
- LC 122
- with cooldown+fee
- variable fee per day
