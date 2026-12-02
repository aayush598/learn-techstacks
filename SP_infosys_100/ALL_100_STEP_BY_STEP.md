# All 100 Questions - Easy Step-by-Step with Data Changes

Quick single-file walkthrough for all 100 Infosys SP/DSE pattern questions.
For each question: problem, sample I/O, procedure, and step-by-step data changes.
For full detail (variations, full code, edge cases), open the linked file.

---

## 01. Trapping Rain Water

**Difficulty:**  
**File:** [01-trapping-rain-water.md](01-trapping-rain-water.md)

### Problem
You are given an array `height`. Each number is the height of a wall of width 1. After rain, water gets trapped between the walls. Return the total units of water trapped.

### Sample (Input/Output)
```text
Input:  height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
Explanation: Water sits in the gaps, e.g. 1 unit above index 2 and 3 units above index 5.
```

### Procedure (what to do)
Pattern: **Two Pointers**. The water above a bar depends on the smaller maximum on its two sides.
Key fact: if `left_max < right_max`, the water at the left pointer is decided by `left_max` alone, because a taller wall exists somewhere on the right.
- Keep `left = 0`, `right = n-1`, `left_max = 0`, `right_max = 0`, `water = 0`.
- Compare `height[left]` and `height[right]`.
- If left side is smaller, update `left_max`; if the bar is lower than `left_max`, add the gap, then move `left`.
- Otherwise do the same on the right side, then move `right`.
- Stop when pointers meet.

### Pseudo-code
```text
while left < right:
    if h[left] < h[right]:
        left_max = max(left_max, h[left])
        water += left_max - h[left]; left += 1
    else:
        right_max = max(right_max, h[right])
        water += right_max - h[right]; right -= 1
```

### Step-by-step data changes (example)
Dry run on sample 1 (short): left bar 0 is smaller than right bar 1, `left_max` becomes 0, move left. Bar 1 sets `left_max=1`. Bar 0 adds `1-0=1`. This continues and the total reaches 6.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int trap(const vector<int>& height) {
    if (height.empty()) return 0;
    int left = 0;
    int right = static_cast<int>(height.size()) - 1;
    int leftMax = 0;
    int rightMax = 0;
    int water = 0;

    while (left < right) {
        if (height[left] < height[right]) {
            if (height[left] >= leftMax) {
                leftMax = height[left];
            } else {
                water += leftMax - height[left];
            }
            ++left;
        } else {
            if (height[right] >= rightMax) {
                rightMax = height[right];
            } else {
                water += rightMax - height[right];
            }
            --right;
        }
    }
    return water;
}

int main() {
    cout << trap({0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1}) << "\n"; // 6
    cout << trap({4, 2, 0, 3, 2, 5}) << "\n";                      // 9
    return 0;
}
```

---

## 02. Sliding Window Maximum

**Difficulty:**  
**File:** [02-sliding-window-maximum.md](02-sliding-window-maximum.md)

### Problem
You are given an array `nums` and a window size `k`. The window slides one step to the right each time. For every window, return the largest value.

### Sample (Input/Output)
```text
Input:  nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3,3,5,5,6,7]
Explanation: Windows are [1,3,-1], [3,-1,-3], [-1,-3,5], [-3,5,3], [5,3,6], [3,6,7].
```

### Procedure (what to do)
Pattern: **Monotonic Deque** (a double-ended queue). We store indices. Values at those indices are always in decreasing order from front to back.
- For each index `i`:
  - Remove from the back while the back value is `<= nums[i]` (new value dominates).
  - Add `i` to the back.
  - Remove from the front if its index is out of the window (`<= i - k`).
  - If `i >= k - 1`, the front index holds the window maximum; append it.

### Pseudo-code
```text
For each index i:
Remove from the back while the back value is <= nums[i] (new value dominates).
Add i to the back.
Remove from the front if its index is out of the window (<= i - k).
If i >= k - 1, the front index holds the window maximum; append it.
```

### Step-by-step data changes (example)
Dry run on sample 1:
- i=0 add 0 -> deque [0]
- i=1 value 3 pops 0 -> [1]
- i=2 value -1 -> [1,2], window max = nums[1]=3
- Later value 5 pops smaller values and becomes the front, giving 5, and so on. Final output `[3,3,5,5,6,7]`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> maxSlidingWindow(const vector<int>& nums, int k) {
    deque<int> dq;
    vector<int> result;
    for (int i = 0; i < static_cast<int>(nums.size()); ++i) {
        while (!dq.empty() && nums[dq.back()] <= nums[i]) {
            dq.pop_back();
        }
        dq.push_back(i);
        if (dq.front() <= i - k) {
            dq.pop_front();
        }
        if (i >= k - 1) {
            result.push_back(nums[dq.front()]);
        }
    }
    return result;
}

void printVec(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        if (i) cout << ", ";
        cout << v[i];
    }
    cout << "]\n";
}

int main() {
    printVec(maxSlidingWindow({1, 3, -1, -3, 5, 3, 6, 7}, 3)); // [3, 3, 5, 5, 6, 7]
    printVec(maxSlidingWindow({9, 8, 7, 6}, 2));               // [9, 8, 7]
    return 0;
}
```

---

## 03. Minimum Window Substring

**Difficulty:**  
**File:** [03-minimum-window-substring.md](03-minimum-window-substring.md)

### Problem
You are given two strings `s` and `t`. Find the smallest substring of `s` that contains every character of `t`, including repeats. Return that substring, or an empty string if none exists.

### Sample (Input/Output)
```text
Input:  s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
Explanation: "BANC" contains A, B and C and is shorter than "ADOBECODEBA".
```

### Procedure (what to do)
Pattern: **Sliding Window with two pointers and a need counter**.
- Count how many of each character `t` needs in a dictionary `need`.
- Move `right` forward, adding characters to a `window` count.
- Track `formed`: how many required character types already have enough count.
- When `formed == len(need)`, the window is valid. Try to shrink from the left while it stays valid, recording the best length.
- Build `need` from `t`.
- Use `left = 0`, `formed = 0`, `best = (inf, 0, 0)`.
- For each `right`, add `s[right]`; if its count in `window` equals `need`, increase `formed`.
- While `formed == len(need)`:
  - Update best if the window is smaller.
  - Remove `s[left]`; if its count drops below needed, decrease `formed`; move `left`.
- Return the best substring.

### Pseudo-code
```text
Count how many of each character t needs in a dictionary need.
Move right forward, adding characters to a window count.
Track formed: how many required character types already have enough count.
When formed == len(need), the window is valid. Try to shrink from the left while it stays valid, recording the best l...
Build need from t.
Use left = 0, formed = 0, best = (inf, 0, 0).
For each right, add s[right]; if its count in window equals need, increase formed.
While formed == len(need):
Update best if the window is smaller.
Remove s[left]; if its count drops below needed, decrease formed; move left.
Return the best substring.
```

### Step-by-step data changes (example)
Dry run on sample 1: extend until `right` reaches C at index 5, valid window "ADOBEC". Shrink left. Later the window "BANC" at the end is the smallest, so output "BANC".


### C++ Code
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

---

## 04. Subarrays with K Different Integers

**Difficulty:**  
**File:** [04-subarrays-with-k-different-integers.md](04-subarrays-with-k-different-integers.md)

### Problem
You are given an integer array `nums` and an integer `k`. Count how many subarrays (contiguous parts) contain exactly `k` different integers.

### Sample (Input/Output)
```text
Input:  nums = [1,2,1,2,3], k = 2
Output: 7
Explanation: Subarrays with exactly 2 distinct: [1,2], [2,1], [1,2], [2,1,2], [1,2,1], [1,2,1,2], [2,3].
```

### Procedure (what to do)
Pattern: **Sliding Window counting "at most K"**.
- Use two pointers `left` and `right` and a count map.
- Expand right, adding `nums[right]`.
- While the number of distinct values exceeds `limit`, remove `nums[left]` and move left.
- For each right, all subarrays ending at right and starting anywhere from `left` to `right` are valid. That is `right - left + 1` subarrays. Add it.

### Pseudo-code
```text
def atMost(limit):
    left = 0; count = {}; total = 0
    for right in range(n):
        count[nums[right]] += 1
        while len(count) > limit:
            count[nums[left]] -= 1
            if count[nums[left]] == 0: del count[nums[left]]
            left += 1
        total += right - left + 1
    return total
return atMost(k) - atMost(k - 1)
```

### Step-by-step data changes (example)
Dry run on sample 1 with k=2:
- `atMost(2)` = 12, `atMost(1)` = 5, difference = 7. This matches the answer.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int atMost(const vector<int>& nums, int limit) {
    if (limit <= 0) return 0;
    unordered_map<int, int> count;
    int left = 0;
    int total = 0;

    for (int right = 0; right < static_cast<int>(nums.size()); ++right) {
        ++count[nums[right]];
        while (static_cast<int>(count.size()) > limit) {
            int leftValue = nums[left];
            --count[leftValue];
            if (count[leftValue] == 0) {
                count.erase(leftValue);
            }
            ++left;
        }
        total += right - left + 1;
    }
    return total;
}

int subarraysWithKDistinct(const vector<int>& nums, int k) {
    return atMost(nums, k) - atMost(nums, k - 1);
}

int main() {
    cout << subarraysWithKDistinct({1, 2, 1, 2, 3}, 2) << "\n"; // 7
    cout << subarraysWithKDistinct({1, 2, 1, 3, 4}, 3) << "\n"; // 3
    return 0;
}
```

---

## 05. First Missing Positive

**Difficulty:**  
**File:** [05-first-missing-positive.md](05-first-missing-positive.md)

### Problem
You are given an integer array `nums`. Find the smallest positive integer (1, 2, 3, ...) that is not present in the array.

### Sample (Input/Output)
```text
Input:  nums = [1,2,0]
Output: 3
Explanation: 1 and 2 exist; the first positive missing is 3.
```

### Procedure (what to do)
Pattern: **In-place hashing with cyclic placement**.
- Loop `i` from 0 to n-1.
- While `nums[i]` is in range `1..n` and the target slot `nums[nums[i]-1]` does not already hold it, swap.
- After placement, scan from index 0. The first index `i` where `nums[i] != i+1` means `i+1` is missing.
- If all slots are correct, the answer is `n+1`.

### Pseudo-code
```text
Loop i from 0 to n-1.
While nums[i] is in range 1..n and the target slot nums[nums[i]-1] does not already hold it, swap.
After placement, scan from index 0. The first index i where nums[i] != i+1 means i+1 is missing.
If all slots are correct, the answer is n+1.
```

### Step-by-step data changes (example)
Dry run on sample 2 `[3,4,-1,1]`:
- i=0 value 3 -> swap with index 2 -> `[-1,4,3,1]`; -1 not in range, stop.
- i=1 value 4 -> swap with index 3 -> `[-1,1,3,4]`; now value 1 at index 1 goes to index 0 -> `[1,-1,3,4]`.
- Scan: index 0 has 1, index 1 has -1 (should be 2). Answer 2.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int firstMissingPositive(vector<int> nums) {
    int n = static_cast<int>(nums.size());
    for (int i = 0; i < n; ++i) {
        while (nums[i] >= 1 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
            int target = nums[i] - 1;
            swap(nums[i], nums[target]);
        }
    }

    for (int i = 0; i < n; ++i) {
        if (nums[i] != i + 1) return i + 1;
    }
    return n + 1;
}

int main() {
    cout << firstMissingPositive({1, 2, 0}) << "\n";         // 3
    cout << firstMissingPositive({3, 4, -1, 1}) << "\n";     // 2
    cout << firstMissingPositive({7, 8, 9, 11, 12}) << "\n"; // 1
    return 0;
}
```

---

## 06. Median of Two Sorted Arrays

**Difficulty:**  
**File:** [06-median-of-two-sorted-arrays.md](06-median-of-two-sorted-arrays.md)

### Problem
You are given two sorted arrays `nums1` and `nums2`. Find the median of the combined sorted array.

### Sample (Input/Output)
```text
Input:  nums1 = [1,3], nums2 = [2]
Output: 2.0
Explanation: Combined = [1,2,3], middle value is 2.
```

### Procedure (what to do)
Pattern: **Binary search on the partition point** of the smaller array.
- `nums1[i-1] <= nums2[j]`
- `nums2[j-1] <= nums1[i]`
- Ensure `nums1` is the smaller array (swap if needed).
- `lo = 0`, `hi = n`, `half = (n + m + 1) // 2`.
- `i = (lo + hi) // 2`, `j = half - i`.
- Use sentinels: -infinity for out-of-range left, +infinity for out-of-range right.
- If `nums1[i-1] > nums2[j]`, move `hi = i - 1`.
- Else if `nums2[j-1] > nums1[i]`, move `lo = i + 1`.
- Else split is valid. For odd total, median is `max(left1, left2)`. For even, average of max-left and min-right.

### Pseudo-code
```text
nums1[i-1] <= nums2[j]
nums2[j-1] <= nums1[i]
Ensure nums1 is the smaller array (swap if needed).
lo = 0, hi = n, half = (n + m + 1) // 2.
i = (lo + hi) // 2, j = half - i.
Use sentinels: -infinity for out-of-range left, +infinity for out-of-range right.
If nums1[i-1] > nums2[j], move hi = i - 1.
Else if nums2[j-1] > nums1[i], move lo = i + 1.
Else split is valid. For odd total, median is max(left1, left2). For even, average of max-left and min-right.
```

### Step-by-step data changes (example)
Dry run on sample 2: n=2, m=2, half=2. i=1, j=1. left1=1, left2=3, right1=2, right2=4. Check: 1<=4 yes, 3<=2 no -> lo=2. i=2, j=0. left1=2, left2=-inf, right1=inf, right2=3. 2<=3 yes, -inf<=inf yes. Median = (max(2,-inf)+min(inf,3))/2 = (2+3)/2 = 2.5.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

double findMedianSortedArrays(vector<int> nums1, vector<int> nums2) {
    if (nums1.size() > nums2.size()) {
        swap(nums1, nums2);
    }

    int n = static_cast<int>(nums1.size());
    int m = static_cast<int>(nums2.size());
    int half = (n + m + 1) / 2;
    int lo = 0;
    int hi = n;

    while (lo <= hi) {
        int i = (lo + hi) / 2;
        int j = half - i;

        int left1 = (i > 0) ? nums1[i - 1] : INT_MIN;
        int right1 = (i < n) ? nums1[i] : INT_MAX;
        int left2 = (j > 0) ? nums2[j - 1] : INT_MIN;
        int right2 = (j < m) ? nums2[j] : INT_MAX;

        if (left1 <= right2 && left2 <= right1) {
            if ((n + m) % 2 == 1) {
                return static_cast<double>(max(left1, left2));
            }
            return (max(left1, left2) + min(right1, right2)) / 2.0;
        } else if (left1 > right2) {
            hi = i - 1;
        } else {
            lo = i + 1;
        }
    }

    throw runtime_error("Input arrays are not sorted");
}

int main() {
    cout << fixed << setprecision(1);
    cout << findMedianSortedArrays({1, 3}, {2}) << "\n";    // 2.0
    cout << findMedianSortedArrays({1, 2}, {3, 4}) << "\n"; // 2.5
    cout << findMedianSortedArrays({}, {1}) << "\n";        // 1.0
    return 0;
}
```

---

## 07. Count of Smaller Numbers After Self

**Difficulty:**  
**File:** [07-count-of-smaller-numbers-after-self.md](07-count-of-smaller-numbers-after-self.md)

### Problem
You are given an array `nums`. For every position `i`, count how many numbers to its right are strictly smaller than `nums[i]`. Return an array of these counts.

### Sample (Input/Output)
```text
Input:  nums = [5,2,6,1]
Output: [2,1,1,0]
Explanation: For 5, smaller on right are 2 and 1 (count 2). For 2, only 1. For 6, only 1. For 1, none.
```

### Procedure (what to do)
Pattern: **Fenwick tree (Binary Indexed Tree)** with **coordinate compression**.
- Process numbers from right to left. When at index `i`, the tree already contains all numbers to the right.
- Coordinate compression maps values to ranks `1..m`, so the tree only needs size `m`.
- Count of smaller values = prefix sum up to `rank - 1`.
- Then insert the current value with an update at its rank.
- `add(pos, delta)`: add to index `pos`, then move to `pos + (pos & -pos)`.
- `query(pos)`: sum from index `pos` down using `pos -= pos & -pos`.

### Pseudo-code
```text
Process numbers from right to left. When at index i, the tree already contains all numbers to the right.
Coordinate compression maps values to ranks 1..m, so the tree only needs size m.
Count of smaller values = prefix sum up to rank - 1.
Then insert the current value with an update at its rank.
add(pos, delta): add to index pos, then move to pos + (pos & -pos).
query(pos): sum from index pos down using pos -= pos & -pos.
```

### Step-by-step data changes (example)
Dry run on sample 1 `[5,2,6,1]`, sorted unique `[1,2,5,6]` with ranks `1..4`:
- 1 (rank 1): query(0)=0 -> count 0; add rank 1.
- 6 (rank 4): query(3)=1 (the 1) -> count 1; add rank 4.
- 2 (rank 2): query(1)=1 -> count 1; add rank 2.
- 5 (rank 3): query(2)=2 (1 and 2) -> count 2.
Result reversed order processed gives `[2,1,1,0]`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct Fenwick {
    int size;
    vector<int> tree;

    explicit Fenwick(int n) : size(n), tree(n + 1, 0) {}

    void add(int pos, int delta) {
        while (pos <= size) {
            tree[pos] += delta;
            pos += pos & -pos;
        }
    }

    int query(int pos) const {
        int total = 0;
        int i = pos;
        while (i > 0) {
            total += tree[i];
            i -= i & -i;
        }
        return total;
    }
};

vector<int> countSmaller(const vector<int>& nums) {
    vector<int> sortedUnique = nums;
    sort(sortedUnique.begin(), sortedUnique.end());
    sortedUnique.erase(unique(sortedUnique.begin(), sortedUnique.end()), sortedUnique.end());

    unordered_map<int, int> rank;
    rank.reserve(sortedUnique.size() * 2);
    for (int i = 0; i < static_cast<int>(sortedUnique.size()); ++i) {
        rank[sortedUnique[i]] = i + 1;
    }

    Fenwick bit(static_cast<int>(sortedUnique.size()));
    vector<int> result(nums.size(), 0);

    for (int i = static_cast<int>(nums.size()) - 1; i >= 0; --i) {
        int r = rank[nums[i]];
        result[i] = bit.query(r - 1);
        bit.add(r, 1);
    }

    return result;
}

void printVec(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        if (i) cout << ", ";
        cout << v[i];
    }
    cout << "]\n";
}

int main() {
    printVec(countSmaller({5, 2, 6, 1}));     // [2, 1, 1, 0]
    printVec(countSmaller({-1, -1}));         // [0, 0]
    printVec(countSmaller({3, 4, 9, 6, 1}));  // [1, 1, 2, 1, 0]
    return 0;
}
```

---

## 08. Reverse Pairs

**Difficulty:**  
**File:** [08-reverse-pairs.md](08-reverse-pairs.md)

### Problem
You are given an array `nums`. Count the number of pairs `(i, j)` such that:
- `i < j`, and
- `nums[i] > 2 * nums[j]`.

### Sample (Input/Output)
```text
Input:  nums = [1,3,2,3,1]
Output: 2
Explanation: The pairs are (3 at index 1, 1 at index 4) and (3 at index 3, 1 at index 4).
```

### Procedure (what to do)
Pattern: **Merge sort with cross-pair counting**.
- For each `i` in the sorted left half, advance `j` while `left[i] > 2 * right[j]`.
- Since `left` is sorted ascending, the boundary `j` never moves backward. Add `j` to the answer.
- Then merge normally.

### Pseudo-code
```text
sort(arr):
  split into L, R
  count = sort(L) + sort(R)
  j = 0
  for x in L:
      while j < len(R) and x > 2*R[j]: j += 1
      count += j
  merge L and R
  return count
```

### Step-by-step data changes (example)
Dry run on sample 1 `[1,3,2,3,1]`:
- Split `[1,3]` and `[2,3,1]`; recurse.
- Eventually the cross checks catch (3,1) from the second half and (3,1) from the first half, total 2.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

long long mergeSortCount(vector<int>& arr, int left, int right) {
    if (right - left <= 1) return 0;

    int mid = left + (right - left) / 2;
    long long count = mergeSortCount(arr, left, mid) + mergeSortCount(arr, mid, right);

    int j = mid;
    for (int i = left; i < mid; ++i) {
        while (j < right && static_cast<long long>(arr[i]) > 2LL * arr[j]) {
            ++j;
        }
        count += j - mid;
    }

    vector<int> merged;
    merged.reserve(right - left);
    int i = left;
    int k = mid;
    while (i < mid && k < right) {
        if (arr[i] <= arr[k]) {
            merged.push_back(arr[i++]);
        } else {
            merged.push_back(arr[k++]);
        }
    }
    while (i < mid) merged.push_back(arr[i++]);
    while (k < right) merged.push_back(arr[k++]);
    for (int idx = 0; idx < static_cast<int>(merged.size()); ++idx) {
        arr[left + idx] = merged[idx];
    }

    return count;
}

int reversePairs(vector<int> nums) {
    return static_cast<int>(mergeSortCount(nums, 0, static_cast<int>(nums.size())));
}

int main() {
    cout << reversePairs({1, 3, 2, 3, 1}) << "\n"; // 2
    cout << reversePairs({2, 4, 3, 5, 1}) << "\n"; // 3
    cout << reversePairs({1, 2, 3, 4}) << "\n";    // 0
    return 0;
}
```

---

## 09. Largest Rectangle in Histogram

**Difficulty:**  
**File:** [09-largest-rectangle-in-histogram.md](09-largest-rectangle-in-histogram.md)

### Problem
You are given an array `heights` where each number is the height of a bar of width 1. All bars sit side by side. Find the largest rectangle area you can draw inside the histogram.

### Sample (Input/Output)
```text
Input:  heights = [2,1,5,6,2,3]
Output: 10
Explanation: The best rectangle uses bars at indices 2 and 3 with height 5, giving 5 * 2 = 10.
```

### Procedure (what to do)
Pattern: **Monotonic increasing stack**.
- Add a sentinel `0` height at the end so all bars get popped.
- Maintain a stack of indices with increasing heights.
- For each index `i`:
  - While the stack is non-empty and `heights[stack[-1]] > heights[i]`:
    - Pop the top index; its height is `h`.
    - The left boundary is the new top (or -1 if empty).
    - Width = `i - left_boundary - 1`.
    - Update the best area.
  - Push `i`.
- Return the best area.

### Pseudo-code
```text
Add a sentinel 0 height at the end so all bars get popped.
Maintain a stack of indices with increasing heights.
For each index i:
While the stack is non-empty and heights[stack[-1]] > heights[i]:
Pop the top index; its height is h.
The left boundary is the new top (or -1 if empty).
Width = i - left_boundary - 1.
Update the best area.
Push i.
Return the best area.
```

### Step-by-step data changes (example)
Dry run on sample 1 `[2,1,5,6,2,3]`:
- Push 2. Bar 1 pops 2: area 2*1=2. Push 1,5,6.
- Bar 2 pops 6: area 6*1=6. Pops 5: width 2 (indices 2..3), area 10. Push 2,3.
- Sentinel 0 pops 3 (area 3), 2 (area 6), 1 (area 6). Best = 10.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int largestRectangleArea(vector<int> heights) {
    heights.push_back(0); // sentinel
    vector<int> stack;
    int best = 0;

    for (int i = 0; i < static_cast<int>(heights.size()); ++i) {
        while (!stack.empty() && heights[stack.back()] > heights[i]) {
            int height = heights[stack.back()];
            stack.pop_back();
            int left = stack.empty() ? -1 : stack.back();
            int width = i - left - 1;
            best = max(best, height * width);
        }
        stack.push_back(i);
    }

    return best;
}

int main() {
    cout << largestRectangleArea({2, 1, 5, 6, 2, 3}) << "\n";     // 10
    cout << largestRectangleArea({2, 4}) << "\n";                 // 4
    cout << largestRectangleArea({6, 2, 5, 4, 5, 1, 6}) << "\n";  // 12
    return 0;
}
```

---

## 10. Maximal Rectangle

**Difficulty:**  
**File:** [10-maximal-rectangle.md](10-maximal-rectangle.md)

### Problem
You are given a 2D binary matrix filled with `'0'` and `'1'`. Find the area of the largest rectangle that contains only `'1'`s.

### Sample (Input/Output)
```text
Input:
matrix = [["1","0","1","0","0"],
          ["1","0","1","1","1"],
          ["1","1","1","1","1"],
          ["1","0","0","1","0"]]
Output: 6
Explanation: The 2x3 block of 1s in the middle-bottom gives area 6.
```

### Procedure (what to do)
Pattern: **Reduce each row to a histogram, then use the Largest Rectangle in Histogram algorithm.**
- Keep an array `heights` of size `cols`.
- For each row, for each column:
  - If the cell is `'1'`, increase `heights[c]` by 1 (the bar grows downward).
  - If the cell is `'0'`, reset `heights[c] = 0` (the bar is broken).
- Now `heights` describes the histogram of consecutive 1s ending at the current row.
- Compute the largest rectangle in this histogram with a monotonic stack.
- Keep the maximum over all rows.

### Pseudo-code
```text
Keep an array heights of size cols.
For each row, for each column:
If the cell is '1', increase heights[c] by 1 (the bar grows downward).
If the cell is '0', reset heights[c] = 0 (the bar is broken).
Now heights describes the histogram of consecutive 1s ending at the current row.
Compute the largest rectangle in this histogram with a monotonic stack.
Keep the maximum over all rows.
```

### Step-by-step data changes (example)
Dry run on sample 1:
- Row 0 heights: `[1,0,1,0,0]`, best 1.
- Row 1: `[2,0,2,1,1]`, best 2.
- Row 2: `[3,1,3,2,2]`, best 6 (height 2 across 3 columns).
- Row 3: `[4,0,0,3,0]`, best 6 (height 3 on one column).
Answer 6.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int largestRectangleArea(vector<int> heights) {
    heights.push_back(0);
    vector<int> stack;
    int best = 0;
    for (int i = 0; i < static_cast<int>(heights.size()); ++i) {
        while (!stack.empty() && heights[stack.back()] > heights[i]) {
            int height = heights[stack.back()];
            stack.pop_back();
            int left = stack.empty() ? -1 : stack.back();
            int width = i - left - 1;
            best = max(best, height * width);
        }
        stack.push_back(i);
    }
    return best;
}

int maximalRectangle(const vector<vector<char>>& matrix) {
    if (matrix.empty() || matrix[0].empty()) return 0;
    int cols = static_cast<int>(matrix[0].size());
    vector<int> heights(cols, 0);
    int best = 0;

    for (const auto& row : matrix) {
        for (int c = 0; c < cols; ++c) {
            if (row[c] == '1') ++heights[c];
            else heights[c] = 0;
        }
        best = max(best, largestRectangleArea(heights));
    }

    return best;
}

int main() {
    vector<vector<char>> sample = {
        {'1', '0', '1', '0', '0'},
        {'1', '0', '1', '1', '1'},
        {'1', '1', '1', '1', '1'},
        {'1', '0', '0', '1', '0'}
    };
    cout << maximalRectangle(sample) << "\n";        // 6
    cout << maximalRectangle({{'0'}}) << "\n";       // 0
    cout << maximalRectangle({{'1'}}) << "\n";       // 1
    return 0;
}
```

---

## 100. LFU Cache

**Difficulty:**  
**File:** [100-lfu-cache.md](100-lfu-cache.md)

### Problem
Design a cache with fixed `capacity` and two operations:

### Sample (Input/Output)
```text
Input: capacity = 2
operations: put(1,1), put(2,2), get(1), put(3,3), get(2), get(3), put(4,4), get(1), get(3), get(4)
Output: 1, -1, 3, -1, 3, 4
Explanation: get(1) lifts key 1 to count 2. put(3) evicts key 2 (count 1).
get(3) lifts key 3 to count 2, so put(4) evicts key 1, the older count-2 key.
```

### Procedure (what to do)
Pattern: **key map + frequency-bucket lists**.
- `values[key] = {value, freq, iterator}`: find any key and its count instantly.
- `freqKeys[freq] = list of keys`: all keys with this count, in use order.
  The front of a bucket is the least recently used in that bucket.
- `minFreq`: the smallest count currently present, so we never search for it.
1. On `get(key)`: if missing return `-1`. Read the value, call `increaseFreq`, return it.
2. On `put(key, value)`:
   - If the key exists: update its value, then `increaseFreq`.
   - If the cache is full: pop the front key from bucket `minFreq`, delete it from `values`, reduce `size`. If that bucket is now empty, erase the bucket.
   - Insert the new key with count 1, set `minFreq = 1`, increase `size`.
3. `increaseFreq(key)`: remove the key from its old bucket using its iterator. If that bucket becomes empty and it was `minFreq`, move `minFreq` up by 1. Put the key at the back of the bucket for `freq + 1` and store its iterator.
4. Putting a key at the back of the new bucket automatically marks it as most recently used at that count.

### Pseudo-code
```text
get(k):  absent -> -1; else value, bump count, return
put(k,v): exists -> update value and bump count
          else: if full: pop oldest key in minFreq bucket
                insert k with count 1; minFreq = 1
```

### Step-by-step data changes (example)
Dry run for capacity 2, sample 1:
- `put(1,1)`, `put(2,2)`: bucket 1 = `[1, 2]`, `minFreq = 1`.
- `get(1)`: returns 1; key 1 moves to bucket 2, bucket 1 = `[2]`.
- `put(3,3)`: full; evict key 2 from bucket 1; bucket 1 = `[3]`.
- `get(2)`: -1. `get(3)`: returns 3; key 3 leaves bucket 1, so bucket 1 is empty and `minFreq` becomes 2; bucket 2 = `[1, 3]`.
- `put(4,4)`: full; evict front key of bucket 2, which is key 1; insert key 4 at count 1.
- `get(1)` = -1, `get(3)` = 3, `get(4)` = 4.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class LFUCache {
    struct Entry {
        int value;
        int freq;
        list<int>::iterator it;
    };

    int capacity;
    int minFreq;
    int curSize;
    unordered_map<int, Entry> values;
    unordered_map<int, list<int>> freqKeys;

    void increaseFreq(int key) {
        auto& e = values[key];
        int freq = e.freq;
        auto& bucket = freqKeys[freq];
        bucket.erase(e.it);
        if (bucket.empty()) {
            freqKeys.erase(freq);
            if (minFreq == freq) ++minFreq;
        }

        e.freq = freq + 1;
        auto& newBucket = freqKeys[e.freq];
        newBucket.push_back(key);
        e.it = prev(newBucket.end());
    }

public:
    explicit LFUCache(int cap) : capacity(cap), minFreq(0), curSize(0) {}

    int get(int key) {
        auto it = values.find(key);
        if (it == values.end()) return -1;
        int value = it->second.value;
        increaseFreq(key);
        return value;
    }

    void put(int key, int value) {
        if (capacity <= 0) return;

        auto it = values.find(key);
        if (it != values.end()) {
            it->second.value = value;
            increaseFreq(key);
            return;
        }

        if (curSize == capacity) {
            auto& bucket = freqKeys[minFreq];
            int victim = bucket.front();
            bucket.pop_front();
            if (bucket.empty()) freqKeys.erase(minFreq);
            values.erase(victim);
            --curSize;
        }

        auto& bucket = freqKeys[1];
        bucket.push_back(key);
        values[key] = {value, 1, prev(bucket.end())};
        minFreq = 1;
        ++curSize;
    }
};

int main() {
    LFUCache cache(2);
    cache.put(1, 1);
    cache.put(2, 2);
    cout << cache.get(1) << "\n"; // 1
    cache.put(3, 3);
    cout << cache.get(2) << "\n"; // -1
    cout << cache.get(3) << "\n"; // 3
    cache.put(4, 4);
    cout << cache.get(1) << "\n"; // -1
    cout << cache.get(3) << "\n"; // 3
    cout << cache.get(4) << "\n"; // 4

    LFUCache small(1);
    small.put(2, 1);
    small.put(2, 2);
    cout << small.get(2) << "\n"; // 2
    small.put(3, 3);
    cout << small.get(2) << "\n"; // -1
    cout << small.get(3) << "\n"; // 3

    LFUCache zero(0);
    zero.put(1, 1);
    cout << zero.get(1) << "\n"; // -1

    return 0;
}
```

---

## 11. Shortest Subarray with Sum at Least K

**Difficulty:**  
**File:** [11-shortest-subarray-with-sum-at-least-k.md](11-shortest-subarray-with-sum-at-least-k.md)

### Problem
You are given an array `nums` of integers and an integer `k`.
Find the length of the **shortest non-empty subarray** whose sum is **at least** `k`.
If no such subarray exists, return `-1`.

### Sample (Input/Output)
```text
Input: nums = [1], k = 1
Output: 1
Explanation: The single element 1 already has sum >= 1.
```

### Procedure (what to do)
- While the front index `f` satisfies `P[i] - P[f] >= k`, we found a valid window.
  Update the answer with `i - f`, then pop `f` from the front.
  We pop it because keeping a longer window from the same start can never be better.
- Then, while the back has `P[back] >= P[i]`, pop the back.
  A later index with a smaller prefix sum is always more useful.

### Pseudo-code
```text
for i in range(n+1):
    while deque and P[i] - P[deque[0]] >= k:
        ans = min(ans, i - deque.popleft())
    while deque and P[deque[-1]] >= P[i]:
        deque.pop()
    deque.append(i)
```

### Step-by-step data changes (example)
Dry run on sample 3, `nums = [2, -1, 2]`, `k = 3`:

| Step | i | P[i] | Deque after work | Answer |
|------|---|------|------------------|--------|
| start | 0 | 0 | [0] | inf |
| add | 1 | 2 | [0, 1] | inf |
| add | 2 | 1 | [0, 2] (popped 1) | inf |
| add | 3 | 3 | [0, 2, 3] then check front 0: 3-0>=3 -> len 3 | 3 |

Final answer `3`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int shortestSubarray(const vector<int>& nums, long long k) {
    int n = static_cast<int>(nums.size());
    vector<long long> prefix(n + 1, 0);
    for (int i = 0; i < n; ++i) {
        prefix[i + 1] = prefix[i] + nums[i];
    }

    deque<int> dq;
    int best = n + 1;

    for (int i = 0; i <= n; ++i) {
        while (!dq.empty() && prefix[i] - prefix[dq.front()] >= k) {
            best = min(best, i - dq.front());
            dq.pop_front();
        }
        while (!dq.empty() && prefix[dq.back()] >= prefix[i]) {
            dq.pop_back();
        }
        dq.push_back(i);
    }

    return best <= n ? best : -1;
}

int main() {
    cout << shortestSubarray({1}, 1) << "\n";          // 1
    cout << shortestSubarray({1, 2}, 4) << "\n";       // -1
    cout << shortestSubarray({2, -1, 2}, 3) << "\n";   // 3
    return 0;
}
```

---

## 12. Max Sum of Rectangle No Larger Than K

**Difficulty:**  
**File:** [12-max-sum-of-rectangle-no-larger-than-k.md](12-max-sum-of-rectangle-no-larger-than-k.md)

### Problem
You are given an `m x n` matrix of integers and an integer `k`.
Find a **rectangle** (any submatrix) whose sum is **as large as possible but not more than k**.
Return that maximum sum.

### Sample (Input/Output)
```text
Input: matrix = [[1, 0, 1], [0, -2, 3]], k = 2
Output: 2
Explanation: The rectangle [[0, 1], [-2, 3]] sums to 2, which is the best not above 2.
```

### Procedure (what to do)
- Keep a sorted structure of prefix sums seen so far (start with `{0}`).
- Let `cur` be the running prefix sum.
- We need `cur - prev <= k`, that is `prev >= cur - k`.
- Use `lower_bound` to find the smallest `prev` that is `>= cur - k`.
- If it exists, `cur - prev` is a valid candidate.
- Insert `cur` into the sorted structure.

### Pseudo-code
```text
for left in range(cols):
    row_sum = [0]*rows
    for right in range(left, cols):
        for r in rows: row_sum[r] += matrix[r][right]
        best = max(best, best_subarray_leq_k(row_sum, k))
```

### Step-by-step data changes (example)
Dry run on sample 1, `k = 2`:

| Fixed cols | Row sums | Best candidate |
|------------|----------|----------------|
| 0..0 | [1, 0] | 1 |
| 0..1 | [1, -2] | 1 |
| 0..2 | [2, 1] | 2 |
| 1..2 | [1, 1] | 2 |

Best overall is `2`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int maxSumSubarrayNoMoreThanK(const vector<int>& arr, int k) {
    set<int> prefixes;
    prefixes.insert(0);
    int cur = 0;
    int best = INT_MIN;

    for (int x : arr) {
        cur += x;
        auto it = prefixes.lower_bound(cur - k);
        if (it != prefixes.end()) {
            best = max(best, cur - *it);
        }
        prefixes.insert(cur);
    }
    return best;
}

int maxSumRectangle(const vector<vector<int>>& matrix, int k) {
    if (matrix.empty() || matrix[0].empty()) return 0;
    int rows = static_cast<int>(matrix.size());
    int cols = static_cast<int>(matrix[0].size());
    int best = INT_MIN;

    for (int left = 0; left < cols; ++left) {
        vector<int> rowSum(rows, 0);
        for (int right = left; right < cols; ++right) {
            for (int r = 0; r < rows; ++r) {
                rowSum[r] += matrix[r][right];
            }
            best = max(best, maxSumSubarrayNoMoreThanK(rowSum, k));
        }
    }

    return best;
}

int main() {
    cout << maxSumRectangle({{1, 0, 1}, {0, -2, 3}}, 2) << "\n"; // 2
    cout << maxSumRectangle({{2, 2, -1}}, 3) << "\n";            // 3
    cout << maxSumRectangle({{1, -1}, {-1, 1}}, 0) << "\n";      // 0
    return 0;
}
```

---

## 13. Count Subarrays with XOR equal to K

**Difficulty:**  
**File:** [13-count-subarrays-with-xor-equal-to-k.md](13-count-subarrays-with-xor-equal-to-k.md)

### Problem
You are given an array of non-negative integers and an integer `k`.
Count how many **contiguous subarrays** have XOR exactly equal to `k`.

### Sample (Input/Output)
```text
Input: arr = [4, 2, 2, 6, 4], k = 6
Output: 4
Explanation: The valid subarrays are [4,2], [4,2,2,6], [2,2,6], and [6].
```

### Procedure (what to do)
- The number of previous prefixes equal to `cur ^ k` is the number of valid
  subarrays ending here.
- Add that count to the answer.
- Increase `freq[cur]` by one.

### Pseudo-code
```text
freq = {0: 1}
cur = 0
ans = 0
for x in arr:
    cur ^= x
    ans += freq.get(cur ^ k, 0)
    freq[cur] = freq.get(cur, 0) + 1
```

### Step-by-step data changes (example)
Dry run on sample 1, `arr = [4, 2, 2, 6, 4]`, `k = 6`:

