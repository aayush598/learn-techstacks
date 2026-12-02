# 03. Minimum Window Substring

**Difficulty:** Hard | **Pattern:** Sliding Window | **One-line idea:** Grow the right side until all needed characters are covered, then shrink the left side to get the smallest window.

## 1. Problem (simple words)

You are given two strings `s` and `t`. Find the smallest substring of `s` that contains every character of `t`, including repeats. Return that substring, or an empty string if none exists.

- Input: strings `s` and `t`.
- Output: the shortest valid substring of `s`.
- Constraint: lengths up to `10^5`; characters can repeat.
- Note: if `t` has two `a`, the window also needs two `a`.

## 2. Sample Input / Output

Example 1
```
Input:  s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
Explanation: "BANC" contains A, B and C and is shorter than "ADOBECODEBA".
```

Example 2
```
Input:  s = "a", t = "a"
Output: "a"
Explanation: The only character matches exactly.
```

Example 3
```
Input:  s = "aa", t = "aa"
Output: "aa"
Explanation: Both 'a' characters are needed, so the whole string is the answer.
```

## 3. Brute Force Idea

Try every start and end pair, then check whether each substring contains all of `t`. There are O(n^2) substrings and checking each costs O(n), giving O(n^3). Too slow.

## 4. Optimal Approach (step by step)

Pattern: **Sliding Window with two pointers and a need counter**.

Idea:
- Count how many of each character `t` needs in a dictionary `need`.
- Move `right` forward, adding characters to a `window` count.
- Track `formed`: how many required character types already have enough count.
- When `formed == len(need)`, the window is valid. Try to shrink from the left while it stays valid, recording the best length.

Steps:
- Build `need` from `t`.
- Use `left = 0`, `formed = 0`, `best = (inf, 0, 0)`.
- For each `right`, add `s[right]`; if its count in `window` equals `need`, increase `formed`.
- While `formed == len(need)`:
  - Update best if the window is smaller.
  - Remove `s[left]`; if its count drops below needed, decrease `formed`; move `left`.
- Return the best substring.

Dry run on sample 1: extend until `right` reaches C at index 5, valid window "ADOBEC". Shrink left. Later the window "BANC" at the end is the smallest, so output "BANC".

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

string minWindow(const string& s, const string& t) {
    if (s.empty() || t.empty()) return "";

    unordered_map<char, int> need;
    for (char c : t) ++need[c];

    unordered_map<char, int> window;
    int required = static_cast<int>(need.size());
    int formed = 0;
    int left = 0;
    int bestLen = INT_MAX;
    int bestLeft = 0;

    for (int right = 0; right < static_cast<int>(s.size()); ++right) {
        char ch = s[right];
        ++window[ch];
        if (need.count(ch) && window[ch] == need[ch]) {
            ++formed;
        }

        while (formed == required) {
            if (right - left + 1 < bestLen) {
                bestLen = right - left + 1;
                bestLeft = left;
            }

            char leftCh = s[left];
            --window[leftCh];
            if (need.count(leftCh) && window[leftCh] < need[leftCh]) {
                --formed;
            }
            ++left;
        }
    }

    return bestLen == INT_MAX ? "" : s.substr(bestLeft, bestLen);
}

int main() {
    cout << minWindow("ADOBECODEBANC", "ABC") << "\n"; // BANC
    cout << minWindow("a", "a") << "\n";               // a
    cout << minWindow("aa", "aa") << "\n";             // aa
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n + m) | Each pointer moves forward at most n steps. |
| Space | O(n + m) | Counters store character frequencies. |

## 7. Edge Cases & Common Mistakes

- `t` longer than `s`: impossible, return `""`.
- Repeated characters in `t` must be respected using counts, not a set.
- Use `== need[ch]` when increasing `formed`, not `>=`, to avoid double counting.
- Decrease `formed` only when a count falls below the needed amount.
- Characters in `s` that are not in `t` are harmless.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Minimum Window Subsequence** - order matters, not just counts - use DP or two pointers in order.
- **Longest Substring Without Repeating Characters** - shrink when a duplicate appears - window with a set.
- **Longest Substring with At Most K Distinct Characters** - grow and shrink by distinct count.
- **Permutation in String** - fixed window of length `len(t)` - compare counts.
- **Find All Anagrams in a String** - fixed window with count match - collect start indices.
- **Smallest Subarray with Sum >= K** - numeric version - grow right, shrink left.
- **Reverse the problem: smallest window NOT containing t** - find longest window avoiding needed chars - complement logic.
- **Subarrays with K Different Integers** - exactly K via atMost difference.
- **Replace Substring for Balanced String** - shrink a window so outside counts are balanced.

## 9. Quick Revision Notes

- Need map plus window map plus `formed` counter.
- Valid when `formed == len(need)`.
- Record answer, then shrink left to try smaller.
- Handle duplicates with counts.
- Use infinity as the "not found" marker.

## 10. Interview Tips

- Clearly separate "expand" and "contract" phases.
- Explain why `formed` is enough and we do not rescan the maps.
- Mention that both pointers move only forward, giving O(n).
- Test a case with duplicate letters in `t` to show correctness.
