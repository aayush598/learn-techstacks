# 37. Shortest Common Supersequence

**Difficulty:** Hard | **Pattern:** DP on LCS + reconstruction | **One-line idea:** Find the longest common part, then build the shortest string that contains both input strings in order.

## 1. Problem (simple words)

You get two strings `s1` and `s2`. You need the shortest string that contains both `s1` and `s2` as subsequences. A subsequence means characters appear in order, but not necessarily next to each other.

**Real-life example:** Imagine merging two playlists where you cannot change song order inside each playlist. If both playlists share some songs in the same order, you can include those shared songs once.

**What we need to return:** One shortest common supersequence string.

**Input/constraints in plain words:**
- Two strings `s1` and `s2`.
- Both must appear inside the answer in order.
- Answer should be as short as possible.
- Any valid shortest answer is accepted.

## 2. Sample Input / Output

Example 1
```
Input: s1 = "abac", s2 = "cab"
Output: "cabac"
Explanation: Length 5, and it contains "abac" and "cab" in order.
```

Example 2
```
Input: s1 = "abc", s2 = "abc"
Output: "abc"
Explanation: Both are the same, so the shortest supersequence is just "abc".
```

Example 3
```
Input: s1 = "geek", s2 = "eke"
Output: "gekek"
Explanation: Length 5 = 4 + 3 - 2, because LCS "ee" is shared.
```

## 3. Brute Force Idea

Try to merge the two strings in all possible ways and keep the shortest valid one. There are too many merge choices. It becomes very slow and hard to manage.

## 4. Optimal Approach (step by step)

### The simple idea

First find the Longest Common Subsequence (LCS, the longest sequence of characters that appears in both strings in order). Shared LCS characters can be written once. Then walk backward through the LCS table to build the shortest supersequence.

### Real-life analogy

You are combining two shopping lists. Items that appear in both lists in the same relative place can be bought once. Other items must still be included.

### Step-by-step procedure

1. **Build the LCS table.** `dp[i][j]` is LCS length for first `i` chars of `s1` and first `j` chars of `s2`.
   - Why: it tells us where characters are shared.
2. **Start from the end.** Set `i=n, j=m` and an empty output.
3. **Walk backward.**
   - If `s1[i-1] == s2[j-1]`, add that char once and move `i--, j--`.
   - Else if `dp[i-1][j] >= dp[i][j-1]`, add `s1[i-1]` and move `i--`.
   - Else add `s2[j-1]` and move `j--`.
   - Why: we follow the LCS path and keep non-shared chars.
4. **Add leftovers.** If any chars remain in `s1` or `s2`, append them.
5. **Reverse output.** We built it from end to start.

### Small example: see data change

Example 1: `s1="abac"`, `s2="cab"`. LCS length is 2.

| Step | i,j | Compare | Output (backwards) | Move | What happened |
|------|-----|---------|--------------------|------|---------------|
| 1 | 4,3 | 'c' == 'b'? no, dp[3][3]=2 >= dp[4][2]=2 | `c` | i=3 | Take 'c' from s1. |
| 2 | 3,3 | 'a' == 'b'? no, dp[2][3]=1 < dp[3][2]=2 | `c,a` | j=2 | Take 'b' from s2? Wait, s2[2]='b', so append b. |
| 3 | 3,2 | 'a' == 'a'? yes | `c,a,a` | i=2,j=1 | Shared char, add once. |
| 4 | 2,1 | 'b' == 'c'? no, dp[1][1]=0 < dp[2][0]=0? dp[1][1]=0, dp[2][0]=0, take s1 side gives b | `c,a,a,b` | i=1 | Take 'b' from s1. |
| 5 | 1,1 | 'a' == 'c'? no, dp[0][1]=0 < dp[1][0]=0? equal by >= gives 'a' | `c,a,a,b,a` | i=0 | Take 'a' from s1. |
| Leftover | 0,1 | j>0 | `c,a,a,b,a,c` | j=0 | Add remaining 'c' from s2. |

Reverse gives `"cabac"`.

### Pseudo-code

```text
build LCS dp table for s1, s2
i = len(s1), j = len(s2)
out = empty

while i > 0 and j > 0:
    if s1[i-1] == s2[j-1]:
        out.add(s1[i-1]); i--; j--
    else if dp[i-1][j] >= dp[i][j-1]:
        out.add(s1[i-1]); i--
    else:
        out.add(s2[j-1]); j--

add remaining chars from s1 or s2
reverse out
return out
```

### Why this is easy to remember

- **LCS is the shared backbone.**
- **Length formula:** `len(s1) + len(s2) - LCS`.
- **Equal chars are written once.**
- **Unequal chars: follow bigger LCS side.**
- **Build backward, then reverse.**

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

string shortestCommonSupersequence(const string& s1, const string& s2) {
    int n = (int)s1.size(), m = (int)s2.size();

    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
    for (int i = 1; i <= n; ++i) {
        for (int j = 1; j <= m; ++j) {
            if (s1[i - 1] == s2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
            } else {
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }

    int i = n, j = m;
    string out;
    while (i > 0 && j > 0) {
        if (s1[i - 1] == s2[j - 1]) {
            out.push_back(s1[i - 1]);
            --i; --j;
        } else if (dp[i - 1][j] >= dp[i][j - 1]) {
            out.push_back(s1[i - 1]);
            --i;
        } else {
            out.push_back(s2[j - 1]);
            --j;
        }
    }

    while (i > 0) { out.push_back(s1[i - 1]); --i; }
    while (j > 0) { out.push_back(s2[j - 1]); --j; }

    reverse(out.begin(), out.end());
    return out;
}

int main() {
    cout << shortestCommonSupersequence("abac", "cab") << "\n";
    cout << shortestCommonSupersequence("abc", "abc") << "\n";
    cout << shortestCommonSupersequence("geek", "eke") << "\n";
    return 0;
}
```

Output:
```
cabac
abc
gekek
```

## 6. Complexity

| Time | Space | Reason in plain words |
|------|-------|------------------------|
| O(n * m) | O(n * m) | We fill the LCS table and then walk it once. The table is needed to rebuild the answer. |

## 7. Edge Cases & Common Mistakes

- One string empty: answer is the other string.
- Identical strings: answer is that string, not doubled.
- Do not forget leftover characters after one string ends.
- Reverse is required because we build from the end.
- When chars differ, follow the larger `dp` value; wrong direction can make string longer.
- Any shortest answer is accepted if there are ties.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Longest Common Subsequence** - core subproblem; only lengths needed.
- **Print LCS** - reconstruction uses only diagonal and one direction.
- **SCS length only** - answer is `n + m - LCS`, no rebuild needed; use `O(m)` space.
- **SCS of Three Strings** - use 3D DP for LCS of three.
- **Delete Operation for Two Strings** - minimum deletes = `n + m - 2 * LCS`.
- **Edit Distance** - similar grid; insert/delete costs instead of sharing.
- **Reverse problem: number of distinct SCS** - count different shortest supersequences using DP.
- **SCS when strings share no characters** - answer is just `s1 + s2`.
- **SCS with repeated characters** - same LCS DP works.
- **Levenshtein with custom operations** - related reconstruction pattern.

## 9. Quick Revision Notes

- `SCS length = len(s1) + len(s2) - LCS length`.
- Build LCS table first.
- Walk backward: equal chars once; unequal follow larger DP side.
- Add leftovers, then reverse.
- Shared chars should not be duplicated.

## 10. Interview Tips

- State the length formula early; it shows the core idea.
- Explain the backward walk with a small example.
- Mention that multiple shortest answers can exist.
- Test equal strings and one empty string.
