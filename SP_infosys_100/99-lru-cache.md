# 99. LRU Cache

## 1. Problem (simple words)

Design a small memory storage called a cache with a fixed capacity. It should support two operations:

- `get(key)`: return the value if key exists, otherwise return `-1`.
- `put(key, value)`: insert or update the key. If the cache is full, remove the least recently used item first.

"Least recently used" (LRU) means the item that has not been used for the longest time.

- **Real-life example:** Think of your desk having space for only 2 books. When you read a book, you put it on top. If desk is full and you bring a new book, you remove the book that has been untouched for the longest time.
- **What we need to return:** A working data structure/class with `get` and `put` in O(1) average time.
- **Input/constraints in plain words:**
  - `capacity` is how many keys cache can hold.
  - `get` and `put` are called many times.
  - Both operations should be very fast (O(1) average).

## 2. Sample Input / Output

Example 1
```
Input: capacity = 2
operations: put(1,1), put(2,2), get(1), put(3,3), get(2), put(4,4), get(1), get(3), get(4)
Output: 1, -1, -1, 3, 4
Explanation:
get(1) returns 1 and makes key 1 most recent.
put(3,3) evicts key 2 because key 2 is least recent.
get(2) returns -1.
put(4,4) evicts key 1.
get(1) returns -1, get(3) returns 3, get(4) returns 4.
```

Example 2
```
Input: capacity = 1
operations: put(2,1), put(2,2), get(2), put(3,3), get(2), get(3)
Output: 2, -1, 3
Explanation: Updating key 2 keeps one entry; put(3) evicts key 2.
```

## 3. Brute Force Idea

Keep items in a list and store a "last used time" or move used items around by scanning. But finding a key or finding the least recently used item by scanning takes O(n) time. With many operations, that is too slow. We need direct key access and direct access to the least recently used item.

## 4. Optimal Approach (step by step)

### The simple idea

Use two things together:
- A **hash map** (key -> node) for instant access by key.
- A **doubly linked list** (each node has prev and next) to keep usage order. Front is most recently used, back is least recently used.

The hash map tells us where the node is. The doubly linked list lets us remove and move a node in O(1).

### Real-life analogy

Think of a playlist where the most recently played song moves to the top. You also keep a notebook index that tells you exactly where each song is in the playlist. So you can find a song quickly and move it to top quickly.

### Step-by-step procedure

1. **Create head and tail dummy nodes.** They mark the front and back ends. Real nodes sit between them.
2. **`get(key)`:** If key is not in map, return -1. If found, move that node to front (most recent) and return its value.
3. **`put(key, value)` when key exists:** Update value, move node to front.
4. **`put(key, value)` when key is new:** If cache is full, remove the node just before tail (least recent) from both list and map. Then create a new node, add to front, and store in map.
5. **Helper operations:** `removeNode(node)` and `addFront(node)` only change a few pointers, so they are O(1).

### Small example: see data change

Capacity = 2

| Step | Operation | Cache order (most recent -> least recent) | Map keys | Output | What happened |
|------|-----------|--------------------------------------------|----------|--------|---------------|
| 1 | `put(1,1)` | [1] | {1} | - | Added 1 |
| 2 | `put(2,2)` | [2,1] | {1,2} | - | Added 2 at front |
| 3 | `get(1)` | [1,2] | {1,2} | 1 | Used 1, moved to front |
| 4 | `put(3,3)` | [3,1] | {1,3} | - | Full, removed least recent key 2, added 3 |
| 5 | `get(2)` | [3,1] | {1,3} | -1 | Key 2 not found |
| 6 | `put(4,4)` | [4,3] | {3,4} | - | Full, removed key 1, added 4 |

### Pseudo-code

```text
get(key):
    if key not in map: return -1
    node = map[key]
    remove node from list
    add node to front
    return node.value

put(key, value):
    if key in map:
        update node value
        move node to front
        return
    if cache is full:
        lru = node before tail
        remove lru from list and map
    create new node
    add node to front
    add key to map
```

### Why this is easy to remember

- **Map for find, list for order.** Map gives O(1) access; list gives O(1) move/remove.
- **Front = recent, back = old.** Most recently used goes to front.
- **Evict from back.** When full, remove tail's previous node.
- **Every use moves to front.** Both successful `get` and `put` count as use.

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

| Measure | Value | Simple reason |
|---------|-------|---------------|
| `get` time | O(1) average | Hash map lookup + a few pointer changes. |
| `put` time | O(1) average | Hash map lookup/insert + maybe remove tail node. |
| Space | O(capacity) | Map and list store at most `capacity` items. |

## 7. Edge Cases & Common Mistakes

- **Capacity 0:** `put` should do nothing useful; `get` returns -1.
- **Updating existing key:** Update value and move to front; do not evict.
- **Forgetting to remove from map:** When evicting, erase from both list and map.
- **Pointer order:** In `removeNode`/`addFront`, update pointers carefully to avoid breaking the list.
- **Duplicate keys in logic:** Key should exist only once; use map to check.
- **Access counts as use:** Successful `get` makes key most recent.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **LRU with `std::list` + `unordered_map`** - C++ STL version - use `splice` to move items to front.
- **LFU Cache** - evict least frequently used, tie by least recent - needs frequency buckets (next problem).
- **FIFO Cache** - evict oldest inserted, not least recently used - simple queue.
- **MRU Cache** - evict most recently used - opposite eviction rule.
- **LRU with TTL (time to live)** - entries expire after time - store timestamps and clean expired entries.
- **Bounded-size browser history/cache** - same capacity eviction idea.
- **In-memory database page cache** - OS/database uses similar replacement policies.
- **Two-level cache** - L1/L2 caches with eviction policies.

## 9. Quick Revision Notes

- Hash map gives O(1) key lookup.
- Doubly linked list gives O(1) remove/move.
- Front = most recently used, back = least recently used.
- Evict from back when full.
- On `get` or `put` of existing key, move node to front.

## 10. Interview Tips

- Draw the map and doubly linked list together; it makes the design clear.
- Explain why a singly linked list is not enough (removing a node needs previous pointer).
- Mention dummy head/tail to avoid null checks.
- Test update-existing-key and eviction cases.