| Element | cur | Need `cur^k` | Added | Answer | freq after |
|---------|-----|--------------|-------|--------|------------|
| start | 0 | - | - | 0 | {0:1} |
| 4 | 4 | 2 | 0 | 0 | {0:1,4:1} |
| 2 | 6 | 0 | 1 | 1 | {0:1,4:1,6:1} |
| 2 | 4 | 2 | 0 | 1 | {0:1,4:2,6:1} |
| 6 | 2 | 4 | 2 | 3 | {0:1,4:2,6:1,2:1} |
| 4 | 6 | 0 | 1 | 4 | {0:1,4:2,6:2,2:1} |

Answer `4`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

long long countSubarraysXorK(const vector<int>& arr, int k) {
    unordered_map<int, long long> freq;
    freq[0] = 1;
    int cur = 0;
    long long ans = 0;

    for (int x : arr) {
        cur ^= x;
        int need = cur ^ k;
        if (freq.count(need)) ans += freq[need];
        ++freq[cur];
    }

    return ans;
}

int main() {
    cout << countSubarraysXorK({4, 2, 2, 6, 4}, 6) << "\n"; // 4
    cout << countSubarraysXorK({5, 6, 7, 8, 9}, 5) << "\n"; // 2
    cout << countSubarraysXorK({1, 1, 1}, 0) << "\n";       // 2
    return 0;
}
```

---

## 14. Longest Substring with At Most K Distinct Characters

**Difficulty:**  
**File:** [14-longest-substring-with-at-most-k-distinct-characters.md](14-longest-substring-with-at-most-k-distinct-characters.md)

### Problem
You are given a string `s` and an integer `k`.
Find the length of the **longest substring** that contains **at most `k` distinct characters**.

### Sample (Input/Output)
```text
Input: s = "eceba", k = 2
Output: 3
Explanation: "ece" has 2 distinct characters and length 3.
```

### Procedure (what to do)
- Add `s[right]` to the window (`count[ch] += 1`).
- While the window has more than `k` distinct characters:
  - Remove `s[left]` from the window (`count` decreases).
  - If its count becomes `0`, delete it from the map.
  - Move `left` one step right.
- Now the window is valid, so update `best = max(best, right - left + 1)`.

### Pseudo-code
```text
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

### Step-by-step data changes (example)
Dry run on sample 1, `s = "eceba"`, `k = 2`:

| right | char | Window | Distinct | Action | Best |
|-------|------|--------|----------|--------|------|
| 0 | e | e | 1 | valid | 1 |
| 1 | c | ec | 2 | valid | 2 |
| 2 | e | ece | 2 | valid | 3 |
| 3 | b | eceb | 3 | shrink to ceb | 3 |
| 4 | a | ceba | 3 | shrink to eba | 3 |

Answer `3`.


### C++ Code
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

---

## 15. Split Array Largest Sum

**Difficulty:**  
**File:** [15-split-array-largest-sum.md](15-split-array-largest-sum.md)

### Problem
You are given an array of **non-negative** integers `nums` and an integer `m`.
Split the array into exactly `m` **non-empty contiguous** parts.
Among all ways to split, return the **smallest possible value of the largest part sum**.

### Sample (Input/Output)
```text
Input: nums = [7, 2, 5, 10, 8], m = 2
Output: 18
Explanation: Split as [7,2,5] and [10,8]. The larger sum is 14 vs 18, so the answer is 18.
```

### Procedure (what to do)
- `low = max(nums)`: no part can be smaller than the biggest single element.
- `high = sum(nums)`: putting everything in one part is always allowed.
- If `can(L)` is true, try a smaller limit: `high = mid`.
- Else try a bigger limit: `low = mid + 1`.

### Pseudo-code
```text
lo, hi = max(nums), sum(nums)
while lo < hi:
    mid = (lo + hi) // 2
    if can_split(mid): hi = mid
    else: lo = mid + 1
return lo
```

### Step-by-step data changes (example)
Dry run on sample 1, `nums = [7,2,5,10,8]`, `m = 2`:

- Bounds: `low = 10`, `high = 32`.
- `mid = 21`. Greedy: [7,2,5,10]=24 > 21, so cut -> [7,2,5]=14, [10,8]=18. Parts = 2 <= 2. Feasible; `high = 21`.
- `mid = 15`. Greedy: [7,2,5]=14, [10]=10, [8]=8. Parts = 3 > 2. Not feasible; `low = 16`.
- `mid = 18`. Greedy: [7,2,5]=14, [10,8]=18. Parts = 2. Feasible; `high = 18`.
- `mid = 17`. Greedy needs 3 parts. `low = 18`. Loop ends. Answer `18`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

bool canSplit(const vector<int>& nums, int m, long long limit) {
    int parts = 1;
    long long cur = 0;
    for (int x : nums) {
        if (cur + x > limit) {
            ++parts;
            cur = x;
        } else {
            cur += x;
        }
    }
    return parts <= m;
}

int splitArray(const vector<int>& nums, int m) {
    long long lo = 0;
    long long hi = 0;
    for (int x : nums) {
        lo = max(lo, static_cast<long long>(x));
        hi += x;
    }

    while (lo < hi) {
        long long mid = lo + (hi - lo) / 2;
        if (canSplit(nums, m, mid)) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }
    return static_cast<int>(lo);
}

int main() {
    cout << splitArray({7, 2, 5, 10, 8}, 2) << "\n"; // 18
    cout << splitArray({1, 2, 3, 4, 5}, 2) << "\n";  // 9
    cout << splitArray({1, 4, 4}, 3) << "\n";        // 4
    return 0;
}
```

---

## 16. Aggressive Cows

**Difficulty:**  
**File:** [16-aggressive-cows.md](16-aggressive-cows.md)

### Problem
There are `n` stalls at given positions on a line, and you have `c` cows.
Place every cow in a different stall so that the **minimum distance between any two cows
is as large as possible**. Return that largest possible minimum distance.

### Sample (Input/Output)
```text
Input: stalls = [1, 2, 4, 8, 9], c = 3
Output: 3
Explanation: Place cows at 1, 4, 8. The gaps are 3 and 4, so the minimum is 3.
```

### Procedure (what to do)
1. Sort the stall positions.
2. Set `low = 1` and `high = stalls[-1] - stalls[0]`.
3. For a guessed distance `d`, place the first cow at the first stall.
   Then walk right and place the next cow at the first stall that is at least `d`
   away from the last placed cow. Count how many cows fit.
4. If the count is at least `c`, the guess works, so search higher (`low = mid + 1`).
   Otherwise search lower (`high = mid - 1`).
5. The answer is the largest feasible `d`.

### Pseudo-code
```text
sort(stalls)
lo, hi, ans = 1, stalls[-1] - stalls[0], 0
while lo <= hi:
    mid = (lo + hi) // 2
    if can_place(mid):
        ans = mid
        lo = mid + 1
    else:
        hi = mid - 1
return ans
```

### Step-by-step data changes (example)
Dry run on sample 1, `stalls = [1,2,4,8,9]`, `c = 3`:

| Guess `d` | Placement | Cows | Feasible |
|-----------|-----------|------|----------|
| 4 | 1, 8 | 2 | No |
| 3 | 1, 4, 8 | 3 | Yes |
| 4 again after range narrows | - | - | - |

Binary search ends with `3`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

bool canPlace(const vector<int>& stalls, int c, int dist) {
    int cows = 1;
    int last = stalls[0];
    for (int i = 1; i < static_cast<int>(stalls.size()); ++i) {
        if (stalls[i] - last >= dist) {
            ++cows;
            last = stalls[i];
            if (cows >= c) return true;
        }
    }
    return false;
}

int aggressiveCows(vector<int> stalls, int c) {
    if (c <= 1) return 0;
    sort(stalls.begin(), stalls.end());

    int lo = 1;
    int hi = stalls.back() - stalls.front();
    int ans = 0;

    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (canPlace(stalls, c, mid)) {
            ans = mid;
            lo = mid + 1;
        } else {
            hi = mid - 1;
        }
    }

    return ans;
}

int main() {
    cout << aggressiveCows({1, 2, 4, 8, 9}, 3) << "\n"; // 3
    cout << aggressiveCows({1, 2, 3, 4, 5}, 2) << "\n"; // 4
    cout << aggressiveCows({1, 2, 8}, 3) << "\n";       // 1
    return 0;
}
```

---

## 17. Painter's Partition / Allocate Books

**Difficulty:**  
**File:** [17-painters-partition-allocate-books.md](17-painters-partition-allocate-books.md)

### Problem
**Painter's Partition:** You have `n` boards with given lengths and `k` painters.
Each painter paints a **contiguous** group of boards, and one board is painted by only
one painter. All painters work in parallel. Minimise the **maximum total time**
(the largest sum of board lengths given to one painter).

### Sample (Input/Output)
```text
Input: boards = [10, 20, 30, 40], k = 2
Output: 60
Explanation: Painter 1 takes [10,20,30] = 60; painter 2 takes [40] = 40. Max is 60.
```

### Procedure (what to do)
- `low = max(boards)`: a painter must paint the longest single board.
- `high = sum(boards)`: one painter paints everything.
- Start with one painter and a running sum `0`.
- Add boards one by one.
- If adding the next board would exceed `L`, give it to a new painter.
- If the number of painters needed is `<= k`, the limit `L` is feasible.

### Pseudo-code
```text
lo, hi = max(boards), sum(boards)
while lo < hi:
    mid = (lo + hi) // 2
    if painters_needed(mid) <= k:
        hi = mid
    else:
        lo = mid + 1
return lo
```

### Step-by-step data changes (example)
Dry run on sample 1, `boards = [10,20,30,40]`, `k = 2`:

- Bounds: `low = 40`, `high = 100`.
- `mid = 70`: groups [10,20,30]=60, [40]=40 -> 2 painters. Feasible; `high = 70`.
- `mid = 55`: [10,20]=30, [30]=30, [40]=40 -> 3 painters. Not feasible; `low = 56`.
- `mid = 63`: [10,20,30]=60, [40]=40 -> 2 painters. Feasible; `high = 63`.
- `mid = 59`: [10,20]=30, [30]=30, [40]=40 -> 3 painters. `low = 60`.
- `mid = 61`: [10,20,30]=60, [40] -> 2 painters. `high = 61`.
- `mid = 60`: 2 painters. `high = 60`. Answer `60`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int paintersNeeded(const vector<int>& boards, long long limit) {
    int painters = 1;
    long long cur = 0;
    for (int length : boards) {
        if (cur + length > limit) {
            ++painters;
            cur = length;
        } else {
            cur += length;
        }
    }
    return painters;
}

long long paintersPartition(const vector<int>& boards, int k) {
    long long lo = 0;
    long long hi = 0;
    for (int b : boards) {
        lo = max(lo, static_cast<long long>(b));
        hi += b;
    }

    while (lo < hi) {
        long long mid = lo + (hi - lo) / 2;
        if (paintersNeeded(boards, mid) <= k) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }
    return lo;
}

int main() {
    cout << paintersPartition({10, 20, 30, 40}, 2) << "\n"; // 60
    cout << paintersPartition({10, 20, 30}, 1) << "\n";     // 60
    cout << paintersPartition({10, 20, 30}, 3) << "\n";     // 30
    return 0;
}
```

---

## 18. Kth Smallest Element in a Sorted Matrix

**Difficulty:**  
**File:** [18-kth-smallest-element-in-sorted-matrix.md](18-kth-smallest-element-in-sorted-matrix.md)

### Problem
You are given an `n x n` matrix where **every row is sorted** in ascending order and
**every column is sorted** in ascending order.
Find the **k-th smallest element** in the whole matrix (counting duplicates separately).

### Sample (Input/Output)
```text
Input: matrix = [[1, 5, 9], [10, 11, 13], [12, 13, 15]], k = 8
Output: 13
Explanation: Sorted order is 1,5,9,10,11,12,13,13,15. The 8th is 13.
```

### Procedure (what to do)
- Start at the **bottom-left** corner: `row = n - 1`, `col = 0`.
- If `matrix[row][col] <= mid`, then every entry in column `col` from row `0` to
  `row` is also `<= mid` (columns are sorted). Add `row + 1` to the count and move
  `col += 1`.
- Otherwise move `row -= 1`.
- Stop when the pointer leaves the matrix.
- `lo = matrix[0][0]`, `hi = matrix[n-1][n-1]`.
- While `lo < hi`, take `mid = (lo + hi) // 2`.
- If `count(mid) >= k`, set `hi = mid`; else set `lo = mid + 1`.
- Return `lo`.

### Pseudo-code
```text
count = 0, r = n-1, c = 0
while r >= 0 and c < n:
    if matrix[r][c] <= mid:
        count += r + 1
        c += 1
    else:
        r -= 1
```

### Step-by-step data changes (example)
Dry run on sample 1, `k = 8`:

| mid | count <= mid | >= 8? | Range |
|-----|--------------|-------|-------|
| 8 | 3 | No | lo=9 |
| 12 | 6 | No | lo=13 |
| 13 | 8 | Yes | hi=13 |

Answer `13`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int countLeq(const vector<vector<int>>& matrix, int mid) {
    int n = static_cast<int>(matrix.size());
    int count = 0;
    int row = n - 1;
    int col = 0;
    while (row >= 0 && col < n) {
        if (matrix[row][col] <= mid) {
            count += row + 1;
            ++col;
        } else {
            --row;
        }
    }
    return count;
}

int kthSmallest(const vector<vector<int>>& matrix, int k) {
    int n = static_cast<int>(matrix.size());
    int lo = matrix[0][0];
    int hi = matrix[n - 1][n - 1];

    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (countLeq(matrix, mid) >= k) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }

    return lo;
}

int main() {
    cout << kthSmallest({{1, 5, 9}, {10, 11, 13}, {12, 13, 15}}, 8) << "\n"; // 13
    cout << kthSmallest({{-5}}, 1) << "\n";                                  // -5
    cout << kthSmallest({{1, 2}, {3, 4}}, 2) << "\n";                        // 2
    return 0;
}
```

---

## 19. Find K-th Smallest Pair Distance

**Difficulty:**  
**File:** [19-find-kth-smallest-pair-distance.md](19-find-kth-smallest-pair-distance.md)

### Problem
You are given an integer array `nums`.
For every pair of indices `i < j`, define the distance as `|nums[i] - nums[j]|`.
Consider all pair distances, sort them, and return the **k-th smallest** distance (1-indexed).

### Sample (Input/Output)
```text
Input: nums = [1, 3, 1], k = 1
Output: 0
Explanation: Pair distances are 0, 2, 2. The 1st smallest is 0.
```

### Procedure (what to do)
1. Sort `nums`. Sorting does not change any pair distance.
2. Use two pointers `left` and `right`.
3. For each `right`, move `left` forward while `nums[right] - nums[left] > d`.
4. Then all indices from `left` to `right - 1` form valid pairs with `right`,
   so add `right - left` to the count.
- `lo = 0`, `hi = nums.back() - nums.front()` after sorting.
- While `lo < hi`, `mid = (lo + hi) // 2`.
- If `count(mid) >= k`, set `hi = mid`; else `lo = mid + 1`.
- Return `lo`.

### Pseudo-code
```text
sort(nums)
lo, hi = 0, nums[-1] - nums[0]
while lo < hi:
    mid = (lo + hi) // 2
    if count_pairs(mid) >= k: hi = mid
    else: lo = mid + 1
return lo
```

### Step-by-step data changes (example)
Dry run on sample 3, `nums = [1,1,6]`, `k = 3`:

| mid | pairs with distance <= mid | >= 3? | Range |
|-----|----------------------------|-------|-------|
| 2 | 1 (the pair 1,1) | No | lo=3 |
| 4 | 1 | No | lo=5 |
| 5 | 3 | Yes | hi=5 |

Answer `5`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

long long countPairs(const vector<int>& nums, int limit) {
    long long count = 0;
    int left = 0;
    for (int right = 0; right < static_cast<int>(nums.size()); ++right) {
        while (nums[right] - nums[left] > limit) {
            ++left;
        }
        count += right - left;
    }
    return count;
}

int kthSmallestPairDistance(vector<int> nums, int k) {
    sort(nums.begin(), nums.end());
    int lo = 0;
    int hi = nums.back() - nums.front();

    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (countPairs(nums, mid) >= k) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }

    return lo;
}

int main() {
    cout << kthSmallestPairDistance({1, 3, 1}, 1) << "\n"; // 0
    cout << kthSmallestPairDistance({1, 1, 1}, 2) << "\n"; // 0
    cout << kthSmallestPairDistance({1, 6, 1}, 3) << "\n"; // 5
    return 0;
}
```

---

## 20. Median in a Row-wise Sorted Matrix

**Difficulty:**  
**File:** [20-median-in-row-wise-sorted-matrix.md](20-median-in-row-wise-sorted-matrix.md)

### Problem
You are given a matrix with `R` rows and `C` columns.
**Each row is sorted** in ascending order, but the columns are **not** necessarily sorted.
Find the **median** of all `R * C` elements.

### Sample (Input/Output)
```text
Input: matrix = [[1, 3, 5], [2, 6, 9], [3, 6, 9]]
Output: 5
Explanation: Sorted values are 1,2,3,3,5,6,6,9,9. The middle (5th) is 5.
```

### Procedure (what to do)
- In each sorted row, use `upper_bound(row.begin(), row.end(), mid)`, which gives the number of elements
  `<= mid` in that row.
- Sum these counts over all rows.

### Pseudo-code
```text
need = (R*C)//2 + 1
lo = min(row[0] for row in matrix)
hi = max(row[-1] for row in matrix)
while lo < hi:
    mid = (lo + hi)//2
    count = sum(upper_bound(row, mid) for row in matrix)
    if count >= need: hi = mid
    else: lo = mid + 1
return lo
```

### Step-by-step data changes (example)
Dry run on sample 1:

- `need = 5`, low = 1, high = 9.
- `mid = 5`: counts per row are `upper_bound([1,3,5],5)=3`,
  `upper_bound([2,6,9],5)=1`, `upper_bound([3,6,9],5)=1`. Total = 5 >= 5. `high = 5`.
- `mid = 3`: counts are 2, 1, 1 -> total 4 < 5. `low = 4`.
- `mid = 4`: counts are 2, 1, 1 -> total 4 < 5. `low = 5`.
- Now `low == high == 5`. Answer `5`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int medianRowWise(const vector<vector<int>>& matrix) {
    int rows = static_cast<int>(matrix.size());
    int cols = static_cast<int>(matrix[0].size());
    int need = (rows * cols) / 2 + 1;

    int lo = INT_MAX;
    int hi = INT_MIN;
    for (const auto& row : matrix) {
        lo = min(lo, row.front());
        hi = max(hi, row.back());
    }

    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        int count = 0;
        for (const auto& row : matrix) {
            count += static_cast<int>(upper_bound(row.begin(), row.end(), mid) - row.begin());
        }
        if (count >= need) {
            hi = mid;
        } else {
            lo = mid + 1;
        }
    }

    return lo;
}

int main() {
    cout << medianRowWise({{1, 3, 5}, {2, 6, 9}, {3, 6, 9}}) << "\n"; // 5
    cout << medianRowWise({{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}) << "\n"; // 5
    cout << medianRowWise({{7, 10, 20}}) << "\n";                     // 10
    return 0;
}
```

---

## 21. Minimize Max Distance to Gas Station

**Difficulty:**  
**File:** [21-minimize-max-distance-to-gas-station.md](21-minimize-max-distance-to-gas-station.md)

### Problem
There is a number line with existing gas stations at given positions.
You may add **`k` new stations** anywhere (positions can be fractional).
After adding them, look at the distance between every two neighbouring stations.
Choose the positions to **minimise the largest such distance**.
Return that minimum possible maximum distance.

### Sample (Input/Output)
```text
Input: stations = [1, 2, 3, 4, 5], k = 1
Output: 1.0
Explanation: One new station can split one gap, but the other gaps stay 1, so the max stays 1.
```

### Procedure (what to do)
- `lo = 0`, `hi = max gap between existing neighbouring stations`.
- Repeat enough times (about 100) for precision:
  - `mid = (lo + hi) / 2`.
  - If `needed(mid) <= k`, set `hi = mid`.
  - Else set `lo = mid`.
- Return `hi`.

### Pseudo-code
```text
sort(stations)
lo, hi = 0.0, max gap
for _ in range(100):
    mid = (lo + hi) / 2
    needed = 0
    for each gap g:
        needed += ceil(g / mid) - 1
    if needed <= k: hi = mid
    else: lo = mid
return hi
```

### Step-by-step data changes (example)
Dry run on sample 2, `stations = [1,10]`, `k = 1`, gap `9`:

| mid | ceil(9/mid)-1 | <= 1? | Range |
|-----|----------------|-------|-------|
| 4.5 | 1 | Yes | hi=4.5 |
| 2.25 | 3 | No | lo=2.25 |
| 3.375 | 2 | No | lo=3.375 |
| 4.21875 | 2 | No | lo=4.21875 |

Answer `4.5`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

double minMaxDistance(vector<int> stations, int k) {
    sort(stations.begin(), stations.end());
    int n = (int)stations.size();

    double hi = 0.0;
    for (int i = 1; i < n; ++i) {
        hi = max(hi, (double)(stations[i] - stations[i - 1]));
    }

    if (hi == 0.0) return 0.0;

    double lo = 0.0;
    for (int iter = 0; iter < 100; ++iter) {
        double mid = (lo + hi) / 2.0;
        long long needed = 0;
        for (int i = 1; i < n; ++i) {
            double gap = (double)(stations[i] - stations[i - 1]);
            needed += (long long)ceil(gap / mid) - 1;
            if (needed > k) break;
        }

        if (needed <= k) {
            hi = mid;
        } else {
            lo = mid;
        }
    }

    return hi;
}

int main() {
    cout << fixed << setprecision(1);
    cout << minMaxDistance({1, 2, 3, 4, 5}, 1) << "\n";
    cout << minMaxDistance({1, 10}, 1) << "\n";
    cout << minMaxDistance({1, 10}, 2) << "\n";
    return 0;
}
```

---

## 22. Edit Distance

**Difficulty:**  
**File:** [22-edit-distance.md](22-edit-distance.md)

### Problem
You are given two strings, word1 and word2. You may do three operations on word1:

### Sample (Input/Output)
```text
Input: word1 = "horse", word2 = "ros"
Output: 3
Explanation: horse -> rorse (replace h) -> rose (delete r) -> ros (delete e).
```

### Procedure (what to do)
Pattern: build a 2D table where rows are prefixes of word1 and columns are prefixes of word2.
- `dp[i][0] = i`: delete all i characters of word1.
- `dp[0][j] = j`: insert all j characters of word2.
- If `word1[i-1] == word2[j-1]`: the last characters already match, so `dp[i][j] = dp[i-1][j-1]`.
- Else take 1 plus the best of:
  - `dp[i-1][j]` + delete `word1[i-1]`
  - `dp[i][j-1]` + insert `word2[j-1]`
  - `dp[i-1][j-1]` + replace `word1[i-1]` with `word2[j-1]`
Important: the table is filled top to bottom, left to right, because each cell uses the cell above, the cell to the left, and the diagonal cell.

### Pseudo-code
```text
for i in 1..m:
  for j in 1..n:
    if w1[i-1] == w2[j-1]: dp[i][j] = dp[i-1][j-1]
    else: dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
```

### Step-by-step data changes (example)
Dry run on word1 = "horse", word2 = "ros" (only the needed part shown):

|       | "" | r | o | s |
|-------|----|---|---|---|
| ""    | 0  | 1 | 2 | 3 |
| h     | 1  | 1 | 2 | 3 |
| ho    | 2  | 2 | 1 | 2 |
| hor   | 3  | 2 | 2 | 2 |
| hors  | 4  | 3 | 3 | 2 |
| horse | 5  | 4 | 4 | 3 |

Answer is `dp[5][3] = 3`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int minDistance(const string& word1, const string& word2) {
    int m = (int)word1.size(), n = (int)word2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));

    for (int i = 0; i <= m; ++i) dp[i][0] = i;
    for (int j = 0; j <= n; ++j) dp[0][j] = j;

    for (int i = 1; i <= m; ++i) {
        for (int j = 1; j <= n; ++j) {
            if (word1[i - 1] == word2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1];
            } else {
                dp[i][j] = 1 + min({dp[i - 1][j],      // delete from word1
                                    dp[i][j - 1],      // insert into word1
                                    dp[i - 1][j - 1]}); // replace
            }
        }
    }
    return dp[m][n];
}

int main() {
    cout << minDistance("horse", "ros") << "\n";
    cout << minDistance("intention", "execution") << "\n";
    cout << minDistance("", "abc") << "\n";
    cout << minDistance("abc", "abc") << "\n";
    return 0;
}
```

---

## 23. Regular Expression Matching

**Difficulty:**  
**File:** [23-regular-expression-matching.md](23-regular-expression-matching.md)

### Problem
You are given a text string `s` and a pattern `p`. Decide if the whole text matches the whole pattern.

### Sample (Input/Output)
```text
Input: s = "aa", p = "a*"
Output: true
Explanation: "a*" can produce "aa" (two copies of a).
```

### Procedure (what to do)
Pattern: 2D string DP, but the `*` token looks two cells back.
- `dp[0][0] = true`: empty text matches empty pattern.
- For the first row, `dp[0][j]` is true only when `p[j-1] == '*'` and `dp[0][j-2]` is true. This means the `x*` token is used zero times.
- `dp[i][0] = false` for i > 0: a non-empty text cannot match an empty pattern.
1. If `p[j-1]` is a normal character equal to `s[i-1]`, or `p[j-1] == '.'`:
   `dp[i][j] = dp[i-1][j-1]`. We consume one text char and one pattern char.
2. Else if `p[j-1] == '*'`, look at the character before it, `p[j-2]`:
   - Zero copies: `dp[i][j] = dp[i][j-2]`.
   - One or more copies: if `p[j-2] == '.'` or `p[j-2] == s[i-1]`, then `dp[i][j] = dp[i-1][j]`. We consume one text char but keep the same pattern token.
   - Combine them with OR.
3. Else: `dp[i][j] = false`.

### Pseudo-code
```text
dp[0][0] = true
for j in 1..n:
  if p[j-1] == '*' and dp[0][j-2]: dp[0][j] = true
for i in 1..m:
  for j in 1..n:
    if p[j-1] == '.' or p[j-1] == s[i-1]: dp[i][j] = dp[i-1][j-1]
    elif p[j-1] == '*':
      zero = dp[i][j-2]
      more = (p[j-2] == '.' or p[j-2] == s[i-1]) and dp[i-1][j]
      dp[i][j] = zero or more
```

### Step-by-step data changes (example)
Dry run on s = "aa", p = "a*" (rows are s prefixes, columns p prefixes):

|       | "" | a  | a* |
|-------|----|----|----|
| ""    | T  | F  | T  |
| a     | F  | T  | T  |
| aa    | F  | F  | T  |

The answer `dp[2][2]` is true.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

bool isMatch(const string& s, const string& p) {
    int m = (int)s.size(), n = (int)p.size();
    vector<vector<bool>> dp(m + 1, vector<bool>(n + 1, false));
    dp[0][0] = true;

    for (int j = 2; j <= n; ++j) {
        if (p[j - 1] == '*' && dp[0][j - 2]) {
            dp[0][j] = true;
        }
    }

    for (int i = 1; i <= m; ++i) {
        for (int j = 1; j <= n; ++j) {
            if (p[j - 1] == '.' || p[j - 1] == s[i - 1]) {
                dp[i][j] = dp[i - 1][j - 1];
            } else if (p[j - 1] == '*') {
                bool zero = dp[i][j - 2]; // use starred token zero times
                bool more = (p[j - 2] == '.' || p[j - 2] == s[i - 1]) && dp[i - 1][j];
                dp[i][j] = zero || more;
            }
        }
    }

    return dp[m][n];
}

int main() {
    cout << boolalpha;
    cout << isMatch("aa", "a*") << "\n";
    cout << isMatch("ab", ".*") << "\n";
    cout << isMatch("mississippi", "mis*is*p*.") << "\n";
    cout << isMatch("", "a*") << "\n";
    cout << isMatch("aab", "c*a*b") << "\n";
    return 0;
}
```

---

## 24. Wildcard Matching

**Difficulty:**  
**File:** [24-wildcard-matching.md](24-wildcard-matching.md)

### Problem
You are given a text string `s` and a pattern string `p`. Match the whole text against the whole pattern.

### Sample (Input/Output)
```text
Input: s = "aa", p = "*"
Output: true
Explanation: "*" can match the whole text "aa".
```

### Procedure (what to do)
Pattern: 2D string DP. This looks like edit distance, but here we only ask yes/no, and `*` is a standalone wildcard.
- `dp[0][0] = true`: empty text matches empty pattern.
- `dp[0][j] = dp[0][j-1]` when `p[j-1] == '*'`. A star can match an empty sequence, so it can vanish.
- `dp[i][0] = false` for i > 0: a non-empty text cannot match an empty pattern.
1. If `p[j-1] == '*'`:
   - Use the star to match nothing: `dp[i][j-1]`.
   - Use the star to eat one more text character: `dp[i-1][j]`.
   - `dp[i][j] = dp[i-1][j] or dp[i][j-1]`.
2. Else if `p[j-1] == '?'` or `p[j-1] == s[i-1]`:
   - `dp[i][j] = dp[i-1][j-1]`.
3. Else:
   - `dp[i][j] = false`.

### Pseudo-code
```text
dp[0][0] = true
for j in 1..n:
  if p[j-1] == '*': dp[0][j] = dp[0][j-1]
for i in 1..m:
  for j in 1..n:
    if p[j-1] == '*': dp[i][j] = dp[i-1][j] or dp[i][j-1]
    elif p[j-1] == '?' or p[j-1] == s[i-1]: dp[i][j] = dp[i-1][j-1]
```

### Step-by-step data changes (example)
Dry run on s = "adceb", p = "*a*b" (small table):

|        | "" | * | *a | *a* | *a*b |
|--------|----|---|----|-----|------|
| ""     | T  | T | F  | T   | F    |
| a      | F  | T | T  | T   | F    |
| ad     | F  | T | F  | T   | F    |
| adc    | F  | T | F  | T   | F    |
| adce   | F  | T | F  | T   | F    |
| adceb  | F  | T | F  | T   | T    |

The answer `dp[5][4]` is true.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

bool isMatch(const string& s, const string& p) {
    int m = (int)s.size(), n = (int)p.size();
    vector<vector<bool>> dp(m + 1, vector<bool>(n + 1, false));
    dp[0][0] = true;

    for (int j = 1; j <= n; ++j) {
        if (p[j - 1] == '*') dp[0][j] = dp[0][j - 1];
    }

    for (int i = 1; i <= m; ++i) {
        for (int j = 1; j <= n; ++j) {
            if (p[j - 1] == '*') {
                dp[i][j] = dp[i - 1][j] || dp[i][j - 1]; // eat one char or match nothing
            } else if (p[j - 1] == '?' || p[j - 1] == s[i - 1]) {
                dp[i][j] = dp[i - 1][j - 1];
            }
        }
    }

    return dp[m][n];
}

int main() {
    cout << boolalpha;
    cout << isMatch("aa", "*") << "\n";
    cout << isMatch("cb", "?a") << "\n";
    cout << isMatch("adceb", "*a*b") << "\n";
    cout << isMatch("acdcb", "a*c?b") << "\n";
    cout << isMatch("", "*") << "\n";
    cout << isMatch("abc", "a?c") << "\n";
    return 0;
}
```

---

## 25. Longest Palindromic Subsequence

**Difficulty:**  
**File:** [25-longest-palindromic-subsequence.md](25-longest-palindromic-subsequence.md)

### Problem
Given a string `s`, find the length of the longest subsequence that is a palindrome.

### Sample (Input/Output)
```text
Input: s = "bbbab"
Output: 4
Explanation: The longest palindromic subsequence is "bbbb" (skip the a).
```

### Procedure (what to do)
Pattern: interval DP. The state is a range `[i, j]` of the string.
- `dp[i][i] = 1` for every i. A single character is a palindrome.
- If `s[i] == s[j]`, we can use both ends: `dp[i][j] = dp[i+1][j-1] + 2`.
- If `s[i] != s[j]`, at least one end cannot be in the best palindrome: `dp[i][j] = max(dp[i+1][j], dp[i][j-1])`.

### Pseudo-code
```text
for i in 0..n-1: dp[i][i] = 1
for length in 2..n:
  for i in 0..n-length:
    j = i + length - 1
    if s[i] == s[j]:
      dp[i][j] = (dp[i+1][j-1] if length > 2 else 0) + 2
    else:
      dp[i][j] = max(dp[i+1][j], dp[i][j-1])
```

### Step-by-step data changes (example)
Dry run on s = "bbbab" (indices 0..4). Some cells:

| Range | Chars | Result | Why |
|-------|-------|--------|-----|
| [0,0] | b | 1 | base |
| [0,1] | bb | 2 | ends match, 0 + 2 |
| [1,4] | bbab | 3 | ends b,b match, inner "ba" gives 1, so 1+2 |
| [0,4] | bbbab | 4 | ends b,b match, inner "bba" gives 2, so 2+2 |

Answer `dp[0][4] = 4`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int longestPalindromeSubseq(const string& s) {
    int n = (int)s.size();
    if (n == 0) return 0;

    vector<vector<int>> dp(n, vector<int>(n, 0));
    for (int i = 0; i < n; ++i) dp[i][i] = 1;

    for (int len = 2; len <= n; ++len) {
        for (int i = 0; i + len - 1 < n; ++i) {
            int j = i + len - 1;
            if (s[i] == s[j]) {
                int inner = (len > 2) ? dp[i + 1][j - 1] : 0;
                dp[i][j] = inner + 2;
            } else {
                dp[i][j] = max(dp[i + 1][j], dp[i][j - 1]);
            }
        }
    }

    return dp[0][n - 1];
}

int main() {
    cout << longestPalindromeSubseq("bbbab") << "\n";
    cout << longestPalindromeSubseq("cbbd") << "\n";
    cout << longestPalindromeSubseq("a") << "\n";
    cout << longestPalindromeSubseq("abcde") << "\n";
    cout << longestPalindromeSubseq("") << "\n";
    return 0;
}
```

---

## 26. Palindrome Partitioning II

**Difficulty:**  
**File:** [26-palindrome-partitioning-ii.md](26-palindrome-partitioning-ii.md)

### Problem
Given a string `s`, split it into pieces so that every piece is a palindrome. Find the minimum number of cuts needed.

### Sample (Input/Output)
```text
Input: s = "aab"
Output: 1
Explanation: Cut once into "aa" and "b". Both are palindromes.
```

### Procedure (what to do)
- Single characters are palindromes.
- A range is a palindrome if `s[i] == s[j]` and the inside `s[i+1..j-1]` is a palindrome (or the range has length 1 or 2).
- If `s[0:i]` itself is a palindrome, `dp[i] = 0`.
- Otherwise try every last piece `s[j:i]`. If it is a palindrome, we pay one cut before it: `dp[j] + 1`.
- Take the minimum over all valid j.
- Also remember the fallback of cutting every character: at most `i - 1` cuts.

### Pseudo-code
```text
compute isPal[i][j]
dp[0] = 0
for i in 1..n:
  if isPal[0][i-1]: dp[i] = 0
  else:
    dp[i] = i - 1
    for j in 1..i-1:
      if isPal[j][i-1]:
        dp[i] = min(dp[i], dp[j] + 1)
```

### Step-by-step data changes (example)
Dry run on s = "aab":

| prefix i | substring | is palindrome? | best dp[i] |
|----------|-----------|----------------|------------|
| 1 | "a" | yes | 0 |
| 2 | "aa" | yes | 0 |
| 3 | "aab" | no | last piece "b" is pal, dp[2] + 1 = 1 |

Answer `dp[3] = 1`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int minCut(const string& s) {
    int n = (int)s.size();
    if (n <= 1) return 0;

    vector<vector<bool>> isPal(n, vector<bool>(n, false));
    for (int i = n - 1; i >= 0; --i) {
        for (int j = i; j < n; ++j) {
            if (s[i] == s[j] && (j - i <= 2 || isPal[i + 1][j - 1])) {
                isPal[i][j] = true;
            }
        }
    }

    vector<int> dp(n + 1, 0);
    for (int i = 1; i <= n; ++i) {
        if (isPal[0][i - 1]) {
            dp[i] = 0;
        } else {
            int best = i - 1;
            for (int j = 1; j < i; ++j) {
                if (isPal[j][i - 1]) {
                    best = min(best, dp[j] + 1);
                }
            }
            dp[i] = best;
        }
    }

    return dp[n];
}

int main() {
    cout << minCut("aab") << "\n";
    cout << minCut("a") << "\n";
    cout << minCut("ab") << "\n";
    cout << minCut("racecar") << "\n";
    cout << minCut("abcde") << "\n";
    return 0;
}
```

---

## 27. Burst Balloons

**Difficulty:**  
**File:** [27-burst-balloons.md](27-burst-balloons.md)

### Problem
You have `n` balloons in a row. Balloon i has value `nums[i]`. When you burst balloon i, you earn:

### Sample (Input/Output)
```text
Input: nums = [3, 1, 5, 8]
Output: 167
Explanation: Burst 1 (3*1*5=15), then 5 (3*5*8=120), then 3 (1*3*8=24),
then 8 (1*8*1=8). Total = 15 + 120 + 24 + 8 = 167.
```

### Procedure (what to do)
Pattern: interval DP with virtual boundary balloons.
- Start with length 2 (no room for a k), which gives 0.
- Then length 3, 4, up to the full array.

### Pseudo-code
```text
a = [1] + nums + [1]
for length in 2..len(a)-1:
  for i in 0..len(a)-length-1:
    j = i + length
    for k in i+1..j-1:
      dp[i][j] = max(dp[i][j],
                     dp[i][k] + dp[k][j] + a[i]*a[k]*a[j])
return dp[0][len(a)-1]
```

### Step-by-step data changes (example)
Dry run on nums = [3, 1, 5, 8], so a = [1, 3, 1, 5, 8, 1]. The best total is 167. One optimal choice of last balloons gives: burst 1 first in its zone, then 5, then 3, then 8, as in the sample.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int maxCoins(vector<int> nums) {
    vector<int> a;
    a.push_back(1);
    for (int x : nums) a.push_back(x);
    a.push_back(1);

    int n = (int)a.size();
    vector<vector<int>> dp(n, vector<int>(n, 0));

    for (int len = 2; len < n; ++len) {
        for (int i = 0; i + len < n; ++i) {
            int j = i + len;
            for (int k = i + 1; k < j; ++k) {
                int coins = dp[i][k] + dp[k][j] + a[i] * a[k] * a[j];
                if (coins > dp[i][j]) dp[i][j] = coins;
            }
        }
    }

    return dp[0][n - 1];
}

