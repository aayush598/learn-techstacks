# 40. Longest Valid Parentheses

**Difficulty:** Hard | **Pattern:** Stack of indices | **One-line idea:** Keep a stack of unmatched positions; the gap after a match is the valid length.

## 1. Problem (simple words)

You get a string of only `(` and `)`. A substring is valid if every `)` has a matching
`(` before it and the brackets are balanced. Find the length of the longest valid
parentheses substring. It must be a continuous part of the string.

Input: string `s`. Output: integer length.
Constraints: length up to `3 * 10^4` or more.

## 2. Sample Input / Output

Example 1
```
Input: s = "(()"
Output: 2
Explanation: The longest valid substring is "()".
```

Example 2
```
Input: s = ")()())"
Output: 4
Explanation: The longest valid substring is "()()".
```

Example 3
```
Input: s = "()(())"
Output: 6
Explanation: The whole string is valid.
```

Example 4
```
Input: s = ""
Output: 0
Explanation: An empty string has no valid substring.
```

## 3. Brute Force Idea

Check every substring and test if it is balanced. There are `O(n^2)` substrings and
each check costs `O(n)`, giving `O(n^3)`. Too slow. A stack solves it in one pass.

## 4. Optimal Approach (step by step)

Pattern: **stack with a base index**. The stack stores indices of unmatched `(` and
sometimes a "base" index that marks where the current valid run starts.

Algorithm:
1. Push `-1` onto the stack. This is the base before the string starts.
2. Scan each character with index `i`:
   - If `(`, push `i`.
   - If `)`, pop the stack.
     - If the stack becomes empty, this `)` cannot be matched. Push `i` as the new base.
     - Else the valid run is from `stack.top() + 1` to `i`, length `i - stack.top()`.
3. Keep the maximum length seen.

Why it works: the index under the top is the last position that could not be matched.
Everything after it forms a valid run ending at `i`.

Dry run on sample 2, `s = ")()())"`:
| i | char | stack after | best |
|---|------|-------------|------|
| 0 | `)` | [0] | 0 |
| 1 | `(` | [0,1] | 0 |
| 2 | `)` | [0] | 2 |
| 3 | `(` | [0,3] | 2 |
| 4 | `)` | [0] | 4 |
| 5 | `)` | [5] | 4 |

Answer 4.

Pseudo-code:
```
stack = [-1]
best = 0
for i, ch in enumerate(s):
    if ch == '(': stack.push(i)
    else:
        stack.pop()
        if stack.empty(): stack.push(i)
        else: best = max(best, i - stack.top())
return best
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int longestValidParentheses(const string& s) {
    vector<int> st;
    st.push_back(-1);
    int best = 0;

    for (int i = 0; i < (int)s.size(); ++i) {
        if (s[i] == '(') {
            st.push_back(i);
        } else {
            st.pop_back();
            if (st.empty()) {
                st.push_back(i); // new base
            } else {
                best = max(best, i - st.back());
            }
        }
    }

    return best;
}

int main() {
    cout << longestValidParentheses("(()") << "\n";
    cout << longestValidParentheses(")()())") << "\n";
    cout << longestValidParentheses("()(())") << "\n";
    cout << longestValidParentheses("") << "\n";
    return 0;
}
```

Output:
```
2
4
6
0
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n) | O(n) | One scan; stack can hold up to n indices. |

## 7. Edge Cases & Common Mistakes

- Empty string: answer 0.
- All `)`: stack keeps resetting, answer 0.
- All `(`: nothing closes, answer 0.
- Push `i` when the stack becomes empty after a `)`; this is the new base.
- Do not pop from an empty stack without the `-1` base trick.
- Length is `i - stack.back()`, not `i - stack.back() + 1`; the base is excluded.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Valid Parentheses (whole string)** - use a counter or stack; return true/false.
- **Longest Valid Parentheses with DP** - `dp[i]` = longest valid ending at `i`; look back for matching `(`.
- **Remove Invalid Parentheses** - BFS or backtracking to list all valid results.
- **Minimum Add to Make Parentheses Valid** - count unmatched opens and closes.
- **Generate Parentheses** - backtracking over all balanced strings of length `2n`.
- **Multiple bracket types** - stack must store both character and index.
- **Score of Parentheses** - stack or recursion; `()` scores 1, nesting doubles.
- **Minimum Remove to Make Valid** - mark indices to delete using a stack.
- **Reverse problem: longest invalid substring** - not simply `n - answer`; use intervals of validity.
- **At most k flips** - sliding window counting unbalanced brackets.

## 9. Quick Revision Notes

- Start stack with `-1`.
- `(` pushes its index.
- `)` pops; empty stack means push current index as new base.
- On a non-empty stack, update with `i - stack.back()`.
- Everything after the base index is a valid run.

## 10. Interview Tips

- Explain the meaning of the bottom index: the last unmatched position.
- Use the dry run table; it makes the reset rule obvious.
- Mention the DP alternative briefly to show breadth.
- Time budget: 4 minutes for idea, 8 minutes for code, 3 minutes for edge cases.
