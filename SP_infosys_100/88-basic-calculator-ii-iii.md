# 88. Basic Calculator II / III

**Difficulty:** Medium | **Pattern:** Stack / Recursive Descent Parsing | **One-line idea:** Handle `*` and `/` before `+` and `-`; for parentheses, solve the inside part first.

## 1. Problem (simple words)

We are given a math expression as a string. We need to calculate its value.

**Real-life example:** Like using a calculator app: you must do multiply/divide before add/subtract, and you must solve brackets first.

**What we need to return:** The integer result of the expression.

**Input/constraints in plain words:**
- Calculator II: has numbers, spaces, `+ - * /`, no parentheses.
- Calculator III: also has parentheses `(` `)` and can have unary signs like `-(2+3)`.
- Division cuts toward zero (for example `-3/2 = -1`).
- Do not use built-in `eval`.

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

A simple left-to-right calculation fails because `2+3*4` should not be `(2+3)*4`. For parentheses, you might try to repeatedly find and replace inner brackets, but that is messy and slow. We need a clear rule for operator priority.

## 4. Optimal Approach (step by step)

### The simple idea
For Calculator II, use a stack (a list where we can add/remove from end). Treat `+` and `-` as pushing numbers, and `*`/`/` as changing the last number. For Calculator III, use recursive descent (a fancy name for: write small functions that follow math rules). It naturally handles parentheses.

### Real-life analogy
Think of sorting tasks by priority. Multiplication/division are urgent tasks that must be done before addition/subtraction. Parentheses are a "do this small task first" box.

### Step-by-step procedure

**Calculator II (stack):**
1. **Read number characters** until you see an operator or end.
2. **Apply previous operator.** `+` pushes `num`, `-` pushes `-num`, `*` multiplies stack top, `/` divides stack top toward zero.
3. **Update operator** to current one and reset number.
4. **Sum stack** at the end.

**Calculator III (recursive descent):**
1. **Expression handles `+` and `-`.** It calculates terms and combines them.
2. **Term handles `*` and `/`.** It calculates factors and combines them.
3. **Factor handles number, sign, or parentheses.** If it sees `(`, it calls expression again until `)`.
4. **This structure enforces priority.** Multiplication is inside term, so it happens before expression adds/subtracts.

### Small example: see data change

Calculator II: `s = "3+2*2"`

| Step | Current number | Operator seen | Stack after action | What happened |
|------|----------------|---------------|--------------------|---------------|
| 1 | 3 | `+` | [3] | Push +3 |
| 2 | 2 | `*` | [3,2] | Push +2, next is multiply |
| 3 | 2 | end | [3,4] | Multiply top: 2*2=4 |
| 4 | - | - | sum = 7 | Add stack values |

Calculator III: `"1-(2+3)"` becomes factor sees `(`, computes `2+3=5`, returns 5, then `1-5=-4`.

### Pseudo-code

```text
Calculator II:
    stack = empty, num = 0, op = '+'
    for each char in string + end marker:
        if digit: num = num*10 + digit
        if char is operator or end:
            if op == '+': push num
            if op == '-': push -num
            if op == '*': stack top = stack top * num
            if op == '/': stack top = truncate(stack top / num)
            op = char, num = 0
    return sum(stack)

Calculator III:
    parseExpression: value = parseTerm; while + or -: combine with next term
    parseTerm: value = parseFactor; while * or /: combine with next factor
    parseFactor: handle sign; if '(' return parseExpression; else read number
```

### Why this is easy to remember

- **II = stack by operator.** `*`/`/` fix top, `+`/`-` push new value.
- **III = grammar levels.** Expression > Term > Factor.
- **Parentheses mean "solve inside first".** Factor calls expression.
- **Truncate toward zero.** Important for negative division.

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

| Measure | Value | Plain-language reason |
|---------|-------|-----------------------|
| Time (II / III) | O(n) / O(n) | We read each character a constant number of times. |
| Space (II / III) | O(n) / O(n) | Calculator II uses a stack; Calculator III uses recursion calls for nested brackets. |

## 7. Edge Cases & Common Mistakes

- **Spaces:** ignore them.
- **Multi-digit numbers:** build number as `num*10 + digit`.
- **Division toward zero:** `-3/2` should be `-1`, not `-2`.
- **Unary minus in III:** handle `-(...)` or `-5`.
- **Last number:** process it at end of string (sentinel/loop end).
- **Parentheses matching:** after parsing inside `(`, move past `)`.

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

- Calculator II: stack + previous operator.
- Calculator III: expression/term/factor recursion.
- `*` and `/` have higher priority than `+` and `-`.
- Always handle division toward zero.

## 10. Interview Tips

- Start with Calculator II, then extend idea to III.
- Write the grammar levels for III; it shows clarity.
- Test with spaces, negative division, and parentheses.
- Say "no eval" and explain why manual parsing is needed.
