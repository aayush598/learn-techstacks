# P15 — Balanced BST (Core Concepts)

---

## 1) AVL Rotation (concept + height)

### Question
Why rotations keep BST balanced?

### Input
insert sequence causing imbalance

### Output
balanced tree

```python
class Node:
    def __init__(self,val):
        self.val=val; self.left=None; self.right=None; self.h=1

def height(n): return n.h if n else 0

def update(n): n.h=1+max(height(n.left),height(n.right))

def rotate_right(y):
    x=y.left; t2=x.right
    x.right=y; y.left=t2
    update(y); update(x); return x

def rotate_left(x):
    y=x.right; t2=y.left
    y.left=x; x.right=t2
    update(x); update(y); return y

def get_balance(n): return height(n.left)-height(n.right) if n else 0

# demo rotation
root=Node(30); root.left=Node(20); root.left.left=Node(10)
update(root.left); update(root)
root=rotate_right(root)
print(root.val, root.left.val, root.right.val)  # 20 10 30
```

---

## 2) Red-Black / B-Tree key properties

### Question
What do balanced BSTs guarantee?

### Output
O(log n) search/insert/delete

- AVL: strict height balance (bf -1,0,1)
- Red-Black: looser, color rules
- B-Tree: multiway, disk-friendly
- Treap: BST key + heap priority

```python
print('Balanced trees keep height ~ log n')
```
