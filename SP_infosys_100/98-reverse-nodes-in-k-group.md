# 98. Reverse Nodes in K-Group

## 1. Problem (simple words)

You are given a linked list (a chain of nodes where each node points to the next) and a number `k`. Reverse the nodes in groups of `k`. If the last group has fewer than `k` nodes, leave it as it is.

- **Real-life example:** Imagine people standing in a line wearing number cards. You ask every group of 3 people to turn around as a group, but if the last group has only 1 or 2 people, they stay in place.
- **What we need to return:** The new head (first node) of the changed list.
- **Input/constraints in plain words:**
  - `head` is the first node of a singly linked list.
  - `k >= 1`.
  - You should change links (pointers), not just copy values.
  - The list can have up to 5000 nodes.

## 2. Sample Input / Output

Example 1
```
Input: head = [1,2,3,4,5], k = 2
Output: [2,1,4,3,5]
Explanation: Two groups of two are reversed; leftover 5 stays.
```

Example 2
```
Input: head = [1,2,3,4,5], k = 3
Output: [3,2,1,4,5]
Explanation: First three reverse; last two stay because only 2 nodes remain.
```

Example 3
```
Input: head = [1,2,3,4,5], k = 1
Output: [1,2,3,4,5]
Explanation: Group of 1 means no change.
```

Example 4
```
Input: head = [1,2,3,4,5], k = 5
Output: [5,4,3,2,1]
Explanation: Whole list is one group.
```

## 3. Brute Force Idea

Copy all values to an array, reverse every block of k in the array, then write values back to nodes. This is easy but uses extra array space and does not show pointer skill. The better way reverses links in place using O(1) extra space.

## 4. Optimal Approach (step by step)

### The simple idea

Process the list one group at a time. For each group, first check if k nodes exist. If yes, reverse those k links. Then connect the previous part to the new group front, and connect the new group end to the next part. Repeat.

### Real-life analogy

Think of a train with linked coaches. To reverse 3 coaches, you detach that block, flip the connections inside the block, then reconnect the front of the block to the previous coach and the back of the block to the next coach.

### Step-by-step procedure

1. **Use a dummy node.** Create a fake node before head. This makes head changes easy.
2. **Find the k-th node.** From the node before the group, walk k steps. If you cannot, stop; remaining group is smaller than k.
3. **Save important pointers.** Remember the node after the k-th node (`groupNext`) because the reversed group should finally point to it.
4. **Reverse k links.** Use the normal linked-list reverse loop, but stop when you reach `groupNext`.
5. **Reconnect.** The old first node of the group becomes the new tail. The old k-th node becomes the new head of this group. Connect `groupPrev.next` to k-th node.
6. **Move forward.** Set `groupPrev` to the new tail and repeat.

### Small example: see data change

Example: `[1,2,3,4,5], k=2`

| Step | Group checked | Before group links | After reversing group | Whole list now | What happened |
|------|---------------|--------------------|-----------------------|----------------|---------------|
| 1 | 1,2 | 1->2->3 | 2->1->3 | 2,1,3,4,5 | Reversed first pair |
| 2 | 3,4 | 3->4->5 | 4->3->5 | 2,1,4,3,5 | Reversed second pair |
| 3 | 5 only | 5->null | no change | 2,1,4,3,5 | Only 1 node left, stop |

### Pseudo-code

```text
dummy.next = head
groupPrev = dummy

while true:
    kth = find kth node after groupPrev
    if kth does not exist: break

    groupNext = kth.next
    prev = groupNext
    curr = groupPrev.next

    while curr != groupNext:
        nextNode = curr.next
        curr.next = prev
        prev = curr
        curr = nextNode

    newTail = groupPrev.next
    groupPrev.next = kth
    groupPrev = newTail

return dummy.next
```

### Why this is easy to remember

- **Dummy node:** handles head change easily.
- **Check k first:** never reverse an incomplete group.
- **Reverse then reconnect:** reverse links inside, then stitch ends.
- **Old first becomes tail:** after reversal, the group's first node moves to the end.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int v = 0, ListNode* n = nullptr) : val(v), next(n) {}
};

