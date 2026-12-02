# 98. Reverse Nodes in K-Group

**Difficulty:** Hard | **Pattern:** Linked-list pointer manipulation | **One-line idea:** Reverse one group of k nodes at a time, then stitch the reversed group back with saved pointers.

## 1. Problem (simple words)

You are given the head of a singly linked list and an integer `k`.
Reverse the nodes in groups of size `k`, from the head towards the tail.
If the last group has fewer than `k` nodes, leave it unchanged.
Do not change the values inside nodes; change the links (next pointers) only.

Input: `head` (linked list) and `k >= 1`.
Output: the new head of the list.
Constraints: `n` up to `5000` nodes; `1 <= k <= n`.

For this note we also provide `buildList(values)` to make a list from a vector, and
`toList(head)` to print it back.

## 2. Sample Input / Output

Example 1
```
Input: head = [1,2,3,4,5], k = 2
Output: [2,1,4,3,5]
Explanation: Two groups of two are reversed; the leftover node 5 stays.
```

Example 2
```
Input: head = [1,2,3,4,5], k = 3
Output: [3,2,1,4,5]
Explanation: The first three nodes flip; two nodes remain, so they stay.
```

Example 3
```
Input: head = [1,2,3,4,5], k = 1
Output: [1,2,3,4,5]
Explanation: A group of one is already reversed.
```

Example 4
```
Input: head = [1,2,3,4,5], k = 5
Output: [5,4,3,2,1]
Explanation: The whole list is one group, so it reverses completely.
```

## 3. Brute Force Idea

Copy node values into an array, reverse each block of k values in the array, then copy
the values back into the nodes. This is O(n) time and O(n) extra space, and it changes
values instead of links. The interview expects O(1) extra space with pointer rewiring.

## 4. Optimal Approach (step by step)

Pattern: **dummy node + group-by-group reversal**.

Intuition: keep a pointer `group_prev` at the node just before the current group.
Look k steps ahead first. If you cannot find k nodes, stop and return.
Otherwise reverse exactly k links with the standard three-pointer reversal, then reconnect.

Important saved pointers:
- `kth`: last node of the group before reversal; it becomes the group head after reversal.
- `group_next`: node after the group; the new group tail must point to it.
- `group_prev`: node before the group; its `next` must point to the new group head.

Steps:
1. `dummy.next = head`, `group_prev = &dummy`. If `k <= 1`, return `head`.
2. Move `kth` k steps from `group_prev`. If it reaches `nullptr`, return `dummy.next`.
3. `group_next = kth->next`.
4. Reverse from `group_prev->next` until `cur == group_next`, with `prev = group_next` at start.
5. Old first node (`group_prev->next`) is now the tail; save it as `new_tail`.
6. Set `group_prev->next = kth`, then `group_prev = new_tail`; repeat from step 2.

Dry run for `[1,2,3,4,5]`, `k = 2`:
- Group 1: kth is 2, group_next is 3. Reverse 1 -> 2 gives `2 -> 1 -> 3`.
  Dummy points to 2; group_prev becomes 1.
- Group 2: from 1, kth is 4, group_next is 5. Reverse 3 -> 4 gives `4 -> 3 -> 5`.
  Node 1 points to 4; group_prev becomes 3.
- Group 3: from 3 we reach 5 then `nullptr`, only one node left, so stop. Result `[2,1,4,3,5]`.

Pseudo-code:
```text
dummy.next = head; prev_group = dummy
while k nodes exist after prev_group:
    kth = kth step; after = kth.next
    reverse k links starting at prev_group.next, ending at after
    prev_group.next = kth
    prev_group = old first node of this group
```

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

| Time | Space | Reason |
|------|-------|--------|
| O(n) | O(1) | Each node is visited a constant number of times; only a few pointers are kept. |

## 7. Edge Cases & Common Mistakes

- Empty list: return `nullptr` immediately.
- `k = 1`: no change; return the original head.
- `k > n`: the first look-ahead fails, so return the unchanged list.
- `k == n`: the whole list reverses; the new tail must point to `nullptr`.
- Leftover group smaller than k must keep its original order.
- Always check `kth == nullptr` inside the look-ahead loop, otherwise null dereference crashes.
- Set `cur->next` before moving `cur`; losing `nxt` loses the rest of the list.
- After reversing, `group_prev->next = kth` is essential; forgetting it breaks the chain.
- Values may repeat; identity of nodes matters, only `next` pointers change.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Reverse the whole list** - k equals n; the same inner reversal loop with one group.
- **Reverse nodes in even-length groups** - odd group sizes are left unchanged; check length first.
- **Swap nodes in pairs** - k = 2; a special case with a simpler two-pointer swap.
- **Reverse between positions m and n** - reverse only one segment; use a dummy and the same pointer walk.
- **Reverse alternating k-groups** - reverse a group, skip the next group, then repeat.
- **Reverse the problem: undo k-group reversal** - applying the same function again with the same k restores the list, since reversal is its own inverse.
- **Constraint change: doubly linked list** - update both `next` and `prev` while reversing.
- **Rotate a linked list by k places** - no groups; join tail to head, cut at `n - k`.
- **Flatten a binary tree to a k-group reversed list** - build the list first, then apply this routine.
- **Reverse k nodes from the tail end** - reverse whole list, apply k-group, reverse again.

## 9. Quick Revision Notes

- Dummy node removes the special case of changing the head.
- Look k nodes ahead before touching any pointer.
- Start reversal with `prev = group_next`, so the tail links forward correctly.
- After reversal: old first node is the new tail; old kth node is the new head.
- Reconnect with `group_prev->next = kth`, then advance `group_prev` to the new tail.

## 10. Interview Tips

- Draw three boxes and label `group_prev`, `kth`, `group_next` before writing code.
- Say clearly that we change links, not values; that is the point of the question.
- Emphasise O(1) extra space: the dummy node is one node, not a new list.
- Time budget: about 20 minutes; practise the inner reversal loop until it is automatic.
