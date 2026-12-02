# 86. Sum of Scores of Built Strings (Z-algorithm)

**Difficulty:** Hard | **Pattern:** Z-Algorithm | **One-line idea:** Z-array gives longest common prefix with string start at every index; sum all Z values plus n.

## 1. Problem (simple words)

You build a string `s` of length `n` by adding characters one by one to the front.
Let `s_i` be the string after `i` steps. The final string is `s_n = s`.

The score of `s_i` is the length of the longest common prefix between `s_i` and `s_n`.
Return the sum of scores for all `s_i` (`i=1` to `n`).

This is the same as: for every suffix of `s`, count how many starting chars match prefix of `s`, then sum.

Input: string `s`. Output: integer sum.
Constraints: `n` can be up to `10^5`.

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

For each suffix starting at `i`, compare character by character with prefix from index 0 until mismatch. Add match length.

Worst case all same characters: O(n^2). Too slow for `n=10^5`.

## 4. Optimal Approach (step by step)

Pattern: **Z-algorithm**.

### Z-array (clear explanation)
For string `s`, `z[i]` is the length of the longest substring starting at `i` that is also a prefix of `s`.
By convention `z[0]=0` (or sometimes `n`; we will use `0` and add `n` separately).

Example: `s="aabxaab"` -> `z=[0,1,0,0,3,1,0]`.

How to compute in O(n):
- Maintain a window `[l, r]` which is the interval with maximum `r` such that `s[l..r]` matches prefix `s[0..r-l]`.
- For current `i`:
  - if `i > r`: set `l=r=i`, expand while chars match, set `z[i]=r-l+1`.
  - else: `k=i-l`. If `z[k] < r-i+1`, `z[i]=z[k]`. Otherwise set `l=i` and expand from `r+1`.
- `r` never goes backward, so total O(n).

### How it solves this problem
`z[i]` is exactly score contribution for suffix starting at `i` (for `i>0`). Score of whole string is `n`.
So answer = `n + sum(z[1:])`.

Dry run `babab`:
`z = [0,0,3,0,1]`, sum with n=5 gives `5+0+3+0+1=9`.

### Reusable Z template

```text
def z_array(s):
    n=len(s); z=[0]*n; l=r=0
    for i in range(1,n):
        if i<=r: z[i]=min(r-i+1, z[i-l])
        while i+z[i]<n and s[z[i]]==s[i+z[i]]: z[i]+=1
        if i+z[i]-1>r: l,r=i,i+z[i]-1
    return z
```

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

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n) | Z-algorithm expands right boundary only forward. |
| Space | O(n) | Z array storage. |

## 7. Edge Cases & Common Mistakes

- Empty string: return 0.
- All same chars like `"aaaa"`: answer is `n + (n-1) + ... + 1`.
- Forgetting to add `n` for the full string score.
- Z window update: when extending past `r`, set `l=i`.
- Off-by-one in condition `i <= r` and `r-i+1`.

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

- `z[i]` = LCP length of `s[0:]` and `s[i:]`.
- Maintain `[l,r]` Z-box; reuse previous Z values.
- For this problem: `answer = n + sum(z[1:])`.
- Z-algorithm is O(n) and reusable for many prefix-match tasks.

## 10. Interview Tips

- Define Z-array clearly before coding; it avoids confusion.
- Explain `[l,r]` window and why it gives linear time.
- Mention KMP prefix function as related alternative.
- Time budget: 4 min Z explanation, 6 min code, 2 min verify samples.
