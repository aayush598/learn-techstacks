# 13. Count Subarrays with XOR equal to K

**Difficulty:** Medium | **Pattern:** Prefix XOR + Hash Map | **One-line idea:** Remember how many times each previous XOR value appeared, then use `current ^ k` to count matches.

## 1. Problem (simple words)

We have a list of numbers and a number `k`. We want to count how many continuous groups have XOR equal to `k`.

**Real-life example:** Think of XOR like a special light-switch pattern. Each number flips some switches. You want how many continuous stretches end in exactly pattern `k`.

**What we need to return:** The number of subarrays whose XOR is exactly `k`.

**Input/constraints in plain words:**
- `arr` is the list of non-negative integers.
- `k` is the target XOR value.
- Array can be large (`10^5`).
- Count can be large, so use 64-bit integer in C++.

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

Try every start and end. Compute XOR for each group and count if it equals `k`. This checks `O(n^2)` groups, which is too slow for big arrays.

## 4. Optimal Approach (step by step)

### The simple idea

XOR has a nice property: if you know XOR from start to `j` and start to `i-1`, you can get XOR of `i..j`. We keep a hash map (a fast lookup table) that stores how many times each prefix XOR value has appeared. For current prefix XOR `cur`, the needed previous prefix is `cur ^ k`.

### Real-life analogy

Imagine you keep receipts of your switch-pattern after every step. To get pattern `k` in the latest stretch, you look for an older receipt that combines with current receipt to make `k`.

### Step-by-step procedure

1. **Start map with zero.** Set `freq[0] = 1`. This means "before array starts, XOR is 0" and helps count groups starting at index 0.
2. **Keep current prefix XOR.** Start `cur = 0`, `ans = 0`.
3. **Process each number.** Do `cur = cur ^ x`.
4. **Find needed previous XOR.** We want old prefix `p` where `cur ^ p = k`. That means `p = cur ^ k`. Add `freq[p]` to answer.
5. **Store current XOR.** Increase `freq[cur]` by 1.
6. **Return answer.** After all numbers, `ans` is total count.

### Small example: see data change

Example 1: `arr = [4,2,2,6,4], k = 6`

| Step | x | cur = cur^x | need = cur^k | Added to ans | ans | freq after |
|------|---|-------------|--------------|--------------|-----|------------|
| start | - | 0 | - | - | 0 | {0:1} |
| 1 | 4 | 4 | 2 | 0 | 0 | {0:1,4:1} |
| 2 | 2 | 6 | 0 | 1 | 1 | {0:1,4:1,6:1} |
| 3 | 2 | 4 | 2 | 0 | 1 | {0:1,4:2,6:1} |
| 4 | 6 | 2 | 4 | 2 | 3 | {0:1,4:2,6:1,2:1} |
| 5 | 4 | 6 | 0 | 1 | 4 | {0:1,4:2,6:2,2:1} |

Answer is `4`.

### Pseudo-code

```text
freq = empty map
freq[0] = 1
cur = 0
ans = 0

for each number x in arr:
    cur = cur XOR x
    need = cur XOR k
    ans = ans + freq[need] (0 if missing)
    freq[cur] = freq[cur] + 1

return ans
```

### Why this is easy to remember

- Prefix XOR works like prefix sum, but with XOR.
- Formula: need old prefix = `cur ^ k`.
- Map stores counts, not just yes/no.
- Always start with `freq[0]=1`.
- Add answer before adding current prefix.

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

| Time | Space | Why |
|------|-------|-----|
| O(n) | O(n) | We scan the array once. The map stores prefix XOR counts for seen prefixes. |

## 7. Edge Cases & Common Mistakes

- Forgetting `freq[0]=1` misses subarrays starting at index 0.
- `k=0` is valid and common.
- Use counts in map, not just presence.
- Use `long long` for answer.
- Do not confuse XOR with normal sum.
- Update answer before inserting current prefix? Here either is fine for this exact formula because we look for previous prefixes `cur^k`; inserting current after is clear.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Subarray Sum Equals K** - same idea with sum instead of XOR.
- **Count Subarrays with XOR Zero** - set `k=0`.
- **Count Subarrays with XOR Not Equal to K** - total minus equal.
- **Maximum XOR Subarray** - maximize instead of count, use trie.
- **Maximum XOR of Two Numbers** - pair problem, trie or bit set.
- **Range XOR Query** - precompute prefix XOR.
- **Count Subarrays with Sum Divisible by K** - use remainder map.
- **Count Subarrays with XOR at Most K** - harder, trie with counts.
- **Subarrays with K Different Integers** - sliding window, different pattern.
- **Count Pairs with XOR in Range** - trie/counting.

## 9. Quick Revision Notes

- `cur` is prefix XOR.
- Need previous prefix `cur ^ k`.
- Map stores frequency of prefix XORs.
- Start with `freq[0]=1`.
- Add to answer, then update map.
- Works in one pass.

## 10. Interview Tips

- Say the XOR property: `a ^ a = 0`.
- Derive `need = cur ^ k` on paper.
- Mention 64-bit answer.
- Test `k=0` and repeated numbers.