ListNode* buildList(const vector<int>& values) {
    ListNode dummy;
    ListNode* tail = &dummy;
    for (int v : values) {
        tail->next = new ListNode(v);
        tail = tail->next;
    }
    return dummy.next;
}

vector<int> toList(ListNode* head) {
    vector<int> result;
    while (head) {
        result.push_back(head->val);
        head = head->next;
    }
    return result;
}

void freeList(ListNode* head) {
    while (head) {
        ListNode* nxt = head->next;
        delete head;
        head = nxt;
    }
}

class Solution {
public:
    ListNode* reverseKGroup(ListNode* head, int k) {
        if (!head || k <= 1) return head;

        ListNode dummy(0);
        dummy.next = head;
        ListNode* groupPrev = &dummy;

        while (true) {
            ListNode* kth = groupPrev;
            for (int i = 0; i < k && kth; ++i) kth = kth->next;
            if (!kth) return dummy.next;

            ListNode* groupNext = kth->next;
            ListNode* prev = groupNext;
            ListNode* cur = groupPrev->next;
            while (cur != groupNext) {
                ListNode* nxt = cur->next;
                cur->next = prev;
                prev = cur;
                cur = nxt;
            }

            ListNode* newTail = groupPrev->next;
            groupPrev->next = kth;
            groupPrev = newTail;
        }
    }
};

int main() {
    Solution sol;

    ListNode* h1 = buildList({1, 2, 3, 4, 5});
    h1 = sol.reverseKGroup(h1, 2);
    for (int x : toList(h1)) cout << x << " ";
    cout << "\n";
    freeList(h1);

    ListNode* h2 = buildList({1, 2, 3, 4, 5});
    h2 = sol.reverseKGroup(h2, 3);
    for (int x : toList(h2)) cout << x << " ";
    cout << "\n";
    freeList(h2);

    ListNode* h3 = buildList({1, 2, 3, 4, 5});
    h3 = sol.reverseKGroup(h3, 1);
    for (int x : toList(h3)) cout << x << " ";
    cout << "\n";
    freeList(h3);

    ListNode* h4 = buildList({1, 2, 3, 4, 5});
    h4 = sol.reverseKGroup(h4, 5);
    for (int x : toList(h4)) cout << x << " ";
    cout << "\n";
    freeList(h4);

    return 0;
}
```

## 6. Complexity

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | O(n) | Each node is visited and its link changed a constant number of times. |
| Space | O(1) | We only use a few pointer variables. |

## 7. Edge Cases & Common Mistakes

- **k == 1:** No change needed.
- **k > list length:** Leave list unchanged.
- **Last group smaller than k:** Do not reverse it.
- **Losing next pointer:** Save `nextNode` before changing `curr.next`.
- **Not reconnecting:** After reversal, connect previous group to new head and move `groupPrev` to new tail.
- **Head changes:** Dummy node avoids special head handling.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Reverse entire linked list** - reverse all nodes - same pointer reversal loop.
- **Reverse between positions m and n** - reverse only one segment - find boundaries and reverse that part.
- **Swap nodes in pairs** - k = 2 special case - simpler pair swap.
- **Reverse alternating k-groups** - reverse one group, skip next - add a skip step after each reversal.
- **Reverse even-length groups** - check group length first - reverse only when length is even.
- **Reverse k nodes from tail** - can reverse list, do k-group, reverse again, depending on exact requirement.
- **Doubly linked list reversal** - also update `prev` pointers.
- **Rotate linked list by k** - different operation, but same careful pointer reconnecting skill.

## 9. Quick Revision Notes

- Use a dummy node before head.
- Check if k nodes exist before reversing.
- Reverse links until `groupNext`.
- Old first node becomes new tail of the group.
- Reconnect: `groupPrev.next = kth`, then `groupPrev = newTail`.

## 10. Interview Tips

- Draw nodes and arrows on paper; pointer problems are easier visually.
- Say "I will change links, not values".
- Explain the dummy node and why it simplifies head changes.
- Test with k=1, k=n, and a leftover group.
