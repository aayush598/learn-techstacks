# 1. Stock I and II

## A) Stock I (LC 121) - one transaction
Buy once, sell once later. Max profit.
```python
def maxProfit(prices):
    minp=10**18; ans=0
    for p in prices:
        minp=min(minp,p)
        ans=max(ans,p-minp)
    return ans
```
Edge cases: decreasing => 0, one day => 0.

## B) Stock II (LC 122) - unlimited transactions
Can buy/sell many times but hold at most one share.
```python
def maxProfit(prices):
    ans=0
    for i in range(1,len(prices)):
        if prices[i]>prices[i-1]: ans+=prices[i]-prices[i-1]
    return ans
```
DP form:
`hold=max(hold,cash-p)`, `cash=max(cash,hold+p)`

## C) Similar questions
- LC 121 Best Time to Buy and Sell Stock
- LC 122 Best Time to Buy and Sell Stock II
- LC 714 with fee (II + fee)
- LC 309 with cooldown
- Maximum difference in array
- Buy/sell with one transaction and fee
- Valley-peak approach

## D) Edge cases
- empty
- 1 element
- all same
- strictly decreasing
- strictly increasing
