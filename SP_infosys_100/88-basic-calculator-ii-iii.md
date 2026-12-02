# 88. Basic Calculator II / III

**Difficulty:** Medium | **Pattern:** Stack / Recursive Descent Parsing | **One-line idea:** Evaluate left to right with a stack for II, and use grammar levels plus parenthesis recursion for III.

## 1. Problem (simple words)

You get a string with numbers, spaces, and operators. Return the value of the expression.

- Calculator II: operators are `+`, `-`, `*`, `/`. There are no parentheses. Division truncates toward zero, so `5 / 2 = 2` and `-5 / 2 = -2`.
- Calculator III: same operators, but parentheses `( )` are allowed, and unary plus or minus can appear, for example `- (3 + 1)`.
- Input: a string expression. Output: one integer.
- Constraint: string length up to `10^5` for II and typically up to `10^4` for III. Do not use `eval`.

## 2. Sample Input / Output

Calculator II examples:

```
Input:  "3+2*2"
Output: 7
Explanation: 3 + (2*2) = 7.
```

```
Input:  " 3+5 / 2 "
Output: 5
Explanation: 5 / 2 truncates to 2, so 3 + 2 = 5.
```

Calculator III examples:

```
Input:  "(1+(4+5+2)-3)+(6+8)"
Output: 23
Explanation: Inner part is 1+11-3 = 9, then 9 + 14 = 23.
```

```
Input:  "1-( 2+3 )"
Output: -4
Explanation: The bracket gives 5, so 1 - 5 = -4.
```

## 3. Brute Force Idea

A plain left-to-right scan fails because `*` and `/` must happen before `+` and `-`. Repeatedly finding and replacing the innermost pair of parentheses is O(n^2) and messy with unary signs. We need one pass that respects precedence.

## 4. Optimal Approach (step by step)

### Calculator II: stack of pending values

Pattern: **operator stack by value**.

- Keep `result_stack`, the current number `num`, and the last operator `op`.
- When a new operator or the end is reached:
  - `+`: push `num`.
  - `-`: push `-num`.
  - `*`: multiply the top by `num`.
  - `/`: replace the top by `truncated_divide(top, num)`.
- At the end, sum the stack.
- Why it works: `+` and `-` become separate signed terms. `*` and `/` only change the term directly before them, so precedence is respected in one pass.

Dry run of `3+2*2`:

| Seen | Action | Stack |
|------|--------|-------|
| `3`, then `+` | push 3 | [3] |
| `2`, then `*` | push 2 | [3, 2] |
| `2`, then end | top *= 2 | [3, 4] |

Sum = 7.

### Calculator III: recursive descent

Pattern: **grammar levels + recursion on parentheses**.

- `expression = term (('+' or '-') term)*`
- `term = factor (('*' or '/') factor)*`
- `factor = optional '+'/'-' then a number or '(' expression ')'`
- Each level loops while its own operator is present, so `*` binds tighter than `+`.
- A `(` calls the expression parser again, and `)` returns the inner value.
- Unary signs are handled in `factor`.
- Why it works: the grammar gives precedence by structure instead of by a stack, and recursion naturally handles nested brackets.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
    static long long truncateDivide(long long a, long long b) {
        long long q = llabs(a) / llabs(b);
        return ((a >= 0) == (b >= 0)) ? q : -q;
    }

