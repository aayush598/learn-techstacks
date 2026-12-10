# 3. Stock With Cooldown (LC 309)

## 1. States
- hold: have stock
- sold: sold today (cooldown tomorrow)
- rest: no stock, can buy

```python
def maxProfit(prices):
    hold=-10**18; sold=0; rest=0
    for p in prices:
        prev_sold=sold
        sold=hold+p
        hold=max(hold, rest-p)
        rest=max(rest, prev_sold)
    return max(sold,rest)
```

## 2. Edge cases
- [1]
- [1,2,3,0,2]
- cannot buy day after sell

## 3. Similar questions
- LC 309
- LC 122 (no cooldown)
- cooldown of k days (generalize)
- with fee and cooldown
