# 43. Numbers At Most N Given Digit Set

## 1. Problem (simple words)

You have a set of allowed digits, like `["1","3","5","7"]`. You can build numbers using only these digits, and you can reuse digits. Count how many positive numbers you can make that are less than or equal to `n`.

**Real-life example:** You have a keypad that only has certain buttons. You want to know how many different numbers you can type that are not bigger than a given limit `n`.

**What we need to return:** The count of valid positive numbers that are `<= n`.

**Input/constraints in plain words:**
- `digits`: allowed digit characters, from `1` to `9` (no `0`).
- `n`: the upper limit.
- Digits can be reused.
- `n` can be very big (up to `10^9`), so checking every number one by one is too slow.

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

Check every number from 1 to `n` and see if all its digits are allowed. This is easy to understand but too slow when `n` is large.

## 4. Optimal Approach (step by step)

### The simple idea

Build the number digit by digit from left to right, like filling boxes. At each position, remember whether we are still exactly matching the prefix of `n` (so we must stay within `n`'s digit). Also remember whether we have started placing digits, so we can count shorter numbers too. This is Digit DP (DP means saving answers for states we already solved).

### Real-life analogy

Imagine writing a number on a form where the maximum allowed is 100. For the first box, you cannot put a digit bigger than 1. If you put something smaller, the next boxes become free because the number is already smaller.

### Step-by-step procedure

1. **Convert `n` to a string.** This makes it easy to read each digit of `n` by position.
2. **Define state `dp(pos, tight, started)`.** `pos` is the current position. `tight` means "are we still equal to `n` so far?" `started` means "have we placed at least one digit?"
3. **If `pos` reaches the end:** return 1 if `started` is true, else 0. We only count real positive numbers.
4. **If not started, we can skip.** Skipping means we leave this position empty and make a shorter number. This counts 1-digit, 2-digit, etc.
5. **Try each allowed digit `d`.** If `tight` is true and `d` is greater than `n`'s digit at `pos`, stop because bigger digits will also be too large.
6. **Move to next position.** New `tight` stays true only if old `tight` was true and `d` equals `n`'s digit. New `started` becomes true.
7. **Save and return.** Store the result for this state in memo so we don't compute it again.

### Small example: see data change

Example: `digits = ["1","3","5","7"]`, `n = 100` (string `"100"`)

| Step | Position | tight | started | Choice | What happens | Count |
|------|----------|-------|---------|--------|--------------|-------|
| 1 | any | - | - | 1-digit numbers | `1,3,5,7` are all <= 100 | 4 |
| 2 | any | - | - | 2-digit numbers | 4 choices for first * 4 for second | 16 |
| 3 | 0 | yes | yes | try `1` | matches `1`, continue with tight=yes | possible |
| 4 | 1 | yes | yes | try `1,3,5,7` vs bound `0` | all are bigger than `0`, cannot use while tight | 0 |
| 5 | total | - | - | - | 1-digit + 2-digit + valid 3-digit | 20 |

No 3-digit number made from these digits is <= 100, so total is 20.

### Pseudo-code

```text
function countWays(pos, tight, started):
    if pos == length(N): return 1 if started else 0
    if state in memo: return memo[state]

    total = 0
    bound = digit of N at pos

    if not started:
        total += countWays(pos+1, tight and bound==0, false)  // make shorter number

    for d in allowed digits:
        if tight and d > bound: break
        total += countWays(pos+1, tight and d==bound, true)

    memo[state] = total
    return total
```

### Why this is easy to remember

- **Build left to right, like writing a number.**
- **`tight` means "still at the limit".** Once smaller, you are free.
- **`started` handles shorter numbers.** Skip means fewer digits.
- **Count only when started.** Empty is not a number.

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

| Time | Space | Why in simple words |
|------|-------|---------------------|
| O(L * D) | O(L) | `L` is number of digits in `n` (at most 10), `D` is allowed digits (at most 9). Very few states, so it runs fast. |

## 7. Edge Cases & Common Mistakes

- **`n` is 0:** answer should be 0.
- **Forgetting shorter numbers:** you must allow skipping when `started` is false.
- **Counting empty number:** only count when `started` is true at the end.
- **Tight check mistake:** when `tight` is true, you cannot pick a digit larger than `n`'s current digit.
- **Digits not sorted:** sorting lets us break early when digit is too big.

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

- Digit DP = build number digit by digit with saved states.
- `tight`: still equal to prefix of `n`.
- `started`: have we placed a real digit?
- Skip before start to allow shorter numbers.
- Count at end only if started.

## 10. Interview Tips

- Explain `tight` and `started` with a small example.
- Show why checking 1..n is too slow for `n = 10^9`.
- Mention converting `n` to string for easy digit access.
- Test boundary cases around same length as `n`.
