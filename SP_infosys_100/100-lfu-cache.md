# 100. LFU Cache

**Difficulty:** Hard | **Pattern:** Hash maps + frequency buckets (ordered lists) | **One-line idea:** Store each key's use count, and evict the least-used key; break ties by oldest use.

## 1. Problem (simple words)

Design a cache with fixed `capacity` and two operations:

- `get(key)`: return the value if present, else `-1`. Each successful `get` increases that key's use count by 1.
- `put(key, value)`: insert or update a key. An insert or update also increases its use count by 1. If the cache is full, remove the key with the smallest use count first.

When several keys have the same smallest use count, remove the one used least recently.
Both operations must be O(1) average time.

Input: a capacity and a sequence of operations, not one fixed input.
Constraints: `1 <= capacity <= 10^5`, up to `2 * 10^5` operations.

## 2. Sample Input / Output

Example 1
```
Input: capacity = 2
operations: put(1,1), put(2,2), get(1), put(3,3), get(2), get(3), put(4,4), get(1), get(3), get(4)
Output: 1, -1, 3, -1, 3, 4
Explanation: get(1) lifts key 1 to count 2. put(3) evicts key 2 (count 1).
get(3) lifts key 3 to count 2, so put(4) evicts key 1, the older count-2 key.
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

Keep a list of `(key, value, count, last_used)` entries.
On `get` or `put`, scan the list to find the key; on eviction, scan again for the smallest count.
That is O(capacity) per operation, too slow for many operations.

## 4. Optimal Approach (step by step)

Pattern: **key map + frequency-bucket lists**.

The two maps:
- `values[key] = {value, freq, iterator}`: find any key and its count instantly.
- `freqKeys[freq] = list of keys`: all keys with this count, in use order.
  The front of a bucket is the least recently used in that bucket.
- `minFreq`: the smallest count currently present, so we never search for it.

Why O(1): a hash map lookup finds the key; erasing from and pushing to a `std::list` with a stored iterator is O(1); the victim is the front of `freqKeys[minFreq]`. No list is ever scanned.

Steps:
1. On `get(key)`: if missing return `-1`. Read the value, call `increaseFreq`, return it.
2. On `put(key, value)`:
   - If the key exists: update its value, then `increaseFreq`.
   - If the cache is full: pop the front key from bucket `minFreq`, delete it from `values`, reduce `size`. If that bucket is now empty, erase the bucket.
   - Insert the new key with count 1, set `minFreq = 1`, increase `size`.
3. `increaseFreq(key)`: remove the key from its old bucket using its iterator. If that bucket becomes empty and it was `minFreq`, move `minFreq` up by 1. Put the key at the back of the bucket for `freq + 1` and store its iterator.
4. Putting a key at the back of the new bucket automatically marks it as most recently used at that count.

Dry run for capacity 2, sample 1:
- `put(1,1)`, `put(2,2)`: bucket 1 = `[1, 2]`, `minFreq = 1`.
- `get(1)`: returns 1; key 1 moves to bucket 2, bucket 1 = `[2]`.
- `put(3,3)`: full; evict key 2 from bucket 1; bucket 1 = `[3]`.
- `get(2)`: -1. `get(3)`: returns 3; key 3 leaves bucket 1, so bucket 1 is empty and `minFreq` becomes 2; bucket 2 = `[1, 3]`.
- `put(4,4)`: full; evict front key of bucket 2, which is key 1; insert key 4 at count 1.
- `get(1)` = -1, `get(3)` = 3, `get(4)` = 4.

Pseudo-code:
```text
get(k):  absent -> -1; else value, bump count, return
put(k,v): exists -> update value and bump count
          else: if full: pop oldest key in minFreq bucket
                insert k with count 1; minFreq = 1
```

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

| Operation | Time | Space | Reason |
|-----------|------|-------|--------|
| `get` | O(1) average | O(capacity) | Two hash map lookups and one bucket move; no scanning. |
| `put` | O(1) average | O(capacity) | Victim comes from the front of the `minFreq` bucket. |

## 7. Edge Cases & Common Mistakes

- `capacity = 0`: ignore every `put`; `get` always returns -1.
- Updating an existing key must not increase `size` or evict another key.
- Every successful access counts, including `put` on an existing key.
- When the minimum bucket empties, `minFreq` rises by 1; when a new key is inserted, `minFreq` resets to 1.
- Delete the victim from `values`; otherwise `get` can still find a removed key.
- Pop from the front of the bucket for eviction; popping from back would take the newest.
- If a bucket becomes empty after eviction, erase it so no empty lists pile up.
- Values may repeat; counts are tracked per key, not per value.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **LRU cache** - evict by recency only; one doubly linked list is enough.
- **LFU with LRU tie-break** - the design above; oldest key in the smallest-count bucket goes first.
- **LFU with FIFO tie-break** - break ties by insertion time instead of last access time.
- **LFU with aging** - halve all counts every T seconds so old hot keys cool down.
- **TinyLFU** - keep small approximate counters (a counting sketch) and admit only frequent new keys.
- **W-TinyLFU** - add a small LRU window before the frequency filter; used in real caches.
- **Reverse the problem: find the hottest key** - keep a `maxFreq` pointer and read the last key in that bucket.
- **Constraint change: known fixed key set** - store counts in a plain list indexed by key id instead of maps.
- **Weighted LFU** - evict the lowest `count / size` entry when entries have different byte sizes.
- **Persistent LFU** - keep the same maps and write updates to disk on eviction.

## 9. Quick Revision Notes

- Two maps: `key -> {value, freq, iterator}` and `freq -> list of keys`.
- `minFreq` gives the victim bucket in O(1); front of that bucket is the tie-break loser.
- Bump count on both successful `get` and `put` (insert or update).
- Empty min bucket: `minFreq += 1`; new key: `minFreq = 1`.
- List order is the LRU order inside one frequency bucket.

## 10. Interview Tips

- Write the data-structure choice first and say why each map exists; then write the methods.
- Walk the sample aloud, especially the step where `minFreq` moves from 1 to 2 and back to 1.
- State that O(1) is average because of hashing, and that list splice/erase with iterator is O(1).
- Time budget: about 25 minutes; compare LFU with LRU in one sentence at the end.
