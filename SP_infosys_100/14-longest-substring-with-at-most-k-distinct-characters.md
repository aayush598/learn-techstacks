# 14. Longest Substring with At Most K Distinct Characters

**Difficulty:** Medium | **Pattern:** Sliding Window + Hash Map | **One-line idea:** Grow the window to the right, and shrink from the left when it has too many different characters.

## 1. Problem (simple words)

We have a string and a number `k`. We want the longest continuous part of the string that has at most `k` different characters.

**Real-life example:** You have a fruit basket that can hold at most `k` different fruit types. You walk along a row of fruits and want the longest row section you can take without having more than `k` types.

**What we need to return:** The length of that longest valid substring (continuous part).

**Input/constraints in plain words:**
- `s` is the string.
- `k` is the maximum number of different characters allowed.
- String can be long (`10^5`).
- `k` can be 0.

## 2. Sample Input / Output

Example 1:
```
Input: s = "eceba", k = 2
Output: 3
Explanation: "ece" has 2 distinct characters and length 3.
```

Example 2:
```
Input: s = "ccaabbb", k = 2
Output: 5
Explanation: "aabbb" has 2 distinct characters and length 5.
```

Example 3:
```
Input: s = "aa", k = 1
Output: 2
Explanation: The whole string has only 1 distinct character.
```

Example 4:
```
Input: s = "abc", k = 0
Output: 0
Explanation: You cannot have any character, so the best is the empty substring.
```

## 3. Brute Force Idea

Try every start and end of a substring. Count how many different characters it has. If it has at most `k`, update answer. This checks many substrings and is too slow for long strings.

## 4. Optimal Approach (step by step)

### The simple idea

Use a sliding window (a moving start and end). Move right end to include characters. If the window has more than `k` different characters, move left end forward until it becomes valid again. A hash map keeps count of each character in the window.

### Real-life analogy

Imagine a train window showing a part of scenery. You widen it to the right. If you see too many different types of things for your rule, you move the left side forward until the view is allowed again.

### Step-by-step procedure

1. **Handle `k==0`.** If `k` is 0, answer is 0.
2. **Set window pointers.** `left = 0`, `best = 0`, and an empty count map.
3. **Move right pointer.** For each character `s[right]`, increase its count in the map.
4. **Shrink if invalid.** While map size (number of different chars) is more than `k`, remove `s[left]` from window by decreasing its count. If count becomes 0, remove it from map. Move `left` right.
5. **Update answer.** Now window is valid. Length is `right-left+1`. Update `best`.
6. **Continue until end.** Return `best`.

### Small example: see data change

Example 1: `s = "eceba", k = 2`

| Step | right | char | Window | Different chars | Action | Best |
|------|-------|------|--------|-----------------|--------|------|
| 1 | 0 | e | "e" | 1 | valid | 1 |
| 2 | 1 | c | "ec" | 2 | valid | 2 |
| 3 | 2 | e | "ece" | 2 | valid | 3 |
| 4 | 3 | b | "eceb" | 3 | remove left chars until "ceb" | 3 |
| 5 | 4 | a | "ceba" | 3 | remove left chars until "eba" | 3 |

Answer is `3`.

### Pseudo-code

```text
if k == 0: return 0

left = 0
best = 0
count = empty map

for right from 0 to end of string:
    add s[right] to count map

    while number of keys in count > k:
        decrease count of s[left]
        if it becomes 0, remove key
        left = left + 1

    best = max(best, right-left+1)

return best
```

### Why this is easy to remember

- Right side expands the window.
- Left side shrinks only when too many different characters.
- Map size tells how many different characters are inside.
- Remove keys when count becomes zero.
- Each character enters and leaves window once.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int longestSubstringKDistinct(const string& s, int k) {
    if (k == 0) return 0;

    unordered_map<char, int> count;
    int left = 0;
    int best = 0;

    for (int right = 0; right < static_cast<int>(s.size()); ++right) {
        ++count[s[right]];

        while (static_cast<int>(count.size()) > k) {
            char leftChar = s[left];
            --count[leftChar];
            if (count[leftChar] == 0) {
                count.erase(leftChar);
            }
            ++left;
        }

        best = max(best, right - left + 1);
    }

    return best;
}

int main() {
    cout << longestSubstringKDistinct("eceba", 2) << "\n";   // 3
    cout << longestSubstringKDistinct("ccaabbb", 2) << "\n"; // 5
    cout << longestSubstringKDistinct("aa", 1) << "\n";      // 2
    cout << longestSubstringKDistinct("abc", 0) << "\n";     // 0
    return 0;
}
```

## 6. Complexity

| Time | Space | Why |
|------|-------|-----|
| O(n) | O(k) or O(alphabet) | Right and left pointers move forward through the string. The map stores at most `k+1` different characters at a time. |

## 7. Edge Cases & Common Mistakes

- `k == 0` should return 0.
- Empty string should return 0.
- Forgetting to erase a key when count becomes 0 makes map size wrong.
- Use `while`, not `if`, for shrinking.
- Window length is `right-left+1`.
- Uppercase and lowercase may be treated as different characters.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Longest Substring Without Repeating Characters** - like `k` distinct but no repeats.
- **Exactly K Distinct Characters** - use `atMost(k) - atMost(k-1)`.
- **Fruit Into Baskets** - same as at most 2 distinct types.
- **Longest Repeating Character Replacement** - window with replacement rule.
- **Minimum Window Substring** - smallest window containing required chars.
- **Maximum Consecutive Ones III** - at most k zeros in binary array.
- **Longest Subarray with Sum <= K (non-negative)** - numeric sliding window.
- **Reverse the problem:** shortest substring with at most k distinct is a different goal.
- **Constraint change:** large alphabet means use hash map, not fixed array.
- **Longest Substring with At Most Two Distinct** - special case `k=2`.

## 9. Quick Revision Notes

- Window has `[left, right]`.
- Add right char to map.
- Shrink while different chars > k.
- Erase map key when count hits 0.
- Update best after window becomes valid.
- O(n) because pointers only move forward.

## 10. Interview Tips

- Explain what "distinct" means with the sample.
- Say why `while` is needed when shrinking.
- Mention the `k==0` case.
- Walk through one shrink step clearly.
