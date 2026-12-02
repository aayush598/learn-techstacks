# 32. Russian Doll Envelopes / LIS in O(n log n)

**Difficulty:** Hard | **Pattern:** Sorting + LIS (patience sorting) | **One-line idea:** sort by width ascending and height descending, then find the strict LIS of heights with binary search.

## 1. Problem (simple words)

### Main problem: Russian Doll Envelopes

You have `n` envelopes. Each envelope is a pair `[width, height]`. One envelope can fit inside another only if both its width and height are strictly smaller.

Find the maximum number of envelopes you can nest inside each other.

- Input: array of pairs, envelopes.
- Output: maximum nesting count.
- Constraints: n up to about 10^5. Width and height up to about 10^5.

A chain must have both dimensions strictly increasing at each step.

### Second problem: Longest Increasing Subsequence in O(n log n)

Given an array, find the length of the longest strictly increasing subsequence, in O(n log n). A complete solution is in Section 8.

## 2. Sample Input / Output

Example 1 (envelopes):

```text
Input: envelopes = [[5, 4], [6, 4], [6, 7], [2, 3]]
Output: 3
Explanation: [2,3] -> [5,4] -> [6,7]. The envelope [6,4] cannot be used after [5,4]
because the height must also increase.
```

Example 2 (envelopes, duplicates):

```text
Input: envelopes = [[1, 1], [1, 1], [1, 1]]
Output: 1
Explanation: Equal sizes cannot nest, so only one envelope is used.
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
Explanation: One LIS is [2, 3, 7, 101] or [2, 3, 7, 18].
```

## 3. Brute Force Idea

For envelopes, sort by width and use a DP like LIS: for each envelope i, look at every earlier envelope j that fits and take `dp[i] = max(dp[i], dp[j] + 1)`. This is O(n^2), which is too slow for n = 10^5. The same O(n^2) DP is the brute force for LIS. We need an O(n log n) method.

For LIS, the brute force recursion tries every next element, giving exponential time. The O(n^2) DP is the standard first improvement.

## 4. Optimal Approach (step by step)

### Step 1: handle the width rule

Sort envelopes by width ascending. For equal widths, sort height **descending**.

Why descending for equal widths? If two envelopes have the same width, they can never be in the same chain. By putting the larger height first, the LIS scan sees the smaller height after it, so it can replace the larger one but cannot extend it. This prevents a same-width pair from being counted as increasing.

Example: widths equal to 6 with heights 7 and 4 become `[6,7]` then `[6,4]`, giving heights 7, 4. A strictly increasing subsequence cannot use both.

### Step 2: reduce to LIS on heights

After sorting, ignore the widths and take the height sequence. A valid nesting chain is exactly a strictly increasing subsequence of heights.

### Step 3: LIS with patience sorting

Maintain an array `tails`, where `tails[k]` is the smallest possible tail value of an increasing subsequence of length `k+1`.

For each height h:

- Find the first position `pos` where `tails[pos] >= h` using `lower_bound`.
- If no such position, append h. This means we found a longer subsequence.
- Otherwise replace `tails[pos]` with h. This keeps the tail as small as possible for that length, which helps future extensions.

`lower_bound` makes the LIS **strict**. If the problem allowed equal values, use `upper_bound` instead.

The length of `tails` is the LIS length. Note that `tails` is not necessarily a valid subsequence itself, but its length is correct.

Dry run on heights [3, 4, 7, 4] from Example 1:

| Height | Action | tails |
|--------|--------|-------|
| 3 | append | [3] |
| 4 | append | [3, 4] |
| 7 | append | [3, 4, 7] |
| 4 | replace 7 | [3, 4, 4] |

Length 3. Correct.

Pseudo-code:

```text
sort envelopes by (width asc, height desc)
heights = [height for each envelope]
tails = []
for h in heights:
  pos = lower_bound(tails, h)
  if pos == end: tails.push_back(h)
  else: *pos = h
return tails.size()
```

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

| Time | Space | Reason |
|------|-------|--------|
| O(n log n) | O(n) | Sorting takes O(n log n); each LIS step does one binary search and one update. `tails` has at most n entries. |

## 7. Edge Cases & Common Mistakes

- Empty input: return 0.
- Duplicate envelopes: equal width and height cannot nest. The descending-height sort prevents same-width nesting.
- Strictness: use `lower_bound` for strictly increasing. Using `upper_bound` would allow equal heights.
- Do not sort height ascending for equal widths. That would let same-width envelopes chain and give a wrong, too-large answer.
- The `tails` array is not the actual chain. Do not return it or print it as the answer.
- If the problem wants the actual sequence, store parent pointers during the DP and reconstruct.

## 8. Pattern Family / Variations

- **Longest Increasing Subsequence (O(n log n))** - the helper used above, standalone - maintain `tails` and use `lower_bound`. Complete code:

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

- **Longest Non-Decreasing Subsequence** - equal values are allowed - use `upper_bound` instead of `lower_bound`.
- **Longest Decreasing Subsequence** - reverse the array and run LIS, or negate the values.
- **Maximum Length of Pair Chain** - pairs can chain if `b < c` - sort by the second value and use greedy or LIS.
- **Box Stacking** - boxes can be rotated and must be strictly smaller in all dimensions - generate all rotations, sort, then LIS on two dimensions.
- **Reverse the problem: minimum deletions to make the array increasing** - answer is `n - LIS` - keep the LIS and delete the rest.
- **Minimum number of increasing subsequences to cover the array** - equals the length of the longest non-increasing subsequence - use a dual LIS argument.
- **LIS with a limit on adjacent difference** - add a constraint - use a segment tree or a different DP state.
- **3D nesting (Russian doll in three dimensions)** - add another dimension - use CDQ divide and conquer or a 2D data structure.
- **Count the number of LIS** - track counts alongside lengths, or use a Fenwick tree keyed by value.

## 9. Quick Revision Notes

- Sort envelopes by width ascending, height descending.
- Take heights and find strict LIS.
- `tails[k]` = smallest tail of an increasing subsequence of length k+1.
- `lower_bound` for strict LIS; `upper_bound` for non-decreasing.
- Answer is `tails.size()`.
- Time O(n log n), space O(n).

## 10. Interview Tips

- Explain the equal-width trick clearly. It is the part most candidates miss.
- Say that `tails` length is the answer, but `tails` itself is not the sequence.
- Compare with the O(n^2) LIS DP, then show the binary search improvement.
- Time budget: about 15 minutes. Test duplicates, empty input, and all-equal envelopes.
