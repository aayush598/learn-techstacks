# 42. Decode Ways II

**Difficulty:** Hard | **Pattern:** DP (state machine / counting) | **One-line idea:** At each position, add the number of ways to decode one digit and two digits, treating `*` as any digit 1-9.

## 1. Problem (simple words)

A message of digits is encoded with `A=1, B=2, ..., Z=26`. The string may also contain
`*`, which stands for any digit from `1` to `9`. Count how many ways the string can be
decoded. Return the answer modulo `10^9 + 7`.

Input: string `s` of digits and `*`. Output: number of decodings mod `10^9 + 7`.
Constraints: length up to `10^5`.

## 2. Sample Input / Output

Example 1
```
Input: s = "*"
Output: 9
Explanation: '*' can be any of 1..9, so 9 single-letter decodings.
```

Example 2
```
Input: s = "1*"
Output: 18
Explanation: '1' plus '*' gives 9. The pair "1*" gives 9 more (10..19). Total 18.
```

Example 3
```
Input: s = "2*"
Output: 15
Explanation: '2' plus '*' gives 9. Pairs 21..26 give 6. Total 15.
```

Example 4
```
Input: s = "0"
Output: 0
Explanation: '0' alone has no letter.
```

## 3. Brute Force Idea

Recursively try taking one digit or two digits at each position and count the valid
decodings. This is about `O(2^n)` and repeats many suffixes. A DP over positions fixes it.

## 4. Optimal Approach (step by step)

Pattern: **counting DP / state machine over positions**. Let `dp[i]` be the number of
ways to decode the first `i` characters.

Single-digit transition (from `dp[i-1]`):
- `s[i-1] == '*'`: 9 choices (1..9) -> add `9 * dp[i-1]`.
- `s[i-1]` is `1..9`: 1 choice -> add `dp[i-1]`.
- `s[i-1] == '0'`: 0 choices -> add nothing.

Two-digit transition (from `dp[i-2]`): let `a = s[i-2]`, `b = s[i-1]`.
Use a helper `pair_count(a, b)` returning the number of valid values 10..26.

| `a` | `b` | count |
|-----|-----|-------|
| `*` | `*` | 15 (11-19 and 21-26) |
| `*` | digit 0-6 | 2 (1b and 2b) |
| `*` | digit 7-9 | 1 (1b only) |
| `1` | `*` | 9 (11-19) |
| `2` | `*` | 6 (21-26) |
| other digit | `*` | 0 |
| digit | digit | 1 if 10..26 else 0 |

Base: `dp[0] = 1`. `dp[1]` is the single-digit count for `s[0]`.

Dry run on sample 3, `s = "2*"`:
- `dp[1]`: single digit `2` -> 1.
- `dp[2]`: single `*` -> `9 * dp[1] = 9`; pair `"2*"` -> `6 * dp[0] = 6`. Total 15.

Pseudo-code:
```
dp[0] = 1
dp[1] = single(s[0])
for i in 2..n:
    dp[i] = single(s[i-1]) * dp[i-1] + pair(s[i-2], s[i-1]) * dp[i-2]
return dp[n] % MOD
```

## 5. C++ Code

```cpp
#include <iostream>
#include <string>
#include <vector>

using namespace std;

static const long long MOD = 1000000007LL;

long long singleCount(char ch) {
    if (ch == '*') return 9;
    if (ch == '0') return 0;
    return 1;
}

long long pairCount(char a, char b) {
    if (a == '*' && b == '*') return 15;
    if (a == '*') return (b <= '6') ? 2 : 1;
    if (b == '*') {
        if (a == '1') return 9;
        if (a == '2') return 6;
        return 0;
    }
    int value = (a - '0') * 10 + (b - '0');
    return (value >= 10 && value <= 26) ? 1 : 0;
}

long long numDecodings(const string& s) {
    int n = (int)s.size();
    if (n == 0) return 0;

    vector<long long> dp(n + 1, 0);
    dp[0] = 1;
    dp[1] = singleCount(s[0]) % MOD;

    for (int i = 2; i <= n; ++i) {
        long long one = (singleCount(s[i - 1]) * dp[i - 1]) % MOD;
        long long two = (pairCount(s[i - 2], s[i - 1]) * dp[i - 2]) % MOD;
        dp[i] = (one + two) % MOD;
    }
    return dp[n] % MOD;
}

int main() {
    cout << numDecodings("*") << "\n";
    cout << numDecodings("1*") << "\n";
    cout << numDecodings("2*") << "\n";
    cout << numDecodings("0") << "\n";
    cout << numDecodings("**") << "\n";
    return 0;
}
```

Output:
```
9
18
15
0
96
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n) | O(n) | One pass; can be reduced to O(1) by keeping two previous values. |

## 7. Edge Cases & Common Mistakes

- `"0"` gives 0; a lone zero is not a letter.
- `"10"` and `"20"` must be decoded as pairs, not as `1,0` or `2,0`.
- `"*"` is 9, but `"**"` is 96 (81 singles + 15 pairs); do not just multiply by 9.
- Apply modulo at each step to avoid huge numbers.
- `a == "*"` with `b` a digit: compare characters `b <= "6"`; `0` also counts (10, 20).
- Do not forget the two-digit transition.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Decode Ways** - no `*` - same DP with fixed digits only.
- **Decode Ways with `?`** - `?` is one digit 1-9 - reuse the same helper logic.
- **Letter Combinations of a Phone Number** - dictionary is 2-9 to letters - cartesian product.
- **Count ways with an exact number of parts** - add the part count to the DP state.
- **Decode Ways modulo a different number** - only the modulus changes.
- **Reverse problem: encode to digits** - many strings map to one number; count is different.
- **Valid Number** - check if a string is a number - parsing, not DP.
- **Split string into prime numbers** - same position DP with a prime check.
- **1-9 only mapping (no two digits)** - answer is 1 if no zero, else 0.
- **Decode Ways with at most 2 digits per part** - same transitions, this is the base idea.

## 9. Quick Revision Notes

- `dp[i]` = ways for first `i` characters.
- Single digit: `*` -> 9, `0` -> 0, else 1.
- Pair: `* *` -> 15, `*` + 0-6 -> 2, `*` + 7-9 -> 1.
- `1*` -> 9 pairs, `2*` -> 6 pairs.
- Add both transitions and take modulo.

## 10. Interview Tips

- List the cases in a small table; it prevents missing wildcard cases.
- Say why `"**"` is 96 to show you handle overlapping wildcards.
- Mention the O(1) space version after presenting the array DP.
- Time budget: 5 minutes for cases, 10 minutes for code, 3 minutes for tests.