int main() {
    cout << maxCoins({3, 1, 5, 8}) << "\n";
    cout << maxCoins({1, 5}) << "\n";
    cout << maxCoins({}) << "\n";
    cout << maxCoins({7}) << "\n";
    return 0;
}
```

---

## 28. Matrix Chain Multiplication

**Difficulty:**  
**File:** [28-matrix-chain-multiplication.md](28-matrix-chain-multiplication.md)

### Problem
You are given the dimensions of a chain of matrices. Matrix i has size `p[i-1] x p[i]`, for i from 1 to n. So an array `p` of length n+1 describes n matrices.

### Sample (Input/Output)
```text
Input: p = [10, 30, 5, 60]
Output: 4500
Explanation: Matrices are 10x30, 30x5, 5x60.
( (A1 A2) A3 ) costs 10*30*5 + 10*5*60 = 1500 + 3000 = 4500.
```

### Procedure (what to do)
Pattern: interval DP over a chain of matrices.
- `dp[i][i] = 0`. A single matrix needs no multiplication.
           dp[i][k] + dp[k+1][j] + p[i-1] * p[k] * p[j]

### Pseudo-code
```text
for i in 1..n: dp[i][i] = 0
for length in 2..n:
  for i in 1..n-length+1:
    j = i + length - 1
    dp[i][j] = infinity
    for k in i..j-1:
      cost = dp[i][k] + dp[k+1][j] + p[i-1]*p[k]*p[j]
      dp[i][j] = min(dp[i][j], cost)
return dp[1][n]
```

### Step-by-step data changes (example)
Dry run on p = [1, 2, 3, 4]:

| Chain | Length | Options | Best |
|-------|--------|---------|------|
| 1..2 | 2 | k=1: 0+0+1*2*3 = 6 | 6 |
| 2..3 | 2 | k=2: 0+0+2*3*4 = 24 | 24 |
| 1..3 | 3 | k=1: 0+24+1*2*4=32; k=2: 6+0+1*3*4=18 | 18 |

Answer `dp[1][3] = 18`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

long long matrixChainOrder(const vector<int>& p) {
    int n = (int)p.size() - 1; // number of matrices
    if (n <= 1) return 0;

    const long long INF = (long long)4e18;
    vector<vector<long long>> dp(n + 1, vector<long long>(n + 1, 0));

    for (int len = 2; len <= n; ++len) {
        for (int i = 1; i + len - 1 <= n; ++i) {
            int j = i + len - 1;
            dp[i][j] = INF;
            for (int k = i; k < j; ++k) {
                long long cost = dp[i][k] + dp[k + 1][j] +
                                 1LL * p[i - 1] * p[k] * p[j];
                if (cost < dp[i][j]) dp[i][j] = cost;
            }
        }
    }

    return dp[1][n];
}

int main() {
    cout << matrixChainOrder({10, 30, 5, 60}) << "\n";
    cout << matrixChainOrder({1, 2, 3, 4}) << "\n";
    cout << matrixChainOrder({5, 10}) << "\n";
    cout << matrixChainOrder({2, 3, 4, 5, 6}) << "\n";
    return 0;
}
```

---

## 29. Egg Dropping Puzzle

**Difficulty:**  
**File:** [29-egg-dropping-puzzle.md](29-egg-dropping-puzzle.md)

### Problem
You have `eggs` identical eggs and a building with `floors` floors. There is some highest floor from which an egg can be dropped without breaking. Floors above it break eggs; floors at or below it do not.

### Sample (Input/Output)
```text
Input: eggs = 1, floors = 2
Output: 2
Explanation: With one egg you must test floor 1, then floor 2. So 2 drops.
```

### Procedure (what to do)
Pattern: DP with a minimax choice.
- `dp[e][0] = 0`: zero floors need zero drops.
- `dp[0][f]` is not used; with zero eggs we cannot test. The code starts e from 1.
- `dp[1][f] = f`: with one egg, you must test from the bottom one floor at a time.
- `dp[e][1] = 1` for e >= 1: one floor needs one drop.
- If it breaks, the critical floor is below x: `dp[e-1][x-1]`.
- If it survives, the critical floor is at or above x: `dp[e][f-x]`.
- The worst case for this choice is `1 + max(breaks, survives)`.
- Choose x that gives the minimum over all choices.
           max(dp[e-1][x-1], dp[e][f-x])

### Pseudo-code
```text
for f in 1..floors: dp[1][f] = f
for e in 2..eggs:
  for f in 1..floors:
    dp[e][f] = infinity
    for x in 1..f:
      worst = 1 + max(dp[e-1][x-1], dp[e][f-x])
      dp[e][f] = min(dp[e][f], worst)
return dp[eggs][floors]
```

### Step-by-step data changes (example)
Dry run for eggs = 2, floors = 6:

| Drop floor x | Breaks: dp[1][x-1] | Survives: dp[2][6-x] | Worst |
|--------------|-------------------|----------------------|-------|
| 1 | 0 | dp[2][5] = 3 | 3 |
| 2 | 1 | dp[2][4] = 3 | 3 |
| 3 | 2 | dp[2][3] = 2 | 2 |
| 4 | 3 | dp[2][2] = 2 | 3 |
| 5 | 4 | dp[2][1] = 1 | 4 |
| 6 | 5 | 0 | 5 |

Minimum worst is 2, so `dp[2][6] = 1 + 2 = 3`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int eggDrop(int eggs, int floors) {
    if (eggs <= 0 || floors <= 0) return 0;

    vector<vector<int>> dp(eggs + 1, vector<int>(floors + 1, 0));

    for (int f = 1; f <= floors; ++f) dp[1][f] = f;

    for (int e = 2; e <= eggs; ++e) {
        for (int f = 1; f <= floors; ++f) {
            dp[e][f] = INT_MAX;
            for (int x = 1; x <= f; ++x) {
                int worst = 1 + max(dp[e - 1][x - 1], dp[e][f - x]);
                dp[e][f] = min(dp[e][f], worst);
            }
        }
    }

    return dp[eggs][floors];
}

int main() {
    cout << eggDrop(1, 2) << "\n";
    cout << eggDrop(2, 6) << "\n";
    cout << eggDrop(2, 10) << "\n";
    cout << eggDrop(3, 14) << "\n";
    cout << eggDrop(2, 0) << "\n";
    return 0;
}
```

---

## 30. Partition Equal Subset Sum / Min Subset Sum Difference

**Difficulty:**  
**File:** [30-partition-equal-subset-sum.md](30-partition-equal-subset-sum.md)

### Problem
### Main problem: Partition Equal Subset Sum

### Sample (Input/Output)
```text
Input: nums = [1, 5, 11, 5]
Output: true
Explanation: Total is 22. Subset [11] and subset [1, 5, 5] both sum to 11.
```

### Procedure (what to do)
Pattern: 0/1 subset-sum knapsack. The "weight" of each item is its value, and the "capacity" is the target sum.
1. Compute `total = sum(nums)`. If `total` is odd, return false.
2. Set `target = total / 2`. We need a subset that sums exactly to target.
3. Create a boolean array `dp` of size `target + 1`. `dp[s]` is true if sum s can be made.
4. `dp[0] = true`, because the empty subset makes sum 0.
5. For each number `num`:
   - Traverse sums from `target` down to `num`.
   - If `dp[s - num]` is true, then `dp[s]` becomes true.
   - Traversing downward is required so each number is used at most once.
6. Return `dp[target]`.

### Pseudo-code
```text
total = sum(nums)
if total is odd: return false
target = total / 2
dp[0] = true
for num in nums:
  for s from target down to num:
    dp[s] = dp[s] or dp[s - num]
return dp[target]
```

### Step-by-step data changes (example)
Dry run on nums = [1, 5, 11, 5], target = 11:

| After item | Reachable sums (up to 11) |
|------------|---------------------------|
| start | 0 |
| 1 | 0, 1 |
| 5 | 0, 1, 5, 6 |
| 11 | 0, 1, 5, 6, 11 |
| 5 | 0, 1, 5, 6, 10, 11 |

`dp[11]` is true, so the answer is true.

### Minimum subset sum difference

Let `total = sum(nums)` and `half = total / 2`. Run the same subset-sum DP up to `half`. Find the largest reachable sum `s <= half`. The other subset has sum `total - s`, so the difference is `total - 2*s`. Smaller difference means `s` as close to half as possible.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

bool canPartition(const vector<int>& nums) {
    int total = 0;
    for (int x : nums) total += x;
    if (total % 2 != 0) return false;

    int target = total / 2;
    vector<char> dp(target + 1, false);
    dp[0] = true;

    for (int num : nums) {
        for (int s = target; s >= num; --s) {
            if (dp[s - num]) dp[s] = true;
        }
    }

    return dp[target];
}

int main() {
    cout << boolalpha;
    cout << canPartition({1, 5, 11, 5}) << "\n";
    cout << canPartition({1, 2, 3, 5}) << "\n";
    cout << canPartition({2, 2, 3, 5}) << "\n";
    cout << canPartition({}) << "\n";
    return 0;
}
```

---

## 31. Target Sum (count ways)

**Difficulty:**  
**File:** [31-target-sum.md](31-target-sum.md)

### Problem
You are given an array of integers `nums` and an integer `target`. For each number, choose either a plus sign or a minus sign in front of it. Count how many different sign assignments make the final expression equal to `target`.

### Sample (Input/Output)
```text
Input: nums = [1, 1, 1, 1, 1], target = 3
Output: 5
Explanation: Choose four plus signs and one minus sign. There are 5 positions for the minus sign.
```

### Procedure (what to do)
Pattern: reduce to 0/1 subset-sum counting.
- If `abs(target) > total`, it is impossible because even all plus signs cannot reach it.
- If `(total + target)` is odd, the division is not an integer, so return 0.
- `needed` must be between 0 and total.
- `dp[0] = 1`: the empty subset is one way to make 0.
- For each number `num`, scan sums from `needed` down to `num`.
- `dp[s] += dp[s - num]`.
- The backward scan keeps each number usable at most once (0/1 knapsack).
- Answer is `dp[needed]`.

### Pseudo-code
```text
total = sum(nums)
if abs(target) > total: return 0
if (total + target) % 2 != 0: return 0
needed = (total + target) / 2
dp[0] = 1
for num in nums:
  for s from needed down to num:
    dp[s] += dp[s - num]
return dp[needed]
```

### Step-by-step data changes (example)
Dry run on nums = [1, 1, 1, 1, 1], target = 3:

- total = 5, needed = (5 + 3) / 2 = 4.
- Count subsets of sum 4 from five ones: choose 4 of the 5 positions, so C(5,4) = 5.
- Answer 5.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int findTargetSumWays(const vector<int>& nums, int target) {
    int total = 0;
    for (int x : nums) total += x;
    if (abs(target) > total) return 0;
    if ((total + target) % 2 != 0) return 0;

    int needed = (total + target) / 2;
    vector<int> dp(needed + 1, 0);
    dp[0] = 1;

    for (int num : nums) {
        for (int s = needed; s >= num; --s) {
            dp[s] += dp[s - num];
        }
    }

    return dp[needed];
}

int main() {
    cout << findTargetSumWays({1, 1, 1, 1, 1}, 3) << "\n";
    cout << findTargetSumWays({1, 2, 3}, 0) << "\n";
    cout << findTargetSumWays({1, 2, 3}, 6) << "\n";
    cout << findTargetSumWays({0, 0, 0, 0, 0}, 0) << "\n";
    cout << findTargetSumWays({1}, 2) << "\n";
    return 0;
}
```

---

## 32. Russian Doll Envelopes / LIS in O(n log n)

**Difficulty:**  
**File:** [32-russian-doll-envelopes-lis.md](32-russian-doll-envelopes-lis.md)

### Problem
### Main problem: Russian Doll Envelopes

### Sample (Input/Output)
```text
Input: envelopes = [[5, 4], [6, 4], [6, 7], [2, 3]]
Output: 3
Explanation: [2,3] -> [5,4] -> [6,7]. The envelope [6,4] cannot be used after [5,4]
because the height must also increase.
```

### Procedure (what to do)
- Find the first position `pos` where `tails[pos] >= h` using `lower_bound`.
- If no such position, append h. This means we found a longer subsequence.
- Otherwise replace `tails[pos]` with h. This keeps the tail as small as possible for that length, which helps future extensions.

### Pseudo-code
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

### Step-by-step data changes (example)
Dry run on heights [3, 4, 7, 4] from Example 1:

| Height | Action | tails |
|--------|--------|-------|
| 3 | append | [3] |
| 4 | append | [3, 4] |
| 7 | append | [3, 4, 7] |
| 4 | replace 7 | [3, 4, 4] |

Length 3. Correct.


### C++ Code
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

---

## 33. Maximum Profit in Job Scheduling

**Difficulty:**  
**File:** [33-maximum-profit-in-job-scheduling.md](33-maximum-profit-in-job-scheduling.md)

### Problem
You have `n` jobs. Each job has a start time, an end time, and a profit. If you choose a job, you must work on it from its start to its end. Two jobs are compatible if they do not overlap. A job that ends at time t and a job that starts at time t **are** compatible.

### Sample (Input/Output)
```text
Input: startTime = [1, 2, 3, 3], endTime = [3, 4, 5, 6], profit = [50, 10, 40, 70]
Output: 120
Explanation: Take job 1 (1 to 3, profit 50) and job 4 (3 to 6, profit 70).
They touch at time 3, so they do not overlap. Total 120.
```

### Procedure (what to do)
Pattern: weighted interval scheduling with DP and binary search.
- `dp[0] = 0`: no jobs, no profit.
- For job i (1-indexed after sorting), let `(e, s, p)` be its end, start, and profit.
- Find `k` = the number of jobs among the first i-1 that end at or before `s`. Because the array is sorted by end, this is a binary search.
- We have two choices:
  - Skip job i: `dp[i-1]`.
  - Take job i: `dp[k] + p`, because the best compatible schedule uses the first k jobs.
- `dp[i] = max(dp[i-1], dp[k] + p)`.

### Pseudo-code
```text
jobs = sorted(zip(endTime, startTime, profit))
ends = [end for each job]
dp[0] = 0
for i in 1..n:
  e, s, p = jobs[i-1]
  k = upper_bound(ends[0:i-1], s)
  dp[i] = max(dp[i-1], dp[k] + p)
return dp[n]
```

### Step-by-step data changes (example)
Dry run on Example 1:

Sorted by end: `(3,1,50)`, `(4,2,10)`, `(5,3,40)`, `(6,3,70)`.

| i | Job (end, start, profit) | k = ends <= start | dp[i] |
|---|--------------------------|-------------------|-------|
| 1 | (3, 1, 50) | 0 | max(0, 0+50) = 50 |
| 2 | (4, 2, 10) | 0 | max(50, 0+10) = 50 |
| 3 | (5, 3, 40) | 1 | max(50, 50+40) = 90 |
| 4 | (6, 3, 70) | 1 | max(90, 50+70) = 120 |

Answer 120.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int jobScheduling(const vector<int>& startTime, const vector<int>& endTime,
                  const vector<int>& profit) {
    int n = (int)startTime.size();
    struct Job { int end, start, profit; };
    vector<Job> jobs(n);
    for (int i = 0; i < n; ++i) {
        jobs[i] = {endTime[i], startTime[i], profit[i]};
    }
    sort(jobs.begin(), jobs.end(), [](const Job& a, const Job& b) {
        return a.end < b.end;
    });

    vector<int> ends(n);
    for (int i = 0; i < n; ++i) ends[i] = jobs[i].end;

    vector<int> dp(n + 1, 0);
    for (int i = 1; i <= n; ++i) {
        int s = jobs[i - 1].start;
        int gain = jobs[i - 1].profit;
        int k = int(upper_bound(ends.begin(), ends.begin() + (i - 1), s) - ends.begin());
        dp[i] = max(dp[i - 1], dp[k] + gain);
    }

    return dp[n];
}

int main() {
    cout << jobScheduling({1,2,3,3}, {3,4,5,6}, {50,10,40,70}) << "\n";
    cout << jobScheduling({1,2,3,4,6}, {3,5,10,6,9}, {20,20,100,70,60}) << "\n";
    cout << jobScheduling({1,1,1}, {2,3,4}, {5,6,7}) << "\n";
    cout << jobScheduling({}, {}, {}) << "\n";
    return 0;
}
```

---

## 34. Best Time to Buy and Sell Stock IV

**Difficulty:**  
**File:** [34-best-time-to-buy-and-sell-stock-iv.md](34-best-time-to-buy-and-sell-stock-iv.md)

### Problem
You get an array `prices`, where `prices[i]` is the stock price on day `i`.
You may complete at most `k` transactions. One transaction is: buy one share, then
sell it later. You must sell before you buy again (you can hold only one share at a
time). Find the maximum profit.

### Sample (Input/Output)
```text
Input: k = 2, prices = [2, 4, 1]
Output: 2
Explanation: Buy on day 0 at 2, sell on day 1 at 4, profit = 2.
```

### Procedure (what to do)
Pattern: **state machine DP**. For each transaction number `j` we keep two values:
- `buy[j] = max(buy[j], sell[j-1] - p)` - either skip, or buy now using money from `j-1` sells.
- `sell[j] = max(sell[j], buy[j] + p)` - either skip, or sell now.

### Pseudo-code
```text
buy[j] = max(buy[j], sell[j-1] - price)
sell[j] = max(sell[j], buy[j] + price)
```

### Step-by-step data changes (example)
Dry run on sample 1, `k=2`, prices `[2,4,1]`:
- price 2: buy1=-2, sell1=0; buy2=-2, sell2=0
- price 4: sell1=2, sell2=2
- price 1: buy2=1, sell2 stays 2

Answer `sell[2] = 2`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int maxProfit(int k, const vector<int>& prices) {
    int n = (int)prices.size();
    if (n == 0 || k == 0) return 0;

    if (k >= n / 2) {
        int profit = 0;
        for (int i = 1; i < n; ++i) {
            if (prices[i] > prices[i - 1]) profit += prices[i] - prices[i - 1];
        }
        return profit;
    }

    const int NEG = INT_MIN / 4;
    vector<int> buy(k + 1, NEG);
    vector<int> sell(k + 1, 0);

    for (int p : prices) {
        for (int j = k; j >= 1; --j) {
            buy[j] = max(buy[j], sell[j - 1] - p);
            sell[j] = max(sell[j], buy[j] + p);
        }
    }

    return sell[k];
}

int main() {
    cout << maxProfit(2, {2, 4, 1}) << "\n";
    cout << maxProfit(2, {3, 2, 6, 5, 0, 3}) << "\n";
    cout << maxProfit(2, {1, 2, 3, 4, 5}) << "\n";
    return 0;
}
```

---

## 35. Distinct Subsequences

**Difficulty:**  
**File:** [35-distinct-subsequences.md](35-distinct-subsequences.md)

### Problem
We have two strings `s` and `t`. We delete some characters from `s` (possibly none)
without changing the order of the remaining characters. Count how many different ways
produce exactly `t`. Two ways are different if we delete different positions.

### Sample (Input/Output)
```text
Input: s = "rabbbit", t = "rabbit"
Output: 3
Explanation: We must delete one of the three 'b' characters, giving 3 ways.
```

### Procedure (what to do)
Pattern: **2D counting DP**. Let `dp[i][j]` = number of ways to form the first `j`
- `dp[i][0] = 1` for all `i` (empty target needs one way: delete all).
- `dp[0][j] = 0` for `j > 0` (cannot form a non-empty target from nothing).
- If they are equal, we may **use** this char: `dp[i-1][j-1]`.
  We may also **skip** it: `dp[i-1][j]`. So add both.
- If they differ, we must skip it: `dp[i][j] = dp[i-1][j]`.

### Pseudo-code
```text
dp[0] = 1
for ch in s:
    for j from len(t) down to 1:
        if ch == t[j-1]:
            dp[j] += dp[j-1]
return dp[len(t)]
```

### Step-by-step data changes (example)
Dry run on sample 1, `s="rabbbit"`, `t="rabbit"`:
- The only extra char in `s` is an extra `b` (there are three `b`s where `t` needs two).
- Choosing which `b` to skip gives exactly 3 ways, matching the output.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

unsigned long long numDistinct(const string& s, const string& t) {
    int m = (int)t.size();
    vector<unsigned long long> dp(m + 1, 0);
    dp[0] = 1;

    for (char ch : s) {
        for (int j = m; j >= 1; --j) {
            if (ch == t[j - 1]) {
                dp[j] += dp[j - 1];
            }
        }
    }

    return dp[m];
}

int main() {
    cout << numDistinct("rabbbit", "rabbit") << "\n";
    cout << numDistinct("babgbag", "bag") << "\n";
    cout << numDistinct("abc", "") << "\n";
    return 0;
}
```

---

## 36. Interleaving String

**Difficulty:**  
**File:** [36-interleaving-string.md](36-interleaving-string.md)

### Problem
You get three strings `s1`, `s2`, `s3`. We want to build `s3` by merging `s1` and `s2`.
In the merge, the characters of `s1` stay in their original order, and the characters
of `s2` stay in their original order. We take each next character from either `s1` or
`s2`. Return `true` if `s3` can be built this way, else `false`.

### Sample (Input/Output)
```text
Input: s1 = "aabcc", s2 = "dbbca", s3 = "aadbbcbcac"
Output: true
Explanation: Take a,a from s1, then d,b,b,c from s2, then b,c,a,c from s1.
```

### Procedure (what to do)
Pattern: **2D grid DP**. Let `dp[i][j]` be true if the first `i` chars of `s1` and the
- Take from `s1` if `dp[i-1][j]` is true and `s1[i-1] == s3[i+j-1]`.
- Take from `s2` if `dp[i][j-1]` is true and `s2[j-1] == s3[i+j-1]`.
- `dp[i][j]` is true if either option works.

### Pseudo-code
```text
dp[0][0] = true
for i in 0..n:
  for j in 0..m:
    if i>0 and dp[i-1][j] and s1[i-1]==s3[i+j-1]: dp[i][j]=true
    if j>0 and dp[i][j-1] and s2[j-1]==s3[i+j-1]: dp[i][j]=true
```

### Step-by-step data changes (example)
Dry run on sample 1:
- Row 0: match `s2` prefix to `s3` -> works while chars agree.
- Each next row tries to add one more `s1` char or one more `s2` char.
- The final cell `dp[n][m]` becomes true, so answer is true.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

bool isInterleave(const string& s1, const string& s2, const string& s3) {
    int n = (int)s1.size(), m = (int)s2.size();
    if (n + m != (int)s3.size()) return false;

    vector<char> dp(m + 1, false);
    dp[0] = true;
    for (int j = 1; j <= m; ++j) {
        dp[j] = dp[j - 1] && (s2[j - 1] == s3[j - 1]);
    }

    for (int i = 1; i <= n; ++i) {
        dp[0] = dp[0] && (s1[i - 1] == s3[i - 1]);
        for (int j = 1; j <= m; ++j) {
            bool take1 = dp[j] && (s1[i - 1] == s3[i + j - 1]);
            bool take2 = dp[j - 1] && (s2[j - 1] == s3[i + j - 1]);
            dp[j] = take1 || take2;
        }
    }

    return dp[m];
}

int main() {
    cout << boolalpha;
    cout << isInterleave("aabcc", "dbbca", "aadbbcbcac") << "\n";
    cout << isInterleave("aabcc", "dbbca", "aadbbbaccc") << "\n";
    cout << isInterleave("", "", "") << "\n";
    return 0;
}
```

---

## 37. Shortest Common Supersequence

**Difficulty:**  
**File:** [37-shortest-common-supersequence.md](37-shortest-common-supersequence.md)

### Problem
You get two strings `s1` and `s2`. Find the shortest string that has both `s1` and `s2`
as subsequences. A subsequence means we can delete some characters but keep the order.
The answer string itself must contain both, in order, not necessarily continuously.

### Sample (Input/Output)
```text
Input: s1 = "abac", s2 = "cab"
Output: "cabac"
Explanation: Length 5, and it contains "abac" and "cab" in order.
```

### Procedure (what to do)
Key fact: `length(SCS) = len(s1) + len(s2) - len(LCS)`.
1. Build the LCS length table `dp[i][j]` for prefixes of `s1` and `s2`.
2. Walk from `(n, m)` backwards to `(0, 0)`:
   - If `s1[i-1] == s2[j-1]`, this char is common: add it once, move diagonally.
   - Else move in the direction of the larger LCS value, adding that side's char.
3. Add any leftover characters from either string.
4. Reverse the collected characters.

### Pseudo-code
```text
build LCS dp
i=n, j=m, out=[]
while i>0 and j>0:
    if s1[i-1]==s2[j-1]: out.append(s1[i-1]); i--; j--
    elif dp[i-1][j] >= dp[i][j-1]: out.append(s1[i-1]); i--
    else: out.append(s2[j-1]); j--
append remaining chars
return reverse(out)
```

### Step-by-step data changes (example)
Dry run on sample 1, `s1="abac"`, `s2="cab"`:
- LCS is `"ab"`, length 2, so SCS length = 4 + 3 - 2 = 5.
- Walk adds `c`, `a`, `b`, `a`, `c` from the end.
- Reversed result: `"cabac"`, which has length 5.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

string shortestCommonSupersequence(const string& s1, const string& s2) {
    int n = (int)s1.size(), m = (int)s2.size();

    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
    for (int i = 1; i <= n; ++i) {
        for (int j = 1; j <= m; ++j) {
            if (s1[i - 1] == s2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
            } else {
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }

    int i = n, j = m;
    string out;
    while (i > 0 && j > 0) {
        if (s1[i - 1] == s2[j - 1]) {
            out.push_back(s1[i - 1]);
            --i; --j;
        } else if (dp[i - 1][j] >= dp[i][j - 1]) {
            out.push_back(s1[i - 1]);
            --i;
        } else {
            out.push_back(s2[j - 1]);
            --j;
        }
    }

    while (i > 0) { out.push_back(s1[i - 1]); --i; }
    while (j > 0) { out.push_back(s2[j - 1]); --j; }

    reverse(out.begin(), out.end());
    return out;
}

int main() {
    cout << shortestCommonSupersequence("abac", "cab") << "\n";
    cout << shortestCommonSupersequence("abc", "abc") << "\n";
    cout << shortestCommonSupersequence("geek", "eke") << "\n";
    return 0;
}
```

---

## 38. Cherry Pickup

**Difficulty:**  
**File:** [38-cherry-pickup.md](38-cherry-pickup.md)

### Problem
You get an `n x n` grid. Each cell is:
- `0` empty,
- `1` has one cherry,
- `-1` is a thorn (cannot enter).

### Sample (Input/Output)
```text
Input: grid = [[0,1,-1],[1,0,-1],[1,1,1]]
Output: 5
Explanation: One best route collects all 5 cherries.
```

### Procedure (what to do)
Key trick: a forward trip plus a backward trip is the same as **two people** walking
from `(0,0)` to `(n-1,n-1)` at the same time. A cherry is counted once, even if both
people stand on it.
Both people take the same number of steps, so `r1 + c1 = r2 + c2`. That means we do
not need all four coordinates.
State: `dp(r1, c1, r2)` where `c2 = r1 + c1 - r2`.
It returns the best cherries from these two positions to the end.
| State part | Meaning |
|------------|---------|
| `r1, c1` | position of person 1 |
| `r2` | row of person 2 (column computed) |
| value | best future cherries |

### Pseudo-code
```text
dp(r1,c1,r2):
    c2 = r1 + c1 - r2
    if out of grid or thorn: return -inf
    if both at end: return grid[end]
    gain = grid[r1][c1]
    if positions differ: gain += grid[r2][c2]
    return gain + max(4 next moves)
```

### Step-by-step data changes (example)
Dry run on sample 1: two walkers start together, split to cover different cherries,
and meet at the end. Because shared cells are counted once, the result is 5.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int cherryPickup(const vector<vector<int>>& grid) {
    int n = (int)grid.size();
    const int NEG = -1000000000;
    vector<vector<vector<int>>> memo(n, vector<vector<int>>(n, vector<int>(n, INT_MIN)));

    function<int(int,int,int)> dp = [&](int r1, int c1, int r2) -> int {
        int c2 = r1 + c1 - r2;
        if (r1 >= n || c1 >= n || r2 >= n || c2 < 0 || c2 >= n) return NEG;
        if (grid[r1][c1] == -1 || grid[r2][c2] == -1) return NEG;
        if (r1 == n - 1 && c1 == n - 1) return grid[r1][c1];
        if (memo[r1][c1][r2] != INT_MIN) return memo[r1][c1][r2];

        int gain = grid[r1][c1];
        if (!(r1 == r2 && c1 == c2)) gain += grid[r2][c2];

        int best = max({
            dp(r1 + 1, c1, r2 + 1),
            dp(r1 + 1, c1, r2),
            dp(r1, c1 + 1, r2 + 1),
            dp(r1, c1 + 1, r2)
        });

        return memo[r1][c1][r2] = gain + best;
    };

    return max(0, dp(0, 0, 0));
}

int main() {
    cout << cherryPickup({{0,1,-1},{1,0,-1},{1,1,1}}) << "\n";
    cout << cherryPickup({{1,1,-1},{1,-1,1},{-1,1,1}}) << "\n";
    cout << cherryPickup({{1}}) << "\n";
    return 0;
}
```

---

## 39. Dungeon Game

**Difficulty:**  
**File:** [39-dungeon-game.md](39-dungeon-game.md)

### Problem
A knight is in a dungeon given as an `m x n` grid. Each cell has a number:
- negative: demons, this much health is lost,
- positive: magic, this much health is gained,
- zero: nothing.

### Sample (Input/Output)
```text
Input: dungeon = [[-2,-3,3],[-5,-10,1],[10,30,-5]]
Output: 7
Explanation: With 7 health the knight survives the whole route.
```

### Procedure (what to do)
Pattern: **reverse DP**. Instead of asking "how much health now", ask

### Pseudo-code
```text
dp[m][n-1] = dp[m-1][n] = 1
for i from m-1 down to 0:
  for j from n-1 down to 0:
    dp[i][j] = max(1, min(dp[i+1][j], dp[i][j+1]) - dungeon[i][j])
return dp[0][0]
```

### Step-by-step data changes (example)
Dry run on sample 1, bottom-right `-5`:
- End needs `max(1, 1 - (-5)) = 6`.
- Cell to its left `1` needs `max(1, 6 - 1) = 5`.
- Continue backward; the start cell needs `7`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

int calculateMinimumHP(const vector<vector<int>>& dungeon) {
    int m = (int)dungeon.size(), n = (int)dungeon[0].size();
    const int INF = 1e9;

    vector<vector<int>> dp(m + 1, vector<int>(n + 1, INF));
    dp[m][n - 1] = 1;
    dp[m - 1][n] = 1;

    for (int i = m - 1; i >= 0; --i) {
        for (int j = n - 1; j >= 0; --j) {
            int need = min(dp[i + 1][j], dp[i][j + 1]) - dungeon[i][j];
            dp[i][j] = max(1, need);
        }
    }

    return dp[0][0];
}

int main() {
    cout << calculateMinimumHP({{-2,-3,3},{-5,-10,1},{10,30,-5}}) << "\n";
    cout << calculateMinimumHP({{0}}) << "\n";
    cout << calculateMinimumHP({{100}}) << "\n";
    return 0;
}
```

---

## 40. Longest Valid Parentheses

**Difficulty:**  
**File:** [40-longest-valid-parentheses.md](40-longest-valid-parentheses.md)

### Problem
You get a string of only `(` and `)`. A substring is valid if every `)` has a matching
`(` before it and the brackets are balanced. Find the length of the longest valid
parentheses substring. It must be a continuous part of the string.

### Sample (Input/Output)
```text
Input: s = "(()"
Output: 2
Explanation: The longest valid substring is "()".
```

### Procedure (what to do)
Pattern: **stack with a base index**. The stack stores indices of unmatched `(` and
1. Push `-1` onto the stack. This is the base before the string starts.
2. Scan each character with index `i`:
   - If `(`, push `i`.
   - If `)`, pop the stack.
     - If the stack becomes empty, this `)` cannot be matched. Push `i` as the new base.
     - Else the valid run is from `stack.top() + 1` to `i`, length `i - stack.top()`.
3. Keep the maximum length seen.

### Pseudo-code
```text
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

### Step-by-step data changes (example)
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


### C++ Code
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

---

## 41. Word Break II

**Difficulty:**  
**File:** [41-word-break-ii.md](41-word-break-ii.md)

### Problem
You get a string `s` and a dictionary `wordDict`. Add spaces to `s` so that every
piece is a word in the dictionary. Return all possible sentences. The same dictionary
word can be used many times.

### Sample (Input/Output)
```text
Input: s = "catsanddog", wordDict = ["cat","cats","and","sand","dog"]
Output: ["cat sand dog", "cats and dog"]
Explanation: Two ways to split the string into dictionary words.
```

### Procedure (what to do)
Pattern: **DFS with memoization**. Let `dfs(i)` return all sentences that can be made
1. If `i == len(s)`, return `[""]` (one empty sentence).
2. If `i` is already in the memo, return the stored list.
3. Try every end `j` from `i+1` to `len(s)`. Let `part = s[i:j]`.
   - If `part` is in the dictionary, get all sentences for `dfs(j)`.
   - For each `rest`, add `part` and `" " + rest` (if rest is non-empty).
4. Store the list in the memo and return it.

### Pseudo-code
```text
dfs(i):
    if i == n: return [""]
    if i in memo: return memo[i]
    res = []
    for j in i+1..n:
        if s[i:j] in words:
            for rest in dfs(j):
                res.append(s[i:j] + (" " + rest if rest else ""))
    memo[i] = res
    return res
```

### Step-by-step data changes (example)
Dry run on sample 1:
- `dfs(0)` tries `"cat"` (valid) and `"cats"` (valid).
- From after `"cat"`, `"sand"` then `"dog"` gives `"cat sand dog"`.
- From after `"cats"`, `"and"` then `"dog"` gives `"cats and dog"`.


### C++ Code
```cpp
#include <iostream>
#include <string>
#include <unordered_map>
#include <unordered_set>
#include <vector>
#include <algorithm>

using namespace std;

class Solution {
    unordered_set<string> words;
    unordered_map<int, vector<string>> memo;
    string s;
    int n;

    vector<string> dfs(int i) {
        if (i == n) return {""};
        auto it = memo.find(i);
        if (it != memo.end()) return it->second;

        vector<string> res;
        for (int j = i + 1; j <= n; ++j) {
            string part = s.substr(i, j - i);
            if (words.count(part)) {
                vector<string> rests = dfs(j);
                for (const string& rest : rests) {
                    if (rest.empty()) res.push_back(part);
                    else res.push_back(part + " " + rest);
                }
            }
        }
        memo[i] = res;
        return res;
    }

public:
    vector<string> wordBreak(string sInput, const vector<string>& wordDict) {
        s = std::move(sInput);
        n = (int)s.size();
        words.clear();
        memo.clear();
        for (const string& w : wordDict) words.insert(w);
        return dfs(0);
    }
};

void printResult(vector<string> res) {
    sort(res.begin(), res.end());
    cout << "[";
    for (size_t i = 0; i < res.size(); ++i) {
        cout << "\"" << res[i] << "\"";
        if (i + 1 < res.size()) cout << ", ";
    }
    cout << "]\n";
}

int main() {
    Solution sol;
    printResult(sol.wordBreak("catsanddog", {"cat", "cats", "and", "sand", "dog"}));
    printResult(sol.wordBreak("pineapplepenapple", {"apple", "pen", "applepen", "pine", "pineapple"}));
    printResult(sol.wordBreak("catsandog", {"cats", "dog", "sand", "and", "cat"}));
    return 0;
}
```

---

## 42. Decode Ways II

**Difficulty:**  
**File:** [42-decode-ways-ii.md](42-decode-ways-ii.md)

### Problem
A message of digits is encoded with `A=1, B=2, ..., Z=26`. The string may also contain
`*`, which stands for any digit from `1` to `9`. Count how many ways the string can be
decoded. Return the answer modulo `10^9 + 7`.

### Sample (Input/Output)
```text
Input: s = "*"
Output: 9
Explanation: '*' can be any of 1..9, so 9 single-letter decodings.
```

### Procedure (what to do)
Pattern: **counting DP / state machine over positions**. Let `dp[i]` be the number of
- `s[i-1] == '*'`: 9 choices (1..9) -> add `9 * dp[i-1]`.
- `s[i-1]` is `1..9`: 1 choice -> add `dp[i-1]`.
- `s[i-1] == '0'`: 0 choices -> add nothing.

### Pseudo-code
```text
dp[0] = 1
dp[1] = single(s[0])
for i in 2..n:
    dp[i] = single(s[i-1]) * dp[i-1] + pair(s[i-2], s[i-1]) * dp[i-2]
return dp[n] % MOD
```

### Step-by-step data changes (example)
Dry run on sample 3, `s = "2*"`:
- `dp[1]`: single digit `2` -> 1.
- `dp[2]`: single `*` -> `9 * dp[1] = 9`; pair `"2*"` -> `6 * dp[0] = 6`. Total 15.


### C++ Code
```cpp
#include <iostream>
#include <string>
#include <vector>

using namespace std;

static const long long MOD = 1000000007LL;

long long singleCount(char ch) {
    if (ch == '*') return 9;
    if (ch == '0') return 0;
    return 1;
}

long long pairCount(char a, char b) {
    if (a == '*' && b == '*') return 15;
    if (a == '*') return (b <= '6') ? 2 : 1;
    if (b == '*') {
        if (a == '1') return 9;
        if (a == '2') return 6;
        return 0;
    }
    int value = (a - '0') * 10 + (b - '0');
    return (value >= 10 && value <= 26) ? 1 : 0;
}

long long numDecodings(const string& s) {
    int n = (int)s.size();
    if (n == 0) return 0;

    vector<long long> dp(n + 1, 0);
    dp[0] = 1;
    dp[1] = singleCount(s[0]) % MOD;

    for (int i = 2; i <= n; ++i) {
        long long one = (singleCount(s[i - 1]) * dp[i - 1]) % MOD;
        long long two = (pairCount(s[i - 2], s[i - 1]) * dp[i - 2]) % MOD;
        dp[i] = (one + two) % MOD;
    }
    return dp[n] % MOD;
}

int main() {
    cout << numDecodings("*") << "\n";
    cout << numDecodings("1*") << "\n";
    cout << numDecodings("2*") << "\n";
    cout << numDecodings("0") << "\n";
    cout << numDecodings("**") << "\n";
    return 0;
}
```

---

## 43. Numbers At Most N Given Digit Set (Digit DP)

**Difficulty:**  
**File:** [43-numbers-at-most-n-given-digit-set.md](43-numbers-at-most-n-given-digit-set.md)

### Problem
You get a list of allowed digits `digits` (each from `1` to `9`, no zeros) and an integer
`n`. Count how many positive integers `<= n` can be written using only digits from the
list. You may use a digit any number of times.

### Sample (Input/Output)
```text
Input: digits = ["1","3","5","7"], n = 100
Output: 20
Explanation: 4 one-digit numbers and 16 two-digit numbers; no 3-digit number <= 100.
```

### Procedure (what to do)
Pattern: **Digit DP**. We build the number left to right, one digit at a time. Two flags
1. If not started, skip this position: `dp(pos+1, tight and n[pos]=='0', False)`.
2. For each allowed digit `d`:
   - Skip it if `tight` is True and `d > n[pos]`.
   - Add `dp(pos+1, tight and d == n[pos], True)`.

### Pseudo-code
```text
dp(pos, tight, started):
    if pos == len(N): return 1 if started else 0
    total = 0
    if not started:
        total += dp(pos+1, tight and N[pos]=='0', False)
    for d in digits:
        if tight and d > N[pos]: break
        total += dp(pos+1, tight and d == N[pos], True)
    return total
