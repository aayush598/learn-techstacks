# P08 — String Greedy

---

## 1) Remove K Digits

### Question
Remove k digits to make smallest number.

### Input
`num="1432219", k=3`

### Output
`"1219"`

```python
def remove_kdigits(num,k):
    st=[]
    for ch in num:
        while k and st and st[-1]>ch:
            st.pop(); k-=1
        st.append(ch)
    if k: st=st[:-k]
    return ''.join(st).lstrip('0') or '0'

print(remove_kdigits("1432219",3))  # 1219
```

---

## 2) Remove Duplicate Letters

### Question
Smallest lexicographic result with all unique chars.

### Input
`"bcabc"`

### Output
`"abc"`

```python
def remove_duplicate_letters(s):
    last={c:i for i,c in enumerate(s)}
    st=[]; seen=set()
    for i,c in enumerate(s):
        if c in seen: continue
        while st and c<st[-1] and i<last[st[-1]]:
            seen.remove(st.pop())
        st.append(c); seen.add(c)
    return ''.join(st)

print(remove_duplicate_letters("bcabc"))  # abc
```

---

## 3) Valid Parenthesis String

### Question
String has '(', ')', '*' (* can be empty or ( or )). Is valid?

### Input
`"(*))"`

### Output
`True`

```python
def check_valid_string(s):
    lo=hi=0
    for ch in s:
        if ch=='(': lo+=1; hi+=1
        elif ch==')': lo-=1; hi-=1
        else: lo-=1; hi+=1
        if hi<0: return False
        lo=max(lo,0)
    return lo==0

print(check_valid_string("(*))"))  # True
```

---

## 4) Minimum Deletions for Unique Frequencies

### Question
Min deletions so no two chars have same frequency.

### Input
`"aaabbbcc"`

### Output
`2`

```python
from collections import Counter

def min_deletions(s):
    used=set(); ans=0
    for f in Counter(s).values():
        while f>0 and f in used:
            f-=1; ans+=1
        if f>0: used.add(f)
    return ans

print(min_deletions("aaabbbcc"))  # 2
```

---

## 5) Largest Number

### Question
Arrange numbers to form largest number.

### Input
`[10,2]`

### Output
`"210"`

```python
from functools import cmp_to_key

def largest_number(nums):
    arr=list(map(str,nums))
    arr.sort(key=cmp_to_key(lambda a,b: -1 if a+b>b+a else (1 if a+b<b+a else 0)))
    out=''.join(arr)
    return '0' if out[0]=='0' else out

print(largest_number([10,2]))  # 210
```

---

## 6) Minimum Add to Make Parentheses Valid

### Question
Min parentheses to add.

### Input
`"())"`

### Output
`1`

```python
def min_add_to_make_valid(s):
    bal=ans=0
    for ch in s:
        bal += 1 if ch=='(' else -1
        if bal==-1:
            ans+=1; bal=0
    return ans+bal

print(min_add_to_make_valid("())"))  # 1
```
