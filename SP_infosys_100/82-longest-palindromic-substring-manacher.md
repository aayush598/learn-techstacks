# 82. Longest Palindromic Substring (Manacher)

**Difficulty:** Hard | **Pattern:** Manacher's Algorithm | **One-line idea:** Expand palindromes around centers in linear time by reusing mirror palindrome information.

## 1. Problem (simple words)

You are given a string `s`. Find the longest substring that reads the same forward and backward.

Input: string `s`, length `n` can be up to `10^4` or `10^5`.
Output: longest palindromic substring. If many answers, any one is fine.

## 2. Sample Input / Output

Example 1
```
Input:  s = "babad"
Output: "bab"
Explanation: "aba" is also correct.
```

Example 2
```
Input:  s = "cbbd"
Output: "bb"
Explanation: Both characters form the longest palindrome.
```

## 3. Brute Force Idea

Try every possible substring and check if it is palindrome. There are O(n^2) substrings and checking each is O(n), total O(n^3).

A better brute force is expand around center: for each center expand left/right while equal. O(n^2) time, O(1) space. Good, but Manacher does O(n).

## 4. Optimal Approach (step by step)

Pattern: **Manacher's Algorithm**.

### Problem with odd/even centers
Palindromes can be odd length ("aba") or even length ("bb"). To handle both uniformly, transform string:
`s = "abba"` -> `t = "^#a#b#b#a#$"`
Add `^` and `$` sentinels to avoid bounds checks. `#` between chars makes every palindrome odd in transformed string.

### Manacher idea (clear explanation)
Maintain:
- `p[i]` = radius of palindrome centered at `i` in transformed string. Actual palindrome length in original string is `p[i]`.
- `center` and `right` = center and right boundary of the rightmost known palindrome.

For each position `i`:
1. `mirror = 2*center - i`.
2. If `i < right`, we can initialize `p[i] = min(right-i, p[mirror])` because mirror side inside current palindrome gives known info.
3. Try to expand beyond that: while `t[i+p[i]+1] == t[i-p[i]-1]`, `p[i]++`.
4. If `i + p[i] > right`, update `center=i, right=i+p[i]`.

This is O(n) because `right` only moves forward.

### Reusable Manacher template

```text
t = '^#' + '#'.join(s) + '#$'
p = [0]*len(t)
center = right = 0
for i in range(1, len(t)-1):
    if i < right: p[i] = min(right-i, p[2*center-i])
    while t[i+p[i]+1] == t[i-p[i]-1]: p[i] += 1
    if i+p[i] > right: center, right = i, i+p[i]
max center gives start=(center-p[center]-1)//2
```

Dry run `"babad"` -> transformed has max radius at center for "bab" or "aba", length 3.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    string longestPalindrome(const string& s) {
        if (s.empty()) return "";

        string t = "^#";
        for (char c : s) {
            t += c;
            t += '#';
        }
        t += '$';

        int n = (int)t.size();
        vector<int> p(n, 0);
        int center = 0, right = 0;

        for (int i = 1; i < n - 1; ++i) {
            int mirror = 2 * center - i;
            if (i < right) p[i] = min(right - i, p[mirror]);

            while (t[i + p[i] + 1] == t[i - p[i] - 1]) ++p[i];

            if (i + p[i] > right) {
                center = i;
                right = i + p[i];
            }
        }

        int maxLen = 0, centerIndex = 0;
        for (int i = 1; i < n - 1; ++i) {
            if (p[i] > maxLen) {
                maxLen = p[i];
                centerIndex = i;
            }
        }

        int start = (centerIndex - maxLen - 1) / 2;
        return s.substr(start, maxLen);
    }
};

int main() {
    Solution sol;
    cout << sol.longestPalindrome("babad") << "\n"; // bab or aba
    cout << sol.longestPalindrome("cbbd") << "\n";  // bb
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n) | Each expansion increases `right`; `right` never moves left. |
| Space | O(n) | Transformed string and radius array. |

## 7. Edge Cases & Common Mistakes

- Empty string: return empty.
- Single char: return that char.
- All same chars: whole string is palindrome.
- Forgetting sentinels `^$` causes bounds bugs.
- Wrong start index conversion: use `(centerIndex-maxLen-1)/2`.
- Not initializing `p[i]` from mirror when inside right boundary.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Longest Palindromic Subsequence** - subsequence, not contiguous - DP O(n^2).
- **Palindromic Substrings count** - count all palindromes - expand center or Manacher sum `(p[i]+1)/2`.
- **Shortest Palindrome** - add chars in front - KMP or rolling hash.
- **Longest Palindrome by concatenating two letters words** - different structure - hash map counting.
- **Check if string can become palindrome** - permutation check - character frequency parity.
- **Longest palindromic substring in stream** - hard/variant - specialized algorithms.
- **Reverse problem: minimum cuts for palindrome partitioning** - split into palindromes - DP + palindrome table.
- **Palindrome with at most k mismatches** - approximate palindrome - expand + mismatch budget.
- **Longest odd/even palindrome only** - constraint change - expand center restricted to one type.

## 9. Quick Revision Notes

- Transform with `#` to unify odd/even cases.
- `p[i]` is radius in transformed string and also original palindrome length.
- Reuse mirror: `p[i]=min(right-i, p[mirror])`.
- `right` boundary moves forward only, giving O(n).

## 10. Interview Tips

- Start with expand-around-center O(n^2), then show Manacher optimization.
- Draw transformed string and mirror example; it makes the idea clear.
- Be careful with index conversion back to original string.
- Time budget: 5 min idea, 8 min code, 2 min edge cases.
