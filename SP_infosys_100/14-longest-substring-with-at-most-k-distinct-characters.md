# 14. Longest Substring with At Most K Distinct Characters

**Difficulty:** Medium | **Pattern:** Sliding Window + Hash Map | **One-line idea:** Grow the window to the right, and shrink from the left whenever it has more than K distinct characters.

## 1. Problem (simple words)

You are given a string `s` and an integer `k`.
Find the length of the **longest substring** that contains **at most `k` distinct characters**.

Input: string `s` and integer `k`.
Output: one integer, the maximum length.

Constraints: `1 <= len(s) <= 10^5`, `s` contains letters or ASCII characters,
and `0 <= k <= 26` (or larger if the alphabet is bigger).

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

For every start `i`, extend the end `j` while the number of distinct characters is `<= k`.
Update the best length.
There are `O(n^2)` substrings, so time is `O(n^2)` and space is `O(alphabet)`.
This is too slow for `10^5` characters.

## 4. Optimal Approach (step by step)

Name: **Sliding Window with a frequency map**.

Keep a window `[left, right]` and a map `count` of character frequencies inside it.
For each `right`:

- Add `s[right]` to the window (`count[ch] += 1`).
- While the window has more than `k` distinct characters:
  - Remove `s[left]` from the window (`count` decreases).
  - If its count becomes `0`, delete it from the map.
  - Move `left` one step right.
- Now the window is valid, so update `best = max(best, right - left + 1)`.

Why it works: the window always represents a valid substring. When it becomes invalid,
we shrink only from the left until it is valid again. Since `left` never moves backward,
each index enters and leaves the window once.

Dry run on sample 1, `s = "eceba"`, `k = 2`:

| right | char | Window | Distinct | Action | Best |
|-------|------|--------|----------|--------|------|
| 0 | e | e | 1 | valid | 1 |
| 1 | c | ec | 2 | valid | 2 |
| 2 | e | ece | 2 | valid | 3 |
| 3 | b | eceb | 3 | shrink to ceb | 3 |
| 4 | a | ceba | 3 | shrink to eba | 3 |

Answer `3`.

Pseudo-code:
```
left = 0
count = {}
best = 0
for right, ch in enumerate(s):
    count[ch] = count.get(ch, 0) + 1
    while len(count) > k:
        lc = s[left]
        count[lc] -= 1
        if count[lc] == 0:
            del count[lc]
        left += 1
    best = max(best, right - left + 1)
```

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

| Time | Space | Reason |
|------|-------|--------|
| O(n) | O(k) or O(alphabet) | Each character is added once and removed at most once; the map holds at most `k + 1` keys. |

## 7. Edge Cases & Common Mistakes

- `k = 0`: return `0` immediately.
- `k` larger than the number of distinct characters: the whole string is valid.
- Empty string: the loop simply returns `0`.
- Delete a key when its count becomes `0`; otherwise `count.size()` is wrong.
- Shrink with `while`, not `if`, because several removals may be needed.
- Window length is `right - left + 1`, a common off-by-one trap.
- Case sensitivity: `'A'` and `'a'` are different characters.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Longest Substring Without Repeating Characters** - set `k = 1` but distinct count must be exact - use a set and shrink on duplicates.
- **Exactly K Distinct Characters** - compute `atMost(k) - atMost(k-1)` for a clean count of exactly `k`.
- **Fruit Into Baskets** - `k = 2` - the same sliding window with two fruit types.
- **Longest Repeating Character Replacement** - allow `k` replacements - shrink when `window - maxFreq > k`.
- **Minimum Window Substring** - find the smallest window containing a target - shrink while valid.
- **Maximum Consecutive Ones III** - at most `k` zeros can flip - window over a binary array.
- **Longest Subarray with Sum <= K (non-negative)** - numeric version - grow and shrink by sum.
- **Reverse the problem:** shortest substring with at most `k` distinct - also sliding window, but shrink while valid and record when still valid.
- **Constraint change:** huge alphabet - use a hash map instead of a fixed array.
- **Longest Substring with At Most Two Distinct** - fix `k = 2`; often asked as the "fruit" story.

## 9. Quick Revision Notes

- Window `[left, right]`, map of character counts.
- Add right character, shrink left while `distinct > k`.
- Delete keys when their count hits zero.
- Update answer after the window is valid.
- Length formula: `right - left + 1`.
- Each index is visited at most twice, so overall `O(n)`.

## 10. Interview Tips

- State clearly that the window always stays valid after shrinking.
- Explain the `while` loop with a case that needs two removals.
- Mention that the map size is at most `k + 1`, which keeps memory small.
- Test `k = 0`, empty string, and one repeated character.
