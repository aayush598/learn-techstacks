# 100. LFU Cache

## 1. Problem (simple words)

Design a cache with a fixed capacity, like LRU, but with a different eviction rule.

- `get(key)`: return value if key exists, else `-1`. If found, its use count increases by 1.
- `put(key, value)`: insert or update the key. This also counts as one use. If cache is full, remove the key with the smallest use count. If there is a tie (same use count), remove the least recently used among them.

- **Real-life example:** Imagine a small bookshelf with room for 2 books. You keep books you read most often. If two books were read equally often, you remove the one you haven't touched recently.
- **What we need to return:** A working data structure/class with O(1) average time for `get` and `put`.
- **Input/constraints in plain words:**
  - `capacity` can be 0 or more.
  - Many operations are performed.
  - Eviction rule: least frequently used first, then least recently used.

## 2. Sample Input / Output

Example 1
```
Input: capacity = 2
operations: put(1,1), put(2,2), get(1), put(3,3), get(2), get(3), put(4,4), get(1), get(3), get(4)
Output: 1, -1, 3, -1, 3, 4
Explanation:
get(1) makes key 1 frequency 2.
put(3,3) evicts key 2 (frequency 1).
get(3) makes key 3 frequency 2.
put(4,4) evicts key 1 because among freq 2 keys, key 1 is least recent.
```

Example 2
```
Input: capacity = 1
operations: put(2,1), put(2,2), get(2), put(3,3), get(2), get(3)
Output: 2, -1, 3
Explanation: Updating key 2 keeps one entry; after get(2) its count is 2, but put(3) still evicts it because it is the only key.
```

Example 3
```
Input: capacity = 0
operations: put(1,1), get(1)
Output: -1
Explanation: With zero capacity nothing can be stored.
```

## 3. Brute Force Idea

For every operation, scan all cached items to find the key. For eviction, scan all items to find the smallest frequency, and if tie, the oldest use. This is O(capacity) per operation and too slow. We need direct access by key and direct access to the eviction candidate.

## 4. Optimal Approach (step by step)

### The simple idea

Keep three pieces of information:
- `values`: key -> {value, frequency, position in its frequency list}
- `freqKeys`: frequency -> list of keys in that frequency, with most recent at back and least recent at front
- `minFreq`: the current smallest frequency in the cache

When a key is used, move it from frequency `f` list to frequency `f+1` list. When cache is full, evict the front key from `minFreq` list.

### Real-life analogy

Imagine boxes labeled by "how many times used": box 1, box 2, box 3... Inside each box, books are arranged by recent use. You always throw out the oldest book from the lowest-numbered non-empty box.

### Step-by-step procedure

1. **Store key info.** For each key, store value, current frequency, and an iterator/pointer to its place in the frequency list.
2. **`get(key)`:** If missing, return -1. Otherwise get value, increase its frequency, return value.
3. **`put(key, value)` existing key:** Update value and increase frequency.
4. **`put(key, value)` new key, cache full:** Remove the least recently used key from the `minFreq` bucket (front of that list). Remove it from key map.
5. **Insert new key:** Put it in frequency 1 bucket at back, set `minFreq = 1`.
6. **Increase frequency helper:** Remove key from old frequency list. If that list becomes empty and it was `minFreq`, increase `minFreq` by 1. Add key to `freq+1` list at back and update its stored iterator.

### Small example: see data change

Capacity = 2

| Step | Operation | Freq 1 list (old->recent) | Freq 2 list (old->recent) | minFreq | Output | What happened |
|------|-----------|---------------------------|---------------------------|---------|--------|---------------|
| 1 | `put(1,1)` | [1] | [] | 1 | - | New key with freq 1 |
| 2 | `put(2,2)` | [1,2] | [] | 1 | - | New key with freq 1 |
| 3 | `get(1)` | [2] | [1] | 1 | 1 | Key 1 moved to freq 2 |
| 4 | `put(3,3)` | [3] | [1] | 1 | - | Cache full, evict front of freq 1: key 2 |
| 5 | `get(2)` | [3] | [1] | 1 | -1 | Missing |
| 6 | `get(3)` | [] | [1,3] | 2 | 3 | Key 3 moved to freq 2; freq 1 became empty |
| 7 | `put(4,4)` | [4] | [3] | 1 | - | Evict front of freq 2: key 1; insert key 4 at freq 1 |

### Pseudo-code

```text
get(key):
    if key not present: return -1
    value = values[key].value
    increaseFreq(key)
    return value

put(key, value):
    if capacity == 0: return
    if key exists:
        values[key].value = value
        increaseFreq(key)
        return
    if cache full:
        evict front key from freqKeys[minFreq]
        remove it from values
    insert key with freq = 1 into freqKeys[1]
    minFreq = 1

increaseFreq(key):
    remove key from freqKeys[f]
    if that list empty and minFreq == f: minFreq++
    add key to back of freqKeys[f+1]
    update key's freq and iterator
```