```

### Step-by-step data changes (example)
Dry run on example 3, `digits=["7"]`, `n=8`:
- At position 0, allowed digit is `7`, and `7 <= 8`. Choose it, `tight` becomes False.
- Next position, we may skip to the end; number started, count 1.
- Any longer number would exceed 8, so answer 1.


### C++ Code
```cpp
#include <iostream>
#include <string>
#include <vector>
#include <algorithm>
#include <functional>

using namespace std;

int atMostNGivenDigitSet(const vector<string>& digits, int n) {
    vector<int> ds;
    for (const string& d : digits) ds.push_back(d[0] - '0');
    sort(ds.begin(), ds.end());

    string limit = to_string(n);
    int L = (int)limit.size();
    vector<vector<vector<int>>> memo(L, vector<vector<int>>(2, vector<int>(2, -1)));

    function<int(int, int, int)> dp = [&](int pos, int tight, int started) -> int {
        if (pos == L) return started ? 1 : 0;
        int& mem = memo[pos][tight][started];
        if (mem != -1) return mem;

        int total = 0;
        int bound = limit[pos] - '0';

        if (!started) {
            total += dp(pos + 1, tight && bound == 0, 0);
        }

        for (int d : ds) {
            if (tight && d > bound) break;
            total += dp(pos + 1, tight && d == bound, 1);
        }

        return mem = total;
    };

    return dp(0, 1, 0);
}

int main() {
    cout << atMostNGivenDigitSet({"1", "3", "5", "7"}, 100) << "\n";
    cout << atMostNGivenDigitSet({"1", "4", "9"}, 1000000000) << "\n";
    cout << atMostNGivenDigitSet({"7"}, 8) << "\n";
    return 0;
}
```

---

## 44. Shortest Path Visiting All Nodes / TSP (Bitmask DP)

**Difficulty:**  
**File:** [44-shortest-path-visiting-all-nodes.md](44-shortest-path-visiting-all-nodes.md)

### Problem
You get an undirected graph as an adjacency list with `n` nodes. You may start at any
node. You may revisit nodes and edges. Find the minimum number of edges (steps) needed
to visit every node at least once.

### Sample (Input/Output)
```text
Input: graph = [[1,2,3],[0],[0],[0]]
Output: 4
Explanation: Path 1 -> 0 -> 2 -> 0 -> 3 visits all nodes in 4 steps.
```

### Procedure (what to do)
Two ideas combine here:
**Idea 1 - bitmask:** In a number, bit `i` is 1 if node `i` is visited. A mask of `n`
bits represents the set of visited nodes. There are `2^n` masks.
**Idea 2 - shortest distances:** Revisiting is allowed, so the cost to go from node `i`
to node `j` is the shortest path distance between them. Compute all-pairs distances with
BFS from every node (all edges have weight 1).
Then this becomes the **Traveling Salesman Problem (TSP)** on the distance matrix:
`dp[mask][i]` = minimum steps to visit exactly the set `mask` and end at node `i`.
Base: `dp[1 << i][i] = 0` for every start node `i`.
Transition: from `(mask, i)`, go to an unvisited node `j`:
```
dp[mask | (1 << j)][j] = min(

### Pseudo-code
```text
Two ideas combine here:
Idea 1 - bitmask: In a number, bit i is 1 if node i is visited. A mask of n
bits represents the set of visited nodes. There are 2^n masks.
Idea 2 - shortest distances: Revisiting is allowed, so the cost to go from node i
to node j is the shortest path distance between them. Compute all-pairs distances with
BFS from every node (all edges have weight 1).
Then this becomes the Traveling Salesman Problem (TSP) on the distance matrix:
dp[mask][i] = minimum steps to visit exactly the set mask and end at node i.
```

### Step-by-step data changes (example)
Dry run on example 1 (star with center 0 and leaves 1,2,3):
- Distances: leaf to leaf is 2 (through 0), center to leaf is 1.
- Order 1, 0, 2, 3 costs `1 + 1 + 2 = 4`.
- TSP DP finds this minimum.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <algorithm>

using namespace std;

int shortestPathLength(const vector<vector<int>>& graph) {
    int n = (int)graph.size();
    if (n <= 1) return 0;

    const int INF = 1e9;
    vector<vector<int>> dist(n, vector<int>(n, INF));

    for (int start = 0; start < n; ++start) {
        dist[start][start] = 0;
        queue<int> q;
        q.push(start);
        while (!q.empty()) {
            int u = q.front();
            q.pop();
            for (int v : graph[u]) {
                if (dist[start][v] == INF) {
                    dist[start][v] = dist[start][u] + 1;
                    q.push(v);
                }
            }
        }
    }

    int full = 1 << n;
    vector<vector<int>> dp(full, vector<int>(n, INF));
    for (int i = 0; i < n; ++i) dp[1 << i][i] = 0;

    for (int mask = 0; mask < full; ++mask) {
        for (int i = 0; i < n; ++i) {
            if (dp[mask][i] == INF) continue;
            for (int j = 0; j < n; ++j) {
                if (mask & (1 << j)) continue;
                int newMask = mask | (1 << j);
                int newCost = dp[mask][i] + dist[i][j];
                if (newCost < dp[newMask][j]) dp[newMask][j] = newCost;
            }
        }
    }

    int ans = INF;
    for (int i = 0; i < n; ++i) ans = min(ans, dp[full - 1][i]);
    return ans;
}

int main() {
    cout << shortestPathLength({{1, 2, 3}, {0}, {0}, {0}}) << "\n";
    cout << shortestPathLength({{1}, {0, 2, 4}, {1, 3, 4}, {2}, {1, 2}}) << "\n";
    cout << shortestPathLength({{0}}) << "\n";
    return 0;
}
```

---

## 45. Minimum Cost to Cut a Stick

**Difficulty:**  
**File:** [45-minimum-cost-to-cut-a-stick.md](45-minimum-cost-to-cut-a-stick.md)

### Problem
You have a wooden stick of length `n` and a list `cuts` of positions where you must cut.
Each cut costs the length of the current piece you are cutting. You may do the cuts in
any order. Find the minimum total cost to make all cuts.

### Sample (Input/Output)
```text
Input: n = 7, cuts = [1,3,4,5]
Output: 16
Explanation: Cut at 3 (cost 7), then 1 (cost 3) and 5 (cost 4), then 4 (cost 2) = 16.
```

### Procedure (what to do)
Pattern: **Interval DP**. First add the two stick ends `0` and `n` to the cut list and

### Pseudo-code
```text
sort it. Now the stick is divided into boundaries.
Let dp[i][j] = minimum cost to make all cuts strictly between boundary i and
boundary j. The cost to cut this segment at any inner point is points[j] - points[i]
(the current segment length).
Recurrence: choose the last cut k between i and j:
```
dp[i][j] = (points[j] - points[i]) + min over k in (i, j) of (dp[i][k] + dp[k][j])
```
```

### Step-by-step data changes (example)
Dry run on sample 1, `n=7`, `cuts=[1,3,4,5]`, points `[0,1,3,4,5,7]`:
- Best last cut for `[0,7]` is at 3: pay 7, then solve `[0,3]` and `[3,7]`.
- `[0,3]` cost 3 (cut at 1), `[3,7]` cost 6 (cut at 5 then 4, or 4 then 5).
- Total `7 + 3 + 6 = 16`.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <climits>

using namespace std;

int minCost(int n, vector<int> cuts) {
    if (cuts.empty()) return 0;

    vector<int> points;
    points.push_back(0);
    for (int c : cuts) points.push_back(c);
    points.push_back(n);
    sort(points.begin(), points.end());

    int m = (int)points.size();
    vector<vector<int>> dp(m, vector<int>(m, 0));

    for (int len = 2; len < m; ++len) {
        for (int i = 0; i + len < m; ++i) {
            int j = i + len;
            int best = INT_MAX;
            for (int k = i + 1; k < j; ++k) {
                best = min(best, dp[i][k] + dp[k][j]);
            }
            dp[i][j] = best + (points[j] - points[i]);
        }
    }

    return dp[0][m - 1];
}

int main() {
    cout << minCost(7, {1, 3, 4, 5}) << "\n";
    cout << minCost(9, {5, 6, 1, 4, 2}) << "\n";
    cout << minCost(7, {}) << "\n";
    return 0;
}
```

---

## 46. Word Ladder II

**Difficulty:**  
**File:** [46-word-ladder-ii.md](46-word-ladder-ii.md)

### Problem
You get two words, `beginWord` and `endWord`, and a list `wordList`. In one move you may
change exactly one letter of the current word, and the new word must be inside `wordList`.
Find **all shortest sequences** that turn `beginWord` into `endWord`.

### Sample (Input/Output)
```text
Input: beginWord = "hit", endWord = "cog",
       wordList = ["hot","dot","dog","lot","log","cog"]
Output: [["hit","hot","dot","dog","cog"],
         ["hit","hot","lot","log","cog"]]
Explanation: Both chains change one letter per step and have the same minimum length 5.
```

### Procedure (what to do)
Pattern: **BFS to find shortest distance, then DFS only along edges that shorten distance.**

### Pseudo-code
```text
BFS: queue=[begin], dist[begin]=0
for each popped word: for each pattern: for each neighbor not visited: dist=nb=d+1
DFS(word, path): if word==end: add copy; else for nb with dist[nb]==dist[word]+1: DFS(nb)
```

### Step-by-step data changes (example)
Dry run on sample 1:
- Layer 0: `hit` (dist 0).
- Layer 1: `hot` (dist 1).
- Layer 2: `dot`, `lot` (dist 2).
- Layer 3: `dog`, `log` (dist 3).
- Layer 4: `cog` (dist 4).
- DFS from `hit` follows only `dist+1` edges: `hit -> hot -> dot -> dog -> cog` and
  `hit -> hot -> lot -> log -> cog`. That is exactly the answer.

Steps:
1. Put `beginWord` into the dictionary too, in case it is not in `wordList`.
2. Build `pattern -> words` map for all dictionary words.
3. BFS from `beginWord` filling `dist`. When we meet `endWord`, stop expanding deeper.
4. DFS from `endWord` backwards using `dist[prev] = dist[cur] - 1` to build paths, or DFS
   forward; both work. Below we DFS forward from `beginWord`.


### C++ Code
```cpp
#include <iostream>
#include <string>
#include <vector>
#include <unordered_map>
#include <unordered_set>
#include <queue>
#include <algorithm>

using namespace std;

class Solution {
    unordered_map<string, vector<string>> buckets;
    unordered_map<string, int> dist;
    vector<vector<string>> res;
    vector<string> path;
    string endWord;

    void dfs(const string& w) {
        if (w == endWord) {
            res.push_back(path);
            return;
        }
        int d = dist[w];
        for (int i = 0; i < (int)w.size(); ++i) {
            string pat = w;
            pat[i] = '*';
            auto it = buckets.find(pat);
            if (it == buckets.end()) continue;
            for (const string& nb : it->second) {
                auto dit = dist.find(nb);
                if (dit != dist.end() && dit->second == d + 1) {
                    path.push_back(nb);
                    dfs(nb);
                    path.pop_back();
                }
            }
        }
    }

public:
    vector<vector<string>> findLadders(string begin, string end, vector<string> wordList) {
        res.clear();
        path.clear();
        buckets.clear();
        dist.clear();
        endWord = end;

        unordered_set<string> words(wordList.begin(), wordList.end());
        if (!words.count(end)) return {};
        words.insert(begin);

        for (const string& w : words) {
            for (int i = 0; i < (int)w.size(); ++i) {
                string pat = w;
                pat[i] = '*';
                buckets[pat].push_back(w);
            }
        }

        queue<string> q;
        dist[begin] = 0;
        q.push(begin);
        while (!q.empty()) {
            string w = q.front();
            q.pop();
            int d = dist[w];
            for (int i = 0; i < (int)w.size(); ++i) {
                string pat = w;
                pat[i] = '*';
                for (const string& nb : buckets[pat]) {
                    if (!dist.count(nb)) {
                        dist[nb] = d + 1;
                        q.push(nb);
                    }
                }
            }
        }

        if (!dist.count(end)) return {};

        path.push_back(begin);
        dfs(begin);
        return res;
    }
};

void printPaths(vector<vector<string>> paths) {
    sort(paths.begin(), paths.end());
    cout << "[";
    for (size_t i = 0; i < paths.size(); ++i) {
        cout << "[";
        for (size_t j = 0; j < paths[i].size(); ++j) {
            cout << "\"" << paths[i][j] << "\"";
            if (j + 1 < paths[i].size()) cout << ",";
        }
        cout << "]";
        if (i + 1 < paths.size()) cout << ", ";
    }
    cout << "]\n";
}

int main() {
    Solution sol;
    printPaths(sol.findLadders("hit", "cog", {"hot", "dot", "dog", "lot", "log", "cog"}));
    printPaths(sol.findLadders("hit", "cog", {"hot", "dot", "dog", "lot", "log"}));
    return 0;
}
```

---

## 47. Alien Dictionary

**Difficulty:**  
**File:** [47-alien-dictionary.md](47-alien-dictionary.md)

### Problem
You are given a list of words `words` that is sorted according to an unknown alphabet.
Find the order of letters in that alien alphabet.

### Sample (Input/Output)
```text
Input: words = ["wrt","wrf","er","ett","rftt"]
Output: "wertf"
Explanation: w before r, t before f, r before e, e before t => w e r t f.
```

### Procedure (what to do)
Pattern: **build a directed graph of "letter a comes before letter b", then topologically

### Pseudo-code
```text
for words[i], words[i+1]:
   find first j with different char
   if none: if len(left) > len(right): return ""
   else: add edge left[j] -> right[j]
Kahn -> order; if len(order) < letters: return ""
```

### Step-by-step data changes (example)
Dry run on sample 1:
- `wrt` vs `wrf`: first diff index 2 => `t -> f`.
- `wrf` vs `er`: first diff index 0 => `w -> e`.
- `er` vs `ett`: first diff index 1 => `r -> t`.
- `ett` vs `rftt`: first diff index 0 => `e -> r`.
- Edges: w->e, e->r, r->t, t->f. Topo order: w, e, r, t, f => "wertf".

Invalid cases:
1. A word is a prefix of an earlier word, e.g. `["abcd","abc"]`
   means a longer word comes before its prefix, impossible -> return "".
2. The rule graph has a cycle -> return "".

Steps:
1. Create an edge set and in-degree map for all letters seen.
2. For each adjacent pair, find first differing char; if none and left is longer -> invalid.
3. Add edge `left[j] -> right[j]`.
4. Kahn's BFS: push letters with in-degree 0, pop, append, reduce neighbors.
5. If the output length is less than the number of distinct letters, there was a cycle.


### C++ Code
```cpp
#include <iostream>
#include <string>
#include <vector>
#include <unordered_map>
#include <unordered_set>
#include <queue>
#include <algorithm>

using namespace std;

string alienOrder(const vector<string>& words) {
    unordered_map<char, unordered_set<char>> graph;
    unordered_map<char, int> indeg;
    for (const string& w : words) {
        for (char c : w) {
            if (!graph.count(c)) graph[c] = {};
            if (!indeg.count(c)) indeg[c] = 0;
        }
    }

    for (size_t i = 0; i + 1 < words.size(); ++i) {
        const string& a = words[i];
        const string& b = words[i + 1];
        size_t j = 0;
        size_t limit = min(a.size(), b.size());
        while (j < limit && a[j] == b[j]) ++j;
        if (j == limit) {
            if (a.size() > b.size()) return ""; // prefix conflict
        } else {
            char u = a[j], v = b[j];
            if (!graph[u].count(v)) {
                graph[u].insert(v);
                indeg[v]++;
            }
        }
    }

    queue<char> q;
    // deterministic order by iterating letters a-z for stable output
    for (char c = 'a'; c <= 'z'; ++c) {
        if (indeg.count(c) && indeg[c] == 0) q.push(c);
    }

    string order;
    while (!q.empty()) {
        char u = q.front();
        q.pop();
        order.push_back(u);
        // iterate neighbors in sorted order for determinism
        vector<char> nbrs(graph[u].begin(), graph[u].end());
        sort(nbrs.begin(), nbrs.end());
        for (char v : nbrs) {
            indeg[v]--;
            if (indeg[v] == 0) q.push(v);
        }
    }

    if (order.size() != indeg.size()) return ""; // cycle
    return order;
}

int main() {
    cout << alienOrder({"wrt", "wrf", "er", "ett", "rftt"}) << "\n";
    string r2 = alienOrder({"z", "x", "z"});
    cout << "\"" << r2 << "\"\n";
    return 0;
}
```

---

## 48. Cheapest Flights Within K Stops

**Difficulty:**  
**File:** [48-cheapest-flights-within-k-stops.md](48-cheapest-flights-within-k-stops.md)

### Problem
There are `n` cities numbered `0` to `n-1`. You get a list of flights `[from, to, price]`.
Find the cheapest price to go from `src` to `dst` using **at most K stops**. A stop is an
intermediate city, so at most `K+1` flights.

### Sample (Input/Output)
```text
Input: n=4, flights=[[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]],
       src=0, dst=3, k=1
Output: 700
Explanation: 0->1->3 costs 100+600=700 with 1 stop. The cheaper 0->1->2->3 needs 2 stops.
```

### Procedure (what to do)
Pattern: **Bellman-Ford with a stop limit.** Each relaxation round allows one more flight.

### Pseudo-code
```text
dist[src]=0
repeat K+1 times:
    nd = dist.copy()
    for (u,v,w) in flights:
        if dist[u] != inf: nd[v] = min(nd[v], dist[u]+w)
    dist = nd
return dist[dst] or -1
```

### Step-by-step data changes (example)
Dry run on sample 1 (`K=1`, so 2 rounds):
- Start: `dist = [0, inf, inf, inf]`.
- Round 1 (copy old): relax all edges from `0`: `dist[1]=100`, `dist[2]`? no edge from 0 to 2, stays inf.
- Round 2: relax from `1` and `2`: `dist[2]=200`, `dist[3]=700` (via 1, since 600+100).
- Result `dist[3]=700`. The path 0->1->2->3 would need a third round, so it is not allowed.

Steps:
1. Set `dist[src]=0`, others infinity.
2. Repeat `K+1` times:
   - copy `dist` into `new_dist`.
   - for each `[u,v,w]`, if `dist[u]` is finite, `new_dist[v] = min(new_dist[v], dist[u]+w)`.
   - set `dist = new_dist`.
3. Return `dist[dst]` if finite else `-1`.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <climits>

using namespace std;

int findCheapestPrice(int n, const vector<vector<int>>& flights, int src, int dst, int k) {
    const int INF = 1e9;
    vector<int> dist(n, INF);
    dist[src] = 0;

    for (int round = 0; round <= k; ++round) { // K stops => K+1 flights
        vector<int> nxt = dist; // use previous round only
        for (const auto& f : flights) {
            int u = f[0], v = f[1], w = f[2];
            if (dist[u] != INF && dist[u] + w < nxt[v]) {
                nxt[v] = dist[u] + w;
            }
        }
        dist.swap(nxt);
    }

    return dist[dst] == INF ? -1 : dist[dst];
}

int main() {
    cout << findCheapestPrice(4, {{0,1,100},{1,2,100},{2,0,100},{1,3,600},{2,3,200}}, 0, 3, 1) << "\n";
    cout << findCheapestPrice(3, {{0,1,100},{1,2,100},{0,2,500}}, 0, 2, 1) << "\n";
    cout << findCheapestPrice(3, {{0,1,100},{1,2,100},{0,2,500}}, 0, 2, 0) << "\n";
    return 0;
}
```

---

## 49. Network Delay Time (Dijkstra)

**Difficulty:**  
**File:** [49-network-delay-time.md](49-network-delay-time.md)

### Problem
You have `n` nodes numbered `1..n` and directed edges `(u, v, w)`: a signal takes `w` time to
travel from `u` to `v`. A signal starts at node `k`. Find the time when **all** nodes have
received it. If some node can never receive it, return `-1`.

### Sample (Input/Output)
```text
Input: times = [[2,1,1],[2,3,1],[3,4,1]], n = 4, k = 2
Output: 2
Explanation: Node 1 and 3 take 1, node 4 takes 2. The largest is 2.
```

### Procedure (what to do)
Pattern: **Dijkstra's algorithm with a min-heap.** Weights are non-negative, so the closest

### Pseudo-code
```text
dist[k]=0; heap=[(0,k)]
while heap:
    d,u = heappop
    if d > dist[u]: continue
    for v,w in graph[u]:
        if d+w < dist[v]: dist[v]=d+w; heappush(v)
return -1 if inf in dist[1:] else max(dist[1:])
```

### Step-by-step data changes (example)
Dry run on sample 1 (`k=2`):
- `dist[2]=0`. Heap: `(0,2)`.
- Pop 2: relax 1 (0+1=1), 3 (0+1=1). Heap: `(1,1),(1,3)`.
- Pop 1: no outgoing useful edges.
- Pop 3: relax 4 (1+1=2). Heap: `(2,4)`.
- Pop 4: done. `dist = [-,1,0,1,2]`. Max is 2.

Steps:
1. Build adjacency list `graph[u] = [(v, w), ...]`.
2. `dist` array with infinity; `dist[k]=0`; heap `[(0, k)]`.
3. Pop smallest `(d, u)`; if `d > dist[u]` skip (stale entry).
4. For each neighbor `(v, w)`: if `d + w < dist[v]`, update and push.
5. After the loop, if any node still has infinity return -1; else return `max(dist[1:])`.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <utility>
#include <algorithm>

using namespace std;

int networkDelayTime(const vector<vector<int>>& times, int n, int k) {
    vector<vector<pair<int, int>>> graph(n + 1);
    for (const auto& t : times) {
        graph[t[0]].push_back({t[1], t[2]});
    }

    const int INF = 1e9;
    vector<int> dist(n + 1, INF);
    dist[k] = 0;

    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> heap;
    heap.push({0, k});

    while (!heap.empty()) {
        auto [d, u] = heap.top();
        heap.pop();
        if (d > dist[u]) continue; // stale entry
        for (auto [v, w] : graph[u]) {
            int nd = d + w;
            if (nd < dist[v]) {
                dist[v] = nd;
                heap.push({nd, v});
            }
        }
    }

    int ans = 0;
    for (int i = 1; i <= n; ++i) {
        if (dist[i] == INF) return -1;
        ans = max(ans, dist[i]);
    }
    return ans;
}

int main() {
    cout << networkDelayTime({{2,1,1},{2,3,1},{3,4,1}}, 4, 2) << "\n";
    cout << networkDelayTime({{1,2,1}}, 2, 1) << "\n";
    cout << networkDelayTime({{1,2,1}}, 2, 2) << "\n";
    return 0;
}
```

---

## 50. Number of Islands II (DSU)

**Difficulty:**  
**File:** [50-number-of-islands-ii.md](50-number-of-islands-ii.md)

### Problem
You have an `m x n` grid that starts as all water. You are given positions `(r, c)` that turn
into land one by one. After each new land cell, report how many separate islands exist.

### Sample (Input/Output)
```text
Input: m=3, n=3, positions=[[0,0],[0,1],[1,2],[2,1]]
Output: [1,1,2,3]
Explanation: Each step: (0,0)=1; (0,1) joins it=1; (1,2) new=2; (2,1) new=3.
```

### Procedure (what to do)
Pattern: **Union-Find (Disjoint Set Union).** Each land cell is a set; merging neighbors
- create a new island (+1), then
- merge with up to 4 land neighbors (-1 for each successful union).

### Pseudo-code
```text
for (r,c) in positions:
    if land[r][c]: ans.append(count); continue
    land[r][c] = True; count += 1
    for neighbor land: if union(id, nid): count -= 1
    ans.append(count)
```

### Step-by-step data changes (example)
Dry run on sample 1 (3x3):
- Add (0,0): count 1. Output 1.
- Add (0,1): new +1=2; neighbor (0,0) is land, union succeeds => 1. Output 1.
- Add (1,2): +1=2; no land neighbors => 2. Output 2.
- Add (2,1): +1=3; neighbors (1,1) water, (2,2) water, (2,0) water => 3. Output 3.

Steps:
1. Map each cell to an index `r*n + c`; keep a parent array sized `m*n` (or a dict).
2. Keep a `land` boolean set/array to know which cells are land.
3. For each position:
   - if already land, just append current count.
   - else mark land, `count += 1`.
   - for each of 4 neighbors: if in grid and land, union. Each successful union does
     `count -= 1`.
   - append count.
4. Union returns True only if the two roots were different.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <numeric>

using namespace std;

struct DSU {
    vector<int> parent, rnk;
    DSU(int n) : parent(n), rnk(n, 0) {
        iota(parent.begin(), parent.end(), 0);
    }
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]]; // path compression
            x = parent[x];
        }
        return x;
    }
    bool unite(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;
        if (rnk[ra] < rnk[rb]) swap(ra, rb);
        parent[rb] = ra;
        if (rnk[ra] == rnk[rb]) rnk[ra]++;
        return true;
    }
};

vector<int> numIslands2(int m, int n, const vector<vector<int>>& positions) {
    DSU dsu(m * n);
    vector<char> land(m * n, 0);
    vector<int> ans;
    ans.reserve(positions.size());
    int count = 0;
    int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};

    for (const auto& p : positions) {
        int r = p[0], c = p[1];
        int idx = r * n + c;
        if (land[idx]) {
            ans.push_back(count);
            continue;
        }
        land[idx] = 1;
        count++;
        for (auto& d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n && land[nr * n + nc]) {
                if (dsu.unite(idx, nr * n + nc)) count--;
            }
        }
        ans.push_back(count);
    }
    return ans;
}

