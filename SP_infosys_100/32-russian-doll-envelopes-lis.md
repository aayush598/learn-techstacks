# 32. Russian Doll Envelopes / LIS in O(n log n)

**Difficulty:** Hard | **Pattern:** Sorting + LIS (patience sorting) | **One-line idea:** Sort envelopes so width is handled, then find the longest increasing height chain using binary search.

## 1. Problem (simple words)

### Main problem: Russian Doll Envelopes

You have envelopes. Each envelope has a width and a height. One envelope can go inside another only when **both** width and height are strictly smaller. Find how many envelopes you can put inside one another in one chain.

**Real-life example:** Think of real paper envelopes. A 5x4 envelope cannot go into a 6x4 envelope because heights are equal. It can go into a 6x7 envelope because both are bigger.

**What we need to return:** The maximum number of envelopes in one nesting chain.

**Input/constraints in plain words:**
- Input is a list of `[width, height]` pairs.
- Both dimensions must be strictly smaller to fit inside.
- There can be many envelopes (up to around 100000), so a slow `n*n` solution may be too slow.

### Second problem: Longest Increasing Subsequence in O(n log n)

Given a list of numbers, find the length of the longest strictly increasing subsequence (numbers going up, not necessarily next to each other) in `O(n log n)` time. A simple code is in Section 8.

## 2. Sample Input / Output

Example 1 (envelopes):

```text
Input: envelopes = [[5, 4], [6, 4], [6, 7], [2, 3]]
Output: 3
Explanation: [2,3] -> [5,4] -> [6,7].
[6,4] cannot come after [5,4] because height is not bigger.
```

Example 2 (envelopes, duplicates):

```text
Input: envelopes = [[1, 1], [1, 1], [1, 1]]
Output: 1
Explanation: Same size cannot nest.
```

Example 3 (envelopes):

```text
Input: envelopes = [[4, 5], [4, 6], [6, 7], [2, 3], [1, 1]]
Output: 4
Explanation: [1,1] -> [2,3] -> [4,5] -> [6,7].
```

Example 4 (LIS):

```text
Input: nums = [10, 9, 2, 5, 3, 7, 101, 18]
Output: 4
Explanation: One LIS is [2, 3, 7, 101].
```

## 3. Brute Force Idea

After sorting by width, you can try every earlier envelope and see if it fits inside the current one. This checks many pairs and takes about `n*n` time. For 100000 envelopes, that is too much work.

## 4. Optimal Approach (step by step)

### The simple idea

First sort envelopes so width is already in order. For the same width, put bigger height first. This special rule stops same-width envelopes from being used together. After that, look only at heights and find the longest strictly increasing chain. We do it fast using a `tails` list and binary search (binary search means quickly finding a position in a sorted list by checking the middle).

### Real-life analogy

Imagine lining up envelopes by width on a table. If two envelopes have the same width, you put the taller one earlier so you do not accidentally stack same-width envelopes. Now you only care about making heights go up.

### Step-by-step procedure

1. **Sort envelopes.** Sort by width going up. If widths are equal, sort height going down.
   - Why: width becomes easy. Same width with height down prevents invalid same-width nesting.
2. **Take the height list.** Make a list of heights in this sorted order.
   - Why: after sorting, nesting means heights strictly increase.
3. **Build the `tails` array.** `tails[k]` stores the smallest possible ending height of an increasing chain of length `k+1`.
   - Why: a smaller ending height leaves more room for future envelopes.
4. **For each height `h`, find its place in `tails`.** Find the first position where value is `>= h`.
   - If not found, append `h` (the chain becomes longer).
   - If found, replace that value with `h` (keep same length but end smaller).
5. **Return `tails.size()`.** That is the longest chain length.

### Small example: see data change

Example 1 envelopes after sorting: `[[2,3],[5,4],[6,7],[6,4]]` (same width 6 has height 7 before 4).
Heights list: `[3, 4, 7, 4]`.

| Step | Current height | Action in `tails` | `tails` after step | What happened |
|------|----------------|-------------------|--------------------|---------------|
| 1 | 3 | append | `[3]` | Start a chain of length 1. |
| 2 | 4 | append | `[3, 4]` | 4 is bigger than 3, chain becomes length 2. |
| 3 | 7 | append | `[3, 4, 7]` | 7 extends chain to length 3. |
| 4 | 4 | replace 7 with 4 | `[3, 4, 4]` | Same length 3, but ending is smaller and better for future. |

