# 80. Shortest Palindrome (KMP)

**Difficulty:** Hard | **Pattern:** KMP Prefix Function | **One-line idea:** Build `s + '#' + reverse(s)` and use KMP prefix array to find longest palindromic prefix.

## 1. Problem (simple words)

You are given a string `s`. You can add characters only in front of `s`.
Return the shortest palindrome you can make.

Input: string `s`. Output: shortest palindromic string formed by adding chars at front.

## 2. Sample Input / Output

Example 1
```
Input:  s = "aacecaaa"
Output: "aaacecaaa"
Explanation: Add "a" in front to make the whole string a palindrome.
```

Example 2
```
Input:  s = "abcd"
Output: "dcbabcd"
Explanation: Add "dcb" in front. You cannot do shorter than 3 added chars.
```

## 3. Brute Force Idea

Try removing characters from the end until the prefix becomes a palindrome.
For string of length `n`, checking palindrome is O(n), and we may try many prefixes: worst O(n^2).

## 4. Optimal Approach (step by step)

Pattern: **KMP (Knuth-Morris-Pratt) prefix function / LPS array**.

### KMP prefix function
For a string `p`, `lps[i]` is the length of the longest proper prefix of `p[0..i]` that is also a suffix of `p[0..i]`.

How to compute:
- `lps[0]=0`, `len_pref=0`.
- For each `i` from 1:
  - while mismatch and `len_pref>0`, set `len_pref = lps[len_pref-1]`.
  - if match, `len_pref++`.
  - `lps[i]=len_pref`.

### How it solves Shortest Palindrome
We want longest prefix of `s` that is a palindrome.
Let `rev = reverse(s)`. Build:
`temp = s + "#" + rev`

The KMP prefix value at last index of `temp` tells how much of `s` prefix matches `rev` suffix. That equals the longest palindromic prefix length of `s`.

Answer = `rev.substr(0, n - pal_prefix_len) + s`.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    string shortestPalindrome(string s) {
        if (s.empty()) return s;
        string rev = s;
        reverse(rev.begin(), rev.end());
        string temp = s + "#" + rev;

        vector<int> lps = buildLPS(temp);
        int palPrefixLen = lps.back();
        string addPart = rev.substr(0, (int)s.size() - palPrefixLen);
        return addPart + s;
    }

private:
    vector<int> buildLPS(const string& pattern) {
        int m = (int)pattern.size();
        vector<int> lps(m, 0);
        int length = 0; // length of current matched prefix
        int i = 1;
        while (i < m) {
            if (pattern[i] == pattern[length]) {
                ++length;
                lps[i] = length;
                ++i;
            } else if (length != 0) {
                length = lps[length - 1];
            } else {
                lps[i] = 0;
                ++i;
            }
        }
        return lps;
    }
};

int main() {
    Solution sol;

    cout << sol.shortestPalindrome("aacecaaa") << "\n"; // aaacecaaa
    cout << sol.shortestPalindrome("abcd") << "\n";     // dcbabcd

    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n) | Building reverse, temp string, and KMP LPS are linear. |
| Space | O(n) | Temp string and LPS array. |

## 7. Edge Cases & Common Mistakes

- Empty string: return empty string.
- Already a palindrome: return same string.
- Missing `#` separator: can cause false matches across boundary.
- Off-by-one when taking `rev.substr(0, n-pal_prefix_len)`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Longest Happy Prefix (KMP)** - longest proper prefix also suffix - directly return `s[:lps[-1]]`.
- **Implement strStr / KMP search** - find pattern in text - KMP LPS avoids rechecking.
- **Repeated Substring Pattern** - string made by repeating substring - use LPS length property.
- **Shortest Palindrome by adding at end** - reverse problem - apply same trick on `reverse(s)`.
- **Palindrome Pairs** - many words form palindrome pairs - Trie or hash of prefixes/suffixes.
- **Longest Palindromic Prefix** - just the prefix length - same `temp=s+'#'+rev` result.
- **Minimum chars to make palindrome (front or end allowed)** - choose cheaper side - run both directions.
- **String rotation check** - is B rotation of A - KMP on `A+A`.
- **Z-algorithm alternative** - same problem solvable by Z on `s+'#'+rev` - compare prefix matches.

## 9. Quick Revision Notes

- KMP LPS: longest proper prefix == suffix for each prefix.
- Shortest Palindrome template: `temp=s+'#'+reverse(s)`, answer adds missing reverse prefix.
- `pal_prefix_len = lps.back()`.
- Separator `#` is mandatory.

## 10. Interview Tips

- First explain brute force O(n^2), then motivate KMP.
- Write LPS clearly; interviewers care about the while-loop fallback.
- Mention KMP template is reusable for pattern matching too.
- Time budget: 4 min explain LPS, 6 min solve problem, 3 min code.
