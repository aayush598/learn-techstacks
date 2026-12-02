# 81. Longest Duplicate Substring (Rolling Hash)

**Difficulty:** Hard | **Pattern:** Binary Search + Rolling Hash (Rabin-Karp) | **One-line idea:** Guess a length, then quickly check if any same-length piece appears twice.

## 1. Problem (simple words)

We are given a text string. We want the longest piece of text that appears at least two times in it. The two copies can overlap.

**Real-life example:** Imagine a song lyric where the same phrase "na na na" appears again later. We want the longest repeated phrase.

**What we need to return:** The longest repeated substring. If nothing repeats, return an empty string `""`.

**Input/constraints in plain words:**
- Input is a string `s`.
- `s` can be long (up to about `30,000` characters in common versions).
- We need a fast way, because checking every possible piece is too slow.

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

Try every possible piece of the string and compare it with every other piece. This checks too many pairs. Another simple idea is to store every substring in a set, but storing many strings takes a lot of time and memory. That is why brute force is too slow for long strings.

## 4. Optimal Approach (step by step)

### The simple idea
If a repeated piece of length 5 exists, then a repeated piece of length 4 also exists (just take first 4 letters). If length 5 does not exist, length 6 also cannot exist. This yes/no behavior lets us do binary search on length. For a fixed length, we use a rolling hash (a number fingerprint of a text window) to compare windows quickly.

### Real-life analogy
Think of sliding a small photo frame over a long sentence. Instead of comparing all letters every time, you give each frame view a quick fingerprint number. If two fingerprints match, you found a possible repeated photo.

### Step-by-step procedure
1. **Turn letters into numbers.** This makes math on the string easy. For example, `a` can become 1, `b` becomes 2.
2. **Binary search the length.** Pick a middle length `mid`. Ask: "Is there any repeated substring of length `mid`?"
3. **Check one fixed length with rolling hash.** Compute a fingerprint for the first window of length `mid`. Store it in a table.
4. **Slide the window by 1.** Remove the left letter's effect, shift the hash, and add the new right letter. This takes constant time.
5. **If fingerprint repeats, verify.** Two different texts can rarely get same fingerprint (collision). So compare actual characters to be safe.
6. **Move binary search.** If found, remember it and try longer. If not found, try shorter.
7. **Return the best found substring.**

### Small example: see data change

Example: `s = "banana"`, checking length `L = 3`

| Step | Window (index) | Text | Hash/fingerprint seen before? | What happened |
|------|----------------|------|-------------------------------|---------------|
| 1 | 0..2 | "ban" | No | Store "ban" fingerprint |
| 2 | 1..3 | "ana" | No | Store "ana" fingerprint |
| 3 | 2..4 | "nan" | No | Store "nan" fingerprint |
| 4 | 3..5 | "ana" | Yes | Same as step 2, verify text: match! Duplicate length 3 exists |

Binary search will then try length 4. No duplicate of length 4 exists, so answer stays `"ana"`.

### Pseudo-code

```text
function longestDuplicate(s):
    answer = ""
    low = 1, high = length(s)-1

    while low <= high:
        mid = (low + high) / 2
        pos = findDuplicateOfLength(s, mid)

        if pos found:
            answer = s[pos ... pos+mid-1]
            low = mid + 1        # try longer
        else:
            high = mid - 1       # try shorter

    return answer

function findDuplicateOfLength(s, L):
    make hash of first L letters
    store hash -> [starting positions]

    for each next window:
        update hash by removing left letter and adding right letter
        if hash seen before:
            compare actual strings to be safe
            if same, return current start
        store hash
    return not found
```

### Why this is easy to remember

- **Binary search the answer length:** "Can we do length L?" gives yes/no.
- **Rolling hash = sliding fingerprint:** update window in one step.
- **Same fingerprint is not enough:** verify real text to avoid collision mistakes.
- **Found means go longer, not found means go shorter.**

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

| Measure | Value | Plain-language reason |
|---------|-------|-----------------------|
| Time | O(n log n) average | Binary search tries about `log n` lengths, and each length check slides over the string once. |
| Space | O(n) | We store hash table entries for current windows and powers of base. |

## 7. Edge Cases & Common Mistakes

- **No repeat at all:** `"abcd"` should return `""`.
- **Overlapping repeats:** `"aaaa"` gives `"aaa"`, not `"aa"`.
- **Hash collision:** same fingerprint can rarely come from different text; always verify actual string on match.
- **Window update bug:** be careful with removing old left character and adding new right character.
- **Off-by-one:** check window bounds `i + L <= n`.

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

- Binary search works because "possible at length L" is monotonic.
- Rolling hash gives quick window comparison.
- On hash match, verify actual characters.
- If duplicate found, try longer; else try shorter.

## 10. Interview Tips

- Start by saying brute force is too slow for long strings.
- Explain the monotonic property clearly before binary search.
- Draw one sliding window and show hash update.
- Mention collision handling; it shows careful thinking.
