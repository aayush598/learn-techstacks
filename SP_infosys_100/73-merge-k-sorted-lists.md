# 73. Merge K Sorted Lists

**Difficulty:** Hard | **Pattern:** Min-heap (k-way merge) | **One-line idea:** Keep current head of every list in a min-heap and always pop the smallest node.

## 1. Problem (simple words)

You have `k` sorted linked lists. Merge them into one sorted linked list.

Input: `lists` (array of heads, some may be null).
Output: head of merged sorted list.
Constraints: total nodes `N <= 10^5`, `k <= 10^4`.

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

Collect all values, sort, rebuild list: $O(N\log N)$. Or merge one-by-one: $O(Nk)$. Heap gives $O(N\log k)$.

## 4. Optimal Approach (step by step)

Pattern: **k-way merge using min-heap**.

- Push `(val, index, node)` for each non-empty list head.
- `index` is tie-breaker (avoids comparing nodes).
- Pop smallest, append to result, push its `next`.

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

| Measure | Value | Reason |
|---|---:|---|
| Time | $O(N \log k)$ | Each of $N$ nodes pushed/popped once; heap size <= k. |
| Space | $O(k)$ | Heap holds one node per list. |

## 7. Edge Cases & Common Mistakes
- Empty lists or lists of only null.
- Forgetting to push `node->next`.
- Merging one-by-one gives $O(Nk)$.
- Negative values are fine.

## 8. Pattern Family / Variations
- Merge Two Sorted Lists
- Merge K Sorted Arrays
- Kth Smallest Element in a Sorted Matrix
- Smallest Range Covering Elements from K Lists
- Sort an almost sorted (k-sorted) array

## 9. Quick Revision Notes
- Heap holds current head of each list.
- Pop smallest, attach, push next.
- Time $O(N\log k)$, space $O(k)$.

## 10. Interview Tips
- Explain $O(N\log k)$ vs alternatives.
- Mention tie-breaker if comparing nodes by value+index.
- Divide-and-conquer is another good answer.
