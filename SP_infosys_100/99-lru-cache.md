# 99. LRU Cache

**Difficulty:** Medium | **Pattern:** Hash map + doubly linked list | **One-line idea:** Map keys to nodes, keep recently used nodes at the front, evict the least recently used node at the tail.

## 1. Problem (simple words)

Design a cache (a small fast storage) with a fixed `capacity`.
Support two operations:

- `get(key)`: return the value if the key is present, otherwise `-1`. A successful `get` makes that key the most recently used.
- `put(key, value)`: insert or update the key. A `put` also makes it most recently used. If adding a new key would exceed capacity, remove the least recently used key first.

Both operations must run in O(1) average time.
Constraints: `1 <= capacity <= 3000`, up to `2 * 10^5` operations.

This is a design problem, so there is no single input; the input is a sequence of operations.

## 2. Sample Input / Output

Example 1
```
Input: capacity = 2
operations: put(1,1), put(2,2), get(1), put(3,3), get(2), put(4,4), get(1), get(3), get(4)
Output: 1, -1, -1, 3, 4
Explanation: get(1) returns 1, so key 2 is least recent and is evicted by put(3).
Then get(2) is -1; put(4) evicts key 1; get(1) is -1, get(3) is 3, get(4) is 4.
```

Example 2
```
Input: capacity = 1
operations: put(2,1), put(2,2), get(2), put(3,3), get(2), get(3)
Output: 2, -1, 3
Explanation: Updating key 2 keeps one entry; put(3) evicts key 2.
```

## 3. Brute Force Idea

Store keys in a plain list with their values and a "last used" time.
`get` scans the list to find the key; `put` scans again to find the oldest time.
Both are O(capacity), which is O(n) per operation. We need direct access and a fast way
to find the oldest key.

## 4. Optimal Approach (step by step)

Pattern: **hash map + doubly linked list (the list is an ordered usage queue)**.

Why O(1): the hash map finds any node by key in one hash step.
The doubly linked list keeps usage order: most recent just after the head sentinel,
least recent just before the tail sentinel. Removing a node needs only its own `prev`
and `next`, so we never search the list. The victim is always `tail.prev`.

Steps:
1. Make two dummy nodes, `head` and `tail`, linked to each other. An empty list looks like `head <-> tail`.
2. Hash map `data` maps `key -> node`.
3. `get(key)`: if missing, return `-1`; else detach the node, move it to the front, return its value.
4. `put(key, value)`:
   - If the key exists: update value, move node to front.
   - If full: remove `tail.prev` from the list and delete its map entry.
   - Create a new node, store it in the map, and place it at the front.
5. Helpers `removeNode` and `addFront` only rewire four pointers, so they are O(1).

Dry run for capacity 2:
- `put(1,1)`: order `1`. `put(2,2)`: order `2, 1` (front on the left).
- `get(1)`: moves 1 to front, order `1, 2`, returns 1.
- `put(3,3)`: full, evict tail 2, order `3, 1`.
- `get(2)`: missing, returns -1.
- `put(4,4)`: full, evict tail 1, order `4, 3`.
- `get(1)` = -1, `get(3)` = 3 (moves 3 to front), `get(4)` = 4.

Note: C++ `std::list` + `unordered_map` can do this with `splice`; we write the list by hand to show why it is O(1).

