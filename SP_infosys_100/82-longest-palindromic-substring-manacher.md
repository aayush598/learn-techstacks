# 82. Longest Palindromic Substring (Manacher)

**Difficulty:** Hard | **Pattern:** Manacher's Algorithm | **One-line idea:** Reuse mirror palindrome information to find the longest palindrome in one pass.

## 1. Problem (simple words)

We are given a string. We need the longest part inside it that reads the same from left to right and right to left.

**Real-life example:** Words like "level" or "madam" look the same in a mirror. We want the longest mirror-like piece inside the given text.

**What we need to return:** The longest palindromic substring. If there are many, any one is fine.

**Input/constraints in plain words:**
- Input is a string `s`.
- `s` can be thousands of characters long.
- We should avoid checking every substring again and again.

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

Check every possible substring and test if it is a palindrome. That is slow because there are many substrings. A better simple idea is to expand around each center, which is O(n^2). That is okay for small strings, but Manacher's algorithm is faster: O(n).

## 4. Optimal Approach (step by step)

### The simple idea
A palindrome has a mirror. If we already know a big palindrome, the right side can copy information from the left side. Manacher uses this mirror trick so it does not expand from scratch every time. We also add `#` between letters so odd and even palindromes look the same.

### Real-life analogy
Imagine folding a paper exactly at the center of a word. The left and right sides match like a mirror. If you already checked the left fold, you can guess the right fold before checking carefully.

### Step-by-step procedure
1. **Transform the string.** Change `"abba"` to `^#a#b#b#a#$`. The `#` makes every palindrome have an odd center. `^` and `$` are safe guards at ends.
2. **Keep a radius array `p`.** `p[i]` means how far palindrome at center `i` can expand.
3. **Keep current rightmost palindrome.** Store its `center` and `right` boundary.
4. **Use mirror first.** For index `i`, mirror is `2*center - i`. If `i` is inside `right`, start with `p[i] = min(right-i, p[mirror])`.
5. **Expand carefully.** Try to expand more while left and right characters match.
6. **Update rightmost boundary.** If this palindrome goes farther right, update `center` and `right`.
7. **Convert back to original string.** The biggest `p[i]` gives start index `(centerIndex - maxLen - 1) / 2`.

### Small example: see data change

Example: `s = "babad"` becomes `t = ^ # b # a # b # a # d # $`

| Step | i in `t` | Char | Mirror used? | Radius `p[i]` after expand | What happened |
|------|----------|------|--------------|----------------------------|---------------|
| 1 | 2 | b | No | 1 | "b" palindrome |
| 2 | 4 | a | No | 1 | "a" palindrome |
| 3 | 6 | b | Yes/inside right | 3 | Found "bab" in transformed form |
| 4 | 8 | a | Yes | 3 | Found "aba" in transformed form |
| 5 | 10 | d | Yes/limited | 1 | "d" palindrome |

Best radius is 3, so original palindrome length is 3: `"bab"` or `"aba"`.

### Pseudo-code

```text
function longestPalindrome(s):
    t = "^#" + join each char with "#" + "#$"
    p = array filled with 0
    center = 0, right = 0

    for i from 1 to end-1:
        mirror = 2*center - i
        if i < right:
            p[i] = min(right-i, p[mirror])

        while t[i + p[i] + 1] == t[i - p[i] - 1]:
            p[i] = p[i] + 1

        if i + p[i] > right:
            center = i
            right = i + p[i]

    find i with maximum p[i]
    start = (bestCenter - bestLen - 1) / 2
    return s[start ... start+bestLen-1]
```

### Why this is easy to remember

- **Add `#`** so odd/even cases become one case.
- **Mirror first, expand second.** Do not redo known work.
- **`right` only moves forward.** That is why it is fast.
- **`p[i]` is the original palindrome length.** Nice shortcut.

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

| Measure | Value | Plain-language reason |
|---------|-------|-----------------------|
| Time | O(n) | The right boundary moves forward and never goes back, so expansions are limited. |
| Space | O(n) | We store transformed string and radius array. |

## 7. Edge Cases & Common Mistakes

- **Empty string:** return `""`.
- **Single character:** return that character.
- **Even palindromes like "bb":** transform with `#` handles them.
- **Missing sentinels `^$`:** can cause out-of-bounds checks.
- **Wrong index conversion:** use `(centerIndex - maxLen - 1) / 2`.
- **Forgetting mirror initialization:** makes code slower or wrong.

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

- Transform string with `#` to handle odd/even together.
- `p[i]` tells palindrome radius in transformed string.
- Use mirror value when inside right boundary.
- Convert best center back to original index.

## 10. Interview Tips

- First mention simple center expansion O(n^2), then Manacher as O(n) improvement.
- Draw transformed string; it makes the logic visible.
- Say clearly what `center`, `right`, and `p[i]` mean.
- Test with `"babad"` and `"cbbd"`.