void printVec(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        cout << v[i];
        if (i + 1 < v.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    printVec(numIslands2(3, 3, {{0,0},{0,1},{1,2},{2,1}}));
    printVec(numIslands2(3, 3, {{0,0},{0,1},{1,1},{2,2}}));
    printVec(numIslands2(2, 2, {{0,0},{0,0}}));
    return 0;
}
```

---

## 51. Making A Large Island

**Difficulty:**  
**File:** [51-making-a-large-island.md](51-making-a-large-island.md)

### Problem
You have an `n x n` grid of `0`s (water) and `1`s (land). You may change **at most one** `0`
into a `1`. Return the size of the largest island you can get.

### Sample (Input/Output)
```text
Input: grid = [[1,0],[0,1]]
Output: 3
Explanation: Flip either 0; it connects the two 1s into one island of size 3.
```

### Procedure (what to do)
Pattern: **Union-Find to precompute island sizes, then a single scan over zeros.**

### Pseudo-code
```text
union all adjacent 1s
size = count per root
best = max size (0 if none)
for each 0:
    roots = set(find(neighbor) for land neighbors)
    best = max(best, 1 + sum(size[r] for r in roots))
return best
```

### Step-by-step data changes (example)
Dry run on sample 1 (`[[1,0],[0,1]]`):
- Islands: cell (0,0) size 1, cell (1,1) size 1.
- Flip (0,1): neighbors (0,0) and (1,1), two distinct roots -> 1 + 1 + 1 = 3.
- Flip (1,0): same result 3. Answer 3.

Steps:
1. Build DSU over all cells; union each `1` with `1` neighbors.
2. Compute `size[root]` = number of cells in that island.
3. Track `best` = largest existing island size (covers grids with no zeros).
4. For each `0`:
   - collect roots of `1` neighbors into a set (dedupe!).
   - candidate = 1 + sum of `size[root]` for those roots.
   - update `best`.
5. Return `best`.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <unordered_map>
#include <unordered_set>
#include <numeric>
#include <algorithm>

using namespace std;

struct DSU {
    vector<int> parent, rnk;
    DSU(int n) : parent(n), rnk(n, 0) { iota(parent.begin(), parent.end(), 0); }
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }
    void unite(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return;
        if (rnk[ra] < rnk[rb]) swap(ra, rb);
        parent[rb] = ra;
        if (rnk[ra] == rnk[rb]) rnk[ra]++;
    }
};

int largestIsland(vector<vector<int>> grid) {
    int n = (int)grid.size();
    if (n == 0) return 0;
    DSU dsu(n * n);
    int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};

    for (int r = 0; r < n; ++r) {
        for (int c = 0; c < n; ++c) {
            if (grid[r][c] == 1) {
                int idx = r * n + c;
                for (auto& d : dirs) {
                    int nr = r + d[0], nc = c + d[1];
                    if (nr >= 0 && nr < n && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                        dsu.unite(idx, nr * n + nc);
                    }
                }
            }
        }
    }

    unordered_map<int, int> sz;
    for (int r = 0; r < n; ++r) {
        for (int c = 0; c < n; ++c) {
            if (grid[r][c] == 1) {
                int root = dsu.find(r * n + c);
                sz[root]++;
            }
        }
    }

    int best = 0;
    for (auto& kv : sz) best = max(best, kv.second);
    if (best == 0) return 1; // all water

    for (int r = 0; r < n; ++r) {
        for (int c = 0; c < n; ++c) {
            if (grid[r][c] == 0) {
                unordered_set<int> roots;
                for (auto& d : dirs) {
                    int nr = r + d[0], nc = c + d[1];
                    if (nr >= 0 && nr < n && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                        roots.insert(dsu.find(nr * n + nc));
                    }
                }
                int candidate = 1;
                for (int root : roots) candidate += sz[root];
                best = max(best, candidate);
            }
        }
    }

    return best;
}

int main() {
    cout << largestIsland({{1,0},{0,1}}) << "\n";
    cout << largestIsland({{1,1},{1,0}}) << "\n";
    cout << largestIsland({{1,1},{1,1}}) << "\n";
    return 0;
}
```

---

## 52. Critical Connections in a Network (Bridges)

**Difficulty:**  
**File:** [52-critical-connections-in-a-network.md](52-critical-connections-in-a-network.md)

### Problem
There are `n` servers numbered `0..n-1` connected by undirected cables. A **critical
connection** (bridge) is a cable whose removal disconnects part of the network. Return all
critical connections.

### Sample (Input/Output)
```text
Input: n = 4, connections = [[0,1],[1,2],[2,0],[1,3]]
Output: [[1,3]]
Explanation: 0-1-2 form a cycle, so none of those edges is critical. Only 1-3 is a bridge.
```

### Procedure (what to do)
Pattern: **Tarjan's low-link DFS.** Track `disc[u]` (time first seen) and `low[u]` (smallest

### Pseudo-code
```text
dfs(u, parent):
    disc[u]=low[u]=timer++
    for v in adj[u]:
        if v == parent: continue
        if not disc[v]:
            dfs(v, u)
            low[u]=min(low[u], low[v])
            if low[v] > disc[u]: bridge(u,v)
        else:
            low[u]=min(low[u], disc[v])
```

### Step-by-step data changes (example)
Dry run on sample 1 (`0-1-2-0`, plus `1-3`):
- DFS from 0: disc[0]=1, then 1: disc[1]=2, then 2: disc[2]=3.
- 2 sees back edge to 0, so low[2]=1. Return to 1: low[1]=min(2,1)=1.
- 1 explores 3: disc[3]=4, 3 has no back edge, low[3]=4.
- Back at 1: `low[3]=4 > disc[1]=2` => edge 1-3 is a bridge.
- Back at 0: `low[1]=1` is not > `disc[0]=1`, so 0-1 is not a bridge.
- Answer: `[[1,3]]`.

Steps:
1. Build adjacency list. Track a global `timer`.
2. DFS(u, parent):
   - set `disc[u] = low[u] = timer`.
   - for each neighbor v (skip the parent edge):
     - if not visited: recurse; then `low[u] = min(low[u], low[v])`; if `low[v] > disc[u]`
       record `(u, v)` as a bridge.
     - else (already visited): `low[u] = min(low[u], disc[v])`.
3. Use edge ids or skip only the exact parent edge to survive parallel edges.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <functional>

using namespace std;

vector<vector<int>> criticalConnections(int n, const vector<vector<int>>& connections) {
    vector<vector<int>> graph(n);
    for (const auto& e : connections) {
        graph[e[0]].push_back(e[1]);
        graph[e[1]].push_back(e[0]);
    }

    vector<int> disc(n, 0), low(n, 0);
    int timer = 0;
    vector<vector<int>> bridges;

    function<void(int, int)> dfs = [&](int u, int parent) {
        disc[u] = low[u] = ++timer;
        for (int v : graph[u]) {
            if (v == parent) continue;
            if (disc[v] == 0) {
                dfs(v, u);
                low[u] = min(low[u], low[v]);
                if (low[v] > disc[u]) {
                    bridges.push_back({u, v});
                }
            } else {
                low[u] = min(low[u], disc[v]);
            }
        }
    };

    for (int i = 0; i < n; ++i) {
        if (disc[i] == 0) dfs(i, -1);
    }
    return bridges;
}

void printEdges(vector<vector<int>> edges) {
    for (auto& e : edges) sort(e.begin(), e.end());
    sort(edges.begin(), edges.end());
    cout << "[";
    for (size_t i = 0; i < edges.size(); ++i) {
        cout << "[" << edges[i][0] << "," << edges[i][1] << "]";
        if (i + 1 < edges.size()) cout << ", ";
    }
    cout << "]\n";
}

int main() {
    printEdges(criticalConnections(4, {{0,1},{1,2},{2,0},{1,3}}));
    printEdges(criticalConnections(2, {{0,1}}));
    printEdges(criticalConnections(5, {{0,1},{1,2},{2,0},{1,3},{3,4}}));
    return 0;
}
```

---

## 53. Articulation Points

**Difficulty:**  
**File:** [53-articulation-points.md](53-articulation-points.md)

### Problem
You have an undirected graph with `n` vertices and `e` edges. An **articulation point**
(cut vertex) is a vertex whose removal (together with its edges) splits the graph into more
connected pieces.

### Sample (Input/Output)
```text
Input: n = 5, edges = [[0,1],[1,2],[2,0],[1,3],[3,4]]
Output: [1,3]
Explanation: Removing 1 splits off 3-4; removing 3 splits off 4.
```

### Procedure (what to do)
Pattern: **Tarjan's low-link DFS for cut vertices.** Same `disc` and `low` arrays as bridges,

### Pseudo-code
```text
dfs(u,parent):
    disc[u]=low[u]=timer++
    children=0
    for v in adj[u]:
        if v==parent: continue
        if not disc[v]:
            children+=1; dfs(v,u)
            low[u]=min(low[u],low[v])
            if parent!=-1 and low[v]>=disc[u]: mark u
        else:
            low[u]=min(low[u],disc[v])
    if parent==-1 and children>1: mark u
```

### Step-by-step data changes (example)
Dry run on sample 1 (`0-1-2-0`, plus `1-3-4`):
- DFS from 0: disc[0]=1, 1: disc=2, 2: disc=3, back edge 2->0 => low[2]=1.
- Back at 1: low[1]=1, `low[2]=1 >= disc[1]=2`? No. So 2 is not articulating from 1.
- 1 explores 3: disc[3]=4, 4: disc=5, low[4]=5 => `5 >= 4`, so 3 is articulation.
- Back at 1: `low[3]=4 >= disc[1]=2`, so 1 is articulation.
- Back at 0 (root): children count = 1, so 0 is not articulation.
- Answer: `[1, 3]`.

Steps:
1. Build the adjacency list. Use `timer`.
2. DFS(u, parent):
   - set `disc[u] = low[u] = timer`, children = 0.
   - for each neighbor v:
     - if v == parent: skip.
     - if unvisited: recurse, children += 1, `low[u] = min(low[u], low[v])`.
       - if parent != -1 and `low[v] >= disc[u]`: mark u.
       - else if parent == -1 and children > 1: mark u.
     - else: `low[u] = min(low[u], disc[v])`.
3. Collect marked vertices.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <functional>

using namespace std;

vector<int> articulationPoints(int n, const vector<vector<int>>& edges) {
    vector<vector<int>> graph(n);
    for (const auto& e : edges) {
        graph[e[0]].push_back(e[1]);
        graph[e[1]].push_back(e[0]);
    }

    vector<int> disc(n, 0), low(n, 0);
    vector<char> isAP(n, 0);
    int timer = 0;

    function<void(int, int)> dfs = [&](int u, int parent) {
        disc[u] = low[u] = ++timer;
        int children = 0;
        for (int v : graph[u]) {
            if (v == parent) continue;
            if (disc[v] == 0) {
                children++;
                dfs(v, u);
                low[u] = min(low[u], low[v]);
                if (parent != -1 && low[v] >= disc[u]) isAP[u] = 1;
            } else {
                low[u] = min(low[u], disc[v]);
            }
        }
        if (parent == -1 && children > 1) isAP[u] = 1;
    };

    for (int i = 0; i < n; ++i) {
        if (disc[i] == 0) dfs(i, -1);
    }

    vector<int> result;
    for (int i = 0; i < n; ++i) if (isAP[i]) result.push_back(i);
    return result;
}

void printVec(vector<int> v) {
    sort(v.begin(), v.end());
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        cout << v[i];
        if (i + 1 < v.size()) cout << ", ";
    }
    cout << "]\n";
}

int main() {
    printVec(articulationPoints(5, {{0,1},{1,2},{2,0},{1,3},{3,4}}));
    printVec(articulationPoints(4, {{0,1},{1,2},{2,3}}));
    printVec(articulationPoints(3, {{0,1},{1,2},{2,0}}));
    return 0;
}
```

---

## 54. Strongly Connected Components (Kosaraju/Tarjan)

**Difficulty:**  
**File:** [54-strongly-connected-components.md](54-strongly-connected-components.md)

### Problem
A directed graph has `n` vertices and `e` directed edges. A **strongly connected component**
(SCC) is a maximal group where every vertex can reach every other vertex in the group, using
only directed edges.

### Sample (Input/Output)
```text
Input: n = 5, edges = [[1,0],[0,2],[2,1],[0,3],[3,4]]
Output: [[0,1,2],[3],[4]]
Explanation: 0,1,2 reach each other. 3 reaches 4 but 4 cannot return, so they are separate.
```

### Procedure (what to do)
Pattern: **Kosaraju's algorithm**, two DFS passes.

### Pseudo-code
```text
pass1: for u unvisited: dfs(u) -> append u to order on exit
pass2: for u in reversed(order): if unvisited: dfs_rev(u) -> collect component
```

### Step-by-step data changes (example)
Dry run on sample 1 (`0<->1<->2`, plus `0->3->4`):
- DFS from 0: explore 2, back to 1, then back to 0. Finish order pushes 2,1,0.
- Continue from 3: finish 4 then 3. Stack (finish order): [2,1,0,4,3] with 3 on top.
- Reverse all edges. Pop 3: on reversed graph 3 has no outgoing (original had 0->3), so
  SCC {3}. Pop 4: SCC {4}. Pop 0: reaches 1,2 which reach back => SCC {0,1,2}.
- Result: `[[0,1,2],[3],[4]]` (order may vary).

Steps:
1. Build `graph` and `rev` (each edge reversed).
2. First DFS on `graph`: when a vertex finishes, push it on a stack.
3. Second DFS on `rev`, popping from the stack: each DFS tree is one SCC.
4. Return all collected SCCs.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <functional>

using namespace std;

vector<vector<int>> stronglyConnectedComponents(int n, const vector<vector<int>>& edges) {
    vector<vector<int>> graph(n), rev(n);
    for (const auto& e : edges) {
        graph[e[0]].push_back(e[1]);
        rev[e[1]].push_back(e[0]);
    }

    vector<char> visited(n, 0);
    vector<int> order;
    order.reserve(n);

    function<void(int)> dfs1 = [&](int u) {
        visited[u] = 1;
        for (int v : graph[u]) {
            if (!visited[v]) dfs1(v);
        }
        order.push_back(u); // exit time
    };

    for (int u = 0; u < n; ++u) {
        if (!visited[u]) dfs1(u);
    }

    vector<int> compId(n, -1);
    vector<vector<int>> comps;

    function<void(int, int)> dfs2 = [&](int u, int cid) {
        compId[u] = cid;
        comps[cid].push_back(u);
        for (int v : rev[u]) {
            if (compId[v] == -1) dfs2(v, cid);
        }
    };

    for (int i = n - 1; i >= 0; --i) {
        int u = order[i];
        if (compId[u] == -1) {
            comps.push_back({});
            dfs2(u, (int)comps.size() - 1);
        }
    }

    // normalize for stable output
    for (auto& c : comps) sort(c.begin(), c.end());
    sort(comps.begin(), comps.end());
    return comps;
}

void printComps(vector<vector<int>> comps) {
    cout << "[";
    for (size_t i = 0; i < comps.size(); ++i) {
        cout << "[";
        for (size_t j = 0; j < comps[i].size(); ++j) {
            cout << comps[i][j];
            if (j + 1 < comps[i].size()) cout << ",";
        }
        cout << "]";
        if (i + 1 < comps.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    printComps(stronglyConnectedComponents(5, {{1,0},{0,2},{2,1},{0,3},{3,4}}));
    printComps(stronglyConnectedComponents(3, {{0,1},{1,2},{2,0}}));
    printComps(stronglyConnectedComponents(3, {{0,1},{1,2}}));
    return 0;
}
```

---

## 55. Course Schedule II (Topological Sort)

**Difficulty:**  
**File:** [55-course-schedule-ii.md](55-course-schedule-ii.md)

### Problem
You must take `numCourses` courses numbered `0..numCourses-1`. Some courses have
prerequisites given as `[a, b]`, meaning you must finish `b` before `a`. Return a valid order
to finish all courses. If it is impossible (a cycle), return an empty list.

### Sample (Input/Output)
```text
Input: numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]
Output: [0,1,2,3]   (or [0,2,1,3])
Explanation: 0 first; then 1 and 2; finally 3. Both satisfy all prerequisites.
```

### Procedure (what to do)
Pattern: **Kahn's algorithm.** Build a directed graph `b -> a` (prerequisite to dependent)

### Pseudo-code
```text
graph, indeg from prerequisites
queue = all nodes with indeg 0
order = []
while queue:
    u = pop
    order.append(u)
    for v in graph[u]:
        indeg[v] -= 1
        if indeg[v] == 0: push v
return order if len(order) == n else []
```

### Step-by-step data changes (example)
Dry run on sample 1:
- Edges: 0->1, 0->2, 1->3, 2->3.
- In-degree: 0:0, 1:1, 2:1, 3:2.
- Queue starts `[0]`. Pop 0, order=[0]; 1 and 2 become 0 -> push.
- Pop 1, order=[0,1]; 3 in-degree 1. Pop 2, order=[0,1,2]; 3 becomes 0 -> push.
- Pop 3, order=[0,1,2,3]. All done, valid.

Steps:
1. Build `graph[b].append(a)` for each `[a, b]`.
2. Compute `indeg[a] += 1`.
3. Push all vertices with `indeg == 0` into a queue.
4. Pop u, append to order; for each v in `graph[u]`, `indeg[v] -= 1`; if 0 push v.
5. If `len(order) == numCourses` return order, else return `[]`.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <queue>

using namespace std;

vector<int> findOrder(int numCourses, const vector<vector<int>>& prerequisites) {
    vector<vector<int>> graph(numCourses);
    vector<int> indeg(numCourses, 0);

    for (const auto& p : prerequisites) { // b must come before a
        int a = p[0], b = p[1];
        graph[b].push_back(a);
        indeg[a]++;
    }

    queue<int> q;
    for (int i = 0; i < numCourses; ++i) {
        if (indeg[i] == 0) q.push(i);
    }

    vector<int> order;
    order.reserve(numCourses);
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        order.push_back(u);
        for (int v : graph[u]) {
            indeg[v]--;
            if (indeg[v] == 0) q.push(v);
        }
    }

    if ((int)order.size() == numCourses) return order;
    return {};
}

bool validOrder(const vector<int>& order, int n, const vector<vector<int>>& prereqs) {
    if ((int)order.size() != n) return false;
    vector<int> pos(n, -1);
    for (int i = 0; i < n; ++i) pos[order[i]] = i;
    for (const auto& p : prereqs) {
        if (pos[p[1]] > pos[p[0]]) return false;
    }
    return true;
}

void printOrder(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        cout << v[i];
        if (i + 1 < v.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    auto o1 = findOrder(4, {{1,0},{2,0},{3,1},{3,2}});
    cout << (validOrder(o1, 4, {{1,0},{2,0},{3,1},{3,2}}) ? "true" : "false") << "\n";
    printOrder(findOrder(2, {{1,0}}));
    printOrder(findOrder(2, {{1,0},{0,1}}));
    return 0;
}
```

---

## 56. Min Cost to Connect All Points (MST)

**Difficulty:**  
**File:** [56-min-cost-to-connect-all-points.md](56-min-cost-to-connect-all-points.md)

### Problem
You have `n` points on a 2D plane, given as `points[i] = [xi, yi]`. The cost of connecting two
points is their **Manhattan distance** `|xi - xj| + |yi - yj|`. Connect all points so that
every point can reach every other point, using the minimum total cost.

### Sample (Input/Output)
```text
Input: points = [[0,0],[2,2],[3,10],[5,2],[7,0]]
Output: 20
Explanation: Connect with costs 4+4+3+7+2 = 20 using the cheapest spanning edges.
```

### Procedure (what to do)
Pattern: **Prim's algorithm on a complete graph.** Because every pair is an edge, an O(n^2)

### Pseudo-code
```text
best[0]=0
repeat n times:
    u = unused with min best
    used[u]=True; total += best[u]
    for v unused: best[v]=min(best[v], dist(u,v))
return total
```

### Step-by-step data changes (example)
Dry run on sample 1 (`[[0,0],[2,2],[3,10],[5,2],[7,0]]`):
- Start at p0=(0,0). `best` to others: p1=4, p2=13, p3=7, p4=7.
- Pick p1 (cost 4). Total = 4. From (2,2): p2 = 1+8 = 9, p3 = 3, p4 = 7.
- Pick p3 (cost 3). Total = 7. From (5,2): p2 = 2+8 = 10 (stays 9), p4 = 2+2 = 4.
- Pick p4 (cost 4). Total = 11. From (7,0): p2 = 4+10 = 14 (stays 9).
- Pick p2 (cost 9). Total = 20.
- Answer 20.

Steps:
1. `n = len(points)`; if `n <= 1` return 0.
2. `in_mst = [False]*n`; `best_dist = [inf]*n`; `best_dist[0] = 0`.
3. Repeat n times:
   - pick unused point `u` with the smallest `best_dist[u]`.
   - mark it used; add `best_dist[u]` to total.
   - for every unused `v`, update `best_dist[v] = min(best_dist[v], manhattan(u, v))`.
4. Return total.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <climits>
#include <cstdlib>

using namespace std;

int minCostConnectPoints(const vector<vector<int>>& points) {
    int n = (int)points.size();
    if (n <= 1) return 0;

    const int INF = 1e9;
    vector<char> inMst(n, 0);
    vector<int> best(n, INF);
    best[0] = 0;
    int total = 0;

    for (int step = 0; step < n; ++step) {
        int u = -1;
        for (int i = 0; i < n; ++i) {
            if (!inMst[i] && (u == -1 || best[i] < best[u])) u = i;
        }

        inMst[u] = 1;
        total += best[u];

        int ux = points[u][0], uy = points[u][1];
        for (int v = 0; v < n; ++v) {
            if (!inMst[v]) {
                int cost = abs(ux - points[v][0]) + abs(uy - points[v][1]);
                if (cost < best[v]) best[v] = cost;
            }
        }
    }

    return total;
}

int main() {
    cout << minCostConnectPoints({{0,0},{2,2},{3,10},{5,2},{7,0}}) << "\n";
    cout << minCostConnectPoints({{3,12},{-2,5},{-4,1}}) << "\n";
    cout << minCostConnectPoints({{0,0}}) << "\n";
    return 0;
}
```

---

## 57. Swim in Rising Water

**Difficulty:**  
**File:** [57-swim-in-rising-water.md](57-swim-in-rising-water.md)

### Problem
You are given an `n x n` grid. `grid[i][j]` is the elevation (height) of that cell. Water level rises over time. At time `t`, you can enter any cell whose elevation is `<= t`.

### Sample (Input/Output)
```text
Input:  grid = [[0,2],[1,3]]
Output: 3
```

### Procedure (what to do)
- Push `(grid[0][0], 0, 0)` into a min-heap.
- Keep a visited matrix.
- While heap not empty: pop smallest time cell. If destination, return time.
- For each unvisited neighbor, compute `nt = max(time, grid[nr][nc])`, mark visited, push.

### Pseudo-code
```text
Push (grid[0][0], 0, 0) into a min-heap.
Keep a visited matrix.
While heap not empty: pop smallest time cell. If destination, return time.
For each unvisited neighbor, compute nt = max(time, grid[nr][nc]), mark visited, push.
```

### Step-by-step data changes (example)
Dry run (Example 1):**
| Step | Pop (time, r,c) | Push neighbors with time=max(cur, grid[nr][nc]) | Heap (concept) |
|------|------------------|--------------------------------------------------|----------------|
| 1 | (0,0,0) | (1,0)->1, (0,1)->2 | [1,2] |
| 2 | (1,0,1) | (1,1)->3 | [2,3] |
| 3 | (2,0,1) | already visited | [3] |
| 4 | (3,1,1) | destination reached | answer 3 |

**Steps:**
- Push `(grid[0][0], 0, 0)` into a min-heap.
- Keep a visited matrix.
- While heap not empty: pop smallest time cell. If destination, return time.
- For each unvisited neighbor, compute `nt = max(time, grid[nr][nc])`, mark visited, push.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <tuple>
#include <algorithm>

using namespace std;

int swimInWater(const vector<vector<int>>& grid) {
    int n = (int)grid.size();
    vector<vector<char>> visited(n, vector<char>(n, 0));
    // min-heap: (time, r, c)
    priority_queue<tuple<int,int,int>, vector<tuple<int,int,int>>, greater<tuple<int,int,int>>> heap;
    heap.push({grid[0][0], 0, 0});
    visited[0][0] = 1;
    int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};

    while (!heap.empty()) {
        auto [time, r, c] = heap.top();
        heap.pop();
        if (r == n - 1 && c == n - 1) return time;
        for (auto& d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < n && nc >= 0 && nc < n && !visited[nr][nc]) {
                visited[nr][nc] = 1;
                int nextTime = max(time, grid[nr][nc]);
                heap.push({nextTime, nr, nc});
            }
        }
    }
    return -1;
}

int main() {
    vector<vector<int>> grid1 = {{0,2},{1,3}};
    cout << swimInWater(grid1) << "\n"; // 3

    vector<vector<int>> grid2 = {
        {0,1,2,3,4},
        {24,23,22,21,5},
        {12,13,14,15,16},
        {11,17,18,19,20},
        {10,9,8,7,6}
    };
    cout << swimInWater(grid2) << "\n"; // 16
    return 0;
}
```

---

## 58. Shortest Path in Grid with Obstacles Elimination

**Difficulty:**  
**File:** [58-shortest-path-in-grid-with-obstacles-elimination.md](58-shortest-path-in-grid-with-obstacles-elimination.md)

### Problem
You are given an `m x n` grid. `0` means empty cell, `1` means obstacle. You start at top-left `(0,0)` and want to reach bottom-right `(m-1,n-1)`. You can move up, down, left, right.

### Sample (Input/Output)
```text
Input:  grid = [[0,0,0],
                [1,1,0],
                [0,0,0],
                [0,1,1],
                [0,0,0]], k = 1
Output: 6
```

### Procedure (what to do)
- If `k >= m+n-3`, answer is `m+n-2` (can go direct Manhattan path).
- BFS queue stores `(r, c, rem, steps)`.
- `visited[r][c] = best remaining eliminations seen`.
- For neighbor: `new_rem = rem - grid[nr][nc]`; if valid and better than seen, push.

### Pseudo-code
```text
If k >= m+n-3, answer is m+n-2 (can go direct Manhattan path).
BFS queue stores (r, c, rem, steps).
visited[r][c] = best remaining eliminations seen.
For neighbor: new_rem = rem - grid[nr][nc]; if valid and better than seen, push.
```

### Step-by-step data changes (example)
Dry run (Example 1, key idea):**
| Steps | State (r,c,rem) | Note |
|-------|------------------|------|
| 0 | (0,0,1) | start |
| 1 | (0,1,1),(1,0,0) | right empty, down uses elimination |
| ... | ... | BFS expands level by level |
| 6 | (4,2,*) | destination reached, return 6 |

**Steps:**
- If `k >= m+n-3`, answer is `m+n-2` (can go direct Manhattan path).
- BFS queue stores `(r, c, rem, steps)`.
- `visited[r][c] = best remaining eliminations seen`.
- For neighbor: `new_rem = rem - grid[nr][nc]`; if valid and better than seen, push.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <tuple>
#include <algorithm>

using namespace std;

int shortestPath(vector<vector<int>> grid, int k) {
    int m = (int)grid.size();
    int n = (int)grid[0].size();
    if (k >= m + n - 3) return m + n - 2;

    // visited[r][c] = maximum remaining eliminations seen at (r,c)
    vector<vector<int>> visited(m, vector<int>(n, -1));
    queue<tuple<int,int,int,int>> q; // r,c,rem,steps
    q.push({0, 0, k, 0});
    visited[0][0] = k;
    int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};

    while (!q.empty()) {
        auto [r, c, rem, steps] = q.front();
        q.pop();
        if (r == m - 1 && c == n - 1) return steps;
        for (auto& d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n) {
                int newRem = rem - grid[nr][nc];
                if (newRem >= 0 && newRem > visited[nr][nc]) {
                    visited[nr][nc] = newRem;
                    q.push({nr, nc, newRem, steps + 1});
                }
            }
        }
    }
    return -1;
}

int main() {
    vector<vector<int>> grid1 = {
        {0,0,0},
        {1,1,0},
        {0,0,0},
        {0,1,1},
        {0,0,0}
    };
    cout << shortestPath(grid1, 1) << "\n"; // 6

    vector<vector<int>> grid2 = {
        {0,1,1},
        {1,1,1},
        {1,0,0}
    };
    cout << shortestPath(grid2, 1) << "\n"; // -1
    return 0;
}
```

---

## 59. Find the City with Smallest Number of Neighbors (Floyd-Warshall)

**Difficulty:**  
**File:** [59-find-the-city-with-smallest-number-of-neighbors.md](59-find-the-city-with-smallest-number-of-neighbors.md)

### Problem
There are `n` cities numbered from `0` to `n-1`. You are given weighted undirected edges `[from, to, weight]`. You are also given `distanceThreshold`.

### Sample (Input/Output)
```text
Input:  n = 4,
        edges = [[0,1,3],[1,2,1],[1,3,4],[2,3,1]],
        distanceThreshold = 4
Output: 3
```

### Procedure (what to do)
- Build `n x n` distance matrix, `INF` for no edge, `0` on diagonal.
- Fill direct edges (undirected).
- Run Floyd-Warshall: for `k,i,j`, relax `dist[i][j]`.
- For each city, count `dist[i][j] <= threshold`.
- Return city with minimum count, breaking ties by larger city index.

### Pseudo-code
```text
Build n x n distance matrix, INF for no edge, 0 on diagonal.
Fill direct edges (undirected).
Run Floyd-Warshall: for k,i,j, relax dist[i][j].
For each city, count dist[i][j] <= threshold.
Return city with minimum count, breaking ties by larger city index.
```

### Step-by-step data changes (example)
Dry run (Example 1, final counts):**
| City | Reachable cities within 4 | Count |
|------|----------------------------|-------|
| 0 | 1,2 | 2 |
| 1 | 0,2,3 | 3 |
| 2 | 0,1,3 | 3 |
| 3 | 1,2 | 2 |

Smallest count is 2; tie between 0 and 3, answer is 3.

**Steps:**
- Build `n x n` distance matrix, `INF` for no edge, `0` on diagonal.
- Fill direct edges (undirected).
- Run Floyd-Warshall: for `k,i,j`, relax `dist[i][j]`.
- For each city, count `dist[i][j] <= threshold`.
- Return city with minimum count, breaking ties by larger city index.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

int findTheCity(int n, const vector<vector<int>>& edges, int distanceThreshold) {
    const int INF = 1e9;
    vector<vector<int>> dist(n, vector<int>(n, INF));
    for (int i = 0; i < n; ++i) dist[i][i] = 0;

    for (const auto& e : edges) {
        int u = e[0], v = e[1], w = e[2];
        if (w < dist[u][v]) {
            dist[u][v] = w;
            dist[v][u] = w;
        }
    }

    for (int k = 0; k < n; ++k) {
        for (int i = 0; i < n; ++i) {
            if (dist[i][k] == INF) continue;
            for (int j = 0; j < n; ++j) {
                if (dist[k][j] == INF) continue;
                int nd = dist[i][k] + dist[k][j];
                if (nd < dist[i][j]) dist[i][j] = nd;
            }
        }
    }

    int ansCity = -1;
    int minCount = n + 1;
    for (int i = 0; i < n; ++i) {
        int count = 0;
        for (int j = 0; j < n; ++j) {
            if (i != j && dist[i][j] <= distanceThreshold) count++;
        }
        if (count < minCount || (count == minCount && i > ansCity)) {
            minCount = count;
            ansCity = i;
        }
    }
    return ansCity;
}

int main() {
    cout << findTheCity(4, {{0,1,3},{1,2,1},{1,3,4},{2,3,1}}, 4) << "\n"; // 3
    cout << findTheCity(5, {{0,1,2},{0,4,8},{1,2,3},{1,4,2},{2,3,1},{3,4,1}}, 2) << "\n"; // 0
    return 0;
}
```

---

## 60. Accounts Merge

**Difficulty:**  
**File:** [60-accounts-merge.md](60-accounts-merge.md)

### Problem
You are given a list of accounts. Each account is a list where the first element is a person's name, and the rest are email addresses.

### Sample (Input/Output)
```text
Input:  accounts = [["John","johnsmith@mail.com","john_newyork@mail.com"],
                    ["John","johnsmith@mail.com","john00@mail.com"],
                    ["Mary","mary@mail.com"],
                    ["John","johnnybravo@mail.com"]]
Output: [["John","john00@mail.com","john_newyork@mail.com","johnsmith@mail.com"],
         ["Mary","mary@mail.com"],
         ["John","johnnybravo@mail.com"]]
```

### Procedure (what to do)
- Map each email to an id and to owner name.
- DSU over email ids.
- For each account, union first email with every other email in that account.
- Group emails by DSU root.
- Build result: `[name] + sorted(emails)`.

### Pseudo-code
```text
Map each email to an id and to owner name.
DSU over email ids.
For each account, union first email with every other email in that account.
Group emails by DSU root.
Build result: [name] + sorted(emails).
```

### Step-by-step data changes (example)
Dry run (Example 1):**
| Account | Union action | Email -> root owner idea |
|---------|--------------|--------------------------|
| John account 1 | union johnsmith, john_newyork | same group |
| John account 2 | union johnsmith, john00 | merges into first group |
| Mary | mary alone | separate |
| John account 3 | johnnybravo alone | separate |

Groups: {johnsmith,john_newyork,john00}, {mary}, {johnnybravo}.

**Steps:**
- Map each email to an id and to owner name.
- DSU over email ids.
- For each account, union first email with every other email in that account.
- Group emails by DSU root.
- Build result: `[name] + sorted(emails)`.


### C++ Code
```cpp
#include <iostream>
#include <vector>
#include <string>
#include <unordered_map>
#include <algorithm>
#include <numeric>

using namespace std;

struct DSU {
    vector<int> parent, rnk;
    DSU(int n) : parent(n), rnk(n, 0) { iota(parent.begin(), parent.end(), 0); }
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }
    void unite(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return;
        if (rnk[ra] < rnk[rb]) parent[ra] = rb;
        else if (rnk[ra] > rnk[rb]) parent[rb] = ra;
        else { parent[rb] = ra; rnk[ra]++; }
    }
};

vector<vector<string>> accountsMerge(const vector<vector<string>>& accounts) {
    unordered_map<string, int> emailToId;
    unordered_map<string, string> emailToName;

    for (const auto& acc : accounts) {
        const string& name = acc[0];
        for (size_t i = 1; i < acc.size(); ++i) {
            const string& email = acc[i];
            if (!emailToId.count(email)) {
                emailToId[email] = (int)emailToId.size();
                emailToName[email] = name;
            }
        }
    }

    DSU dsu((int)emailToId.size());
    for (const auto& acc : accounts) {
        int firstId = emailToId[acc[1]];
        for (size_t i = 2; i < acc.size(); ++i) {
            dsu.unite(firstId, emailToId[acc[i]]);
        }
    }

    unordered_map<int, vector<string>> groups;
    for (auto& kv : emailToId) {
        int root = dsu.find(kv.second);
        groups[root].push_back(kv.first);
    }

    vector<vector<string>> merged;
    for (auto& kv : groups) {
        auto& emails = kv.second;
        sort(emails.begin(), emails.end());
        string name = emailToName[emails[0]];
        vector<string> row;
        row.push_back(name);
        row.insert(row.end(), emails.begin(), emails.end());
        merged.push_back(std::move(row));
    }
    return merged;
}

vector<vector<string>> normalize(vector<vector<string>> res) {
    for (auto& row : res) sort(row.begin() + 1, row.end());
    sort(res.begin(), res.end());
    return res;
}

void printAccounts(const vector<vector<string>>& accs) {
    cout << "[";
    for (size_t i = 0; i < accs.size(); ++i) {
        cout << "[";
        for (size_t j = 0; j < accs[i].size(); ++j) {
            cout << "\"" << accs[i][j] << "\"";
            if (j + 1 < accs[i].size()) cout << ",";
        }
        cout << "]";
        if (i + 1 < accs.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    vector<vector<string>> accounts1 = {
        {"John","johnsmith@mail.com","john_newyork@mail.com"},
        {"John","johnsmith@mail.com","john00@mail.com"},
        {"Mary","mary@mail.com"},
        {"John","johnnybravo@mail.com"}
    };
    printAccounts(normalize(accountsMerge(accounts1)));

    vector<vector<string>> accounts2 = {
        {"Gabe","Gabe0@m.co","Gabe3@m.co","Gabe1@m.co"},
        {"Kevin","Kevin3@m.co","Kevin5@m.co","Kevin0@m.co"},
        {"Ethan","Ethan5@m.co","Ethan4@m.co","Ethan0@m.co"},
        {"Hanzo","Hanzo3@m.co","Hanzo1@m.co","Hanzo0@m.co"},
        {"Fern","Fern5@m.co","Fern1@m.co","Fern0@m.co"}
    };
    printAccounts(normalize(accountsMerge(accounts2)));
    return 0;
}
```

---

## 61. Reconstruct Itinerary

**Difficulty:**  
**File:** [61-reconstruct-itinerary.md](61-reconstruct-itinerary.md)

### Problem
You are given airline tickets, where each ticket is `[from, to]`. You start from `"JFK"`. You must use all tickets exactly once and return the itinerary (list of airport codes in travel order).

### Sample (Input/Output)
```text
Input:  tickets = [["MUC","LHR"],["JFK","MUC"],["SFO","SJC"],["LHR","SFO"]]
Output: ["JFK","MUC","LHR","SFO","SJC"]
```

### Procedure (what to do)
- Build adjacency: `from -> sorted list of to`.
- DFS from `JFK`: while node has destinations, pop smallest and DFS.
- After exploring all edges from node, append node to result.
- Reverse result.

### Pseudo-code
```text
Build adjacency: from -> sorted list of to.
DFS from JFK: while node has destinations, pop smallest and DFS.
After exploring all edges from node, append node to result.
Reverse result.
```

### Step-by-step data changes (example)
Dry run (Example 2):**
| Current | Graph choices (sorted) | Action | Route build (reverse later) |
|---------|-------------------------|--------|-----------------------------|
| JFK | ATL,SFO | go ATL |  |
| ATL | JFK,SFO | go JFK |  |
| JFK | SFO | go SFO |  |
| SFO | ATL | go ATL |  |
| ATL | SFO | go SFO |  |
| SFO | none | add SFO | [SFO] ... |

Final reversed route: `["JFK","ATL","JFK","SFO","ATL","SFO"]`.

**Steps:**
- Build adjacency: `from -> sorted list of to`.
- DFS from `JFK`: while node has destinations, pop smallest and DFS.
- After exploring all edges from node, append node to result.
- Reverse result.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<string> findItinerary(vector<vector<string>>& tickets) {
        unordered_map<string, vector<string>> graph;
        for (const auto& t : tickets) {
            graph[t[0]].push_back(t[1]);
        }

        // Sort in reverse so pop_back() gives smallest lexical destination.
        for (auto& [src, dests] : graph) {
            sort(dests.begin(), dests.end(), greater<string>());
        }

        vector<string> route;
        dfs("JFK", graph, route);
        reverse(route.begin(), route.end());
        return route;
    }

private:
    void dfs(const string& airport, unordered_map<string, vector<string>>& graph,
             vector<string>& route) {
        auto& dests = graph[airport];
        while (!dests.empty()) {
            string next = dests.back();
            dests.pop_back();
            dfs(next, graph, route);
        }
        route.push_back(airport); // postorder append
    }
};

