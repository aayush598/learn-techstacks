# 35. Distinct Subsequences

**Difficulty:** Hard | **Pattern:** Dynamic Programming (2D counting) | **One-line idea:** Count how many ways we can delete characters from `s` to get `t`, by remembering counts for smaller prefixes.

## 1. Problem (simple words)

You have two strings, `s` and `t`. You can delete some characters from `s`, but you cannot change the order of the characters you keep. Count how many different ways you can make `t`.

**Real-life example:** Imagine `s` is a row of letter blocks: `r, a, b, b, b, i, t`. You want to keep blocks that spell `rabbit`. If there are extra `b` blocks, choosing which `b` to remove gives different ways.

**What we need to return:** The number of different ways to form `t` from `s`.

**Input/constraints in plain words:**
- `s` is the source string.
- `t` is the target string we want to form.
- We can only delete from `s`; we cannot rearrange.
- Two ways are different if we delete different positions.
- Strings can be up to around 1000 characters, so we need a counting table (a table that remembers answers for smaller parts).

## 2. Sample Input / Output

Example 1
```
Input: s = "rabbbit", t = "rabbit"
Output: 3
Explanation: We must delete one of the three 'b' characters, giving 3 ways.
```

Example 2
```
Input: s = "babgbag", t = "bag"
Output: 5
Explanation: There are 5 ways to pick 'b', then 'a', then 'g' in order.
```

Example 3
```
Input: s = "abc", t = ""
Output: 1
Explanation: Delete everything from s to get the empty string; only 1 way.
```

## 3. Brute Force Idea

Try every possible way to keep or delete characters in `s`. There are `2^n` possible subsequences, which grows very fast. Checking all of them is too slow. Instead, we count ways step by step and store results in a table.

## 4. Optimal Approach (step by step)

### The simple idea

We scan `s` from left to right and keep a count array for `t`. `dp[j]` means: "How many ways can we form the first `j` characters of `t` using the part of `s` we have seen so far?" When a character in `s` matches `t[j-1]`, we can either use it or skip it.

### Real-life analogy

Think of matching beads on a string to a pattern card. For each new bead, you can ignore it, or if it matches the next needed pattern bead, you can use it. You keep a count of how many ways each part of the pattern is completed.

### Step-by-step procedure

1. **Make a DP array.** Create `dp[0...m]` where `m = len(t)`, fill with 0, set `dp[0] = 1`.
   - Why: `dp[0]=1` because there is exactly one way to make an empty target - delete everything.
2. **Look at each character `ch` in `s`.**
   - Why: each character gives us a choice to use or skip.
3. **Scan `t` backward from `m` down to `1`.** If `ch == t[j-1]`, do `dp[j] += dp[j-1]`.
   - Why add? `dp[j-1]` ways formed first `j-1` chars; now this `ch` can complete the j-th char. Old `dp[j]` ways skipped this char. Total is both.
   - Why backward? So `dp[j-1]` is still from before using current `ch`. Forward would wrongly reuse current `ch`.
4. **After all characters, return `dp[m]`.**
   - Why: it counts all ways to form full `t`.

### Small example: see data change

Example 1: `s = "rabbbit"`, `t = "rabbit"` (`m=6`).

We show important changes. `dp` indexes represent forming `"" , r, ra, rab, rabb, rabbi, rabbit`.

| Step | Current `ch` in `s` | Match in `t` | Important `dp` change (indexes 0..6) | What happened |
|------|----------------------|--------------|--------------------------------------|---------------|
| Start | - | - | `[1,0,0,0,0,0,0]` | Empty target has 1 way. |
| 1 | r | t[0]=r | `[1,1,0,0,0,0,0]` | Can form "r". |
| 2 | a | t[1]=a | `[1,1,1,0,0,0,0]` | Can form "ra". |
| 3 | b | t[2]=b | `[1,1,1,1,0,0,0]` | Can form "rab". |
| 4 | b | t[2]=b, t[3]=b | `[1,1,1,2,1,0,0]` | Second b gives another way for "rab" and first way for "rabb". |
| 5 | b | t[2]=b,t[3]=b | `[1,1,1,3,3,0,0]` | Third b creates more ways for "rab" and "rabb". |
| 6 | i | t[4]=i | `[1,1,1,3,3,3,0]` | "rabbi" can be formed in 3 ways. |
| 7 | t | t[5]=t | `[1,1,1,3,3,3,3]` | "rabbit" can be formed in 3 ways. |

Answer is `dp[6] = 3`.

### Pseudo-code

```text
dp = array of length (len(t)+1) filled with 0
dp[0] = 1

for each ch in s:
    for j from len(t) down to 1:
        if ch == t[j-1]:
            dp[j] = dp[j] + dp[j-1]

return dp[len(t)]
```

### Why this is easy to remember

- **`dp[0]=1`**: empty target is always possible once.
- **Match means two choices**: use this char or skip it.
- **Formula on match**: `dp[j] += dp[j-1]`.
- **Go backward** so you don't reuse the same `s` character.
- **No match means no change** for that position in this step.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

unsigned long long numDistinct(const string& s, const string& t) {
    int m = (int)t.size();
    vector<unsigned long long> dp(m + 1, 0);
    dp[0] = 1;

    for (char ch : s) {
        for (int j = m; j >= 1; --j) {
            if (ch == t[j - 1]) {
                dp[j] += dp[j - 1];
            }
        }
    }

    return dp[m];
}

int main() {
    cout << numDistinct("rabbbit", "rabbit") << "\n";
    cout << numDistinct("babgbag", "bag") << "\n";
    cout << numDistinct("abc", "") << "\n";
    return 0;
}
```

Output:
```
3
5
1
```

## 6. Complexity

| Time | Space | Reason in plain words |
|------|-------|------------------------|
| O(n * m) | O(m) | We check every char of `s` against positions of `t`. We keep only one array of length `m+1`. |

## 7. Edge Cases & Common Mistakes

- Empty `t`: answer is `1`.
- `s` shorter than `t`: answer is `0`.
- Empty `s` and non-empty `t`: answer is `0`.
- Do not loop `j` forward; that reuses the same character wrongly.
- Do not reset `dp[j]` on mismatch; old ways still exist.
- Use a big integer type if counts can be large; apply modulo only if problem asks.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Number of Distinct Subsequences (LC 940)** - count different strings, not position ways - use `last[char]` to subtract duplicates.
- **Longest Common Subsequence** - take `max` instead of adding counts.
- **Edit Distance** - count minimum insert/delete/replace moves, not ways.
- **Wildcard Matching** - true/false DP where `*` matches any sequence.
- **Regular Expression Matching** - true/false DP with `.` and `*`.
- **Count Palindromic Subsequences** - interval DP on one string.
- **Delete Operation for Two Strings** - answer is `n + m - 2 * LCS`.
- **Distinct Subsequences with modulo** - same DP, add `% MOD` after each update.
- **Shortest Common Supersequence** - uses LCS, a sibling of this DP.
- **Build `t` by insertions** - similar two-string counting DP in reverse form.

## 9. Quick Revision Notes

- `dp[j]` = ways to form first `j` chars of `t`.
- `dp[0]=1`.
- If chars match: `dp[j] += dp[j-1]`.
- Scan `j` backward.
- Answer is `dp[m]`.

## 10. Interview Tips

- Say clearly: "On match, I can use this character or skip it."
- Explain the backward loop; it is the most common bug.
- Mention space optimization from 2D table to 1D array.
- Test empty target and repeated letters.
