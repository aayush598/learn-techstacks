# 92. Expression Add Operators

## 1. Problem (simple words)

You are given a string of digits, like `"123"`, and a target number, like `6`. You need to put `+`, `-`, or `*` between digits so the final math result equals the target. You can also join digits together to make a bigger number, like `"12"`.

- **Real-life example:** Imagine you have number cards in a fixed order on a table. You can place operator cards between them to make an equation that reaches a target score.
- **What we need to return:** All valid expression strings that evaluate to the target.
- **Input/constraints in plain words:**
  - `num` is a string of digits.
  - `target` is an integer.
  - Use all digits in the same order.
  - Allowed operators are `+`, `-`, `*`.
  - A number cannot start with `0` unless the number is just `"0"`.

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
Explanation: Both evaluate to 8; multiplication happens before addition.
```

Example 3
```
Input:  num = "105", target = 5
Output: ["1*0+5", "10-5"]
Explanation: 1*0+5 = 5 and 10-5 = 5. "05" is not allowed.
```

Example 4
```
Input:  num = "00", target = 0
Output: ["0+0", "0-0", "0*0"]
Explanation: Each single "0" is valid, but "00" as one number is not.
```

## 3. Brute Force Idea

Try every way to split the digits and every way to put operators between parts. Then calculate each expression and keep the ones equal to target. This creates too many expressions and repeats a lot of work. It is slow because choices grow quickly as the string gets longer.

## 4. Optimal Approach (step by step)

### The simple idea

We build the expression from left to right. At each position, we decide how many digits to take for the next number. Then we try adding `+`, `-`, or `*` before it (except for the first number). For multiplication, we remember the last number added/subtracted so we can fix the calculation.

### Real-life analogy

Think of writing a calculator equation one piece at a time. When you add `*2` at the end, it should multiply only the last number, not the whole result so far. So you keep the last piece separate in your mind.

### Step-by-step procedure

1. **Start at position 0.** Pick the first number by taking 1 digit, 2 digits, etc., as long as it does not have a bad leading zero.
2. **Save current result and last piece.** Keep `value` as the total value so far, and `last` as the last term (the last number's effect). For the first number, both are that number.
3. **Try operators for next numbers.** For each next number `x`:
   - `+x`: new value = `value + x`, new last = `x`.
   - `-x`: new value = `value - x`, new last = `-x`.
   - `*x`: remove old last effect and multiply it: new value = `value - last + last * x`, new last = `last * x`.
4. **Stop bad leading zeros.** If a number part starts with `'0'` and has more than one digit, do not extend it further.
5. **Check at the end.** When you have used all digits, if `value == target`, save the expression.

### Small example: see data change

Example: `num = "232"`, `target = 8`

| Step | Expression built | Current value | Last term | What happened |
|------|------------------|---------------|-----------|---------------|
| 1 | `2` | 2 | 2 | First number chosen |
| 2 | `2+3` | 5 | 3 | Added 3 |
| 3 | `2+3*2` | 8 | 6 | Did `5 - 3 + 3*2 = 8`, multiplication fixed |
| 4 | `2+3*2` | 8 | 6 | All digits used and value is 8, save it |

Another valid path gives `2*3+2 = 8`.

### Pseudo-code

```text
answers = empty list

function dfs(position, expression, value, last):
    if position is at end of num:
        if value == target:
            save expression
        return

    for end from position+1 to end of num:
        part = digits from position to end-1
        if part has leading zero and length > 1:
            break
        number = value of part

        if position == 0:
            dfs(end, part, number, number)
        else:
            dfs(end, expression + "+" + part, value + number, number)
            dfs(end, expression + "-" + part, value - number, -number)
            dfs(end, expression + "*" + part, value - last + last*number, last*number)

start dfs from position 0
```

### Why this is easy to remember

- **Build left to right:** choose the next number chunk.
- **Remember `last`:** multiplication needs the last term, not the whole value.
- **Multiply fix:** `value - last + last * x`.
- **Leading zero rule:** `"0"` is okay, `"05"` is not.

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

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | About O(4^n) | At each gap we can join digits or place `+`, `-`, `*`; many paths are explored. |
| Space | O(n) recursion + output | Recursion goes as deep as the number of digits; answers also take space. |

## 7. Edge Cases & Common Mistakes

- **Leading zero:** `"05"` is invalid. If a part starts with `'0'` and is longer than 1, break.
- **Multiplication bug:** Forgetting `value - last + last * x` gives wrong answers.
- **First number:** The first number has no operator before it.
- **Negative target or large values:** Use 64-bit integers (`long long`).
- **Single digit:** `num="5", target=5` should return `["5"]`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Target Sum (only `+` and `-`)** - no multiplication or joining - simpler DFS or counting method.
- **24 Game** - four numbers and `+ - * /` with parentheses - try combining pairs in different ways.
- **Basic Calculator** - evaluate a finished expression - use a stack or careful parsing.
- **Count expressions instead of listing them** - return only the number - same DFS but add to a counter.
- **No multiplication allowed** - remove the `last` trick and keep only `+` and `-`.
- **Digits may be rearranged** - first create permutations, then build expressions; avoid duplicates.
- **Expression with division or power** - operator rules change - handle operator priority carefully.
- **Build expression for a target** - reverse thinking from search to construction - generate and group expressions by value.

## 9. Quick Revision Notes

- Track: position, expression string, current value, last term.
- First number starts the expression.
- `+` and `-` are easy; `*` needs `value - last + last * x`.
- Break on bad leading zeros.
- Save expression only when all digits are used and value matches target.

## 10. Interview Tips

- Explain multiplication with the `2+3*2` example; it shows you understand the tricky part.
- Mention the leading-zero rule clearly.
- Say you use backtracking (try choices and come back).
- Test with `"105"` and `"00"` because they catch common bugs.