void printRoute(const vector<string>& route) {
    cout << "[";
    for (size_t i = 0; i < route.size(); ++i) {
        cout << "\"" << route[i] << "\"";
        if (i + 1 < route.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Solution sol;

    vector<vector<string>> tickets1 = {
        {"MUC", "LHR"}, {"JFK", "MUC"}, {"SFO", "SJC"}, {"LHR", "SFO"}
    };
    printRoute(sol.findItinerary(tickets1));
    // ["JFK","MUC","LHR","SFO","SJC"]

    vector<vector<string>> tickets2 = {
        {"JFK", "SFO"}, {"JFK", "ATL"}, {"SFO", "ATL"}, {"ATL", "JFK"}, {"ATL", "SFO"}
    };
    printRoute(sol.findItinerary(tickets2));
    // ["JFK","ATL","JFK","SFO","ATL","SFO"]

    return 0;
}
```

---

## 62. Number of Ways to Arrive at Destination

**Difficulty:**  
**File:** [62-number-of-ways-to-arrive-at-destination.md](62-number-of-ways-to-arrive-at-destination.md)

### Problem
You are given `n` intersections (nodes) numbered `0` to `n-1`, and roads as `[u, v, time]`. Roads are bidirectional. You start at node `0` and want to reach node `n-1`.

### Sample (Input/Output)
```text
Input:  n = 7
        roads = [[0,6,7],[0,1,2],[1,2,3],[1,3,3],[6,3,3],[3,5,1],[6,5,1],[2,5,1],[0,4,5],[4,6,2]]
Output: 4
```

### Procedure (what to do)
- Build adjacency list `u -> (v, time)`.
- `dist[i]=inf`, `ways[i]=0`; `dist[0]=0, ways[0]=1`.
- Min-heap `(d, node)`.
- Pop node; if stale, continue. For each neighbor, `nd=d+w`.
- If `nd < dist[v]`: update dist, ways[v]=ways[u], push.
- Else if `nd == dist[v]`: `ways[v]=(ways[v]+ways[u])%MOD`.
- Return `ways[n-1]`.

### Pseudo-code
```text
Build adjacency list u -> (v, time).
dist[i]=inf, ways[i]=0; dist[0]=0, ways[0]=1.
Min-heap (d, node).
Pop node; if stale, continue. For each neighbor, nd=d+w.
If nd < dist[v]: update dist, ways[v]=ways[u], push.
Else if nd == dist[v]: ways[v]=(ways[v]+ways[u])%MOD.
Return ways[n-1].
```

### Step-by-step data changes (example)
Dry run (Example 2):**
| Node | dist | ways |
|------|------|------|
| 0 | 0 | 1 |
| 1 | 10 | 1 |

From 0, relax 1: dist[1]=10, ways[1]=ways[0]=1.

**Steps:**
- Build adjacency list `u -> (v, time)`.
- `dist[i]=inf`, `ways[i]=0`; `dist[0]=0, ways[0]=1`.
- Min-heap `(d, node)`.
- Pop node; if stale, continue. For each neighbor, `nd=d+w`.
- If `nd < dist[v]`: update dist, ways[v]=ways[u], push.
- Else if `nd == dist[v]`: `ways[v]=(ways[v]+ways[u])%MOD`.
- Return `ways[n-1]`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int countPaths(int n, const vector<vector<int>>& roads) {
        const int MOD = 1'000'000'007;
        vector<vector<pair<int, int>>> graph(n);
        for (const auto& r : roads) {
            int u = r[0], v = r[1], t = r[2];
            graph[u].push_back({v, t});
            graph[v].push_back({u, t});
        }

        const long long INF = LLONG_MAX / 4;
        vector<long long> dist(n, INF);
        vector<long long> ways(n, 0);
        dist[0] = 0;
        ways[0] = 1;

        using P = pair<long long, int>; // (time, node)
        priority_queue<P, vector<P>, greater<P>> pq;
        pq.push({0, 0});

        while (!pq.empty()) {
            auto [d, u] = pq.top();
            pq.pop();
            if (d > dist[u]) continue; // stale entry

            for (auto [v, w] : graph[u]) {
                long long nd = d + w;
                if (nd < dist[v]) {
                    dist[v] = nd;
                    ways[v] = ways[u];
                    pq.push({nd, v});
                } else if (nd == dist[v]) {
                    ways[v] = (ways[v] + ways[u]) % MOD;
                }
            }
        }

        return static_cast<int>(ways[n - 1] % MOD);
    }
};

int main() {
    Solution sol;

    int n1 = 7;
    vector<vector<int>> roads1 = {
        {0, 6, 7}, {0, 1, 2}, {1, 2, 3}, {1, 3, 3}, {6, 3, 3},
        {3, 5, 1}, {6, 5, 1}, {2, 5, 1}, {0, 4, 5}, {4, 6, 2}
    };
    cout << sol.countPaths(n1, roads1) << "\n"; // 4

    int n2 = 2;
    vector<vector<int>> roads2 = {{1, 0, 10}};
    cout << sol.countPaths(n2, roads2) << "\n"; // 1

    return 0;
}
```

---

## 63. Minimum Height Trees

**Difficulty:**  
**File:** [63-minimum-height-trees.md](63-minimum-height-trees.md)

### Problem
You are given a tree with `n` nodes labeled `0` to `n-1` and `n-1` undirected edges. A tree has no cycle and is connected.

### Sample (Input/Output)
```text
Input:  n = 4, edges = [[1,0],[1,2],[1,3]]
Output: [1]
```

### Procedure (what to do)
- Handle `n <= 1`.
- Build adjacency list and degree array.
- Push all nodes with degree 1 (leaves) into queue.
- While remaining nodes > 2: remove current leaf layer, reduce neighbors' degrees, add new leaves.
- Remaining nodes are answer.

### Pseudo-code
```text
Handle n <= 1.
Build adjacency list and degree array.
Push all nodes with degree 1 (leaves) into queue.
While remaining nodes > 2: remove current leaf layer, reduce neighbors' degrees, add new leaves.
Remaining nodes are answer.
```

### Step-by-step data changes (example)
Dry run (Example 2):**
| Round | Current leaves | Remaining nodes |
|-------|----------------|-----------------|
| 0 | [0,1,2,5] | [3,4] |
| 1 | stop, size <= 2 | answer [3,4] |

**Steps:**
- Handle `n <= 1`.
- Build adjacency list and degree array.
- Push all nodes with degree 1 (leaves) into queue.
- While remaining nodes > 2: remove current leaf layer, reduce neighbors' degrees, add new leaves.
- Remaining nodes are answer.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<int> findMinHeightTrees(int n, const vector<vector<int>>& edges) {
        if (n <= 1) return {0};

        vector<vector<int>> graph(n);
        vector<int> degree(n, 0);
        for (const auto& e : edges) {
            int a = e[0], b = e[1];
            graph[a].push_back(b);
            graph[b].push_back(a);
            degree[a]++;
            degree[b]++;
        }

        queue<int> leaves;
        for (int i = 0; i < n; ++i) {
            if (degree[i] == 1) leaves.push(i);
        }

        int remaining = n;
        while (remaining > 2) {
            int leafCount = (int)leaves.size();
            remaining -= leafCount;
            for (int i = 0; i < leafCount; ++i) {
                int leaf = leaves.front();
                leaves.pop();
                for (int neighbor : graph[leaf]) {
                    degree[neighbor]--;
                    if (degree[neighbor] == 1) {
                        leaves.push(neighbor);
                    }
                }
            }
        }

        vector<int> result;
        while (!leaves.empty()) {
            result.push_back(leaves.front());
            leaves.pop();
        }
        return result;
    }
};

void printVec(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        cout << v[i];
        if (i + 1 < v.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Solution sol;

    printVec(sol.findMinHeightTrees(4, {{1, 0}, {1, 2}, {1, 3}})); // [1]
    printVec(sol.findMinHeightTrees(6, {{3, 0}, {3, 1}, {3, 2}, {3, 4}, {5, 4}})); // [3,4] or [4,3]

    return 0;
}
```

---

## 64. Binary Tree Maximum Path Sum

**Difficulty:**  
**File:** [64-binary-tree-maximum-path-sum.md](64-binary-tree-maximum-path-sum.md)

### Problem
You are given the root of a binary tree. A path is any sequence of nodes where each pair is connected by an edge. A node can appear in the path only once. The path does not need to pass through the root.

### Sample (Input/Output)
```text
Input:  root = [1,2,3]
Output: 6
```

### Procedure (what to do)
- DFS returns max gain starting at node going down one side.
- `left = max(0, dfs(node.left))`, `right = max(0, dfs(node.right))`.
- Update global `ans = max(ans, node.val + left + right)`.
- Return `node.val + max(left, right)`.

### Pseudo-code
```text
DFS returns max gain starting at node going down one side.
left = max(0, dfs(node.left)), right = max(0, dfs(node.right)).
Update global ans = max(ans, node.val + left + right).
Return node.val + max(left, right).
```

### Step-by-step data changes (example)
Dry run (Example 2):**
| Node | left gain | right gain | through node | return to parent |
|------|-----------|------------|--------------|------------------|
| 15 | 0 | 0 | 15 | 15 |
| 7 | 0 | 0 | 7 | 7 |
| 20 | 15 | 7 | 42 | 35 |
| 9 | 0 | 0 | 9 | 9 |
| -10 | 9 | 35 | 34 | 25 |

Global maximum is 42.

**Steps:**
- DFS returns max gain starting at node going down one side.
- `left = max(0, dfs(node.left))`, `right = max(0, dfs(node.right))`.
- Update global `ans = max(ans, node.val + left + right)`.
- Return `node.val + max(left, right)`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// Build binary tree from level-order list where -1 means missing node.
TreeNode* buildTree(const vector<int>& values) {
    if (values.empty() || values[0] == -1) return nullptr;
    TreeNode* root = new TreeNode(values[0]);
    queue<TreeNode*> q;
    q.push(root);
    size_t i = 1;
    while (!q.empty() && i < values.size()) {
        TreeNode* node = q.front();
        q.pop();
        if (i < values.size() && values[i] != -1) {
            node->left = new TreeNode(values[i]);
            q.push(node->left);
        }
        ++i;
        if (i < values.size() && values[i] != -1) {
            node->right = new TreeNode(values[i]);
            q.push(node->right);
        }
        ++i;
    }
    return root;
}

class Solution {
public:
    int maxPathSum(TreeNode* root) {
        best = INT_MIN;
        dfs(root);
        return best;
    }

private:
    int best;

    int dfs(TreeNode* node) {
        if (!node) return 0;
        int leftGain = max(0, dfs(node->left));
        int rightGain = max(0, dfs(node->right));
        best = max(best, node->val + leftGain + rightGain);
        return node->val + max(leftGain, rightGain);
    }
};

int main() {
    Solution sol;

    TreeNode* root1 = buildTree({1, 2, 3});
    cout << sol.maxPathSum(root1) << "\n"; // 6

    TreeNode* root2 = buildTree({-10, 9, 20, -1, -1, 15, 7});
    cout << sol.maxPathSum(root2) << "\n"; // 42

    return 0;
}
```

---

## 65. Serialize and Deserialize Binary Tree

**Difficulty:**  
**File:** [65-serialize-and-deserialize-binary-tree.md](65-serialize-and-deserialize-binary-tree.md)

### Problem
You need to design an algorithm to serialize and deserialize a binary tree.

### Sample (Input/Output)
```text
Input:  root = [1,2,3,null,null,4,5]
Output: [1,2,3,null,null,4,5]
```

### Procedure (what to do)
- Serialize: BFS, append value or `#` for null, join by commas.
- Deserialize: split tokens; if first is `#`, return None.
- Create root, queue it. For each node, read two tokens for left/right.
- Append created children to queue.

### Pseudo-code
```text
Serialize: BFS, append value or # for null, join by commas.
Deserialize: split tokens; if first is #, return None.
Create root, queue it. For each node, read two tokens for left/right.
Append created children to queue.
```

### Step-by-step data changes (example)
Dry run (Example 1):**
| Token stream | Queue front | Assign |
|--------------|-------------|--------|
| [1,2,3,null,null,4,5] | 1 | left=2,right=3 |
| remaining | 2 | left=null,right=null |
| remaining | 3 | left=4,right=5 |
| remaining | 4,5 | no children |

**Steps:**
- Serialize: BFS, append value or `#` for null, join by commas.
- Deserialize: split tokens; if first is `#`, return None.
- Create root, queue it. For each node, read two tokens for left/right.
- Append created children to queue.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// Build binary tree from level-order list where -1 means missing node.
TreeNode* buildTree(const vector<int>& values) {
    if (values.empty() || values[0] == -1) return nullptr;
    TreeNode* root = new TreeNode(values[0]);
    queue<TreeNode*> q;
    q.push(root);
    size_t i = 1;
    while (!q.empty() && i < values.size()) {
        TreeNode* node = q.front();
        q.pop();
        if (i < values.size() && values[i] != -1) {
            node->left = new TreeNode(values[i]);
            q.push(node->left);
        }
        ++i;
        if (i < values.size() && values[i] != -1) {
            node->right = new TreeNode(values[i]);
            q.push(node->right);
        }
        ++i;
    }
    return root;
}

vector<int> treeToLevelOrder(TreeNode* root) {
    if (!root) return {};
    queue<TreeNode*> q;
    q.push(root);
    vector<int> result;
    while (!q.empty()) {
        TreeNode* node = q.front();
        q.pop();
        if (node) {
            result.push_back(node->val);
            q.push(node->left);
            q.push(node->right);
        } else {
            result.push_back(-1); // null marker for display
        }
    }
    while (!result.empty() && result.back() == -1) result.pop_back();
    return result;
}

class Codec {
public:
    string serialize(TreeNode* root) {
        if (!root) return "#";
        queue<TreeNode*> q;
        q.push(root);
        vector<string> tokens;
        while (!q.empty()) {
            TreeNode* node = q.front();
            q.pop();
            if (!node) {
                tokens.push_back("#");
            } else {
                tokens.push_back(to_string(node->val));
                q.push(node->left);
                q.push(node->right);
            }
        }
        while (!tokens.empty() && tokens.back() == "#") tokens.pop_back();
        string out;
        for (size_t i = 0; i < tokens.size(); ++i) {
            if (i) out += ",";
            out += tokens[i];
        }
        return out;
    }

    TreeNode* deserialize(const string& data) {
        if (data.empty() || data == "#") return nullptr;
        vector<string> tokens = split(data, ',');
        TreeNode* root = new TreeNode(stoi(tokens[0]));
        queue<TreeNode*> q;
        q.push(root);
        size_t i = 1;
        while (!q.empty() && i < tokens.size()) {
            TreeNode* node = q.front();
            q.pop();
            if (i < tokens.size()) {
                if (tokens[i] != "#") {
                    node->left = new TreeNode(stoi(tokens[i]));
                    q.push(node->left);
                }
                ++i;
            }
            if (i < tokens.size()) {
                if (tokens[i] != "#") {
                    node->right = new TreeNode(stoi(tokens[i]));
                    q.push(node->right);
                }
                ++i;
            }
        }
        return root;
    }

private:
    static vector<string> split(const string& s, char delim) {
        vector<string> parts;
        string cur;
        for (char c : s) {
            if (c == delim) {
                parts.push_back(cur);
                cur.clear();
            } else {
                cur.push_back(c);
            }
        }
        parts.push_back(cur);
        return parts;
    }
};

void printLevelOrder(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        if (v[i] == -1) cout << "null";
        else cout << v[i];
        if (i + 1 < v.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Codec codec;

    TreeNode* root1 = buildTree({1, 2, 3, -1, -1, 4, 5});
    string data1 = codec.serialize(root1);
    TreeNode* rebuilt1 = codec.deserialize(data1);
    printLevelOrder(treeToLevelOrder(rebuilt1)); // [1,2,3,null,null,4,5]

    TreeNode* root2 = buildTree({});
    string data2 = codec.serialize(root2);
    TreeNode* rebuilt2 = codec.deserialize(data2);
    printLevelOrder(treeToLevelOrder(rebuilt2)); // []

    return 0;
}
```

---

## 66. Largest BST in Binary Tree

**Difficulty:**  
**File:** [66-largest-bst-in-binary-tree.md](66-largest-bst-in-binary-tree.md)

### Problem
You are given the root of a binary tree. This tree may or may not be a BST.

### Sample (Input/Output)
```text
Input:  root = [10,5,15,1,8,null,7]
Output: 3
```

### Procedure (what to do)
- DFS returns `(is_bst, size, min_val, max_val)`.
- Empty node: `(True, 0, +inf, -inf)`.
- Get left/right info. Check BST condition.
- If BST: update answer with total size, return merged min/max.
- If not: return `(False, 0, 0, 0)`.

### Pseudo-code
```text
DFS returns (is_bst, size, min_val, max_val).
Empty node: (True, 0, +inf, -inf).
Get left/right info. Check BST condition.
If BST: update answer with total size, return merged min/max.
If not: return (False, 0, 0, 0).
```

### Step-by-step data changes (example)
Dry run (Example 1):**
| Node | Left info | Right info | BST? | Size |
|------|-----------|------------|------|------|
| 1 | empty | empty | yes | 1 |
| 8 | empty | empty | yes | 1 |
| 5 | BST size1, max1 | BST size1, min8 | yes | 3 |
| 7 | empty | empty | yes | 1 |
| 15 | empty | BST size1, min7 | no (7 < 15) | - |
| 10 | BST size3 max8 | invalid | no | - |

Answer is 3.

**Steps:**
- DFS returns `(is_bst, size, min_val, max_val)`.
- Empty node: `(True, 0, +inf, -inf)`.
- Get left/right info. Check BST condition.
- If BST: update answer with total size, return merged min/max.
- If not: return `(False, 0, 0, 0)`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// Build binary tree from level-order list where -1 means missing node.
TreeNode* buildTree(const vector<int>& values) {
    if (values.empty() || values[0] == -1) return nullptr;
    TreeNode* root = new TreeNode(values[0]);
    queue<TreeNode*> q;
    q.push(root);
    size_t i = 1;
    while (!q.empty() && i < values.size()) {
        TreeNode* node = q.front();
        q.pop();
        if (i < values.size() && values[i] != -1) {
            node->left = new TreeNode(values[i]);
            q.push(node->left);
        }
        ++i;
        if (i < values.size() && values[i] != -1) {
            node->right = new TreeNode(values[i]);
            q.push(node->right);
        }
        ++i;
    }
    return root;
}

struct Info {
    bool isBst;
    int size;
    int minVal;
    int maxVal;
};

class Solution {
public:
    int largestBstSubtree(TreeNode* root) {
        ans = 0;
        dfs(root);
        return ans;
    }

private:
    int ans;

    Info dfs(TreeNode* node) {
        if (!node) {
            return {true, 0, INT_MAX, INT_MIN};
        }

        Info left = dfs(node->left);
        Info right = dfs(node->right);

        if (left.isBst && right.isBst && left.maxVal < node->val && node->val < right.minVal) {
            int size = left.size + right.size + 1;
            ans = max(ans, size);
            int minVal = min(left.minVal, node->val);
            int maxVal = max(right.maxVal, node->val);
            return {true, size, minVal, maxVal};
        }

        return {false, 0, 0, 0};
    }
};

int main() {
    Solution sol;

    TreeNode* root1 = buildTree({10, 5, 15, 1, 8, -1, 7});
    cout << sol.largestBstSubtree(root1) << "\n"; // 3

    TreeNode* root2 = buildTree({4, 2, 7, 2, 3, 5, -1, 2, -1, -1, -1, -1, -1, 1});
    cout << sol.largestBstSubtree(root2) << "\n"; // 2

    return 0;
}
```

---

## 67. Binary Tree Cameras

**Difficulty:**  
**File:** [67-binary-tree-cameras.md](67-binary-tree-cameras.md)

### Problem
You have a binary tree. You may put a camera on any node. A camera watches three places: the node itself, its parent, and its two children. Find the **minimum** number of cameras so that every node is watched.

### Sample (Input/Output)
```text
Input: root = [0,0,null,0,0]
Output: 1
Explanation: Put one camera on the left child of the root; it covers itself, the root, and both leaves.
```

### Procedure (what to do)
Pattern: **greedy post-order DFS with three states**.
- `0` = not covered (needs camera).
- `1` = covered, no camera.
- `2` = has camera.
1. If node is `None`, return `1` (treat missing child as covered).
2. `left = dfs(left)`, `right = dfs(right)`.
3. If `left == 0 or right == 0`: place camera here, `cameras += 1`, return `2`.
4. If `left == 2 or right == 2`: this node is covered, return `1`.
5. Otherwise return `0` (needs cover from parent).

### Pseudo-code
```text
dfs(node):
  if node is None: return 1
  l, r = dfs(node.left), dfs(node.right)
  if l==0 or r==0: cameras++; return 2
  if l==2 or r==2: return 1
  return 0
res = dfs(root); if res == 0: res++
```

### Step-by-step data changes (example)
Dry run on Example 1 `[0,0,null,0,0]`:
- Left leaf and right leaf return `0`.
- Their parent sees `0`, places camera, returns `2`.
- Root sees child `2`, returns `1`.
- Root is covered, answer is `1`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// Build binary tree from level-order list where -1 means missing node.
TreeNode* buildTree(const vector<int>& values) {
    if (values.empty() || values[0] == -1) return nullptr;
    TreeNode* root = new TreeNode(values[0]);
    queue<TreeNode*> q;
    q.push(root);
    size_t i = 1;
    while (!q.empty() && i < values.size()) {
        TreeNode* node = q.front();
        q.pop();
        if (i < values.size() && values[i] != -1) {
            node->left = new TreeNode(values[i]);
            q.push(node->left);
        }
        ++i;
        if (i < values.size() && values[i] != -1) {
            node->right = new TreeNode(values[i]);
            q.push(node->right);
        }
        ++i;
    }
    return root;
}

class Solution {
public:
    int minCameraCover(TreeNode* root) {
        cameras = 0;
        if (dfs(root) == 0) cameras++; // root still needs cover
        return cameras;
    }

private:
    int cameras;

    // 0 = not covered, 1 = covered no camera, 2 = has camera
    int dfs(TreeNode* node) {
        if (!node) return 1; // null is treated as covered
        int left = dfs(node->left);
        int right = dfs(node->right);

        if (left == 0 || right == 0) {
            cameras++;
            return 2;
        }
        if (left == 2 || right == 2) {
            return 1;
        }
        return 0;
    }
};

int main() {
    Solution sol;

    cout << sol.minCameraCover(buildTree({0, 0, -1, 0, 0})) << "\n"; // 1
    cout << sol.minCameraCover(buildTree({0})) << "\n"; // 1
    cout << sol.minCameraCover(buildTree({0, 0, -1, 0, -1, 0, -1, -1, 0})) << "\n"; // 2

    return 0;
}
```

---

## 68. Recover Binary Search Tree

**Difficulty:**  
**File:** [68-recover-binary-search-tree.md](68-recover-binary-search-tree.md)

### Problem
You are given the root of a Binary Search Tree (BST). Exactly two nodes were swapped by mistake. Fix the tree by swapping their values back. Do not change the tree structure.

### Sample (Input/Output)
```text
Input: root = [1,3,null,null,2]
Output: [3,1,null,null,2]
Explanation: Nodes with values 1 and 3 were swapped. Swapping them back restores BST order.
```

### Procedure (what to do)
Pattern: **inorder traversal with violation detection**.
1. Keep `prev`, `first`, `second` pointers.
2. Traverse inorder (left, node, right).
3. When `prev` exists and `prev.val > node.val`, this is a violation.
   - If `first` is not set, set `first = prev`.
   - Always set `second = node` (handles adjacent swap case).
4. After traversal, swap `first.val` and `second.val`.
- Non-adjacent swapped nodes create two violations: first gives `first`, second gives `second`.
- Adjacent swapped nodes create one violation: `first` and `second` are set in same step.

### Pseudo-code
```text
prev=first=second=None
inorder(node):
  inorder(node.left)
  if prev and prev.val > node.val:
    if not first: first=prev
    second=node
  prev=node
  inorder(node.right)
swap(first.val, second.val)
```

### Step-by-step data changes (example)
Dry run on Example 2, inorder values seen: `3,1,2,4`.
- `3 > 1`: violation, `first=3`, `second=1`.
- `3 > 2`: second violation, `second=2`.
- Swap `3` and `2` -> `[1,2,3,4]`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// Build binary tree from level-order list where -1 means missing node.
TreeNode* buildTree(const vector<int>& values) {
    if (values.empty() || values[0] == -1) return nullptr;
    TreeNode* root = new TreeNode(values[0]);
    queue<TreeNode*> q;
    q.push(root);
    size_t i = 1;
    while (!q.empty() && i < values.size()) {
        TreeNode* node = q.front();
        q.pop();
        if (i < values.size() && values[i] != -1) {
            node->left = new TreeNode(values[i]);
            q.push(node->left);
        }
        ++i;
        if (i < values.size() && values[i] != -1) {
            node->right = new TreeNode(values[i]);
            q.push(node->right);
        }
        ++i;
    }
    return root;
}

vector<int> inorderValues(TreeNode* root) {
    vector<int> result;
    function<void(TreeNode*)> dfs = [&](TreeNode* node) {
        if (!node) return;
        dfs(node->left);
        result.push_back(node->val);
        dfs(node->right);
    };
    dfs(root);
    return result;
}

class Solution {
public:
    void recoverTree(TreeNode* root) {
        prev = first = second = nullptr;
        inorder(root);
        if (first && second) swap(first->val, second->val);
    }

private:
    TreeNode* prev;
    TreeNode* first;
    TreeNode* second;

    void inorder(TreeNode* node) {
        if (!node) return;
        inorder(node->left);
        if (prev && prev->val > node->val) {
            if (!first) first = prev;
            second = node;
        }
        prev = node;
        inorder(node->right);
    }
};

void printVec(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        cout << v[i];
        if (i + 1 < v.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Solution sol;

    TreeNode* root1 = buildTree({1, 3, -1, -1, 2});
    sol.recoverTree(root1);
    printVec(inorderValues(root1)); // [1,2,3]

    TreeNode* root2 = buildTree({3, 1, 4, -1, -1, 2});
    sol.recoverTree(root2);
    printVec(inorderValues(root2)); // [1,2,3,4]

    TreeNode* root3 = buildTree({2, 3, 1});
    sol.recoverTree(root3);
    printVec(inorderValues(root3)); // [1,2,3]

    return 0;
}
```

---

## 69. Vertical Order Traversal of a Binary Tree

**Difficulty:**  
**File:** [69-vertical-order-traversal-of-a-binary-tree.md](69-vertical-order-traversal-of-a-binary-tree.md)

### Problem
You are given a binary tree. Imagine placing it on a grid. The root is at column 0, row 0. A left child goes to `col - 1, row + 1`. A right child goes to `col + 1, row + 1`.

### Sample (Input/Output)
```text
Input: root = [3,9,20,null,null,15,7]
Output: [[9],[3,15],[20],[7]]
Explanation: Columns from left to right give 9, then 3 and 15, then 20, then 7.
```

### Procedure (what to do)
Pattern: **coordinate collection + sorting/grouping**.
1. Traverse the tree (BFS or DFS) and collect tuples `(col, row, val)`.
2. Sort tuples by `col`, then `row`, then `val`.
3. Group values by `col` into the answer list.

### Pseudo-code
```text
nodes = []
BFS(root): push (node,col,row), record (col,row,val)
nodes.sort(key=(col,row,val))
group consecutive same col into lists
```

### Step-by-step data changes (example)
Dry run on Example 2:
- Collect: `(0,0,1), (-1,1,2), (1,1,3), (-2,2,4), (0,2,5), (0,2,6), (2,2,7)`.
- Sort: `(-2,2,4), (-1,1,2), (0,0,1), (0,2,5), (0,2,6), (1,1,3), (2,2,7)`.
- Group by col: `[[4],[2],[1,5,6],[3],[7]]`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// Build binary tree from level-order list where -1 means missing node.
TreeNode* buildTree(const vector<int>& values) {
    if (values.empty() || values[0] == -1) return nullptr;
    TreeNode* root = new TreeNode(values[0]);
    queue<TreeNode*> q;
    q.push(root);
    size_t i = 1;
    while (!q.empty() && i < values.size()) {
        TreeNode* node = q.front();
        q.pop();
        if (i < values.size() && values[i] != -1) {
            node->left = new TreeNode(values[i]);
            q.push(node->left);
        }
        ++i;
        if (i < values.size() && values[i] != -1) {
            node->right = new TreeNode(values[i]);
            q.push(node->right);
        }
        ++i;
    }
    return root;
}

class Solution {
public:
    vector<vector<int>> verticalTraversal(TreeNode* root) {
        if (!root) return {};
        vector<tuple<int, int, int>> nodes; // (col, row, val)
        queue<tuple<TreeNode*, int, int>> q; // (node, col, row)
        q.push({root, 0, 0});

        while (!q.empty()) {
            auto [node, col, row] = q.front();
            q.pop();
            nodes.push_back({col, row, node->val});
            if (node->left) q.push({node->left, col - 1, row + 1});
            if (node->right) q.push({node->right, col + 1, row + 1});
        }

        sort(nodes.begin(), nodes.end());

        vector<vector<int>> result;
        int currentCol = INT_MIN;
        for (const auto& [col, row, val] : nodes) {
            if (result.empty() || col != currentCol) {
                result.push_back({});
                currentCol = col;
            }
            result.back().push_back(val);
        }
        return result;
    }
};

void printResult(const vector<vector<int>>& res) {
    cout << "[";
    for (size_t i = 0; i < res.size(); ++i) {
        cout << "[";
        for (size_t j = 0; j < res[i].size(); ++j) {
            cout << res[i][j];
            if (j + 1 < res[i].size()) cout << ",";
        }
        cout << "]";
        if (i + 1 < res.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Solution sol;

    printResult(sol.verticalTraversal(buildTree({3, 9, 20, -1, -1, 15, 7})));
    // [[9],[3,15],[20],[7]]

    printResult(sol.verticalTraversal(buildTree({1, 2, 3, 4, 5, 6, 7})));
    // [[4],[2],[1,5,6],[3],[7]]

    printResult(sol.verticalTraversal(buildTree({1, 2, 3, 4, 6, 5, 7})));
    // [[4],[2],[1,5,6],[3],[7]]

    return 0;
}
```

---

## 70. Time to Burn Binary Tree / Nodes at Distance K

**Difficulty:**  
**File:** [70-time-to-burn-binary-tree-nodes-at-distance-k.md](70-time-to-burn-binary-tree-nodes-at-distance-k.md)

### Problem
This problem has two common forms with the same core trick.

### Sample (Input/Output)
```text
Input: root = [3,5,1,6,2,0,8,null,null,7,4], target = 5, k = 2
Output: [7,4,1]
Explanation: Nodes with value 7,4 are below 5; node 1 is up through parent path.
```

### Procedure (what to do)
Pattern: **build parent map + BFS from target**.
1. BFS/DFS from root to build `parent` map and find the target node.
2. Start BFS from target. Keep a `visited` set.
3. For each level, expand to `left`, `right`, `parent`.
4. For distance K: when level == k, collect current queue values.
5. For burn time: count levels until queue becomes empty; answer is `levels - 1`.

### Pseudo-code
```text
build parent map
q = [target], visited = {target}, dist = 0
while q:
  if dist == k: return values in q
  for node in q: push unvisited left,right,parent
  dist++
```

### Step-by-step data changes (example)
Dry run on Example 2 (burn from 5):
- Minute 0: {5}
- Minute 1: {2,7,8}
- Minute 2: {1,4}
- Minute 3: {3,6}
- All visited, answer 3.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// Build binary tree from level-order list where -1 means missing node.
TreeNode* buildTree(const vector<int>& values) {
    if (values.empty() || values[0] == -1) return nullptr;
    TreeNode* root = new TreeNode(values[0]);
    queue<TreeNode*> q;
    q.push(root);
    size_t i = 1;
    while (!q.empty() && i < values.size()) {
        TreeNode* node = q.front();
        q.pop();
        if (i < values.size() && values[i] != -1) {
            node->left = new TreeNode(values[i]);
            q.push(node->left);
        }
        ++i;
        if (i < values.size() && values[i] != -1) {
            node->right = new TreeNode(values[i]);
            q.push(node->right);
        }
        ++i;
    }
    return root;
}

class Solution {
public:
    vector<int> distanceK(TreeNode* root, int targetVal, int k) {
        if (!root) return {};
        auto [parent, targetNode] = mapParentsAndFind(root, targetVal);
        if (!targetNode) return {};

        queue<TreeNode*> q;
        unordered_set<TreeNode*> visited;
        q.push(targetNode);
        visited.insert(targetNode);
        int dist = 0;

        while (!q.empty()) {
            int sz = (int)q.size();
            if (dist == k) {
                vector<int> ans;
                for (int i = 0; i < sz; ++i) {
                    ans.push_back(q.front()->val);
                    q.pop();
                }
                return ans;
            }
            for (int i = 0; i < sz; ++i) {
                TreeNode* node = q.front();
                q.pop();
                for (TreeNode* nei : {node->left, node->right, parent[node]}) {
                    if (nei && !visited.count(nei)) {
                        visited.insert(nei);
                        q.push(nei);
                    }
                }
            }
            ++dist;
        }
        return {};
    }

    int burnTime(TreeNode* root, int targetVal) {
        if (!root) return 0;
        auto [parent, targetNode] = mapParentsAndFind(root, targetVal);
        if (!targetNode) return 0;

        queue<TreeNode*> q;
        unordered_set<TreeNode*> visited;
        q.push(targetNode);
        visited.insert(targetNode);
        int minutes = -1;

        while (!q.empty()) {
            int sz = (int)q.size();
            ++minutes;
            for (int i = 0; i < sz; ++i) {
                TreeNode* node = q.front();
                q.pop();
                for (TreeNode* nei : {node->left, node->right, parent[node]}) {
                    if (nei && !visited.count(nei)) {
                        visited.insert(nei);
                        q.push(nei);
                    }
                }
            }
        }
        return minutes;
    }

private:
    pair<unordered_map<TreeNode*, TreeNode*>, TreeNode*>
    mapParentsAndFind(TreeNode* root, int targetVal) {
        unordered_map<TreeNode*, TreeNode*> parent;
        parent[root] = nullptr;
        TreeNode* targetNode = nullptr;
        queue<TreeNode*> q;
        q.push(root);
        while (!q.empty()) {
            TreeNode* node = q.front();
            q.pop();
            if (node->val == targetVal) targetNode = node;
            if (node->left) { parent[node->left] = node; q.push(node->left); }
            if (node->right) { parent[node->right] = node; q.push(node->right); }
        }
        return {parent, targetNode};
    }
};

void printVec(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        cout << v[i];
        if (i + 1 < v.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Solution sol;

    TreeNode* root1 = buildTree({3, 5, 1, 6, 2, 0, 8, -1, -1, 7, 4});
    printVec(sol.distanceK(root1, 5, 2)); // [7,4,1] (order may vary)

    TreeNode* root2 = buildTree({1, 2, 3, 4, 5, -1, 6, -1, -1, 7, 8});
    cout << sol.burnTime(root2, 5) << "\n"; // 3

    TreeNode* root3 = buildTree({1});
    printVec(sol.distanceK(root3, 1, 3)); // []

    return 0;
}
```

---

## 71. Construct Tree from Inorder and Postorder

**Difficulty:**  
**File:** [71-construct-tree-from-inorder-and-postorder.md](71-construct-tree-from-inorder-and-postorder.md)

### Problem
You are given two arrays: `inorder` and `postorder` traversal of the same binary tree. All values are unique. Build and return the original binary tree.

### Sample (Input/Output)
```text
Input: inorder = [9,3,15,20,7], postorder = [9,15,7,20,3]
Output: [3,9,20,null,null,15,7]
```

### Procedure (what to do)
Pattern: **recursion with inorder index map**.
- Postorder is `left,right,root` so last element is root.
- Inorder is `left,root,right` so root index splits subtrees.
- Consume postorder from the end: set root, build right subtree first, then left subtree.
- Use hashmap `value -> index` for $O(1)$ lookup.

### Pseudo-code
```text
Postorder is left,right,root so last element is root.
Inorder is left,root,right so root index splits subtrees.
Consume postorder from the end: set root, build right subtree first, then left subtree.
Use hashmap value -> index for $O(1)$ lookup.
```

### Step-by-step data changes (example)
Pattern: **recursion with inorder index map**.

- Postorder is `left,right,root` so last element is root.
- Inorder is `left,root,right` so root index splits subtrees.
- Consume postorder from the end: set root, build right subtree first, then left subtree.
- Use hashmap `value -> index` for $O(1)$ lookup.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

vector<int> levelOrder(TreeNode* root) {
    if (!root) return {};
    queue<TreeNode*> q;
    q.push(root);
    vector<int> res;
    while (!q.empty()) {
        TreeNode* node = q.front();
        q.pop();
        if (node) {
            res.push_back(node->val);
            q.push(node->left);
            q.push(node->right);
        } else {
            res.push_back(-1);
        }
    }
    while (!res.empty() && res.back() == -1) res.pop_back();
    return res;
}

class Solution {
public:
    TreeNode* buildTree(vector<int>& inorder, vector<int>& postorder) {
        unordered_map<int, int> index;
        for (int i = 0; i < (int)inorder.size(); ++i) index[inorder[i]] = i;
        int postIdx = (int)postorder.size() - 1;
        return build(inorder, postorder, 0, (int)inorder.size() - 1, postIdx, index);
    }

private:
    TreeNode* build(const vector<int>& inorder, const vector<int>& postorder,
                    int left, int right, int& postIdx, unordered_map<int, int>& index) {
        if (left > right) return nullptr;
        int rootVal = postorder[postIdx--];
        TreeNode* root = new TreeNode(rootVal);
        int mid = index[rootVal];
        root->right = build(inorder, postorder, mid + 1, right, postIdx, index);
        root->left = build(inorder, postorder, left, mid - 1, postIdx, index);
        return root;
    }
};

void printVec(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        if (v[i] == -1) cout << "null";
        else cout << v[i];
        if (i + 1 < v.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Solution sol;
    vector<int> in1 = {9, 3, 15, 20, 7};
    vector<int> post1 = {9, 15, 7, 20, 3};
    printVec(levelOrder(sol.buildTree(in1, post1)));

    vector<int> in2 = {2, 1};
    vector<int> post2 = {2, 1};
    printVec(levelOrder(sol.buildTree(in2, post2)));

    return 0;
}
```

---

## 72. Count Complete Tree Nodes

**Difficulty:**  
**File:** [72-count-complete-tree-nodes.md](72-count-complete-tree-nodes.md)

### Problem
You are given the root of a **complete binary tree**. Every level is fully filled except possibly the last, filled left to right. Count how many nodes are in the tree.

### Sample (Input/Output)
```text
Input: root = [1,2,3,4,5,6]
Output: 6
```

### Procedure (what to do)
Pattern: **height check / divide and conquer**.
- Compute `lh` by going leftmost, `rh` by going rightmost.
- If `lh == rh`, subtree is perfect: count = `2^lh - 1`.
- Else `1 + count(left) + count(right)`.

### Pseudo-code
```text
Compute lh by going leftmost, rh by going rightmost.
If lh == rh, subtree is perfect: count = 2^lh - 1.
Else 1 + count(left) + count(right).
```

### Step-by-step data changes (example)
- Compute `lh` by going leftmost, `rh` by going rightmost.
- If `lh == rh`, subtree is perfect: count = `2^lh - 1`.
- Else `1 + count(left) + count(right)`.

Why: perfect subtrees can be counted by formula; only boundary explored.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

TreeNode* buildTree(const vector<int>& values) {
    if (values.empty() || values[0] == -1) return nullptr;
    TreeNode* root = new TreeNode(values[0]);
    queue<TreeNode*> q;
    q.push(root);
    size_t i = 1;
    while (!q.empty() && i < values.size()) {
        TreeNode* node = q.front();
        q.pop();
        if (i < values.size() && values[i] != -1) {
            node->left = new TreeNode(values[i]);
            q.push(node->left);
        }
        ++i;
        if (i < values.size() && values[i] != -1) {
            node->right = new TreeNode(values[i]);
            q.push(node->right);
        }
        ++i;
    }
    return root;
}

class Solution {
public:
    int countNodes(TreeNode* root) {
        if (!root) return 0;
        int lh = leftHeight(root);
        int rh = rightHeight(root);
        if (lh == rh) return (1 << lh) - 1; // 2^lh - 1
        return 1 + countNodes(root->left) + countNodes(root->right);
    }

private:
    int leftHeight(TreeNode* node) {
        int h = 0;
        while (node) { h++; node = node->left; }
        return h;
    }
    int rightHeight(TreeNode* node) {
        int h = 0;
        while (node) { h++; node = node->right; }
        return h;
    }
};

int main() {
    Solution sol;
    cout << sol.countNodes(buildTree({1,2,3,4,5,6})) << "\n"; // 6
    cout << sol.countNodes(buildTree({})) << "\n"; // 0
    cout << sol.countNodes(buildTree({1,2,3,4,5,6,7,8})) << "\n"; // 8
    return 0;
}
```

---

## 73. Merge K Sorted Lists

**Difficulty:**  
**File:** [73-merge-k-sorted-lists.md](73-merge-k-sorted-lists.md)

### Problem
You have `k` sorted linked lists. Merge them into one sorted linked list.

### Sample (Input/Output)
```text
Input: [[1,4,5],[1,3,4],[2,6]]
Output: [1,1,2,3,4,4,5,6]
```

### Procedure (what to do)
Pattern: **k-way merge using min-heap**.
- Push `(val, index, node)` for each non-empty list head.
- `index` is tie-breaker (avoids comparing nodes).
- Pop smallest, append to result, push its `next`.

### Pseudo-code
```text
Push (val, index, node) for each non-empty list head.
index is tie-breaker (avoids comparing nodes).
Pop smallest, append to result, push its next.
```

### Step-by-step data changes (example)
Pattern: **k-way merge using min-heap**.

- Push `(val, index, node)` for each non-empty list head.
- `index` is tie-breaker (avoids comparing nodes).
- Pop smallest, append to result, push its `next`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x) : val(x), next(nullptr) {}
};

ListNode* buildList(const vector<int>& values) {
    ListNode dummy(0);
    ListNode* tail = &dummy;
    for (int v : values) {
        tail->next = new ListNode(v);
        tail = tail->next;
    }
    return dummy.next;
}

vector<int> toList(ListNode* head) {
    vector<int> out;
    while (head) {
        out.push_back(head->val);
        head = head->next;
    }
    return out;
}

struct NodeCmp {
    bool operator()(const pair<int, ListNode*>& a, const pair<int, ListNode*>& b) const {
        return a.first > b.first; // min-heap by value
    }
};

class Solution {
public:
    ListNode* mergeKLists(vector<ListNode*>& lists) {
        // min-heap of (val, node)
        priority_queue<pair<int, ListNode*>, vector<pair<int, ListNode*>>, greater<pair<int, ListNode*>>> pq;
        for (ListNode* node : lists) {
            if (node) pq.push({node->val, node});
        }

        ListNode dummy(0);
        ListNode* tail = &dummy;
        while (!pq.empty()) {
            auto [val, node] = pq.top();
            pq.pop();
            tail->next = node;
            tail = node;
            if (node->next) pq.push({node->next->val, node->next});
        }
        tail->next = nullptr;
        return dummy.next;
    }
};

void printVec(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        cout << v[i];
        if (i + 1 < v.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Solution sol;

    vector<ListNode*> lists1 = {buildList({1,4,5}), buildList({1,3,4}), buildList({2,6})};
    printVec(toList(sol.mergeKLists(lists1))); // [1,1,2,3,4,4,5,6]

    vector<ListNode*> lists2 = {buildList({}), buildList({})};
    printVec(toList(sol.mergeKLists(lists2))); // []

    vector<ListNode*> lists3 = {buildList({-2,-1,-1}), buildList({}), buildList({-3})};
    printVec(toList(sol.mergeKLists(lists3))); // [-3,-2,-1,-1]

    return 0;
}
```

---

## 74. Find Median from Data Stream

**Difficulty:**  
**File:** [74-find-median-from-data-stream.md](74-find-median-from-data-stream.md)

### Problem
Design a data structure:
- `addNum(num)`: add integer from stream.
- `findMedian()`: return median of all numbers.

### Sample (Input/Output)
```text
addNum(1), addNum(2), findMedian() -> 1.5
addNum(3), findMedian() -> 2.0
```

### Procedure (what to do)
Pattern: **two heaps**.
- `low` (max-heap) stores smaller half; `high` (min-heap) stores larger half.
- Add: push to `low`, move `low.top` to `high`, if `high.size > low.size` move back.
- Median: if odd, `low.top`; if even, `(low.top + high.top)/2`.

### Pseudo-code
```text
low (max-heap) stores smaller half; high (min-heap) stores larger half.
Add: push to low, move low.top to high, if high.size > low.size move back.
Median: if odd, low.top; if even, (low.top + high.top)/2.
```

### Step-by-step data changes (example)
Pattern: **two heaps**.

- `low` (max-heap) stores smaller half; `high` (min-heap) stores larger half.
- Add: push to `low`, move `low.top` to `high`, if `high.size > low.size` move back.
- Median: if odd, `low.top`; if even, `(low.top + high.top)/2`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class MedianFinder {
public:
    MedianFinder() {}

    void addNum(int num) {
        low.push(num); // max-heap
        high.push(low.top());
        low.pop();
        if (high.size() > low.size()) {
            low.push(high.top());
            high.pop();
        }
    }

    double findMedian() {
        if (low.size() > high.size()) return (double)low.top();
        return (low.top() + high.top()) / 2.0;
    }

private:
    priority_queue<int> low;                 // max-heap
    priority_queue<int, vector<int>, greater<int>> high; // min-heap
};

int main() {
    MedianFinder mf;
    mf.addNum(1);
    mf.addNum(2);
    cout << mf.findMedian() << "\n"; // 1.5
    mf.addNum(3);
    cout << mf.findMedian() << "\n"; // 2.0
    return 0;
}
```

---

## 75. IPO

**Difficulty:**  
**File:** [75-ipo.md](75-ipo.md)

### Problem
You have initial capital `w` and can do at most `k` projects. Project `i` needs `capital[i]` and gives `profits[i]`. Each project once, profit adds to capital. Return maximum capital after at most `k` projects.

### Sample (Input/Output)
```text
Input: k=2, w=0, profits=[1,2,3], capital=[0,1,1]
Output: 4
```

### Procedure (what to do)
Pattern: **greedy + min-capital sort + max-profit heap**.
- Sort projects by required capital ascending.
- For up to k rounds: unlock all projects with `cap <= w` into max-profit heap; if empty break; `w += popped max profit`.

### Pseudo-code
```text
Sort projects by required capital ascending.
For up to k rounds: unlock all projects with cap <= w into max-profit heap; if empty break; w += popped max profit.
```

### Step-by-step data changes (example)
- Sort projects by required capital ascending.
- For up to k rounds: unlock all projects with `cap <= w` into max-profit heap; if empty break; `w += popped max profit`.

Why optimal: among affordable, max profit gives most future capital; capital never decreases.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int findMaximizedCapital(int k, int w, vector<int>& profits, vector<int>& capital) {
        int n = profits.size();
        vector<pair<int,int>> projects(n);
        for (int i = 0; i < n; ++i) projects[i] = {capital[i], profits[i]};
        sort(projects.begin(), projects.end());

        priority_queue<int> maxProfit; // max-heap
        int i = 0;
        for (int round = 0; round < k; ++round) {
            while (i < n && projects[i].first <= w) {
                maxProfit.push(projects[i].second);
                ++i;
            }
            if (maxProfit.empty()) break;
            w += maxProfit.top();
            maxProfit.pop();
        }
        return w;
    }
};

int main() {
    Solution sol;
    vector<int> p1 = {1,2,3}, c1 = {0,1,1};
    cout << sol.findMaximizedCapital(2, 0, p1, c1) << "\n"; // 4

    vector<int> p2 = {1,2,3}, c2 = {0,1,2};
    cout << sol.findMaximizedCapital(3, 0, p2, c2) << "\n"; // 6

    vector<int> p3 = {5,1}, c3 = {3,1};
    cout << sol.findMaximizedCapital(1, 2, p3, c3) << "\n"; // 3
    return 0;
}
```

---

## 76. Minimum Number of Refueling Stops

**Difficulty:**  
**File:** [76-minimum-number-of-refueling-stops.md](76-minimum-number-of-refueling-stops.md)

### Problem
You want to drive a car from start to a target distance. The car starts at position 0 with some fuel. Each unit of fuel moves the car 1 unit of distance.

### Sample (Input/Output)
```text
Input: target = 100, startFuel = 10, stations = [[10,60],[20,30],[30,30],[60,40]]
Output: 2
Explanation: Start with 10 fuel, reach station at 10. Refuel at 10 (+60), reach 60. Refuel at 60 (+40), reach 100.
```

### Procedure (what to do)
Pattern: **greedy with max-heap (priority queue)**.
1. Add a fake station `[target, 0]` as the final goal.
2. Keep `max_reach = startFuel`, `stops = 0`, and a max-heap of fuels from passed stations.
3. For each station `(pos, fuel)`:
   - While `max_reach < pos` and heap is not empty, pop largest fuel and add it to `max_reach`, `stops += 1`.
   - If `max_reach < pos`, return `-1`.
   - Push `fuel` into heap.
4. Return `stops`.

### Pseudo-code
```text
Add a fake station [target, 0] as the final goal.
Keep max_reach = startFuel, stops = 0, and a max-heap of fuels from passed stations.
For each station (pos, fuel):
While max_reach < pos and heap is not empty, pop largest fuel and add it to max_reach, stops += 1.
If max_reach < pos, return -1.
Push fuel into heap.
Return stops.
```

### Step-by-step data changes (example)
Dry run on Example 1 (`target=100, startFuel=10`):
- `max_reach=10`. Reach station 10, push 60.
- Next station 20: cannot reach (`10 < 20`), pop 60 -> `max_reach=70`, `stops=1`. Now reach 20, push 30.
- Station 30 reachable, push 30.
- Station 60 reachable, push 40.
- Target 100: `70 < 100`, pop 40 -> `max_reach=110`, `stops=2`. Reach target.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int minRefuelStops(int target, int startFuel, vector<vector<int>>& stations) {
        long long maxReach = startFuel;
        int stops = 0;
        priority_queue<int> maxHeap; // fuels from passed stations
        size_t i = 0;
        int n = (int)stations.size();

        vector<vector<int>> points = stations;
        points.push_back({target, 0});

        for (const auto& p : points) {
            int pos = p[0], fuel = p[1];
            while (maxReach < pos && !maxHeap.empty()) {
                maxReach += maxHeap.top();
                maxHeap.pop();
                ++stops;
            }
            if (maxReach < pos) return -1;
            if (pos != target) maxHeap.push(fuel);
        }
        return stops;
    }
};

int main() {
    Solution sol;

    vector<vector<int>> s1 = {{10,60},{20,30},{30,30},{60,40}};
    cout << sol.minRefuelStops(100, 10, s1) << "\n"; // 2

    vector<vector<int>> s2 = {{10,100}};
    cout << sol.minRefuelStops(100, 1, s2) << "\n"; // -1

    vector<vector<int>> s3 = {{25,25},{50,50}};
    cout << sol.minRefuelStops(100, 50, s3) << "\n"; // 1

    return 0;
}
```

---

## 77. The Skyline Problem

**Difficulty:**  
**File:** [77-the-skyline-problem.md](77-the-skyline-problem.md)

### Problem
You are given buildings as `[left, right, height]`. Each building sits on the ground (`y = 0`) on a flat city line.

### Sample (Input/Output)
```text
Input:  buildings = [[2,9,10],[3,7,15],[5,12,12],[15,20,10],[19,24,8]]
Output: [[2,10],[3,15],[7,12],[12,0],[15,10],[20,8],[24,0]]
```

### Procedure (what to do)
Pattern: **Sweep Line + Max Heap** (priority queue).
- The skyline height at any x is the tallest building still active.
- Process important x points (building starts and ends) from left to right.
- Use a max heap to quickly get current tallest height.
1. Build events: for each building add `(left, -height, right)` as start, and `(right, 0, 0)` as end marker. Negative height makes taller starts come first at same x.
2. Sort events by `x`, then by start height desc (because `-height`), then ends.
3. Use heap entries `(-height, end)`. Push a ground entry `(0, inf)`.
4. For each event x:
   - Push starts into heap.
   - Pop heap tops whose `end <= x` (they are no longer active).
   - Current height is `-heap[0].height`. If different from last output height, add `[x, current_height]`.

### Pseudo-code
```text
The skyline height at any x is the tallest building still active.
Process important x points (building starts and ends) from left to right.
Use a max heap to quickly get current tallest height.
Build events: for each building add (left, -height, right) as start, and (right, 0, 0) as end marker. Negative height...
Sort events by x, then by start height desc (because -height), then ends.
Use heap entries (-height, end). Push a ground entry (0, inf).
For each event x:
Push starts into heap.
Pop heap tops whose end <= x (they are no longer active).
Current height is -heap[0].height. If different from last output height, add [x, current_height].
```

### Step-by-step data changes (example)
Intuition:
- The skyline height at any x is the tallest building still active.
- Process important x points (building starts and ends) from left to right.
- Use a max heap to quickly get current tallest height.

Steps:
1. Build events: for each building add `(left, -height, right)` as start, and `(right, 0, 0)` as end marker. Negative height makes taller starts come first at same x.
2. Sort events by `x`, then by start height desc (because `-height`), then ends.
3. Use heap entries `(-height, end)`. Push a ground entry `(0, inf)`.
4. For each event x:
   - Push starts into heap.
   - Pop heap tops whose `end <= x` (they are no longer active).
   - Current height is `-heap[0].height`. If different from last output height, add `[x, current_height]`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<vector<int>> getSkyline(vector<vector<int>>& buildings) {
        vector<vector<int>> events;
        events.reserve(buildings.size() * 2);
        for (auto& b : buildings) {
            int left = b[0], right = b[1], height = b[2];
            events.push_back({left, -height, right}); // start
            events.push_back({right, 0, 0});          // end
        }
        sort(events.begin(), events.end());

        vector<vector<int>> result;
        // max-heap: (height, endX)
        priority_queue<pair<int, int>> heap;
        heap.push({0, INT_MAX}); // ground

        size_t i = 0;
        int n = (int)events.size();
        while (i < events.size()) {
            int x = events[i][0];

            // Process all events at same x.
            while (i < events.size() && events[i][0] == x) {
                int negH = events[i][1];
                int rightX = events[i][2];
                if (negH != 0) {
                    heap.push({-negH, rightX}); // start: push height
                }
                ++i;
            }

            // Remove buildings that ended.
            while (heap.top().second <= x) {
                heap.pop();
            }

            int currHeight = heap.top().first;
            if (result.empty() || result.back()[1] != currHeight) {
                result.push_back({x, currHeight});
            }
        }

        return result;
    }
};

void printResult(const vector<vector<int>>& res) {
    cout << "[";
    for (size_t i = 0; i < res.size(); ++i) {
        cout << "[" << res[i][0] << "," << res[i][1] << "]";
        if (i + 1 < res.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Solution sol;

    vector<vector<int>> b1 = {{2,9,10},{3,7,15},{5,12,12},{15,20,10},{19,24,8}};
    printResult(sol.getSkyline(b1));
    // [[2,10],[3,15],[7,12],[12,0],[15,10],[20,8],[24,0]]

    vector<vector<int>> b2 = {{0,2,3},{2,5,3}};
    printResult(sol.getSkyline(b2));
    // [[0,3],[5,0]]

    return 0;
}
```

---

## 78. Smallest Range Covering Elements from K Lists

**Difficulty:**  
**File:** [78-smallest-range-covering-elements-from-k-lists.md](78-smallest-range-covering-elements-from-k-lists.md)

### Problem
You have `k` sorted lists of integers. Pick one number from each list. Look at the smallest and largest among these picked numbers. That makes a range `[a, b]`.

### Sample (Input/Output)
```text
Input:  nums = [[4,10,15,24,26],[0,9,12,20],[5,18,22,30]]
Output: [20,24]
Explanation: Pick 24 from list 1, 20 from list 2, 22 from list 3. Range [20,24] is best.
```

### Procedure (what to do)
Pattern: **Min Heap + Sliding Window over merged view**.
- The range must include at least one element from every list.
- Start by taking the first (smallest) element from each list.
- Current range is `[min_among_picked, max_among_picked]`.
- To try a smaller range, we must increase the minimum. So move forward in the list that gave the minimum.
1. Push `(value, list_index, element_index)` for first element of each list into a min heap.
2. Track `current_max` as max of these first elements.
3. While heap has `k` elements:
   - Pop minimum `(val, i, j)`. Current range is `[val, current_max]`.
   - Update answer if this range is better.
   - If list `i` has next element `j+1`, push it and update `current_max`.
   - If list `i` is exhausted, stop. We can no longer include all lists.

### Pseudo-code
```text
The range must include at least one element from every list.
Start by taking the first (smallest) element from each list.
Current range is [min_among_picked, max_among_picked].
To try a smaller range, we must increase the minimum. So move forward in the list that gave the minimum.
Push (value, list_index, element_index) for first element of each list into a min heap.
Track current_max as max of these first elements.
While heap has k elements:
Pop minimum (val, i, j). Current range is [val, current_max].
Update answer if this range is better.
If list i has next element j+1, push it and update current_max.
If list i is exhausted, stop. We can no longer include all lists.
```

### Step-by-step data changes (example)
Intuition:
- The range must include at least one element from every list.
- Start by taking the first (smallest) element from each list.
- Current range is `[min_among_picked, max_among_picked]`.
- To try a smaller range, we must increase the minimum. So move forward in the list that gave the minimum.

Steps:
1. Push `(value, list_index, element_index)` for first element of each list into a min heap.
2. Track `current_max` as max of these first elements.
3. While heap has `k` elements:
   - Pop minimum `(val, i, j)`. Current range is `[val, current_max]`.
   - Update answer if this range is better.
   - If list `i` has next element `j+1`, push it and update `current_max`.
   - If list `i` is exhausted, stop. We can no longer include all lists.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<int> smallestRange(vector<vector<int>>& nums) {
        int k = (int)nums.size();
        // min-heap: (value, listIndex, elementIndex)
        using T = tuple<int, int, int>;
        priority_queue<T, vector<T>, greater<T>> minHeap;
        int currentMax = INT_MIN;

        for (int i = 0; i < k; ++i) {
            minHeap.push({nums[i][0], i, 0});
            currentMax = max(currentMax, nums[i][0]);
        }

        int bestLeft = 0, bestRight = INT_MAX;

        while ((int)minHeap.size() == k) {
            auto [val, i, j] = minHeap.top();
            minHeap.pop();

            if ((long long)currentMax - val < (long long)bestRight - bestLeft ||
                ((long long)currentMax - val == (long long)bestRight - bestLeft && val < bestLeft)) {
                bestLeft = val;
                bestRight = currentMax;
            }

            if (j + 1 == (int)nums[i].size()) break; // cannot cover this list anymore

            int nextVal = nums[i][j + 1];
            minHeap.push({nextVal, i, j + 1});
            currentMax = max(currentMax, nextVal);
        }

        return {bestLeft, bestRight};
    }
};

int main() {
    Solution sol;

    vector<vector<int>> nums1 = {{4,10,15,24,26},{0,9,12,20},{5,18,22,30}};
    auto r1 = sol.smallestRange(nums1);
    cout << "[" << r1[0] << "," << r1[1] << "]\n"; // [20,24]

    vector<vector<int>> nums2 = {{1,2,3},{1,2,3},{1,2,3}};
    auto r2 = sol.smallestRange(nums2);
    cout << "[" << r2[0] << "," << r2[1] << "]\n"; // [1,1]

    return 0;
}
```

---

## 79. Candy / Task Scheduler (Greedy)

**Difficulty:**  
**File:** [79-candy-task-scheduler.md](79-candy-task-scheduler.md)

### Problem
This file covers **two** greedy problems.

### Sample (Input/Output)
```text
Input:  ratings = [1,0,2]
Output: 5
Explanation: Candies [2,1,2]. Total 5.
```

### Procedure (what to do)
Pattern: **Left-to-right and right-to-left greedy**.
1. Create `candies = [1] * n`.
2. Left pass: if `ratings[i] > ratings[i-1]`, set `candies[i] = candies[i-1] + 1`.
3. Right pass: if `ratings[i] > ratings[i+1]`, set `candies[i] = max(candies[i], candies[i+1] + 1)`.
4. Sum candies.
Pattern: **Count frequencies / frame formula**.

### Pseudo-code
```text
Create candies = [1] * n.
Left pass: if ratings[i] > ratings[i-1], set candies[i] = candies[i-1] + 1.
Right pass: if ratings[i] > ratings[i+1], set candies[i] = max(candies[i], candies[i+1] + 1).
Sum candies.
```

### Step-by-step data changes (example)
Let `max_freq` be highest count, and `max_count` be how many tasks have this count.
Formula:
`ans = max(len(tasks), (max_freq - 1) * (n + 1) + max_count)`

Why: make `max_freq - 1` frames of size `n+1`, put one of most frequent tasks in each frame start. Last frame has `max_count` tasks. If tasks fill all gaps, answer is just total tasks.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int candy(vector<int>& ratings) {
        int n = (int)ratings.size();
        if (n == 0) return 0;
        vector<int> candies(n, 1);

        for (int i = 1; i < n; ++i) {
            if (ratings[i] > ratings[i - 1]) {
                candies[i] = candies[i - 1] + 1;
            }
        }
        for (int i = n - 2; i >= 0; --i) {
            if (ratings[i] > ratings[i + 1]) {
                candies[i] = max(candies[i], candies[i + 1] + 1);
            }
        }

        int total = 0;
        for (int c : candies) total += c;
        return total;
    }

    int leastInterval(vector<char>& tasks, int n) {
        if (n == 0) return (int)tasks.size();
        vector<int> freq(26, 0);
        for (char t : tasks) freq[t - 'A']++;

        int maxFreq = 0;
        for (int f : freq) maxFreq = max(maxFreq, f);
        int maxCount = 0;
        for (int f : freq) if (f == maxFreq) ++maxCount;

        int formula = (maxFreq - 1) * (n + 1) + maxCount;
        return max((int)tasks.size(), formula);
    }
};

int main() {
    Solution sol;

    vector<int> r1 = {1, 0, 2};
    cout << sol.candy(r1) << "\n"; // 5

    vector<int> r2 = {1, 2, 2};
    cout << sol.candy(r2) << "\n"; // 4

    vector<char> t1 = {'A','A','A','B','B','B'};
    cout << sol.leastInterval(t1, 2) << "\n"; // 8

    vector<char> t2 = {'A','A','A','B','B','B'};
    cout << sol.leastInterval(t2, 0) << "\n"; // 6

    return 0;
}
```

---

## 80. Shortest Palindrome (KMP)

**Difficulty:**  
**File:** [80-shortest-palindrome-kmp.md](80-shortest-palindrome-kmp.md)

### Problem
You are given a string `s`. You can add characters only in front of `s`.
Return the shortest palindrome you can make.

### Sample (Input/Output)
```text
Input:  s = "aacecaaa"
Output: "aaacecaaa"
Explanation: Add "a" in front to make the whole string a palindrome.
```

### Procedure (what to do)
Pattern: **KMP (Knuth-Morris-Pratt) prefix function / LPS array**.
- `lps[0]=0`, `len_pref=0`.
- For each `i` from 1:
  - while mismatch and `len_pref>0`, set `len_pref = lps[len_pref-1]`.
  - if match, `len_pref++`.
  - `lps[i]=len_pref`.

### Pseudo-code
```text
lps[0]=0, len_pref=0.
For each i from 1:
while mismatch and len_pref>0, set len_pref = lps[len_pref-1].
if match, len_pref++.
lps[i]=len_pref.
```

### Step-by-step data changes (example)
The KMP prefix value at last index of `temp` tells how much of `s` prefix matches `rev` suffix. That equals the longest palindromic prefix length of `s`.

Answer = `rev.substr(0, n - pal_prefix_len) + s`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    string shortestPalindrome(string s) {
        if (s.empty()) return s;
        string rev = s;
        reverse(rev.begin(), rev.end());
        string temp = s + "#" + rev;

        vector<int> lps = buildLPS(temp);
        int palPrefixLen = lps.back();
        string addPart = rev.substr(0, (int)s.size() - palPrefixLen);
        return addPart + s;
    }

private:
    vector<int> buildLPS(const string& pattern) {
        int m = (int)pattern.size();
        vector<int> lps(m, 0);
        int length = 0; // length of current matched prefix
        int i = 1;
        while (i < m) {
            if (pattern[i] == pattern[length]) {
                ++length;
                lps[i] = length;
                ++i;
            } else if (length != 0) {
                length = lps[length - 1];
            } else {
                lps[i] = 0;
                ++i;
            }
        }
        return lps;
    }
};

int main() {
    Solution sol;

    cout << sol.shortestPalindrome("aacecaaa") << "\n"; // aaacecaaa
    cout << sol.shortestPalindrome("abcd") << "\n";     // dcbabcd

    return 0;
}
```

---

## 81. Longest Duplicate Substring (Rolling Hash)

**Difficulty:**  
**File:** [81-longest-duplicate-substring.md](81-longest-duplicate-substring.md)

### Problem
You are given a string `s`. Find the longest substring that appears at least twice.
The two occurrences may overlap.

### Sample (Input/Output)
```text
Input:  s = "banana"
Output: "ana"
Explanation: "ana" appears at index 1 and index 3.
```

### Procedure (what to do)
Pattern: **Binary Search on answer length + Rolling Hash**.

### Pseudo-code
```text
### Why binary search?
If a duplicate substring of length L exists, then duplicates of smaller lengths also exist.
If length L does not exist, larger lengths also do not exist. This monotonic property means binary search.
### Rolling hash (clear explanation)
A rolling hash converts a string window into a number so we can compare windows quickly.
Treat string as base-B number:
H = (c1*B^(L-1) + c2*B^(L-2) + ... + cL) mod M
When window slides right by 1 (remove left char out, add right char in):
```

### Step-by-step data changes (example)
Dry run `banana`, length 3:
windows hashes for "ban","ana","nan","ana" -> "ana" seen again, duplicate exists.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    string longestDupSubstring(const string& s) {
        int n = (int)s.size();
        if (n < 2) return "";

        vector<int> nums(n);
        for (int i = 0; i < n; ++i) nums[i] = s[i] - 'a' + 1;

        const unsigned long long base = 1315423911ULL;
        vector<unsigned long long> powB(n + 1, 1);
        for (int i = 1; i <= n; ++i) powB[i] = powB[i - 1] * base;

        auto dupOfLength = [&](int L) -> int {
            if (L == 0) return 0;
            unsigned long long h = 0;
            for (int i = 0; i < L; ++i) h = h * base + nums[i];

            unordered_map<unsigned long long, vector<int>> seen;
            seen.reserve(n - L + 1);
            seen[h].push_back(0);

            for (int i = 1; i + L <= n; ++i) {
                h = h * base - (unsigned long long)nums[i - 1] * powB[L] + nums[i + L - 1];
                auto it = seen.find(h);
                if (it != seen.end()) {
                    for (int j : it->second) {
                        if (s.compare(j, L, s, i, L) == 0) return i;
                    }
                    it->second.push_back(i);
                } else {
                    seen[h].push_back(i);
                }
            }
            return -1;
        };

        int lo = 1, hi = n - 1, start = -1, bestLen = 0;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            int pos = dupOfLength(mid);
            if (pos != -1) {
                start = pos;
                bestLen = mid;
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
        return start == -1 ? string("") : s.substr(start, bestLen);
    }
};

int main() {
    Solution sol;
    cout << sol.longestDupSubstring("banana") << "\n"; // ana
    cout << sol.longestDupSubstring("abcd") << "\n";   // empty line
    return 0;
}
```

---

## 82. Longest Palindromic Substring (Manacher)

**Difficulty:**  
**File:** [82-longest-palindromic-substring-manacher.md](82-longest-palindromic-substring-manacher.md)

### Problem
You are given a string `s`. Find the longest substring that reads the same forward and backward.

### Sample (Input/Output)
```text
Input:  s = "babad"
Output: "bab"
Explanation: "aba" is also correct.
```

### Procedure (what to do)
Pattern: **Manacher's Algorithm**.
- `p[i]` = radius of palindrome centered at `i` in transformed string. Actual palindrome length in original string is `p[i]`.
- `center` and `right` = center and right boundary of the rightmost known palindrome.
1. `mirror = 2*center - i`.
2. If `i < right`, we can initialize `p[i] = min(right-i, p[mirror])` because mirror side inside current palindrome gives known info.
3. Try to expand beyond that: while `t[i+p[i]+1] == t[i-p[i]-1]`, `p[i]++`.
4. If `i + p[i] > right`, update `center=i, right=i+p[i]`.
    if i < right: p[i] = min(right-i, p[2*center-i])
    while t[i+p[i]+1] == t[i-p[i]-1]: p[i] += 1
    if i+p[i] > right: center, right = i, i+p[i]

### Pseudo-code
```text
p[i] = radius of palindrome centered at i in transformed string. Actual palindrome length in original string is p[i].
center and right = center and right boundary of the rightmost known palindrome.
mirror = 2*center - i.
If i < right, we can initialize p[i] = min(right-i, p[mirror]) because mirror side inside current palindrome gives kn...
Try to expand beyond that: while t[i+p[i]+1] == t[i-p[i]-1], p[i]++.
If i + p[i] > right, update center=i, right=i+p[i].
```

### Step-by-step data changes (example)
Dry run `"babad"` -> transformed has max radius at center for "bab" or "aba", length 3.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    string longestPalindrome(const string& s) {
        if (s.empty()) return "";

        string t = "^#";
        for (char c : s) {
            t += c;
            t += '#';
        }
        t += '$';

        int n = (int)t.size();
        vector<int> p(n, 0);
        int center = 0, right = 0;

        for (int i = 1; i < n - 1; ++i) {
            int mirror = 2 * center - i;
            if (i < right) p[i] = min(right - i, p[mirror]);

            while (t[i + p[i] + 1] == t[i - p[i] - 1]) ++p[i];

            if (i + p[i] > right) {
                center = i;
                right = i + p[i];
            }
        }

        int maxLen = 0, centerIndex = 0;
        for (int i = 1; i < n - 1; ++i) {
            if (p[i] > maxLen) {
                maxLen = p[i];
                centerIndex = i;
            }
        }

        int start = (centerIndex - maxLen - 1) / 2;
        return s.substr(start, maxLen);
    }
};

int main() {
    Solution sol;
    cout << sol.longestPalindrome("babad") << "\n"; // bab or aba
    cout << sol.longestPalindrome("cbbd") << "\n";  // bb
    return 0;
}
```

---

## 83. Word Search II (Trie)

**Difficulty:**  
**File:** [83-word-search-ii.md](83-word-search-ii.md)

### Problem
You are given an `m x n` board of letters and a list of words.
Find all words that can be formed by moving up, down, left, or right on the board.
You cannot use the same cell twice in one word.

### Sample (Input/Output)
```text
Input:
  board = [["o","a","a","n"],["e","t","a","e"],["i","h","k","r"],["i","f","l","v"]]
  words = ["oath","pea","eat","rain"]
Output: ["eat","oath"]
Explanation: "eat" and "oath" can be traced on the board by adjacent moves.
```

### Procedure (what to do)
Pattern: **Trie (prefix tree) + Backtracking DFS**.
- Trie stores all words by prefixes. Common prefixes are shared.
- DFS from board cells, but only follow a path if current prefix exists in Trie.
- This prunes many useless searches early.
1. Build Trie from `words`. Each node has children map and optional `word` when a word ends.
2. For each cell, if its char is in Trie root children, start DFS.
3. DFS: mark cell visited (e.g., set to `#`), move to Trie child, if node has `word` add to answer and clear it to avoid duplicates.
4. Explore 4 directions if next char exists in Trie.
5. Restore cell after DFS (backtrack).

### Pseudo-code
```text
build trie
for each cell: dfs(cell, trie_root)
dfs: if node.word: add; mark visited; try 4 dirs; unmark
```

### Step-by-step data changes (example)
Dry run sample 1: starting at "o" leads to "oa...th" matching "oath"; starting at "e" can find "eat".


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct TrieNode {
    array<TrieNode*, 26> children{};
    string word;
    TrieNode() { children.fill(nullptr); }
};

class Solution {
    vector<string> result;
    int rows = 0, cols = 0;

    void insert(TrieNode* root, const string& w) {
        TrieNode* node = root;
        for (char c : w) {
            int idx = c - 'a';
            if (!node->children[idx]) node->children[idx] = new TrieNode();
            node = node->children[idx];
        }
        node->word = w;
    }

    void dfs(vector<vector<char>>& board, int r, int c, TrieNode* node) {
        char ch = board[r][c];
        if (ch == '#' ) return;
        int idx = ch - 'a';
        TrieNode* nextNode = node->children[idx];
        if (!nextNode) return;

        if (!nextNode->word.empty()) {
            result.push_back(nextNode->word);
            nextNode->word.clear(); // avoid duplicates
        }

        board[r][c] = '#';
        static const int dr[4] = {1, -1, 0, 0};
        static const int dc[4] = {0, 0, 1, -1};
        for (int k = 0; k < 4; ++k) {
            int nr = r + dr[k], nc = c + dc[k];
            if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && board[nr][nc] != '#') {
                dfs(board, nr, nc, nextNode);
            }
        }
        board[r][c] = ch;

        bool hasChild = false;
        for (auto* child : nextNode->children) {
            if (child) { hasChild = true; break; }
        }
        if (!hasChild && nextNode->word.empty()) {
            delete nextNode;
            node->children[idx] = nullptr;
        }
    }

    void freeTrie(TrieNode* node) {
        if (!node) return;
        for (auto* child : node->children) freeTrie(child);
        delete node;
    }

public:
    vector<string> findWords(vector<vector<char>> board, const vector<string>& words) {
        result.clear();
        if (board.empty() || board[0].empty() || words.empty()) return result;
        rows = (int)board.size();
        cols = (int)board[0].size();

        TrieNode* root = new TrieNode();
        for (const string& w : words) insert(root, w);

        for (int r = 0; r < rows; ++r) {
            for (int c = 0; c < cols; ++c) {
                dfs(board, r, c, root);
            }
        }

        freeTrie(root);
        return result;
    }
};

int main() {
    Solution sol;
    vector<vector<char>> board1 = {
        {'o','a','a','n'},
        {'e','t','a','e'},
        {'i','h','k','r'},
        {'i','f','l','v'}
    };
    vector<string> words1 = {"oath", "pea", "eat", "rain"};
    vector<string> ans1 = sol.findWords(board1, words1);
    for (const string& w : ans1) cout << w << " ";
    cout << "\n";

    vector<vector<char>> board2 = {{'a','b'}, {'c','d'}};
    vector<string> words2 = {"abcb"};
    vector<string> ans2 = sol.findWords(board2, words2);
    cout << ans2.size() << "\n"; // 0
    return 0;
}
```

---

## 84. Maximum XOR of Two Numbers (Trie)

**Difficulty:**  
**File:** [84-maximum-xor-of-two-numbers.md](84-maximum-xor-of-two-numbers.md)

### Problem
You are given an array of non-negative integers `nums`. Pick two numbers `a` and `b` and compute `a XOR b`.
Return the maximum XOR value you can get.

### Sample (Input/Output)
```text
Input:  nums = [3,10,5,25,2,8]
Output: 28
Explanation: 5 XOR 25 = 28 is the maximum.
```

### Procedure (what to do)
Pattern: **Bit Trie (Trie over bits)**.
- XOR is 1 when bits are different. To maximize XOR, we want different bits at highest positions.
- For a number, check bits from most significant to least significant.
- Store previous numbers in a Trie by bits. For each bit, try to go to opposite branch first.

### Pseudo-code
```text
trie = empty
ans = 0
for num in nums:
    ans = max(ans, query(trie,num))
    insert(trie,num)
```

### Step-by-step data changes (example)
Dry run sample 2, numbers `[1,2,3,4]` (3-bit view):
- 1=`001`,2=`010`,3=`011`,4=`100`.
- Query 4=`100`: best opposite path gives 3=`011`, XOR=`111`=7.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct BitTrieNode {
    BitTrieNode* child[2] = {nullptr, nullptr};
};

class BitTrie {
    BitTrieNode* root;
    int maxBit;

public:
    explicit BitTrie(int maxBit_ = 31) : root(new BitTrieNode()), maxBit(maxBit_) {}

    void insert(int num) {
        BitTrieNode* node = root;
        for (int b = maxBit; b >= 0; --b) {
            int bit = (num >> b) & 1;
            if (!node->child[bit]) node->child[bit] = new BitTrieNode();
            node = node->child[bit];
        }
    }

    int maxXor(int num) const {
        BitTrieNode* node = root;
        int best = 0;
        for (int b = maxBit; b >= 0; --b) {
            int bit = (num >> b) & 1;
            int want = 1 - bit;
            if (node->child[want]) {
                best |= (1 << b);
                node = node->child[want];
            } else {
                node = node->child[bit];
            }
        }
        return best;
    }

    void freeNode(BitTrieNode* node) {
        if (!node) return;
        freeNode(node->child[0]);
        freeNode(node->child[1]);
        delete node;
    }

    ~BitTrie() { freeNode(root); }
};

class Solution {
public:
    int findMaximumXOR(const vector<int>& nums) {
        if (nums.size() < 2) return 0;
        BitTrie trie;
        int ans = 0;
        trie.insert(nums[0]);
        for (size_t i = 1; i < nums.size(); ++i) {
            ans = max(ans, trie.maxXor(nums[i]));
            trie.insert(nums[i]);
        }
        return ans;
    }
};

int main() {
    Solution sol;
    cout << sol.findMaximumXOR({3, 10, 5, 25, 2, 8}) << "\n"; // 28
    cout << sol.findMaximumXOR({1, 2, 3, 4}) << "\n";          // 7
    return 0;
}
```

---

## 85. Text Justification

**Difficulty:**  
**File:** [85-text-justification.md](85-text-justification.md)

### Problem
You are given a list of words and a number `maxWidth`.
Arrange words into lines so that each line has exactly `maxWidth` characters and is fully justified (left and right edges aligned).

### Sample (Input/Output)
```text
Input:  words = ["This","is","an","example","of","text","justification."], maxWidth = 16
Output: [
  "This    is    an",
  "example  of text",
  "justification.  "
]
Explanation: First two lines are fully justified. Last line is left-justified.
```

### Procedure (what to do)
Pattern: **Greedy packing + space distribution**.
- First decide which words go in current line.
- Then format that line according to whether it is last line / single word / normal full line.
1. Walk through words with index `i`.
2. Find `j` such that words `i..j-1` fit in `maxWidth` with at least one space between them.
3. Compute `line_len` = sum of word lengths.
4. If last line or only one word: join with single spaces, pad right with spaces.
5. Else distribute `total_spaces = maxWidth - line_len` across `gaps = j-i-1`.
   - `space_each = total_spaces // gaps`
   - `extra = total_spaces % gaps` (first `extra` gaps get +1)
6. Build line and append. Set `i = j`.

### Pseudo-code
```text
i=0
while i<n:
    take max words fitting
    if last or one word: left justify
    else: distribute spaces evenly
```

### Step-by-step data changes (example)
Dry run Example 1, line 1: words `This,is,an`, chars 8, width 16, spaces 8, gaps 2 -> 4 and 4.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<string> fullJustify(const vector<string>& words, int maxWidth) {
        vector<string> res;
        int i = 0, n = (int)words.size();

        while (i < n) {
            int lineLen = (int)words[i].size();
            int j = i + 1;
            while (j < n && lineLen + 1 + (int)words[j].size() <= maxWidth) {
                lineLen += 1 + (int)words[j].size();
                ++j;
            }

            int gaps = j - i - 1;
            bool isLastLine = (j == n);
            string line;

            if (isLastLine || gaps == 0) {
                for (int k = i; k < j; ++k) {
                    if (k > i) line += ' ';
                    line += words[k];
                }
                line += string(maxWidth - (int)line.size(), ' ');
            } else {
                int totalChars = 0;
                for (int k = i; k < j; ++k) totalChars += (int)words[k].size();
                int totalSpaces = maxWidth - totalChars;
                int spaceEach = totalSpaces / gaps;
                int extra = totalSpaces % gaps;

                for (int k = i; k < j; ++k) {
                    line += words[k];
                    if (k < j - 1) {
                        int spaces = spaceEach + (k - i < extra ? 1 : 0);
                        line += string(spaces, ' ');
                    }
                }
            }

            res.push_back(line);
            i = j;
        }

        return res;
    }
};

int main() {
    Solution sol;
    vector<string> words1 = {"This", "is", "an", "example", "of", "text", "justification."};
    vector<string> words2 = {"What", "must", "be", "acknowledgment", "shall", "be"};

    for (const string& line : sol.fullJustify(words1, 16)) {
        cout << '"' << line << "\"\n";
    }
    cout << "---\n";
    for (const string& line : sol.fullJustify(words2, 16)) {
        cout << '"' << line << "\"\n";
    }
    return 0;
}
```

---

## 86. Sum of Scores of Built Strings (Z-algorithm)

**Difficulty:**  
**File:** [86-sum-of-scores-of-built-strings-z-algorithm.md](86-sum-of-scores-of-built-strings-z-algorithm.md)

### Problem
You build a string `s` of length `n` by adding characters one by one to the front.
Let `s_i` be the string after `i` steps. The final string is `s_n = s`.

### Sample (Input/Output)
```text
Input:  s = "babab"
Output: 9
Explanation: Scores for suffixes "babab","abab","bab","ab","b" are 5,0,3,0,1. Sum = 9.
```

### Procedure (what to do)
Pattern: **Z-algorithm**.
- Maintain a window `[l, r]` which is the interval with maximum `r` such that `s[l..r]` matches prefix `s[0..r-l]`.
- For current `i`:
  - if `i > r`: set `l=r=i`, expand while chars match, set `z[i]=r-l+1`.
  - else: `k=i-l`. If `z[k] < r-i+1`, `z[i]=z[k]`. Otherwise set `l=i` and expand from `r+1`.
- `r` never goes backward, so total O(n).

### Pseudo-code
```text
Maintain a window [l, r] which is the interval with maximum r such that s[l..r] matches prefix s[0..r-l].
For current i:
if i > r: set l=r=i, expand while chars match, set z[i]=r-l+1.
else: k=i-l. If z[k] < r-i+1, z[i]=z[k]. Otherwise set l=i and expand from r+1.
r never goes backward, so total O(n).
```

### Step-by-step data changes (example)
Dry run `babab`:
`z = [0,0,3,0,1]`, sum with n=5 gives `5+0+3+0+1=9`.

### Reusable Z template


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<int> zArray(const string& s) {
        int n = (int)s.size();
        vector<int> z(n, 0);
        int l = 0, r = 0;
        for (int i = 1; i < n; ++i) {
            if (i <= r) z[i] = min(r - i + 1, z[i - l]);
            while (i + z[i] < n && s[z[i]] == s[i + z[i]]) ++z[i];
            if (i + z[i] - 1 > r) {
                l = i;
                r = i + z[i] - 1;
            }
        }
        return z;
    }

    long long sumScores(const string& s) {
        int n = (int)s.size();
        vector<int> z = zArray(s);
        long long ans = n;
        for (int i = 1; i < n; ++i) ans += z[i];
        return ans;
    }
};

int main() {
    Solution sol;
    cout << sol.sumScores("babab") << "\n";     // 9
    cout << sol.sumScores("azbazbzaz") << "\n"; // 14
    return 0;
}
```

---

## 87. Sum of Subarray Minimums

**Difficulty:**  
**File:** [87-sum-of-subarray-minimums.md](87-sum-of-subarray-minimums.md)

### Problem
You get an array of integers. Look at every continuous subarray. For each subarray, take its minimum value. Add all those minimums together. Return the total.

### Sample (Input/Output)
```text
Input:  arr = [3, 1, 2]
Output: 9
Explanation: The six subarray minimums are 3, 1, 1, 1, 1, 2 and they add to 9.
```

### Procedure (what to do)
Pattern: **monotonic stack + contribution**.
- For `arr[i]`, find `prev[i]`: the nearest index on the left with value `<= arr[i]`.
- Find `next[i]`: the nearest index on the right with value `< arr[i]`.
- Then `arr[i]` is the chosen minimum for every subarray that starts in `(prev[i], i]` and ends in `[i, next[i])`.
- Count = `(i - prev[i]) * (next[i] - i)`.
- Contribution = `arr[i] * count`.
- Left to right: keep a stack of indices with increasing values. While `arr[stack[-1]] > arr[i]`, pop. The new top is `prev[i]`.
- Right to left: while `arr[stack[-1]] >= arr[i]`, pop. The new top is `next[i]`.

### Pseudo-code
```text
For arr[i], find prev[i]: the nearest index on the left with value <= arr[i].
Find next[i]: the nearest index on the right with value < arr[i].
Then arr[i] is the chosen minimum for every subarray that starts in (prev[i], i] and ends in [i, next[i]).
Count = (i - prev[i]) * (next[i] - i).
Contribution = arr[i] * count.
Left to right: keep a stack of indices with increasing values. While arr[stack[-1]] > arr[i], pop. The new top is pre...
Right to left: while arr[stack[-1]] >= arr[i], pop. The new top is next[i].
```

### Step-by-step data changes (example)
Dry run on `[3, 1, 2]`:

| i | arr[i] | prev[i] | next[i] | count | contribution |
|---|--------|---------|---------|-------|--------------|
| 0 | 3 | -1 | 1 | (0+1)*(1-0)=1 | 3 |
| 1 | 1 | -1 | 3 | (1+1)*(3-1)=4 | 4 |
| 2 | 2 | 1 | 3 | (2-1)*(3-2)=1 | 2 |

Total = 3 + 4 + 2 = 9.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    long long sumSubarrayMins(const vector<int>& arr) {
        int n = (int)arr.size();
        if (n == 0) return 0;

        vector<int> prev(n, -1), next(n, n);
        vector<int> st;

        for (int i = 0; i < n; ++i) {
            while (!st.empty() && arr[st.back()] > arr[i]) st.pop_back();
            prev[i] = st.empty() ? -1 : st.back();
            st.push_back(i);
        }

        st.clear();
        for (int i = n - 1; i >= 0; --i) {
            while (!st.empty() && arr[st.back()] >= arr[i]) st.pop_back();
            next[i] = st.empty() ? n : st.back();
            st.push_back(i);
        }

        long long total = 0;
        for (int i = 0; i < n; ++i) {
            long long count = (long long)(i - prev[i]) * (next[i] - i);
            total += (long long)arr[i] * count;
        }
        return total;
    }
};

int main() {
    Solution sol;
    cout << sol.sumSubarrayMins({3, 1, 2}) << "\n";    // 9
    cout << sol.sumSubarrayMins({1, 2, 3, 4}) << "\n"; // 20
    cout << sol.sumSubarrayMins({1, 1, 1}) << "\n";    // 6
    return 0;
}
```

---

## 88. Basic Calculator II / III

**Difficulty:**  
**File:** [88-basic-calculator-ii-iii.md](88-basic-calculator-ii-iii.md)

### Problem
You get a string with numbers, spaces, and operators. Return the value of the expression.

### Sample (Input/Output)
```text
Input:  "3+2*2"
Output: 7
Explanation: 3 + (2*2) = 7.
```

### Procedure (what to do)
Pattern: **operator stack by value**.
- Keep `result_stack`, the current number `num`, and the last operator `op`.
- When a new operator or the end is reached:
  - `+`: push `num`.
  - `-`: push `-num`.
  - `*`: multiply the top by `num`.
  - `/`: replace the top by `truncated_divide(top, num)`.
- At the end, sum the stack.
- Why it works: `+` and `-` become separate signed terms. `*` and `/` only change the term directly before them, so precedence is respected in one pass.

### Pseudo-code
```text
Keep result_stack, the current number num, and the last operator op.
When a new operator or the end is reached:
+: push num.
-: push -num.
*: multiply the top by num.
/: replace the top by truncated_divide(top, num).
At the end, sum the stack.
Why it works: + and - become separate signed terms. * and / only change the term directly before them, so precedence ...
```

### Step-by-step data changes (example)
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


### C++ Code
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

---

## 89. 132 Pattern

**Difficulty:**  
**File:** [89-132-pattern.md](89-132-pattern.md)

### Problem
Given an array `nums`, find three indices `i < j < k` such that `nums[i] < nums[k] < nums[j]`. The values must follow the shape small, large, medium, hence the name 132.

### Sample (Input/Output)
```text
Input:  nums = [3, 1, 4, 2]
Output: true
Explanation: indices (1, 2, 3) give values 1, 4, 2 and 1 < 2 < 4.
```

### Procedure (what to do)
Pattern: **monotonic decreasing stack, scanned right to left**.
- Set `third` to minus infinity. Keep an empty stack.
- Walk `value = nums[i]` from the last index down to 0:
  - If `value < third`: a valid `nums[j]` was already found to the left of the popped `k`, and the current `value` can be `nums[i]`. Return `true`.
  - While the stack is not empty and `stack.back() < value`: the popped value is smaller than `value`, so it can be `nums[k]` while `value` becomes a new `nums[j]` on its left. Set `third` to the popped value.
  - Push `value` as a new candidate for `nums[j]`.
- If the scan ends, return `false`.

### Pseudo-code
```text
Set third to minus infinity. Keep an empty stack.
Walk value = nums[i] from the last index down to 0:
If value < third: a valid nums[j] was already found to the left of the popped k, and the current value can be nums[i]...
While the stack is not empty and stack.back() < value: the popped value is smaller than value, so it can be nums[k] w...
Push value as a new candidate for nums[j].
If the scan ends, return false.
```

### Step-by-step data changes (example)
Dry run on `[3, 1, 4, 2]`:

| Step | value | Stack before | Action | third | Found? |
|------|-------|--------------|--------|-------|--------|
| i=3 | 2 | [] | push 2 | -inf | no |
| i=2 | 4 | [2] | pop 2, push 4 | 2 | no |
| i=1 | 1 | [4] | 1 < 2 | 2 | yes |

The triple is `i=1` (value 1), `j=2` (value 4), `k=3` (value 2).


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    bool find132pattern(const vector<int>& nums) {
        long long third = LLONG_MIN;
        vector<int> st;
        for (int i = (int)nums.size() - 1; i >= 0; --i) {
            long long value = nums[i];
            if (value < third) return true;
            while (!st.empty() && st.back() < value) {
                third = st.back();
                st.pop_back();
            }
            st.push_back((int)value);
        }
        return false;
    }
};

int main() {
    Solution sol;
    cout << boolalpha;
    cout << sol.find132pattern({3, 1, 4, 2}) << "\n";      // true
    cout << sol.find132pattern({1, 2, 3, 4}) << "\n";      // false
    cout << sol.find132pattern({3, 5, 0, 3, 4}) << "\n";   // true
    cout << sol.find132pattern({1, 0, 1, -4, -3}) << "\n"; // false
    return 0;
}
```

---

## 90. N-Queens

**Difficulty:**  
**File:** [90-n-queens.md](90-n-queens.md)

### Problem
Place `n` queens on an `n x n` chessboard so that no two queens attack each other. A queen attacks along its row, column, and both diagonals. Return every distinct board arrangement.

### Sample (Input/Output)
```text
Input:  n = 4
Output: [".Q..","...Q","Q...","..Q."], ["..Q.","Q...","...Q",".Q.."]
Explanation: These are the only two ways to place 4 non-attacking queens.
```

### Procedure (what to do)
Pattern: **backtracking with conflict sets**.
- Place queens row by row. By construction, no two queens share a row.
- Keep three sets:
  - `columns`: used column numbers.
  - `diag1`: values of `row - column`. Equal values mean the same down-right diagonal.
  - `diag2`: values of `row + column`. Equal values mean the same down-left diagonal.
- For the current row `row`, try each column `col` from 0 to `n - 1`.
- Skip the column if `col` is in `columns` or `row - col` in `diag1` or `row + col` in `diag2`.
- Otherwise place `Q`, add the three keys, and recurse to `row + 1`.
- When `row == n`, copy the board into the answer list.
- Remove the keys and clear the square before trying the next column.

### Pseudo-code
```text
Place queens row by row. By construction, no two queens share a row.
Keep three sets:
columns: used column numbers.
diag1: values of row - column. Equal values mean the same down-right diagonal.
diag2: values of row + column. Equal values mean the same down-left diagonal.
For the current row row, try each column col from 0 to n - 1.
Skip the column if col is in columns or row - col in diag1 or row + col in diag2.
Otherwise place Q, add the three keys, and recurse to row + 1.
When row == n, copy the board into the answer list.
Remove the keys and clear the square before trying the next column.
```

### Step-by-step data changes (example)
Dry run idea for `n = 4`:

| Row | Try | Result |
|-----|-----|--------|
| 0 | col 0 | row 1 then fails for all columns, so backtrack |
| 0 | col 1 | succeeds with columns 1, 3, 0, 2 |
| 0 | col 2 | succeeds with columns 2, 0, 3, 1 |
| 0 | col 3 | fails and backtracks |


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
    vector<vector<string>> answers;
    vector<string> board;
    vector<bool> cols, diag1, diag2;
    int n = 0;

    void backtrack(int row) {
        if (row == n) {
            answers.push_back(board);
            return;
        }
        for (int col = 0; col < n; ++col) {
            int d1 = row - col + n - 1;
            int d2 = row + col;
            if (cols[col] || diag1[d1] || diag2[d2]) continue;

            board[row][col] = 'Q';
            cols[col] = diag1[d1] = diag2[d2] = true;

            backtrack(row + 1);

            board[row][col] = '.';
            cols[col] = diag1[d1] = diag2[d2] = false;
        }
    }

public:
    vector<vector<string>> solveNQueens(int n_) {
        n = n_;
        answers.clear();
        board.assign(n, string(n, '.'));
        cols.assign(n, false);
        diag1.assign(2 * n - 1, false);
        diag2.assign(2 * n - 1, false);
        if (n <= 0) return answers;
        backtrack(0);
        return answers;
    }
};