Pseudo-code:
```text
get(k):  if absent: -1 else: move node to front; return value
put(k,v): if present: update and move to front
          else: if full: drop tail.prev from map and list
                add new node at front
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Node {
    int key;
    int value;
    Node* prev;
    Node* next;
    Node(int k = 0, int v = 0) : key(k), value(v), prev(nullptr), next(nullptr) {}
};

class LRUCache {
    int capacity;
    unordered_map<int, Node*> data;
    Node* head;
    Node* tail;

    void removeNode(Node* node) {
        node->prev->next = node->next;
        node->next->prev = node->prev;
    }

    void addFront(Node* node) {
        Node* first = head->next;
        node->prev = head;
        node->next = first;
        head->next = node;
        first->prev = node;
    }

public:
    explicit LRUCache(int cap) : capacity(cap) {
        head = new Node();
        tail = new Node();
        head->next = tail;
        tail->prev = head;
    }

    ~LRUCache() {
        Node* cur = head;
        while (cur) {
            Node* nxt = cur->next;
            delete cur;
            cur = nxt;
        }
    }

    int get(int key) {
        auto it = data.find(key);
        if (it == data.end()) return -1;
        Node* node = it->second;
        removeNode(node);
        addFront(node);
        return node->value;
    }

    void put(int key, int value) {
        auto it = data.find(key);
        if (it != data.end()) {
            Node* node = it->second;
            node->value = value;
            removeNode(node);
            addFront(node);
            return;
        }
        if (capacity == 0) return;
        if ((int)data.size() == capacity) {
            Node* victim = tail->prev;
            removeNode(victim);
            data.erase(victim->key);
            delete victim;
        }
        Node* node = new Node(key, value);
        data[key] = node;
        addFront(node);
    }
};

int main() {
    LRUCache cache(2);
    cache.put(1, 1);
    cache.put(2, 2);
    cout << cache.get(1) << "\n"; // 1
    cache.put(3, 3);
    cout << cache.get(2) << "\n"; // -1
    cache.put(4, 4);
    cout << cache.get(1) << "\n"; // -1
    cout << cache.get(3) << "\n"; // 3
    cout << cache.get(4) << "\n"; // 4

    LRUCache small(1);
    small.put(2, 1);
    small.put(2, 2);
    cout << small.get(2) << "\n"; // 2
    small.put(3, 3);
    cout << small.get(2) << "\n"; // -1
    cout << small.get(3) << "\n"; // 3

    return 0;
}
```

## 6. Complexity

| Operation | Time | Space | Reason |
|-----------|------|-------|--------|
| `get` | O(1) average | O(capacity) | One hash map lookup plus four pointer changes. |
| `put` | O(1) average | O(capacity) | Eviction reads `tail.prev` directly; no scan. |

## 7. Edge Cases & Common Mistakes

- `capacity = 0`: `put` should do nothing and `get` should always return -1.
- Updating an existing key must not grow the cache or evict anything.
- A successful `get` counts as use; a failed `get` does not change the order.
- Always delete the victim from the map, or a stale node will remain reachable.
- The sentinels keep the list non-empty: `head.prev`, `tail.next`, and `victim.prev` are never null in normal operations.
- Removing a node before adding it matters; adding first from the same node creates a cycle.
- Duplicate values are fine; keys are unique.
- Hash-map O(1) is average, not worst case; interviewers accept this.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **LRU with `std::list` + `unordered_map`** - use `splice` on access and `pop_back` to evict.
- **FIFO cache** - ignore accesses; evict the oldest insertion from a queue.
- **MRU cache** - evict the most recently used node, found just after `head`.
- **LFU cache** - evict the key with the smallest use count; see the next note.
- **LRU with expiry time (TTL)** - store a timestamp in each node and drop expired keys on access.
- **Variable-size entries** - evict from the tail until enough bytes are free.
- **Reverse the problem: find the least recently used key** - read `tail.prev.key` instead of evicting.
- **Constraint change: read-only cache** - `put` is forbidden, so only `get` moves nodes.
- **Two-level cache** - a small L1 LRU plus a larger L2 LRU; misses in L1 check L2.
- **LRU with write-through** - call a storage layer on every eviction or update before freeing the node.

## 9. Quick Revision Notes

- Hash map answers "where is the key?"; doubly linked list answers "who is oldest?".
- Front = most recent; `tail.prev` = eviction victim.
- `put` on an existing key only updates and moves to front.
- Two dummy sentinels remove all null checks at the ends.
- `std::list` + `unordered_map` is a common C++ version of the same idea.

## 10. Interview Tips

- Draw `head <-> A <-> B <-> tail` and show one `get` and one eviction on it.
- State the reason for a doubly linked list: we have the node from the map, so we can unlink it in O(1).
- Mention `std::list` + `unordered_map` as a follow-up, but write the manual version when asked to show internals.
- Time budget: about 20 minutes; practise both helpers until they are effortless.
