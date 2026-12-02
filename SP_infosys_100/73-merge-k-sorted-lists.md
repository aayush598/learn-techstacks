# 73. Merge K Sorted Lists

## 1. Problem (simple words)

You have `k` linked lists. A linked list is like a chain of nodes, where each node points to the next one. Each list is already sorted from smallest to largest.

Your job is to merge all these lists into one single sorted linked list.

**Real-life example:** Imagine `k` queues at counters, each already sorted by token number. You want to combine them into one sorted line by always picking the person with the smallest token among the front people.

**What we need to return:** The head (first node) of the merged sorted linked list.

**Input/constraints in plain words:**
- `lists` is an array of `k` linked list heads.
- Some lists can be empty.
- Total number of nodes across all lists can be large (up to `100,000`).
- Values can be negative.

## 2. Sample Input / Output

Example 1
```
Input: [[1,4,5],[1,3,4],[2,6]]
Output: [1,1,2,3,4,4,5,6]
```

Example 2
```
Input: [[],[]]
Output: []
```

Example 3
```
Input: [[-2,-1,-1],[],[-3]]
Output: [-3,-2,-1,-1]
```

## 3. Brute Force Idea

One simple way: take all values from all lists, put them in one array, sort the array, and build a new linked list. This works in $O(N \log N)$.
Another simple way: merge list 1 with list 2, then merge result with list 3, and so on. This can become slow: $O(Nk)$.
We can do better by always picking the smallest current front node efficiently.

## 4. Optimal Approach (step by step)

### The simple idea
Look only at the front node of each list. Among these front nodes, pick the smallest one and attach it to the answer. Then move forward in the list that node came from. A min-heap (a special structure that always gives the smallest item quickly) makes this fast.

### Real-life analogy
You have `k` sorted stacks of exam papers, each stack sorted by score. You always look at the top paper of every stack, pick the smallest score, put it in the final pile, and expose the next paper from that stack.

### Step-by-step procedure
1. **Create a min-heap.** A min-heap is a container where the smallest value comes out first.
2. **Push the first node of each non-empty list into the heap.** Now the heap has the current candidates.
3. **Create a dummy start node.** This is a fake first node to make attaching easy. `tail` points to the last node in our answer.
4. **Repeat while heap is not empty:**
   - Take out the node with the smallest value.
   - Attach it to `tail.next`, then move `tail` forward.
   - If that node has a next node in its original list, push that next node into the heap.
5. **Finish the list.** Set `tail.next = null` and return `dummy.next`.

### Small example: see data change

Example: `lists = [[1,4,5],[1,3,4],[2,6]]`

| Step | Heap picks (smallest) | Attached to answer | Pushed into heap next | Answer so far |
|---:|---:|---:|---:|---|
| Start | - | - | 1(L1), 1(L2), 2(L3) | [] |
| 1 | 1 (L1) | 1 | 4 (L1) | [1] |
| 2 | 1 (L2) | 1 | 3 (L2) | [1,1] |
| 3 | 2 (L3) | 2 | 6 (L3) | [1,1,2] |
| 4 | 3 (L2) | 3 | 4 (L2) | [1,1,2,3] |
| 5 | 4 (L1) | 4 | 5 (L1) | [1,1,2,3,4] |
| 6 | 4 (L2) | 4 | none | [1,1,2,3,4,4] |
| 7 | 5 (L1) | 5 | none | [1,1,2,3,4,4,5] |
| 8 | 6 (L3) | 6 | none | [1,1,2,3,4,4,5,6] |

### Pseudo-code

```text
create empty min-heap
for each list head:
    if head is not null: push (head.val, head)

dummy = new node(0)
tail = dummy

while heap is not empty:
    node = heap.pop smallest
    tail.next = node
    tail = node
    if node.next is not null:
        push (node.next.val, node.next)

tail.next = null
return dummy.next
```

### Why this is easy to remember
- **Only front nodes matter.** Each list is already sorted, so the smallest unseen value is at the front.
- **Heap = smallest-first machine.** It always gives the next smallest quickly.
- **Pop, attach, push next.** This is the whole loop.
- **Dummy node keeps code clean.** No special case for first node.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x) : val(x), next(nullptr) {}
};

ListNode* buildList(const vector<int>& values) {
    ListNode dummy(0);
    ListNode* tail = &dummy;
    for (int v : values) {
        tail->next = new ListNode(v);
        tail = tail->next;
    }
    return dummy.next;
}

vector<int> toList(ListNode* head) {
    vector<int> out;
    while (head) {
        out.push_back(head->val);
        head = head->next;
    }
    return out;
}

struct NodeCmp {
    bool operator()(const pair<int, ListNode*>& a, const pair<int, ListNode*>& b) const {
        return a.first > b.first; // min-heap by value
    }
};

class Solution {
public:
    ListNode* mergeKLists(vector<ListNode*>& lists) {
        // min-heap of (val, node)
        priority_queue<pair<int, ListNode*>, vector<pair<int, ListNode*>>, greater<pair<int, ListNode*>>> pq;
        for (ListNode* node : lists) {
            if (node) pq.push({node->val, node});
        }

        ListNode dummy(0);
        ListNode* tail = &dummy;
        while (!pq.empty()) {
            auto [val, node] = pq.top();
            pq.pop();
            tail->next = node;
            tail = node;
            if (node->next) pq.push({node->next->val, node->next});
        }
        tail->next = nullptr;
        return dummy.next;
    }
};

void printVec(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        cout << v[i];
        if (i + 1 < v.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Solution sol;

    vector<ListNode*> lists1 = {buildList({1,4,5}), buildList({1,3,4}), buildList({2,6})};
    printVec(toList(sol.mergeKLists(lists1))); // [1,1,2,3,4,4,5,6]

    vector<ListNode*> lists2 = {buildList({}), buildList({})};
    printVec(toList(sol.mergeKLists(lists2))); // []

    vector<ListNode*> lists3 = {buildList({-2,-1,-1}), buildList({}), buildList({-3})};
    printVec(toList(sol.mergeKLists(lists3))); // [-3,-2,-1,-1]

    return 0;
}
```

## 6. Complexity

| Measure | Value | Simple reason |
|---|---:|---|
| Time | $O(N \log k)$ | There are $N$ nodes total. Each node goes into and out of the heap once, and heap operations cost $\log k$. |
| Space | $O(k)$ | The heap holds at most one node from each of the $k$ lists at a time. |

## 7. Edge Cases & Common Mistakes
- **Empty input.** `lists` can be empty, or contain empty lists.
- **Forgetting to push next node.** After popping a node, you must push `node.next` if it exists.
- **Merging one by one.** It works but is much slower for large `k`.
- **Negative values.** The same logic works; min-heap still picks the smallest.

## 8. Pattern Family / Variations
- Merge Two Sorted Lists
- Merge K Sorted Arrays
- Kth Smallest Element in a Sorted Matrix
- Smallest Range Covering Elements from K Lists
- Sort an almost sorted (k-sorted) array

## 9. Quick Revision Notes
- Put one front node from each list into a min-heap.
- Pop smallest, attach to answer, push its next.
- Heap size stays at most `k`.
- Time $O(N \log k)$.

## 10. Interview Tips
- Explain why heap gives $O(N \log k)$, better than $O(Nk)$.
- Mention the dummy node trick for clean linked list building.
- Say "k-way merge" - merging k sorted sources at once.
- You can also mention divide-and-conquer merging as another good approach.