Answer is `3`.

### Pseudo-code

```text
sort envelopes by:
    if width different: smaller width first
    else: bigger height first

tails = empty list
for each envelope (w, h) in sorted list:
    pos = first index in tails where tails[pos] >= h
    if pos not found:
        tails.append(h)
    else:
        tails[pos] = h

return size of tails
```

### Why this is easy to remember

- **Width up, same-width height down.** This is the key trick.
- **After sort, only heights matter.**
- **`tails` keeps best small endings.**
- **`>= h` keeps it strictly increasing.**
- **`tails` length is the answer.**

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int lisLength(const vector<int>& seq) {
    vector<int> tails;
    for (int x : seq) {
        auto it = lower_bound(tails.begin(), tails.end(), x);
        if (it == tails.end()) tails.push_back(x);
        else *it = x;
    }
    return (int)tails.size();
}

int maxEnvelopes(vector<vector<int>> envelopes) {
    if (envelopes.empty()) return 0;

    sort(envelopes.begin(), envelopes.end(), [](const auto& a, const auto& b) {
        if (a[0] != b[0]) return a[0] < b[0];
        return a[1] > b[1]; // same width: larger height first
    });

    vector<int> heights;
    heights.reserve(envelopes.size());
    for (const auto& e : envelopes) heights.push_back(e[1]);
    return lisLength(heights);
}

int main() {
    cout << maxEnvelopes({{5,4},{6,4},{6,7},{2,3}}) << "\n";
    cout << maxEnvelopes({{1,1},{1,1},{1,1}}) << "\n";
    cout << maxEnvelopes({{4,5},{4,6},{6,7},{2,3},{1,1}}) << "\n";
    cout << maxEnvelopes({}) << "\n";
    return 0;
}
```

Output:

```text
3
1
4
0
```

## 6. Complexity

| Time | Space | Reason in plain words |
|------|-------|------------------------|
| O(n log n) | O(n) | Sorting takes `n log n`. For each height, binary search in `tails` takes `log n`. |

## 7. Edge Cases & Common Mistakes

- Empty list: return `0`.
- Same width envelopes cannot nest; height-descending sort prevents this mistake.
- Use `lower_bound` (first `>= h`) for strict increase. `upper_bound` would allow equal values.
- `tails` is not the actual chain; only its length is correct.
- Do not sort same-width heights ascending; that gives a wrong bigger answer.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Longest Increasing Subsequence (O(n log n))** - the same `tails` method on one array. Complete code:

```cpp
#include <bits/stdc++.h>
using namespace std;

int lengthOfLIS(const vector<int>& nums) {
    vector<int> tails;
    for (int x : nums) {
        auto it = lower_bound(tails.begin(), tails.end(), x);
        if (it == tails.end()) tails.push_back(x);
        else *it = x;
    }
    return (int)tails.size();
}

int main() {
    cout << lengthOfLIS({10, 9, 2, 5, 3, 7, 101, 18}) << "\n";
    return 0;
}
```

- **Longest Non-Decreasing Subsequence** - equal allowed - use `upper_bound`.
- **Longest Decreasing Subsequence** - reverse values or negate numbers.
- **Maximum Length of Pair Chain** - sort by second value and greedily/LIS style pick.
- **Box Stacking** - rotate boxes, sort, then run LIS-like DP.
- **Minimum deletions to make array increasing** - answer is `n - LIS`.
- **Minimum increasing subsequences to cover array** - related to longest non-increasing subsequence.
- **LIS with adjacent difference limit** - needs a different data structure (like segment tree).
- **3D nesting** - needs advanced 2D ordering/data structure.
- **Count number of LIS** - track counts with lengths.

## 9. Quick Revision Notes

- Sort by width up, same width height down.
- Extract heights and run LIS on heights.
- `tails[k]` = smallest ending value for length `k+1`.
- Strict increase uses `lower_bound`.
- Answer is `tails.size()`.

## 10. Interview Tips

- Say the same-width height-descending rule out loud; it is the main trap.
- Explain that `tails` is a helper, not the real subsequence.
- Mention brute force `O(n^2)` first, then give `O(n log n)` improvement.
- Test duplicates and all-equal envelopes.
