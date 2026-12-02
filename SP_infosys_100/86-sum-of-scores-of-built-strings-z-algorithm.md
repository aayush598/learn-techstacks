# 86. Sum of Scores of Built Strings (Z-algorithm)

**Difficulty:** Hard | **Pattern:** Z-Algorithm | **One-line idea:** Z-array tells how much each suffix matches the beginning of the string; add them up.

## 1. Problem (simple words)

We are given a string `s`. Imagine building the same string by adding characters one by one in front. The score of a built string is how many starting characters it shares with the final string `s`. We need the sum of scores for all built strings.

**Real-life example:** Think of typing a word from right to left, but after each step you compare what you have with the final correct word from the beginning. The more it matches at the start, the higher the score.

**What we need to return:** One number: total sum of all those matching-prefix scores.

**Input/constraints in plain words:**
- Input is a string `s`.
- `s` can be long (up to `10^5` characters).
- Comparing every suffix with the prefix by hand is too slow.

## 2. Sample Input / Output

Example 1
```
Input:  s = "babab"
Output: 9
Explanation: Scores for suffixes "babab","abab","bab","ab","b" are 5,0,3,0,1. Sum = 9.
```

Example 2
```
Input:  s = "azbazbzaz"
Output: 14
Explanation: Matching-prefix lengths of suffixes sum to 14.
```

## 3. Brute Force Idea

For every starting position `i`, compare `s[i...]` with `s[0...]` character by character until they differ. Add that count. This is easy to understand, but in worst case (all same letters) it becomes O(n^2), which is too slow for large strings.

## 4. Optimal Approach (step by step)

### The simple idea
Z-algorithm builds an array `z` where `z[i]` means: "how many characters starting at `i` match the start of the string?" Once we have this, the answer is `n + sum(z[1]...z[n-1])`. We add `n` because the whole string matches itself completely.

### Real-life analogy
Imagine two identical rulers. You slide the second ruler to the right. At each slide position, you want to know how many marks match from the start. Instead of checking from zero every time, you remember a previous matching window and reuse it.

### Step-by-step procedure
1. **Create Z array.** `z[0] = 0` by convention. Other `z[i]` will store match length.
2. **Keep a match window `[l, r]`.** This means `s[l...r]` matches the prefix `s[0...r-l]`. `r` is the farthest right we reached.
3. **For each index `i`:** if `i` is outside `[l,r]`, compare from scratch. If inside, reuse mirror value `z[i-l]` as a starting point.
4. **Extend if possible.** While characters match, increase `z[i]`.
5. **Update window.** If `i + z[i] - 1` goes past `r`, move `[l,r]` to this new window.
6. **Compute answer.** Sum all `z[i]` for `i > 0` and add `n`.

### Small example: see data change

Example: `s = "babab"` (indexes 0..4)

| Step | i | Char at i | `[l,r]` before | `z[i]` | `[l,r]` after | What happened |
|------|---|-----------|----------------|--------|---------------|---------------|
| 1 | 1 | a | [0,0] | 0 | [0,0] | 'a' != 'b', no match |
| 2 | 2 | b | [0,0] | 3 | [2,4] | "bab" matches prefix "bab" |
| 3 | 3 | a | [2,4] | 0 | [2,4] | reuse info, 'a' != 'b' |
| 4 | 4 | b | [2,4] | 1 | [2,4] | 'b' matches 'b', next differs |

`z = [0,0,3,0,1]`. Answer = `5 + (0+3+0+1) = 9`.

### Pseudo-code

```text
function zArray(s):
    n = length(s)
    z = array of n zeros
    l = 0, r = 0

    for i from 1 to n-1:
        if i <= r:
            z[i] = min(r-i+1, z[i-l])
        while i + z[i] < n and s[z[i]] == s[i+z[i]]:
            z[i]++
        if i + z[i] - 1 > r:
            l = i
            r = i + z[i] - 1
    return z

function sumScores(s):
    z = zArray(s)
    return length(s) + sum(z[1...end])
```

### Why this is easy to remember

- **`z[i]` = prefix match length at i.** That is the score.
- **`[l,r]` is the memory window.** It avoids rechecking.
- **Right boundary never moves back.** This gives O(n).
- **Add `n` for the full string.** Don't forget the whole string itself.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<int> zArray(const string& s) {
        int n = (int)s.size();
        vector<int> z(n, 0);
        int l = 0, r = 0;
        for (int i = 1; i < n; ++i) {
            if (i <= r) z[i] = min(r - i + 1, z[i - l]);
            while (i + z[i] < n && s[z[i]] == s[i + z[i]]) ++z[i];
            if (i + z[i] - 1 > r) {
                l = i;
                r = i + z[i] - 1;
            }
        }
        return z;
    }

    long long sumScores(const string& s) {
        int n = (int)s.size();
        vector<int> z = zArray(s);
        long long ans = n;
        for (int i = 1; i < n; ++i) ans += z[i];
        return ans;
    }
};

int main() {
    Solution sol;
    cout << sol.sumScores("babab") << "\n";     // 9
    cout << sol.sumScores("azbazbzaz") << "\n"; // 14
    return 0;
}
```

## 6. Complexity

| Measure | Value | Plain-language reason |
|---------|-------|-----------------------|
| Time | O(n) | The right boundary `r` only moves forward, so total comparisons are limited. |
| Space | O(n) | We store the Z array. |

## 7. Edge Cases & Common Mistakes

- **Empty string:** return 0.
- **All same letters:** `"aaaa"` gives `4+3+2+1=10`.
- **Forgetting to add `n`:** the full string itself is a valid score.
- **Window update:** when you extend beyond `r`, set `l = i`.
- **Off-by-one:** use `i <= r` and `i + z[i] - 1 > r` carefully.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Longest Happy Prefix** - longest proper prefix also suffix - Z or KMP; can scan Z where `i+z[i]==n`.
- **Pattern searching with Z** - find pattern in text - build `pattern + '$' + text`, Z values equal pattern length.
- **Number of occurrences of each prefix** - prefix frequency - Z-array + suffix contribution counting.
- **Minimum characters to add at front for palindrome** - can use KMP; Z also works on `s+'#'+rev`.
- **Longest common prefix of suffixes** - same as Z definition.
- **String compression / period** - smallest period - Z/LPS properties.
- **Reverse problem: count mismatches instead of matches** - LCP to first mismatch - compare while equal or use Z for exact match.
- **LCP queries between arbitrary suffixes** - harder - suffix array + LCP + RMQ.
- **Compare substrings lexicographically** - different - hashing or suffix structures.

## 9. Quick Revision Notes

- `z[i]` = how many chars at `i` match the prefix.
- Keep window `[l,r]` to reuse old work.
- Answer for this problem: `n + sum(z[1:])`.
- Z-algorithm runs in O(n).

## 10. Interview Tips

- Define Z-array with one example before coding.
- Explain why `r` never moves backward.
- Mention this is similar to prefix-function/KMP family.
- Check with `"babab"` to be confident.