int main() {
    Solution sol;
    auto boards = sol.solveNQueens(4);
    for (const auto& b : boards) {
        for (const string& row : b) cout << row << " ";
        cout << "\n";
    }
    cout << sol.solveNQueens(5).size() << "\n"; // 10
    return 0;
}
```

---

## 91. Sudoku Solver

**Difficulty:**  
**File:** [91-sudoku-solver.md](91-sudoku-solver.md)

### Problem
You get a partially filled 9x9 Sudoku board. Empty cells are written as `'.'`. Fill every empty cell with a digit from `'1'` to `'9'` so that:

### Sample (Input/Output)
```text
Input:
[["5","3",".",".","7",".",".",".","."],
 ["6",".",".","1","9","5",".",".","."],
 [".","9","8",".",".",".",".","6","."],
 ["8",".",".",".","6",".",".",".","3"],
 ["4",".",".","8",".","3",".",".","1"],
 ["7",".",".",".","2",".",".",".","6"],
 [".","6",".",".",".",".","2","8","."],
 [".",".",".","4","1","9",".",".","5"],
 [".",".",".",".","8",".",".","7","9"]]

Output:
["534678912",
 "672195348",
 "198342567",
 "859761423",
 "426853791",
 "713924856",
 "961537284",
 "287419635",
 "345286179"]
