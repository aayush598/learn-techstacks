# 80. Shortest Palindrome (KMP)

## 1. Problem (simple words)

You are given a string `s`. You can add characters **only in front** of `s`. You want to make the shortest possible palindrome (a string that reads the same forward and backward).

**Real-life example:** Imagine a word written on paper. You can only tape letters to the left side. You want to use the fewest letters to make the whole word read the same from both ends.

**What we need to return:** The shortest palindrome string formed by adding characters at the front.

**Input/constraints in plain words:**
- `s` is a string.
- You can only add characters at the beginning, not at the end.
- `s` can be empty.

## 2. Sample Input / Output

Example 1
```
Input:  s = "aacecaaa"
Output: "aaacecaaa"
```
Explanation: Add "a" in front.

Example 2
```
Input:  s = "abcd"
Output: "dcbabcd"
```
Explanation: Add "dcb" in front.

## 3. Brute Force Idea

Check the string: is it already a palindrome? If not, remove one character from the end and check again. Keep going until the remaining prefix is a palindrome. Then add the removed characters in reverse order to the front.
This works, but checking palindromes again and again can take $O(n^2)$ time.

## 4. Optimal Approach (step by step)

### The simple idea
We need the longest prefix (starting part) of `s` that is already a palindrome. If we know that length, the rest of the string is what we must mirror to the front.
We use the KMP prefix function (a method that finds where a pattern repeats as prefix and suffix). We build `temp = s + "#" + reverse(s)` and compute prefix values. The last value tells us the longest palindromic prefix length.

### Real-life analogy
Imagine holding a mirror at the front of the word. You want to find how much of the beginning already matches its mirrored form. The unmatched tail at the end is what you need to copy, reverse, and paste at the front.

### Step-by-step procedure
1. **Reverse the string.** Let `rev = reverse(s)`.
2. **Build a combined string.** `temp = s + "#" + rev`. The `#` is a separator that does not appear in the strings and prevents false matches across the boundary.
3. **Build KMP prefix table (LPS array).** For each position, LPS tells the length of longest proper prefix that is also a suffix in that prefix of `temp`.
4. **Read last LPS value.** `palPrefixLen = lps.back()`. This is the length of the longest prefix of `s` that is a palindrome.
5. **Build answer.** Take the part of `rev` that is not matched: `rev.substr(0, n - palPrefixLen)`, then add original `s`.

### Small example: see data change

Example: `s = "aacecaaa"`, `rev = "aaacecaa"`, `temp = "aacecaaa#aaacecaa"`

| Step | Key value | Result | What happened |
|---:|---|---|---|
| 1 | `rev` | `"aaacecaa"` | Reversed the string. |
| 2 | `temp` | `"aacecaaa#aaacecaa"` | Joined with `#` separator. |
| 3 | last LPS | `7` | First 7 chars of `s` already form a palindrome prefix `"aacecaa"`. |
| 4 | missing part | `rev.substr(0, 8-7)="a"` | Only 1 char is missing at front. |
| 5 | answer | `"aaacecaaa"` | Added missing part before `s`. |

Another example: `s = "abcd"`, last LPS is 1 (`"a"`), missing is `"dcb"`, answer `"dcbabcd"`.

### Pseudo-code

```text
if s is empty: return s
rev = reverse(s)
temp = s + "#" + rev
lps = buildKMPPrefixTable(temp)
palPrefixLen = lps[last]
addPart = rev[0 : len(s)-palPrefixLen]
return addPart + s

function buildKMPPrefixTable(pattern):
    lps = array of zeros
    length = 0
    i = 1
    while i < pattern length:
        if pattern[i] == pattern[length]:
            length++
            lps[i] = length
            i++
        else if length != 0:
            length = lps[length-1]
        else:
            lps[i] = 0
            i++
    return lps
```

### Why this is easy to remember
- **Find palindromic prefix, add the rest in front.** The whole problem becomes "how much already matches?"
- **`s + # + reverse(s)` is the trick.** KMP last value gives the match length.
- **`#` is important.** It stops false matches across boundary.
- **KMP table is reusable knowledge.** Same LPS idea appears in string matching problems.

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

| Measure | Value | Simple reason |
|---|---:|---|
| Time | $O(n)$ | Reversing, building temp, and building LPS all take linear time. |
| Space | $O(n)$ | We store `temp` and the LPS array. |

## 7. Edge Cases & Common Mistakes
- **Empty string.** Return empty string.
- **Already a palindrome.** Return same string.
- **Missing separator `#`.** Without it, KMP can match across boundary and give wrong length.
- **Wrong substring length.** Use `n - palPrefixLen` characters from reversed string.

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
- Build `temp = s + "#" + reverse(s)`.
- Last LPS value = longest palindromic prefix length.
- Add missing reverse prefix to front of `s`.
- Do not forget the `#` separator.

## 10. Interview Tips
- Start with brute force $O(n^2)$, then improve to KMP.
- Explain the LPS array in one sentence: longest proper prefix which is also suffix.
- Clearly explain why `#` is needed.
- Walk through a sample where answer is the same string (already palindrome).
