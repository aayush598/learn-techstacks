# 92. Expression Add Operators

**Difficulty:** Hard | **Pattern:** Backtracking + Expression Evaluation | **One-line idea:** Split the digit string at every position, choose an operator, and carry the last term so multiplication keeps its precedence.

## 1. Problem (simple words)

You get a string `num` made of digits and an integer `target`. Put `+`, `-`, or `*` between some digits (not between every digit necessarily, because you may join digits into a bigger number) so that the expression equals `target`. Return all valid expressions.

- Input: string `num` of digits and integer `target`.
- Output: a list of expression strings. Each expression must use all digits in their original order.
- Rules: a number cannot have a leading zero unless it is exactly `"0"`. For example `"05"` is not allowed.
- Constraint: `num` length up to 10, so at most `3^(n-1)` operator choices per split. Backtracking is fine.

## 2. Sample Input / Output

Example 1
```
Input:  num = "123", target = 6
Output: ["1+2+3", "1*2*3"]
Explanation: 1+2+3 = 6 and 1*2*3 = 6.
```

Example 2
```
Input:  num = "232", target = 8
Output: ["2+3*2", "2*3+2"]
Explanation: Both evaluate to 8; note multiplication happens first.
```

Example 3
```
Input:  num = "105", target = 5
Output: ["1*0+5", "10-5"]
Explanation: 1*0+5 = 5 and 10-5 = 5. The split "1" and "05" is invalid.
```

Example 4
```
Input:  num = "00", target = 0
Output: ["0+0", "0-0", "0*0"]
Explanation: Each single zero is valid, but "00" as one number is not.
```

## 3. Brute Force Idea

Generate every way to split the digits into numbers, then every way to put the three operators between those numbers, and evaluate each expression with a parser. If there are `n` digits, there are `2^(n-1)` splits and up to `3^(n-1)` operator patterns, so the work explodes. It also re-evaluates shared prefixes many times.

## 4. Optimal Approach (step by step)

Pattern: **DFS backtracking with running value and last term**.

- Build the expression from left to right. At position `pos`, choose the end of the next number, so the number is `num[pos:end]`.
- If the number has more than one digit and starts with `'0'`, stop extending it, because any longer number would have a leading zero.
- The first number becomes the starting value and the starting `last` term.
- For a later number `x`:
  - `+`: new value = `value + x`, new `last` = `x`.
  - `-`: new value = `value - x`, new `last` = `-x`.
  - `*`: multiplication must bind to the previous term. Undo the previous term and add the multiplied term:
    - new value = `value - last + last * x`
    - new `last` = `last * x`
- When `pos == num.size()`, add the expression to the answer if `value == target`.
- Return all answers.

Why it works: `last` is the value of the most recent term as it currently contributes. For `2+3*2`, after `2+3`, value is 5 and last is 3. Applying `*2` gives `5 - 3 + 3*2 = 8`, which correctly treats `3*2` as one term.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
    vector<string> answers;
    string num;
    long long target = 0;
    int n = 0;

    void dfs(int pos, const string& expr, long long value, long long last) {
        if (pos == n) {
            if (value == target) answers.push_back(expr);
            return;
        }

        for (int end = pos + 1; end <= n; ++end) {
            string part = num.substr(pos, end - pos);
            if (part.size() > 1 && part[0] == '0') break;
            long long number = stoll(part);

            if (pos == 0) {
                dfs(end, part, number, number);
            } else {
                dfs(end, expr + "+" + part, value + number, number);
                dfs(end, expr + "-" + part, value - number, -number);
                dfs(end, expr + "*" + part, value - last + last * number, last * number);
            }
        }
    }

public:
    vector<string> addOperators(const string& num_, long long target_) {
        answers.clear();
        num = num_;
        target = target_;
        n = (int)num.size();
        if (n == 0) return answers;
        dfs(0, "", 0, 0);
        return answers;
    }
};

int main() {
    Solution sol;
    for (const auto& s : sol.addOperators("123", 6)) cout << s << " ";
    cout << "\n";
    for (const auto& s : sol.addOperators("232", 8)) cout << s << " ";
    cout << "\n";
    for (const auto& s : sol.addOperators("105", 5)) cout << s << " ";
    cout << "\n";
    for (const auto& s : sol.addOperators("00", 0)) cout << s << " ";
    cout << "\n";
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(4^n) roughly | Each gap has 4 choices: join, `+`, `-`, `*`; building strings adds length cost. |
| Space | O(n) recursion plus output | Depth is the number of digits; answers store full strings. |

## 7. Edge Cases & Common Mistakes

- Leading zeros: break the loop as soon as a multi-digit part starts with `'0'`. Do not just skip that one end.
- Single digit `"0"` is valid.
- The first number has no operator before it; handle it separately.
- `last` for subtraction is `-number`, not `number`.
- Multiplication uses `value - last + last * number`; forgetting to undo `last` is the classic bug.
- Empty input string: return an empty list.
- Duplicate expressions cannot happen because each split and operator choice is unique.
- Very large numbers: use `long long`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Target Sum (only `+` and `-`)** - no multiplication or joining - use DFS or subset-sum DP over signed values.
- **24 Game** - four numbers and `+ - * /` with parentheses - backtracking over pairs and results.
- **Basic Calculator** - the reverse direction: evaluate a finished expression - stack or recursive descent parser.
- **Insert only one operator** - choose one gap and one operator - simple O(n) scan instead of full DFS.
- **Count expressions instead of listing them** - return the number of valid expressions - same DFS with a counter.
- **Constraint change: no multiplication** - remove the `last` logic and keep only `value` and the expression string.
- **Constraint change: digits may be rearranged** - sort or permute the digits first - deduplicate results with a set.
- **Expression with exponentiation** - `^` binds tighter than `*` - carry more than one previous term or parse with the correct precedence.
- **Reverse the problem: given a target number, build the digit string** - constraint changed from search to construction - generate all short expressions and group them by target.

## 9. Quick Revision Notes

- Track `(pos, expression, value, last)`.
- First number: value = last = number.
- `+` adds, `-` adds negative, `*` does `value - last + last * x`.
- Reject multi-digit parts starting with `0` by breaking the loop.
- Add to answers only when all digits are used and value equals target.

## 10. Interview Tips

- Explain `last` with `2+3*2`; that single example proves you understand precedence.
- Say why joining digits is a fourth choice at every gap.
- Mention the leading-zero rule and show the `break`, not `continue`.
- Test `"105"`, `"00"`, and a single digit before declaring done.
