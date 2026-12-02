# 03. Minimum Window Substring

**Difficulty:** Hard | **Pattern:** Sliding Window | **One-line idea:** Grow the right side until all needed characters are covered, then shrink the left side to get the smallest window.

## 1. Problem (simple words)

You are given two strings: `s` (a big text) and `t` (the characters you need). You need to find the smallest continuous piece of `s` that contains every character in `t`. If a character appears twice in `t`, that piece of `s` must also contain it twice.

**Real-life example:** Imagine you have a shopping list and you walk through a long market street. You want the shortest stretch of street where you can buy every item on your list.

**What we need to return:** The smallest substring (continuous piece) of `s` that covers all characters of `t`. If it is not possible, return `""`.

**Input/constraints in plain words:**
- `s` and `t` are strings.
- Letters matter exactly, including repeats.
- Strings can be long (up to 100,000 characters), so we need an efficient way.
- If no valid window exists, return an empty string.

## 2. Sample Input / Output

Example 1
```
Input:  s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
Explanation: "BANC" contains A, B, and C, and it is shorter than "ADOBEC".
```

Example 2
```
Input:  s = "a", t = "a"
Output: "a"
Explanation: The only character matches exactly.
```

Example 3
```
Input:  s = "aa", t = "aa"
Output: "aa"
Explanation: Both 'a' characters are needed, so the whole string is the answer.
```

## 3. Brute Force Idea

Try every possible start and end in `s`, then check whether that piece has all characters of `t`. There are many possible pieces, and checking each one takes time. This becomes very slow for long strings.

## 4. Optimal Approach (step by step)

### The simple idea

Use a moving window (a start and end) over string `s`. Expand the right end until the window has everything needed. Then shrink the left end as much as possible while the window is still valid. Every time it is valid, check if it is the smallest so far.

### Real-life analogy

You are collecting items from a shopping list while walking forward. Once you have all items, you try moving the start forward to drop unnecessary shops. You can only do this while you still have all items.

### Step-by-step procedure

1. Count what `t` needs. For example, `t = "ABC"` needs A:1, B:1, C:1.
2. Set `left = 0`, an empty window count, `formed = 0`, and `required = number of different characters needed`.
3. Move `right` across `s` one character at a time. Add that character to the window count.
4. If this character is needed and its window count now matches the needed count, increase `formed`.
5. When `formed == required`, the window is valid. Now save it if it is smaller than the best answer so far.
6. Then try to shrink from the left: remove `s[left]` from the window. If that makes a needed character count too small, decrease `formed`. Move `left` forward and repeat while still valid.
7. After checking all characters, return the best window, or `""` if none was found.

### Small example: see data change

Sample: `s = "ADOBECODEBANC", t = "ABC"` (need A:1, B:1, C:1, required=3)

| Step | right char | Window (left..right) | formed | Valid? | Best answer |
|------|------------|----------------------|--------|--------|-------------|
| 1-4 | A,D,O,B | "ADOB" | 2 | No | "" |
| 5 | E | "ADOBE" | 2 | No | "" |
| 6 | C | "ADOBEC" | 3 | Yes | "ADOBEC" (len 6) |
| 7 | shrink left | "DOBEC" | 2 | No | "ADOBEC" |
| ... | move right to next A,B,C | reaches "CODEBA" | 3 | Yes | "CODEBA" (len 6) |
| ... | shrink more near end | "BANC" | 3 | Yes | "BANC" (len 4) |

The final smallest valid window is `"BANC"`.

### Pseudo-code

```text
need = count characters in t
required = number of keys in need
window = empty count
formed = 0, left = 0
best = empty

for right from 0 to end of s:
    add s[right] to window
    if s[right] is needed and window count matches need:
        formed = formed + 1

    while formed == required:
        if this window is smaller:
            best = this window
        remove s[left] from window
        if s[left] is needed and window count becomes too small:
            formed = formed - 1
        left = left + 1

return best
```

### Why this is easy to remember

- Expand right to become valid.
- Shrink left to become as small as possible.
- `formed` tells you when you have all required characters.
- Counts matter: "AA" needs two A's, not just one.
- Both pointers only move forward, so it is efficient.

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

string minWindow(const string& s, const string& t) {
    if (s.empty() || t.empty()) return "";

    unordered_map<char, int> need;
    for (char c : t) ++need[c];

    unordered_map<char, int> window;
    int required = static_cast<int>(need.size());
    int formed = 0;
    int left = 0;
    int bestLen = INT_MAX;
    int bestLeft = 0;

    for (int right = 0; right < static_cast<int>(s.size()); ++right) {
        char ch = s[right];
        ++window[ch];
        if (need.count(ch) && window[ch] == need[ch]) {
            ++formed;
        }

        while (formed == required) {
            if (right - left + 1 < bestLen) {
                bestLen = right - left + 1;
                bestLeft = left;
            }

            char leftCh = s[left];
            --window[leftCh];
            if (need.count(leftCh) && window[leftCh] < need[leftCh]) {
                --formed;
            }
            ++left;
        }
    }

    return bestLen == INT_MAX ? "" : s.substr(bestLeft, bestLen);
}

int main() {
    cout << minWindow("ADOBECODEBANC", "ABC") << "\n"; // BANC
    cout << minWindow("a", "a") << "\n";               // a
    cout << minWindow("aa", "aa") << "\n";             // aa
    return 0;
}
```

## 6. Complexity

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | O(n + m) | `left` and `right` each move forward through `s` at most once. |
| Space | O(n + m) | We store character counts for `t` and the current window. |

## 7. Edge Cases & Common Mistakes

- If `t` is longer than `s`, answer is `""`.
- Repeated characters in `t` must be counted. A simple "seen or not seen" check is not enough.
- Increase `formed` only when a count becomes exactly enough.
- Decrease `formed` only when a needed count drops below what is required.
- Characters not in `t` can be inside the window; they do not make it invalid.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Minimum Window Subsequence** - order matters, not just counts - use dynamic programming (building answer from smaller parts) or two pointers in order.
- **Longest Substring Without Repeating Characters** - shrink when a duplicate appears - window with a set.
- **Longest Substring with At Most K Distinct Characters** - grow and shrink by distinct count.
- **Permutation in String** - fixed window of length `len(t)` - compare counts.
- **Find All Anagrams in a String** - fixed window with count match - collect start indexes.
- **Smallest Subarray with Sum >= K** - numeric version - grow right, shrink left.
- **Reverse the problem: smallest window NOT containing t** - find longest window avoiding needed chars - opposite logic.
- **Subarrays with K Different Integers** - exactly K via atMost difference.
- **Replace Substring for Balanced String** - shrink a window so outside counts are balanced.

## 9. Quick Revision Notes

- Count needed characters from `t`.
- Expand right to include characters.
- When valid, shrink left to minimize.
- `formed == required` means the window is valid.
- Handle repeats with counts, not just presence.

## 10. Interview Tips

- Say clearly: "expand to satisfy, shrink to optimize."
- Explain why character counts are needed for duplicates.
- Mention that pointers only move forward, giving linear time.
- Test with duplicate characters like `s="aa", t="aa"`.