Explanation: Every row, column, and box contains the digits 1 to 9 exactly once.
```

### Procedure (what to do)
Pattern: **backtracking with row, column, and box sets**.
- First scan the board and store:
  - `rows[r]`: digits already used in row `r`.
  - `cols[c]`: digits already used in column `c`.
  - `boxes[b]`: digits already used in box `b`, where `b = (r / 3) * 3 + (c / 3)`.
  - A list `empties` of all `(row, col)` cells that contain `'.'`.
- If the same digit appears twice in a row, column, or box, the input is invalid.
- Define `backtrack(k)` to fill the `k`-th empty cell and onward.
  - If `k == empties.size()`, the board is complete. Return `true`.
  - Choose the empty cell with the fewest allowed digits (MRV heuristic). This makes dead ends appear faster.
  - For each allowed digit, place it, add it to the three sets, and recurse.
  - If recursion succeeds, keep the digit. Otherwise remove it and try the next digit.
  - If no digit works, return `false` so the previous cell changes its choice.
- Return the solved board.

### Pseudo-code
```text
First scan the board and store:
rows[r]: digits already used in row r.
cols[c]: digits already used in column c.
boxes[b]: digits already used in box b, where b = (r / 3) * 3 + (c / 3).
A list empties of all (row, col) cells that contain '.'.
If the same digit appears twice in a row, column, or box, the input is invalid.
Define backtrack(k) to fill the k-th empty cell and onward.
If k == empties.size(), the board is complete. Return true.
Choose the empty cell with the fewest allowed digits (MRV heuristic). This makes dead ends appear faster.
For each allowed digit, place it, add it to the three sets, and recurse.
If recursion succeeds, keep the digit. Otherwise remove it and try the next digit.
If no digit works, return false so the previous cell changes its choice.
```

### Step-by-step data changes (example)
- First scan the board and store:
  - `rows[r]`: digits already used in row `r`.
  - `cols[c]`: digits already used in column `c`.
  - `boxes[b]`: digits already used in box `b`, where `b = (r / 3) * 3 + (c / 3)`.
  - A list `empties` of all `(row, col)` cells that contain `'.'`.
- If the same digit appears twice in a row, column, or box, the input is invalid.
- Define `backtrack(k)` to fill the `k`-th empty cell and onward.
  - If `k == empties.size()`, the board is complete. Return `true`.
  - Choose the empty cell with the fewest allowed digits (MRV heuristic). This makes dead ends appear faster.
  - For each allowed digit, place it, add it to the three sets, and recurse.
  - If recursion succeeds, keep the digit. Otherwise remove it and try the next digit.
  - If no digit works, return `false` so the previous cell changes its choice.
- Return the solved board.

Why it works: the sets guarantee that a placed digit never repeats in its row, column, or box. Backtracking explores choices in a depth-first way and undoes bad ones. Choosing the most constrained cell first greatly reduces the search.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
    array<array<bool, 10>, 9> rows{}, cols{}, boxes{};
    vector<pair<int, int>> empties;

    static int boxIndex(int r, int c) { return (r / 3) * 3 + (c / 3); }

    bool backtrack(vector<vector<char>>& board, int k) {
        if (k == (int)empties.size()) return true;

        int best = k;
        vector<int> bestOptions;
        for (int i = k; i < (int)empties.size(); ++i) {
            auto [r, c] = empties[i];
            int b = boxIndex(r, c);
            vector<int> options;
            for (int d = 1; d <= 9; ++d) {
                if (!rows[r][d] && !cols[c][d] && !boxes[b][d]) options.push_back(d);
            }
            if (i == k || options.size() < bestOptions.size()) {
                best = i;
                bestOptions = options;
                if (options.empty()) return false;
                if (options.size() == 1) break;
            }
        }

        swap(empties[k], empties[best]);
        auto [r, c] = empties[k];
        int b = boxIndex(r, c);

        for (int d : bestOptions) {
            board[r][c] = char('0' + d);
            rows[r][d] = cols[c][d] = boxes[b][d] = true;

            if (backtrack(board, k + 1)) return true;

            board[r][c] = '.';
            rows[r][d] = cols[c][d] = boxes[b][d] = false;
        }

        swap(empties[k], empties[best]);
        return false;
    }

public:
    bool solveSudoku(vector<vector<char>>& board) {
        for (auto& r : rows) r.fill(false);
        for (auto& c : cols) c.fill(false);
        for (auto& b : boxes) b.fill(false);
        empties.clear();

        for (int r = 0; r < 9; ++r) {
            for (int c = 0; c < 9; ++c) {
                char v = board[r][c];
                if (v == '.') {
                    empties.push_back({r, c});
                    continue;
                }
                int d = v - '0';
                int b = boxIndex(r, c);
                if (rows[r][d] || cols[c][d] || boxes[b][d]) return false;
                rows[r][d] = cols[c][d] = boxes[b][d] = true;
            }
        }
        return backtrack(board, 0);
    }
};

int main() {
    Solution sol;
    vector<vector<char>> board = {
        {'5','3','.','.','7','.','.','.','.'},
        {'6','.','.','1','9','5','.','.','.'},
        {'.','9','8','.','.','.','.','6','.'},
        {'8','.','.','.','6','.','.','.','3'},
        {'4','.','.','8','.','3','.','.','1'},
        {'7','.','.','.','2','.','.','.','6'},
        {'.','6','.','.','.','.','2','8','.'},
        {'.','.','.','4','1','9','.','.','5'},
        {'.','.','.','.','8','.','.','7','9'}
    };

    if (sol.solveSudoku(board)) {
        for (const auto& row : board) {
            for (char c : row) cout << c;
            cout << "\n";
        }
    } else {
        cout << "No solution\n";
    }
    return 0;
}
```

---

## 92. Expression Add Operators

**Difficulty:**  
**File:** [92-expression-add-operators.md](92-expression-add-operators.md)

### Problem
You get a string `num` made of digits and an integer `target`. Put `+`, `-`, or `*` between some digits (not between every digit necessarily, because you may join digits into a bigger number) so that the expression equals `target`. Return all valid expressions.

### Sample (Input/Output)
```text
Input:  num = "123", target = 6
Output: ["1+2+3", "1*2*3"]
Explanation: 1+2+3 = 6 and 1*2*3 = 6.
```

### Procedure (what to do)
Pattern: **DFS backtracking with running value and last term**.
- Build the expression from left to right. At position `pos`, choose the end of the next number, so the number is `num[pos:end]`.
- If the number has more than one digit and starts with `'0'`, stop extending it, because any longer number would have a leading zero.
- The first number becomes the starting value and the starting `last` term.
- For a later number `x`:
  - `+`: new value = `value + x`, new `last` = `x`.
  - `-`: new value = `value - x`, new `last` = `-x`.
  - `*`: multiplication must bind to the previous term. Undo the previous term and add the multiplied term:
    - new value = `value - last + last * x`
    - new `last` = `last * x`
- When `pos == num.size()`, add the expression to the answer if `value == target`.
- Return all answers.

### Pseudo-code
```text
Build the expression from left to right. At position pos, choose the end of the next number, so the number is num[pos...
If the number has more than one digit and starts with '0', stop extending it, because any longer number would have a ...
The first number becomes the starting value and the starting last term.
For a later number x:
+: new value = value + x, new last = x.
-: new value = value - x, new last = -x.
*: multiplication must bind to the previous term. Undo the previous term and add the multiplied term:
new value = value - last + last * x
new last = last * x
When pos == num.size(), add the expression to the answer if value == target.
Return all answers.
```

### Step-by-step data changes (example)
- Build the expression from left to right. At position `pos`, choose the end of the next number, so the number is `num[pos:end]`.
- If the number has more than one digit and starts with `'0'`, stop extending it, because any longer number would have a leading zero.
- The first number becomes the starting value and the starting `last` term.
- For a later number `x`:
  - `+`: new value = `value + x`, new `last` = `x`.
  - `-`: new value = `value - x`, new `last` = `-x`.
  - `*`: multiplication must bind to the previous term. Undo the previous term and add the multiplied term:
    - new value = `value - last + last * x`
    - new `last` = `last * x`
- When `pos == num.size()`, add the expression to the answer if `value == target`.
- Return all answers.

Why it works: `last` is the value of the most recent term as it currently contributes. For `2+3*2`, after `2+3`, value is 5 and last is 3. Applying `*2` gives `5 - 3 + 3*2 = 8`, which correctly treats `3*2` as one term.


### C++ Code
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

---

## 93. Partition to K Equal Sum Subsets

**Difficulty:**  
**File:** [93-partition-to-k-equal-sum-subsets.md](93-partition-to-k-equal-sum-subsets.md)

### Problem
You get an array of positive integers and an integer `k`. Can you split all numbers into exactly `k` groups so that every group has the same sum? Each number must be used exactly once; you may not cut a number.

### Sample (Input/Output)
```text
Input:  nums = [4, 3, 2, 3, 5, 2, 1], k = 4
Output: true
Explanation: (5), (1,4), (2,3), (2,3) are four groups, each summing to 5.
```

### Procedure (what to do)
Pattern: **backtracking with k buckets and symmetry pruning**.
- Compute `total = sum(nums)`. If `k <= 0`, `k > n`, or `total % k != 0`, return `false`.
- Set `target = total / k`. If any number is greater than `target`, return `false`.
- Sort `nums` in descending order. Large numbers are harder to place, so placing them first finds conflicts earlier.
- Keep an array `buckets` of length `k`, all starting at 0.
- Define `dfs(i)` to place `nums[i]` and all later numbers.
  - If `i == n`, every number is placed, so return `true`.
  - For each bucket `b`:
    - Skip the bucket if adding `nums[i]` would exceed `target`.
    - Skip the bucket if its current sum was already tried in this loop. Two empty or equal buckets are interchangeable.
    - Add the number to bucket `b` and recurse.
    - If recursion succeeds, return `true`.
    - Undo the addition.
    - If the bucket was empty before adding and the attempt failed, break. Putting this number into any other empty bucket would be the same situation.
  - Return `false`.

### Pseudo-code
```text
Compute total = sum(nums). If k <= 0, k > n, or total % k != 0, return false.
Set target = total / k. If any number is greater than target, return false.
Sort nums in descending order. Large numbers are harder to place, so placing them first finds conflicts earlier.
Keep an array buckets of length k, all starting at 0.
Define dfs(i) to place nums[i] and all later numbers.
If i == n, every number is placed, so return true.
For each bucket b:
Skip the bucket if adding nums[i] would exceed target.
Skip the bucket if its current sum was already tried in this loop. Two empty or equal buckets are interchangeable.
Add the number to bucket b and recurse.
If recursion succeeds, return true.
Undo the addition.
```

### Step-by-step data changes (example)
- Compute `total = sum(nums)`. If `k <= 0`, `k > n`, or `total % k != 0`, return `false`.
- Set `target = total / k`. If any number is greater than `target`, return `false`.
- Sort `nums` in descending order. Large numbers are harder to place, so placing them first finds conflicts earlier.
- Keep an array `buckets` of length `k`, all starting at 0.
- Define `dfs(i)` to place `nums[i]` and all later numbers.
  - If `i == n`, every number is placed, so return `true`.
  - For each bucket `b`:
    - Skip the bucket if adding `nums[i]` would exceed `target`.
    - Skip the bucket if its current sum was already tried in this loop. Two empty or equal buckets are interchangeable.
    - Add the number to bucket `b` and recurse.
    - If recursion succeeds, return `true`.
    - Undo the addition.
    - If the bucket was empty before adding and the attempt failed, break. Putting this number into any other empty bucket would be the same situation.
  - Return `false`.

Why it works: the target sum is forced by the total. The symmetry rule removes duplicate states where buckets are merely renamed. The "failed in an empty bucket, stop" rule is safe because all empty buckets are equivalent.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
    vector<int> nums;
    vector<int> buckets;
    int target = 0;

    bool dfs(int index) {
        if (index == (int)nums.size()) return true;

        int value = nums[index];
        unordered_set<int> tried;
        for (int b = 0; b < (int)buckets.size(); ++b) {
            if (buckets[b] + value > target) continue;
            if (tried.count(buckets[b])) continue;
            tried.insert(buckets[b]);

            buckets[b] += value;
            if (dfs(index + 1)) return true;
            buckets[b] -= value;

            if (buckets[b] == 0) break;
        }
        return false;
    }

public:
    bool canPartitionKSubsets(vector<int> nums_, int k) {
        nums = std::move(nums_);
        int total = accumulate(nums.begin(), nums.end(), 0);
        if (k <= 0 || k > (int)nums.size() || total % k != 0) return false;

        target = total / k;
        sort(nums.begin(), nums.end(), greater<int>());
        if (nums[0] > target) return false;

        buckets.assign(k, 0);
        return dfs(0);
    }
};

int main() {
    Solution sol;
    cout << boolalpha;
    cout << sol.canPartitionKSubsets({4, 3, 2, 3, 5, 2, 1}, 4) << "\n"; // true
    cout << sol.canPartitionKSubsets({1, 2, 3, 4}, 3) << "\n";           // false
    cout << sol.canPartitionKSubsets({1, 1, 1, 1}, 2) << "\n";           // true
    cout << sol.canPartitionKSubsets({2, 2, 2, 2, 3, 4, 5}, 4) << "\n";  // false
    return 0;
}
```

---

## 94. Single Number II / III

**Difficulty:**  
**File:** [94-single-number-ii-iii.md](94-single-number-ii-iii.md)

### Problem
Single Number II: every number appears exactly three times except one number, which appears once. Find that single number.

### Sample (Input/Output)
```text
Input:  nums = [2, 2, 3, 2]
Output: 3
Explanation: 2 appears three times and 3 appears once.
```

### Procedure (what to do)
Pattern: **bitwise counting**.
- For each bit position from 0 to 31, count how many numbers have that bit set.
- If a bit appears a multiple of 3 times, those occurrences cancel for the tripled numbers. If the single number has that bit set, the count leaves remainder 1.
- Set that bit in the answer when `count % 3 == 1`.
- After all bits, convert the 32-bit result back to a signed integer by interpreting bit 31 as the sign bit.

### Pseudo-code
```text
For each bit position from 0 to 31, count how many numbers have that bit set.
If a bit appears a multiple of 3 times, those occurrences cancel for the tripled numbers. If the single number has th...
Set that bit in the answer when count % 3 == 1.
After all bits, convert the 32-bit result back to a signed integer by interpreting bit 31 as the sign bit.
```

### Step-by-step data changes (example)
Dry run on `[2, 2, 3, 2]`:

| Bit | Binary contribution | Count | Count % 3 |
|-----|---------------------|-------|-----------|
| 0 | 3 has bit 0 | 1 | 1 |
| 1 | 2,2,2 have bit 1 | 3 | 0 |

Answer bit 0 is set, so the answer is 3.

### Single Number III: XOR and lowest set bit

Pattern: **XOR grouping**.

- XOR all numbers. Pairs cancel because `x ^ x = 0`. The result `xor_all` is `a ^ b`, where `a` and `b` are the two unique numbers.
- Since `a != b`, `xor_all` is non-zero. Find its lowest set bit with `diff = xor_all & -xor_all` (use 64-bit for safety with INT_MIN).
- This bit is 1 in exactly one of `a` and `b`.
- Split all numbers into two groups: those with `diff` set and those without it.
- XOR each group separately. Each group contains one unique number and pairs that cancel, so the two XOR results are `a` and `b`.

Dry run on `[1, 2, 1, 3, 2, 5]`:

- XOR all: `1^2^1^3^2^5 = 3^5 = 6` (binary 110).
- Lowest set bit: `6 & -6 = 2` (binary 010).
- Group with bit 1 set: `2, 3, 2`; XOR gives 3.
- Group with bit 1 clear: `1, 1, 5`; XOR gives 5.
- Answer `[3, 5]`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int singleNumberII(const vector<int>& nums) {
        unsigned int answer = 0;
        for (int bit = 0; bit < 32; ++bit) {
            int count = 0;
            for (int value : nums) {
                unsigned int u = static_cast<unsigned int>(value);
                if ((u >> bit) & 1U) ++count;
            }
            if (count % 3 == 1) answer |= (1U << bit);
        }
        return static_cast<int>(answer);
    }

    vector<int> singleNumberIII(const vector<int>& nums) {
        long long xorAll = 0;
        for (int value : nums) xorAll ^= value;

        long long diff = xorAll & -xorAll; // lowest set bit
        int first = 0, second = 0;
        for (int value : nums) {
            if ((static_cast<long long>(value) & diff) != 0) first ^= value;
            else second ^= value;
        }
        return {first, second};
    }
};

int main() {
    Solution sol;

    cout << "Single Number II:\n";
    cout << sol.singleNumberII({2, 2, 3, 2}) << "\n";           // 3
    cout << sol.singleNumberII({0, 1, 0, 1, 0, 1, 99}) << "\n"; // 99
    cout << sol.singleNumberII({-1, -1, -1, -2}) << "\n";        // -2

    cout << "Single Number III:\n";
    vector<int> ans1 = sol.singleNumberIII({1, 2, 1, 3, 2, 5});
    cout << ans1[0] << " " << ans1[1] << "\n"; // 3 5 (order may vary)
    vector<int> ans2 = sol.singleNumberIII({0, 1});
    cout << ans2[0] << " " << ans2[1] << "\n"; // 0 1 (order may vary)

    return 0;
}
```

---

## 95. Kth Permutation Sequence

**Difficulty:**  
**File:** [95-kth-permutation-sequence.md](95-kth-permutation-sequence.md)

### Problem
You are given two integers `n` and `k`.
- The numbers `1, 2, ..., n` can be arranged in many different orders. Each order is a permutation.
- If we list all permutations in sorted (lexicographic, dictionary) order, we get a sequence.

### Sample (Input/Output)
```text
Input: n = 3, k = 3
Output: "213"
```

### Procedure (what to do)
- count how many complete blocks fit before `k`
- pick that unused number
- remove it from available numbers
- reduce `k` to the position inside that block
    idx = k / fact
    ans.append(nums.remove(idx))
    if i > 0:
        k = k % fact
        fact = fact / i

### Step-by-step data changes (example)
Dry run (n = 3, k = 3)
Available numbers: `[1,2,3]`, `k = 2` (0-based), `fact = 2! = 2`.

| Step | fact = (remaining-1)! | index = k / fact | pick | remaining nums | k = k % fact |
|---|---:|---:|---:|---|---:|
| 1 | 2 | 1 | 2 | [1,3] | 0 |
| 2 | 1 | 0 | 1 | [3] | 0 |
| 3 | 1 | 0 | 3 | [] | 0 |

Answer: `"213"`.

### Pseudo-code


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    string getPermutation(int n, int k) {
        vector<int> numbers;
        numbers.reserve(n);
        for (int i = 1; i <= n; ++i) numbers.push_back(i);

        vector<int> fact(n, 1);
        for (int i = 1; i < n; ++i) fact[i] = fact[i - 1] * i;

        k -= 1; // 0-based
        string result;
        result.reserve(n);

        for (int remaining = n - 1; remaining >= 0; --remaining) {
            int f = fact[remaining];
            int index = k / f;
            result.push_back(char('0' + numbers[index]));
            numbers.erase(numbers.begin() + index);
            k %= f;
        }

        return result;
    }
};

int main() {
    Solution sol;
    cout << sol.getPermutation(3, 3) << "\n"; // 213
    cout << sol.getPermutation(4, 9) << "\n"; // 2314
    cout << sol.getPermutation(3, 1) << "\n"; // 123
    return 0;
}
```

---

## 96. nCr mod p (modular inverse)

**Difficulty:**  
**File:** [96-ncr-mod-p.md](96-ncr-mod-p.md)

### Problem
You are given integers `n`, `r`, and a prime number `p`.
- `nCr` means the number of ways to choose `r` items from `n` items when order does not matter.
- Formula: `nCr = n! / (r! * (n-r)!)`.

### Sample (Input/Output)
```text
Input: n = 5, r = 2, p = 1000000007
Output: 10
```

### Procedure (what to do)
- `fact[i] = i! mod p`
- `invFact[n] = inverse(fact[n]) = (n!)^(p-2) mod p`
- fill `invFact[i-1] = invFact[i] * i mod p`
- `fact = [1,1,2,6,24,120]`
- `invFact[5] = inverse(120)`
- backward fill gives `invFact[2]=inverse(2)`, `invFact[3]=inverse(6)`
- answer = `fact[5] * invFact[2] % p * invFact[3] % p = 120 * inv(2) * inv(6) mod p = 10`
    invFact[i-1] = invFact[i] * i mod p

### Step-by-step data changes (example)
Dry run (n = 5, r = 2, p = 1000000007)
- `fact = [1,1,2,6,24,120]`
- `invFact[5] = inverse(120)`
- backward fill gives `invFact[2]=inverse(2)`, `invFact[3]=inverse(6)`
- answer = `fact[5] * invFact[2] % p * invFact[3] % p = 120 * inv(2) * inv(6) mod p = 10`

### Pseudo-code


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    long long modPow(long long base, long long exp, long long mod) {
        long long result = 1 % mod;
        base %= mod;
        while (exp > 0) {
            if (exp & 1LL) result = (__int128)result * base % mod;
            base = (__int128)base * base % mod;
            exp >>= 1LL;
        }
        return result;
    }

    pair<vector<long long>, vector<long long>> buildFactorials(int n, long long mod) {
        vector<long long> fact(n + 1, 1), invFact(n + 1, 1);
        for (int i = 1; i <= n; ++i) fact[i] = fact[i - 1] * i % mod;

        invFact[n] = modPow(fact[n], mod - 2, mod);
        for (int i = n; i >= 1; --i) invFact[i - 1] = invFact[i] * i % mod;
        return {fact, invFact};
    }

    long long nCrModP(int n, int r, long long p) {
        if (r < 0 || r > n) return 0;
        if (r == 0 || r == n) return 1 % p;
        auto [fact, invFact] = buildFactorials(n, p);
        return fact[n] * invFact[r] % p * invFact[n - r] % p;
    }

    long long nCrWithPrecomputed(int n, int r, const vector<long long>& fact,
                                 const vector<long long>& invFact, long long p) {
        if (r < 0 || r > n) return 0;
        return fact[n] * invFact[r] % p * invFact[n - r] % p;
    }
};

int main() {
    Solution sol;
    const long long MOD = 1000000007LL;

    cout << sol.nCrModP(5, 2, MOD) << "\n";    // 10
    cout << sol.nCrModP(10, 3, 13) << "\n";     // 3
    cout << sol.nCrModP(1000, 500, MOD) << "\n"; // 159835829

    auto [fact, invFact] = sol.buildFactorials(10, MOD);
    vector<pair<int, int>> queries = {{10, 3}, {10, 5}, {6, 2}, {0, 0}};
    for (auto [n, r] : queries) {
        cout << sol.nCrWithPrecomputed(n, r, fact, invFact, MOD) << "\n";
    }
    return 0;
}
```

---

## 97. Count Primes / Segmented Sieve

**Difficulty:**  
**File:** [97-count-primes-segmented-sieve.md](97-count-primes-segmented-sieve.md)

### Problem
Two related questions:

### Sample (Input/Output)
```text
Input: n = 10
Output: 4
Explanation: Primes below 10 are 2, 3, 5, 7.
```

### Procedure (what to do)
Pattern: **Sieve of Eratosthenes**, and its memory-saving cousin **segmented sieve**.
1. Make a list `is_prime` of `n` cells, all `true`; set cells 0 and 1 to `false`.
2. For `p = 2` while `p * p < n`: if `is_prime[p]` is true, mark `p*p, p*p+p, p*p+2p` and so on as `false`.
3. Count the `true` cells.

### Pseudo-code
```text
simple: is_prime[0..n-1] = true; clear 0,1
        for p with p*p < n: if prime, clear p*p, p*p+p, p*p+2p and so on
segment: base = simple_sieve(isqrt(R-1))
         for p in base: clear multiples of p from max(p*p, ceil(L/p)*p) up to R
```

### Step-by-step data changes (example)
Dry run for `n = 10`:
- Start: `T T F F T T T T T T` for numbers 0 to 9 (0 and 1 already false).
- `p = 2`: mark 4, 6, 8.
- `p = 3`: `3*3 = 9 < 10`, mark 9.
- `p = 4`: `4*4 = 16 >= 10`, stop.
- Left true: 2, 3, 5, 7, so answer 4.

**Segmented sieve steps:**
1. Generate base primes up to `sqrt(R - 1)` with the simple sieve. This needs little memory.
2. Make a small array for `[L, R)`: `is_prime[i]` stands for number `L + i`.
3. For each base prime `p`, mark its multiples inside the window. The first multiple to mark is
   `start = max(p*p, smallest multiple of p that is >= L)`.
4. Count the unmarked cells. We do not store numbers below `L`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<int> simpleSieve(int limit) {
        if (limit < 2) return {};
        vector<bool> isPrime(limit + 1, true);
        isPrime[0] = isPrime[1] = false;
        for (int p = 2; (long long)p * p <= limit; ++p) {
            if (isPrime[p]) {
                for (long long m = 1LL * p * p; m <= limit; m += p) isPrime[(int)m] = false;
            }
        }
        vector<int> primes;
        for (int i = 2; i <= limit; ++i) if (isPrime[i]) primes.push_back(i);
        return primes;
    }

    int countPrimes(int n) {
        if (n <= 2) return 0;
        vector<bool> isPrime(n, true);
        isPrime[0] = isPrime[1] = false;
        for (int p = 2; (long long)p * p < n; ++p) {
            if (isPrime[p]) {
                for (long long m = 1LL * p * p; m < n; m += p) isPrime[(int)m] = false;
            }
        }
        return (int)count(isPrime.begin(), isPrime.end(), true);
    }

    int countPrimesInRange(long long L, long long R) {
        if (R <= 2 || L >= R) return 0;
        L = max(L, 2LL);
        int width = (int)(R - L);
        vector<char> isPrime(width, 1);

        int limit = (int)floor(sqrt((long double)(R - 1)));
        vector<int> basePrimes = simpleSieve(limit);

        for (int p : basePrimes) {
            long long first = ((L + p - 1) / p) * 1LL * p;
            long long start = max(1LL * p * p, first);
            for (long long m = start; m < R; m += p) {
                isPrime[(int)(m - L)] = 0;
            }
        }

        return (int)count(isPrime.begin(), isPrime.end(), (char)1);
    }

    int countPrimesSegmented(int n) { return countPrimesInRange(2, n); }
};

int main() {
    Solution sol;
    cout << sol.countPrimes(10) << "\n";               // 4
    cout << sol.countPrimes(2) << "\n";                // 0
    cout << sol.countPrimes(100) << "\n";              // 25
    cout << sol.countPrimesInRange(10, 20) << "\n";    // 4
    cout << sol.countPrimesSegmented(10) << "\n";      // 4
    return 0;
}
```

---

## 98. Reverse Nodes in K-Group

**Difficulty:**  
**File:** [98-reverse-nodes-in-k-group.md](98-reverse-nodes-in-k-group.md)

### Problem
You are given the head of a singly linked list and an integer `k`.
Reverse the nodes in groups of size `k`, from the head towards the tail.
If the last group has fewer than `k` nodes, leave it unchanged.
Do not change the values inside nodes; change the links (next pointers) only.

### Sample (Input/Output)
```text
Input: head = [1,2,3,4,5], k = 2
Output: [2,1,4,3,5]
Explanation: Two groups of two are reversed; the leftover node 5 stays.
```

### Procedure (what to do)
Pattern: **dummy node + group-by-group reversal**.
Important saved pointers:
- `kth`: last node of the group before reversal; it becomes the group head after reversal.
- `group_next`: node after the group; the new group tail must point to it.
- `group_prev`: node before the group; its `next` must point to the new group head.
1. `dummy.next = head`, `group_prev = &dummy`. If `k <= 1`, return `head`.
2. Move `kth` k steps from `group_prev`. If it reaches `nullptr`, return `dummy.next`.
3. `group_next = kth->next`.
4. Reverse from `group_prev->next` until `cur == group_next`, with `prev = group_next` at start.
5. Old first node (`group_prev->next`) is now the tail; save it as `new_tail`.
6. Set `group_prev->next = kth`, then `group_prev = new_tail`; repeat from step 2.

### Pseudo-code
```text
dummy.next = head; prev_group = dummy
while k nodes exist after prev_group:
    kth = kth step; after = kth.next
    reverse k links starting at prev_group.next, ending at after
    prev_group.next = kth
    prev_group = old first node of this group
```

### Step-by-step data changes (example)
Dry run for `[1,2,3,4,5]`, `k = 2`:
- Group 1: kth is 2, group_next is 3. Reverse 1 -> 2 gives `2 -> 1 -> 3`.
  Dummy points to 2; group_prev becomes 1.
- Group 2: from 1, kth is 4, group_next is 5. Reverse 3 -> 4 gives `4 -> 3 -> 5`.
  Node 1 points to 4; group_prev becomes 3.
- Group 3: from 3 we reach 5 then `nullptr`, only one node left, so stop. Result `[2,1,4,3,5]`.


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int v = 0, ListNode* n = nullptr) : val(v), next(n) {}
};

ListNode* buildList(const vector<int>& values) {
    ListNode dummy;
    ListNode* tail = &dummy;
    for (int v : values) {
        tail->next = new ListNode(v);
        tail = tail->next;
    }
    return dummy.next;
}

vector<int> toList(ListNode* head) {
    vector<int> result;
    while (head) {
        result.push_back(head->val);
        head = head->next;
    }
    return result;
}

void freeList(ListNode* head) {
    while (head) {
        ListNode* nxt = head->next;
        delete head;
        head = nxt;
    }
}

class Solution {
public:
    ListNode* reverseKGroup(ListNode* head, int k) {
        if (!head || k <= 1) return head;

        ListNode dummy(0);
        dummy.next = head;
        ListNode* groupPrev = &dummy;

        while (true) {
            ListNode* kth = groupPrev;
            for (int i = 0; i < k && kth; ++i) kth = kth->next;
            if (!kth) return dummy.next;

            ListNode* groupNext = kth->next;
            ListNode* prev = groupNext;
            ListNode* cur = groupPrev->next;
            while (cur != groupNext) {
                ListNode* nxt = cur->next;
                cur->next = prev;
                prev = cur;
                cur = nxt;
            }

            ListNode* newTail = groupPrev->next;
            groupPrev->next = kth;
            groupPrev = newTail;
        }
    }
};

int main() {
    Solution sol;

    ListNode* h1 = buildList({1, 2, 3, 4, 5});
    h1 = sol.reverseKGroup(h1, 2);
    for (int x : toList(h1)) cout << x << " ";
    cout << "\n";
    freeList(h1);

    ListNode* h2 = buildList({1, 2, 3, 4, 5});
    h2 = sol.reverseKGroup(h2, 3);
    for (int x : toList(h2)) cout << x << " ";
    cout << "\n";
    freeList(h2);

    ListNode* h3 = buildList({1, 2, 3, 4, 5});
    h3 = sol.reverseKGroup(h3, 1);
    for (int x : toList(h3)) cout << x << " ";
    cout << "\n";
    freeList(h3);

    ListNode* h4 = buildList({1, 2, 3, 4, 5});
    h4 = sol.reverseKGroup(h4, 5);
    for (int x : toList(h4)) cout << x << " ";
    cout << "\n";
    freeList(h4);

    return 0;
}
```

---

## 99. LRU Cache

**Difficulty:**  
**File:** [99-lru-cache.md](99-lru-cache.md)

### Problem
Design a cache (a small fast storage) with a fixed `capacity`.
Support two operations:

### Sample (Input/Output)
```text
Input: capacity = 2
operations: put(1,1), put(2,2), get(1), put(3,3), get(2), put(4,4), get(1), get(3), get(4)
Output: 1, -1, -1, 3, 4
Explanation: get(1) returns 1, so key 2 is least recent and is evicted by put(3).
Then get(2) is -1; put(4) evicts key 1; get(1) is -1, get(3) is 3, get(4) is 4.
```

### Procedure (what to do)
Pattern: **hash map + doubly linked list (the list is an ordered usage queue)**.
1. Make two dummy nodes, `head` and `tail`, linked to each other. An empty list looks like `head <-> tail`.
2. Hash map `data` maps `key -> node`.
3. `get(key)`: if missing, return `-1`; else detach the node, move it to the front, return its value.
4. `put(key, value)`:
   - If the key exists: update value, move node to front.
   - If full: remove `tail.prev` from the list and delete its map entry.
   - Create a new node, store it in the map, and place it at the front.
5. Helpers `removeNode` and `addFront` only rewire four pointers, so they are O(1).

### Pseudo-code
```text
get(k):  if absent: -1 else: move node to front; return value
put(k,v): if present: update and move to front
          else: if full: drop tail.prev from map and list
                add new node at front
```

### Step-by-step data changes (example)
Dry run for capacity 2:
- `put(1,1)`: order `1`. `put(2,2)`: order `2, 1` (front on the left).
- `get(1)`: moves 1 to front, order `1, 2`, returns 1.
- `put(3,3)`: full, evict tail 2, order `3, 1`.
- `get(2)`: missing, returns -1.
- `put(4,4)`: full, evict tail 1, order `4, 3`.
- `get(1)` = -1, `get(3)` = 3 (moves 3 to front), `get(4)` = 4.

Note: C++ `std::list` + `unordered_map` can do this with `splice`; we write the list by hand to show why it is O(1).


### C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

struct Node {
    int key;
    int value;
    Node* prev;
    Node* next;
    Node(int k = 0, int v = 0) : key(k), value(v), prev(nullptr), next(nullptr) {}
};

class LRUCache {
    int capacity;
    unordered_map<int, Node*> data;
    Node* head;
    Node* tail;

    void removeNode(Node* node) {
        node->prev->next = node->next;
        node->next->prev = node->prev;
    }

    void addFront(Node* node) {
        Node* first = head->next;
        node->prev = head;
        node->next = first;
        head->next = node;
        first->prev = node;
    }

public:
    explicit LRUCache(int cap) : capacity(cap) {
        head = new Node();
        tail = new Node();
        head->next = tail;
        tail->prev = head;
    }

    ~LRUCache() {
        Node* cur = head;
        while (cur) {
            Node* nxt = cur->next;
            delete cur;
            cur = nxt;
        }
    }

    int get(int key) {
        auto it = data.find(key);
        if (it == data.end()) return -1;
        Node* node = it->second;
        removeNode(node);
        addFront(node);
        return node->value;
    }

    void put(int key, int value) {
        auto it = data.find(key);
        if (it != data.end()) {
            Node* node = it->second;
            node->value = value;
            removeNode(node);
            addFront(node);
            return;
        }
        if (capacity == 0) return;
        if ((int)data.size() == capacity) {
            Node* victim = tail->prev;
            removeNode(victim);
            data.erase(victim->key);
            delete victim;
        }
        Node* node = new Node(key, value);
        data[key] = node;
        addFront(node);
    }
};

int main() {
    LRUCache cache(2);
    cache.put(1, 1);
    cache.put(2, 2);
    cout << cache.get(1) << "\n"; // 1
    cache.put(3, 3);
    cout << cache.get(2) << "\n"; // -1
    cache.put(4, 4);
    cout << cache.get(1) << "\n"; // -1
    cout << cache.get(3) << "\n"; // 3
    cout << cache.get(4) << "\n"; // 4

    LRUCache small(1);
    small.put(2, 1);
    small.put(2, 2);
    cout << small.get(2) << "\n"; // 2
    small.put(3, 3);
    cout << small.get(2) << "\n"; // -1
    cout << small.get(3) << "\n"; // 3

    return 0;
}
```

---

