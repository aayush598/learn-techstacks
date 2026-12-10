# 2. Stock III/IV (K transactions)

## A) Stock III (LC 123) at most 2
```python
def maxProfit(prices):
    b1=s1=b2=s2=10**9
    # or use 4 vars
    buy1=float('inf'); sell1=0; buy2=float('inf'); sell2=0
    for p in prices:
        buy1=min(buy1,p)
        sell1=max(sell1,p-buy1)
        buy2=min(buy2,p-sell1)
        sell2=max(sell2,p-buy2)
    return sell2
```

## B) Stock IV (LC 188) at most K
```python
def maxProfit(k, prices):
    n=len(prices)
    if k>=n//2:
        return sum(max(0,prices[i]-prices[i-1]) for i in range(1,n))
    buy=[10**9]*(k+1)
    sell=[0]*(k+1)
    for p in prices:
        for t in range(1,k+1):
            buy[t]=min(buy[t], p-sell[t-1])
            sell[t]=max(sell[t], p-buy[t])
    return sell[k]
```

## C) Edge cases
- k==0 => 0
- k very large
- empty prices
- decreasing

## D) Similar questions
- LC 121/122/123/188
- Max profit with at most 2 transactions
- Exactly k transactions (init -inf)
- Unlimited
