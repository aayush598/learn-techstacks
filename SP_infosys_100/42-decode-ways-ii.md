# 42. Decode Ways II

## 1. Problem (simple words)

A message is written as digits. `1` means A, `2` means B, ..., `26` means Z. The string can also have `*`, and `*` can stand for any digit from `1` to `9`. We need to count how many different messages this string can mean.

**Real-life example:** Imagine a secret code where some numbers are smudged. Each smudge (`*`) could be any digit from 1 to 9. You want to count all possible real messages.

**What we need to return:** The total number of ways to decode the string. Because the number can be huge, return it modulo `10^9 + 7` (modulo means keep only the remainder after dividing by `10^9 + 7`).

**Input/constraints in plain words:**
- `s`: a string made of digits and `*`.
- `*` means `1` to `9`, not `0`.
- The string can be long (up to `10^5` characters).
- Answer must be returned mod `10^9 + 7`.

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

Try to decode from left to right. At each step, take one character if valid, or take two characters if they form 10 to 26. Because `*` can mean many digits, choices multiply very fast. This becomes too slow for long strings.

## 4. Optimal Approach (step by step)

### The simple idea

Count answers step by step from left to right. Let `dp[i]` be the number of ways to decode the first `i` characters. DP (dynamic programming) means we save answers for smaller parts and use them to build bigger answers. At each position, we add ways from a single character and ways from a two-character pair.

### Real-life analogy

It is like walking forward where you can take 1 step or 2 steps. But each step is allowed only when the digit or pair makes a valid letter. A `*` makes one move count as many choices.

### Step-by-step procedure

1. **Set base case:** `dp[0] = 1`. This means there is one way to decode an empty string before we start.
2. **Handle first character:** `dp[1]` is how many ways the first character can be decoded alone.
3. **For each next position `i`, count single-character ways.** If current char is `*`, 9 ways. If it is `1-9`, 1 way. If it is `0`, 0 ways. Multiply by `dp[i-1]`.
4. **Count two-character ways.** Look at the pair formed by previous and current char. Count how many values between 10 and 26 it can represent. Multiply by `dp[i-2]`.
5. **Add both:** `dp[i] = (single ways + pair ways) mod MOD`.
6. **Return `dp[n]`.** This covers the whole string.

### Small example: see data change

Example: `s = "1*"`

| Step | String seen | Single-char choices | Two-char choices | Calculation | Value |
|------|-------------|---------------------|------------------|-------------|-------|
| 0 | `""` | - | - | base case | `dp[0]=1` |
| 1 | `"1"` | `"1"` gives 1 | - | `1 * dp[0]` | `dp[1]=1` |
| 2 | `"1*"` | `"*"` gives 9 | `"1*"` can be 10..19, gives 9 | `9*dp[1] + 9*dp[0] = 18` | `dp[2]=18` |

Another example: `s = "2*"` gives single 9 and pair 6 (`21..26`), so total 15.

### Pseudo-code

```text
dp[0] = 1
dp[1] = waysForSingle(s[0])

for i from 2 to n:
    one = waysForSingle(s[i-1]) * dp[i-1]
    two = waysForPair(s[i-2], s[i-1]) * dp[i-2]
    dp[i] = (one + two) mod MOD

return dp[n]

waysForSingle(ch):
    if ch == '*': return 9
    if ch == '0': return 0
    return 1

waysForPair(a, b):
    handle normal digits and * cases
    return count of values in 10..26
```

### Why this is easy to remember

- **Every decode is 1 char or 2 chars.**
- **`*` means 1-9, never 0.**
- **Use last two DP values:** `dp[i-1]` for single, `dp[i-2]` for pair.
- **Special pair counts:** `1*`=9, `2*`=6, `**`=15.
- **Mod after every step.**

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

| Time | Space | Why in simple words |
|------|-------|---------------------|
| O(n) | O(n) | We check each character once. We keep an array for `dp[0..n]`. We can make space O(1) because only the last two values are needed. |

## 7. Edge Cases & Common Mistakes

- **`"0"` is invalid alone.** A single zero has no letter mapping.
- **`"10"` and `"20"` work only as pairs.** You cannot decode them as `1,0` or `2,0`.
- **`**` is 96, not 81.** Count the 15 two-digit pairs too.
- **Forgetting mod:** apply `% MOD` after every add and multiply.
- **`*` in pair:** if first is `*` and second is `0-6`, count 2; if second is `7-9`, count 1.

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

- `dp[i]` = ways to decode first `i` characters.
- Single: `*`=9, `0`=0, `1-9`=1.
- Pair: count how many values in 10..26 are possible.
- `1*`=9, `2*`=6, `**`=15.
- Always use mod `10^9+7`.

## 10. Interview Tips

- Write the pair cases in a small table before coding.
- Explain why `dp[0]=1`: it helps count a valid pair at the beginning.
- Mention O(1) space optimization.
- Test with `"0"`, `"10"`, `"*"`, `"1*"`, `"**"`.
