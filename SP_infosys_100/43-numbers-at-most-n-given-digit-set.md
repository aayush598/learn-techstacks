# 43. Numbers At Most N Given Digit Set (Digit DP)

**Difficulty:** Hard | **Pattern:** Digit DP (tight / started flags) | **One-line idea:** Build numbers digit by digit while tracking whether we are still equal to N and whether we have started the number.

## 1. Problem (simple words)

You get a list of allowed digits `digits` (each from `1` to `9`, no zeros) and an integer
`n`. Count how many positive integers `<= n` can be written using only digits from the
list. You may use a digit any number of times.

Input: list of digit strings and integer `n`. Output: count of valid positive numbers.
Constraints: `len(digits) <= 9`, `n` up to `10^9` or more (up to 10 digits).

## 2. Sample Input / Output

Example 1
```
Input: digits = ["1","3","5","7"], n = 100
Output: 20
Explanation: 4 one-digit numbers and 16 two-digit numbers; no 3-digit number <= 100.
```

Example 2
```
Input: digits = ["1","4","9"], n = 1000000000
Output: 29523
Explanation: Sum of 3^1 + 3^2 + ... + 3^9 = 29523.
```

Example 3
```
Input: digits = ["7"], n = 8
Output: 1
Explanation: Only "7" is <= 8.
```

## 3. Brute Force Idea

Loop `x` from 1 to `n` and check whether every digit of `x` is in the set.
This is `O(n * log n)`, too slow when `n` is up to `10^9`.

## 4. Optimal Approach (step by step)

Pattern: **Digit DP**. We build the number left to right, one digit at a time. Two flags
control the choices:

| Flag | Meaning |
|------|---------|
| `tight` | True if the prefix so far equals the prefix of `n`; then the next digit cannot exceed `n`'s digit. |
| `started` | True if we have placed a non-zero digit, so the number has really begun. |

If `tight` is False, we are already smaller than `n`, so any allowed digit works. If
`started` is False, we may keep skipping positions (leading zeros), or place the first
digit to start the number.

State: `dp(pos, tight, started)` = count of valid completions from position `pos`.

Transitions:
1. If not started, skip this position: `dp(pos+1, tight and n[pos]=='0', False)`.
2. For each allowed digit `d`:
   - Skip it if `tight` is True and `d > n[pos]`.
   - Add `dp(pos+1, tight and d == n[pos], True)`.

At the end (`pos == len(n)`), return 1 only if `started` is True, because the problem
counts positive numbers only.

Dry run on example 3, `digits=["7"]`, `n=8`:
- At position 0, allowed digit is `7`, and `7 <= 8`. Choose it, `tight` becomes False.
- Next position, we may skip to the end; number started, count 1.
- Any longer number would exceed 8, so answer 1.

Pseudo-code:
```
dp(pos, tight, started):
    if pos == len(N): return 1 if started else 0
    total = 0
    if not started:
        total += dp(pos+1, tight and N[pos]=='0', False)
    for d in digits:
        if tight and d > N[pos]: break
        total += dp(pos+1, tight and d == N[pos], True)
    return total
```

## 5. C++ Code

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <algorithm>
#include <functional>

using namespace std;

int atMostNGivenDigitSet(const vector<string>& digits, int n) {
    vector<int> ds;
    for (const string& d : digits) ds.push_back(d[0] - '0');
    sort(ds.begin(), ds.end());

    string limit = to_string(n);
    int L = (int)limit.size();
    vector<vector<vector<int>>> memo(L, vector<vector<int>>(2, vector<int>(2, -1)));

    function<int(int, int, int)> dp = [&](int pos, int tight, int started) -> int {
        if (pos == L) return started ? 1 : 0;
        int& mem = memo[pos][tight][started];
        if (mem != -1) return mem;

        int total = 0;
        int bound = limit[pos] - '0';

        if (!started) {
            total += dp(pos + 1, tight && bound == 0, 0);
        }

        for (int d : ds) {
            if (tight && d > bound) break;
            total += dp(pos + 1, tight && d == bound, 1);
        }

        return mem = total;
    };

    return dp(0, 1, 0);
}

int main() {
    cout << atMostNGivenDigitSet({"1", "3", "5", "7"}, 100) << "\n";
    cout << atMostNGivenDigitSet({"1", "4", "9"}, 1000000000) << "\n";
    cout << atMostNGivenDigitSet({"7"}, 8) << "\n";
    return 0;
}
```

Output:
```
20
29523
1
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(L * D * 4) | O(L * 4) | L digits of n, D allowed digits, 2 tight x 2 started states. |

Here `L` is the number of digits of `n` (at most about 10).

## 7. Edge Cases & Common Mistakes

- `n = 0`: no positive number is <= 0, answer 0.
- Digits never include `0`, so skipping is how leading zeros are handled.
- Do not count the all-skipped case; require `started` at the end.
- Use string comparison of n's digits to avoid off-by-one.
- `tight and bound == 0` keeps tight only when the skipped digit equals the bound.
- Sort the digit set so the `break` on too-large digits is valid.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Count Numbers with Unique Digits** - digit DP with a used-digit mask.
- **Count Special Integers** - digit DP with a bitmask and a started flag.
- **Digit Sum DP** - add the running digit sum to the state.
- **Number of Digit One** - count occurrences of digit 1, not numbers.
- **Count Numbers with Repeated Digits** - count all, subtract numbers with unique digits.
- **Reverse problem: smallest number >= N using the digit set** - digit DP with a `tight` lower bound.
- **Numbers divisible by k using the digit set** - add `remainder mod k` to the state.
- **Numbers with no zero digit** - drop the skip branch or restrict digits.
- **Count numbers in [L, R] with a property** - compute `f(R) - f(L-1)`.
- **Numbers with a fixed digit sum** - state includes remaining sum.

## 9. Quick Revision Notes

- `tight`: prefix equals N's prefix, so next digit is capped.
- `started`: a real number has begun (no leading zeros counted).
- Skip positions only while not started.
- End counts a number only if `started` is True.
- Answer is `dp(0, True, False)`; use memoization.

## 10. Interview Tips

- Define `tight` and `started` with one sentence each; they are the whole trick.
- Walk through a tiny example to show how leading zeros are skipped.
- Mention that `n` is treated as a string to avoid number overflow.
- Time budget: 5 minutes for flags, 10 minutes for code, 3 minutes for boundaries.
