# 40. Longest Valid Parentheses

**Difficulty:** Hard | **Pattern:** Stack of indices | **One-line idea:** Use a stack to remember unmatched positions; the gap after a match gives valid length.

## 1. Problem (simple words)

You get a string made of only `(` and `)`. A valid parentheses part means every `(` is closed by a `)` in the right order. Find the length of the longest valid continuous part (substring).

**Real-life example:** Think of opening and closing boxes. You can only close a box that was opened before. A valid sequence has no open box left unclosed in that part.

**What we need to return:** The length (a number), not the substring itself.

**Input/constraints in plain words:**
- String `s` contains only `(` and `)`.
- We need a continuous substring.
- Return 0 if there is no valid substring.
- String can be long, so we want an efficient one-pass solution.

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

Check every possible substring and test if it is valid parentheses. There are many substrings, and checking each one also takes time. This becomes too slow.

## 4. Optimal Approach (step by step)

### The simple idea

Use a stack (a last-in, first-out list) that stores indexes. Keep a base index before valid matches. When we see `(`, push its index. When we see `)`, pop one. If stack becomes empty, push current index as new base. If not empty, current valid length is `i - stack.top()`.

### Real-life analogy

Imagine placing bookmarks in a row. A bookmark marks where an unmatched `(` is, or a boundary where matching broke. When a `)` finds a matching `(`, the distance from the last bookmark tells how long the valid group is.

### Step-by-step procedure

1. **Create stack and push -1.** `-1` is the base before string starts.
   - Why: it helps calculate length when a valid substring starts at index 0.
2. **Scan string left to right.** For each index `i` and char `ch`:
3. **If `ch == '('`, push `i`.** 
   - Why: this `(` may be matched later.
4. **If `ch == ')'`, pop stack.** 
   - This removes the last unmatched `(`, or removes base if none.
5. **After pop, check stack.**
   - If empty: push `i` as new base (this `)` cannot be matched).
   - If not empty: valid length is `i - stack.top()`; update best.
6. **Return best length.**

### Small example: see data change

Example 2: `s = ")()())"` (indexes 0..5)

| Step | i | char | Stack after action | best | What happened |
|------|---|------|--------------------|------|---------------|
| Start | - | - | [-1] | 0 | Base is set. |
| 1 | 0 | ) | [0] | 0 | Pop gave empty, so 0 becomes new base. |
| 2 | 1 | ( | [0,1] | 0 | Push '(' index. |
| 3 | 2 | ) | [0] | 2 | Match found, length = 2-0 = 2. |
| 4 | 3 | ( | [0,3] | 2 | Push '(' index. |
| 5 | 4 | ) | [0] | 4 | Match found, length = 4-0 = 4. |
| 6 | 5 | ) | [5] | 4 | Pop gave empty, so 5 becomes new base. |

Answer is `4`.

### Pseudo-code

```text
stack = [-1]
best = 0

for i from 0 to len(s)-1:
    if s[i] == '(':
        stack.push(i)
    else:
        stack.pop()
        if stack is empty:
            stack.push(i)
        else:
            best = max(best, i - stack.top())

return best
```

### Why this is easy to remember

- **Push index for `(`.**
- **Pop on `)`.**
- **Empty after pop means new base.**
- **Not empty means length = `i - stack.top()`.**
- **Start with `-1` base.**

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

| Time | Space | Reason in plain words |
|------|-------|------------------------|
| O(n) | O(n) | We scan the string once. Stack can hold indexes in worst case. |

## 7. Edge Cases & Common Mistakes

- Empty string: answer 0.
- All `(` or all `)`: answer 0.
- Forgetting to push `-1` at start causes wrong lengths.
- When stack becomes empty after popping `)`, push current index as base.
- Length is `i - stack.top()`, not `i - popped_index`.
- The answer must be a continuous substring.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Valid Parentheses (whole string)** - use a counter or stack; return true/false.
- **Longest Valid Parentheses with DP** - `dp[i]` = longest valid ending at `i`.
- **Remove Invalid Parentheses** - BFS or backtracking to list all valid results.
- **Minimum Add to Make Parentheses Valid** - count unmatched opens and closes.
- **Generate Parentheses** - backtracking over all balanced strings of length `2n`.
- **Multiple bracket types** - stack must store character and index.
- **Score of Parentheses** - stack or recursion; `()` scores 1, nesting doubles.
- **Minimum Remove to Make Valid** - mark indices to delete using a stack.
- **Reverse problem: longest invalid substring** - compute from valid intervals.
- **At most k flips** - sliding window counting unbalanced brackets.

## 9. Quick Revision Notes

- Start stack with `-1`.
- `(` pushes its index.
- `)` pops; empty stack means push current index as new base.
- On a non-empty stack, update with `i - stack.top()`.
- One pass gives the answer.

## 10. Interview Tips

- Explain the meaning of the base index; it makes the formula clear.
- Walk through example 2; it shows the reset case.
- Mention the DP alternative briefly if asked.
- Test `)()())`, `(()`, and empty string.
