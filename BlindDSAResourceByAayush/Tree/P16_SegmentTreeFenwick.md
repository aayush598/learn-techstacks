# P16 — Segment Tree and Fenwick Tree

---

## 1) Fenwick Tree (BIT)

### Question
Point update and prefix sum.

### Input
`arr=[1,2,3,4,5]`, sum(1,3), add index 2 by 2

### Output
`9`, then `11`

```python
class BIT:
    def __init__(self,n): self.n=n; self.bit=[0]*(n+1)
    def add(self,i,val):
        while i<=self.n: self.bit[i]+=val; i+=i&-i
    def sum(self,i):
        s=0
        while i>0: s+=self.bit[i]; i-=i&-i
        return s
    def range_sum(self,l,r): return self.sum(r)-self.sum(l-1)

arr=[1,2,3,4,5]
bit=BIT(len(arr))
for i,v in enumerate(arr,1): bit.add(i,v)
print(bit.range_sum(2,4))  # 9
bit.add(3,2)
print(bit.range_sum(2,4))  # 11
```

---

## 2) Segment Tree Range Sum

### Question
Range sum query and point update.

### Input
`[1,3,5,7,9,11]`

### Output
sum(1,3)=15

```python
class SegTree:
    def __init__(self,arr):
        self.n=len(arr); self.tree=[0]*(4*self.n); self.build(arr,1,0,self.n-1)
    def build(self,arr,node,l,r):
        if l==r: self.tree[node]=arr[l]; return
        m=(l+r)//2
        self.build(arr,2*node,l,m); self.build(arr,2*node+1,m+1,r)
        self.tree[node]=self.tree[2*node]+self.tree[2*node+1]
    def query(self,node,l,r,ql,qr):
        if qr<l or r<ql: return 0
        if ql<=l and r<=qr: return self.tree[node]
        m=(l+r)//2
        return self.query(2*node,l,m,ql,qr)+self.query(2*node+1,m+1,r,ql,qr)
    def update(self,node,l,r,idx,val):
        if l==r: self.tree[node]=val; return
        m=(l+r)//2
        if idx<=m: self.update(2*node,l,m,idx,val)
        else: self.update(2*node+1,m+1,r,idx,val)
        self.tree[node]=self.tree[2*node]+self.tree[2*node+1]

st=SegTree([1,3,5,7,9,11])
print(st.query(1,0,5,1,3))  # 15
```

---

## 3) Range Minimum Query (Segment Tree)

### Question
Minimum in range.

### Input
`[2,5,1,4,9,3]`

### Output
min(1,4)=1

```python
class MinSeg:
    def __init__(self,arr):
        self.n=len(arr); self.t=[10**18]*(4*self.n); self.build(arr,1,0,self.n-1)
    def build(self,a,node,l,r):
        if l==r: self.t[node]=a[l]; return
        m=(l+r)//2; self.build(a,2*node,l,m); self.build(a,2*node+1,m+1,r)
        self.t[node]=min(self.t[2*node],self.t[2*node+1])
    def query(self,node,l,r,ql,qr):
        if qr<l or r<ql: return 10**18
        if ql<=l and r<=qr: return self.t[node]
        m=(l+r)//2
        return min(self.query(2*node,l,m,ql,qr), self.query(2*node+1,m+1,r,ql,qr))

st=MinSeg([2,5,1,4,9,3])
print(st.query(1,0,5,1,4))  # 1
```
