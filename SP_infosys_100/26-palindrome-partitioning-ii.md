# 26. Palindrome Partitioning II

**Difficulty:** Hard | **Pattern:** Palindrome DP + 1D Cut DP | **One-line idea:** First mark which parts are palindromes, then find the fewest cuts to split the whole string into palindromes.

## 1. Problem (simple words)

You are given a string. You want to cut it into pieces so that every piece is a palindrome (reads same forward and backward). We want the **minimum number of cuts**.

**Real-life example:** Imagine cutting a ribbon with letters on it into pieces so each piece looks the same from both sides. You want to use as few cuts as possible.

**What we need to return:** The minimum number of cuts.

**Input/constraints in plain words:**
- One string `s`.
- Length can be up to about 2000.
- Letters are lowercase English letters.
- If whole string is already a palindrome, answer is 0.

## 2. Sample Input / Output

Example 1:

```text
Input: s = "aab"
Output: 1
Explanation: Cut as "aa" | "b". Both pieces are palindromes.
```

Example 2:

```text
Input: s = "a"
Output: 0
Explanation: Single character is already a palindrome.
```

Example 3:

```text
Input: s = "ab"
Output: 1
Explanation: Cut as "a" | "b".
```

Example 4:

```text
Input: s = "racecar"
Output: 0
Explanation: The whole string is a palindrome.
```

## 3. Brute Force Idea

Try every possible way to cut the string. For each cut, check if pieces are palindromes. There are too many ways to cut, so it becomes very slow. We also repeat the same checks many times.

## 4. Optimal Approach (step by step)

### The simple idea

Use two DP tables (DP means remembering small answers in a table).

1. `isPal[i][j]` tells if `s[i..j]` is a palindrome.
2. `dp[i]` tells minimum cuts needed for first `i` characters.

### Real-life analogy

First, you mark all ribbon pieces that are symmetric. Then you decide where to cut the whole ribbon so you use the fewest cuts, but every final piece must be marked symmetric.

### Step-by-step procedure

1. **Build palindrome table.** `isPal[i][j]` is true if `s[i]==s[j]` and inside part is palindrome (or length is small).
2. **Fill palindrome table carefully.** Move `i` from right to left, `j` from left to right, so inside answers are ready.
3. **Create cut array.** `dp[i]` = minimum cuts for first `i` chars. `dp[0]=0`.
4. **If whole prefix is palindrome:** `dp[i] = 0`.
5. **Otherwise try last cut.** For every `j < i`, if `s[j..i-1]` is palindrome, then `dp[i] = min(dp[i], dp[j] + 1)`.
6. **Answer is `dp[n]`.**

### Small example: see data change

Example 1: `s = "aab"`.

| Step | Prefix | Last piece checked | Is palindrome? | dp value | What happened |
|------|--------|--------------------|----------------|----------|---------------|
| 1 | "a" | "a" | Yes | `dp[1]=0` | Whole prefix is palindrome |
| 2 | "aa" | "aa" | Yes | `dp[2]=0` | Whole prefix is palindrome |
| 3 | "aab" | "aab" | No | - | Need a cut |
| 4 | "aab" | "b" after "aa" | Yes | `dp[3]=dp[2]+1=1` | One cut gives two palindromes |

### Pseudo-code

```text
build isPal[i][j] table

dp[0] = 0
for i from 1 to n:
  if isPal[0][i-1]:
    dp[i] = 0
  else:
    dp[i] = i - 1
    for j from 1 to i-1:
      if isPal[j][i-1]:
        dp[i] = min(dp[i], dp[j] + 1)

return dp[n]
```

### Why this is easy to remember

- **Two jobs:** first know palindromes, second count cuts.
- **Whole prefix palindrome = 0 cuts.**
- **Last piece rule:** if last piece is palindrome, add 1 cut before it.
- **Reuse answers:** `dp[j]` already has best cuts for left part.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int minCut(const string& s) {
    int n = (int)s.size();
    if (n <= 1) return 0;

    vector<vector<bool>> isPal(n, vector<bool>(n, false));
    for (int i = n - 1; i >= 0; --i) {
        for (int j = i; j < n; ++j) {
            if (s[i] == s[j] && (j - i <= 2 || isPal[i + 1][j - 1])) {
                isPal[i][j] = true;
            }
        }
    }

    vector<int> dp(n + 1, 0);
    for (int i = 1; i <= n; ++i) {
        if (isPal[0][i - 1]) {
            dp[i] = 0;
        } else {
            int best = i - 1;
            for (int j = 1; j < i; ++j) {
                if (isPal[j][i - 1]) {
                    best = min(best, dp[j] + 1);
                }
            }
            dp[i] = best;
        }
    }

    return dp[n];
}

int main() {
    cout << minCut("aab") << "\n";
    cout << minCut("a") << "\n";
    cout << minCut("ab") << "\n";
    cout << minCut("racecar") << "\n";
    cout << minCut("abcde") << "\n";
    return 0;
}
```

Output:

```text
1
0
1
0
4
```

## 6. Complexity

| Time | Space | Why in plain words |
|------|-------|--------------------|
| O(n^2) | O(n^2) | We fill an n by n palindrome table, and also check possible last cuts for each prefix. |

## 7. Edge Cases & Common Mistakes

- **Single char or empty:** answer is 0.
- **Whole string already palindrome:** answer is 0.
- **Off-by-one in `dp[i]`:** `dp[i]` means first `i` characters.
- **Palindrome check order:** fill `i` from right to left so `i+1` is ready.
- **Do not count cut after last piece.** Only cuts between pieces count.
- **Greedy split fails:** picking small left pieces early may not be best.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Palindrome Partitioning (all partitions)** - list every valid split, usually with backtracking.
- **Palindrome Partitioning III** - split into k parts with minimum changes.
- **Palindrome Partitioning IV** - check if string can be split into exactly 3 palindromes.
- **Longest Palindromic Subsequence** - find longest palindrome inside, not split.
- **Minimum insertions to make palindrome** - insert chars, answer is `n - LPS`.
- **Word Break** - similar "can split prefix?" DP idea, but pieces come from dictionary.
- **Split into maximum palindromes** - use max instead of min.
- **Sentence/array partition with cost** - same cut DP, change cost.

## 9. Quick Revision Notes

- Build `isPal[i][j]` first.
- `dp[i]` = min cuts for first `i` chars.
- If prefix palindrome: 0.
- Else: `dp[i] = min(dp[j] + 1)` for palindromic last piece.
- Answer is `dp[n]`.

## 10. Interview Tips

- Explain the two tables before coding.
- Say clearly what `dp[i]` means.
- Mention the `i-1` worst case as safe fallback.
- Test "a", "racecar", and "abcde".
