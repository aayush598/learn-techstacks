# 81. Longest Duplicate Substring (Rolling Hash)

**Difficulty:** Hard | **Pattern:** Binary Search + Rolling Hash (Rabin-Karp) | **One-line idea:** Binary search length and use rolling hash to check if any substring of that length repeats.

## 1. Problem (simple words)

You are given a string `s`. Find the longest substring that appears at least twice.
The two occurrences may overlap.

Input: string `s`, length `n` can be up to `3*10^4`.
Output: the longest duplicate substring. If none, return `""`.

## 2. Sample Input / Output

Example 1
```
Input:  s = "banana"
Output: "ana"
Explanation: "ana" appears at index 1 and index 3.
```

Example 2
```
Input:  s = "abcd"
Output: ""
Explanation: No substring appears twice.
```

## 3. Brute Force Idea

Check all pairs of substrings and compare. There are O(n^2) substrings and comparison can be O(n): too slow.

Another brute force: for each length, store all substrings in a set. Storing strings costs memory/time. Worst case O(n^3) or heavy O(n^2) with big constants.

## 4. Optimal Approach (step by step)

Pattern: **Binary Search on answer length + Rolling Hash**.

### Why binary search?
If a duplicate substring of length `L` exists, then duplicates of smaller lengths also exist.
If length `L` does not exist, larger lengths also do not exist. This monotonic property means binary search.

### Rolling hash (clear explanation)
A rolling hash converts a string window into a number so we can compare windows quickly.
Treat string as base-`B` number:
`H = (c1*B^(L-1) + c2*B^(L-2) + ... + cL) mod M`

When window slides right by 1 (remove left char `out`, add right char `in`):
`H_new = ((H - out*B^(L-1)) * B + in) mod M`

This update is O(1). We keep a set of seen hashes for fixed length `L`. If hash repeats, we found a duplicate candidate.

To reduce collision chance, use a large modulus (or two moduli). Here we use one large modulus and also verify by storing start index if needed; for interview, mention double hash.

### Reusable rolling hash template

```text
base, mod = 911382323, 2^61-1 (or big prime)
powB[L] = base^L mod mod
hash of first window
for each slide: hash = (hash*base - out*powB[L] + in) mod mod
```

Dry run `banana`, length 3:
windows hashes for "ban","ana","nan","ana" -> "ana" seen again, duplicate exists.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    string longestDupSubstring(const string& s) {
        int n = (int)s.size();
        if (n < 2) return "";

        vector<int> nums(n);
        for (int i = 0; i < n; ++i) nums[i] = s[i] - 'a' + 1;

        const unsigned long long base = 1315423911ULL;
        vector<unsigned long long> powB(n + 1, 1);
        for (int i = 1; i <= n; ++i) powB[i] = powB[i - 1] * base;

        auto dupOfLength = [&](int L) -> int {
            if (L == 0) return 0;
            unsigned long long h = 0;
            for (int i = 0; i < L; ++i) h = h * base + nums[i];

            unordered_map<unsigned long long, vector<int>> seen;
            seen.reserve(n - L + 1);
            seen[h].push_back(0);

            for (int i = 1; i + L <= n; ++i) {
                h = h * base - (unsigned long long)nums[i - 1] * powB[L] + nums[i + L - 1];
                auto it = seen.find(h);
                if (it != seen.end()) {
                    for (int j : it->second) {
                        if (s.compare(j, L, s, i, L) == 0) return i;
                    }
                    it->second.push_back(i);
                } else {
                    seen[h].push_back(i);
                }
            }
            return -1;
        };

        int lo = 1, hi = n - 1, start = -1, bestLen = 0;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            int pos = dupOfLength(mid);
            if (pos != -1) {
                start = pos;
                bestLen = mid;
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
        return start == -1 ? string("") : s.substr(start, bestLen);
    }
};

int main() {
    Solution sol;
    cout << sol.longestDupSubstring("banana") << "\n"; // ana
    cout << sol.longestDupSubstring("abcd") << "\n";   // empty line
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n log n) average | Binary search over length; each check rolls hash over string. Verification is rare with good hash. |
| Space | O(n) | Hash table of seen windows for current length and power array. |

## 7. Edge Cases & Common Mistakes

- No duplicate: return empty string.
- Overlapping duplicates like `"aaaa"` -> `"aaa"`.
- Hash collision: verify actual strings when hashes match.
- Modulo with negative numbers: in C++, prefer unsigned arithmetic or fix negatives carefully.
- Off-by-one in window rolling indices.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Longest Repeating Substring (no overlap variant)** - require non-overlapping - add index distance check.
- **Repeated DNA Sequences** - fixed length 10 - rolling hash or simple set.
- **Distinct Echo Substrings** - substring equals two consecutive copies - rolling hash + divide checks.
- **Longest Common Substring of two strings** - different problem - binary search + hash on both strings.
- **Shortest Duplicate Substring** - reverse objective - check lengths upward from 1.
- **Plagiarism / substring match** - find copied chunk - rolling hash fingerprints.
- **String matching (Rabin-Karp)** - find pattern in text - same rolling hash idea.
- **Maximum length repeated k times** - at least k occurrences - count hash frequencies.
- **Suffix array solution** - alternative for same problem - build SA + LCP, take max LCP.

## 9. Quick Revision Notes

- Monotonic property: if length L duplicates, L-1 also duplicates.
- Rolling hash update: remove left, multiply base, add right.
- Always consider hash collision; verify on match.
- Binary search + fixed-length check is a strong pattern.

## 10. Interview Tips

- Start with binary search monotonicity; it is the key insight.
- Explain rolling hash formula on a small window.
- Mention collision handling (double hash or verify).
- Time budget: 5 min approach, 8 min code, 2 min complexity.
