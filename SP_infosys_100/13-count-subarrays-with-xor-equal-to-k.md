# 13. Count Subarrays with XOR equal to K

**Difficulty:** Medium | **Pattern:** Prefix XOR + Hash Map | **One-line idea:** Store how many times each prefix XOR has appeared, then look for `current ^ k`.

## 1. Problem (simple words)

You are given an array of non-negative integers and an integer `k`.
Count how many **contiguous subarrays** have XOR exactly equal to `k`.

Input: `arr` and `k`.
Output: one integer, the number of valid subarrays.

Constraints: `1 <= n <= 10^5`, `0 <= arr[i] < 2^30`, `0 <= k < 2^30`.
The count can be large, so use a 64-bit number in C++ (`long long`).

## 2. Sample Input / Output

Example 1:
```
Input: arr = [4, 2, 2, 6, 4], k = 6
Output: 4
Explanation: The valid subarrays are [4,2], [4,2,2,6], [2,2,6], and [6].
```

Example 2:
```
Input: arr = [5, 6, 7, 8, 9], k = 5
Output: 2
Explanation: The valid subarrays are [5] and the whole array [5,6,7,8,9].
```

Example 3:
```
Input: arr = [1, 1, 1], k = 0
Output: 2
Explanation: The subarrays [1,1] at positions (0,1) and (1,2) both give XOR 0.
```

## 3. Brute Force Idea

For every start `i`, XOR all elements up to every end `j` and count matches.
This checks `O(n^2)` subarrays, so time is `O(n^2)` and space is `O(1)`.
It is too slow for `n = 10^5`.

## 4. Optimal Approach (step by step)

Name: **Prefix XOR + Hash Map**.

Let `P[i]` be the XOR of the first `i` elements, with `P[0] = 0`.
The XOR of subarray `i..j` is `P[j+1] ^ P[i]`.
We want `P[j+1] ^ P[i] = k`, which means `P[i] = P[j+1] ^ k`.

So while scanning, keep a map `freq` of how many times each prefix XOR appeared.
For each new prefix `cur`:

- The number of previous prefixes equal to `cur ^ k` is the number of valid
  subarrays ending here.
- Add that count to the answer.
- Increase `freq[cur]` by one.

Start with `freq = {0: 1}` so a subarray starting at index `0` is counted.

Dry run on sample 1, `arr = [4, 2, 2, 6, 4]`, `k = 6`:

| Element | cur | Need `cur^k` | Added | Answer | freq after |
|---------|-----|--------------|-------|--------|------------|
| start | 0 | - | - | 0 | {0:1} |
| 4 | 4 | 2 | 0 | 0 | {0:1,4:1} |
| 2 | 6 | 0 | 1 | 1 | {0:1,4:1,6:1} |
| 2 | 4 | 2 | 0 | 1 | {0:1,4:2,6:1} |
| 6 | 2 | 4 | 2 | 3 | {0:1,4:2,6:1,2:1} |
| 4 | 6 | 0 | 1 | 4 | {0:1,4:2,6:2,2:1} |

Answer `4`.

Pseudo-code:
```
freq = {0: 1}
cur = 0
ans = 0
for x in arr:
    cur ^= x
    ans += freq.get(cur ^ k, 0)
    freq[cur] = freq.get(cur, 0) + 1
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

long long countSubarraysXorK(const vector<int>& arr, int k) {
    unordered_map<int, long long> freq;
    freq[0] = 1;
    int cur = 0;
    long long ans = 0;

    for (int x : arr) {
        cur ^= x;
        int need = cur ^ k;
        if (freq.count(need)) ans += freq[need];
        ++freq[cur];
    }

    return ans;
}

int main() {
    cout << countSubarraysXorK({4, 2, 2, 6, 4}, 6) << "\n"; // 4
    cout << countSubarraysXorK({5, 6, 7, 8, 9}, 5) << "\n"; // 2
    cout << countSubarraysXorK({1, 1, 1}, 0) << "\n";       // 2
    return 0;
}
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n) | O(n) | One pass; the map holds at most `n + 1` distinct prefix XOR values. |

## 7. Edge Cases & Common Mistakes

- Forgetting `{0: 1}` loses subarrays that start at index `0`.
- `k = 0` means equal prefix XORs; the same map handles it.
- Duplicate prefix XORs must be counted, so store frequencies, not a set.
- XOR is its own inverse: `a ^ b ^ b = a`; use this to remember the formula.
- Very large counts need a 64-bit type in C++ and Java.
- Empty array should return `0`.
- Do not confuse XOR with sum; the update is `cur ^= x`, not `cur += x`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Subarray Sum Equals K** - change XOR to addition - use prefix sums and a frequency map.
- **Count Subarrays with XOR Zero** - set `k = 0` - same code, look for equal prefix XORs.
- **Count Subarrays with XOR Not Equal to K** - reverse the problem - total subarrays minus the equal count.
- **Maximum XOR Subarray** - maximise instead of count - use a binary trie on prefixes.
- **Maximum XOR of Two Numbers** - no subarray needed - greedy bit building with a hash set or trie.
- **Range XOR Query** - answer many queries - precompute prefix XOR and return `P[r] ^ P[l-1]`.
- **Count Subarrays with Sum Divisible by K** - divisibility condition - store prefix sums modulo `k`.
- **Count Subarrays with XOR at Most K** - constraint change - needs a trie with bit counting, harder.
- **Subarrays with K Different Integers** - sliding window cousin - count at most `k` minus at most `k-1`.
- **Count Pairs with XOR in Range** - pair version - trie or divide and conquer.

## 9. Quick Revision Notes

- `prefix_xor[i]` = XOR of first `i` items, start with `0`.
- Subarray XOR `i..j` = `P[j] ^ P[i-1]`.
- Need previous prefix `cur ^ k`.
- Map stores frequencies, initialized with `{0: 1}`.
- Add before inserting the current prefix.
- XOR is associative and self-inverse.

## 10. Interview Tips

- Derive the formula `P[i] = P[j] ^ k` on the board; this shows real understanding.
- Say why a hash map of frequencies is needed instead of a set.
- Mention the 64-bit count requirement.
- Test `k = 0` and a single-element array to catch the initialization bug.