public:
    long long calculateII(const string& expression) {
        vector<long long> st;
        long long num = 0;
        char op = '+';

        for (size_t i = 0; i <= expression.size(); ++i) {
            char c = (i < expression.size()) ? expression[i] : ' ';
            if (isdigit(static_cast<unsigned char>(c))) {
                num = num * 10 + (c - '0');
            } else if (c == ' ') {
                continue;
            }

            if (i == expression.size() || (!isdigit(static_cast<unsigned char>(c)) && c != ' ')) {
                if (op == '+') st.push_back(num);
                else if (op == '-') st.push_back(-num);
                else if (op == '*') st.back() *= num;
                else if (op == '/') st.back() = truncateDivide(st.back(), num);
                op = c;
                num = 0;
            }
        }

        long long ans = 0;
        for (long long v : st) ans += v;
        return ans;
    }

    long long calculateIII(string expression) {
        expression.erase(remove_if(expression.begin(), expression.end(),
                                   [](char c) { return c == ' '; }), expression.end());
        int pos = 0;

        function<long long()> parseExpression;
        function<long long()> parseTerm;
        function<long long()> parseFactor;

        parseExpression = [&]() -> long long {
            long long value = parseTerm();
            while (pos < (int)expression.size() && (expression[pos] == '+' || expression[pos] == '-')) {
                char oper = expression[pos++];
                long long other = parseTerm();
                value = (oper == '+') ? value + other : value - other;
            }
            return value;
        };

        parseTerm = [&]() -> long long {
            long long value = parseFactor();
            while (pos < (int)expression.size() && (expression[pos] == '*' || expression[pos] == '/')) {
                char oper = expression[pos++];
                long long other = parseFactor();
                if (oper == '*') value *= other;
                else value = truncateDivide(value, other);
            }
            return value;
        };

        parseFactor = [&]() -> long long {
            int sign = 1;
            while (pos < (int)expression.size() && (expression[pos] == '+' || expression[pos] == '-')) {
                if (expression[pos] == '-') sign = -sign;
                ++pos;
            }
            if (pos < (int)expression.size() && expression[pos] == '(') {
                ++pos; // '('
                long long value = parseExpression();
                ++pos; // ')'
                return sign * value;
            }
            long long num = 0;
            while (pos < (int)expression.size() && isdigit(static_cast<unsigned char>(expression[pos]))) {
                num = num * 10 + (expression[pos] - '0');
                ++pos;
            }
            return sign * num;
        };

        return parseExpression();
    }
};

int main() {
    Solution sol;

    cout << "Calculator II:\n";
    cout << sol.calculateII("3+2*2") << "\n";      // 7
    cout << sol.calculateII(" 3+5 / 2 ") << "\n";   // 5
    cout << sol.calculateII("1-2+3*4/2") << "\n";  // 5

    cout << "Calculator III:\n";
    cout << sol.calculateIII("(1+(4+5+2)-3)+(6+8)") << "\n"; // 23
    cout << sol.calculateIII("1-( 2+3 )") << "\n";           // -4

    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time (II / III) | O(n) / O(n) | Every character is read a constant number of times. |
| Space (II / III) | O(n) / O(n) | Stack of terms; recursion depth can reach the number of open brackets. |

## 7. Edge Cases & Common Mistakes

- Spaces can appear anywhere; skip them, do not stop at them.
- Multi-digit numbers must be built with `num = num * 10 + digit`.
- Division truncates toward zero; in C++ integer division also truncates toward zero for integers, but be careful with custom handling and negative numbers.
- Division by zero is invalid input; mention this check in an interview.
- Calculator II has no unary minus in its usual statement. Calculator III does, so handle `+`/`-` before a factor.
- A trailing sentinel character or end-of-input handling is the trick that flushes the last number.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Basic Calculator I** - only `+` and `-`, with parentheses - one running sum and a sign that flips inside brackets.
- **Basic Calculator III** - add parentheses and unary signs to II - recursive descent by expression/term/factor grammar.
- **Expression Add Operators** - insert operators into a digit string to hit a target - DFS with a `last` term to fix multiplication precedence.
- **Evaluate Reverse Polish Notation** - operators come after operands - use a single stack, no precedence rules.
- **Basic Calculator with variables (IV)** - letters hold expressions - replace variables first, then use polynomial maps.
- **Reverse the problem: build an expression for a target value** - constraint changed from evaluate to construct - backtrack over operator choices and check the value.
- **Constraint change: only `+` and `-` allowed** - drop the term level and keep one accumulator with a sign.
- **Fraction Calculator** - keep exact rational results - store numerator and denominator and reduce by gcd.
- **Valid Parentheses** - check bracket matching before evaluation - stack of opening brackets.

## 9. Quick Revision Notes

- II: one pass, stack of signed terms, `*`/`/` modify the top only.
- III: expression -> term -> factor, with recursion on `(`.
- Truncate division toward zero for negatives.
- Append a space/sentinel to flush the final number.
- Handle unary signs only in the factor level.

## 10. Interview Tips

- Write the grammar for Calculator III before typing code; it shows you understand precedence.
- Explain why `*` can change `stack.back()` directly.
- Test `-5/2` explicitly; truncation toward zero is important.
- Keep Calculator II and III solutions separate; do not try to force one trick for both.