### Why this is easy to remember

- **Frequency buckets:** keys with same use count stay together.
- **Front of minFreq bucket is victim:** least frequent and least recent among ties.
- **Use increases frequency:** move key up by one bucket.
- **New key starts at freq 1:** so `minFreq` becomes 1 after insert.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class LFUCache {
    struct Entry {
        int value;
        int freq;
        list<int>::iterator it;
    };

    int capacity;
    int minFreq;
    int curSize;
    unordered_map<int, Entry> values;
    unordered_map<int, list<int>> freqKeys;

    void increaseFreq(int key) {
        auto& e = values[key];
        int freq = e.freq;
        auto& bucket = freqKeys[freq];
        bucket.erase(e.it);
        if (bucket.empty()) {
            freqKeys.erase(freq);
            if (minFreq == freq) ++minFreq;
        }

        e.freq = freq + 1;
        auto& newBucket = freqKeys[e.freq];
        newBucket.push_back(key);
        e.it = prev(newBucket.end());
    }

public:
    explicit LFUCache(int cap) : capacity(cap), minFreq(0), curSize(0) {}

    int get(int key) {
        auto it = values.find(key);
        if (it == values.end()) return -1;
        int value = it->second.value;
        increaseFreq(key);
        return value;
    }

    void put(int key, int value) {
        if (capacity <= 0) return;

        auto it = values.find(key);
        if (it != values.end()) {
            it->second.value = value;
            increaseFreq(key);
            return;
        }

        if (curSize == capacity) {
            auto& bucket = freqKeys[minFreq];
            int victim = bucket.front();
            bucket.pop_front();
            if (bucket.empty()) freqKeys.erase(minFreq);
            values.erase(victim);
            --curSize;
        }

        auto& bucket = freqKeys[1];
        bucket.push_back(key);
        values[key] = {value, 1, prev(bucket.end())};
        minFreq = 1;
        ++curSize;
    }
};

int main() {
    LFUCache cache(2);
    cache.put(1, 1);
    cache.put(2, 2);
    cout << cache.get(1) << "\n"; // 1
    cache.put(3, 3);
    cout << cache.get(2) << "\n"; // -1
    cout << cache.get(3) << "\n"; // 3
    cache.put(4, 4);
    cout << cache.get(1) << "\n"; // -1
    cout << cache.get(3) << "\n"; // 3
    cout << cache.get(4) << "\n"; // 4

    LFUCache small(1);
    small.put(2, 1);
    small.put(2, 2);
    cout << small.get(2) << "\n"; // 2
    small.put(3, 3);
    cout << small.get(2) << "\n"; // -1
    cout << small.get(3) << "\n"; // 3

    LFUCache zero(0);
    zero.put(1, 1);
    cout << zero.get(1) << "\n"; // -1

    return 0;
}
```

## 6. Complexity

| Measure | Value | Simple reason |
|---------|-------|---------------|
| `get` time | O(1) average | Hash map lookup + move key between frequency lists. |
| `put` time | O(1) average | Hash map operations + list insert/remove; eviction is from known `minFreq`. |
| Space | O(capacity) | Stores key entries and frequency lists for cached keys. |

## 7. Edge Cases & Common Mistakes

- **Capacity 0:** Always miss on `get`, ignore `put`.
- **Updating existing key:** Counts as use; increase frequency.
- **Eviction tie:** Among same frequency, remove least recently used (front of that frequency list).
- **`minFreq` update:** When min frequency bucket becomes empty and it was `minFreq`, increase `minFreq`. When inserting new key, set `minFreq = 1`.
- **Forgetting iterator update:** After moving key to new frequency list, store its new iterator.
- **Erasing from map on eviction:** Remove victim from `values` too.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **LRU Cache** - evict least recently used only - hash map + doubly linked list.
- **LFU with different tie rule** - tie by insertion time or other rule - adjust bucket ordering.
- **LRU-K** - evict based on Kth recent access - more complex tracking.
- **TinyLFU / W-TinyLFU** - approximate frequency counting for real caches - used in practical systems.
- **Cache with TTL** - expire by time as well as capacity - add timestamp checks.
- **Most Recently Used (MRU) cache** - evict most recent - opposite recency rule.
- **Frequency-based recommendation cache** - keep most popular items - similar frequency tracking.
- **Design a leaderboard / hit counter** - track counts and order - related counting + ordering structures.

## 9. Quick Revision Notes

- LFU eviction: lowest frequency first, then least recently used.
- Keep `key -> {value, freq, iterator}` map.
- Keep `freq -> list of keys` buckets.
- Track `minFreq` for O(1) eviction.
- On use: move key from freq `f` to `f+1`.

## 10. Interview Tips

- Compare with LRU first: LRU only cares about recency, LFU cares about frequency then recency.
- Explain why `minFreq` is important for O(1) eviction.
- Walk through the sample where a tie happens at same frequency.
- Test capacity 0, update existing key, and eviction tie cases.
