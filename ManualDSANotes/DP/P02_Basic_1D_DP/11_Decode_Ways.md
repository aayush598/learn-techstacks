# 11. Decode Ways (Pattern: 1-step / 2-step parse DP)

## 1. Problem
String of digits. `1->A ... 26->Z`. Count ways to decode.

## 2. State
`dp[i] = number of ways to decode first i characters` (prefix length i).

## 3. Transition
For `s[i-1]` (1-based in dp):
- single digit valid (`1-9`): `dp[i] += dp[i-1]`
- two digits valid (`10-26`): `dp[i] += dp[i-2]`

## 4. Code
```python
def numDecodings(s):
    if not s or s[0]=='0':
        return 0
    n=len(s)
    dp=[0]*(n+1)
    dp[0]=1
    dp[1]=1
    for i in range(2,n+1):
        one = int(s[i-1:i])
        two = int(s[i-2:i])
        if 1 <= one <= 9:
            dp[i] += dp[i-1]
        if 10 <= two <= 26:
            dp[i] += dp[i-2]
    return dp[n]
```

Space O(1):
```python
def numDecodings(s):
    if not s or s[0]=='0': return 0
    a,b=1,1
    for i in range(2,len(s)+1):
        c=0
        one=int(s[i-1:i]); two=int(s[i-2:i])
        if 1<=one<=9: c+=b
        if 10<=two<=26: c+=a
        a,b=b,c
    return b
```

## 5. Edge cases
- `"0"` -> 0
- `"06"` -> 0
- `"10"` -> 1
- `"101"` -> 1
- `"100"` -> 0
- `"226"` -> 3 ("2 2 6","22 6","2 26")
- `"27"` -> 1 (27 invalid)
- `"11106"` -> 2
- leading zeros invalid
- very long string

## 6. Similar questions / variations

### A) Decode Ways II (LC 639)
`*` can be 1-9.
Need count combinations:
- `*` alone: 9
- `1*`: 9 (11-19)
- `2*`: 6 (21-26)
- `**`: 15 for two-digit (11-19,21-26) = 15
Use mod 10^9+7.

### B) Return all possible decodings
Backtracking.
```python
def decode_all(s,i=0,path='',res=None):
    if res is None: res=[]
    if i==len(s): res.append(path); return res
    if s[i]=='0': return res
    decode_all(s,i+1,path+chr(64+int(s[i])),res)
    if i+1<len(s) and 10<=int(s[i:i+2])<=26:
        decode_all(s,i+2,path+chr(64+int(s[i:i+2])),res)
    return res
```

### C) Count ways with different mapping
e.g. 0->A or custom encoding.

### D) Decode with 3-digit codes also
if codes up to 999 exist, add dp[i-3].

### E) Minimum/maximum number of decodings by changing one digit
variation.

### F) Word break similarity
Segment string into valid tokens.

### G) Number of ways to form string from pieces
partition DP.

### H) Valid encoding with no leading zero in multi-digit
same as 10-26 rule.

### I) Fibonacci-like but with validity mask
`dp[i]=a*dp[i-1] + b*dp[i-2]` where a,b in {0,1}.

## 7. Practice
- LC 91 Decode Ways
- LC 639 Decode Ways II
- GFG Total Decoding Messages
- GFG Decode the string/count ways
