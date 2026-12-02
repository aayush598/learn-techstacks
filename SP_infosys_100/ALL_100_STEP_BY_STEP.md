# All 100 Questions - Easy Step-by-Step with Data Changes

Quick single-file walkthrough for all 100 Infosys SP/DSE pattern questions.
Made beginner-simple: real-life analogy, clear steps, data-change tables, pseudo-code, and C++ code.
For full detail (all variations/edge cases), open the linked file.

---

## 01. Trapping Rain Water

**Difficulty:**  
**File:** [01-trapping-rain-water.md](01-trapping-rain-water.md)

### Problem
Imagine a row of walls with different heights. After rain, water can get stuck in the low spots between taller walls. We want to know how much water is trapped in total.

**Real-life example:** Think of books of different heights on a shelf. Rainwater can collect in the gaps between tall books.

**What we need to return:** The total number of water units trapped.

**Input/constraints in plain words:**
- You get a list of numbers called `height`. Each number is one wall's height.
- Each wall has width 1.
- Heights can be 0 or bigger.
- The list can be long (up to 100,000 walls), so our method must be fast.

### Sample (Input/Output)
Example 1
```
Input:  height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
Explanation: Water sits in the gaps. For example, index 2 holds 1 unit and index 5 holds 2 units.
```

Example 2
```
Input:  height = [4,2,0,3,2,5]
Output: 9
Explanation: 2 + 4 + 1 + 2 = 9 units are trapped.
```

### Simple idea
We put one finger at the left end and one at the right end. We also remember the tallest wall seen so far from the left and from the right. The shorter side decides the water level, because water cannot rise higher than the shorter boundary.

### Real-life analogy
Imagine water between two mountains. The water level is limited by the shorter mountain. If the left mountain is shorter, the left side's water level is already decided.

### Procedure (what to do)
1. Set `left = 0`, `right = last index`, `leftMax = 0`, `rightMax = 0`, and `water = 0`.
2. While `left < right`, compare `height[left]` and `height[right]`.
3. If the left wall is smaller, handle the left side. This is safe because the right side already has a tall enough wall.
   - If `height[left] >= leftMax`, update `leftMax`. No water can sit on top of a tallest-so-far wall.
   - Otherwise, add `leftMax - height[left]` to `water`.
   - Move `left` one step to the right.
4. If the right wall is smaller or equal, handle the right side in the same way.
   - Update `rightMax`, or add `rightMax - height[right]` to `water`.
   - Move `right` one step to the left.
5. When the two fingers meet, `water` is the answer.

### Pseudo-code
```text
left = 0, right = n-1
leftMax = 0, rightMax = 0, water = 0

while left < right:
    if height[left] < height[right]:
        if height[left] >= leftMax:
            leftMax = height[left]
        else:
            water = water + (leftMax - height[left])
        left = left + 1
    else:
        if height[right] >= rightMax:
            rightMax = height[right]
        else:
            water = water + (rightMax - height[right])
        right = right - 1

return water
```

### Step-by-step data changes (example)
Sample: `height = [4,2,0,3,2,5]`

| Step | Current left/right values | leftMax, rightMax | What happened | Total water |
|------|---------------------------|-------------------|----------------|-------------|
| 1 | left=4, right=5 | 4, 0 | Left is smaller. 4 becomes leftMax. | 0 |
| 2 | left=2, right=5 | 4, 5 | Left is smaller. Add 4-2 = 2. | 2 |
| 3 | left=0, right=5 | 4, 5 | Left is smaller. Add 4-0 = 4. | 6 |
| 4 | left=3, right=5 | 4, 5 | Left is smaller. Add 4-3 = 1. | 7 |
| 5 | left=2, right=5 | 4, 5 | Left is smaller. Add 4-2 = 2. | 9 |
| 6 | pointers meet | - | Stop. | 9 |

### Easy way to remember
- Two fingers move from both ends toward the middle.
- Always move the side with the smaller wall.
- The shorter side's tallest-so-far wall decides the water level.
- Add only positive water: `tallest so far - current height`.
- Each wall is checked once, so it is fast.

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
You are looking at a list of numbers through a fixed-size window. The window shows `k` numbers at a time. First it shows the first `k` numbers, then it moves one step right, and so on. For every window position, we want the biggest number inside that window.

**Real-life example:** Imagine checking temperatures for 3 days at a time on a calendar. Each time you slide to the next 3 days, you write down the hottest day in that group.

**What we need to return:** A list of maximum values, one for each window position.

**Input/constraints in plain words:**
- `nums` is the list of numbers.
- `k` is the window size.
- `k` is at least 1 and not bigger than the list length.
- The list can be long (up to 100,000 numbers), so checking every window from scratch is too slow.

### Sample (Input/Output)
Example 1
```
Input:  nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3,3,5,5,6,7]
Explanation: Windows are [1,3,-1], [3,-1,-3], [-1,-3,5], [-3,5,3], [5,3,6], [3,6,7]. Their maximums are 3,3,5,5,6,7.
```

Example 2
```
Input:  nums = [9,8,7,6], k = 2
Output: [9,8,7]
Explanation: Each window of two picks the bigger value.
```

### Simple idea
We keep a special list of positions called a deque (a list where you can remove from the front and back). This deque keeps useful candidates in order from big to small value. The front of the deque is always the maximum of the current window.

### Real-life analogy
Think of a line where only useful tallest candidates stay. If a new person is taller than people at the back, those shorter people can leave because they will never be the tallest while the taller person is still in the window.

### Procedure (what to do)
1. Create an empty deque to store indexes (positions in the array), not values.
2. For each index `i` and value `nums[i]`, remove indexes from the back while their values are smaller than or equal to `nums[i]`. Those old smaller values can never be the answer now.
3. Add `i` to the back of the deque.
4. If the front index is outside the window (`front <= i - k`), remove it from the front.
5. If the window has reached size `k` (`i >= k - 1`), the value at the front index is the maximum. Add it to the answer.
6. Repeat until the end, then return the answer list.

### Pseudo-code
```text
deque = empty
answer = empty

for i from 0 to n-1:
    while deque not empty and nums[back of deque] <= nums[i]:
        remove back
    add i to back

    if front of deque <= i - k:
        remove front

    if i >= k - 1:
        answer.add(nums[front of deque])

return answer
```

### Step-by-step data changes (example)
Sample: `nums = [1,3,-1,-3,5,3,6,7], k = 3`

| Step | i, value | Deque indexes (values) | Window ready? | What happened |
|------|----------|------------------------|---------------|----------------|
| 1 | 0, 1 | [0] ([1]) | No | Add 1. |
| 2 | 1, 3 | [1] ([3]) | No | 3 removes 1 from back. |
| 3 | 2, -1 | [1,2] ([3,-1]) | Yes | Add -1. Max is 3. |
| 4 | 3, -3 | [1,2,3] ([3,-1,-3]) | Yes | Add -3. Max is 3. |
| 5 | 4, 5 | [4] ([5]) | Yes | 5 removes smaller back values; old front is out. Max is 5. |
| 6 | 5, 3 | [4,5] ([5,3]) | Yes | Add 3. Max is 5. |
| 7 | 6, 6 | [6] ([6]) | Yes | 6 removes smaller back values. Max is 6. |
| 8 | 7, 7 | [7] ([7]) | Yes | 7 removes smaller back values. Max is 7. |

Result: `[3,3,5,5,6,7]`

### Easy way to remember
- Keep useful candidates only: big new values kick out smaller old values.
- The front is always the current window maximum.
- Remove front when it falls out of the window.
- Store indexes so you can check window boundaries.
- Every index goes in and out once, so it is fast.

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
You are given two strings: `s` (a big text) and `t` (the characters you need). You need to find the smallest continuous piece of `s` that contains every character in `t`. If a character appears twice in `t`, that piece of `s` must also contain it twice.

**Real-life example:** Imagine you have a shopping list and you walk through a long market street. You want the shortest stretch of street where you can buy every item on your list.

**What we need to return:** The smallest substring (continuous piece) of `s` that covers all characters of `t`. If it is not possible, return `""`.

**Input/constraints in plain words:**
- `s` and `t` are strings.
- Letters matter exactly, including repeats.
- Strings can be long (up to 100,000 characters), so we need an efficient way.
- If no valid window exists, return an empty string.

### Sample (Input/Output)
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

### Simple idea
Use a moving window (a start and end) over string `s`. Expand the right end until the window has everything needed. Then shrink the left end as much as possible while the window is still valid. Every time it is valid, check if it is the smallest so far.

### Real-life analogy
You are collecting items from a shopping list while walking forward. Once you have all items, you try moving the start forward to drop unnecessary shops. You can only do this while you still have all items.

### Procedure (what to do)
1. Count what `t` needs. For example, `t = "ABC"` needs A:1, B:1, C:1.
2. Set `left = 0`, an empty window count, `formed = 0`, and `required = number of different characters needed`.
3. Move `right` across `s` one character at a time. Add that character to the window count.
4. If this character is needed and its window count now matches the needed count, increase `formed`.
5. When `formed == required`, the window is valid. Now save it if it is smaller than the best answer so far.
6. Then try to shrink from the left: remove `s[left]` from the window. If that makes a needed character count too small, decrease `formed`. Move `left` forward and repeat while still valid.
7. After checking all characters, return the best window, or `""` if none was found.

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

### Step-by-step data changes (example)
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

### Easy way to remember
- Expand right to become valid.
- Shrink left to become as small as possible.
- `formed` tells you when you have all required characters.
- Counts matter: "AA" needs two A's, not just one.
- Both pointers only move forward, so it is efficient.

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
You are given a list of numbers and a number `k`. A subarray is a continuous piece of the list. We want to count how many continuous pieces contain exactly `k` different numbers.

**Real-life example:** Imagine a row of fruit baskets. You want to count how many continuous stretches contain exactly 2 different fruit types.

**What we need to return:** The number of subarrays with exactly `k` different integers.

**Input/constraints in plain words:**
- `nums` is the list of integers.
- `k` is the required number of different values.
- A subarray must be continuous (no skipping elements).
- The list can have up to 20,000 numbers, so we need a fast counting method.

### Sample (Input/Output)
Example 1
```
Input:  nums = [1,2,1,2,3], k = 2
Output: 7
Explanation: The 7 subarrays with exactly 2 different numbers are [1,2], [2,1], [1,2], [2,3], [1,2,1], [2,1,2], [1,2,1,2].
```

Example 2
```
Input:  nums = [1,2,1,3,4], k = 3
Output: 3
Explanation: The valid subarrays are [1,2,1,3], [2,1,3], [1,3,4].
```

### Simple idea
Counting "exactly K different numbers" directly with a moving window is tricky. It is easier to count "at most K different numbers". Then:

`exactly K = atMost(K) - atMost(K-1)`

This works because removing all subarrays with at most K-1 leaves only those with exactly K.

### Real-life analogy
If you know how many bags have at most 2 fruit types, and how many have at most 1 fruit type, the difference tells you how many bags have exactly 2 fruit types.

### Procedure (what to do)
1. Write a helper `atMost(limit)` that counts subarrays with at most `limit` different numbers.
2. In `atMost`, use `left = 0`, an empty count map (a map stores how many times each number appears), and `total = 0`.
3. Move `right` forward. Add `nums[right]` to the count map.
4. While the map has more than `limit` different numbers, remove `nums[left]` from the map and move `left` forward. If a number's count becomes 0, remove it from the map.
5. After shrinking, every subarray ending at `right` and starting anywhere from `left` to `right` is valid. There are `right - left + 1` such subarrays. Add this to `total`.
6. Return `atMost(k) - atMost(k - 1)`.

### Pseudo-code
```text
function atMost(nums, limit):
    if limit <= 0: return 0
    count map = empty
    left = 0, total = 0

    for right from 0 to n-1:
        add nums[right] to count map

        while number of different keys > limit:
            decrease count of nums[left]
            if count becomes 0: remove key
            left = left + 1

        total = total + (right - left + 1)

    return total

answer = atMost(nums, k) - atMost(nums, k-1)
```

### Step-by-step data changes (example)
Sample: `nums = [1,2,1,2,3], k = 2`, compute `atMost(2)`

| Step | right, value | Window after shrinking | Different numbers | Added (right-left+1) | Total |
|------|--------------|------------------------|-------------------|----------------------|-------|
| 1 | 0, 1 | [1] | {1} | 1 | 1 |
| 2 | 1, 2 | [1,2] | {1,2} | 2 | 3 |
| 3 | 2, 1 | [1,2,1] | {1,2} | 3 | 6 |
| 4 | 3, 2 | [1,2,1,2] | {1,2} | 4 | 10 |
| 5 | 4, 3 | [1,2,3] | {1,2,3} too many, shrink to [2,3] | 2 | 12 |

`atMost(2)=12`, `atMost(1)=5`, so exactly 2 = `12 - 5 = 7`.

### Easy way to remember
- Exactly K = at most K minus at most K-1.
- For each right end, count all valid starts in one shot: `right - left + 1`.
- Shrink from left only when you have too many different numbers.
- Remove a number from the map when its count becomes 0.
- Both pointers move forward, so it is fast.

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
You are given a list of numbers. Some may be negative, zero, or repeated. We want the smallest positive number (1, 2, 3, ...) that is missing from the list.

**Real-life example:** Imagine parking spots numbered 1, 2, 3, and so on. Each car should go to the spot with its number. The first empty or wrong spot tells you the missing number.

**What we need to return:** The first missing positive integer.

**Input/constraints in plain words:**
- `nums` can contain any integers: negative, zero, positive, or duplicates.
- We only care about positive missing numbers: 1, 2, 3, ...
- The list can have up to 100,000 numbers.
- The best solution should be fast and should not use another big array or set.

### Sample (Input/Output)
Example 1
```
Input:  nums = [1,2,0]
Output: 3
Explanation: 1 and 2 exist; the first missing positive is 3.
```

Example 2
```
Input:  nums = [3,4,-1,1]
Output: 2
Explanation: 1 exists, but 2 is missing.
```

Example 3
```
Input:  nums = [7,8,9,11,12]
Output: 1
Explanation: 1 is not present, so it is the answer.
```

### Simple idea
The answer can only be from `1` to `n+1`, where `n` is the list length. So for every useful number `x` (from 1 to n), we try to put it at index `x-1`. After placing numbers in their "home" positions, the first place with the wrong number tells us which positive number is missing.

### Real-life analogy
Imagine seats numbered 1 to n. Each person with ticket number `x` should sit in seat `x`. After everyone sits in the right seat when possible, the first wrong seat shows the missing ticket number.

### Procedure (what to do)
1. Look at each index `i`.
2. While `nums[i]` is a useful number between `1` and `n`, and it is not already in its correct place, swap it with the number at its target index `nums[i] - 1`.
3. The `while` is important because after swapping, a new number comes to index `i` and may also need to be placed.
4. Ignore numbers that are negative, zero, bigger than `n`, or already in the correct place.
5. After all placements, scan the array from left to right. The first index `i` where `nums[i] != i + 1` means `i + 1` is missing.
6. If every position is correct, the answer is `n + 1`.

### Pseudo-code
```text
for i from 0 to n-1:
    while nums[i] is between 1 and n
          and nums[nums[i]-1] != nums[i]:
        swap nums[i] with nums[nums[i]-1]

for i from 0 to n-1:
    if nums[i] != i + 1:
        return i + 1

return n + 1
```

### Step-by-step data changes (example)
Sample: `nums = [3,4,-1,1]`

| Step | i | Current value | What happened | Array after step |
|------|---|---------------|----------------|------------------|
| 1 | 0 | 3 | 3 belongs at index 2. Swap. | `[-1,4,3,1]` |
| 2 | 0 | -1 | -1 is not useful. Stop. | `[-1,4,3,1]` |
| 3 | 1 | 4 | 4 belongs at index 3. Swap. | `[-1,1,3,4]` |
| 4 | 1 | 1 | 1 belongs at index 0. Swap. | `[1,-1,3,4]` |
| 5 | 1 | -1 | -1 is not useful. Stop. | `[1,-1,3,4]` |
| 6 | scan | index 1 has -1 | Should be 2, so 2 is missing. | Answer = 2 |

### Easy way to remember
- The answer is always in `1` to `n+1`.
- Number `x` belongs at index `x-1`.
- Use `while` because a swap can bring another misplaced number.
- Ignore useless numbers: <= 0 or > n.
- The first wrong seat gives the missing number.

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
You have two lists of numbers, and both lists are already sorted from small to big. Imagine putting all numbers together in sorted order. The median is the middle value. If there are two middle values, the median is their average.

**Real-life example:** Imagine two already sorted stacks of test papers by score. You want the middle score overall without making one big merged stack.

**What we need to return:** The median value as a number (it can be a decimal like 2.5).

**Input/constraints in plain words:**
- `nums1` and `nums2` are sorted arrays.
- One array can be empty, but not both.
- Total size can be large.
- The fast solution runs in O(log(min(n, m))) time, which means it quickly cuts the search space in half.

### Sample (Input/Output)
Example 1
```
Input:  nums1 = [1,3], nums2 = [2]
Output: 2.0
Explanation: Combined = [1,2,3], middle value is 2.
```

Example 2
```
Input:  nums1 = [1,2], nums2 = [3,4]
Output: 2.5
Explanation: Combined = [1,2,3,4], median = (2+3)/2 = 2.5.
```

Example 3
```
Input:  nums1 = [], nums2 = [1]
Output: 1.0
Explanation: The median of a single element is that element.
```

### Simple idea
Instead of merging, we choose a cut in both arrays. The cut makes a left half and right half of the combined data. If the left half has the right number of elements and every value on the left is <= every value on the right, we found the correct middle.

### Real-life analogy
Imagine splitting two sorted piles of cards into a left pile and right pile so that all left cards are smaller or equal to all right cards, and the left pile has exactly half the total cards. The middle card(s) are at the border of that split.

### Procedure (what to do)
1. Make sure `nums1` is the smaller array. We search on the smaller array to keep things safe and fast.
2. Let `n = len(nums1)`, `m = len(nums2)`, and `half = (n + m + 1) / 2`.
3. Try a cut `i` in `nums1` (from 0 to n). Then `j = half - i` is the cut in `nums2`.
4. Take four border values:
   - `left1 = nums1[i-1]` or very small if `i == 0`
   - `right1 = nums1[i]` or very large if `i == n`
   - `left2 = nums2[j-1]` or very small if `j == 0`
   - `right2 = nums2[j]` or very large if `j == m`
5. If `left1 <= right2` and `left2 <= right1`, the split is correct.
   - If total is odd, median is `max(left1, left2)`.
   - If total is even, median is `(max(left1, left2) + min(right1, right2)) / 2`.
6. If `left1 > right2`, we took too many elements from `nums1`, so move cut left (`hi = i - 1`).
7. If `left2 > right1`, we took too few from `nums1`, so move cut right (`lo = i + 1`).

### Pseudo-code
```text
if nums1 longer than nums2: swap

lo = 0, hi = len(nums1)
half = (len(nums1)+len(nums2)+1) / 2

while lo <= hi:
    i = cut in nums1
    j = half - i

    left1 = nums1[i-1] or -INF
    right1 = nums1[i] or +INF
    left2 = nums2[j-1] or -INF
    right2 = nums2[j] or +INF

    if left1 <= right2 and left2 <= right1:
        if total odd: return max(left1, left2)
        return (max(left1,left2) + min(right1,right2)) / 2
    else if left1 > right2:
        hi = i - 1
    else:
        lo = i + 1
```

### Step-by-step data changes (example)
Sample: `nums1 = [1,2]`, `nums2 = [3,4]`, total 4, half 2

| Try | i (cut in nums1) | j (cut in nums2) | left1,right1,left2,right2 | Check | What happened |
|-----|------------------|------------------|---------------------------|-------|----------------|
| 1 | 1 | 1 | 1,2,3,4 | left2 > right1 (3 > 2) | Too few from nums1. Move right. |
| 2 | 2 | 0 | 2,+INF,-INF,3 | both OK | Median = (max(2,-INF)+min(+INF,3))/2 = 2.5 |

### Easy way to remember
- Do not merge; find the correct cut.
- Left half must have exactly `half` elements.
- Check only the border values around the cut.
- If left1 is too big, move cut left. If left2 is too big, move cut right.
- Odd total takes max-left; even total averages max-left and min-right.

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
For each number in the list, we want to know how many numbers to its right are smaller than it. We do this for every position and return all those counts.

**Real-life example:** Imagine people standing in a line facing right. Each person asks, "How many people to my right are shorter than me?" We want everyone's answer.

**What we need to return:** A list of counts, one count for each number in the input.

**Input/constraints in plain words:**
- `nums` is a list of integers.
- "After self" means positions to the right (`j > i`).
- "Smaller" means strictly smaller, not equal.
- The list can be long (up to 100,000 numbers), and values can be negative or repeated.

### Sample (Input/Output)
Example 1
```
Input:  nums = [5,2,6,1]
Output: [2,1,1,0]
Explanation: For 5, smaller on right are 2 and 1. For 2, only 1. For 6, only 1. For 1, none.
```

Example 2
```
Input:  nums = [-1,-1]
Output: [0,0]
Explanation: Equal values are not strictly smaller, so both counts are 0.
```

Example 3
```
Input:  nums = [3,4,9,6,1]
Output: [1,1,2,1,0]
Explanation: 3 sees 1; 4 sees 1; 9 sees 6 and 1; 6 sees 1; 1 sees nothing.
```

### Simple idea
We scan the array from right to left. We keep a Fenwick tree (also called BIT, a simple structure that can quickly count how many numbers have appeared in a range). When we are at a number, the tree already has all numbers to its right. We ask: "How many numbers smaller than this one have I seen?" Then we add the current number to the tree.

### Real-life analogy
Imagine walking backward through a line and keeping a scoreboard of heights you have already seen. Before adding your own height, you check the scoreboard to see how many shorter people are already recorded.

### Procedure (what to do)
1. **Coordinate compression (make values small ranks):** Values can be negative or large. Sort unique values and give each a rank like 1,2,3,... This makes them easy to use in the tree.
2. Create a Fenwick tree of size equal to number of ranks.
3. Scan `nums` from right to left.
4. For current value, get its rank `r`. Ask the tree for `query(r - 1)`. This gives how many numbers with smaller rank are already on the right.
5. Store that answer for current index.
6. Add current rank to the tree with `add(r, 1)`, meaning "I have seen this value once."
7. Return the result array.

### Pseudo-code
```text
ranks = compress nums to 1..m
tree = Fenwick tree of size m
result = array of zeros

for i from n-1 down to 0:
    r = rank of nums[i]
    result[i] = tree.query(r - 1)
    tree.add(r, 1)

return result
```

### Step-by-step data changes (example)
Sample: `nums = [5,2,6,1]`, sorted unique values `[1,2,5,6]`, ranks: 1->1, 2->2, 5->3, 6->4

| Step (right to left) | Value | Rank | Smaller seen before adding? (query rank-1) | Add to tree | Result so far |
|----------------------|-------|------|-------------------------------------------|-------------|---------------|
| i=3 | 1 | 1 | query(0)=0 | add rank 1 | [_,_,_,0] |
| i=2 | 6 | 4 | query(3)=1 (saw 1) | add rank 4 | [_,_,1,0] |
| i=1 | 2 | 2 | query(1)=1 (saw 1) | add rank 2 | [_,1,1,0] |
| i=0 | 5 | 3 | query(2)=2 (saw 1,2) | add rank 3 | [2,1,1,0] |

### Easy way to remember
- Go right to left, so the tree only contains numbers on the right.
- Compress values to ranks because Fenwick trees need small indexes.
- `query(r-1)` means "count smaller".
- `add(r,1)` means "record this number".
- Strictly smaller means do not include same rank.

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
We need to count special pairs `(i, j)` in an array where `i` comes before `j`, and `nums[i]` is more than `2 * nums[j]`. This is stricter than a normal inversion (a normal inversion only needs `nums[i] > nums[j]`).

**Real-life example:** Imagine comparing scores from earlier tests to later tests. You count only when an earlier score is more than double a later score.

**What we need to return:** The total number of reverse pairs.

**Input/constraints in plain words:**
- `nums` is an array of integers.
- A valid pair needs `i < j` and `nums[i] > 2 * nums[j]`.
- The array can have up to 50,000 numbers.
- Values can be negative or large, so `2 * nums[j]` may need 64-bit math.

### Sample (Input/Output)
Example 1
```
Input:  nums = [1,3,2,3,1]
Output: 2
Explanation: The reverse pairs are (1,4) and (3,4), because 3 > 2*1.
```

Example 2
```
Input:  nums = [2,4,3,5,1]
Output: 3
Explanation: Pairs are (0,4), (1,4), and (3,4).
```

Example 3
```
Input:  nums = [1,2,3,4]
Output: 0
Explanation: No element is more than twice any later element.
```

### Simple idea
Use merge sort (a method that splits the array, sorts pieces, and merges them back). While merging, the left half and right half are already sorted. That makes it easy to count how many right-half values are small enough to form a reverse pair with each left-half value.

### Real-life analogy
Imagine two sorted piles of papers. If an earlier pile's paper is more than double a later pile's paper, then it will also be more than double all even smaller papers in that later pile. Sorting helps us count in one sweep.

### Procedure (what to do)
1. Split the array into left and right halves until pieces are size 1.
2. Recursively count reverse pairs inside left half and inside right half.
3. Before merging, count cross pairs: for each value in left half, move pointer `j` in right half while `left[i] > 2 * right[j]`. Add `j` (number of valid right items) to the answer.
4. Because left half is sorted, `j` does not need to go back. This keeps counting fast.
5. Merge the two halves into normal sorted order and return the total count.

### Pseudo-code
```text
function sortAndCount(arr, left, right):
    if size <= 1: return 0
    mid = middle
    count = sortAndCount(left half) + sortAndCount(right half)

    j = mid
    for i from left to mid-1:
        while j < right and arr[i] > 2*arr[j]:
            j = j + 1
        count = count + (j - mid)

    merge left and right in sorted order
    return count
```

### Step-by-step data changes (example)
Sample: `nums = [1,3,2,3,1]`

| Step | Left half | Right half | Cross-pair check | Count added | Note |
|------|-----------|------------|------------------|-------------|------|
| split | [1,3] | [2,3,1] | recurse into parts | 0 | break into small pieces |
| merge [2],[3],[1] | [3] | [1] | 3 > 2*1 | +1 | pair (3,1) |
| merge [2,3],[1] | [2,3] | [1] | 2 > 2? no, 3 > 2 yes | +1 | pair (3,1) in that merge |
| merge [1,3],[1,2,3] | [1,3] | [1,2,3] | 1 > 2? no, 3 > 2 yes for right value 1 | +1 | pair (3,1) across halves |

Total = 2. (The exact split order may vary by implementation, but total count is the same.)

### Easy way to remember
- Sort gives order, and order makes counting easier.
- Count cross pairs before merging.
- Use `j` as a moving pointer; it never goes back in the same merge step.
- Check `arr[i] > 2*arr[j]` with 64-bit math.
- Every pair is counted once, at the level where it crosses halves.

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
You are given bar heights in a histogram. Each bar has width 1 and stands next to the others. You want to find the largest rectangle area that can fit inside these bars.

**Real-life example:** Imagine buildings of different heights standing in a row. You want to place the biggest rectangular billboard that fits fully inside the skyline shape.

**What we need to return:** The maximum rectangle area.

**Input/constraints in plain words:**
- `heights` is a list of non-negative integers.
- Each bar has width 1.
- The list can have up to 100,000 bars, so the solution must be fast.
- The rectangle must stay inside the bars.

### Sample (Input/Output)
Example 1
```
Input:  heights = [2,1,5,6,2,3]
Output: 10
Explanation: Bars with heights 5 and 6 form a rectangle of height 5 and width 2, area 10.
```

Example 2
```
Input:  heights = [2,4]
Output: 4
Explanation: The single bar of height 4 gives area 4.
```

Example 3
```
Input:  heights = [6,2,5,4,5,1,6]
Output: 12
Explanation: Bars at indices 2,3,4 form height 4 over width 3, area 12.
```

### Simple idea
We use a stack (a list where you add/remove from the top) that keeps bar indexes in increasing height order. When we see a bar that is shorter than the bar on top of the stack, it means the top bar's rectangle cannot extend further to the right. So we pop it and calculate its area.

### Real-life analogy
Think of people standing in a row by height in increasing order. When a shorter person arrives, all taller people before them know their "right boundary" has arrived. They can now measure the widest space where they were the shortest.

### Procedure (what to do)
1. Add a sentinel height `0` at the end. This forces remaining bars in the stack to be processed.
2. Create an empty stack for indexes.
3. Go through each index `i` and height `h = heights[i]`.
4. While stack is not empty and `heights[top of stack] > h`, pop the top. Let its height be `poppedHeight`.
5. The width for popped bar is `i` if stack becomes empty, otherwise `i - stack.top() - 1`. This is because the new top is the nearest smaller bar on the left, and `i` is the nearest smaller bar on the right.
6. Update best area with `poppedHeight * width`.
7. Push current index `i` onto the stack.
8. After the loop, return the best area.

### Pseudo-code
```text
heights.append(0)  // sentinel
stack = empty
best = 0

for i from 0 to end:
    while stack not empty and heights[stack.top] > heights[i]:
        h = heights[stack.pop]
        left boundary = stack.top if exists else -1
        width = i - left boundary - 1
        best = max(best, h * width)
    stack.push(i)

return best
```

### Step-by-step data changes (example)
Sample: `heights = [2,1,5,6,2,3]` (with sentinel 0 at end)

| Step | i, height | Stack before (heights) | Pop? | Area calculated | Best area |
|------|-----------|------------------------|------|-----------------|-----------|
| 1 | 0,2 | [] | No | - | 0 |
| 2 | 1,1 | [2] | Pop 2: width 1 | 2*1=2 | 2 |
| 3 | 2,5 | [1] | No | - | 2 |
| 4 | 3,6 | [1,5] | No | - | 2 |
| 5 | 4,2 | [1,5,6] | Pop 6: width 1, Pop 5: width 2 | 6, 10 | 10 |
| 6 | 5,3 | [1,2] | No | - | 10 |
| 7 | 6,0 | [1,2,3] | Pop 3,2,1 | 3, 4, 6 | 10 |

### Easy way to remember
- Stack keeps increasing heights.
- A smaller current bar means "right boundary found" for taller bars.
- Pop, calculate width, update area.
- Sentinel 0 cleans up everything at the end.
- Each bar is pushed and popped once.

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
You are given a grid filled with `'0'` and `'1'`. You want the biggest rectangle made only of `'1'`s. The rectangle's area is `height * width`.

**Real-life example:** Imagine a floor map where `1` means clean tile and `0` means broken tile. You want the largest rectangular carpet that covers only clean tiles.

**What we need to return:** The area of the largest rectangle containing only `'1'`.

**Input/constraints in plain words:**
- `matrix` is a 2D grid of characters `'0'` and `'1'`.
- The grid can be up to 200 rows and 200 columns (or similar size).
- We need an efficient way, not checking every possible rectangle by brute force.
- If the grid is empty, return 0.

### Sample (Input/Output)
Example 1
```
Input:
matrix = [
  ["1","0","1","0","0"],
  ["1","0","1","1","1"],
  ["1","1","1","1","1"],
  ["1","0","0","1","0"]
]
Output: 6
Explanation: The rectangle of height 2 and width 3 in the bottom-right area gives area 6.
```

Example 2
```
Input: matrix = [["0"]]
Output: 0
Explanation: There are no 1s.
```

Example 3
```
Input: matrix = [["1"]]
Output: 1
Explanation: A single 1 gives area 1.
```

### Simple idea
For each row, build a histogram (bar chart) of how many consecutive `1`s are above each column, including the current row. Then run the "Largest Rectangle in Histogram" algorithm on that histogram. The best histogram rectangle over all rows is the answer.

### Real-life analogy
Imagine stacking clean blocks column by column. If a column gets a broken tile (`0`), that stack falls to zero. At every row, look at the skyline of stacks and find the biggest rectangle you can fit.

### Procedure (what to do)
1. Create a `heights` array of length `cols`, filled with 0.
2. For each row, update `heights[c]` for every column `c`:
   - If `matrix[row][c] == '1'`, do `heights[c] += 1`.
   - If it is `'0'`, set `heights[c] = 0`.
3. Now `heights` is a histogram where each bar means consecutive 1s ending at this row.
4. Compute the largest rectangle area in this histogram using a monotonic stack (a stack that keeps heights in increasing order).
5. Keep the maximum area across all rows.
6. Return that maximum area.

### Pseudo-code
```text
heights = array of zeros with length cols
best = 0

for each row in matrix:
    for each col:
        if cell is '1': heights[col] += 1
        else: heights[col] = 0

    best = max(best, largestRectangleArea(heights))

return best
```

### Step-by-step data changes (example)
Sample matrix from Example 1:

| Row | heights after update | Largest rectangle in this histogram | Best so far |
|-----|----------------------|-------------------------------------|-------------|
| 0 | [1,0,1,0,0] | 1 | 1 |
| 1 | [2,0,2,1,1] | 3 | 3 |
| 2 | [3,1,3,2,2] | 6 | 6 |
| 3 | [4,0,0,3,0] | 4 | 6 |

The answer is `6`.

### Easy way to remember
- Each row becomes a histogram base.
- `1` grows the column height, `0` resets it.
- Reuse the histogram rectangle trick.
- Take the best answer among all rows.
- Each row is processed quickly.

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

****  
**File:** [100-lfu-cache.md](100-lfu-cache.md)

### Problem
Design a cache with a fixed capacity, like LRU, but with a different eviction rule.

- `get(key)`: return value if key exists, else `-1`. If found, its use count increases by 1.
- `put(key, value)`: insert or update the key. This also counts as one use. If cache is full, remove the key with the smallest use count. If there is a tie (same use count), remove the least recently used among them.

- **Real-life example:** Imagine a small bookshelf with room for 2 books. You keep books you read most often. If two books were read equally often, you remove the one you haven't touched recently.
- **What we need to return:** A working data structure/class with O(1) average time for `get` and `put`.
- **Input/constraints in plain words:**
  - `capacity` can be 0 or more.
  - Many operations are performed.
  - Eviction rule: least frequently used first, then least recently used.

### Sample (Input/Output)
Example 1
```
Input: capacity = 2
operations: put(1,1), put(2,2), get(1), put(3,3), get(2), get(3), put(4,4), get(1), get(3), get(4)
Output: 1, -1, 3, -1, 3, 4
Explanation:
get(1) makes key 1 frequency 2.
put(3,3) evicts key 2 (frequency 1).
get(3) makes key 3 frequency 2.
put(4,4) evicts key 1 because among freq 2 keys, key 1 is least recent.
```

Example 2
```
Input: capacity = 1
operations: put(2,1), put(2,2), get(2), put(3,3), get(2), get(3)
Output: 2, -1, 3
Explanation: Updating key 2 keeps one entry; after get(2) its count is 2, but put(3) still evicts it because it is the only key.
```

Example 3
```
Input: capacity = 0
operations: put(1,1), get(1)
Output: -1
Explanation: With zero capacity nothing can be stored.
```

### Simple idea
Keep three pieces of information:
- `values`: key -> {value, frequency, position in its frequency list}
- `freqKeys`: frequency -> list of keys in that frequency, with most recent at back and least recent at front
- `minFreq`: the current smallest frequency in the cache

When a key is used, move it from frequency `f` list to frequency `f+1` list. When cache is full, evict the front key from `minFreq` list.

### Real-life analogy
Imagine boxes labeled by "how many times used": box 1, box 2, box 3... Inside each box, books are arranged by recent use. You always throw out the oldest book from the lowest-numbered non-empty box.

### Procedure (what to do)
1. **Store key info.** For each key, store value, current frequency, and an iterator/pointer to its place in the frequency list.
2. **`get(key)`:** If missing, return -1. Otherwise get value, increase its frequency, return value.
3. **`put(key, value)` existing key:** Update value and increase frequency.
4. **`put(key, value)` new key, cache full:** Remove the least recently used key from the `minFreq` bucket (front of that list). Remove it from key map.
5. **Insert new key:** Put it in frequency 1 bucket at back, set `minFreq = 1`.
6. **Increase frequency helper:** Remove key from old frequency list. If that list becomes empty and it was `minFreq`, increase `minFreq` by 1. Add key to `freq+1` list at back and update its stored iterator.

### Pseudo-code
```text
get(key):
    if key not present: return -1
    value = values[key].value
    increaseFreq(key)
    return value

put(key, value):
    if capacity == 0: return
    if key exists:
        values[key].value = value
        increaseFreq(key)
        return
    if cache full:
        evict front key from freqKeys[minFreq]
        remove it from values
    insert key with freq = 1 into freqKeys[1]
    minFreq = 1

increaseFreq(key):
    remove key from freqKeys[f]
    if that list empty and minFreq == f: minFreq++
    add key to back of freqKeys[f+1]
    update key's freq and iterator
```

### Step-by-step data changes (example)
Capacity = 2

| Step | Operation | Freq 1 list (old->recent) | Freq 2 list (old->recent) | minFreq | Output | What happened |
|------|-----------|---------------------------|---------------------------|---------|--------|---------------|
| 1 | `put(1,1)` | [1] | [] | 1 | - | New key with freq 1 |
| 2 | `put(2,2)` | [1,2] | [] | 1 | - | New key with freq 1 |
| 3 | `get(1)` | [2] | [1] | 1 | 1 | Key 1 moved to freq 2 |
| 4 | `put(3,3)` | [3] | [1] | 1 | - | Cache full, evict front of freq 1: key 2 |
| 5 | `get(2)` | [3] | [1] | 1 | -1 | Missing |
| 6 | `get(3)` | [] | [1,3] | 2 | 3 | Key 3 moved to freq 2; freq 1 became empty |
| 7 | `put(4,4)` | [4] | [3] | 1 | - | Evict front of freq 2: key 1; insert key 4 at freq 1 |

### Easy way to remember
- **Frequency buckets:** keys with same use count stay together.
- **Front of minFreq bucket is victim:** least frequent and least recent among ties.
- **Use increases frequency:** move key up by one bucket.
- **New key starts at freq 1:** so `minFreq` becomes 1 after insert.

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
We have a list of numbers. Some numbers can be negative. We want the shortest continuous group of numbers whose total is at least `k`.

**Real-life example:** Imagine daily money changes in your wallet. Some days you gain money, some days you lose money. You want the smallest number of days in a row where your total gain is at least `k`.

**What we need to return:** The length of that shortest group. If no group is big enough, return `-1`.

**Input/constraints in plain words:**
- `nums` is the list of numbers.
- `k` is the target sum.
- The list can have up to `100000` numbers.
- Numbers can be negative, zero, or positive.

### Sample (Input/Output)
Example 1:
```
Input: nums = [1], k = 1
Output: 1
Explanation: The single element 1 already has sum >= 1.
```

Example 2:
```
Input: nums = [1, 2], k = 4
Output: -1
Explanation: The total sum is 3, which is less than 4, so no subarray works.
```

Example 3:
```
Input: nums = [2, -1, 2], k = 3
Output: 3
Explanation: The whole array sums to 3. No shorter subarray reaches 3.
```

### Simple idea
We keep a running total from the start of the array. This running total is called a prefix sum (total of numbers from beginning up to now). If running total at right end minus running total at left side is at least `k`, then the middle group has sum at least `k`. We keep useful old running totals in a line (called a deque, a line where we can remove from front or back) so we can find a short answer quickly.

### Real-life analogy
Think of checkpoints on a road showing how far you walked from the start. To know the distance between two checkpoints, subtract the earlier checkpoint from the later one. We keep only helpful checkpoints and throw away bad ones.

### Procedure (what to do)
1. **Make prefix sums.** Create array `P` where `P[0]=0` and `P[i]` is sum of first `i` numbers. This helps us get any group sum quickly: `sum(i..j) = P[j+1] - P[i]`.
2. **Use a deque for candidates.** The deque stores indexes of prefix sums. We want prefix sums in increasing order, because a smaller earlier prefix sum gives a bigger group sum.
3. **Check the front for an answer.** For current index `i`, if `P[i] - P[front] >= k`, we found a valid group. Update answer with length `i-front`. Remove front because using it later would make a longer group.
4. **Remove bad back candidates.** If the last prefix sum in deque is bigger than or equal to current `P[i]`, remove it. Current index is better because it is later and has smaller or equal prefix sum.
5. **Add current index.** Put `i` at the back of deque.
6. **Return result.** After checking all indexes, return best length, or `-1` if none found.

### Pseudo-code
```text
make prefix sum array P of length n+1
P[0] = 0
for each number, fill P

create empty deque
best = very large

for i from 0 to n:
    while deque not empty and P[i] - P[front] >= k:
        best = min(best, i - front)
        remove front

    while deque not empty and P[back] >= P[i]:
        remove back

    add i to back

if best is still very large: return -1
else return best
```

### Step-by-step data changes (example)
Example: `nums = [2, -1, 2], k = 3`
Prefix sums `P = [0, 2, 1, 3]`

| Step | i | P[i] | Deque before action | What happened | Answer |
|------|---|------|---------------------|---------------|--------|
| 1 | 0 | 0 | [] | Add 0 | inf |
| 2 | 1 | 2 | [0] | 2-0 < 3, so no answer. Add 1 | inf |
| 3 | 2 | 1 | [0,1] | P[1]=2 >= P[2]=1, remove 1. Add 2 | inf |
| 4 | 3 | 3 | [0,2] | 3-0 >= 3, answer becomes 3, remove 0. Add 3 | 3 |

Final answer is `3`.

### Easy way to remember
- Prefix sum lets you get group sum by subtraction.
- Front of deque gives shortest valid answer.
- Back of deque removes worse candidates.
- Each index goes in and out of deque only once.
- Negative numbers are why we need deque, not a normal sliding window.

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
We have a grid of numbers. We want to pick any rectangle inside it. The sum of numbers in that rectangle should be as big as possible, but it must not be more than `k`.

**Real-life example:** You have a budget `k` for buying items arranged in a grid display. You want the most value possible without going over your budget.

**What we need to return:** The best rectangle sum that is `<= k`.

**Input/constraints in plain words:**
- `matrix` is a 2D grid with `m` rows and `n` columns.
- `k` is the limit.
- Grid size is small enough for column-pair tricks (`m,n <= 100` in common versions).
- Numbers can be negative.

### Sample (Input/Output)
Example 1:
```
Input: matrix = [[1, 0, 1], [0, -2, 3]], k = 2
Output: 2
Explanation: The rectangle [[0, 1], [-2, 3]] sums to 2, which is the best not above 2.
```

Example 2:
```
Input: matrix = [[2, 2, -1]], k = 3
Output: 3
Explanation: The whole row sums to 2 + 2 - 1 = 3, which equals k and is the best.
```

Example 3:
```
Input: matrix = [[1, -1], [-1, 1]], k = 0
Output: 0
Explanation: The rectangle [1, -1] sums to 0, which equals k.
```

### Simple idea
If we fix left and right column, each row becomes one number: the sum of that row between those columns. Now the 2D problem becomes a 1D problem: find the best continuous sum not more than `k`. For the 1D problem, we use running sums and a sorted set (a container that keeps numbers in order) to quickly find a good previous running sum.

### Real-life analogy
Imagine squeezing many columns into one vertical strip total for each row. Then you only look up and down that strip to find the best part under budget.

### Procedure (what to do)
1. **Fix left column.** Start from column 0, then 1, and so on.
2. **Expand right column.** For each new right column, add values of that column into `rowSum` for every row. Now `rowSum[r]` is total of row `r` between left and right.
3. **Solve 1D problem.** For this `rowSum` array, find maximum subarray sum `<= k`.
4. **1D trick:** Keep `cur` as running sum. We want previous prefix `prev` such that `cur - prev <= k`, which means `prev >= cur-k`. Use `lower_bound` (find first number not smaller than target) in a sorted set.
5. **Update answer.** If found, `cur-prev` is a candidate. Insert `cur` into set.
6. **Repeat for all column pairs.** Keep the best answer.

### Pseudo-code
```text
best = very small
for left from 0 to cols-1:
    rowSum = array of zeros for each row
    for right from left to cols-1:
        for each row r:
            rowSum[r] += matrix[r][right]
        best = max(best, bestSubarrayNoMoreThanK(rowSum, k))
return best

function bestSubarrayNoMoreThanK(arr, k):
    set = {0}
    cur = 0
    ans = very small
    for x in arr:
        cur += x
        find smallest value in set >= cur-k
        if found: ans = max(ans, cur-found)
        insert cur into set
    return ans
```

### Step-by-step data changes (example)
Matrix `[[1,0,1],[0,-2,3]]`, `k=2`

| Left..Right | rowSum by rows | Best 1D sum <= 2 | Why |
|--------------|----------------|------------------|-----|
| 0..0 | [1,0] | 1 | best is 1 |
| 0..1 | [1,-2] | 1 | 1 is still best |
| 0..2 | [2,1] | 2 | whole strip gives 2 |
| 1..1 | [0,-2] | 0 | 0 is under limit |
| 1..2 | [1,1] | 2 | bottom row strip gives 2 |
| 2..2 | [1,3] | 1 | 1 is best under 2 |

Final answer is `2`.

### Easy way to remember
- Fix columns to reduce 2D to 1D.
- In 1D, running sum minus old running sum gives group sum.
- Need old sum close from below: `prev >= cur-k`.
- Sorted set helps find that old sum quickly.
- Start set with `0` for groups starting at first row.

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
We have a list of numbers and a number `k`. We want to count how many continuous groups have XOR equal to `k`.

**Real-life example:** Think of XOR like a special light-switch pattern. Each number flips some switches. You want how many continuous stretches end in exactly pattern `k`.

**What we need to return:** The number of subarrays whose XOR is exactly `k`.

**Input/constraints in plain words:**
- `arr` is the list of non-negative integers.
- `k` is the target XOR value.
- Array can be large (`10^5`).
- Count can be large, so use 64-bit integer in C++.

### Sample (Input/Output)
Example 1:
```
Input: arr = [4, 2, 2, 6, 4], k = 6
Output: 4
Explanation: The valid subarrays are [4,2], [4,2,2,6], [2,2,6], and [6].
```

Example 2:
```
Input: arr = [5, 6, 7, 8, 9], k = 5
Output: 2
Explanation: The valid subarrays are [5] and the whole array [5,6,7,8,9].
```

Example 3:
```
Input: arr = [1, 1, 1], k = 0
Output: 2
Explanation: The subarrays [1,1] at positions (0,1) and (1,2) both give XOR 0.
```

### Simple idea
XOR has a nice property: if you know XOR from start to `j` and start to `i-1`, you can get XOR of `i..j`. We keep a hash map (a fast lookup table) that stores how many times each prefix XOR value has appeared. For current prefix XOR `cur`, the needed previous prefix is `cur ^ k`.

### Real-life analogy
Imagine you keep receipts of your switch-pattern after every step. To get pattern `k` in the latest stretch, you look for an older receipt that combines with current receipt to make `k`.

### Procedure (what to do)
1. **Start map with zero.** Set `freq[0] = 1`. This means "before array starts, XOR is 0" and helps count groups starting at index 0.
2. **Keep current prefix XOR.** Start `cur = 0`, `ans = 0`.
3. **Process each number.** Do `cur = cur ^ x`.
4. **Find needed previous XOR.** We want old prefix `p` where `cur ^ p = k`. That means `p = cur ^ k`. Add `freq[p]` to answer.
5. **Store current XOR.** Increase `freq[cur]` by 1.
6. **Return answer.** After all numbers, `ans` is total count.

### Pseudo-code
```text
freq = empty map
freq[0] = 1
cur = 0
ans = 0

for each number x in arr:
    cur = cur XOR x
    need = cur XOR k
    ans = ans + freq[need] (0 if missing)
    freq[cur] = freq[cur] + 1

return ans
```

### Step-by-step data changes (example)
Example 1: `arr = [4,2,2,6,4], k = 6`

| Step | x | cur = cur^x | need = cur^k | Added to ans | ans | freq after |
|------|---|-------------|--------------|--------------|-----|------------|
| start | - | 0 | - | - | 0 | {0:1} |
| 1 | 4 | 4 | 2 | 0 | 0 | {0:1,4:1} |
| 2 | 2 | 6 | 0 | 1 | 1 | {0:1,4:1,6:1} |
| 3 | 2 | 4 | 2 | 0 | 1 | {0:1,4:2,6:1} |
| 4 | 6 | 2 | 4 | 2 | 3 | {0:1,4:2,6:1,2:1} |
| 5 | 4 | 6 | 0 | 1 | 4 | {0:1,4:2,6:2,2:1} |

Answer is `4`.

### Easy way to remember
- Prefix XOR works like prefix sum, but with XOR.
- Formula: need old prefix = `cur ^ k`.
- Map stores counts, not just yes/no.
- Always start with `freq[0]=1`.
- Add answer before adding current prefix.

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
We have a string and a number `k`. We want the longest continuous part of the string that has at most `k` different characters.

**Real-life example:** You have a fruit basket that can hold at most `k` different fruit types. You walk along a row of fruits and want the longest row section you can take without having more than `k` types.

**What we need to return:** The length of that longest valid substring (continuous part).

**Input/constraints in plain words:**
- `s` is the string.
- `k` is the maximum number of different characters allowed.
- String can be long (`10^5`).
- `k` can be 0.

### Sample (Input/Output)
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

### Simple idea
Use a sliding window (a moving start and end). Move right end to include characters. If the window has more than `k` different characters, move left end forward until it becomes valid again. A hash map keeps count of each character in the window.

### Real-life analogy
Imagine a train window showing a part of scenery. You widen it to the right. If you see too many different types of things for your rule, you move the left side forward until the view is allowed again.

### Procedure (what to do)
1. **Handle `k==0`.** If `k` is 0, answer is 0.
2. **Set window pointers.** `left = 0`, `best = 0`, and an empty count map.
3. **Move right pointer.** For each character `s[right]`, increase its count in the map.
4. **Shrink if invalid.** While map size (number of different chars) is more than `k`, remove `s[left]` from window by decreasing its count. If count becomes 0, remove it from map. Move `left` right.
5. **Update answer.** Now window is valid. Length is `right-left+1`. Update `best`.
6. **Continue until end.** Return `best`.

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

### Step-by-step data changes (example)
Example 1: `s = "eceba", k = 2`

| Step | right | char | Window | Different chars | Action | Best |
|------|-------|------|--------|-----------------|--------|------|
| 1 | 0 | e | "e" | 1 | valid | 1 |
| 2 | 1 | c | "ec" | 2 | valid | 2 |
| 3 | 2 | e | "ece" | 2 | valid | 3 |
| 4 | 3 | b | "eceb" | 3 | remove left chars until "ceb" | 3 |
| 5 | 4 | a | "ceba" | 3 | remove left chars until "eba" | 3 |

Answer is `3`.

### Easy way to remember
- Right side expands the window.
- Left side shrinks only when too many different characters.
- Map size tells how many different characters are inside.
- Remove keys when count becomes zero.
- Each character enters and leaves window once.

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
We have a list of non-negative numbers. We must split it into exactly `m` continuous parts. For any split, look at the sum of each part and take the biggest one. We want to make this biggest part as small as possible.

**Real-life example:** You have `m` workers and a line of tasks with different loads. Tasks must stay in order, and each worker takes a continuous chunk. You want to avoid giving any worker a too-heavy chunk.

**What we need to return:** The smallest possible value of the largest part sum.

**Input/constraints in plain words:**
- `nums` is the list of numbers.
- `m` is how many parts we must make.
- Numbers are non-negative.
- Array can be large, and sums can be big (use 64-bit in C++).

### Sample (Input/Output)
Example 1:
```
Input: nums = [7, 2, 5, 10, 8], m = 2
Output: 18
Explanation: Split as [7,2,5] and [10,8]. The larger sum is 14 vs 18, so the answer is 18.
```

Example 2:
```
Input: nums = [1, 2, 3, 4, 5], m = 2
Output: 9
Explanation: Best split is [1,2,3] and [4,5], giving max(6, 9) = 9.
```

Example 3:
```
Input: nums = [1, 4, 4], m = 3
Output: 4
Explanation: Every part is one element, so the largest is max(1, 4, 4) = 4.
```

### Simple idea
Instead of trying all cuts, guess an answer: "Can we keep every part sum <= `L`?" If yes, try smaller `L`. If no, try bigger `L`. This guessing method is binary search on the answer (keep halving the possible range). The check is greedy (take the simple best choice now): fill current part until next number would cross `L`.

### Real-life analogy
You are testing bag weight limits. If workers can carry bags with limit 20kg, maybe 18kg also works. If 10kg fails, 9kg will also fail. So you test limits smartly in the middle.

### Procedure (what to do)
1. **Set the range.** Lowest possible answer is `max(nums)` because one part must hold the biggest number. Highest is `sum(nums)` because one part can hold everything.
2. **Pick middle limit.** `mid = (lo+hi)/2`.
3. **Check if `mid` works.** Go left to right. Add numbers to current part. If adding next number makes sum > `mid`, start a new part. Count how many parts needed.
4. **Decide direction.** If parts needed <= `m`, `mid` is possible, try smaller: `hi = mid`. Otherwise `mid` is too small, try bigger: `lo = mid+1`.
5. **Stop when `lo == hi`.** That value is the answer.

### Pseudo-code
```text
lo = max(nums)
hi = sum(nums)

while lo < hi:
    mid = (lo + hi) / 2
    if canSplit(mid):
        hi = mid
    else:
        lo = mid + 1

return lo

function canSplit(limit):
    parts = 1
    currentSum = 0
    for x in nums:
        if currentSum + x > limit:
            parts = parts + 1
            currentSum = x
        else:
            currentSum = currentSum + x
    return parts <= m
```

### Step-by-step data changes (example)
Example 1: `nums=[7,2,5,10,8], m=2`

| Step | lo | hi | mid | Parts needed with limit mid | What happened | Next range |
|------|----|----|-----|-----------------------------|---------------|------------|
| 1 | 10 | 32 | 21 | 2 ([7,2,5]=14, [10,8]=18) | Works | hi=21 |
| 2 | 10 | 21 | 15 | 3 ([7,2,5]=14,[10],[8]) | Too small | lo=16 |
| 3 | 16 | 21 | 18 | 2 ([7,2,5]=14,[10,8]=18) | Works | hi=18 |
| 4 | 16 | 18 | 17 | 3 | Too small | lo=18 |
| 5 | 18 | 18 | - | - | stop | answer=18 |

### Easy way to remember
- Answer range is from biggest element to total sum.
- If a limit works, bigger limit also works.
- Greedy check: fill part until it would overflow.
- `parts <= m` means limit is good.
- Binary search finds the smallest good limit.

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
We have stalls at different positions on a line and `c` cows. We must place each cow in a stall. We want the cows to be as far apart as possible, in the worst case. So we maximize the minimum distance between any two cows.

**Real-life example:** You are placing security guards along a road. You want them spread out so no two guards are too close to each other.

**What we need to return:** The largest possible minimum distance.

**Input/constraints in plain words:**
- `stalls` gives stall positions.
- `c` is the number of cows.
- Each stall can hold at most one cow.
- Positions can be in any order in input.
- There are at least 2 stalls and 2 cows.

### Sample (Input/Output)
Example 1:
```
Input: stalls = [1, 2, 4, 8, 9], c = 3
Output: 3
Explanation: Place cows at 1, 4, 8. The gaps are 3 and 4, so the minimum is 3.
```

Example 2:
```
Input: stalls = [1, 2, 3, 4, 5], c = 2
Output: 4
Explanation: Place cows at 1 and 5 for a distance of 4, the largest possible.
```

Example 3:
```
Input: stalls = [1, 2, 8], c = 3
Output: 1
Explanation: With all three stalls used, the gaps are 1 and 6, so the minimum is 1.
```

### Simple idea
If distance `d` is possible, any smaller distance is also possible. If `d` is not possible, any bigger distance is also not possible. This yes/no pattern lets us binary search the answer. To check a distance, place the first cow at first stall and place next cow at the next stall that is at least `d` away.

### Real-life analogy
If you can place guards 5 meters apart, you can also place them 4 meters apart. But if 6 meters is impossible, 7 meters is impossible too. So you test the middle distance.

### Procedure (what to do)
1. **Sort stalls.** We need positions in order to place cows left to right.
2. **Set distance range.** `lo=1`, `hi=max(stall)-min(stall)`.
3. **Pick middle distance.** `mid`.
4. **Greedy check.** Put first cow at `stalls[0]`. For each next stall, if gap from last placed cow >= `mid`, place a cow there. Count cows placed.
5. **Decide direction.** If we placed at least `c` cows, `mid` works, save it and try bigger: `lo=mid+1`. If not, try smaller: `hi=mid-1`.
6. **Return saved answer.**

### Pseudo-code
```text
sort stalls
lo = 1
hi = last stall - first stall
ans = 0

while lo <= hi:
    mid = (lo + hi) / 2
    if canPlace(mid):
        ans = mid
        lo = mid + 1
    else:
        hi = mid - 1

return ans

function canPlace(dist):
    cows = 1
    lastPos = stalls[0]
    for each stall from second:
        if stall - lastPos >= dist:
            place cow here
            lastPos = stall
            cows++
    return cows >= c
```

### Step-by-step data changes (example)
Example 1: `stalls=[1,2,4,8,9], c=3`

| Step | lo | hi | mid | Placement check | Cows placed | Works? | ans |
|------|----|----|-----|-----------------|-------------|--------|-----|
| 1 | 1 | 8 | 4 | place at 1, then 8 | 2 | No | 0 |
| 2 | 1 | 3 | 2 | place at 1,4,8 | 3 | Yes | 2 |
| 3 | 3 | 3 | 3 | place at 1,4,8 | 3 | Yes | 3 |
| 4 | 4 | 3 | - | stop | - | - | 3 |

### Easy way to remember
- Sort stalls first.
- Binary search on distance.
- Greedy check places cows as early as possible.
- If possible, try bigger distance.
- If not possible, try smaller distance.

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
This file covers two very similar problems.

**Painter's Partition:** Boards are in a line. Each painter paints continuous boards. All painters work at the same time. We want to minimize the maximum work any painter gets.

**Allocate Books:** Books are in a line. Each student gets continuous books. We want to minimize the maximum pages any student gets.

**Real-life example:** You are dividing a line of tasks among workers. Tasks must stay in order. You do not want one worker to get a much heavier chunk than others.

**What we need to return:** The smallest possible value of the largest workload.

**Input/constraints in plain words:**
- `boards/pages` is the list of workloads.
- `k/m` is number of painters/students.
- Each item goes to exactly one worker.
- Items must be continuous for each worker.
- Sums can be large, use 64-bit in C++.

### Sample (Input/Output)
Example 1:
```
Input: boards = [10, 20, 30, 40], k = 2
Output: 60
Explanation: Painter 1 takes [10,20,30] = 60; painter 2 takes [40] = 40. Max is 60.
```

Example 2:
```
Input: boards = [10, 20, 30], k = 1
Output: 60
Explanation: One painter must paint everything, so the time is 60.
```

Example 3:
```
Input: boards = [10, 20, 30], k = 3
Output: 30
Explanation: Each painter takes one board; the maximum is 30.
```

### Simple idea
Guess a limit `L`: "Can one worker take at most `L`?" Then greedily fill workers from left to right. If we need too many workers, `L` is too small. If we need `k` or fewer, `L` works. Binary search finds the smallest working `L`.

### Real-life analogy
Suppose you set a backpack weight limit. You keep adding items in order until the next item would break the limit, then start a new backpack. If you need too many backpacks, increase the limit.

### Procedure (what to do)
1. **Set range.** `lo = max(item)` because no worker can avoid the biggest single item. `hi = sum(items)` because one worker can take everything.
2. **Pick mid limit.** Test `mid`.
3. **Greedy count.** Start with 1 worker and current sum 0. For each item, if current sum + item > mid, assign item to a new worker; else add to current worker.
4. **Check.** If workers needed <= k, limit works, so try smaller: `hi=mid`. Else try bigger: `lo=mid+1`.
5. **Return `lo`.**

### Pseudo-code
```text
lo = max(boards)
hi = sum(boards)

while lo < hi:
    mid = (lo + hi) / 2
    if workersNeeded(mid) <= k:
        hi = mid
    else:
        lo = mid + 1

return lo

function workersNeeded(limit):
    workers = 1
    current = 0
    for item in boards:
        if current + item > limit:
            workers++
            current = item
        else:
            current += item
    return workers
```

### Step-by-step data changes (example)
Example 1: `boards=[10,20,30,40], k=2`

| Step | lo | hi | mid | Workers needed | Works? | Next range |
|------|----|----|-----|----------------|--------|------------|
| 1 | 40 | 100 | 70 | 2 | Yes | hi=70 |
| 2 | 40 | 70 | 55 | 3 | No | lo=56 |
| 3 | 56 | 70 | 63 | 2 | Yes | hi=63 |
| 4 | 56 | 63 | 59 | 3 | No | lo=60 |
| 5 | 60 | 63 | 61 | 2 | Yes | hi=61 |
| 6 | 60 | 61 | 60 | 2 | Yes | hi=60 |
| 7 | 60 | 60 | - | - | stop | 60 |

### Easy way to remember
- Same as Split Array Largest Sum.
- Minimize the maximum workload.
- Range is max item to total sum.
- Greedy check counts workers.
- Fewer workers than allowed is okay.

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
We have an `n x n` matrix. Every row is sorted from small to big. Every column is also sorted from small to big. We want the `k`-th smallest number in the whole matrix.

**Real-life example:** Imagine books sorted by height in each row of a shelf and also sorted in each column. You want the 8th shortest book overall without taking all books out and sorting everything again.

**What we need to return:** The value of the k-th smallest element.

**Input/constraints in plain words:**
- `matrix` is `n x n`.
- Each row is sorted.
- Each column is sorted.
- `k` is between 1 and `n*n`.
- Values can be negative.

### Sample (Input/Output)
Example 1:
```
Input: matrix = [[1, 5, 9], [10, 11, 13], [12, 13, 15]], k = 8
Output: 13
Explanation: Sorted order is 1,5,9,10,11,12,13,13,15. The 8th is 13.
```

Example 2:
```
Input: matrix = [[-5]], k = 1
Output: -5
Explanation: There is only one element.
```

Example 3:
```
Input: matrix = [[1, 2], [3, 4]], k = 2
Output: 2
Explanation: Sorted order is 1,2,3,4; the 2nd is 2.
```

### Simple idea
The answer is between smallest value (`top-left`) and largest value (`bottom-right`). Guess a middle value `mid`. Count how many numbers in matrix are <= `mid`. If count is at least `k`, answer is `mid` or smaller. If count is less than `k`, answer is bigger. Counting is fast because rows and columns are sorted.

### Real-life analogy
You guess a height limit and ask: "How many books are this height or shorter?" If too many, your guess is high. If too few, your guess is low. You keep guessing in the middle.

### Procedure (what to do)
1. **Set value range.** `lo = matrix[0][0]`, `hi = matrix[n-1][n-1]`.
2. **Guess mid.** `mid = (lo+hi)/2`.
3. **Count numbers <= mid.** Start at bottom-left corner. If current value <= mid, all values above it in same column are also <= mid, so add `row+1` and move right. If current value > mid, move up.
4. **Binary search decision.** If count >= k, set `hi = mid`. Else set `lo = mid + 1`.
5. **Stop when lo==hi.** Return `lo`.

### Pseudo-code
```text
lo = matrix[0][0]
hi = matrix[n-1][n-1]

while lo < hi:
    mid = (lo + hi) / 2
    if countLessEqual(mid) >= k:
        hi = mid
    else:
        lo = mid + 1

return lo

function countLessEqual(mid):
    row = n-1, col = 0, count = 0
    while row >= 0 and col < n:
        if matrix[row][col] <= mid:
            count += row + 1
            col++
        else:
            row--
    return count
```

### Step-by-step data changes (example)
Example 1, `k=8`

| Step | lo | hi | mid | Count of numbers <= mid | Decision | New range |
|------|----|----|-----|--------------------------|----------|-----------|
| 1 | 1 | 15 | 8 | 3 | too few | lo=9 |
| 2 | 9 | 15 | 12 | 6 | too few | lo=13 |
| 3 | 13 | 15 | 14 | 8 | enough | hi=14 |
| 4 | 13 | 14 | 13 | 8 | enough | hi=13 |
| 5 | 13 | 13 | - | - | stop | answer=13 |

### Easy way to remember
- Binary search on value, not index.
- Bottom-left staircase walk counts fast.
- `count >= k` means go left/down in value range.
- `count < k` means go right/up in value range.
- Answer is first value with enough count.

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
We have a list of numbers. Pick any two numbers and look at their distance `|a-b|`. If we list distances of all pairs from smallest to biggest, we want the k-th one.

**Real-life example:** Imagine houses on a road. You can measure distance between any two houses. You want the k-th smallest distance among all house pairs.

**What we need to return:** The k-th smallest pair distance.

**Input/constraints in plain words:**
- `nums` is the array.
- `k` tells which smallest distance to return.
- Array can have up to `10^4` numbers, so checking all pairs directly is too much memory/time in bad ways.
- Distances are absolute differences.

### Sample (Input/Output)
Example 1:
```
Input: nums = [1, 3, 1], k = 1
Output: 0
Explanation: Pair distances are 0, 2, 2. The 1st smallest is 0.
```

Example 2:
```
Input: nums = [1, 1, 1], k = 2
Output: 0
Explanation: All three pairs have distance 0.
```

Example 3:
```
Input: nums = [1, 6, 1], k = 3
Output: 5
Explanation: Pair distances are 0, 5, 5. The 3rd smallest is 5.
```

### Simple idea
Do not create all pair distances. Guess a distance `d` and count how many pairs have distance <= `d`. If count is at least `k`, `d` is enough, try smaller. If count is less than `k`, try bigger. Counting is fast after sorting the array using two pointers (two indexes moving forward).

### Real-life analogy
Instead of measuring every pair and writing all results, you ask: "How many house pairs are within 5 km?" If enough pairs, try 4 km. If not enough, try 6 km.

### Procedure (what to do)
1. **Sort array.** Sorting makes close values near each other.
2. **Set range.** `lo=0`, `hi=max(nums)-min(nums)`.
3. **Guess mid distance.** 
4. **Count pairs with difference <= mid.** Use `left` and `right`. For each `right`, move `left` forward while `nums[right]-nums[left] > mid`. Then all pairs `(left..right-1, right)` are valid. Add `right-left`.
5. **Binary search decision.** If count >= k, `hi=mid`. Else `lo=mid+1`.
6. **Return `lo`.**

### Pseudo-code
```text
sort nums
lo = 0
hi = nums[last] - nums[first]

while lo < hi:
    mid = (lo + hi) / 2
    if countPairs(mid) >= k:
        hi = mid
    else:
        lo = mid + 1

return lo

function countPairs(limit):
    count = 0
    left = 0
    for right from 0 to n-1:
        while nums[right] - nums[left] > limit:
            left++
        count += right - left
    return count
```

### Step-by-step data changes (example)
Example 3 sorted: `nums=[1,1,6], k=3`

| Step | lo | hi | mid | Pairs with distance <= mid | Count >= 3? | New range |
|------|----|----|-----|----------------------------|-------------|-----------|
| 1 | 0 | 5 | 2 | only (1,1) => 1 pair | No | lo=3 |
| 2 | 3 | 5 | 4 | only (1,1) => 1 pair | No | lo=5 |
| 3 | 5 | 5 | - | stop | - | answer=5 |

You can also see mid=5 gives pairs (1,1),(1,6),(1,6) = 3 pairs.

### Easy way to remember
- Sort first.
- Binary search the distance.
- Two pointers count pairs within distance.
- `count >= k` means distance can be smaller or equal.
- Never store all pairs.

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
We have a matrix where each row is sorted from small to big. The columns are not fully sorted like problem 18. We want the median, which means the middle value when all numbers are seen in sorted order.

**Real-life example:** You have several sorted lists of test scores from different classes. You want the middle score overall without merging all lists into one big list.

**What we need to return:** The median value.

**Input/constraints in plain words:**
- Matrix has `R` rows and `C` columns.
- Each row is sorted.
- Total number of elements is usually odd, so one middle value exists.
- Values can be negative.

### Sample (Input/Output)
Example 1:
```
Input: matrix = [[1, 3, 5], [2, 6, 9], [3, 6, 9]]
Output: 5
Explanation: Sorted values are 1,2,3,3,5,6,6,9,9. The middle (5th) is 5.
```

Example 2:
```
Input: matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
Output: 5
Explanation: The middle of 1..9 is 5.
```

Example 3:
```
Input: matrix = [[7, 10, 20]]
Output: 10
Explanation: With one row, the median is the middle element.
```

### Simple idea
The median is the value at position `need = (R*C)/2 + 1` in sorted order. Guess a value `mid`. Count how many numbers in the whole matrix are <= `mid`. Since each row is sorted, we can count in each row quickly using `upper_bound` (find first position greater than `mid`). If total count is at least `need`, median is `mid` or smaller. Otherwise bigger.

### Real-life analogy
You guess a score and ask every class: "How many students scored <= this?" Add them up. If enough students, your guess is high enough. If not, guess higher.

### Procedure (what to do)
1. **Find needed position.** `need = (R*C)/2 + 1`.
2. **Set value range.** `lo` is smallest of first elements in rows, `hi` is largest of last elements in rows.
3. **Guess mid.** 
4. **Count <= mid in every row.** For each row, `upper_bound` gives how many elements are <= mid. Add all row counts.
5. **Binary search decision.** If count >= need, `hi = mid`. Else `lo = mid + 1`.
6. **Return `lo`.**

### Pseudo-code
```text
need = (R*C)/2 + 1
lo = min of row first elements
hi = max of row last elements

while lo < hi:
    mid = (lo + hi) / 2
    count = 0
    for each row:
        count += number of elements <= mid in row

    if count >= need:
        hi = mid
    else:
        lo = mid + 1

return lo
```

### Step-by-step data changes (example)
Example 1, `need=5`

| Step | lo | hi | mid | Row counts <= mid | Total count | Decision | New range |
|------|----|----|-----|-------------------|-------------|----------|-----------|
| 1 | 1 | 9 | 5 | [3,1,1] | 5 | enough | hi=5 |
| 2 | 1 | 5 | 3 | [2,1,1] | 4 | too few | lo=4 |
| 3 | 4 | 5 | 4 | [2,1,1] | 4 | too few | lo=5 |
| 4 | 5 | 5 | - | - | - | stop | answer=5 |

### Easy way to remember
- Median means middle position.
- Binary search on value range.
- Each row is sorted, so use upper_bound.
- Count enough means go lower.
- Count too small means go higher.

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
You have gas stations on a road. The distance between two nearby stations can be big. You are allowed to add `k` new stations anywhere on the road. After adding them, look at every gap between two nearby stations. We want the biggest gap to be as small as possible.

**Real-life example:** Imagine water taps on a long street. You can add a few more taps. You want no person to be too far from the next tap.

**What we need to return:** The smallest possible value of the biggest gap.

**Input/constraints in plain words:**
- `stations` is a list of station positions on a line.
- `k` is how many new stations you can add.
- New stations can be placed at decimal positions, like 4.5.
- Stations are already on the road; we only add new ones.
- A very small decimal error (like 0.000001) is accepted.

### Sample (Input/Output)
Example 1:
```
Input: stations = [1, 2, 3, 4, 5], k = 1
Output: 1.0
Explanation: All gaps are already 1. Adding 1 station cannot make the biggest gap smaller than 1.
```

Example 2:
```
Input: stations = [1, 10], k = 1
Output: 4.5
Explanation: Put one station at 5.5. The gap of 9 becomes 4.5 and 4.5.
```

Example 3:
```
Input: stations = [1, 10], k = 2
Output: 3.0
Explanation: Put stations at 4 and 7. Gaps become 3, 3, 3.
```

### Simple idea
Instead of choosing positions directly, guess a gap size `d`. Ask: "If I do not allow any gap bigger than `d`, how many new stations do I need?" If I need `k` or fewer, `d` is possible. If a small `d` is possible, a bigger `d` is also possible. So we can try middle values again and again to find the smallest possible `d`. This trying-middle-values method is called binary search on the answer (a way to quickly find a value by checking the middle).

### Real-life analogy
Think of cutting a long rope into pieces. If every piece must be at most 3 meters, a very long rope needs more cuts. If you allow 10 meters, you need fewer cuts. We want the smallest allowed piece size that needs at most `k` cuts.

### Procedure (what to do)
1. **Sort station positions.** We only care about gaps between neighbors.
2. **Find the biggest current gap.** Call it `hi`. The answer is between `0` and `hi`.
3. **Pick a middle gap `mid`.** This is our guess for the allowed maximum gap.
4. **Count needed stations for `mid`.** For each original gap `g`, split it into pieces of size at most `mid`. The number of new stations inside this gap is `ceil(g / mid) - 1`. For example, gap 9 with `mid = 4.5` needs `ceil(9/4.5)-1 = 1`.
5. **Decide the search direction.** If total needed stations `<= k`, `mid` is possible, so try smaller: `hi = mid`. Otherwise `mid` is too strict, so try bigger: `lo = mid`.
6. **Repeat many times.** Because `mid` can be decimal, repeat about 100 times for good accuracy.
7. **Return `hi`.** After enough repeats, `hi` is very close to the best answer.

### Pseudo-code
```text
sort stations
lo = 0
hi = biggest gap between neighboring stations

repeat 100 times:
    mid = (lo + hi) / 2
    needed = 0
    for each gap g between neighbors:
        needed = needed + ceil(g / mid) - 1
        if needed > k: break

    if needed <= k:
        hi = mid        # mid is possible, try smaller
    else:
        lo = mid        # mid is too small, need bigger gap

return hi
```

### Step-by-step data changes (example)
Example 2: `stations = [1, 10]`, `k = 1`, original gap `g = 9`.

| Step | Current guess `mid` | Stations needed `ceil(9/mid)-1` | Needed <= 1? | What happened |
|------|----------------------|----------------------------------|--------------|---------------|
| 1 | 4.5 | 1 | Yes | Possible, try smaller: `hi = 4.5` |
| 2 | 2.25 | 3 | No | Too strict, try bigger: `lo = 2.25` |
| 3 | 3.375 | 2 | No | Still too strict: `lo = 3.375` |
| 4 | 3.9375 | 2 | No | Still too strict: `lo = 3.9375` |
| 5 | 4.21875 | 2 | No | Close, but still not enough: `lo = 4.21875` |
| ... | ... | ... | ... | Keeps getting closer to 4.5 |
| Final | ~4.5 | 1 | Yes | Answer is `4.5` |

### Easy way to remember
- **Guess and check:** guess a gap, count stations needed.
- **Bigger gap = easier:** if a gap limit works, any larger limit also works.
- **Cut formula:** gap `g`, limit `d` needs `ceil(g/d)-1` new stations.
- **Decimal search:** repeat many times instead of looking for an exact whole number.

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
You have two words. You want to change the first word into the second word. You can do three actions, and each action costs 1 step:

- **Insert** a letter.
- **Delete** a letter.
- **Replace** a letter with another letter.

**Real-life example:** You typed "horse" but wanted "ros". You can fix it by changing, deleting, or adding letters, like editing a message before sending.

**What we need to return:** The smallest number of steps needed.

**Input/constraints in plain words:**
- Two strings: `word1` and `word2`.
- They can be empty.
- Length is usually up to 500.
- Letters are lowercase English letters.

### Sample (Input/Output)
Example 1:

```text
Input: word1 = "horse", word2 = "ros"
Output: 3
Explanation: horse -> rorse (replace h with r) -> rose (delete r) -> ros (delete e).
```

Example 2:

```text
Input: word1 = "intention", word2 = "execution"
Output: 5
Explanation: intention -> inention (delete t) -> enention (replace i with e)
-> exention (replace n with x) -> exection (replace n with c) -> execution (insert u).
```

Example 3 (empty string):

```text
Input: word1 = "", word2 = "abc"
Output: 3
Explanation: Insert a, b, c. Three inserts are needed.
```

### Simple idea
Use a table to remember answers for smaller starting parts of the strings. `dp[i][j]` means: minimum steps to change first `i` letters of `word1` into first `j` letters of `word2`. DP means "Dynamic Programming" - a fancy name for "remember small answers in a table".

### Real-life analogy
Think of editing a draft into a final message. You compare the draft up to some point and the final message up to some point. If the last letters already match, no extra edit. If not, you try the cheapest fix: delete, insert, or replace.

### Procedure (what to do)
1. **Make a table.** Create `(m+1) x (n+1)` cells, where `m` and `n` are string lengths. The extra row and column are for empty strings.
2. **Fill the first column.** `dp[i][0] = i` because changing `i` letters into empty needs `i` deletes.
3. **Fill the first row.** `dp[0][j] = j` because changing empty into `j` letters needs `j` inserts.
4. **Fill other cells.** For each pair of letters `word1[i-1]` and `word2[j-1]`, check if they match.
5. **If letters match:** `dp[i][j] = dp[i-1][j-1]`. No new edit needed.
6. **If letters do not match:** take 1 + minimum of delete (`dp[i-1][j]`), insert (`dp[i][j-1]`), replace (`dp[i-1][j-1]`).
7. **Answer is bottom-right cell.** `dp[m][n]` is the final answer.

### Pseudo-code
```text
make dp table of size (m+1) x (n+1)
set first row = 0..n
set first column = 0..m

for i from 1 to m:
    for j from 1 to n:
        if word1[i-1] == word2[j-1]:
            dp[i][j] = dp[i-1][j-1]
        else:
            dp[i][j] = 1 + min(
                dp[i-1][j],    # delete
                dp[i][j-1],    # insert
                dp[i-1][j-1]   # replace
            )

return dp[m][n]
```

### Step-by-step data changes (example)
Example 1: `word1 = "horse"`, `word2 = "ros"`.

| Step | Cell | Comparing | Value | What happened |
|------|------|-----------|-------|---------------|
| 1 | `dp[0][0..3]` | empty vs "",r,ro,ros | 0,1,2,3 | Empty word1 needs inserts |
| 2 | `dp[1..5][0]` | h,ho,... vs empty | 1..5 | Empty word2 needs deletes |
| 3 | `dp[1][1]` | `h` vs `r` | 1 | Different: replace h with r |
| 4 | `dp[2][2]` | `ho` vs `ro` | 1 | `o==o`, take diagonal `dp[1][1]=1` |
| 5 | `dp[5][3]` | `horse` vs `ros` | 3 | Final answer after filling whole table |

Full table for clarity:

|   | "" | r | o | s |
|---|----|---|---|---|
| "" | 0 | 1 | 2 | 3 |
| h | 1 | 1 | 2 | 3 |
| ho | 2 | 2 | 1 | 2 |
| hor | 3 | 2 | 2 | 2 |
| hors | 4 | 3 | 3 | 2 |
| horse | 5 | 4 | 4 | 3 |

### Easy way to remember
- **Table of starting parts:** row = how much of word1, column = how much of word2.
- **Match = diagonal:** same last letter, no extra cost.
- **Mismatch = 1 + best move:** delete = up, insert = left, replace = diagonal.
- **Edges are easy:** empty string needs all inserts or all deletes.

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
You are given a text string `s` and a pattern `p`. You need to check if the **whole** text matches the **whole** pattern.

The pattern has two special characters:

- `.` (dot) matches any single character.
- `*` means "zero or more of the character just before it". For example, `a*` can be "", "a", "aa", and so on.

**Real-life example:** Think of a simple search pattern. `.` is like a blank card that can stand for any one letter. `a*` is like saying "you may have no `a`, or many `a`s".

**What we need to return:** `true` if the whole string matches, otherwise `false`.

**Input/constraints in plain words:**
- `s` is the text string.
- `p` is the pattern string.
- `s` and `p` can be empty.
- `*` always comes after a character or a dot in valid input.

### Sample (Input/Output)
Example 1:

```text
Input: s = "aa", p = "a*"
Output: true
Explanation: "a*" can become "aa" (two copies of a).
```

Example 2:

```text
Input: s = "ab", p = ".*"
Output: true
Explanation: "." can match "a", and "*" can repeat it, so ".*" can match "ab".
```

Example 3:

```text
Input: s = "mississippi", p = "mis*is*p*."
Output: false
Explanation: The pattern cannot match the whole text.
```

Example 4 (empty text):

```text
Input: s = "", p = "a*"
Output: true
Explanation: "a*" can match zero copies, so it matches empty string.
```

### Simple idea
Use a table `dp[i][j]`. It means: "Do the first `i` characters of `s` match the first `j` characters of `p`?" We fill this table using smaller answers we already know. DP means remembering small answers in a table.

### Real-life analogy
Imagine checking tickets at a gate with a flexible rule card. You check the text step by step. When the rule card says "repeat previous letter", you can either skip that rule or use it one more time if the current letter fits.

### Procedure (what to do)
1. **Make a table.** Create `(m+1) x (n+1)` table filled with false, where `m=len(s), n=len(p)`.
2. **Empty matches empty.** Set `dp[0][0] = true`.
3. **Fill first row.** Empty text can match patterns like `a*`, `a*b*`, etc. If `p[j-1] == '*'`, set `dp[0][j] = dp[0][j-2]` (use `x*` as zero times).
4. **Fill the table.** For each text char `s[i-1]` and pattern char `p[j-1]`, apply rules.
5. **Normal char or dot:** if they match (`p[j-1]=='.'` or same letter), copy diagonal: `dp[i][j] = dp[i-1][j-1]`.
6. **Star `*`:** look at char before star, `p[j-2]`. Option A: use `x*` zero times -> `dp[i][j-2]`. Option B: if `p[j-2]` matches `s[i-1]`, use one more char -> `dp[i-1][j]`. `dp[i][j]` is true if either option is true.
7. **Answer is bottom-right.** Return `dp[m][n]`.

### Pseudo-code
```text
dp[0][0] = true
for j from 2 to n:
    if p[j-1] == '*': dp[0][j] = dp[0][j-2]

for i from 1 to m:
    for j from 1 to n:
        if p[j-1] == '.' or p[j-1] == s[i-1]:
            dp[i][j] = dp[i-1][j-1]
        else if p[j-1] == '*':
            zero = dp[i][j-2]                 # use x* zero times
            more = (p[j-2] == '.' or p[j-2] == s[i-1]) and dp[i-1][j]
            dp[i][j] = zero or more

return dp[m][n]
```

### Step-by-step data changes (example)
Example 1: `s = "aa"`, `p = "a*"`.

| Step | Cell | Comparing | Value | What happened |
|------|------|-----------|-------|---------------|
| 1 | `dp[0][0]` | empty vs empty | true | Empty matches empty |
| 2 | `dp[0][2]` | empty vs `a*` | true | `a*` can become empty |
| 3 | `dp[1][1]` | `a` vs `a` | true | Same letter, diagonal was true |
| 4 | `dp[1][2]` | `a` vs `a*` | true | `a*` can be "a" (one copy) |
| 5 | `dp[2][2]` | `aa` vs `a*` | true | `a*` can take one more `a` |

Table:

|   | "" | a | a* |
|---|----|---|----|
| "" | T | F | T |
| a  | F | T | T |
| aa | F | F | T |

### Easy way to remember
- **Dot is easy:** it matches any one character.
- **Star has two choices:** zero times, or one more time if it fits.
- **Zero times looks left by 2:** `dp[i][j-2]`.
- **One more time looks up:** `dp[i-1][j]`, but only if current char matches the char before `*`.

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
You are given a text string `s` and a pattern string `p`. You need to check if the **whole** text matches the **whole** pattern.

The pattern has two special characters:

- `?` matches exactly one character (any character).
- `*` matches any sequence of characters, including empty sequence.

**Real-life example:** Think of searching files. `?` is like one unknown letter in a name. `*` is like "anything can be here", even nothing.

**What we need to return:** `true` if the whole string matches, otherwise `false`.

**Input/constraints in plain words:**
- `s` is the text string.
- `p` is the pattern string.
- `s` and `p` can be empty.
- Pattern can contain letters, `?`, and `*`.

### Sample (Input/Output)
Example 1:

```text
Input: s = "aa", p = "*"
Output: true
Explanation: "*" can match the whole text "aa".
```

Example 2:

```text
Input: s = "cb", p = "?a"
Output: false
Explanation: "?" matches "c", but then "a" must match "b", which fails.
```

Example 3:

```text
Input: s = "adceb", p = "*a*b"
Output: true
Explanation: The first "*" matches "adc", then "a", then "*" matches "e", then "b".
```

Example 4:

```text
Input: s = "acdcb", p = "a*c?b"
Output: false
Explanation: After matching the middle, the last "?b" cannot cover "cb" correctly.
```

### Simple idea
Use a table `dp[i][j]`. It means: "Do the first `i` characters of `s` match the first `j` characters of `p`?" We fill it using smaller answers. DP means remembering small answers in a table.

### Real-life analogy
Imagine matching a name with a template card. `?` means exactly one unknown letter. `*` is a stretchy blank that can cover nothing or many letters. You check step by step and remember what already matched.

### Procedure (what to do)
1. **Make a table.** Create `(m+1) x (n+1)` table filled with false, where `m=len(s), n=len(p)`.
2. **Empty matches empty.** Set `dp[0][0] = true`.
3. **Fill first row.** Empty text can match a pattern made of only stars. If `p[j-1] == '*'`, set `dp[0][j] = dp[0][j-1]`.
4. **Fill other cells.** For each `s[i-1]` and `p[j-1]`, use the matching rule.
5. **If pattern char is `*`:** it can match nothing (`dp[i][j-1]`) or eat one more text char (`dp[i-1][j]`). So `dp[i][j] = dp[i-1][j] or dp[i][j-1]`.
6. **If pattern char is `?` or same letter:** copy diagonal `dp[i-1][j-1]`.
7. **Otherwise false.** Return `dp[m][n]`.

### Pseudo-code
```text
dp[0][0] = true
for j from 1 to n:
    if p[j-1] == '*': dp[0][j] = dp[0][j-1]

for i from 1 to m:
    for j from 1 to n:
        if p[j-1] == '*':
            dp[i][j] = dp[i-1][j] or dp[i][j-1]   # eat char or match empty
        else if p[j-1] == '?' or p[j-1] == s[i-1]:
            dp[i][j] = dp[i-1][j-1]
        else:
            dp[i][j] = false

return dp[m][n]
```

### Step-by-step data changes (example)
Example 3: `s = "adceb"`, `p = "*a*b"` (short view).

| Step | Cell | Comparing | Value | What happened |
|------|------|-----------|-------|---------------|
| 1 | `dp[0][0]` | empty vs empty | true | Base case |
| 2 | `dp[0][1]` | empty vs `*` | true | `*` can match empty |
| 3 | `dp[1][1]` | `a` vs `*` | true | `*` can match "a" |
| 4 | `dp[1][2]` | `a` vs `*a` | true | `*` empty, then `a==a` |
| 5 | `dp[5][4]` | `adceb` vs `*a*b` | true | Whole string matches whole pattern |

Small table:

|   | "" | * | a | * | b |
|---|----|---|---|---|---|
| "" | T | T | F | F | F |
| a | F | T | T | T | F |
| adceb | F | T | F | T | T |

(The middle rows are skipped in display, but DP fills them all.)

### Easy way to remember
- **`?` is simple:** matches exactly one char, like a normal match.
- **`*` has two choices:** match empty (left), or eat one char and stay on `*` (up).
- **`*` is standalone:** unlike regex, it does not depend on previous char.
- **First row matters:** only leading stars can match empty text.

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
You are given a string. A **subsequence** means you can pick some letters in the same order, but you may skip letters. A **palindrome** is a word that reads the same forward and backward, like "abba".

We want the longest subsequence that is a palindrome.

**Real-life example:** Imagine picking beads from a row in order to make a symmetric necklace. You can skip beads, but you cannot change their order.

**What we need to return:** The length (number) of that longest palindromic subsequence.

**Input/constraints in plain words:**
- One string `s`.
- String length can be up to about 1000.
- Letters are lowercase English letters.

### Sample (Input/Output)
Example 1:

```text
Input: s = "bbbab"
Output: 4
Explanation: "bbbb" is a palindromic subsequence (skip the 'a').
```

Example 2:

```text
Input: s = "cbbd"
Output: 2
Explanation: "bb" is a palindrome of length 2.
```

Example 3:

```text
Input: s = "a"
Output: 1
Explanation: A single character is a palindrome.
```

Example 4:

```text
Input: s = "abcde"
Output: 1
Explanation: All characters are different, so only one character can be chosen.
```

### Simple idea
Use a table `dp[i][j]`. It means: "longest palindromic subsequence length inside `s[i..j]`" (from index `i` to `j`). We fill this table for small ranges first, then bigger ranges. DP means remembering small answers in a table.

### Real-life analogy
Think of checking a word from both ends. If both ends are the same, they can form the outside of a palindrome. If they are different, one of the ends is not useful, so you try removing left end or right end.

### Procedure (what to do)
1. **Make a table.** Create `n x n` table filled with 0.
2. **Base case.** Every single character is a palindrome of length 1, so `dp[i][i] = 1`.
3. **Fill by range length.** First solve length 2, then length 3, and so on. This is important because bigger ranges need answers from smaller ranges.
4. **If ends match:** `s[i] == s[j]`, then `dp[i][j] = dp[i+1][j-1] + 2`. We add both ends.
5. **If ends do not match:** `dp[i][j] = max(dp[i+1][j], dp[i][j-1])`. Try removing left end or right end, keep the better one.
6. **Answer is whole string.** Return `dp[0][n-1]`.

### Pseudo-code
```text
for i in 0..n-1: dp[i][i] = 1

for length from 2 to n:
  for i from 0 to n-length:
    j = i + length - 1
    if s[i] == s[j]:
      inner = dp[i+1][j-1] if length > 2 else 0
      dp[i][j] = inner + 2
    else:
      dp[i][j] = max(dp[i+1][j], dp[i][j-1])

return dp[0][n-1]
```

### Step-by-step data changes (example)
Example 1: `s = "bbbab"` (indices 0..4).

| Step | Range | Chars | Value | What happened |
|------|-------|-------|-------|---------------|
| 1 | [0,0]..[4,4] | b,b,b,a,b | 1 | Single letters |
| 2 | [0,1] | "bb" | 2 | Ends match: 0 + 2 |
| 3 | [1,3] | "bba" | 2 | Ends differ: max of "bb" and "ba" |
| 4 | [1,4] | "bbab" | 3 | Ends match (b,b): inner "ba" gives 1, so 3 |
| 5 | [0,4] | "bbbab" | 4 | Ends match (b,b): inner "bba" gives 2, so 4 |

### Easy way to remember
- **Ends match = add 2.** They can be the outside of a palindrome.
- **Ends differ = drop one end.** Try left removed or right removed.
- **Fill small to big.** Bigger range needs inner range answer.
- **Single letter = 1.** Easy base case.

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
You are given a string. You want to cut it into pieces so that every piece is a palindrome (reads same forward and backward). We want the **minimum number of cuts**.

**Real-life example:** Imagine cutting a ribbon with letters on it into pieces so each piece looks the same from both sides. You want to use as few cuts as possible.

**What we need to return:** The minimum number of cuts.

**Input/constraints in plain words:**
- One string `s`.
- Length can be up to about 2000.
- Letters are lowercase English letters.
- If whole string is already a palindrome, answer is 0.

### Sample (Input/Output)
Example 1:

```text
Input: s = "aab"
Output: 1
Explanation: Cut as "aa" | "b". Both pieces are palindromes.
```

Example 2:

```text
Input: s = "a"
Output: 0
Explanation: Single character is already a palindrome.
```

Example 3:

```text
Input: s = "ab"
Output: 1
Explanation: Cut as "a" | "b".
```

Example 4:

```text
Input: s = "racecar"
Output: 0
Explanation: The whole string is a palindrome.
```

### Simple idea
Use two DP tables (DP means remembering small answers in a table).

1. `isPal[i][j]` tells if `s[i..j]` is a palindrome.
2. `dp[i]` tells minimum cuts needed for first `i` characters.

### Real-life analogy
First, you mark all ribbon pieces that are symmetric. Then you decide where to cut the whole ribbon so you use the fewest cuts, but every final piece must be marked symmetric.

### Procedure (what to do)
1. **Build palindrome table.** `isPal[i][j]` is true if `s[i]==s[j]` and inside part is palindrome (or length is small).
2. **Fill palindrome table carefully.** Move `i` from right to left, `j` from left to right, so inside answers are ready.
3. **Create cut array.** `dp[i]` = minimum cuts for first `i` chars. `dp[0]=0`.
4. **If whole prefix is palindrome:** `dp[i] = 0`.
5. **Otherwise try last cut.** For every `j < i`, if `s[j..i-1]` is palindrome, then `dp[i] = min(dp[i], dp[j] + 1)`.
6. **Answer is `dp[n]`.**

### Pseudo-code
```text
build isPal[i][j] table

dp[0] = 0
for i from 1 to n:
  if isPal[0][i-1]:
    dp[i] = 0
  else:
    dp[i] = i - 1
    for j from 1 to i-1:
      if isPal[j][i-1]:
        dp[i] = min(dp[i], dp[j] + 1)

return dp[n]
```

### Step-by-step data changes (example)
Example 1: `s = "aab"`.

| Step | Prefix | Last piece checked | Is palindrome? | dp value | What happened |
|------|--------|--------------------|----------------|----------|---------------|
| 1 | "a" | "a" | Yes | `dp[1]=0` | Whole prefix is palindrome |
| 2 | "aa" | "aa" | Yes | `dp[2]=0` | Whole prefix is palindrome |
| 3 | "aab" | "aab" | No | - | Need a cut |
| 4 | "aab" | "b" after "aa" | Yes | `dp[3]=dp[2]+1=1` | One cut gives two palindromes |

### Easy way to remember
- **Two jobs:** first know palindromes, second count cuts.
- **Whole prefix palindrome = 0 cuts.**
- **Last piece rule:** if last piece is palindrome, add 1 cut before it.
- **Reuse answers:** `dp[j]` already has best cuts for left part.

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
You have balloons in a row. Each balloon has a number on it. When you burst a balloon, you get coins:

`coins = left number * burst balloon number * right number`

After bursting, that balloon is gone, so its left and right neighbors become next to each other. If there is no balloon on a side, treat that side as `1`.

**Real-life example:** Imagine popping balloons pinned on a board. The reward depends on which balloons are still next to it at the moment you pop it.

**What we need to return:** The maximum total coins you can get.

**Input/constraints in plain words:**
- `nums` is the list of balloon numbers.
- You must burst all balloons.
- Array length can be up to about 300.
- Values can be up to about 100.

### Sample (Input/Output)
Example 1:

```text
Input: nums = [3, 1, 5, 8]
Output: 167
Explanation: One best order gives 167 total coins.
```

Example 2:

```text
Input: nums = [1, 5]
Output: 10
Explanation: Burst 1 first (1*1*5=5), then 5 (1*5*1=5). Total 10.
```

Example 3:

```text
Input: nums = []
Output: 0
Explanation: No balloons, no coins.
```

Example 4:

```text
Input: nums = [7]
Output: 7
Explanation: 1 * 7 * 1 = 7.
```

### Simple idea
Think in reverse: pick which balloon is burst **last** in a range. If `k` is last in range `(i, j)`, then when `k` bursts, only boundaries `i` and `j` are left next to it. So coins from `k` are `a[i] * a[k] * a[j]`. DP means remembering best answers for ranges in a table.

### Real-life analogy
Imagine removing boxes from a shelf, but the last box removed in a section gives a bonus based on the two fixed walls around that section. If you decide the last removed box, the left and right sides become independent smaller problems.

### Procedure (what to do)
1. **Add virtual balloons.** Make array `a = [1] + nums + [1]`. These 1s act as walls.
2. **Define DP table.** `dp[i][j]` = maximum coins from bursting balloons strictly between `i` and `j`.
3. **Fill by range length.** Small ranges first, then bigger ranges.
4. **Try last balloon `k`.** For range `(i,j)`, try every `k` between them as last burst.
5. **Use formula.** `coins = dp[i][k] + dp[k][j] + a[i]*a[k]*a[j]`. Take maximum.
6. **Answer is full range.** `dp[0][n+1]`.

### Pseudo-code
```text
a = [1] + nums + [1]
dp table filled with 0

for length from 2 to len(a)-1:
  for i from 0 to len(a)-length-1:
    j = i + length
    for k from i+1 to j-1:
      dp[i][j] = max(dp[i][j],
                     dp[i][k] + dp[k][j] + a[i]*a[k]*a[j])

return dp[0][len(a)-1]
```

### Step-by-step data changes (example)
Example 1: `nums=[3,1,5,8]`, padded `a=[1,3,1,5,8,1]`.

| Step | Range (i,j) | Last k tried | Value | What happened |
|------|-------------|--------------|-------|---------------|
| 1 | (0,2) | k=1 | 3 | Only balloon 3: 1*3*1 |
| 2 | (1,3) | k=2 | 15 | Only balloon 1: 3*1*5 |
| 3 | (2,4) | k=3 | 40 | Only balloon 5: 1*5*8 |
| 4 | (0,4) | best k | 135 | Best for first 3 balloons |
| 5 | (0,5) | best k | 167 | Whole array best answer |

### Easy way to remember
- **Add 1s at ends.** No special edge handling.
- **Last, not first.** Last burst makes neighbors fixed.
- **Split into left + right + last.** Classic range DP split.
- **Fill small ranges first.** Big ranges need small ones.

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
You have matrices in a fixed order. You must multiply them in that same order. Matrix multiplication is allowed in different grouping ways by putting brackets differently.

Different bracket grouping can change the total work. Multiplying a matrix of size `A x B` with `B x C` costs `A * B * C` simple multiplications.

**Real-life example:** Imagine packing items through several machines in fixed order. You can decide which pair of machine groups to combine first. The order of machines stays same, but grouping changes total effort.

**What we need to return:** The minimum number of simple multiplications needed.

**Input/constraints in plain words:**
- Array `p` has `n+1` numbers.
- Matrix `i` has size `p[i-1] x p[i]`.
- `n` can be up to about 100-500 in common versions.
- We can change brackets, but not matrix order.

### Sample (Input/Output)
Example 1:

```text
Input: p = [10, 30, 5, 60]
Output: 4500
Explanation: Matrices are 10x30, 30x5, 5x60.
Best grouping: ((A1 A2) A3) = 10*30*5 + 10*5*60 = 4500.
```

Example 2:

```text
Input: p = [1, 2, 3, 4]
Output: 18
Explanation: Best grouping gives 18, other grouping gives 32.
```

Example 3:

```text
Input: p = [5, 10]
Output: 0
Explanation: Only one matrix, no multiplication needed.
```

### Simple idea
Split the chain into two parts at some point `k`. Solve left part, solve right part, then multiply the two resulting matrices. Try all split points and choose the cheapest. DP means remembering best answers for ranges in a table.

### Real-life analogy
Imagine combining small teams into one big team in fixed order. You can first form two sub-teams, then merge them. You try all possible split points to find the least total effort.

### Procedure (what to do)
1. **Understand matrix sizes.** Matrix `i` is `p[i-1] x p[i]`.
2. **Define table.** `dp[i][j]` = minimum cost to multiply matrices `i` to `j`.
3. **Base case.** `dp[i][i] = 0` because one matrix needs no multiplication.
4. **Fill by chain length.** Solve length 2, then 3, etc.
5. **Try split point `k`.** For chain `i..j`, split into `i..k` and `k+1..j`. Cost is `dp[i][k] + dp[k+1][j] + p[i-1]*p[k]*p[j]`.
6. **Take minimum.** `dp[1][n]` is the answer.

### Pseudo-code
```text
n = number of matrices
for i in 1..n: dp[i][i] = 0

for length from 2 to n:
  for i from 1 to n-length+1:
    j = i + length - 1
    dp[i][j] = infinity
    for k from i to j-1:
      cost = dp[i][k] + dp[k+1][j] + p[i-1]*p[k]*p[j]
      dp[i][j] = min(dp[i][j], cost)

return dp[1][n]
```

### Step-by-step data changes (example)
Example 2: `p = [1,2,3,4]`, matrices A1=1x2, A2=2x3, A3=3x4.

| Step | Chain | Split k | Cost calculation | Best | What happened |
|------|-------|---------|------------------|------|---------------|
| 1 | A1..A2 | 1 | 0 + 0 + 1*2*3 = 6 | 6 | Only one split |
| 2 | A2..A3 | 2 | 0 + 0 + 2*3*4 = 24 | 24 | Only one split |
| 3 | A1..A3 | 1 | 0 + 24 + 1*2*4 = 32 | 32 | Group as (A1)(A2A3) |
| 4 | A1..A3 | 2 | 6 + 0 + 1*3*4 = 18 | 18 | Better: ((A1A2)A3) |

### Easy way to remember
- **Last merge split:** every grouping has one final multiplication.
- **Cost of last merge:** `rows of left * common * cols of right`.
- **Try all splits.** Pick cheapest.
- **Small chains first.** Big chains depend on them.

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
You have some eggs and a building with some floors. There is a critical floor: from this floor and below, egg does not break; above it, egg breaks.

You want to find this critical floor in the minimum number of drops, but you must think about the **worst case** (bad luck).

**Real-life example:** Imagine testing how strong a phone screen is by dropping it from different heights. If it breaks, you lose that test phone. You want a smart plan that works even with bad luck.

**What we need to return:** The minimum number of drops needed in the worst case.

**Input/constraints in plain words:**
- `eggs` = number of eggs.
- `floors` = number of floors.
- If egg breaks, it is gone.
- If egg does not break, you can reuse it.
- We need a guaranteed answer, not average luck.

### Sample (Input/Output)
Example 1:

```text
Input: eggs = 1, floors = 2
Output: 2
Explanation: With one egg, test floor 1 then floor 2.
```

Example 2:

```text
Input: eggs = 2, floors = 6
Output: 3
Explanation: A smart plan can guarantee answer in 3 drops.
```

Example 3:

```text
Input: eggs = 2, floors = 10
Output: 4
Explanation: Classic result is 4 drops.
```

Example 4:

```text
Input: eggs = 3, floors = 14
Output: 4
Explanation: More eggs help reduce drops.
```

### Simple idea
Let `dp[e][f]` be the minimum drops needed with `e` eggs and `f` floors in worst case. If we drop from floor `x`:

- Egg breaks: check below, `dp[e-1][x-1]`.
- Egg survives: check above, `dp[e][f-x]`.
- Worst case is `max` of these two. We choose `x` with minimum worst case. DP means remembering small answers in a table.

### Real-life analogy
You choose a test height. Bad luck may break the phone or not. A safe plan prepares for the worse outcome. So you pick the height where the worse outcome is still as small as possible.

### Procedure (what to do)
1. **Make table.** `dp[e][f]` for eggs and floors.
2. **Base cases.** `dp[e][0]=0`, `dp[1][f]=f`, `dp[e][1]=1` for `e>=1`.
3. **For each state `(e,f)`, try every floor `x`.**
4. **Calculate worst case for `x`.** `worst = 1 + max(dp[e-1][x-1], dp[e][f-x])`.
5. **Take minimum over all `x`.** That is `dp[e][f]`.
6. **Answer is `dp[eggs][floors]`.**

### Pseudo-code
```text
for f in 0..floors: dp[1][f] = f
for e in 2..eggs:
  for f in 1..floors:
    dp[e][f] = infinity
    for x in 1..f:
      worst = 1 + max(dp[e-1][x-1], dp[e][f-x])
      dp[e][f] = min(dp[e][f], worst)

return dp[eggs][floors]
```

### Step-by-step data changes (example)
Example 2: `eggs=2, floors=6`.

| Drop floor x | If breaks: dp[1][x-1] | If survives: dp[2][6-x] | Worst case | What happened |
|--------------|------------------------|--------------------------|------------|---------------|
| 1 | 0 | 3 | 1 + max(0,3)=4 | Too risky above |
| 2 | 1 | 3 | 1 + max(1,3)=4 | Still bad above |
| 3 | 2 | 2 | 1 + max(2,2)=3 | Balanced, best |
| 4 | 3 | 2 | 1 + max(3,2)=4 | Bad below |
| 6 | 5 | 0 | 1 + max(5,0)=6 | Very bad below |

So answer is 3.

### Easy way to remember
- **Break or survive:** only two outcomes.
- **Worst case uses max.** Bad luck decides.
- **Best plan uses min.** We choose the best floor.
- **One egg means linear.** Must test from bottom up.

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

You have a list of positive numbers. Can you split them into two groups so both groups have the same total sum? Each number must go into exactly one group.

**Real-life example:** You have bags of candies with different counts. You want to give two friends equal total candies without opening any bag.

**What we need to return:** `true` if equal split is possible, else `false`.

**Input/constraints in plain words:**
- `nums` is an array of positive integers.
- Array size can be up to about 200.
- Values can be up to about 100.
- Total sum can be up to about 20000.

### Second problem: Minimum Subset Sum Difference

Split the array into two groups so their sums are as close as possible. Return the smallest difference. (Code is in Section 8.)

### Sample (Input/Output)
Example 1 (equal partition):

```text
Input: nums = [1, 5, 11, 5]
Output: true
Explanation: Total 22, half 11. Groups [11] and [1,5,5].
```

Example 2 (equal partition):

```text
Input: nums = [1, 2, 3, 5]
Output: false
Explanation: Total 11 is odd, cannot split equally.
```

Example 3 (equal partition):

```text
Input: nums = [2, 2, 3, 5]
Output: false
Explanation: Total 12, half 6, but no subset makes 6.
```

Example 4 (minimum difference):

```text
Input: nums = [1, 6, 11, 5]
Output: 1
Explanation: Best split gives sums 11 and 12, difference 1.
```

### Simple idea
This is a 0/1 knapsack style problem (pick or skip each item once). Make a boolean array `dp` where `dp[s]` means "can we make sum `s`?" For equal partition, target is `total/2`.

### Real-life analogy
Think of a weighing scale. You have fixed weights (numbers). You want to know if you can make exactly half of total weight on one side. You try adding each weight, but each weight can be used only once.

### Procedure (what to do)
1. **Find total sum.** If total is odd, return false.
2. **Set target.** `target = total / 2`.
3. **Make dp array.** `dp[0] = true`, others false.
4. **Process each number.** For number `num`, go from `target` down to `num`.
5. **Update possible sums.** If `dp[s-num]` is true, set `dp[s] = true`. Going backward makes sure we use `num` only once.
6. **Return `dp[target]`.**

### Pseudo-code
```text
total = sum(nums)
if total is odd: return false
target = total / 2

dp[0] = true
for num in nums:
  for s from target down to num:
    if dp[s-num] is true:
      dp[s] = true

return dp[target]
```

### Step-by-step data changes (example)
Example 1: `nums=[1,5,11,5]`, `total=22`, `target=11`.

| Step | Number processed | Possible sums (up to 11) | What happened |
|------|------------------|--------------------------|---------------|
| 1 | start | {0} | Empty group makes sum 0 |
| 2 | 1 | {0,1} | Can make 1 |
| 3 | 5 | {0,1,5,6} | Add 5 to old sums |
| 4 | 11 | {0,1,5,6,11} | Target 11 becomes possible |
| 5 | 5 | {0,1,5,6,10,11} | More sums possible, 11 still possible |

### Easy way to remember
- **Odd total = impossible.**
- **Half is the target.**
- **dp[s] means sum possible.**
- **Loop backward for 0/1 choice.** Each number used once.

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
You are given a list of numbers and a `target`. For each number, you must put either a `+` or a `-` in front of it. After that, add everything up. Count how many different sign choices give the `target`.

**Real-life example:** Imagine you have gift cards with fixed amounts. For each card, you either add it to your balance or pay it back. You want to know how many different choices make your final balance exactly `target`.

**What we need to return:** The number of valid sign assignments.

**Input/constraints in plain words:**
- `nums` is a list of numbers.
- `target` is the final value we want.
- Each number must get exactly one sign: `+` or `-`.
- Different positions count separately, even if values are equal.
- If the total sum is not too big, we can use a counting table (a table that remembers how many ways to make each sum).

### Sample (Input/Output)
Example 1:

```text
Input: nums = [1, 1, 1, 1, 1], target = 3
Output: 5
Explanation: Put minus on one of the five positions and plus on others.
4 * (+1) + 1 * (-1) = 3. There are 5 choices.
```

Example 2:

```text
Input: nums = [1, 2, 3], target = 0
Output: 2
Explanation: +1 +2 -3 = 0 and -1 -2 +3 = 0.
```

Example 3:

```text
Input: nums = [1, 2, 3], target = 6
Output: 1
Explanation: Only +1 +2 +3 = 6 works.
```

Example 4 (zeros):

```text
Input: nums = [0, 0, 0, 0, 0], target = 0
Output: 32
Explanation: Each 0 can be +0 or -0. That gives 2 choices per zero, so 2^5 = 32.
```

### Simple idea
Split numbers into two groups: numbers with `+` and numbers with `-`. With a small math trick, the problem becomes: "How many groups of numbers add up to a special number?" Then we use a counting table where `dp[s]` means "number of ways to make sum `s`".

### Real-life analogy
Think of putting some gift cards into a "plus basket". Everything not in that basket goes to the "minus basket". If you know the total of all cards and the final balance you want, the plus basket must have one exact total.

### Procedure (what to do)
1. **Find the total sum.** Add all numbers in `nums` and call it `total`.
   - Why: we need it for the formula.
2. **Check impossible cases.**
   - If `abs(target) > total`, return `0`. You cannot reach a target bigger than all numbers added.
   - If `(total + target)` is odd, return `0`. The needed plus-group sum would not be a whole number.
3. **Compute the needed sum.** `needed = (total + target) / 2`.
   - Why: plus group minus minus group is `target`, and both together are `total`, so plus group must be `needed`.
4. **Create the counting table.** Make `dp[0...needed]` filled with `0`, and set `dp[0] = 1`.
   - Why: there is exactly 1 way to make sum 0 - choose nothing.
5. **Process each number.** For each `num`, go from `s = needed` down to `num` and do `dp[s] += dp[s - num]`.
   - Why backward? So each number is used only once. Going forward would reuse the same number many times.
6. **Return the answer.** `dp[needed]` is the number of ways.

### Pseudo-code
```text
total = sum of all nums
if abs(target) > total: return 0
if (total + target) is odd: return 0

needed = (total + target) / 2
dp = array of size needed+1 filled with 0
dp[0] = 1

for each num in nums:
    for s from needed down to num:
        dp[s] = dp[s] + dp[s - num]

return dp[needed]
```

### Step-by-step data changes (example)
Example: `nums = [1, 1, 1, 1, 1]`, `target = 3`.

`total = 5`, `(5+3)` is even, `needed = (5+3)/2 = 4`.

| Step | Current number | `dp` for sums 0..4 (ways) | What happened |
|------|----------------|---------------------------|---------------|
| Start | - | `[1, 0, 0, 0, 0]` | Only sum 0 is possible before using numbers. |
| 1 | 1 | `[1, 1, 0, 0, 0]` | We can make sum 1 by using this 1. |
| 2 | 1 | `[1, 2, 1, 0, 0]` | Sum 2 now has 1 way; sum 1 now has 2 ways. |
| 3 | 1 | `[1, 3, 3, 1, 0]` | More combinations become possible. |
| 4 | 1 | `[1, 4, 6, 4, 1]` | Ways keep growing. |
| 5 | 1 | `[1, 5, 10, 10, 5]` | `dp[4] = 5`, so 5 ways to pick 4 ones for the plus group. |

Answer is `dp[4] = 5`.

### Easy way to remember
- **Plus/minus becomes plus-basket.** Find how big the plus basket must be.
- **Two quick exits:** target too big, or odd `(total + target)`.
- **`dp[0] = 1`.** Empty choice is one valid way.
- **Backward loop = use each number once.**
- **Answer is `dp[needed]`.**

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

You have envelopes. Each envelope has a width and a height. One envelope can go inside another only when **both** width and height are strictly smaller. Find how many envelopes you can put inside one another in one chain.

**Real-life example:** Think of real paper envelopes. A 5x4 envelope cannot go into a 6x4 envelope because heights are equal. It can go into a 6x7 envelope because both are bigger.

**What we need to return:** The maximum number of envelopes in one nesting chain.

**Input/constraints in plain words:**
- Input is a list of `[width, height]` pairs.
- Both dimensions must be strictly smaller to fit inside.
- There can be many envelopes (up to around 100000), so a slow `n*n` solution may be too slow.

### Second problem: Longest Increasing Subsequence in O(n log n)

Given a list of numbers, find the length of the longest strictly increasing subsequence (numbers going up, not necessarily next to each other) in `O(n log n)` time. A simple code is in Section 8.

### Sample (Input/Output)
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

### Simple idea
First sort envelopes so width is already in order. For the same width, put bigger height first. This special rule stops same-width envelopes from being used together. After that, look only at heights and find the longest strictly increasing chain. We do it fast using a `tails` list and binary search (binary search means quickly finding a position in a sorted list by checking the middle).

### Real-life analogy
Imagine lining up envelopes by width on a table. If two envelopes have the same width, you put the taller one earlier so you do not accidentally stack same-width envelopes. Now you only care about making heights go up.

### Procedure (what to do)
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

### Step-by-step data changes (example)
Example 1 envelopes after sorting: `[[2,3],[5,4],[6,7],[6,4]]` (same width 6 has height 7 before 4).
Heights list: `[3, 4, 7, 4]`.

| Step | Current height | Action in `tails` | `tails` after step | What happened |
|------|----------------|-------------------|--------------------|---------------|
| 1 | 3 | append | `[3]` | Start a chain of length 1. |
| 2 | 4 | append | `[3, 4]` | 4 is bigger than 3, chain becomes length 2. |
| 3 | 7 | append | `[3, 4, 7]` | 7 extends chain to length 3. |
| 4 | 4 | replace 7 with 4 | `[3, 4, 4]` | Same length 3, but ending is smaller and better for future. |

Answer is `3`.

### Easy way to remember
- **Width up, same-width height down.** This is the key trick.
- **After sort, only heights matter.**
- **`tails` keeps best small endings.**
- **`>= h` keeps it strictly increasing.**
- **`tails` length is the answer.**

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
You have jobs. Each job has a start time, an end time, and a profit. You can do jobs that do not overlap. If one job ends at time `t` and another starts at time `t`, that is allowed. Pick jobs to get the maximum total profit.

**Real-life example:** Imagine you are a freelancer. Each project has a start day, end day, and payment. You can take only one project at a time. You want the best total payment.

**What we need to return:** The maximum total profit.

**Input/constraints in plain words:**
- Three arrays/lists: `startTime`, `endTime`, `profit`.
- Jobs cannot overlap in time, but touching at end/start is okay.
- There can be many jobs, and times can be large numbers.
- We need an efficient way, not checking every subset.

### Sample (Input/Output)
Example 1:

```text
Input: startTime = [1, 2, 3, 3], endTime = [3, 4, 5, 6], profit = [50, 10, 40, 70]
Output: 120
Explanation: Take job 1 (1-3, 50) and job 4 (3-6, 70). Total = 120.
```

Example 2:

```text
Input: startTime = [1, 2, 3, 4, 6], endTime = [3, 5, 10, 6, 9],
       profit = [20, 20, 100, 70, 60]
Output: 150
Explanation: Take jobs (1-3,20), (4-6,70), (6-9,60). Total = 150.
```

Example 3:

```text
Input: startTime = [1, 1, 1], endTime = [2, 3, 4], profit = [5, 6, 7]
Output: 7
Explanation: All overlap, so pick the best single job.
```

Example 4 (no jobs):

```text
Input: startTime = [], endTime = [], profit = []
Output: 0
Explanation: Nothing to schedule.
```

### Simple idea
Sort jobs by end time. Then go job by job and decide: skip this job, or take this job and add the best profit from jobs that finished before this job starts. We use binary search (fast lookup in a sorted list) to find compatible jobs quickly.

### Real-life analogy
Think of booking meeting rooms. You sort meetings by when they finish. Before taking a new meeting, you quickly check the last meeting that finished on time so you can combine payments.

### Procedure (what to do)
1. **Make a job list.** Combine each job as `(end, start, profit)`.
   - Why: sorting by end makes compatibility easy.
2. **Sort by end time.**
   - Why: when looking at a job, all compatible jobs are before it.
3. **Create `ends` array and `dp` array.** `ends[i]` is end time of job i. `dp[i]` means best profit using first `i` jobs. Set `dp[0]=0`.
   - Why: `dp[0]=0` because no jobs means zero profit.
4. **For each job, find compatible count `k`.** `k` is how many earlier jobs end `<= start`.
   - Use `upper_bound` (first position greater than value). This includes jobs ending exactly at start.
5. **Take or skip.** `dp[i] = max(dp[i-1], dp[k] + profit)`.
   - Skip: keep previous best.
   - Take: current profit + best compatible profit.
6. **Return `dp[n]`.**

### Pseudo-code
```text
jobs = list of (end, start, profit)
sort jobs by end
ends = list of end times
dp[0] = 0

for i from 1 to n:
    (e, s, p) = jobs[i-1]
    k = number of jobs with end <= s   (binary search)
    dp[i] = max(dp[i-1], dp[k] + p)

return dp[n]
```

### Step-by-step data changes (example)
Example 1 sorted by end: `(3,1,50), (4,2,10), (5,3,40), (6,3,70)`.
`ends = [3,4,5,6]`.

| Step | Job (end,start,profit) | k = jobs ending <= start | Take `dp[k]+profit` | Skip `dp[i-1]` | `dp[i]` | What happened |
|------|-------------------------|--------------------------|---------------------|----------------|---------|---------------|
| 1 | (3,1,50) | 0 | 0+50=50 | 0 | 50 | Take first job. |
| 2 | (4,2,10) | 0 | 0+10=10 | 50 | 50 | Skip, profit too small. |
| 3 | (5,3,40) | 1 | 50+40=90 | 50 | 90 | Take job 3 with job 1. |
| 4 | (6,3,70) | 1 | 50+70=120 | 90 | 120 | Take job 4 with job 1. Best. |

Answer is `120`.

### Easy way to remember
- **Sort by end time.** Finished jobs are easy to check.
- **Two choices only:** take or skip.
- **Binary search finds last compatible job fast.**
- **Use `upper_bound`** because touching at boundary is allowed.
- **`dp[i]` means best using first i jobs.**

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
You are given stock prices for each day and a number `k`. You can do at most `k` transactions. One transaction means: buy once, then sell later. You can hold only one stock at a time, so you must sell before buying again. Find the maximum profit.

**Real-life example:** Imagine buying and selling a collectible over many days. You can do only a few trades (`k` times). You want to pick buy/sell days to earn the most.

**What we need to return:** The maximum profit possible.

**Input/constraints in plain words:**
- `k` = maximum number of buy-sell transactions.
- `prices[i]` = price on day `i`.
- Buy before sell in one transaction.
- No overlapping transactions (sell first, then buy again).
- If `k` is very large, we should use a shortcut.

### Sample (Input/Output)
Example 1
```
Input: k = 2, prices = [2, 4, 1]
Output: 2
Explanation: Buy at 2, sell at 4, profit = 2.
```

Example 2
```
Input: k = 2, prices = [3, 2, 6, 5, 0, 3]
Output: 7
Explanation: Buy at 2 sell at 6 (4), buy at 0 sell at 3 (3), total 7.
```

Example 3
```
Input: k = 2, prices = [1, 2, 3, 4, 5]
Output: 4
Explanation: Buy at 1 and sell at 5 in one transaction gives 4.
```

### Simple idea
For each transaction number `j` (1st, 2nd, ... kth), keep two numbers:
- `buy[j]`: best money after buying in transaction `j` (you are holding stock).
- `sell[j]`: best money after selling in transaction `j` (you are free).

When we see a new price, we update these states. This is a "state machine" in DP (Dynamic Programming, a way to remember the best answer for situations we have already seen). Think of it as two wallets for each transaction.

### Real-life analogy
Imagine you have k trade coupons. For each coupon, you track: "best balance if I just bought" and "best balance if I just sold". Each day the price changes, and you decide whether to act or wait.

### Procedure (what to do)
1. **Handle empty/small cases.** If there are no prices or `k == 0`, return `0`.
2. **Shortcut when `k` is very large.** If `k >= n/2`, you can trade as many times as useful. Add every positive price increase.
   - Why: with enough trades, you can capture every upward move.
3. **Create arrays.** `buy[0..k] = very small number`, `sell[0..k] = 0`.
   - Why very small for buy? So an impossible buy is not chosen by mistake.
4. **For each price `p`, update transactions from `k` down to `1`.**
   - `buy[j] = max(buy[j], sell[j-1] - p)` (keep old buy, or buy now using money after j-1 sells).
   - `sell[j] = max(sell[j], buy[j] + p)` (keep old sell, or sell now).
5. **Go downward for j.** This makes sure one day's price is not used twice in the same pass.
6. **Return `sell[k]`.** Best profit after up to k completed sells.

### Pseudo-code
```text
if k == 0 or prices empty: return 0
if k >= n/2:
    return sum of all positive day-to-day increases

buy[1..k] = -very_large
sell[1..k] = 0

for price in prices:
    for j from k down to 1:
        buy[j] = max(buy[j], sell[j-1] - price)
        sell[j] = max(sell[j], buy[j] + price)

return sell[k]
```

### Step-by-step data changes (example)
Example 1: `k=2`, `prices=[2,4,1]`.

| Step | Price | buy1, sell1 | buy2, sell2 | What happened |
|------|-------|-------------|-------------|---------------|
| Start | - | -INF, 0 | -INF, 0 | No trades yet. |
| 1 | 2 | -2, 0 | -2, 0 | Can buy at 2. Selling gives no profit. |
| 2 | 4 | -2, 2 | 0, 2 | Sell transaction 1 at 4 gives profit 2. buy2 becomes 2-2=0. |
| 3 | 1 | -1, 2 | 1, 2 | Buying at 1 is cheaper, but selling at 1 is worse; sell2 stays 2. |

Answer is `sell2 = 2`.

### Easy way to remember
- **Two states per transaction:** bought (holding) and sold (free).
- **Buy uses previous sell:** `sell[j-1] - price`.
- **Sell uses current buy:** `buy[j] + price`.
- **Loop j downward** to avoid using same day twice.
- **Big k shortcut:** if you can trade often, take every up move.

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
You have two strings, `s` and `t`. You can delete some characters from `s`, but you cannot change the order of the characters you keep. Count how many different ways you can make `t`.

**Real-life example:** Imagine `s` is a row of letter blocks: `r, a, b, b, b, i, t`. You want to keep blocks that spell `rabbit`. If there are extra `b` blocks, choosing which `b` to remove gives different ways.

**What we need to return:** The number of different ways to form `t` from `s`.

**Input/constraints in plain words:**
- `s` is the source string.
- `t` is the target string we want to form.
- We can only delete from `s`; we cannot rearrange.
- Two ways are different if we delete different positions.
- Strings can be up to around 1000 characters, so we need a counting table (a table that remembers answers for smaller parts).

### Sample (Input/Output)
Example 1
```
Input: s = "rabbbit", t = "rabbit"
Output: 3
Explanation: We must delete one of the three 'b' characters, giving 3 ways.
```

Example 2
```
Input: s = "babgbag", t = "bag"
Output: 5
Explanation: There are 5 ways to pick 'b', then 'a', then 'g' in order.
```

Example 3
```
Input: s = "abc", t = ""
Output: 1
Explanation: Delete everything from s to get the empty string; only 1 way.
```

### Simple idea
We scan `s` from left to right and keep a count array for `t`. `dp[j]` means: "How many ways can we form the first `j` characters of `t` using the part of `s` we have seen so far?" When a character in `s` matches `t[j-1]`, we can either use it or skip it.

### Real-life analogy
Think of matching beads on a string to a pattern card. For each new bead, you can ignore it, or if it matches the next needed pattern bead, you can use it. You keep a count of how many ways each part of the pattern is completed.

### Procedure (what to do)
1. **Make a DP array.** Create `dp[0...m]` where `m = len(t)`, fill with 0, set `dp[0] = 1`.
   - Why: `dp[0]=1` because there is exactly one way to make an empty target - delete everything.
2. **Look at each character `ch` in `s`.**
   - Why: each character gives us a choice to use or skip.
3. **Scan `t` backward from `m` down to `1`.** If `ch == t[j-1]`, do `dp[j] += dp[j-1]`.
   - Why add? `dp[j-1]` ways formed first `j-1` chars; now this `ch` can complete the j-th char. Old `dp[j]` ways skipped this char. Total is both.
   - Why backward? So `dp[j-1]` is still from before using current `ch`. Forward would wrongly reuse current `ch`.
4. **After all characters, return `dp[m]`.**
   - Why: it counts all ways to form full `t`.

### Pseudo-code
```text
dp = array of length (len(t)+1) filled with 0
dp[0] = 1

for each ch in s:
    for j from len(t) down to 1:
        if ch == t[j-1]:
            dp[j] = dp[j] + dp[j-1]

return dp[len(t)]
```

### Step-by-step data changes (example)
Example 1: `s = "rabbbit"`, `t = "rabbit"` (`m=6`).

We show important changes. `dp` indexes represent forming `"" , r, ra, rab, rabb, rabbi, rabbit`.

| Step | Current `ch` in `s` | Match in `t` | Important `dp` change (indexes 0..6) | What happened |
|------|----------------------|--------------|--------------------------------------|---------------|
| Start | - | - | `[1,0,0,0,0,0,0]` | Empty target has 1 way. |
| 1 | r | t[0]=r | `[1,1,0,0,0,0,0]` | Can form "r". |
| 2 | a | t[1]=a | `[1,1,1,0,0,0,0]` | Can form "ra". |
| 3 | b | t[2]=b | `[1,1,1,1,0,0,0]` | Can form "rab". |
| 4 | b | t[2]=b, t[3]=b | `[1,1,1,2,1,0,0]` | Second b gives another way for "rab" and first way for "rabb". |
| 5 | b | t[2]=b,t[3]=b | `[1,1,1,3,3,0,0]` | Third b creates more ways for "rab" and "rabb". |
| 6 | i | t[4]=i | `[1,1,1,3,3,3,0]` | "rabbi" can be formed in 3 ways. |
| 7 | t | t[5]=t | `[1,1,1,3,3,3,3]` | "rabbit" can be formed in 3 ways. |

Answer is `dp[6] = 3`.

### Easy way to remember
- **`dp[0]=1`**: empty target is always possible once.
- **Match means two choices**: use this char or skip it.
- **Formula on match**: `dp[j] += dp[j-1]`.
- **Go backward** so you don't reuse the same `s` character.
- **No match means no change** for that position in this step.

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
You get three strings: `s1`, `s2`, and `s3`. You want to build `s3` by mixing characters from `s1` and `s2`. You can take the next character from either string, but you cannot change the order inside `s1` or inside `s2`.

**Real-life example:** Imagine two stacks of cards, each in a fixed order. You make one new pile by always taking the top card from either stack. Can you create the exact target pile `s3`?

**What we need to return:** `true` if `s3` can be formed this way, otherwise `false`.

**Input/constraints in plain words:**
- Three strings: `s1`, `s2`, `s3`.
- Characters from `s1` must stay in `s1` order.
- Characters from `s2` must stay in `s2` order.
- Total length must match: `len(s1) + len(s2) == len(s3)`.

### Sample (Input/Output)
Example 1
```
Input: s1 = "aabcc", s2 = "dbbca", s3 = "aadbbcbcac"
Output: true
Explanation: You can interleave s1 and s2 to form s3.
```

Example 2
```
Input: s1 = "aabcc", s2 = "dbbca", s3 = "aadbbbaccc"
Output: false
Explanation: The letters exist, but no valid interleaving order can form s3.
```

Example 3
```
Input: s1 = "", s2 = "", s3 = ""
Output: true
Explanation: Empty strings make an empty string.
```

### Simple idea
We use a table to remember possible states. Let `dp[i][j]` mean: "Can the first `i` characters of `s1` and first `j` characters of `s2` form the first `i+j` characters of `s3`?" We can also save memory by keeping only one row.

### Real-life analogy
Think of two queues at a ticket counter. You build one final line by picking the next person from queue 1 or queue 2. At any point, the question is: "Using i people from queue 1 and j from queue 2, could I have formed this much of the final line?"

### Procedure (what to do)
1. **Check total length first.** If `len(s1)+len(s2) != len(s3)`, return `false`.
   - Why: you cannot form a different length string.
2. **Create a DP row.** `dp[j]` means first `i` chars of `s1` and first `j` chars of `s2` can form `s3` prefix.
   - Set `dp[0] = true` for empty + empty.
3. **Fill first row (i = 0).** Use only `s2`: `dp[j] = dp[j-1] && s2[j-1] == s3[j-1]`.
   - Why: no chars from `s1` yet.
4. **Fill next rows for each `i`.** 
   - Start column: `dp[0] = dp[0] && s1[i-1] == s3[i-1]`.
   - For each `j`, `dp[j]` is true if we can take from `s1` or from `s2`:
     - take `s1` when `dp[j]` was true for `i-1,j` and `s1[i-1] == s3[i+j-1]`
     - take `s2` when `dp[j-1]` is true for `i,j-1` and `s2[j-1] == s3[i+j-1]`
5. **Return `dp[m]`.** It tells whether full `s1` and `s2` form full `s3`.

### Pseudo-code
```text
if len(s1)+len(s2) != len(s3): return false

dp[0..len(s2)] = false
dp[0] = true
for j from 1 to len(s2):
    dp[j] = dp[j-1] and s2[j-1] == s3[j-1]

for i from 1 to len(s1):
    dp[0] = dp[0] and s1[i-1] == s3[i-1]
    for j from 1 to len(s2):
        take1 = dp[j] and s1[i-1] == s3[i+j-1]
        take2 = dp[j-1] and s2[j-1] == s3[i+j-1]
        dp[j] = take1 or take2

return dp[len(s2)]
```

### Step-by-step data changes (example)
Example: `s1="ab"`, `s2="cd"`, `s3="acbd"` (a small true case).

| Step | i (from s1) | j (from s2) | s3 prefix made | `dp` row for j=0..2 | What happened |
|------|-------------|-------------|----------------|---------------------|---------------|
| Start | 0 | - | "" | `[T, F, F]` | Empty matches empty. |
| Row 0 | 0 | 1 | "c"? no, s3 starts "a" | `[T, F, F]` | Cannot form "a" using only `s2`. |
| Row 1 | 1 | 0 | "a" | `[T, F, F]` | "a" matches `s1[0]`. |
| Row 1 | 1 | 1 | "ac" | `[T, T, F]` | Take `c` from `s2` after "a". |
| Row 1 | 1 | 2 | "acd"? no | `[T, T, F]` | "acd" does not match "acb". |
| Row 2 | 2 | 0 | "ab"? no | `[F, T, F]` | "ab" does not match "ac". |
| Row 2 | 2 | 1 | "acb" | `[F, T, F]` | Can take `b` from `s1` to make "acb". |
| Row 2 | 2 | 2 | "acbd" | `[F, T, T]` | Take `d` from `s2`, full match. |

Answer is `true` because `dp[2]` is `T`.

### Easy way to remember
- **Length check first.** Quick reject.
- **State is (i,j).** How much used from each string.
- **Two choices:** next char comes from `s1` or `s2`.
- **OR means either way works.**
- **One row is enough** to save space.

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
You get two strings `s1` and `s2`. You need the shortest string that contains both `s1` and `s2` as subsequences. A subsequence means characters appear in order, but not necessarily next to each other.

**Real-life example:** Imagine merging two playlists where you cannot change song order inside each playlist. If both playlists share some songs in the same order, you can include those shared songs once.

**What we need to return:** One shortest common supersequence string.

**Input/constraints in plain words:**
- Two strings `s1` and `s2`.
- Both must appear inside the answer in order.
- Answer should be as short as possible.
- Any valid shortest answer is accepted.

### Sample (Input/Output)
Example 1
```
Input: s1 = "abac", s2 = "cab"
Output: "cabac"
Explanation: Length 5, and it contains "abac" and "cab" in order.
```

Example 2
```
Input: s1 = "abc", s2 = "abc"
Output: "abc"
Explanation: Both are the same, so the shortest supersequence is just "abc".
```

Example 3
```
Input: s1 = "geek", s2 = "eke"
Output: "gekek"
Explanation: Length 5 = 4 + 3 - 2, because LCS "ee" is shared.
```

### Simple idea
First find the Longest Common Subsequence (LCS, the longest sequence of characters that appears in both strings in order). Shared LCS characters can be written once. Then walk backward through the LCS table to build the shortest supersequence.

### Real-life analogy
You are combining two shopping lists. Items that appear in both lists in the same relative place can be bought once. Other items must still be included.

### Procedure (what to do)
1. **Build the LCS table.** `dp[i][j]` is LCS length for first `i` chars of `s1` and first `j` chars of `s2`.
   - Why: it tells us where characters are shared.
2. **Start from the end.** Set `i=n, j=m` and an empty output.
3. **Walk backward.**
   - If `s1[i-1] == s2[j-1]`, add that char once and move `i--, j--`.
   - Else if `dp[i-1][j] >= dp[i][j-1]`, add `s1[i-1]` and move `i--`.
   - Else add `s2[j-1]` and move `j--`.
   - Why: we follow the LCS path and keep non-shared chars.
4. **Add leftovers.** If any chars remain in `s1` or `s2`, append them.
5. **Reverse output.** We built it from end to start.

### Pseudo-code
```text
build LCS dp table for s1, s2
i = len(s1), j = len(s2)
out = empty

while i > 0 and j > 0:
    if s1[i-1] == s2[j-1]:
        out.add(s1[i-1]); i--; j--
    else if dp[i-1][j] >= dp[i][j-1]:
        out.add(s1[i-1]); i--
    else:
        out.add(s2[j-1]); j--

add remaining chars from s1 or s2
reverse out
return out
```

### Step-by-step data changes (example)
Example 1: `s1="abac"`, `s2="cab"`. LCS length is 2.

| Step | i,j | Compare | Output (backwards) | Move | What happened |
|------|-----|---------|--------------------|------|---------------|
| 1 | 4,3 | 'c' == 'b'? no, dp[3][3]=2 >= dp[4][2]=2 | `c` | i=3 | Take 'c' from s1. |
| 2 | 3,3 | 'a' == 'b'? no, dp[2][3]=1 < dp[3][2]=2 | `c,a` | j=2 | Take 'b' from s2? Wait, s2[2]='b', so append b. |
| 3 | 3,2 | 'a' == 'a'? yes | `c,a,a` | i=2,j=1 | Shared char, add once. |
| 4 | 2,1 | 'b' == 'c'? no, dp[1][1]=0 < dp[2][0]=0? dp[1][1]=0, dp[2][0]=0, take s1 side gives b | `c,a,a,b` | i=1 | Take 'b' from s1. |
| 5 | 1,1 | 'a' == 'c'? no, dp[0][1]=0 < dp[1][0]=0? equal by >= gives 'a' | `c,a,a,b,a` | i=0 | Take 'a' from s1. |
| Leftover | 0,1 | j>0 | `c,a,a,b,a,c` | j=0 | Add remaining 'c' from s2. |

Reverse gives `"cabac"`.

### Easy way to remember
- **LCS is the shared backbone.**
- **Length formula:** `len(s1) + len(s2) - LCS`.
- **Equal chars are written once.**
- **Unequal chars: follow bigger LCS side.**
- **Build backward, then reverse.**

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
You have an `n x n` grid. Each cell is:
- `0` empty,
- `1` has one cherry,
- `-1` is a thorn (blocked, cannot enter).

You start at top-left, go to bottom-right by moving only right or down. Then you return to top-left by moving only left or up. When you pick a cherry, that cell becomes empty. Find the maximum cherries you can collect. If no path exists, return 0.

**Real-life example:** Imagine two collectors walking through a garden from the same start to the same end. They can collect fruit, but if both step on the same fruit spot, it can be counted only once.

**What we need to return:** Maximum cherries collected.

**Input/constraints in plain words:**
- Grid is `n x n`.
- `-1` means blocked.
- Moves forward: right/down. Backward trip is same as another right/down trip.
- `n <= 50`, so `O(n^3)` DP is acceptable.

### Sample (Input/Output)
Example 1
```
Input: grid = [[0,1,-1],[1,0,-1],[1,1,1]]
Output: 5
Explanation: One best route collects all 5 cherries.
```

Example 2
```
Input: grid = [[1,1,-1],[1,-1,1],[-1,1,1]]
Output: 0
Explanation: Thorns block every route from start to end.
```

Example 3
```
Input: grid = [[1]]
Output: 1
Explanation: Start cell has one cherry.
```

### Simple idea
A forward trip and a backward trip can be seen as two people walking from start to end at the same time. Both take the same number of steps. Because of that, we can describe the state with `(r1, c1, r2)` and compute `c2 = r1 + c1 - r2`.

### Real-life analogy
Instead of one person going there and returning, imagine two friends walking together from start to finish. They try to cover as many cherries as possible, but they cannot pick the same cherry twice.

### Procedure (what to do)
1. **Use two walkers.** Both start at `(0,0)` and move right or down.
   - Why: this avoids handling backward moves separately.
2. **Use step relation.** `r1+c1 == r2+c2`, so `c2 = r1+c1-r2`.
   - Why: reduces state from 4 values to 3.
3. **Define DP state.** `dp(r1,c1,r2)` = max cherries from these positions to end.
4. **Handle invalid states.** If out of grid or on thorn, return very negative value.
5. **Collect cherries.** Add `grid[r1][c1]`; if second walker is on different cell, add `grid[r2][c2]`.
   - Why: same cell should be counted once.
6. **Try 4 move combinations.** (down,down), (down,right), (right,down), (right,right). Take best.
7. **Memoize and return.** Save results so same state is not recomputed. Final answer is `max(0, dp(0,0,0))`.

### Pseudo-code
```text
dp(r1,c1,r2):
    c2 = r1+c1-r2
    if out of grid or thorn: return -INF
    if at end: return grid[end]
    if memo has state: return it

    gain = grid[r1][c1]
    if (r1,c1) != (r2,c2): gain += grid[r2][c2]

    bestNext = max of 4 move combinations
    memo[state] = gain + bestNext
    return memo[state]

return max(0, dp(0,0,0))
```

### Step-by-step data changes (example)
Example 1 grid:
`[[0,1,-1],[1,0,-1],[1,1,1]]`

| Step | Walker 1 (r1,c1) | Walker 2 (r2,c2) | Cherry gain this step | Why |
|------|-------------------|-------------------|-----------------------|-----|
| 1 | (0,0) | (0,0) | 0 | Same cell, grid has 0. |
| 2 | (1,0) | (0,1) | 2 | Different cells: 1 + 1. |
| 3 | (2,0) | (0,1) move blocked? better (2,0),(1,1?) one valid best gives (2,0),(1,1) impossible by moves; optimal path gives total 5 | - | DP checks all 4 move pairs and keeps best valid. |
| Best result | reaches (2,2),(2,2) | (2,2),(2,2) | total 5 | All reachable cherries collected once. |

The DP explores all valid move pairs; the best total is 5.

### Easy way to remember
- **Round trip = two forward walkers.**
- **Same steps => `c2` is computed.**
- **Same cell counted once.**
- **Thorn means invalid state.**
- **Memoize (remember) states.**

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
A knight is in a dungeon grid. Each cell has a number:
- negative means damage (health goes down),
- positive means magic orb (health goes up),
- zero means no change.

The knight starts at top-left and must reach bottom-right, moving only right or down. Health must always be at least `1`. Find the minimum starting health.

**Real-life example:** Think of a hiking trip where some stops make you tired and some give you water/food. You must never collapse (health below 1). You plan from the destination backward to know how much energy to start with.

**What we need to return:** Minimum initial health needed.

**Input/constraints in plain words:**
- `m x n` grid of integers.
- Moves only right or down.
- Health must stay >= 1 at every cell, including start and end.
- Grid can be up to 200x200.

### Sample (Input/Output)
Example 1
```
Input: dungeon = [[-2,-3,3],[-5,-10,1],[10,30,-5]]
Output: 7
Explanation: Starting with 7 health lets the knight survive to the princess.
```

Example 2
```
Input: dungeon = [[0]]
Output: 1
Explanation: No damage, but health must always be at least 1.
```

Example 3
```
Input: dungeon = [[100]]
Output: 1
Explanation: A big heal still needs only 1 starting health.
```

### Simple idea
Go backwards from the bottom-right cell. For each cell, ask: "What is the minimum health I need when I enter this cell so I can still survive to the end?" This is easier backward because the future (right/down) is already known.

### Real-life analogy
When planning a hard trip, you can start from the finish: "To reach the finish safely, how much water should I have at the last camp? The camp before that?" Going backward gives clear answers.

### Procedure (what to do)
1. **Create a DP table with extra border.** `dp[i][j]` = minimum health needed when entering cell `(i,j)`.
   - Fill with a very large number (INF, meaning impossible for now).
2. **Set base near the end.** Set `dp[m][n-1] = 1` and `dp[m-1][n] = 1`.
   - Why: after the princess cell, you need at least 1 health.
3. **Fill from bottom-right to top-left.**
   - `need = min(dp[i+1][j], dp[i][j+1]) - dungeon[i][j]`
   - `dp[i][j] = max(1, need)`
4. **Why `max(1, need)`?** Health can never drop below 1, even if cell gives a big heal.
5. **Return `dp[0][0]`.** This is the minimum starting health.

### Pseudo-code
```text
dp table of size (m+1)x(n+1) filled with INF
dp[m][n-1] = 1
dp[m-1][n] = 1

for i from m-1 down to 0:
    for j from n-1 down to 0:
        need = min(dp[i+1][j], dp[i][j+1]) - dungeon[i][j]
        dp[i][j] = max(1, need)

return dp[0][0]
```

### Step-by-step data changes (example)
Example 1, bottom-right area:

| Cell (i,j) | dungeon value | min(next down/right need) | need = minNext - value | dp[i][j]=max(1,need) | What happened |
|------------|---------------|---------------------------|------------------------|----------------------|---------------|
| (2,2) | -5 | 1 | 1 - (-5)=6 | 6 | Need 6 before -5 damage. |
| (2,1) | 30 | 6 | 6 - 30 = -24 | 1 | Big heal, but health must stay >=1. |
| (1,2) | 1 | 6 | 6 - 1 = 5 | 5 | Small heal reduces need. |
| (2,0) | 10 | 1 | 1 - 10 = -9 | 1 | Can come up through heal. |
| (1,1) | -10 | min(1,5)=1 | 1 - (-10)=11 | 11 | Heavy damage, need 11. |
| (0,2) | 3 | 5 | 5 - 3 = 2 | 2 | Heal helps. |
| (1,0) | -5 | min(11,1)=1 | 1 - (-5)=6 | 6 | Need 6 before damage. |
| (0,1) | -3 | min(11,2)=2 | 2 - (-3)=5 | 5 | Need 5. |
| (0,0) | -2 | min(6,5)=5 | 5 - (-2)=7 | 7 | Start needs 7. |

Answer is `7`.

### Easy way to remember
- **Go backward from the end.**
- **Need at least 1 health always.**
- **Pick the easier next step:** min of right and down.
- **Formula:** `max(1, min(next) - cell)`.
- **Answer at `dp[0][0]`.**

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
You get a string made of only `(` and `)`. A valid parentheses part means every `(` is closed by a `)` in the right order. Find the length of the longest valid continuous part (substring).

**Real-life example:** Think of opening and closing boxes. You can only close a box that was opened before. A valid sequence has no open box left unclosed in that part.

**What we need to return:** The length (a number), not the substring itself.

**Input/constraints in plain words:**
- String `s` contains only `(` and `)`.
- We need a continuous substring.
- Return 0 if there is no valid substring.
- String can be long, so we want an efficient one-pass solution.

### Sample (Input/Output)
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

### Simple idea
Use a stack (a last-in, first-out list) that stores indexes. Keep a base index before valid matches. When we see `(`, push its index. When we see `)`, pop one. If stack becomes empty, push current index as new base. If not empty, current valid length is `i - stack.top()`.

### Real-life analogy
Imagine placing bookmarks in a row. A bookmark marks where an unmatched `(` is, or a boundary where matching broke. When a `)` finds a matching `(`, the distance from the last bookmark tells how long the valid group is.

### Procedure (what to do)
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

### Step-by-step data changes (example)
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

### Easy way to remember
- **Push index for `(`.**
- **Pop on `)`.**
- **Empty after pop means new base.**
- **Not empty means length = `i - stack.top()`.**
- **Start with `-1` base.**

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

**Real-life example:**  
**File:** [41-word-break-ii.md](41-word-break-ii.md)

### Problem
You are given a string with no spaces and a list of allowed words (a dictionary). You need to break the string into pieces so that every piece is a valid dictionary word. Return all possible sentences you can make.

**Real-life example:** Imagine reading "catsanddog" with no spaces. You know the words "cat", "cats", "and", "sand", "dog". You want all ways to put spaces back in so every word is real.

**What we need to return:** A list of all valid sentences. Each sentence is the original string split into dictionary words with spaces.

**Input/constraints in plain words:**
- `s`: the string we want to split.
- `wordDict`: the list of allowed words.
- We can use the same dictionary word more than once.
- There can be many answers, so the output itself can be large.

### Sample (Input/Output)
Example 1
```
Input: s = "catsanddog", wordDict = ["cat","cats","and","sand","dog"]
Output: ["cat sand dog", "cats and dog"]
Explanation: Two ways to split the string into dictionary words.
```

Example 2
```
Input: s = "pineapplepenapple", wordDict = ["apple","pen","applepen","pine","pineapple"]
Output: ["pine apple pen apple", "pine applepen apple", "pineapple pen apple"]
Explanation: Three different segmentations.
```

Example 3
```
Input: s = "catsandog", wordDict = ["cats","dog","sand","and","cat"]
Output: []
Explanation: No full split is possible because "og" is not a word.
```

### Simple idea
Start at index 0. Try every word that matches the beginning of the remaining string. When a word matches, solve the rest of the string in the same way. Save answers for each starting index so we do not repeat the same work. Saving answers for smaller parts is called memoization (remembering results so we can reuse them).

### Real-life analogy
Think of choosing the first train ticket from a station. After you pick one valid ticket, you still need all ways to finish the rest of the journey from the next station. If you already know all ways to finish from that next station, you just reuse them.

### Procedure (what to do)
1. **Put dictionary words in a fast lookup set.** A set is a collection where checking "is this word here?" is quick.
2. **Define `dfs(i)` as "all sentences from index `i` to end".** `dfs` just means a function that keeps going deeper by calling itself.
3. **Base case:** if `i` is at the end of the string, return `[""]`. This means we finished the split perfectly.
4. **Check memory:** if index `i` was solved before, return the saved list. This avoids repeated work.
5. **Try all cut points `j`:** take `part = s[i:j]`. If `part` is in the dictionary, it is a valid first piece.
6. **Combine with rest:** for every sentence returned by `dfs(j)`, put `part` in front. Add a space only if the rest is not empty.
7. **Save and return:** store the list for `i` in memo, then return it.

### Pseudo-code
```text
function allSentences(i):
    if i == length of s:
        return [""]                  // finished

    if i is in memo:
        return memo[i]

    result = empty list
    for j from i+1 to end of s:
        part = s[i : j]
        if part is in dictionary:
            for rest in allSentences(j):
                if rest is "":
                    add part to result
                else:
                    add (part + " " + rest) to result

    memo[i] = result
    return result
```

### Step-by-step data changes (example)
Example: `s = "catsanddog"`, dictionary has `cat, cats, and, sand, dog`.

| Step | Index `i` | Piece tried | Result from rest | Sentences built |
|------|-----------|-------------|------------------|-----------------|
| 1 | 0 | `"cat"` | need answer from index 3 | waiting |
| 2 | 3 | `"sand"` | need answer from index 7 | waiting |
| 3 | 7 | `"dog"` | `[""]` (end reached) | `"dog"` |
| 4 | 3 | `"sand"` + `"dog"` | rest already known | `"sand dog"` |
| 5 | 0 | `"cat"` + `"sand dog"` | rest already known | `"cat sand dog"` |
| 6 | 0 | `"cats"` | need answer from index 4 | waiting |
| 7 | 4 | `"and"` | index 7 gives `"dog"` | `"and dog"` |
| 8 | 0 | `"cats"` + `"and dog"` | rest already known | `"cats and dog"` |

Final answer: `["cat sand dog", "cats and dog"]`.

### Easy way to remember
- **Pick a valid first word, then solve the rest.**
- **Memo saves work for the same ending position.**
- **End of string returns `[""]` as a success signal.**
- **No extra space when rest is empty.**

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

**Real-life example:**  
**File:** [42-decode-ways-ii.md](42-decode-ways-ii.md)

### Problem
A message is written as digits. `1` means A, `2` means B, ..., `26` means Z. The string can also have `*`, and `*` can stand for any digit from `1` to `9`. We need to count how many different messages this string can mean.

**Real-life example:** Imagine a secret code where some numbers are smudged. Each smudge (`*`) could be any digit from 1 to 9. You want to count all possible real messages.

**What we need to return:** The total number of ways to decode the string. Because the number can be huge, return it modulo `10^9 + 7` (modulo means keep only the remainder after dividing by `10^9 + 7`).

**Input/constraints in plain words:**
- `s`: a string made of digits and `*`.
- `*` means `1` to `9`, not `0`.
- The string can be long (up to `10^5` characters).
- Answer must be returned mod `10^9 + 7`.

### Sample (Input/Output)
Example 1
```
Input: s = "*"
Output: 9
Explanation: '*' can be any of 1..9, so 9 single-letter decodings.
```

Example 2
```
Input: s = "1*"
Output: 18
Explanation: '1' plus '*' gives 9. The pair "1*" gives 9 more (10..19). Total 18.
```

Example 3
```
Input: s = "2*"
Output: 15
Explanation: '2' plus '*' gives 9. Pairs 21..26 give 6. Total 15.
```

Example 4
```
Input: s = "0"
Output: 0
Explanation: '0' alone has no letter.
```

### Simple idea
Count answers step by step from left to right. Let `dp[i]` be the number of ways to decode the first `i` characters. DP (dynamic programming) means we save answers for smaller parts and use them to build bigger answers. At each position, we add ways from a single character and ways from a two-character pair.

### Real-life analogy
It is like walking forward where you can take 1 step or 2 steps. But each step is allowed only when the digit or pair makes a valid letter. A `*` makes one move count as many choices.

### Procedure (what to do)
1. **Set base case:** `dp[0] = 1`. This means there is one way to decode an empty string before we start.
2. **Handle first character:** `dp[1]` is how many ways the first character can be decoded alone.
3. **For each next position `i`, count single-character ways.** If current char is `*`, 9 ways. If it is `1-9`, 1 way. If it is `0`, 0 ways. Multiply by `dp[i-1]`.
4. **Count two-character ways.** Look at the pair formed by previous and current char. Count how many values between 10 and 26 it can represent. Multiply by `dp[i-2]`.
5. **Add both:** `dp[i] = (single ways + pair ways) mod MOD`.
6. **Return `dp[n]`.** This covers the whole string.

### Pseudo-code
```text
dp[0] = 1
dp[1] = waysForSingle(s[0])

for i from 2 to n:
    one = waysForSingle(s[i-1]) * dp[i-1]
    two = waysForPair(s[i-2], s[i-1]) * dp[i-2]
    dp[i] = (one + two) mod MOD

return dp[n]

waysForSingle(ch):
    if ch == '*': return 9
    if ch == '0': return 0
    return 1

waysForPair(a, b):
    handle normal digits and * cases
    return count of values in 10..26
```

### Step-by-step data changes (example)
Example: `s = "1*"`

| Step | String seen | Single-char choices | Two-char choices | Calculation | Value |
|------|-------------|---------------------|------------------|-------------|-------|
| 0 | `""` | - | - | base case | `dp[0]=1` |
| 1 | `"1"` | `"1"` gives 1 | - | `1 * dp[0]` | `dp[1]=1` |
| 2 | `"1*"` | `"*"` gives 9 | `"1*"` can be 10..19, gives 9 | `9*dp[1] + 9*dp[0] = 18` | `dp[2]=18` |

Another example: `s = "2*"` gives single 9 and pair 6 (`21..26`), so total 15.

### Easy way to remember
- **Every decode is 1 char or 2 chars.**
- **`*` means 1-9, never 0.**
- **Use last two DP values:** `dp[i-1]` for single, `dp[i-2]` for pair.
- **Special pair counts:** `1*`=9, `2*`=6, `**`=15.
- **Mod after every step.**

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

## 43. Numbers At Most N Given Digit Set

**Real-life example:**  
**File:** [43-numbers-at-most-n-given-digit-set.md](43-numbers-at-most-n-given-digit-set.md)

### Problem
You have a set of allowed digits, like `["1","3","5","7"]`. You can build numbers using only these digits, and you can reuse digits. Count how many positive numbers you can make that are less than or equal to `n`.

**Real-life example:** You have a keypad that only has certain buttons. You want to know how many different numbers you can type that are not bigger than a given limit `n`.

**What we need to return:** The count of valid positive numbers that are `<= n`.

**Input/constraints in plain words:**
- `digits`: allowed digit characters, from `1` to `9` (no `0`).
- `n`: the upper limit.
- Digits can be reused.
- `n` can be very big (up to `10^9`), so checking every number one by one is too slow.

### Sample (Input/Output)
Example 1
```
Input: digits = ["1","3","5","7"], n = 100
Output: 20
Explanation: 4 one-digit numbers and 16 two-digit numbers; no 3-digit number <= 100.
```

Example 2
```
Input: digits = ["1","4","9"], n = 1000000000
Output: 29523
Explanation: Sum of 3^1 + 3^2 + ... + 3^9 = 29523.
```

Example 3
```
Input: digits = ["7"], n = 8
Output: 1
Explanation: Only "7" is <= 8.
```

### Simple idea
Build the number digit by digit from left to right, like filling boxes. At each position, remember whether we are still exactly matching the prefix of `n` (so we must stay within `n`'s digit). Also remember whether we have started placing digits, so we can count shorter numbers too. This is Digit DP (DP means saving answers for states we already solved).

### Real-life analogy
Imagine writing a number on a form where the maximum allowed is 100. For the first box, you cannot put a digit bigger than 1. If you put something smaller, the next boxes become free because the number is already smaller.

### Procedure (what to do)
1. **Convert `n` to a string.** This makes it easy to read each digit of `n` by position.
2. **Define state `dp(pos, tight, started)`.** `pos` is the current position. `tight` means "are we still equal to `n` so far?" `started` means "have we placed at least one digit?"
3. **If `pos` reaches the end:** return 1 if `started` is true, else 0. We only count real positive numbers.
4. **If not started, we can skip.** Skipping means we leave this position empty and make a shorter number. This counts 1-digit, 2-digit, etc.
5. **Try each allowed digit `d`.** If `tight` is true and `d` is greater than `n`'s digit at `pos`, stop because bigger digits will also be too large.
6. **Move to next position.** New `tight` stays true only if old `tight` was true and `d` equals `n`'s digit. New `started` becomes true.
7. **Save and return.** Store the result for this state in memo so we don't compute it again.

### Pseudo-code
```text
function countWays(pos, tight, started):
    if pos == length(N): return 1 if started else 0
    if state in memo: return memo[state]

    total = 0
    bound = digit of N at pos

    if not started:
        total += countWays(pos+1, tight and bound==0, false)  // make shorter number

    for d in allowed digits:
        if tight and d > bound: break
        total += countWays(pos+1, tight and d==bound, true)

    memo[state] = total
    return total
```

### Step-by-step data changes (example)
Example: `digits = ["1","3","5","7"]`, `n = 100` (string `"100"`)

| Step | Position | tight | started | Choice | What happens | Count |
|------|----------|-------|---------|--------|--------------|-------|
| 1 | any | - | - | 1-digit numbers | `1,3,5,7` are all <= 100 | 4 |
| 2 | any | - | - | 2-digit numbers | 4 choices for first * 4 for second | 16 |
| 3 | 0 | yes | yes | try `1` | matches `1`, continue with tight=yes | possible |
| 4 | 1 | yes | yes | try `1,3,5,7` vs bound `0` | all are bigger than `0`, cannot use while tight | 0 |
| 5 | total | - | - | - | 1-digit + 2-digit + valid 3-digit | 20 |

No 3-digit number made from these digits is <= 100, so total is 20.

### Easy way to remember
- **Build left to right, like writing a number.**
- **`tight` means "still at the limit".** Once smaller, you are free.
- **`started` handles shorter numbers.** Skip means fewer digits.
- **Count only when started.** Empty is not a number.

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

## 44. Shortest Path Visiting All Nodes

**Real-life example:**  
**File:** [44-shortest-path-visiting-all-nodes.md](44-shortest-path-visiting-all-nodes.md)

### Problem
You are given a graph (a network of points connected by lines). You can start at any point. You must visit every point at least once. You may visit points and lines again if needed. Find the smallest number of steps to visit all points.

**Real-life example:** You are delivering parcels in a small neighborhood. You can start at any house. You must visit every house at least once. You can walk the same road again. What is the fewest roads you need to walk?

**What we need to return:** The minimum number of steps (edge walks) to visit all nodes.

**Input/constraints in plain words:**
- `graph[i]` lists neighbors of node `i`.
- The graph is undirected (if A connects to B, B connects to A).
- `1 <= n <= 12` nodes. This small number is a big hint.
- You can start anywhere and revisit nodes.

### Sample (Input/Output)
Example 1
```
Input: graph = [[1,2,3],[0],[0],[0]]
Output: 4
Explanation: Path 1 -> 0 -> 2 -> 0 -> 3 visits all nodes in 4 steps.
```

Example 2
```
Input: graph = [[1],[0,2,4],[1,3,4],[2],[1,2]]
Output: 4
Explanation: Start at 0 and walk 0 -> 1 -> 2 -> 3 then to 4, total 4 steps.
```

Example 3
```
Input: graph = [[0]]
Output: 0
Explanation: A single node is already visited; no steps needed.
```

### Simple idea
Use a bitmask (a number whose bits act like on/off checkboxes) to remember which nodes are visited. Bit `i` is 1 if node `i` is visited. Then use DP (save best answer for each state) where state is `(visitedMask, currentNode)`. Since revisiting is allowed, moving from one node to another costs their shortest path distance.

### Real-life analogy
Think of a checklist with one box per house. A bitmask is that checklist packed into one number. You also remember which house you are standing at now. From there, you try going to an unchecked house by the shortest road.

### Procedure (what to do)
1. **Find shortest distance between every pair of nodes.** Because each edge has cost 1, run BFS (breadth-first search, exploring nearby nodes level by level) from each node.
2. **Create DP table `dp[mask][i]`.** It means: minimum steps to visit nodes in `mask` and end at node `i`. Fill with a very big value.
3. **Set start states.** For each node `i`, `dp[1<<i][i] = 0`. This means "start at `i`, only `i` visited, 0 steps".
4. **Try moving to unvisited nodes.** For state `(mask, i)`, try every node `j` not in mask. New mask is `mask | (1<<j)`. New cost is `dp[mask][i] + dist[i][j]`.
5. **Keep the better cost.** If new cost is smaller, save it in `dp[newMask][j]`.
6. **Answer is min over `dp[fullMask][i]`.** `fullMask` means all nodes visited.

### Pseudo-code
```text
dist = shortest distance between every pair (BFS from each node)

dp[mask][i] = infinity
for each node i:
    dp[1<<i][i] = 0

for mask from 0 to full:
    for i in nodes:
        if dp[mask][i] is infinity: continue
        for j in nodes:
            if j already visited in mask: continue
            newMask = mask | (1<<j)
            newCost = dp[mask][i] + dist[i][j]
            dp[newMask][j] = min(dp[newMask][j], newCost)

answer = min(dp[full][i] for all i)
```

### Step-by-step data changes (example)
Example 1: star graph, center `0`, leaves `1,2,3`. Distance between leaves is 2, center-leaf is 1.

| Step | Visited mask (nodes) | End node | Cost | What happened |
|------|----------------------|----------|------|---------------|
| 1 | only node 1 | 1 | 0 | start at node 1 |
| 2 | nodes 0,1 | 0 | 1 | move 1 -> 0 |
| 3 | nodes 0,1,2 | 2 | 2 | move 0 -> 2 |
| 4 | nodes 0,1,2 | 0 | 3 | another path ends at 0 |
| 5 | all 0,1,2,3 | 3 | 4 | from end 2 go to 3 (cost 2+2), or end 0 go to 3 (cost 3+1) |

Best answer for all visited is 4.

### Easy way to remember
- **Bitmask = visited checklist in one number.**
- **State = (visited set, where I am now).**
- **BFS gives shortest road between any two nodes.**
- **`n <= 12` is the hint** that bitmask DP is fast enough.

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

**Real-life example:**  
**File:** [45-minimum-cost-to-cut-a-stick.md](45-minimum-cost-to-cut-a-stick.md)

### Problem
You have a wooden stick of length `n`. You are given positions where you must cut it. Every time you make a cut, you pay a cost equal to the length of the stick piece you are cutting right now. You can choose the order of cuts. Find the smallest total cost.

**Real-life example:** Imagine cutting a long chocolate bar at marked points. Cutting a big piece feels like more effort. If you choose a smart order, total effort can be less.

**What we need to return:** The minimum total cost to make all required cuts.

**Input/constraints in plain words:**
- `n`: total stick length.
- `cuts`: positions where cuts must happen.
- You can do cuts in any order.
- Cost of one cut = length of the current piece being cut.
- There can be around 100 cuts, so trying every order is too slow.

### Sample (Input/Output)
Example 1
```
Input: n = 7, cuts = [1,3,4,5]
Output: 16
Explanation: Cut at 3 (cost 7), then 1 (cost 3) and 5 (cost 4), then 4 (cost 2) = 16.
```

Example 2
```
Input: n = 9, cuts = [5,6,1,4,2]
Output: 22
Explanation: Sort the cuts first, then choose the best order using interval DP.
```

Example 3
```
Input: n = 7, cuts = []
Output: 0
Explanation: No cuts needed, so the cost is 0.
```

### Simple idea
Add the stick ends `0` and `n` to the cuts and sort them. For a segment between two boundaries, think about which cut is done **last** inside that segment. That last cut costs the whole segment length. After that, left and right parts become smaller independent problems. This is Interval DP (DP on ranges/segments: save answers for small ranges, build bigger ranges).

### Real-life analogy
Think of cutting a cake slice at marked lines. The last cut inside that slice happened when the slice was still whole, so that cut "pays" for the whole slice size.

### Procedure (what to do)
1. **Build boundary list.** Make `points = [0] + cuts + [n]` and sort it.
2. **Define `dp[i][j]`.** It means minimum cost to do all cuts strictly between `points[i]` and `points[j]`.
3. **Base case:** if `j == i+1`, there is no cut between them, so cost is 0.
4. **Try every possible last cut `k` inside segment.** `k` is between `i+1` and `j-1`.
5. **Use formula:** `dp[i][j] = (points[j] - points[i]) + min(dp[i][k] + dp[k][j])`.
6. **Fill by increasing segment length.** Small segments first, because big segments need them.
7. **Answer is `dp[0][m-1]`.** This covers the whole stick.

### Pseudo-code
```text
points = sorted([0] + cuts + [n])
m = len(points)
dp = m x m filled with 0

for length from 2 to m-1:
    for i from 0 to m-length-1:
        j = i + length
        best = very large
        for k from i+1 to j-1:
            best = min(best, dp[i][k] + dp[k][j])
        dp[i][j] = best + (points[j] - points[i])

return dp[0][m-1]
```

### Step-by-step data changes (example)
Example 1: `n=7, cuts=[1,3,4,5]`, points = `[0,1,3,4,5,7]`

| Step | Segment (points) | Segment length cost | Last cut tried | Left + Right cost | Total | Best |
|------|-------------------|---------------------|----------------|-------------------|-------|------|
| 1 | `[0,1,3]` | 3 | at 1 | 0 + 0 | 3 | 3 |
| 2 | `[3,4,5]` | 2 | at 4 | 0 + 0 | 2 | 2 |
| 3 | `[3,4,5,7]` | 4 | at 4 | 0 + 2 | 6 | 6 |
| 4 | `[3,4,5,7]` | 4 | at 5 | 2 + 0 | 6 | 6 |
| 5 | `[0..7]` | 7 | at 3 | 3 + 6 | 16 | 16 |

Result is 16.

### Easy way to remember
- **Add ends 0 and n.** Every segment becomes clear.
- **Last cut pays full segment length.** This is the key trick.
- **Split left and right.** After last cut, sides are independent.
- **Small ranges first.** Big ranges use saved small answers.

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

**Real-life example:**  
**File:** [46-word-ladder-ii.md](46-word-ladder-ii.md)

### Problem
You are given a start word, an end word, and a word list. You can change one letter at a time, and every new word must be in the word list. Find all shortest paths that change the start word into the end word.

**Real-life example:** Think of a word puzzle where you change "hit" to "cog" one letter at a time: hit -> hot -> dot -> dog -> cog. Every step must be a real allowed word. You want all shortest puzzles.

**What we need to return:** A list of all shortest transformation sequences. If there is no way, return an empty list.

**Input/constraints in plain words:**
- `beginWord`: the starting word.
- `endWord`: the target word.
- `wordList`: allowed words.
- Change exactly one letter at a time.
- New word must be in `wordList`.
- Return only shortest paths, not longer ones.

### Sample (Input/Output)
Example 1
```
Input: beginWord = "hit", endWord = "cog",
       wordList = ["hot","dot","dog","lot","log","cog"]
Output: [["hit","hot","dot","dog","cog"],
         ["hit","hot","lot","log","cog"]]
Explanation: Both chains change one letter per step and have the same minimum length 5.
```

Example 2
```
Input: beginWord = "hit", endWord = "cog",
       wordList = ["hot","dot","dog","lot","log"]
Output: []
Explanation: "cog" is not in the list, so it can never be reached.
```

### Simple idea
Use two passes. First, BFS (breadth-first search, exploring level by level) finds the shortest distance from `beginWord` to every reachable word. Second, DFS (depth-first search, going deep along one path) builds paths but only moves to words whose distance is exactly one more. This gives all shortest paths.

### Real-life analogy
Imagine finding shortest routes in a city map. First you mark every place with "how far from start". Then you walk only along roads that go one step farther from start, so you never take a longer route.

### Procedure (what to do)
1. **Check if `endWord` exists.** If not in `wordList`, return empty list immediately.
2. **Build pattern buckets.** For a word like `hot`, make patterns `*ot`, `h*t`, `ho*`. Words sharing a pattern differ by one letter. This helps find neighbors quickly.
3. **Run BFS from `beginWord`.** Record `dist[word]` = shortest distance from start. Stop expanding deeper after reaching `endWord` level.
4. **Run DFS from `beginWord`.** From current word, try neighbors whose `dist` is `currentDist + 1`.
5. **When `endWord` is reached, save path.** Make a copy of the current path.
6. **Backtrack.** Remove last word and try another neighbor. Backtracking means "undo last choice and try another".

### Pseudo-code
```text
if endWord not in wordList: return []

build pattern -> words map

BFS from beginWord:
    set dist[beginWord] = 0
    visit level by level, record dist for new words

if endWord not reached: return []

DFS(word, path):
    if word == endWord:
        save copy of path
        return
    for neighbor with dist[neighbor] == dist[word] + 1:
        add neighbor to path
        DFS(neighbor, path)
        remove neighbor from path
```

### Step-by-step data changes (example)
Example 1: `begin=hit`, `end=cog`

| Step | BFS level | Words found | Distance from `hit` | Note |
|------|-----------|-------------|---------------------|------|
| 1 | 0 | `hit` | 0 | start |
| 2 | 1 | `hot` | 1 | one letter change from hit |
| 3 | 2 | `dot`, `lot` | 2 | neighbors of hot |
| 4 | 3 | `dog`, `log` | 3 | neighbors of dot/lot |
| 5 | 4 | `cog` | 4 | reached end |

DFS then follows only distance +1 edges:
`hit->hot->dot->dog->cog` and `hit->hot->lot->log->cog`.

### Easy way to remember
- **BFS gives shortest distance.** It explores by levels.
- **DFS builds paths only on `dist+1` edges.** This keeps paths shortest.
- **Pattern buckets find neighbors fast.** `h*t` connects `hot`, `hit`, etc.
- **Backtrack means undo and try another path.**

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

**Real-life example:**  
**File:** [47-alien-dictionary.md](47-alien-dictionary.md)

### Problem
You are given words sorted by an unknown alien alphabet. You need to find the order of letters in that alien alphabet. If there are many valid orders, any one is fine. If it is impossible, return an empty string.

**Real-life example:** Imagine you see a dictionary from another planet. You don't know their alphabet order, but you see words in sorted order. By comparing words, you can guess which letter comes before which.

**What we need to return:** A string with letters in a valid alien order, or `""` if impossible.

**Input/constraints in plain words:**
- `words`: a list of words sorted by alien rules.
- Words contain lowercase letters.
- If no valid order exists, return `""`.
- If many orders exist, return any one.

### Sample (Input/Output)
Example 1
```
Input: words = ["wrt","wrf","er","ett","rftt"]
Output: "wertf"
Explanation: w before r, t before f, r before e, e before t => w e r t f.
```

Example 2
```
Input: words = ["z","x","z"]
Output: ""
Explanation: z must come before x (from "z","x") but x before z (from "x","z") -> cycle.
```

### Simple idea
Compare adjacent words. The first different letter gives a rule: "this letter comes before that letter". Build a graph (a map of arrows) from these rules. Then do a topological sort (put items in an order that respects all "before" arrows). If there is a cycle (a loop), no valid order exists.

### Real-life analogy
Think of class prerequisites: you must take Math before Physics, Physics before Robotics. You draw arrows for "before" rules. Then you list subjects so every arrow goes forward. If rules make a loop, it is impossible.

### Procedure (what to do)
1. **Create a node for every letter seen.** Every letter in any word must appear in the answer.
2. **Compare adjacent words only.** `words[i]` and `words[i+1]` are enough because the list is sorted.
3. **Find first different character.** If `a[j] != b[j]`, add rule `a[j] -> b[j]`.
4. **Check prefix problem.** If all compared chars are same but first word is longer (like `"abc"` before `"ab"`), return `""`.
5. **Run topological sort (Kahn's algorithm).** Start with letters that have no incoming arrow (in-degree 0). Remove them one by one and reduce neighbors' in-degree.
6. **Check cycle.** If output length is smaller than number of unique letters, some letters are stuck in a cycle, so return `""`.

### Pseudo-code
```text
create graph node for every letter in words

for each adjacent pair (a, b):
    find first index j where a[j] != b[j]
    if no difference and len(a) > len(b): return ""
    if difference found: add edge a[j] -> b[j]

queue = all letters with in-degree 0
order = ""

while queue not empty:
    c = pop queue
    order += c
    for neighbor of c:
        in-degree[neighbor]--
        if in-degree[neighbor] == 0: push neighbor

if order length != number of letters: return ""
return order
```

### Step-by-step data changes (example)
Example 1: `["wrt","wrf","er","ett","rftt"]`

| Step | Compare words | First difference | Rule added | In-degree idea |
|------|---------------|------------------|------------|----------------|
| 1 | `wrt` vs `wrf` | index 2: `t` vs `f` | `t -> f` | `f` needs `t` first |
| 2 | `wrf` vs `er` | index 0: `w` vs `e` | `w -> e` | `e` needs `w` |
| 3 | `er` vs `ett` | index 1: `r` vs `t` | `r -> t` | `t` needs `r` |
| 4 | `ett` vs `rftt` | index 0: `e` vs `r` | `e -> r` | `r` needs `e` |

Topological order: `w, e, r, t, f` -> `"wertf"`.

### Easy way to remember
- **Only adjacent words matter.**
- **Only first difference gives a rule.**
- **Prefix conflict is invalid:** `"abc"` cannot come before `"ab"`.
- **Topological sort respects all arrows.**
- **Missing letters in result means cycle.**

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

**Real-life example:**  
**File:** [48-cheapest-flights-within-k-stops.md](48-cheapest-flights-within-k-stops.md)

### Problem
You have `n` cities and some flights. Each flight has a price. You want to go from city `src` to city `dst` using at most `k` stops. A stop means an intermediate city where you change flights. Find the cheapest total price.

**Real-life example:** You want to fly from city A to city D. You can take a direct flight, or stop at B or C. But you may have a rule: "at most 1 stop". You want the cheapest ticket plan that follows this rule.

**What we need to return:** The minimum price to reach `dst` within `k` stops, or `-1` if impossible.

**Input/constraints in plain words:**
- `n`: number of cities, numbered `0` to `n-1`.
- `flights`: each item is `[from, to, price]`.
- `src`: starting city.
- `dst`: destination city.
- `k`: maximum allowed stops. `k` stops means at most `k+1` flights.

### Sample (Input/Output)
Example 1
```
Input: n=4, flights=[[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]],
       src=0, dst=3, k=1
Output: 700
Explanation: 0->1->3 costs 100+600=700 with 1 stop. The cheaper 0->1->2->3 needs 2 stops.
```

Example 2
```
Input: n=3, flights=[[0,1,100],[1,2,100],[0,2,500]], src=0, dst=2, k=1
Output: 200
Explanation: 0->1->2 costs 200 with 1 stop, which beats the direct 500.
```

Example 3
```
Input: n=3, flights=[[0,1,100],[1,2,100],[0,2,500]], src=0, dst=2, k=0
Output: 500
Explanation: With 0 stops only the direct flight is allowed.
```

### Simple idea
Use Bellman-Ford style rounds. In each round, we allow one more flight. Do `k+1` rounds because `k` stops means `k+1` flights. Important: in each round, use prices from the previous round only, so we don't accidentally take too many flights in one round.

### Real-life analogy
Think of travel passes. Round 1 means "can take 1 flight". Round 2 means "can take 2 flights total". You only upgrade your ticket using last round's options, so you don't cheat by taking extra flights in the same round.

### Procedure (what to do)
1. **Set distance array.** `dist[i]` = cheapest known price to reach city `i`. Set `dist[src]=0`, others to a very big value.
2. **Repeat `k+1` rounds.** Each round allows one more flight.
3. **Copy old distances.** Make `nextDist = dist.copy()`. We read from `dist` (previous round) and write to `nextDist`.
4. **Relax every flight.** For flight `u -> v` with price `w`, if `dist[u] + w < nextDist[v]`, update `nextDist[v]`.
5. **Replace distances.** Set `dist = nextDist` after the round.
6. **Return answer.** If `dist[dst]` is still very big, return `-1`; else return it.

### Pseudo-code
```text
dist = [INF, INF, ..., INF]
dist[src] = 0

repeat k+1 times:
    nextDist = copy of dist
    for each flight (u, v, price):
        if dist[u] is not INF:
            nextDist[v] = min(nextDist[v], dist[u] + price)
    dist = nextDist

if dist[dst] is INF: return -1
return dist[dst]
```

### Step-by-step data changes (example)
Example 1: `src=0, dst=3, k=1` (so 2 rounds)

| Round | Flights allowed | dist before round | Important updates | dist after round |
|-------|-----------------|-------------------|-------------------|------------------|
| start | 0 | `[0, INF, INF, INF]` | - | `[0, INF, INF, INF]` |
| 1 | 1 flight | `[0, INF, INF, INF]` | `0->1` gives 100 | `[0, 100, INF, INF]` |
| 2 | 2 flights | `[0, 100, INF, INF]` | `1->2` gives 200, `1->3` gives 700 | `[0, 100, 200, 700]` |

Answer is 700. The path `0->1->2->3` would need a 3rd flight, which is not allowed.

### Easy way to remember
- **`k` stops = `k+1` flights = `k+1` rounds.**
- **Use a copy each round.** This enforces the flight limit.
- **Relax all flights in every round.** Simple and safe.
- **INF means unreachable so far.**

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

## 49. Network Delay Time

**Real-life example:**  
**File:** [49-network-delay-time.md](49-network-delay-time.md)

### Problem
You have `n` network nodes. A signal starts at node `k`. Each directed edge `(u, v, w)` means a signal takes `w` time to travel from `u` to `v`. Find how long it takes for all nodes to receive the signal. If some node cannot receive it, return `-1`.

**Real-life example:** Imagine sending a message in a group of computers. The message starts at one computer and travels through cables. Each cable takes some time. You want to know when the last computer gets the message.

**What we need to return:** The minimum time when all nodes have received the signal, or `-1`.

**Input/constraints in plain words:**
- `times`: list of `[u, v, w]` meaning signal goes from `u` to `v` in `w` time.
- `n`: number of nodes, labeled `1` to `n`.
- `k`: starting node.
- Edges are directed (one-way).
- Times are positive.

### Sample (Input/Output)
Example 1
```
Input: times = [[2,1,1],[2,3,1],[3,4,1]], n = 4, k = 2
Output: 2
Explanation: Node 1 and 3 take 1, node 4 takes 2. The largest is 2.
```

Example 2
```
Input: times = [[1,2,1]], n = 2, k = 1
Output: 1
Explanation: Node 2 receives the signal in 1 time unit.
```

Example 3
```
Input: times = [[1,2,1]], n = 2, k = 2
Output: -1
Explanation: Starting at node 2, node 1 never receives the signal.
```

### Simple idea
Use Dijkstra's algorithm. Dijkstra is a method for finding shortest time from one start node when all edge times are non-negative. It always picks the node with the smallest known time next. After finding shortest time to all nodes, the answer is the maximum of those times.

### Real-life analogy
Imagine water flowing through pipes from one source. Water reaches closer places first. If all pipes take positive time, the first time you reach a place through the fastest known route is final.

### Procedure (what to do)
1. **Build a graph.** For each edge `[u,v,w]`, store `v,w` in `graph[u]`.
2. **Create distance array.** `dist[i]` = shortest time to reach node `i`. Set all to infinity (very big), and `dist[k]=0`.
3. **Use a min-heap.** A min-heap (priority queue) always gives the smallest distance first. Push `(0, k)`.
4. **Pop smallest node.** If this distance is old/stale (bigger than `dist[u]`), skip it.
5. **Relax neighbors.** For each neighbor `v` with time `w`, if `dist[u] + w` is smaller, update `dist[v]` and push it into heap.
6. **Check all nodes.** If any node is still infinity, return `-1`. Otherwise return the maximum distance.

### Pseudo-code
```text
dist[1..n] = INF
dist[k] = 0
heap = min-heap with (0, k)

while heap not empty:
    (d, u) = pop smallest
    if d > dist[u]: continue
    for each edge (u -> v, w):
        nd = d + w
        if nd < dist[v]:
            dist[v] = nd
            push (nd, v) into heap

if any dist[i] is INF: return -1
return max(dist[1..n])
```

### Step-by-step data changes (example)
Example 1: `times = [[2,1,1],[2,3,1],[3,4,1]], n=4, k=2`

| Step | Pop from heap | Current shortest times `[1,2,3,4]` | What happened |
|------|---------------|-----------------------------------|----------------|
| 1 | `(0,2)` | `[INF,0,INF,INF]` | start at node 2 |
| 2 | relax 2's edges | `[1,0,1,INF]` | reach node 1 in 1, node 3 in 1 |
| 3 | `(1,1)` | `[1,0,1,INF]` | node 1 has no useful outgoing edge |
| 4 | `(1,3)` | `[1,0,1,2]` | reach node 4 through node 3 in 2 |
| 5 | `(2,4)` | `[1,0,1,2]` | done |

Max time is 2, so answer is 2.

### Easy way to remember
- **Dijkstra = always expand closest node first.**
- **Positive times mean first finalized distance is safe.**
- **Skip stale heap entries.**
- **Answer is max shortest distance, not sum.**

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

## 50. Number of Islands II

**Real-life example:**  
**File:** [50-number-of-islands-ii.md](50-number-of-islands-ii.md)

### Problem
You start with a grid full of water. One by one, some cells become land. After each new land cell, you need to tell how many islands exist right now.

An island is a group of land cells connected up, down, left, or right. Diagonal does not count.

**Real-life example:** Imagine an empty sea map. You place small land tiles one at a time. Sometimes a new tile forms a new island, and sometimes it connects two islands into one. After each tile, you report the island count.

**What we need to return:** A list of island counts after each operation.

**Input/constraints in plain words:**
- `m, n`: grid size.
- `positions`: list of `[r, c]` cells that become land in order.
- A position can repeat; repeated position should not change the count.
- Grid can be large, and there can be many operations.

### Sample (Input/Output)
Example 1
```
Input: m=3, n=3, positions=[[0,0],[0,1],[1,2],[2,1]]
Output: [1,1,2,3]
Explanation: Each step: (0,0)=1; (0,1) joins it=1; (1,2) new=2; (2,1) new=3.
```

Example 2
```
Input: m=3, n=3, positions=[[0,0],[0,1],[1,1],[2,2]]
Output: [1,1,1,2]
Explanation: (1,1) joins (0,0) and (0,1) into one island; (2,2) is separate => 2.
```

Example 3
```
Input: m=2, n=2, positions=[[0,0],[0,0]]
Output: [1,1]
Explanation: The second addition is a duplicate; the island count does not change.
```

### Simple idea
Use DSU (Disjoint Set Union), also called Union-Find. It is a structure that keeps groups and can quickly merge two groups. Each land cell starts as its own island. When we add a land cell, we check its 4 neighbors. If a neighbor is already land, we union (merge) them. Each successful merge reduces island count by 1.

### Real-life analogy
Think of separate friend circles. A new person arrives and may know people from different circles. When circles connect through this person, they become one bigger circle. The number of circles goes down.

### Procedure (what to do)
1. **Make DSU for all cells.** Map cell `(r,c)` to id `r*n + c`.
2. **Keep a land marker.** A boolean/array tells whether a cell is already land.
3. **For each position, check duplicate.** If already land, append current count and continue.
4. **Mark new land.** Set land true and do `count += 1` because it starts as a new island.
5. **Check 4 neighbors.** For up/down/left/right, if neighbor is inside grid and is land, try to union.
6. **On successful union, decrease count.** `union` returns true only when two different islands merged, so do `count -= 1`.
7. **Append count.** Save the island count after this operation.

### Pseudo-code
```text
dsu = UnionFind(m*n)
land = false for all cells
count = 0
answer = []

for each (r, c) in positions:
    id = r*n + c
    if land[id]:
        answer.add(count)
        continue

    land[id] = true
    count += 1

    for each neighbor (nr, nc):
        if inside grid and land[nr*nc]:
            if dsu.union(id, neighborId):
                count -= 1

    answer.add(count)

return answer
```

### Step-by-step data changes (example)
Example 2: `m=3,n=3, positions=[[0,0],[0,1],[1,1],[2,2]]`

| Step | Add cell | Neighbor lands | Union result | Count change | Count after |
|------|----------|----------------|--------------|--------------|-------------|
| 1 | `(0,0)` | none | - | +1 | 1 |
| 2 | `(0,1)` | none adjacent land yet | no merge | +1 | 2? wait, check neighbors: (0,0) is left neighbor |
| 2b | `(0,1)` | `(0,0)` | merged | +1 then -1 | 1 |
| 3 | `(1,1)` | `(0,1),(0,0)` area | merges into same island | +1 then -1 | 1 |
| 4 | `(2,2)` | none | no merge | +1 | 2 |

Final output: `[1,1,1,2]`.

### Easy way to remember
- **New land = +1 island.**
- **Merge with existing neighbor island = -1.**
- **DSU quickly knows if two cells are already in same island.**
- **Duplicate land changes nothing.**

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

**Real-life example:**  
**File:** [51-making-a-large-island.md](51-making-a-large-island.md)

### Problem
You are given a square grid. Each cell is either water (`0`) or land (`1`). Land cells that touch up, down, left, or right form an island.

You are allowed to change **at most one** water cell into land. After that one change, what is the biggest island you can get?

**Real-life example:** Imagine small islands in a sea. You can build one bridge-tile in water to connect nearby islands into one bigger island.

**What we need to return:** The size (number of land cells) of the largest island possible.

**Input/constraints in plain words:**
- `grid` is an `n x n` grid.
- Each cell is `0` (water) or `1` (land).
- You can flip at most one `0` to `1`.
- `n` can be up to 500, so we need a fast solution.

### Sample (Input/Output)
Example 1
```
Input: grid = [[1,0],[0,1]]
Output: 3
Explanation: Flip either 0; it connects the two 1s into one island of size 3.
```

Example 2
```
Input: grid = [[1,1],[1,0]]
Output: 4
Explanation: Flip the single 0 to join the island of size 3, giving 4.
```

Example 3
```
Input: grid = [[1,1],[1,1]]
Output: 4
Explanation: No 0 to flip; the whole grid is already one island.
```

### Simple idea
First, give every island a name (an ID) and remember its size. Then check each water cell: if we flip it, which different islands around it would join? Add their sizes plus 1 for the flipped cell. This way we do the hard work once.

### Real-life analogy
Think of separate friend groups in a school. Each group already has a known size. An empty chair is between groups. If one new student sits there, they can connect all nearby different groups into one bigger group.

### Procedure (what to do)
1. **Give each land cell a group ID.** We use a helper structure called Union-Find (also called DSU, Disjoint Set Union). It quickly merges cells that belong to the same island.
2. **Merge neighboring land cells.** For every land cell, look up, down, left, right. If neighbor is land, merge them into the same group.
3. **Count size of every group.** For each land cell, find its root ID (the group's leader) and increase that group's size.
4. **Remember the best existing island.** This handles the case where there is no water to flip.
5. **Try flipping every water cell.** For a water cell, look at its 4 neighbors. If a neighbor is land, get its group root ID. Use a set (a collection that keeps only unique items) so the same island is not counted twice.
6. **Compute candidate size.** Candidate = `1 + sum of sizes of unique neighboring islands`. Update the best answer.
7. **Return the best answer.**

### Pseudo-code
```text
make DSU for all cells
for each land cell:
    merge with land neighbors

count size of each island group
best = largest existing island size
if best == 0: return 1

for each water cell:
    roots = empty set
    for each neighbor:
        if neighbor is land: add its root to roots
    candidate = 1
    for each root in roots: candidate += size[root]
    best = max(best, candidate)

return best
```

### Step-by-step data changes (example)
Example 1: `[[1,0],[0,1]]`

| Step | Current cell | Neighbor island IDs (unique) | Sizes added | Candidate / Best |
|------|---------------|------------------------------|-------------|------------------|
| Build islands | (0,0) is land | ID A | size 1 | best existing = 1 |
| Build islands | (1,1) is land | ID B | size 1 | best existing = 1 |
| Try flip (0,1) | water | A, B | 1 + 1 + 1 | candidate 3, best 3 |
| Try flip (1,0) | water | B, A | 1 + 1 + 1 | candidate 3, best 3 |

Final answer is `3`.

### Easy way to remember
- **Label first, test later.** First know island sizes, then test flips.
- **Flip gives +1.** The flipped water cell itself becomes land.
- **Unique neighbors only.** A set prevents counting the same island twice.
- **Don't forget all-land grid.** The answer may already be the whole grid.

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

**Real-life example:**  
**File:** [52-critical-connections-in-a-network.md](52-critical-connections-in-a-network.md)

### Problem
You have servers connected by cables. The connections are two-way. A cable is **critical** if removing it splits the network into separate parts.

Your job is to find all critical cables.

**Real-life example:** Think of roads between cities. A bridge road is critical if, when it breaks, some cities cannot reach others.

**What we need to return:** A list of connections `[a, b]` that are critical.

**Input/constraints in plain words:**
- `n` servers numbered from `0` to `n-1`.
- `connections` gives pairs `[a, b]`.
- The graph can be large (`n` and edges can be around 100000).
- We need an efficient way, not checking every edge by removing it.

### Sample (Input/Output)
Example 1
```
Input: n = 4, connections = [[0,1],[1,2],[2,0],[1,3]]
Output: [[1,3]]
Explanation: 0-1-2 form a cycle, so none of those edges is critical. Only 1-3 is a bridge.
```

Example 2
```
Input: n = 2, connections = [[0,1]]
Output: [[0,1]]
Explanation: The only cable is critical; removing it splits the network.
```

Example 3
```
Input: n = 5, connections = [[0,1],[1,2],[2,0],[1,3],[3,4]]
Output: [[3,4],[1,3]]   (order may vary)
Explanation: The triangle 0-1-2 is safe, but 1-3 and 3-4 are bridges.
```

### Simple idea
Walk through the graph using DFS (Depth-First Search, meaning go as deep as possible before coming back). While walking, give each node a visit time. Also track the earliest visit time reachable from that node. If a child's subtree cannot reach back to the parent or above, the edge to that child is critical.

### Real-life analogy
Imagine exploring caves with ropes. Each room gets a timestamp when you enter. If a side cave has no back rope to any room you visited before its entrance, then the tunnel to that side cave is the only way in. Breaking it isolates that side cave.

### Procedure (what to do)
1. **Build the graph.** For every connection, add both directions because cables are two-way.
2. **Prepare two numbers for each node.** `disc[u]` is discovery time (when first visited). `low[u]` is the lowest discovery time reachable from `u`'s DFS area.
3. **Start DFS.** When you visit `u`, set `disc[u] = low[u] = timer` and increase timer.
4. **Check neighbors.** If neighbor is the parent, skip it. If not visited, DFS into it. After coming back, update `low[u] = min(low[u], low[v])`.
5. **Bridge test.** After visiting child `v`, if `low[v] > disc[u]`, then edge `u-v` is critical. Why? Because `v`'s side cannot reach `u` or any earlier node without this edge.
6. **Back edge case.** If neighbor `v` is already visited (and not parent), it is a back edge. Update `low[u] = min(low[u], disc[v])`.
7. **Collect all bridges.** Return them.

### Pseudo-code
```text
build graph
disc = 0 for all, low = 0 for all, timer = 0

function dfs(u, parent):
    timer++
    disc[u] = low[u] = timer
    for v in neighbors of u:
        if v == parent: continue
        if disc[v] == 0:
            dfs(v, u)
            low[u] = min(low[u], low[v])
            if low[v] > disc[u]:
                record edge u-v as bridge
        else:
            low[u] = min(low[u], disc[v])

run dfs from unvisited nodes
return bridges
```

### Step-by-step data changes (example)
Example 1: edges `0-1, 1-2, 2-0, 1-3`

| Step | DFS action | disc | low | Bridge found? | Why |
|------|------------|------|-----|---------------|-----|
| 1 | Visit 0 | disc[0]=1 | low[0]=1 | No | Start node |
| 2 | Visit 1 from 0 | disc[1]=2 | low[1]=2 | No | Tree edge |
| 3 | Visit 2 from 1 | disc[2]=3 | low[2]=3 | No | Tree edge |
| 4 | 2 sees 0 (visited) | disc[2]=3 | low[2]=1 | No | Back edge to 0 |
| 5 | Return to 1 | disc[1]=2 | low[1]=1 | No | low[2]=1 is not > disc[1]=2 |
| 6 | Visit 3 from 1 | disc[3]=4 | low[3]=4 | No | Tree edge |
| 7 | Return to 1 from 3 | disc[1]=2 | low[1]=1 | **Yes: 1-3** | low[3]=4 > disc[1]=2 |

Answer: `[[1,3]]`.

### Easy way to remember
- **disc = when I arrived.** low = earliest arrival I can reach.
- **Bridge rule:** `low[child] > disc[parent]` means no back route.
- **Back edge updates low.** It gives an alternate route.
- **One DFS pass.** We get all bridges in one walk.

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

**Real-life example:**  
**File:** [53-articulation-points.md](53-articulation-points.md)

### Problem
You have an undirected graph (connections go both ways). An **articulation point** is a node that, if removed, breaks the graph into more pieces.

Your job is to find all such nodes.

**Real-life example:** Think of a city road network. An articulation point is like a single important junction. If it closes, some areas cannot reach others.

**What we need to return:** The list of articulation points.

**Input/constraints in plain words:**
- `n` vertices and a list of edges `[u, v]`.
- Graph is undirected.
- `n` and edges can be large (around 100000).
- A node can be an articulation point even if it is not a bridge endpoint.

### Sample (Input/Output)
Example 1
```
Input: n = 5, edges = [[0,1],[1,2],[2,0],[1,3],[3,4]]
Output: [1,3]
Explanation: Removing 1 splits off 3-4; removing 3 splits off 4.
```

Example 2
```
Input: n = 4, edges = [[0,1],[1,2],[2,3]]
Output: [1,2]
Explanation: This is a path; every inner vertex disconnects the graph.
```

Example 3
```
Input: n = 3, edges = [[0,1],[1,2],[2,0]]
Output: []
Explanation: A triangle stays connected after removing any single vertex.
```

### Simple idea
Use the same DFS time idea as bridges. For a node, look at its DFS children. If a child cannot reach back to an ancestor of the current node, then removing the current node disconnects that child side. The root node has a special rule.

### Real-life analogy
Imagine a tour guide leading groups through rooms. If a group can only return to the main hall by passing through the guide's current room, that room is critical. Remove it, and that group gets stuck.

### Procedure (what to do)
1. **Build the graph** as an adjacency list (for each node, list its neighbors).
2. **Track `disc` and `low`.** `disc[u]` is visit time, `low[u]` is earliest visit time reachable from `u`'s DFS subtree.
3. **DFS visit.** Set `disc[u]=low[u]=timer++`, and count DFS children.
4. **For an unvisited neighbor `v`:** DFS into it, then set `low[u]=min(low[u], low[v])`.
5. **Articulation rule for non-root:** if `parent != -1` and `low[v] >= disc[u]`, mark `u`. `>=` means child cannot reach above `u`.
6. **Root rule:** if `parent == -1` and `children > 1`, mark root. Two DFS children mean removing root separates them.
7. **Back edge:** if `v` is visited and not parent, `low[u]=min(low[u], disc[v])`.

### Pseudo-code
```text
disc=0, low=0, timer=0, mark all not articulation

function dfs(u, parent):
    disc[u]=low[u]=++timer
    children = 0
    for v in neighbors[u]:
        if v == parent: continue
        if disc[v] == 0:
            children++
            dfs(v, u)
            low[u] = min(low[u], low[v])
            if parent != -1 and low[v] >= disc[u]: mark u
        else:
            low[u] = min(low[u], disc[v])
    if parent == -1 and children > 1: mark u

run dfs for all unvisited nodes
return marked nodes
```

### Step-by-step data changes (example)
Example 1: `0-1-2-0` and `1-3-4`

| Step | Node / event | disc | low | Children/Check | Marked? | Why |
|------|---------------|------|-----|----------------|---------|-----|
| 1 | Visit 0 (root) | 1 | 1 | children=0 | No | Root rule checked later |
| 2 | Visit 1 | 2 | 2 | child of 0 | - | DFS deeper |
| 3 | Visit 2 | 3 | 1 after back edge to 0 | back edge | No | Cycle gives back route |
| 4 | Back to 1 | 2 | 1 | `low[2]>=disc[1]? 1>=2` No | No | 2 can reach 0 |
| 5 | Visit 3 | 4 | 4 | child of 1 | - | DFS deeper |
| 6 | Visit 4 | 5 | 5 | child of 3 | - | leaf side |
| 7 | Back to 3 | 4 | 4 | `low[4]>=disc[3]? 5>=4` Yes | **3** | 4 cannot reach above 3 |
| 8 | Back to 1 | 2 | 1 | `low[3]>=disc[1]? 4>=2` Yes | **1** | 3-side cannot reach above 1 |
| 9 | Back to 0 | 1 | 1 | root children=1 | No | Root has only one DFS child |

Answer: `[1,3]`.

### Easy way to remember
- **Same as bridges, but node removal.** Use `>=` instead of `>`.
- **Root is special.** Root is critical only with more than one DFS child.
- **low means back reach.** If child cannot reach above you, you are important.
- **Mark once.** A node may satisfy condition multiple times; marking once is enough.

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

**Real-life example:**  
**File:** [54-strongly-connected-components.md](54-strongly-connected-components.md)

### Problem
You have a **directed** graph. In a directed graph, edges have a direction, like one-way roads.

A Strongly Connected Component (SCC) is a group of nodes where every node in the group can reach every other node in that group by following directions.

**Real-life example:** Imagine one-way streets in a city. An SCC is a neighborhood where you can drive from any place to any other place and come back, even with one-way streets.

**What we need to return:** All SCC groups.

**Input/constraints in plain words:**
- `n` nodes.
- `edges` as `[u, v]` meaning `u -> v`.
- Graph can be large.
- Each node belongs to exactly one SCC.

### Sample (Input/Output)
Example 1
```
Input: n = 5, edges = [[1,0],[0,2],[2,1],[0,3],[3,4]]
Output: [[0,1,2],[3],[4]]
Explanation: 0,1,2 reach each other. 3 reaches 4 but 4 cannot return, so they are separate.
```

Example 2
```
Input: n = 3, edges = [[0,1],[1,2],[2,0]]
Output: [[0,1,2]]
Explanation: The whole cycle is one SCC.
```

Example 3
```
Input: n = 3, edges = [[0,1],[1,2]]
Output: [[0],[1],[2]]
Explanation: A one-way path has no cycle; every vertex is its own SCC.
```

### Simple idea
Use **Kosaraju's algorithm**. Do DFS once to record finish order. Reverse all edges. Then do DFS again in reverse finish order. Each DFS tree in the second pass gives one SCC.

### Real-life analogy
Think of one-way roads. First pass: note which areas you finish exploring last. Second pass: reverse all one-way signs. Now, starting from a late-finished place, you can only move inside its tightly connected neighborhood.

### Procedure (what to do)
1. **Build two graphs.** `graph` has original edges. `rev` has reversed edges.
2. **First DFS on original graph.** Visit nodes deeply. When a node finishes (all its outgoing paths explored), push it into an order list/stack.
3. **Why finish order matters.** A node finished later is likely a good starting point for an SCC in reversed graph.
4. **Second DFS on reversed graph.** Take nodes from order list from last to first. If not visited in second pass, run DFS on reversed graph and collect all reached nodes as one SCC.
5. **Repeat until all nodes assigned.** Each new DFS gives another SCC.

### Pseudo-code
```text
build graph and reversed graph
visited = false for all
order = empty list

function dfs1(u):
    visited[u] = true
    for v in graph[u]:
        if not visited[v]: dfs1(v)
    order.push(u)   // finish time

for each node u:
    if not visited[u]: dfs1(u)

compId = -1 for all
for u in reverse(order):
    if compId[u] == -1:
        dfs on reversed graph from u
        collect all reachable unassigned nodes as one SCC
```

### Step-by-step data changes (example)
Example 1: edges `1->0,0->2,2->1,0->3,3->4`

| Phase | Action | Order / Component | Result |
|-------|--------|-------------------|--------|
| Pass 1 DFS | Visit 0,2,1 cycle, finish 2,1,0 | order gets 2,1,0 | nodes in cycle finish together |
| Pass 1 DFS | Visit 3,4, finish 4,3 | order becomes 2,1,0,4,3 | 3 finished after 4 |
| Pass 2 pop 3 | DFS on reversed graph from 3 | can visit only 3 | SCC `{3}` |
| Pass 2 pop 4 | DFS on reversed graph from 4 | can visit only 4 | SCC `{4}` |
| Pass 2 pop 0 | DFS on reversed graph from 0 | visits 0,1,2 | SCC `{0,1,2}` |

Answer: `[[0,1,2],[3],[4]]`.

### Easy way to remember
- **Two passes.** First for finish order, second for SCC groups.
- **Reverse edges in pass 2.** This traps DFS inside one SCC.
- **Process reverse finish order.** Start from strongest finishing nodes.
- **Each second-pass DFS = one SCC.**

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

**Real-life example:**  
**File:** [55-course-schedule-ii.md](55-course-schedule-ii.md)

### Problem
You have `numCourses` courses labeled `0` to `numCourses-1`. Some courses have prerequisites. A pair `[a, b]` means: to take course `a`, you must finish course `b` first.

You need to return an order in which you can take all courses. If it is impossible because of a cycle, return an empty list.

**Real-life example:** You want to learn topics. "Math before Physics" is a prerequisite. You need a valid learning order.

**What we need to return:** A valid course order list, or `[]` if impossible.

**Input/constraints in plain words:**
- `numCourses` is total number of courses.
- `prerequisites` is a list of `[course, prerequisite]`.
- You may return any valid order.
- There can be a cycle, which makes it impossible.

### Sample (Input/Output)
Example 1
```
Input: numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]
Output: [0,1,2,3]   (or [0,2,1,3])
Explanation: 0 first; then 1 and 2; finally 3. Both satisfy all prerequisites.
```

Example 2
```
Input: numCourses = 2, prerequisites = [[1,0]]
Output: [0,1]
Explanation: Take course 0, then course 1.
```

Example 3
```
Input: numCourses = 2, prerequisites = [[1,0],[0,1]]
Output: []
Explanation: Each needs the other first; a cycle makes it impossible.
```

### Simple idea
Use **Kahn's algorithm** (a BFS, Breadth-First Search, meaning we process level by level using a queue). Always take courses that currently have no remaining prerequisites. When you take a course, remove its effect from dependent courses.

### Real-life analogy
Imagine tasks on a board. Some tasks are locked until others are done. You first do tasks with no locks. Each time you finish one, you unlock dependent tasks. If tasks remain locked forever, there is a loop.

### Procedure (what to do)
1. **Build graph and indegree.** Make `graph[b]` contain `a` for edge `b -> a`. `indegree[a]` means how many prerequisites `a` still needs.
2. **Add ready courses to queue.** All courses with `indegree == 0` can be taken now.
3. **Process queue.** Pop a course, add it to answer order.
4. **Unlock neighbors.** For each neighbor course, reduce its indegree by 1. If indegree becomes 0, push it into queue.
5. **Check if all taken.** If answer has all courses, return it. Otherwise there was a cycle, return empty list.

### Pseudo-code
```text
build graph and indegree for all courses
queue = all courses with indegree 0
order = empty

while queue not empty:
    course = queue.pop()
    order.add(course)
    for next in graph[course]:
        indegree[next]--
        if indegree[next] == 0:
            queue.push(next)

if order.size == numCourses: return order
else return empty list
```

### Step-by-step data changes (example)
Example 1: `n=4`, prereqs `[[1,0],[2,0],[3,1],[3,2]]`

| Step | Queue before | Take course | Order | Indegree changes | Queue after |
|------|--------------|-------------|-------|------------------|-------------|
| 1 | [0] | 0 | [0] | indeg[1]:1->0, indeg[2]:1->0 | [1,2] |
| 2 | [1,2] | 1 | [0,1] | indeg[3]:2->1 | [2] |
| 3 | [2] | 2 | [0,1,2] | indeg[3]:1->0 | [3] |
| 4 | [3] | 3 | [0,1,2,3] | none | [] |

All 4 courses taken, so order is valid.

### Easy way to remember
- **Indegree = number of locks.** Zero locks means ready.
- **Take ready, unlock others.** Queue does this naturally.
- **If stuck, cycle exists.** Not all courses can be taken.
- **Any valid order is fine.** Queue order may vary.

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

**Real-life example:**  
**File:** [56-min-cost-to-connect-all-points.md](56-min-cost-to-connect-all-points.md)

### Problem
You are given points on a 2D map. You can connect any two points. The cost to connect point `i` and point `j` is the Manhattan distance: `|xi-xj| + |yi-yj|`.

You want all points connected (directly or indirectly) with minimum total cost.

**Real-life example:** You want to connect houses with cables. You can choose which houses to connect, but every house must be reachable. You want the cheapest total cable length.

**What we need to return:** The minimum total cost to connect all points.

**Input/constraints in plain words:**
- `points[i] = [xi, yi]`.
- Cost between two points is Manhattan distance.
- All points must become connected.
- `n` can be up to around 1000, so `O(n^2)` is fine.

### Sample (Input/Output)
Example 1
```
Input: points = [[0,0],[2,2],[3,10],[5,2],[7,0]]
Output: 20
Explanation: Connect with costs 4+4+3+7+2 = 20 using the cheapest spanning edges.
```

Example 2
```
Input: points = [[3,12],[-2,5],[-4,1]]
Output: 18
Explanation: The two cheapest links total 18 and connect all three points.
```

Example 3
```
Input: points = [[0,0]]
Output: 0
Explanation: One point is already connected; no edges needed.
```

### Simple idea
This is a Minimum Spanning Tree (MST) problem. MST means "connect all nodes with minimum total edge cost and no cycles." We use **Prim's algorithm**: grow one connected group by always adding the cheapest connection to a new point.

### Real-life analogy
Imagine lighting up houses in a dark area. Start from one house. Each time, run the cheapest cable from any already-lit house to a not-yet-lit house. Repeat until all houses are lit.

### Procedure (what to do)
1. **Start at point 0.** Mark it as in the MST. Total cost is 0.
2. **Track best cost to each outside point.** `best[v]` is the cheapest distance from any point already in MST to point `v`.
3. **Repeat `n-1` times.** Pick the outside point `u` with smallest `best[u]`.
4. **Add it to MST.** Add `best[u]` to total cost and mark `u` as included.
5. **Update neighbors.** For every point not in MST, check distance from `u`. If smaller, update `best[v]`.
6. **Return total cost.**

### Pseudo-code
```text
n = number of points
inMST = false for all
best = INF for all
best[0] = 0
total = 0

repeat n times:
    u = not-in-MST point with smallest best[u]
    inMST[u] = true
    total += best[u]
    for v not in MST:
        cost = manhattan(points[u], points[v])
        if cost < best[v]: best[v] = cost

return total
```

### Step-by-step data changes (example)
Example 2: `[[3,12],[-2,5],[-4,1]]` (points P0,P1,P2)

| Step | In MST | best[P0,P1,P2] | Pick | Edge cost added | Total |
|------|--------|-----------------|------|-----------------|-------|
| Start | {P0} | [0,12,18] | - | 0 | 0 |
| 1 | {P0,P1} | [0,12,18] | P1 | 12 | 12 |
| Update from P1 | {P0,P1} | [0,12,6] | - | - | 12 |
| 2 | {P0,P1,P2} | [0,12,6] | P2 | 6 | 18 |

Answer is `18`.

### Easy way to remember
- **Grow one tree.** Always connect the closest outside point.
- **best[v] keeps cheapest connection.** No need to store all edges.
- **`n-1` connections.** Connecting `n` points needs `n-1` edges.
- **MST = no cycles, minimum total.**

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

**Real-life example:**  
**File:** [57-swim-in-rising-water.md](57-swim-in-rising-water.md)

### Problem
You have an `n x n` grid. Each cell has a height number. Water rises over time. At time `t`, you can stand on cells with height `<= t`.

You start at top-left `(0,0)` and want to reach bottom-right `(n-1,n-1)`. You can move up, down, left, or right.

You want the smallest time `t` when this is possible.

**Real-life example:** Imagine a flooded area with platforms of different heights. As water rises slowly, more platforms become safe. You want the earliest time you can walk from start to end.

**What we need to return:** The minimum time `t`.

**Input/constraints in plain words:**
- Grid is `n x n`.
- Heights are unique in many versions, but the method works generally.
- Move in 4 directions.
- You can wait for water to rise; waiting means time increases.

### Sample (Input/Output)
Example 1
```
Input:  grid = [[0,2],[1,3]]
Output: 3
```
Explanation: Wait until time 3, then go (0,0)->(0,1)->(1,1). The path's required time is max(0,2,3)=3.

Example 2
```
Input:  grid = [[0,1,2,3,4],
               [24,23,22,21,5],
               [12,13,14,15,16],
               [11,17,18,19,20],
               [10,9,8,7,6]]
Output: 16
```
Explanation: The best route snakes around and reaches the end when the maximum elevation on the path is 16.

### Simple idea
Use Dijkstra's algorithm, but with a special cost. Dijkstra is a method that always expands the cheapest option first using a min-heap (a structure that quickly gives the smallest value). Here, the cost to enter a cell is `max(current time, cell height)`.

### Real-life analogy
You are choosing a hiking route through hills. The route is as hard as its highest hill. You prefer routes where that highest hill is as low as possible.

### Procedure (what to do)
1. **Start at (0,0).** Starting time is `grid[0][0]`. Put it into a min-heap.
2. **Keep a visited grid.** So we do not process the same cell again.
3. **Pop the smallest time cell.** The heap gives the cell you can reach with least current time.
4. **If it is destination, return time.** First time we pop destination is the answer.
5. **Check 4 neighbors.** For each valid unvisited neighbor, compute `nextTime = max(time, grid[nr][nc])`.
6. **Push neighbor.** Mark visited and push `(nextTime, nr, nc)` into heap.
7. **Repeat until destination found.**

### Pseudo-code
```text
heap = min-heap
push (grid[0][0], 0, 0)
visited[0][0] = true

while heap not empty:
    (time, r, c) = pop smallest time
    if r,c is destination: return time
    for each neighbor (nr,nc):
        if inside grid and not visited:
            visited[nr][nc] = true
            nextTime = max(time, grid[nr][nc])
            push (nextTime, nr, nc)
```

### Step-by-step data changes (example)
Example 1: `[[0,2],[1,3]]`

| Step | Pop from heap (time,row,col) | Neighbors checked | New pushes (time,row,col) | Visited cells |
|------|-------------------------------|-------------------|---------------------------|---------------|
| 1 | (0,0,0) | (1,0)=1, (0,1)=2 | (1,1,0), (2,0,1) | (0,0),(1,0),(0,1) |
| 2 | (1,1,0) | (1,1)=3 | (3,1,1) because max(1,3)=3 | adds (1,1) |
| 3 | (2,0,1) | (1,1) already visited | none | same |
| 4 | (3,1,1) | destination | return 3 | - |

Answer is `3`.

### Easy way to remember
- **Path cost is the highest cell on it.** Not the sum.
- **Always expand lowest time first.** Min-heap does this.
- **First pop of destination is final.** Like Dijkstra.
- **Mark visited on push.** Avoids duplicate work.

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

**Real-life example:**  
**File:** [58-shortest-path-in-grid-with-obstacles-elimination.md](58-shortest-path-in-grid-with-obstacles-elimination.md)

### Problem
You have a grid with empty cells (`0`) and obstacles (`1`). You start at top-left and want to reach bottom-right. You can move up, down, left, or right.

You can remove at most `k` obstacles on your way. Removing an obstacle means you can step on it, but it uses 1 removal.

**Real-life example:** Imagine walking through a maze where you have `k` "break wall" powers. Each time you break a wall, you use one power. You want the shortest path in steps.

**What we need to return:** Minimum number of steps to reach destination, or `-1` if impossible.

**Input/constraints in plain words:**
- `m x n` grid.
- `grid[i][j]` is `0` or `1`.
- You can eliminate at most `k` obstacles.
- Each move to an adjacent cell costs 1 step.

### Sample (Input/Output)
Example 1
```
Input:  grid = [[0,0,0],
                [1,1,0],
                [0,0,0],
                [0,1,1],
                [0,0,0]], k = 1
Output: 6
```
Explanation: The shortest path takes 6 steps by removing one obstacle on the way.

Example 2
```
Input:  grid = [[0,1,1],
                [1,1,1],
                [1,0,0]], k = 1
Output: -1
```
Explanation: You can remove only 1 obstacle, but you need more to reach the bottom-right.

### Simple idea
Use BFS (Breadth-First Search), because every move costs 1 step. But normal BFS remembers only cells. Here, reaching the same cell with more removals left is better. So state is `(row, col, remainingK)`.

### Real-life analogy
Imagine reaching the same room in a game. If you arrive with more "break wall" power left, you are in a better situation. So you should remember both where you are and how much power remains.

### Procedure (what to do)
1. **Quick shortcut.** If `k >= m+n-3`, you can go through the shortest Manhattan path by removing obstacles if needed. Answer is `m+n-2` (if start is not same as end case handled).
2. **Create BFS queue.** Store `(r, c, rem, steps)`.
3. **Create visited state.** `visited[r][c]` stores the best remaining eliminations seen at this cell. Start with -1.
4. **Push start.** `(0,0,k,0)`, mark visited.
5. **BFS loop.** Pop front. If destination, return steps.
6. **Try neighbors.** For each neighbor, `newRem = rem - grid[nr][nc]` (obstacle costs 1). If `newRem >= 0` and better than visited, update and push.
7. **If queue empty, return -1.**

### Pseudo-code
```text
if k >= m+n-3: return m+n-2
queue with (0,0,k,0)
visited[r][c] = -1, visited[0][0]=k

while queue not empty:
    (r,c,rem,steps) = pop
    if destination: return steps
    for neighbor (nr,nc):
        newRem = rem - grid[nr][nc]
        if valid and newRem >= 0 and newRem > visited[nr][nc]:
            visited[nr][nc] = newRem
            push (nr,nc,newRem,steps+1)
return -1
```

### Step-by-step data changes (example)
Example 1, key states:

| Step count | State (r,c,rem) | Action | Why |
|------------|------------------|--------|-----|
| 0 | (0,0,1) | start | at top-left with 1 removal |
| 1 | (1,0,0) | moved down into obstacle | used 1 removal |
| 1 | (0,1,1) | moved right on empty | no removal used |
| ... | ... | BFS expands by steps | shortest steps first |
| 6 | (4,2,0 or 1) | reached destination | first reach in BFS = minimum steps |

Answer is `6`.

### Easy way to remember
- **BFS for minimum steps.** Each move costs 1.
- **State needs remaining k.** Same cell, different power left = different state.
- **Better means more rem left.** Keep the best.
- **Shortcut saves time.** Big `k` means direct path.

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

**Real-life example:**  
**File:** [59-find-the-city-with-smallest-number-of-neighbors.md](59-find-the-city-with-smallest-number-of-neighbors.md)

### Problem
There are `n` cities connected by weighted two-way roads. You are given a `distanceThreshold`.

For each city, count how many other cities it can reach with shortest path distance `<= distanceThreshold`.

Return the city with the smallest reachable count. If there is a tie, return the city with the greatest number.

**Real-life example:** You want to live in a city that is not too connected to many nearby cities within a travel limit. Among cities with few reachable neighbors, pick the one with larger city number as the rule says.

**What we need to return:** The city number.

**Input/constraints in plain words:**
- `n` cities, edges `[from, to, weight]`.
- Roads are bidirectional.
- `distanceThreshold` is the max allowed shortest distance.
- `n` is small (usually <= 100), so all-pairs shortest path is possible.

### Sample (Input/Output)
Example 1
```
Input:  n = 4,
        edges = [[0,1,3],[1,2,1],[1,3,4],[2,3,1]],
        distanceThreshold = 4
Output: 3
```
Explanation: Reachable within 4: city 0->{1,2}, city 1->{0,2,3}, city 2->{0,1,3}, city 3->{1,2}. Cities 0 and 3 have count 2, return larger number 3.

Example 2
```
Input:  n = 5,
        edges = [[0,1,2],[0,4,8],[1,2,3],[1,4,2],[2,3,1],[3,4,1]],
        distanceThreshold = 2
Output: 0
```
Explanation: City 0 can reach only city 1 within distance 2, which is the smallest count.

### Simple idea
Use **Floyd-Warshall** algorithm. It finds shortest distance between every pair of cities by trying every city as a middle point. After that, count neighbors within threshold for each city.

### Real-life analogy
Imagine checking travel time between all city pairs. You ask: "Is it faster to go from A to B directly, or go A -> K -> B through city K?" You try all possible middle cities K.

### Procedure (what to do)
1. **Create distance matrix.** `dist[i][j] = INF` (very big number) if no direct road, `0` if same city.
2. **Fill direct roads.** For each edge, set both directions.
3. **Run Floyd-Warshall.** For each middle city `k`, and each pair `(i,j)`, if `i->k` and `k->j` are possible, try `dist[i][k] + dist[k][j]`.
4. **Count reachable cities.** For each city `i`, count how many `j != i` have `dist[i][j] <= distanceThreshold`.
5. **Pick answer.** Choose city with smallest count. If tie, choose larger city number.

### Pseudo-code
```text
dist = INF matrix, dist[i][i]=0
fill dist with edge weights

for k from 0 to n-1:
    for i from 0 to n-1:
        for j from 0 to n-1:
            if dist[i][k] + dist[k][j] < dist[i][j]:
                dist[i][j] = dist[i][k] + dist[k][j]

ansCity = -1, minCount = very large
for i from 0 to n-1:
    count reachable cities within threshold
    if count < minCount or (count == minCount and i > ansCity):
        update answer

return ansCity
```

### Step-by-step data changes (example)
Example 1, after Floyd-Warshall:

| City | Reachable within 4 | Count |
|------|--------------------|-------|
| 0 | 1,2 | 2 |
| 1 | 0,2,3 | 3 |
| 2 | 0,1,3 | 3 |
| 3 | 1,2 | 2 |

Counts: city 0 has 2, city 3 has 2. Tie -> pick larger number = `3`.

### Easy way to remember
- **All-pairs means every city to every city.** Floyd-Warshall fits perfectly.
- **Try middle city k.** That's the core triple loop.
- **Then just count.** The second part is simple.
- **Tie rule matters.** Pick greater city index.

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

**Real-life example:**  
**File:** [60-accounts-merge.md](60-accounts-merge.md)

### Problem
You are given a list of accounts. Each account has a name and some email addresses.

If two accounts share at least one common email, they belong to the same person. Merge them into one account. In the merged account, keep the name and all unique emails in sorted order.

Same name does not always mean same person. Emails are the real connection.

**Real-life example:** A person may have signed up twice with different emails, but used one common email in both accounts. That common email proves both accounts are the same person.

**What we need to return:** The merged accounts.

**Input/constraints in plain words:**
- Each account: `[name, email1, email2, ...]`.
- Shared email means same person.
- Emails in merged account must be unique and sorted.
- Same name can appear for different people.

### Sample (Input/Output)
Example 1
```
Input:  accounts = [["John","johnsmith@mail.com","john_newyork@mail.com"],
                    ["John","johnsmith@mail.com","john00@mail.com"],
                    ["Mary","mary@mail.com"],
                    ["John","johnnybravo@mail.com"]]
Output: [["John","john00@mail.com","john_newyork@mail.com","johnsmith@mail.com"],
         ["Mary","mary@mail.com"],
         ["John","johnnybravo@mail.com"]]
```
Explanation: First two John accounts share `johnsmith@mail.com`, so merge them. The third John has no common email, so it stays separate.

Example 2
```
Input:  accounts = [["Gabe","Gabe0@m.co","Gabe3@m.co","Gabe1@m.co"],
                    ["Kevin","Kevin3@m.co","Kevin5@m.co","Kevin0@m.co"],
                    ["Ethan","Ethan5@m.co","Ethan4@m.co","Ethan0@m.co"],
                    ["Hanzo","Hanzo3@m.co","Hanzo1@m.co","Hanzo0@m.co"],
                    ["Fern","Fern5@m.co","Fern1@m.co","Fern0@m.co"]]
Output: [["Ethan","Ethan0@m.co","Ethan4@m.co","Ethan5@m.co"],
         ["Gabe","Gabe0@m.co","Gabe1@m.co","Gabe3@m.co"],
         ["Hanzo","Hanzo0@m.co","Hanzo1@m.co","Hanzo3@m.co"],
         ["Kevin","Kevin0@m.co","Kevin3@m.co","Kevin5@m.co"],
         ["Fern","Fern0@m.co","Fern1@m.co","Fern5@m.co"]]
```
Explanation: No emails are shared across accounts, so each account remains separate with emails sorted.

### Simple idea
Treat emails as connected items. If emails appear in the same account, connect them. Use **Union-Find (DSU)** to group connected emails. Then collect emails by group leader and attach the owner's name.

### Real-life analogy
Think of email addresses as people holding hands. If two emails appear in the same account, they hold hands. If one of them also holds hands with another email from another account, all three become one connected group.

### Procedure (what to do)
1. **Give each email an ID.** Create maps: `email -> id` and `email -> name`.
2. **Union emails in same account.** For each account, connect the first email with every other email in that account using DSU.
3. **Find group leader for every email.** The DSU `find` gives a root/leader ID.
4. **Group emails by leader.** Put all emails with same leader into one list.
5. **Build result.** For each group, sort emails, get name from any email in that group, create `[name, sorted emails...]`.
6. **Return merged accounts.** Order of accounts may vary.

### Pseudo-code
```text
map email -> id, email -> name
DSU over all emails

for each account:
    first = account[1]
    for each other email e in account:
        union(first, e)

groups = map root -> list of emails
for each email:
    root = find(email)
    groups[root].add(email)

result = []
for each group:
    sort emails
    name = emailToName[emails[0]]
    result.add([name] + emails)
return result
```

### Step-by-step data changes (example)
Example 1:

| Step | Account processed | Union action | Groups (by leader) idea |
|------|-------------------|--------------|-------------------------|
| 1 | John: johnsmith, john_newyork | union(johnsmith, john_newyork) | {johnsmith, john_newyork} |
| 2 | John: johnsmith, john00 | union(johnsmith, john00) | {johnsmith, john_newyork, john00} |
| 3 | Mary: mary | no union needed | {mary} separate |
| 4 | John: johnnybravo | no union needed | {johnnybravo} separate |

Final groups become 3 merged accounts. The first group is sorted as `john00, john_newyork, johnsmith`.

### Easy way to remember
- **Shared email = connection.** Connect them with DSU.
- **First email is enough.** Union first with others in same account.
- **Group by root.** Root is the group leader.
- **Sort emails at the end.** Problem requires sorted emails.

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
You have flight tickets. Each ticket tells you: fly from airport A to airport B. You always start at `"JFK"`. You must use every ticket exactly once.

If there is more than one correct route, choose the one that is smallest in alphabet order.

**Real-life example:** Imagine you have fixed train tickets in your pocket. You must use every ticket once. Whenever you have choices, you pick the destination whose name comes first in dictionary order.

**What we need to return:** The full route as a list of airport names, in travel order.

**Input/constraints in plain words:**
- `tickets` is a list of `[from, to]` pairs.
- There are 1 to 300 tickets.
- Every ticket must be used exactly once.
- Airport names are 3-letter codes.
- The input always has at least one valid route.

### Sample (Input/Output)
### Example 1
```
Input:  tickets = [["MUC","LHR"],["JFK","MUC"],["SFO","SJC"],["LHR","SFO"]]
Output: ["JFK","MUC","LHR","SFO","SJC"]
```
**Explanation:** Start at JFK. Use tickets in this order: JFK->MUC, MUC->LHR, LHR->SFO, SFO->SJC.

### Example 2
```
Input:  tickets = [["JFK","SFO"],["JFK","ATL"],["SFO","ATL"],["ATL","JFK"],["ATL","SFO"]]
Output: ["JFK","ATL","JFK","SFO","ATL","SFO"]
```
**Explanation:** More than one route is possible. This one is the smallest in alphabet order.

### Simple idea
Think of airports as places and tickets as one-way roads you must walk exactly once. This is called an Eulerian path (a path that uses every edge/road exactly once). At every airport, we choose the smallest-name next airport first. We go forward until stuck, then add airports to the answer while coming back.

### Real-life analogy
Imagine walking through rooms using one-time passes. If you reach a room where no pass is left, you write that room on your return list. When you finish, you reverse the return list to get the real travel order.

### Procedure (what to do)
1. **Build a travel map.** For each airport, keep a list of airports you can fly to using tickets from it.
2. **Sort choices by name.** For each airport, sort destinations so the smallest name can be picked first. In code we sort in reverse and pop from the end, which is easy and fast.
3. **Start at JFK.** Call DFS (a function that explores by going deeper before coming back) from `"JFK"`.
4. **Use tickets while available.** While current airport has unused tickets, pick the smallest destination, remove that ticket, and DFS into that destination.
5. **Add airport after finishing.** When an airport has no unused ticket left, add it to the route list. This means "I am done with this airport."
6. **Reverse at the end.** The list was built in reverse finishing order. Reverse it to get the actual route.

### Pseudo-code
```text
build graph: airport -> list of destinations
sort each destination list so smallest can be picked first

route = empty list

function dfs(airport):
    while airport has destinations:
        next = remove smallest destination
        dfs(next)
    add airport to route

dfs("JFK")
reverse route
return route
```

### Step-by-step data changes (example)
Example 2: tickets = `[["JFK","SFO"],["JFK","ATL"],["SFO","ATL"],["ATL","JFK"],["ATL","SFO"]]`

| Step | Current airport | Ticket used / action | Route list (backwards) |
|------|------------------|----------------------|------------------------|
| 1 | JFK | Choices ATL,SFO -> pick ATL | [] |
| 2 | ATL | Choices JFK,SFO -> pick JFK | [] |
| 3 | JFK | Choice SFO -> pick SFO | [] |
| 4 | SFO | Choice ATL -> pick ATL | [] |
| 5 | ATL | Choice SFO -> pick SFO | [] |
| 6 | SFO | No tickets left, add SFO | [SFO] |
| 7 | ATL | No tickets left, add ATL | [SFO,ATL] |
| 8 | SFO | No tickets left, add SFO | [SFO,ATL,SFO] |
| 9 | JFK | No tickets left, add JFK | [SFO,ATL,SFO,JFK] |
| 10 | ATL | No tickets left, add ATL | [SFO,ATL,SFO,JFK,ATL] |
| 11 | JFK | No tickets left, add JFK | [SFO,ATL,SFO,JFK,ATL,JFK] |

Reverse it: `["JFK","ATL","JFK","SFO","ATL","SFO"]`.

### Easy way to remember
- **Use every ticket once** = Eulerian path (use every road once).
- **Smallest name first** = sort choices.
- **Stuck? write it down** = add airport after exploring.
- **Reverse at end** = turns finishing order into travel order.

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
You have `n` places, numbered from `0` to `n-1`. Roads connect places, and each road has a travel time. You start at place `0` and want to reach place `n-1`.

You should count how many different ways you can reach the destination in the **shortest possible time**. Because the count can be big, return it modulo `10^9 + 7` (the remainder after dividing by 1,000,000,007).

**Real-life example:** You want to reach office as fast as possible. There may be 4 different routes that all take 30 minutes. The answer is 4.

**What we need to return:** The number of shortest-time ways to reach `n-1`, modulo `10^9 + 7`.

**Input/constraints in plain words:**
- `n` is the number of places.
- `roads` contains `[u, v, time]`, meaning a two-way road between `u` and `v`.
- Road times are positive numbers.
- The graph can be small or medium (`n <= 200`).

### Sample (Input/Output)
### Example 1
```
Input:  n = 7
        roads = [[0,6,7],[0,1,2],[1,2,3],[1,3,3],[6,3,3],[3,5,1],[6,5,1],[2,5,1],[0,4,5],[4,6,2]]
Output: 4
```
**Explanation:** The fastest time from 0 to 6 is 7. There are 4 different routes with total time 7.

### Example 2
```
Input:  n = 2
        roads = [[1,0,10]]
Output: 1
```
**Explanation:** There is only one road, so only 1 way.

### Simple idea
We use Dijkstra's algorithm (a method that always expands the place with the smallest known travel time first). While finding shortest times, we also keep a `ways` count. If we find a faster route to a place, we replace its ways. If we find another route with the same fastest time, we add ways.

### Real-life analogy
Think of Google Maps showing fastest routes. First you find the minimum travel time to every crossing. Then you count how many different fastest routes can reach each crossing.

### Procedure (what to do)
1. **Make a road map.** For each place, store its neighbors and road time.
2. **Set starting values.** `dist[i]` = shortest time known to reach place `i`. Set all to very large. Set `dist[0]=0`. `ways[i]` = number of shortest ways. Set `ways[0]=1`.
3. **Use a min-heap.** A min-heap (a structure that quickly gives the smallest item) always gives the place with smallest current time.
4. **Pick the closest place.** Take `(d, u)` from heap. If `d` is bigger than `dist[u]`, skip it because it is old.
5. **Check neighbors.** For each road `u -> v` with time `w`, compute `nd = d + w`.
6. **Update counts.** If `nd < dist[v]`, we found a faster route: set `dist[v]=nd`, `ways[v]=ways[u]`, push into heap. If `nd == dist[v]`, we found another fastest route: `ways[v] = (ways[v] + ways[u]) % MOD`.
7. **Return answer.** After heap is empty, `ways[n-1]` is the answer.

### Pseudo-code
```text
build graph from roads
dist = [infinity] * n
ways = [0] * n
dist[0] = 0
ways[0] = 1
heap = [(0, 0)]

while heap not empty:
    (d, u) = pop smallest time
    if d > dist[u]: continue

    for (v, w) in neighbors of u:
        nd = d + w
        if nd < dist[v]:
            dist[v] = nd
            ways[v] = ways[u]
            push (nd, v)
        else if nd == dist[v]:
            ways[v] = (ways[v] + ways[u]) mod MOD

return ways[n-1]
```

### Step-by-step data changes (example)
Example 2: `n=2, roads=[[1,0,10]]`

| Step | Picked from heap | Neighbor check | dist[0], dist[1] | ways[0], ways[1] | What happened |
|------|-------------------|----------------|------------------|------------------|---------------|
| 0 | - | - | 0, INF | 1, 0 | Start at node 0 |
| 1 | (0,0) | 0->1 costs 10 | 0, 10 | 1, 1 | Found shortest path to 1 |
| 2 | (10,1) | no better road | 0, 10 | 1, 1 | Done |

Answer is `ways[1] = 1`.

### Easy way to remember
- **Shortest time first** -> Dijkstra with min-heap.
- **Better path found** -> replace ways.
- **Same shortest path found** -> add ways.
- **Mod only count** -> do not mod distances.
- **Skip old heap entries** -> avoids extra work.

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
You are given a tree with `n` nodes labeled `0` to `n-1`. A tree is connected and has no cycle (no loop).

If you pick one node as the root, the tree gets a height. Height means the longest path from that root down to a leaf (a node with only one connection in that rooted view). You need to find which root choices give the smallest height.

**Real-life example:** Imagine a group of cities connected like a tree. You want to place an emergency center so the farthest city is as close as possible. The best place is near the middle, not at an edge.

**What we need to return:** A list of all node labels that can be roots of minimum height trees.

**Input/constraints in plain words:**
- `n` is the number of nodes.
- `edges` has `n-1` connections.
- The graph is always a valid tree.
- `n` can be up to 20,000.

### Sample (Input/Output)
### Example 1
```
Input:  n = 4, edges = [[1,0],[1,2],[1,3]]
Output: [1]
```
**Explanation:** If root is 1, height is 1. If root is 0,2, or 3, height becomes 2.

### Example 2
```
Input:  n = 6, edges = [[3,0],[3,1],[3,2],[3,4],[5,4]]
Output: [3,4]
```
**Explanation:** Roots 3 and 4 give minimum height. Other roots make the tree taller.

### Simple idea
Leaves are on the outside. The best root is in the center of the tree. So we remove leaves layer by layer, like peeling an onion. The last 1 or 2 nodes left are the centers.

### Real-life analogy
Think of trimming the outer dry leaves of a cabbage. You remove one outer layer at a time. What remains at the end is the core. That core is the best place to keep the tree balanced.

### Procedure (what to do)
1. **Handle tiny tree.** If `n <= 1`, answer is `[0]`.
2. **Build neighbor map and degree.** Degree means how many connections a node has. Make a list of neighbors for every node.
3. **Collect first leaves.** Any node with degree 1 is a leaf. Put all leaves in a queue (a line where first in comes out first).
4. **Trim layer by layer.** While remaining nodes are more than 2, remove the current leaf layer. For each removed leaf, reduce its neighbor's degree. If a neighbor becomes degree 1, it becomes a new leaf.
5. **Stop at center.** When 2 or fewer nodes remain, they cannot be trimmed further as outer layers.
6. **Return remaining nodes.** These 1 or 2 nodes are the minimum height tree roots.

### Pseudo-code
```text
if n <= 1: return [0]

build graph and degree for each node
put all nodes with degree == 1 into queue
remaining = n

while remaining > 2:
    leafCount = size of queue
    remaining = remaining - leafCount
    repeat leafCount times:
        leaf = queue.pop()
        for neighbor in graph[leaf]:
            degree[neighbor] -= 1
            if degree[neighbor] == 1:
                queue.push(neighbor)

return all nodes still in queue
```

### Step-by-step data changes (example)
Example 2: `n=6, edges=[[3,0],[3,1],[3,2],[3,4],[5,4]]`

| Step | Current leaf layer | Action | Remaining nodes count | New leaves |
|------|---------------------|--------|-----------------------|------------|
| 0 | [0,1,2,5] | Initial leaves (degree 1) | 6 | - |
| 1 | [0,1,2,5] | Remove all 4 leaves | 2 | [3,4] become centers |
| 2 | - | Remaining <= 2, stop | 2 | Answer: [3,4] |

We removed outer nodes first. The middle nodes `[3,4]` stayed.

### Easy way to remember
- **Leaves are farthest out** -> remove them first.
- **Peel layer by layer** -> like onion peeling.
- **Tree center is answer** -> 1 or 2 nodes only.
- **Degree 1 means leaf** -> easy to detect.
- **Stop when remaining <= 2** -> center found.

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
You are given a binary tree (each node has at most 2 children). A path can start at any node and end at any node, as long as you move along connected edges and do not repeat a node. The path does not need to pass through the root.

Find the largest possible sum of node values on any such path.

**Real-life example:** Imagine roads connecting villages in a tree shape. Each village gives profit or loss. You want the best road trip path with maximum total profit. You can start and stop anywhere, but you cannot visit a village twice.

**What we need to return:** One number - the maximum path sum.

**Input/constraints in plain words:**
- `root` is the top node of the tree.
- Tree can have 1 to 30,000 nodes.
- Node values can be negative, like -1000.

### Sample (Input/Output)
### Example 1
```
Input:  root = [1,2,3]
Output: 6
```
**Explanation:** Best path is 2 -> 1 -> 3, sum = 2+1+3 = 6.

### Example 2
```
Input:  root = [-10,9,20,null,null,15,7]
Output: 42
```
**Explanation:** Best path is 15 -> 20 -> 7, sum = 42. It skips root -10 because -10 makes sum worse.

### Simple idea
Use DFS (a way to visit nodes by going deep first). We process children before parent. For each node, the best path that passes through it is `left gain + node value + right gain`. But when we report to the parent, we can give only one side, because a path cannot split into two branches above.

### Real-life analogy
Think of a tree-shaped river system. At a junction, water can come from left and right and flow through the junction - that gives a full path through junction. But if you send water up to the parent junction, you can choose only one incoming branch, not both.

### Procedure (what to do)
1. **Start DFS from root.** Visit left child, right child, then current node (postorder/bottom-up).
2. **Get child gains.** `leftGain = max(0, dfs(left))`. We take 0 if child gives negative sum, because adding negative makes path worse.
3. **Get right gain.** Same as left: `rightGain = max(0, dfs(right))`.
4. **Update global answer.** Best path passing through this node is `node.val + leftGain + rightGain`. Update `best` if this is larger.
5. **Return one side to parent.** Parent can connect through this node on only one branch, so return `node.val + max(leftGain, rightGain)`.

### Pseudo-code
```text
best = very small number

function dfs(node):
    if node is empty: return 0

    leftGain = max(0, dfs(node.left))
    rightGain = max(0, dfs(node.right))

    best = max(best, node.val + leftGain + rightGain)

    return node.val + max(leftGain, rightGain)

dfs(root)
return best
```

### Step-by-step data changes (example)
Example 2: `[-10,9,20,null,null,15,7]`

| Step | Node | Left gain | Right gain | Path through node | Return to parent | Best so far |
|------|------|-----------|------------|-------------------|------------------|-------------|
| 1 | 15 | 0 | 0 | 15 | 15 | 15 |
| 2 | 7 | 0 | 0 | 7 | 7 | 15 |
| 3 | 20 | 15 | 7 | 15+20+7=42 | 20+15=35 | 42 |
| 4 | 9 | 0 | 0 | 9 | 9 | 42 |
| 5 | -10 | 9 | 35 | 9+(-10)+35=34 | -10+35=25 | 42 |

Answer is `42`.

### Easy way to remember
- **Bottom-up:** children first, because parent needs their gains.
- **Through node uses both sides:** left + node + right.
- **Return to parent uses one side:** path cannot fork upward.
- **Negative gain becomes 0:** ignore bad branches.
- **Path can start anywhere:** do not force root.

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
You need two jobs:

- **Serialize:** convert a binary tree into a string.
- **Deserialize:** convert that string back into the same tree.

The format of the string is up to you. The important thing is that deserialize rebuilds the exact same tree structure.

**Real-life example:** Imagine packing a Lego model into a box with an instruction sheet. Serialize is writing the instruction sheet. Deserialize is rebuilding the same model from that sheet.

**What we need to return:** Serialize returns a string. Deserialize returns the tree root.

**Input/constraints in plain words:**
- Tree can be empty.
- Tree can have up to 10,000 nodes.
- Node values can be from -1000 to 1000.
- Missing children must be remembered, otherwise structure is lost.

### Sample (Input/Output)
### Example 1
```
Input:  root = [1,2,3,null,null,4,5]
Output: [1,2,3,null,null,4,5]
```
**Explanation:** The tree becomes a string. Reading that string builds the same tree back.

### Example 2
```
Input:  root = []
Output: []
```
**Explanation:** An empty tree gives empty output, and deserializing gives null.

### Simple idea
Walk through the tree level by level (BFS - Breadth First Search, visiting level by level). Write each value into a string. If a child is missing, write a marker like `#`. To rebuild, read tokens in order and attach children to nodes in the same queue order.

### Real-life analogy
Think of saving a family tree chart row by row. If a spot is empty, you still write "empty" so nobody guesses wrong later. When rebuilding, you read row by row and connect children in the same order.

### Procedure (what to do)
1. **Serialize - handle empty.** If root is null, return `"#"`.
2. **Serialize - BFS.** Put root in a queue. Pop nodes one by one. If node exists, record its value and push left and right children (even if null). If node is null, record `#`.
3. **Serialize - clean and join.** Remove extra trailing `#` markers for compactness. Join tokens with commas.
4. **Deserialize - handle empty.** If data is `#` or empty, return null.
5. **Deserialize - rebuild.** Split string by commas. First token is root. Put root in queue. For each node in queue, read next token as left child and next as right child. If token is not `#`, create node, attach it, and push into queue.

### Pseudo-code
```text
serialize(root):
    if root is null: return "#"
    queue = [root]
    tokens = []
    while queue not empty:
        node = queue.pop_front()
        if node is null:
            tokens.add("#")
        else:
            tokens.add(node.val)
            queue.push(node.left)
            queue.push(node.right)
    remove trailing "#"
    return join tokens by comma

deserialize(data):
    if data is "#": return null
    tokens = split data by comma
    root = new Node(tokens[0])
    queue = [root]
    i = 1
    while queue not empty:
        node = queue.pop_front()
        if tokens[i] != "#": node.left = new Node(tokens[i]); queue.push(node.left)
        i++
        if tokens[i] != "#": node.right = new Node(tokens[i]); queue.push(node.right)
        i++
    return root
```

### Step-by-step data changes (example)
Example 1: tree `[1,2,3,null,null,4,5]`

| Step | Queue front | Token(s) read | Action | Tree built so far |
|------|-------------|---------------|--------|-------------------|
| 1 | - | "1" | Create root 1 | 1 |
| 2 | 1 | "2","3" | 1.left=2, 1.right=3 | 1 -> 2,3 |
| 3 | 2 | "#","#" | 2 has no children | 1 -> 2,3 |
| 4 | 3 | "4","5" | 3.left=4, 3.right=5 | 1 -> 2,3; 3 -> 4,5 |
| 5 | 4,5 | - | no more tokens needed | complete |

### Easy way to remember
- **Write nulls too** -> structure is saved.
- **BFS = level by level** -> easy order.
- **Queue rebuilds in same order** -> left then right.
- **Comma split is safe** -> works for negative numbers.
- **Same format in, same format out** -> serialize and deserialize match.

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
You are given a binary tree. This tree may or may not be a BST.

A BST (Binary Search Tree) means: for every node, all values in the left side are smaller, and all values in the right side are bigger. Both left and right sides must also be BSTs.

Your job is to find the size of the largest subtree that is a valid BST. Size means number of nodes in that subtree.

**Real-life example:** Imagine a company org chart where some teams are perfectly organized by ID rule (left smaller, right bigger), but the whole company is not. You want the biggest perfectly organized team.

**What we need to return:** One number - the node count of the largest BST subtree.

**Input/constraints in plain words:**
- `root` is the binary tree root.
- Tree can be empty or have up to 10,000 nodes.
- Values are integers.
- The whole tree may not be a BST.

### Sample (Input/Output)
### Example 1
```
Input:  root = [10,5,15,1,8,null,7]
Output: 3
```
**Explanation:** Subtree rooted at 5 is `[5,1,8]`, which is a valid BST with 3 nodes. Whole tree is not a BST because 7 is on right side of 10 but 7 < 10.

### Example 2
```
Input:  root = [4,2,7,2,3,5,null,2,null,null,null,null,null,1]
Output: 2
```
**Explanation:** The largest BST subtree in this tree has size 2.

### Simple idea
Check from bottom to top. Each node asks its left and right child: "Are you a BST? What is your smallest value, biggest value, and size?" If both children are BSTs and current node fits in the middle, current subtree is a BST.

### Real-life analogy
Think of checking boxes packed inside bigger boxes. You first check the smallest boxes. If small boxes are okay and labels fit the rule, the bigger box is okay too.

### Procedure (what to do)
1. **Use postorder DFS.** Visit left, right, then node. Children info is needed first.
2. **Return info for each node.** Return 4 things: `isBST`, `size`, `minVal`, `maxVal`.
3. **Empty node base case.** An empty node is a BST of size 0. Use `minVal = +infinity`, `maxVal = -infinity` so any parent value can fit.
4. **Check BST rule.** Current node forms BST if `left.isBST` and `right.isBST` and `left.maxVal < node.val < right.minVal`.
5. **If valid, combine.** Size = left.size + right.size + 1. Update global answer. New min is min(left.min, node.val), new max is max(right.max, node.val).
6. **If invalid, mark bad.** Return `isBST = false`. Its size/min/max won't form a BST above it.

### Pseudo-code
```text
ans = 0

function dfs(node):
    if node is null:
        return (true, 0, +INF, -INF)

    left = dfs(node.left)
    right = dfs(node.right)

    if left.isBST and right.isBST and left.max < node.val < right.min:
        size = left.size + right.size + 1
        ans = max(ans, size)
        return (true, size, min(left.min, node.val), max(right.max, node.val))

    return (false, 0, 0, 0)
```

### Step-by-step data changes (example)
Example 1: `[10,5,15,1,8,null,7]`

| Step | Node | Left info | Right info | Is BST? | Size / Reason |
|------|------|-----------|------------|---------|---------------|
| 1 | 1 | empty | empty | Yes | size 1 |
| 2 | 8 | empty | empty | Yes | size 1 |
| 3 | 5 | BST, max 1 | BST, min 8 | Yes | 1+1+1=3 |
| 4 | 7 | empty | empty | Yes | size 1 |
| 5 | 15 | empty | BST, min 7 | No | 7 < 15 breaks rule |
| 6 | 10 | BST size 3, max 8 | not BST | No | right side invalid |

Largest BST size is `3`.

### Easy way to remember
- **Bottom-up checking:** small subtrees first.
- **Need 4 facts:** isBST, size, min, max.
- **Middle value rule:** left max < node < right min.
- **Empty node is safe BST:** helps parent checks.
- **Track global max size:** answer can be anywhere.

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
You have a binary tree. You can put a camera on any node. One camera can watch:

- the node itself,
- its parent,
- its left child,
- its right child.

You want every node to be watched. Find the smallest number of cameras needed.

**Real-life example:** Think of placing CCTV cameras in a building shaped like a tree. A camera in one room can see that room, the room above, and rooms directly below. You want full coverage with fewest cameras.

**What we need to return:** The minimum number of cameras.

**Input/constraints in plain words:**
- `root` is the tree root.
- Tree can have up to 100,000 nodes.
- Each camera covers distance 1 only.

### Sample (Input/Output)
### Example 1
```
Input: root = [0,0,null,0,0]
Output: 1
```
**Explanation:** Put one camera on the middle node. It covers itself, root above, and two children below.

### Example 2
```
Input: root = [0]
Output: 1
```
**Explanation:** A single node needs one camera.

### Example 3
```
Input: root = [0,0,null,0,null,0,null,null,0]
Output: 2
```
**Explanation:** Two cameras are enough to cover the whole chain.

### Simple idea
Go from bottom to top. A leaf (end node) should not get a camera if its parent can cover it. So when any child is not covered, put a camera on the current node. We use 3 states for each node: not covered, covered, or has camera.

### Real-life analogy
If a child room has no camera view, you place a camera in the parent's room. That camera covers the child room, the parent room, and may also help the grandparent room. This saves cameras.

### Procedure (what to do)
1. **Use postorder DFS.** Check children first, then decide for current node.
2. **Define 3 states.** Return `0` = not covered, `1` = covered but no camera, `2` = has camera.
3. **Null child is covered.** If node is null, return `1`. This prevents placing cameras on missing children.
4. **If any child is not covered, place camera.** If `left == 0` or `right == 0`, add 1 camera here and return `2`.
5. **If any child has camera, current is covered.** Return `1`.
6. **Otherwise current is not covered.** Return `0`, meaning parent should handle it.
7. **Check root at end.** If DFS returns `0` for root, root still needs cover, so add one camera.

### Pseudo-code
```text
cameras = 0

function dfs(node):
    if node is null: return 1  # covered

    left = dfs(node.left)
    right = dfs(node.right)

    if left == 0 or right == 0:
        cameras += 1
        return 2  # place camera here

    if left == 2 or right == 2:
        return 1  # covered by child camera

    return 0  # not covered, parent should place camera

if dfs(root) == 0:
    cameras += 1
return cameras
```

### Step-by-step data changes (example)
Example 1: `[0,0,null,0,0]`

| Step | Node | Left state | Right state | Decision | Cameras |
|------|------|------------|-------------|----------|---------|
| 1 | left leaf | 1 (null) | 1 (null) | not covered -> return 0 | 0 |
| 2 | right leaf | 1 (null) | 1 (null) | not covered -> return 0 | 0 |
| 3 | middle node | 0 | 0 | child not covered -> place camera, return 2 | 1 |
| 4 | root | 2 | 1 (null) | child has camera -> covered, return 1 | 1 |

Root is covered, so answer is `1`.

### Easy way to remember
- **Bottom-up:** children decide parent needs.
- **Three states only:** 0 not covered, 1 covered, 2 camera.
- **Child needs help -> parent gets camera.**
- **Null is covered:** avoids useless cameras.
- **Root special case:** if root is still 0, add camera.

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
You are given a Binary Search Tree (BST). In a BST, inorder traversal (left, node, right) gives values in increasing order.

By mistake, exactly two nodes were swapped. You need to fix the tree by swapping their values back. Do not change the tree shape.

**Real-life example:** Imagine books sorted by number on a shelf. Two books were swapped by mistake. You scan from left to right, spot the two out-of-place books, and swap them back.

**What we need to return:** The same tree, corrected.

**Input/constraints in plain words:**
- `root` is a BST root.
- Exactly two nodes have swapped values.
- Tree has up to 10,000 nodes.
- Fix by swapping values back.

### Sample (Input/Output)
### Example 1
```
Input: root = [1,3,null,null,2]
Output: [3,1,null,null,2]
```
**Explanation:** Values 1 and 3 were swapped. Swapping them back fixes the BST.

### Example 2
```
Input: root = [3,1,4,null,null,2]
Output: [2,1,4,null,null,3]
```
**Explanation:** Inorder should be [1,2,3,4] but became [3,1,2,4]. Swapped values are 3 and 2.

### Example 3
```
Input: root = [2,3,1]
Output: [2,1,3]
```
**Explanation:** Values 1 and 3 are swapped.

### Simple idea
A correct BST inorder is sorted. Two swapped nodes create one or two "drops" where previous value is bigger than current value. We catch the first and second wrong nodes during inorder and swap them.

### Real-life analogy
While checking roll numbers in a sorted line, you notice a place where a bigger number comes before a smaller one. That drop tells you something is wrong. Two swapped people create one or two such drops.

### Procedure (what to do)
1. **Keep pointers.** `prev` = previous node in inorder, `first` = first wrong node, `second` = second wrong node.
2. **Do inorder traversal.** Go left, visit node, go right.
3. **Check for drop.** If `prev.val > node.val`, this is a violation.
4. **First violation.** If `first` is not set, set `first = prev`. Always set `second = node`.
5. **Why always set second?** If swapped nodes are next to each other, there is only one violation, and both wrong nodes appear in that same violation.
6. **Swap values.** After traversal, swap `first.val` and `second.val`.

### Pseudo-code
```text
prev = first = second = null

function inorder(node):
    if node is null: return
    inorder(node.left)

    if prev exists and prev.val > node.val:
        if first is null:
            first = prev
        second = node
    prev = node

    inorder(node.right)

inorder(root)
swap(first.val, second.val)
```

### Step-by-step data changes (example)
Example 2: inorder values seen are `3,1,2,4`

| Step | prev | current | Violation? | first | second | What happened |
|------|------|---------|------------|-------|--------|---------------|
| 1 | - | 3 | No | - | - | Start |
| 2 | 3 | 1 | Yes, 3>1 | 3 | 1 | First violation |
| 3 | 1 | 2 | No | 3 | 1 | Normal increase |
| 4 | 2 | 4 | Yes, wait: 2>4 no | 3 | 1 | No violation |
| 4b | 3? check carefully: sequence is 3,1,2,4 so drops at 3>1 and 1>2? No, correct drops: 3>1 yes, 1>2 no, 2>4 no. Second violation is 3>2? Let's use actual inorder nodes: 3,1,2,4 gives violations at (3,1) and later? Actual correct: [3,1,2,4], violations: prev=3,node=1 -> first=3,second=1; prev=1,node=2 ok; prev=2,node=4 ok. Wait - Example 2: tree [3,1,4,null,null,2], inorder is 1,3,2,4. So violations: 3>2. | | | |

Correct dry run for Example 2 (inorder 1,3,2,4):

| Step | prev.val | curr.val | Violation? | first | second | What happened |
|------|----------|----------|------------|-------|--------|---------------|
| 1 | - | 1 | No | - | - | Start |
| 2 | 1 | 3 | No | - | - | Increasing |
| 3 | 3 | 2 | Yes, 3>2 | 3 | 2 | First violation: first=3, second=2 |
| 4 | 2 | 4 | No | 3 | 2 | Increasing |

Only one violation because swapped nodes are adjacent in inorder? Swap 3 and 2 -> [1,2,3,4]. Correct.

### Easy way to remember
- **BST inorder is sorted.**
- **Swapped nodes cause drops.**
- **First violation sets first.**
- **Always update second.**
- **Swap values, not nodes.**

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
Imagine placing the binary tree on a grid. The root is at column 0, row 0. If you go left child, column becomes `col - 1` and row becomes `row + 1`. If you go right child, column becomes `col + 1` and row becomes `row + 1`.

You need to report nodes column by column, from leftmost column to rightmost. If two nodes are in the same column and same row, the smaller value comes first.

**Real-life example:** Imagine dropping balls from a tree into vertical pipes below. Each pipe is a column. Balls in the same pipe are listed from top to bottom. If two balls fall into same pipe at same level, the smaller-number ball is reported first.

**What we need to return:** A list of columns. Each column is a list of node values.

**Input/constraints in plain words:**
- `root` is the tree root.
- Tree can have up to around 1000 nodes.
- Same row and same column needs value ordering.

### Sample (Input/Output)
### Example 1
```
Input: root = [3,9,20,null,null,15,7]
Output: [[9],[3,15],[20],[7]]
```
**Explanation:** Column -1 has 9. Column 0 has 3 and 15. Column 1 has 20. Column 2 has 7.

### Example 2
```
Input: root = [1,2,3,4,5,6,7]
Output: [[4],[2],[1,5,6],[3],[7]]
```
**Explanation:** Nodes 5 and 6 land in same column and same row, so 5 comes before 6.

### Example 3
```
Input: root = [1,2,3,4,6,5,7]
Output: [[4],[2],[1,5,6],[3],[7]]
```
**Explanation:** Even though 6 and 5 appear in different positions, they share same row and column, so smaller value 5 comes first.

### Simple idea
Give every node an address: column and row. Collect all addresses. Sort them by column, then row, then value. Finally group values by column. Sorting makes the required order automatic.

### Real-life analogy
Think of taking a photo of people standing on stairs at different left-right positions. For each person, write: (left-right position, stair level, name number). Then sort the list by position, then level, then number. Group by position to get vertical lines.

### Procedure (what to do)
1. **Traverse the tree.** Use BFS (level by level) or DFS. Keep `(node, col, row)`.
2. **Record each node.** Save `(col, row, val)` in a list.
3. **Sort the list.** Sort by `col` first, then `row`, then `val`. This matches the problem exactly.
4. **Group by column.** Walk through sorted list. When column changes, start a new group.
5. **Return groups.** Each group is one vertical column in the answer.

### Pseudo-code
```text
nodes = empty list
queue = [(root, col=0, row=0)]

while queue not empty:
    (node, col, row) = queue.pop_front()
    nodes.add((col, row, node.val))
    if node.left: queue.push(node.left, col-1, row+1)
    if node.right: queue.push(node.right, col+1, row+1)

sort nodes by (col, row, val)
group by col and return
```

### Step-by-step data changes (example)
Example 2: `[1,2,3,4,5,6,7]`

| Node value | col | row | Recorded tuple |
|------------|-----|-----|----------------|
| 1 | 0 | 0 | (0,0,1) |
| 2 | -1 | 1 | (-1,1,2) |
| 3 | 1 | 1 | (1,1,3) |
| 4 | -2 | 2 | (-2,2,4) |
| 5 | 0 | 2 | (0,2,5) |
| 6 | 0 | 2 | (0,2,6) |
| 7 | 2 | 2 | (2,2,7) |

After sorting by (col,row,val): `(-2,2,4), (-1,1,2), (0,0,1), (0,2,5), (0,2,6), (1,1,3), (2,2,7)`

Grouped answer: `[[4],[2],[1,5,6],[3],[7]]`

### Easy way to remember
- **Give each node an address:** (col, row).
- **Sort by the rule:** col, then row, then value.
- **Group by column:** make final lists.
- **Same spot tie-breaker:** smaller value first.
- **BFS gives rows naturally, but sorting still needed** for value tie-breaker.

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

- **Nodes at Distance K:** start at a target node and find all nodes that are exactly `k` steps away.
- **Time to Burn Binary Tree:** fire starts at a target node. Every minute, fire spreads to left child, right child, and parent. Find total minutes to burn the whole tree.

In a normal binary tree, you can go left and right easily, but not up. The trick is to remember each node's parent.

**Real-life example:** Imagine fire in one room of a building. Fire can spread through connected doors to nearby rooms: left room, right room, and the room above. It spreads one step at a time.

**What we need to return:** Distance-K form returns a list of values. Burn-time form returns total minutes.

**Input/constraints in plain words:**
- `root` is the tree root.
- `target` is the start node value.
- `k` is used in distance-K form.
- Tree can have up to 10,000 or more nodes.

### Sample (Input/Output)
### Example 1 (Nodes at Distance K)
```
Input: root = [3,5,1,6,2,0,8,null,null,7,4], target = 5, k = 2
Output: [7,4,1]
```
**Explanation:** From node 5, nodes at 2 steps away are 7,4 (downward) and 1 (upward through parent).

### Example 2 (Burn Tree)
```
Input: root = [1,2,3,4,5,null,6,null,null,7,8], target = 5
Output: 3
```
**Explanation:** Minute 0: {5}. Minute 1: {2,7,8}. Minute 2: {1,4}. Minute 3: {3,6}. Total 3 minutes.

### Example 3 (Distance K edge case)
```
Input: root = [1], target = 1, k = 3
Output: []
```
**Explanation:** There is no node 3 steps away.

### Simple idea
First, walk the tree and store each node's parent. Now from any node, you can move in 3 directions: left, right, parent. Then do BFS (level by level search) from target. Each BFS level is one step/minute.

### Real-life analogy
In a normal map you can go down corridors, but you forgot where the stairs up are. So first you mark "stairs up" for every room. After that, finding all rooms at distance k is easy.

### Procedure (what to do)
1. **Build parent map.** Traverse tree from root. For every child, set `parent[child] = node`. Also find the target node.
2. **Start BFS from target.** Put target in queue and mark it visited.
3. **Move in 3 directions.** For current node, check left, right, and parent. If neighbor exists and not visited, add to queue.
4. **Track levels.** Each loop level is one distance step or one minute.
5. **Distance K answer.** When current level is `k`, values in queue are the answer.
6. **Burn time answer.** Keep counting levels until queue is empty. Answer is `levels - 1`.

### Pseudo-code
```text
build parent map and find target node

queue = [target]
visited = {target}
level = 0

while queue not empty:
    if distance-k problem and level == k:
        return values in queue

    for each node in current level:
        for nei in [node.left, node.right, parent[node]]:
            if nei exists and nei not visited:
                visited.add(nei)
                queue.push(nei)
    level++

return level - 1   # for burn time
```

### Step-by-step data changes (example)
Example 2 (Burn Tree), target = 5

| Minute / Level | Nodes burning/spreading now | Newly reached nodes | Visited count grows |
|----------------|-----------------------------|---------------------|---------------------|
| 0 | [5] | start | {5} |
| 1 | [2,7,8] | parent 2, left 7, right 8 | {5,2,7,8} |
| 2 | [1,4] | from 2: parent 1, left 4 | {5,2,7,8,1,4} |
| 3 | [3,6] | from 1: right 3, from 4? no, 4 has no new; from 1 gives 3, from ? 6 comes from 3? check: 1->right is 3, 3->right is 6 | all nodes visited |

Total burn time = 3 minutes.

### Easy way to remember
- **Tree problem but need up movement** -> add parent map.
- **Now it is like graph BFS** -> left, right, parent.
- **Visited is required** -> avoid going back and forth.
- **Level by level** -> distance or minutes.
- **Distance K = stop at k. Burn time = count levels.**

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

**Real-life example:**  
**File:** [71-construct-tree-from-inorder-and-postorder.md](71-construct-tree-from-inorder-and-postorder.md)

### Problem
You are given two lists that describe the same binary tree (a tree where each node can have a left child and a right child).
- `inorder` means: visit left, then node, then right.
- `postorder` means: visit left, then right, then node.

All values in the tree are different. Your job is to rebuild the original tree.

**Real-life example:** Imagine you wrote down the order people left a building in two different ways. From those two lists, you want to rebuild the exact family-tree-like structure of teams.

**What we need to return:** The root (top node) of the rebuilt tree.

**Input/constraints in plain words:**
- Two arrays: `inorder` and `postorder`.
- Both arrays have the same length `n`.
- All values are unique (no duplicates).
- `n` is at least 1.

### Sample (Input/Output)
Example 1
```
Input: inorder = [9,3,15,20,7], postorder = [9,15,7,20,3]
Output: [3,9,20,null,null,15,7]
```
Explanation: root is 3, left child is 9, right child is 20 with children 15 and 7.

Example 2
```
Input: inorder = [2,1], postorder = [2,1]
Output: [1,2]
```

Example 3
```
Input: inorder = [1,2,3], postorder = [3,2,1]
Output: [1,null,2,null,3]
```

### Simple idea
The last item in `postorder` is always the root of the current tree. In `inorder`, everything left of that root belongs to the left side, and everything right belongs to the right side. We use a dictionary (a quick lookup table) to find the root's position in `inorder` instantly.

### Real-life analogy
Think of cutting a cake. `postorder` tells you which piece was placed on top last (the root). `inorder` tells you where the cut is: left side of the cut goes to left plate, right side goes to right plate. The lookup table is like a label on each piece so you find it immediately.

### Procedure (what to do)
1. **Build a lookup table:** For each value in `inorder`, store its index. This lets us find "where is this value in inorder?" in one step.
2. **Start from the end of `postorder`:** Keep a pointer `postIdx` at the last element. That element is the root of the whole tree.
3. **Create the root node:** Take `postorder[postIdx]`, make a node, and move `postIdx` one step left.
4. **Split using `inorder`:** Find the root's index in `inorder`. Values before it form the left subtree range; values after it form the right subtree range.
5. **Build right subtree first, then left:** Because we are moving backward through `postorder` (left, right, root order reversed gives root, right, left), the next root we pick belongs to the right subtree.
6. **Repeat until range is empty:** If `left > right`, there is no node to build, so return empty (`nullptr`).

### Pseudo-code
```text
build a map: value -> index in inorder
postIdx = last index of postorder

function build(left, right):
    if left > right: return null
    rootVal = postorder[postIdx]
    postIdx = postIdx - 1
    root = new node(rootVal)
    mid = map[rootVal]
    root.right = build(mid + 1, right)   # build right first
    root.left  = build(left, mid - 1)
    return root

return build(0, n-1)
```

### Step-by-step data changes (example)
Example: `inorder = [9,3,15,20,7]`, `postorder = [9,15,7,20,3]`

| Step | `postIdx` value used | Root created | Inorder split (left range, root, right range) | What happened |
|---:|---:|---:|---|---|
| 1 | 3 | 3 | `[9] , 3 , [15,20,7]` | 3 is whole-tree root. Build right side next. |
| 2 | 20 | 20 | `[15] , 20 , [7]` | 20 becomes right child of 3. Build its right side next. |
| 3 | 7 | 7 | `[] , 7 , []` | 7 becomes right child of 20. No children. |
| 4 | 15 | 15 | `[] , 15 , []` | 15 becomes left child of 20. No children. |
| 5 | 9 | 9 | `[] , 9 , []` | 9 becomes left child of 3. No children. |

Final tree: `3 -> left:9, right:20 -> left:15, right:7`.

### Easy way to remember
- **Postorder end = root.** The last visited in postorder is always the current root.
- **Inorder = split point.** Find root in inorder to know left and right parts.
- **Go backward, build right first.** Backward postorder visits root, then right, then left.
- **Map makes it fast.** Lookup table avoids searching every time.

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

**Real-life example:**  
**File:** [72-count-complete-tree-nodes.md](72-count-complete-tree-nodes.md)

### Problem
You are given a **complete binary tree**. In a complete binary tree, every level is fully filled, except maybe the last level. The last level is filled from left to right, with no gaps in the middle.

Your job is to count how many nodes (items) are in the tree.

**Real-life example:** Imagine seats in a theater being filled row by row, left to right. Every row is full except maybe the last row. You want to count total people seated.

**What we need to return:** The total number of nodes in the tree.

**Input/constraints in plain words:**
- Input is the root (top node) of a complete binary tree.
- The tree can be empty.
- Number of nodes can be up to `50,000`.

### Sample (Input/Output)
Example 1
```
Input: root = [1,2,3,4,5,6]
Output: 6
```

Example 2
```
Input: root = []
Output: 0
```

Example 3
```
Input: root = [1,2,3,4,5,6,7,8]
Output: 8
```

### Simple idea
In a perfect tree (every level completely full), we can count nodes with a formula: $2^h - 1$, where $h$ is height. A complete tree is made of perfect parts. So we check: if leftmost height equals rightmost height, the whole subtree is perfect - count it instantly. Otherwise, count 1 (current node) + left subtree + right subtree.

### Real-life analogy
Imagine counting books in a perfectly filled shelf stack: if every row has the same full length, you can calculate total by formula instead of counting one by one. If the last row is partly filled, you split the stack into sections and check each section.

### Procedure (what to do)
1. **If tree is empty, return 0.** No nodes to count.
2. **Find left height:** Start at the node and keep going left until you cannot. Count how many steps.
3. **Find right height:** Start at the same node and keep going right until you cannot. Count how many steps.
4. **If both heights are equal:** This subtree is perfectly full. Return $2^h - 1$ immediately.
5. **If heights are different:** The last level is not full here. Return `1 + countNodes(left child) + countNodes(right child)`.
6. **Repeat for subtrees:** The same check is applied to smaller parts.

### Pseudo-code
```text
function countNodes(node):
    if node is null: return 0

    lh = height going only left
    rh = height going only right

    if lh == rh:
        return (2^lh) - 1    # perfect subtree

    return 1 + countNodes(node.left) + countNodes(node.right)
```

### Step-by-step data changes (example)
Example: `root = [1,2,3,4,5,6]`

| Step | Current node | Left height | Right height | Equal? | What happened | Count returned |
|---:|---:|---:|---:|---:|---|---:|
| 1 | 1 | 3 | 2 | No | Not perfect. Count `1 + count(left) + count(right)`. | waiting |
| 2 | 2 (left of 1) | 2 | 2 | Yes | Perfect subtree. Use formula $2^2 - 1 = 3$. | 3 |
| 3 | 3 (right of 1) | 2 | 1 | No | Not perfect. Count `1 + count(left) + count(right)`. | waiting |
| 4 | 6 (left of 3) | 1 | 1 | Yes | Perfect single node. $2^1 - 1 = 1$. | 1 |
| 5 | null (right of 3) | 0 | 0 | Yes | Empty. Formula gives $0$. | 0 |

Final: node 3 gives `1 + 1 + 0 = 2`, node 1 gives `1 + 3 + 2 = 6`.

### Easy way to remember
- **Same left and right height = perfect.** You can use the formula, no need to count one by one.
- **Different heights = split.** Count root + left + right.
- **Only complete trees get this shortcut.** The shape guarantee makes the height check useful.
- **Big time saver.** You skip whole perfect chunks.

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

**Real-life example:**  
**File:** [73-merge-k-sorted-lists.md](73-merge-k-sorted-lists.md)

### Problem
You have `k` linked lists. A linked list is like a chain of nodes, where each node points to the next one. Each list is already sorted from smallest to largest.

Your job is to merge all these lists into one single sorted linked list.

**Real-life example:** Imagine `k` queues at counters, each already sorted by token number. You want to combine them into one sorted line by always picking the person with the smallest token among the front people.

**What we need to return:** The head (first node) of the merged sorted linked list.

**Input/constraints in plain words:**
- `lists` is an array of `k` linked list heads.
- Some lists can be empty.
- Total number of nodes across all lists can be large (up to `100,000`).
- Values can be negative.

### Sample (Input/Output)
Example 1
```
Input: [[1,4,5],[1,3,4],[2,6]]
Output: [1,1,2,3,4,4,5,6]
```

Example 2
```
Input: [[],[]]
Output: []
```

Example 3
```
Input: [[-2,-1,-1],[],[-3]]
Output: [-3,-2,-1,-1]
```

### Simple idea
Look only at the front node of each list. Among these front nodes, pick the smallest one and attach it to the answer. Then move forward in the list that node came from. A min-heap (a special structure that always gives the smallest item quickly) makes this fast.

### Real-life analogy
You have `k` sorted stacks of exam papers, each stack sorted by score. You always look at the top paper of every stack, pick the smallest score, put it in the final pile, and expose the next paper from that stack.

### Procedure (what to do)
1. **Create a min-heap.** A min-heap is a container where the smallest value comes out first.
2. **Push the first node of each non-empty list into the heap.** Now the heap has the current candidates.
3. **Create a dummy start node.** This is a fake first node to make attaching easy. `tail` points to the last node in our answer.
4. **Repeat while heap is not empty:**
   - Take out the node with the smallest value.
   - Attach it to `tail.next`, then move `tail` forward.
   - If that node has a next node in its original list, push that next node into the heap.
5. **Finish the list.** Set `tail.next = null` and return `dummy.next`.

### Pseudo-code
```text
create empty min-heap
for each list head:
    if head is not null: push (head.val, head)

dummy = new node(0)
tail = dummy

while heap is not empty:
    node = heap.pop smallest
    tail.next = node
    tail = node
    if node.next is not null:
        push (node.next.val, node.next)

tail.next = null
return dummy.next
```

### Step-by-step data changes (example)
Example: `lists = [[1,4,5],[1,3,4],[2,6]]`

| Step | Heap picks (smallest) | Attached to answer | Pushed into heap next | Answer so far |
|---:|---:|---:|---:|---|
| Start | - | - | 1(L1), 1(L2), 2(L3) | [] |
| 1 | 1 (L1) | 1 | 4 (L1) | [1] |
| 2 | 1 (L2) | 1 | 3 (L2) | [1,1] |
| 3 | 2 (L3) | 2 | 6 (L3) | [1,1,2] |
| 4 | 3 (L2) | 3 | 4 (L2) | [1,1,2,3] |
| 5 | 4 (L1) | 4 | 5 (L1) | [1,1,2,3,4] |
| 6 | 4 (L2) | 4 | none | [1,1,2,3,4,4] |
| 7 | 5 (L1) | 5 | none | [1,1,2,3,4,4,5] |
| 8 | 6 (L3) | 6 | none | [1,1,2,3,4,4,5,6] |

### Easy way to remember
- **Only front nodes matter.** Each list is already sorted, so the smallest unseen value is at the front.
- **Heap = smallest-first machine.** It always gives the next smallest quickly.
- **Pop, attach, push next.** This is the whole loop.
- **Dummy node keeps code clean.** No special case for first node.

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

**Real-life example:**  
**File:** [74-find-median-from-data-stream.md](74-find-median-from-data-stream.md)

### Problem
Numbers are coming one by one, like a stream. After each new number, you may be asked: "What is the median right now?"

The median is the middle value when all numbers are sorted.
- If there are odd number of values, median is the middle one.
- If there are even number of values, median is the average of the two middle ones.

**Real-life example:** Imagine a teacher adding test scores one by one and wanting the middle score at any moment. You do not want to sort the whole list every time.

**What we need to return:** Support two operations:
- `addNum(num)` - add a number.
- `findMedian()` - return the current median.

**Input/constraints in plain words:**
- Numbers can arrive in any order.
- There can be many numbers.
- Values can repeat.
- `findMedian` can be called any time after adding numbers.

### Sample (Input/Output)
Example 1
```
addNum(1)
addNum(2)
findMedian() -> 1.5
addNum(3)
findMedian() -> 2.0
```

### Simple idea
Split all numbers into two halves:
- A **lower half** that keeps smaller numbers. We want quick access to its largest value.
- An **upper half** that keeps larger numbers. We want quick access to its smallest value.

We use two heaps. A heap is a structure that gives the top priority item quickly. A max-heap gives the largest first; a min-heap gives the smallest first.

### Real-life analogy
Imagine two piles of papers on a desk. Left pile has the smaller half, right pile has the larger half. You always keep the piles balanced. The median is either the top of the left pile, or the average of both pile tops.

### Procedure (what to do)
1. **Keep two heaps:** `low` is a max-heap for the smaller half. `high` is a min-heap for the larger half.
2. **Add a number:** First push it into `low` (smaller-half heap).
3. **Fix order:** Move the top of `low` into `high`. This ensures every number in `low` is <= every number in `high`.
4. **Fix size:** If `high` has more elements than `low`, move `high`'s top back to `low`. We keep `low` equal in size or having 1 extra element.
5. **Find median:** If `low` has more elements, median is `low.top()`. If both equal, median is `(low.top() + high.top()) / 2.0`.

### Pseudo-code
```text
low = max-heap (smaller half)
high = min-heap (larger half)

function addNum(num):
    low.push(num)
    high.push(low.popMax())        # keep order: low <= high
    if high.size > low.size:
        low.push(high.popMin())    # keep size: low has equal or +1

function findMedian():
    if low.size > high.size:
        return low.top()
    return (low.top() + high.top()) / 2.0
```

### Step-by-step data changes (example)
Operations: `addNum(1), addNum(2), findMedian(), addNum(3), findMedian()`

| Step | Operation | `low` (smaller half) | `high` (larger half) | Median / Result | What happened |
|---:|---|---|---|---|---|
| 1 | addNum(1) | [1] | [] | - | 1 goes to low. Sizes are balanced. |
| 2 | addNum(2) | [1] | [2] | - | 2 goes to low, then 2 moves to high to keep order. |
| 3 | findMedian() | [1] | [2] | 1.5 | Even count: average of 1 and 2. |
| 4 | addNum(3) | [2,1] | [3] | - | 3 placed; after balancing low has 2 items, high has 1. |
| 5 | findMedian() | [2,1] | [3] | 2.0 | Odd count: top of low is 2. |

### Easy way to remember
- **Two halves, two heaps.** Small half uses max-heap, large half uses min-heap.
- **Add -> fix order -> fix size.** Always do these three actions.
- **Median sits at the border.** It is at top of `low`, or average of both tops.
- **No full sorting needed.** Heaps keep the middle ready.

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

**Real-life example:**  
**File:** [75-ipo.md](75-ipo.md)

### Problem
You start with some money called capital `w`. You can do at most `k` projects. Each project has:
- `capital[i]`: minimum money you must have before starting it.
- `profits[i]`: money you earn after finishing it.

You can do each project only once. When you finish a project, its profit is added to your capital. You want the maximum capital you can have after doing at most `k` projects.

**Real-life example:** Imagine you have some cash to invest in small businesses. Some businesses need more starting cash. Every time you finish one, you earn profit and can afford bigger businesses next.

**What we need to return:** The maximum possible capital after at most `k` projects.

**Input/constraints in plain words:**
- `k` = maximum number of projects you can choose.
- `w` = starting capital.
- `profits` and `capital` arrays have the same length `n`.
- You cannot start a project if your current capital is less than its required capital.

### Sample (Input/Output)
Example 1
```
Input: k=2, w=0, profits=[1,2,3], capital=[0,1,1]
Output: 4
```
Explanation: Start with 0. Do project 0 (needs 0, gives 1) -> capital becomes 1. Then do project 2 (needs 1, gives 3) -> capital becomes 4.

Example 2
```
Input: k=3, w=0, profits=[1,2,3], capital=[0,1,2]
Output: 6
```

### Simple idea
Sort projects by required capital (smallest first). Keep a max-heap (a structure that quickly gives the biggest profit) for all projects you can currently afford. Repeat `k` times: unlock affordable projects, pick the most profitable one.

### Real-life analogy
Think of a game where new shops unlock when you have enough coins. Every time you can buy, you pick the shop that gives the most coins back, so you unlock even more shops.

### Procedure (what to do)
1. **Pair and sort projects by required capital.** Put `(capital needed, profit)` together and sort by capital needed, smallest first.
2. **Make a max-profit heap.** This heap will hold profits of projects we can afford right now.
3. **Repeat up to `k` times:**
   - Move all projects whose required capital is `<= w` into the max-profit heap. These are now unlocked.
   - If the heap is empty, stop. You cannot afford any more projects.
   - Take the project with the biggest profit from the heap and add it to `w`.
4. **Return `w`.** This is the maximum capital.

### Pseudo-code
```text
make list of (needCapital, profit)
sort by needCapital ascending

maxHeap = empty
i = 0
for round in 1..k:
    while i < n and projects[i].needCapital <= w:
        maxHeap.push(projects[i].profit)
        i = i + 1
    if maxHeap is empty: break
    w = w + maxHeap.popMax()

return w
```

### Step-by-step data changes (example)
Example: `k=2, w=0, profits=[1,2,3], capital=[0,1,1]`
Projects sorted by capital: `(0,1), (1,2), (1,3)`

| Round | Current `w` | Unlocked into heap | Heap (profits available) | Picked profit | `w` after pick |
|---:|---:|---|---|---:|---:|
| Start | 0 | (0,1) | [1] | - | 0 |
| 1 | 0 | already unlocked | [1] | 1 | 1 |
| 2 | 1 | (1,2), (1,3) | [3,2] | 3 | 4 |

Answer is `4`. We picked profits 1 and 3.

### Easy way to remember
- **Sort by entry cost, pick by reward.** Capital is the door, profit is the prize.
- **Unlock as you grow.** More capital means more projects become affordable.
- **Always take best affordable profit.** Greedy (take best now) works here because capital never goes down.
- **Heap does the "best now" job.** Max-heap gives highest profit quickly.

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

**Real-life example:**  
**File:** [76-minimum-number-of-refueling-stops.md](76-minimum-number-of-refueling-stops.md)

### Problem
You want to drive a car from start to a target distance. The car starts at position 0 with `startFuel`. Each 1 fuel lets you drive 1 distance.

On the way, there are gas stations. Each station is `[position, fuel]`. If you stop there, you add that fuel to your car. Stations are sorted by position.

You want to reach the target using the **fewest number of stops**. If it is not possible, return `-1`.

**Real-life example:** You are on a road trip with limited fuel. You pass many petrol pumps. You do not want to stop often, so you only stop when needed, and when you must stop, you prefer the pump that gives most fuel among pumps you already passed.

**What we need to return:** The minimum number of refueling stops, or `-1` if impossible.

**Input/constraints in plain words:**
- `target` is the distance you need to reach.
- `startFuel` is the fuel you have at position 0.
- `stations` is a list of `[position, fuel]`, sorted by position.
- You may pass a station without stopping, but you can only refuel at stations you have reached.

### Sample (Input/Output)
Example 1
```
Input: target = 100, startFuel = 10, stations = [[10,60],[20,30],[30,30],[60,40]]
Output: 2
```
Explanation: Reach station 10, refuel (+60), reach 60, refuel (+40), reach 100.

Example 2
```
Input: target = 100, startFuel = 1, stations = [[10,100]]
Output: -1
```
Explanation: Cannot reach the first station.

Example 3
```
Input: target = 100, startFuel = 50, stations = [[25,25],[50,50]]
Output: 1
```

### Simple idea
Drive as far as you can. When you pass a station, do not decide immediately - just remember its fuel in a max-heap (a structure that gives the largest value first). If you get stuck and cannot reach the next point, take the biggest fuel from stations you already passed. That gives the most extra distance for one stop.

### Real-life analogy
You carry a list of petrol pumps you passed. You skip them while you still have fuel. Only when the tank is about to fail, you "use" the best pump from your passed list - meaning you choose the one with most fuel.

### Procedure (what to do)
1. **Set initial state:** `maxReach = startFuel` (how far you can go now), `stops = 0`, and an empty max-heap for fuels.
2. **Treat target as a final point.** Add `[target, 0]` so we also check reaching the target.
3. **For each point `(pos, fuel)`:**
   - While `maxReach < pos` and heap is not empty, you are stuck. Pop the largest fuel from heap, add it to `maxReach`, and increase `stops` by 1.
   - If `maxReach < pos` and heap is empty, you cannot reach this point. Return `-1`.
   - If this point is a station (not target), push its fuel into the heap as "available for future use".
4. **Return `stops`.**

### Pseudo-code
```text
maxReach = startFuel
stops = 0
maxHeap = empty
points = stations + [target, 0]

for each (pos, fuel) in points:
    while maxReach < pos and maxHeap not empty:
        maxReach = maxReach + maxHeap.popLargest()
        stops = stops + 1
    if maxReach < pos:
        return -1
    if pos != target:
        maxHeap.push(fuel)

return stops
```

### Step-by-step data changes (example)
Example: `target=100, startFuel=10, stations=[[10,60],[20,30],[30,30],[60,40]]`

| Step | Point (pos,fuel) | `maxReach` before | Stuck? | Action | `maxReach` after | `stops` | Heap after |
|---:|---:|---:|---:|---|---:|---:|---|
| 1 | (10,60) | 10 | No | Reach station, remember fuel 60 | 10 | 0 | [60] |
| 2 | (20,30) | 10 | Yes | Pop 60, refuel | 70 | 1 | [] |
| 2b | (20,30) | 70 | No | Reach station, remember fuel 30 | 70 | 1 | [30] |
| 3 | (30,30) | 70 | No | Reach station, remember fuel 30 | 70 | 1 | [30,30] |
| 4 | (60,40) | 70 | No | Reach station, remember fuel 40 | 70 | 1 | [40,30,30] |
| 5 | (100,0) target | 70 | Yes | Pop 40, refuel | 110 | 2 | [30,30] |
| 5b | (100,0) target | 110 | No | Target reached | 110 | 2 | [30,30] |

Answer is `2`.

### Easy way to remember
- **Drive now, decide later.** Passing a station does not force a stop.
- **Stuck? Use best past fuel.** Largest fuel gives most distance per stop.
- **Heap remembers passed stations.** It always gives the best one quickly.
- **If stuck and heap empty, impossible.** No passed fuel left to use.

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

**Real-life example:**  
**File:** [77-the-skyline-problem.md](77-the-skyline-problem.md)

### Problem
You are given buildings on a flat ground. Each building is written as `[left, right, height]`.
- `left` is where the building starts on the x-axis.
- `right` is where it ends.
- `height` is how tall it is.

If you look at the city from far away, you see only the outer shape. That shape is called the skyline. We need the key points where the skyline height goes up or down.

**Real-life example:** Imagine looking at a city from a distance at sunset. You do not see every wall; you only see the top outline. Every time that outline changes height, that is a key point.

**What we need to return:** A list of `[x, height]` key points in increasing x order.

**Input/constraints in plain words:**
- Each building has left, right, and height.
- `right` edge is not included as part of building width.
- Buildings can overlap.
- Coordinates and heights can be large.

### Sample (Input/Output)
Example 1
```
Input:  buildings = [[2,9,10],[3,7,15],[5,12,12],[15,20,10],[19,24,8]]
Output: [[2,10],[3,15],[7,12],[12,0],[15,10],[20,8],[24,0]]
```

Example 2
```
Input:  buildings = [[0,2,3],[2,5,3]]
Output: [[0,3],[5,0]]
```

### Simple idea
Only important x positions matter: where a building starts or ends. We sweep (move) from left to right through these events. We keep a max-heap (a structure that quickly gives the tallest active building height). When the tallest height changes, we record a key point.

### Real-life analogy
Imagine walking along a street with tall cardboard buildings. You only care when a building appears or disappears. At every such moment, you look up and note the tallest building still standing at your position.

### Procedure (what to do)
1. **Create events.** For each building `[L,R,H]`, add a start event `(L, -H, R)` and an end event `(R, 0, 0)`. The negative height is a trick so taller starts come first when x is same.
2. **Sort events.** Sort by x; if x same, starts with taller height come before others.
3. **Use a max-heap of active buildings.** Each heap item stores `(height, endX)`. Also push ground `(0, infinity)`.
4. **Process events in x order.** For current x, add all starting buildings at x into heap.
5. **Remove expired buildings.** Pop heap top while its `endX <= x`, because that building is no longer active.
6. **Check current height.** Top of heap is current tallest height. If it is different from last output height, add `[x, currentHeight]`.
7. **Continue until all events processed.**

### Pseudo-code
```text
events = []
for each building (L, R, H):
    add (L, -H, R)   # start
    add (R, 0, 0)    # end
sort events

heap = max-heap by height
heap.push((0, INF))   # ground
result = []

i = 0
while i < events count:
    x = events[i].x
    while i < events count and events[i].x == x:
        if events[i] is start:
            heap.push((H, R))
        i = i + 1
    while heap.top.end <= x:
        heap.pop()
    currH = heap.top.height
    if result is empty or result.last.height != currH:
        result.add([x, currH])

return result
```

### Step-by-step data changes (example)
Example 2 is small: `buildings = [[0,2,3],[2,5,3]]`

| Step | Current x | Event processed | Heap top height after cleanup | Last output height | Output change |
|---:|---:|---|---:|---:|---|
| 1 | 0 | start building [0,2,3] | 3 | none | add [0,3] |
| 2 | 2 | end [0,2,3], start [2,5,3] | 3 | 3 | no change (same height) |
| 3 | 5 | end [2,5,3] | 0 | 3 | add [5,0] |

Result: `[[0,3],[5,0]]`.

### Easy way to remember
- **Events only at starts/ends.** Heights only change there.
- **Heap keeps tallest active building.** The skyline follows the tallest active height.
- **Remove old buildings first.** If a building ended, it cannot count.
- **Record only changes.** Same height means no new key point.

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

**Real-life example:**  
**File:** [78-smallest-range-covering-elements-from-k-lists.md](78-smallest-range-covering-elements-from-k-lists.md)

### Problem
You have `k` sorted lists of numbers. You must pick **one number from each list**. Among the numbers you picked, look at the smallest and largest. That forms a range `[a, b]`.

We want this range to be as small as possible. Smaller means:
- `b - a` is smaller, or
- if there is a tie, `a` is smaller.

**Real-life example:** Imagine `k` friends each give you a sorted list of possible meeting times. You must pick one time from each friend. You want the earliest and latest picked times to be close together.

**What we need to return:** The smallest range `[a, b]`.

**Input/constraints in plain words:**
- `nums` contains `k` sorted lists.
- Each list is sorted in increasing order.
- You must include one element from every list.
- Values can be negative.

### Sample (Input/Output)
Example 1
```
Input:  nums = [[4,10,15,24,26],[0,9,12,20],[5,18,22,30]]
Output: [20,24]
```
Explanation: Pick 24 from list 1, 20 from list 2, 22 from list 3. Range [20,24] is best.

Example 2
```
Input:  nums = [[1,2,3],[1,2,3],[1,2,3]]
Output: [1,1]
```

### Simple idea
Always keep one current number from each list. The current range is `[current minimum, current maximum]`. To make the range smaller, you should try to increase the minimum. So move forward in the list that gave the current minimum. A min-heap (smallest-first structure) helps find that minimum quickly.

### Real-life analogy
Imagine `k` runners each on their own sorted track of checkpoints. You pick one checkpoint per runner. To reduce the gap between the earliest and latest checkpoint, you can only move the earliest runner forward.

### Procedure (what to do)
1. **Push first element of each list into a min-heap.** Heap item keeps `(value, listIndex, elementIndex)`.
2. **Track current maximum.** When inserting first elements, also remember the largest among them.
3. **Repeat while heap has one element from every list:**
   - Pop the smallest value from heap. This gives current minimum.
   - Current range is `[minVal, currentMax]`. If it is better than best answer, update answer.
   - Move forward in the same list: push its next element into heap.
   - Update `currentMax` if that next element is larger.
   - If that list has no next element, stop. You can no longer cover all lists.
4. **Return best range.**

### Pseudo-code
```text
minHeap = empty
currentMax = -infinity
for each list i:
    push (nums[i][0], i, 0) into minHeap
    currentMax = max(currentMax, nums[i][0])

best = [0, infinity]

while minHeap has k elements:
    (val, i, j) = minHeap.popMin()
    if [val, currentMax] is better than best:
        best = [val, currentMax]
    if j + 1 == length of nums[i]:
        break
    nextVal = nums[i][j+1]
    minHeap.push((nextVal, i, j+1))
    currentMax = max(currentMax, nextVal)

return best
```

### Step-by-step data changes (example)
Example: `[[4,10,15,24,26],[0,9,12,20],[5,18,22,30]]`

| Step | Heap min (val,list) | `currentMax` | Range | Best range | Action |
|---:|---|---:|---|---|---|
| Start | mins are 4,0,5 | 5 | - | [0,∞] | pushed first of each list |
| 1 | 0 (L2) | 5 | [0,5] | [0,5] | push next of L2: 9 |
| 2 | 4 (L1) | 9 | [4,9] | [4,9] | push next of L1: 10 |
| 3 | 5 (L3) | 10 | [5,10] | [5,10] | push next of L3: 18 |
| 4 | 9 (L2) | 18 | [9,18] | [9,18] | push next of L2: 12 |
| 5 | 10 (L1) | 18 | [10,18] | [10,18] | push next of L1: 15 |
| 6 | 12 (L2) | 18 | [12,18] | [12,18] | push next of L2: 20 |
| 7 | 15 (L1) | 20 | [15,20] | [15,20] | push next of L1: 24 |
| 8 | 18 (L3) | 24 | [18,24] | [18,24] | push next of L3: 22 |
| 9 | 20 (L2) | 24 | [20,24] | [20,24] | L2 has no next -> stop |

Answer is `[20,24]`.

### Easy way to remember
- **One from each list, always.** Heap always holds k elements.
- **Range = heap min and current max.** Two ends of the range.
- **Move the minimum forward.** That is the only move that can shrink the range.
- **Stop when a list ends.** You cannot cover all lists anymore.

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

**Real-life example:**  
**File:** [79-candy-task-scheduler.md](79-candy-task-scheduler.md)

### Problem
This file covers **two** greedy (pick the best choice at each step) problems.

### A. Candy
Children stand in a line. Each child has a rating number.
Rules:
- Every child must get at least 1 candy.
- If a child has a higher rating than a neighbor next to them, that child must get more candies than that neighbor.

We want the minimum total candies.

**Real-life example:** Imagine giving stars to kids in a row based on test scores. Anyone who scored more than the kid next to them should get more stars, but you want to use as few stars as possible.

**What we need to return:** The minimum total number of candies.

**Input/constraints in plain words:**
- `ratings` is an array of numbers.
- Compare only left and right neighbors.

### B. Task Scheduler
You have CPU tasks shown as letters like A, B, C. The same task must have at least `n` cooldown intervals between two runs of that same task. In each interval, you can do one task or stay idle.

We want the least total intervals to finish all tasks.

**Real-life example:** Think of a machine that overheats. After running task A, it must rest or do other tasks for `n` steps before running A again.

**What we need to return:** The minimum number of intervals needed.

**Input/constraints in plain words:**
- `tasks` is a list of task letters.
- `n` is the cooldown gap required between same tasks.
- You can reorder tasks.

### Sample (Input/Output)
Example 1 (Candy)
```
Input:  ratings = [1,0,2]
Output: 5
```
Explanation: Candies [2,1,2]. Total 5.

Example 2 (Candy)
```
Input:  ratings = [1,2,2]
Output: 4
```
Explanation: Candies [1,2,1].

Example 3 (Task Scheduler)
```
Input:  tasks = ["A","A","A","B","B","B"], n = 2
Output: 8
```
Explanation: A B idle A B idle A B.

Example 4 (Task Scheduler)
```
Input:  tasks = ["A","A","A","B","B","B"], n = 0
Output: 6
```

### Simple idea
**Candy:** Check neighbors from left to right, then from right to left. Each pass fixes one side. Take the bigger requirement so both sides are satisfied.
**Task Scheduler:** The most frequent task creates the main "skeleton". Place it with cooldown gaps, then fill gaps with other tasks. If gaps are filled, answer is just total tasks.

### Real-life analogy
**Candy:** Like adjusting seat cushions in a row - first make sure everyone is higher than left neighbor when needed, then check right neighbor and raise only where needed.
**Task Scheduler:** Like scheduling the most tiring exercise first with required rest gaps, then filling rest gaps with other exercises.

### Procedure (what to do)
#

### Pseudo-code
```text
# Candy
candies = array of 1s, length n
for i from 1 to n-1:
    if ratings[i] > ratings[i-1]:
        candies[i] = candies[i-1] + 1
for i from n-2 down to 0:
    if ratings[i] > ratings[i+1]:
        candies[i] = max(candies[i], candies[i+1] + 1)
return sum(candies)

# Task Scheduler
count frequency of each task
maxFreq = highest frequency
maxCount = number of tasks with maxFreq
formula = (maxFreq - 1) * (n + 1) + maxCount
return max(totalTasks, formula)
```

### Step-by-step data changes (example)
#

### Easy way to remember
- **Candy needs two directions.** Left neighbor rule and right neighbor rule are checked separately.
- **Right pass uses max.** Do not destroy what left pass already fixed.
- **Task Scheduler: most frequent task makes gaps.** It decides the frame.
- **Formula vs total tasks.** Answer is at least total tasks, maybe more if idle gaps remain.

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

**Real-life example:**  
**File:** [80-shortest-palindrome-kmp.md](80-shortest-palindrome-kmp.md)

### Problem
You are given a string `s`. You can add characters **only in front** of `s`. You want to make the shortest possible palindrome (a string that reads the same forward and backward).

**Real-life example:** Imagine a word written on paper. You can only tape letters to the left side. You want to use the fewest letters to make the whole word read the same from both ends.

**What we need to return:** The shortest palindrome string formed by adding characters at the front.

**Input/constraints in plain words:**
- `s` is a string.
- You can only add characters at the beginning, not at the end.
- `s` can be empty.

### Sample (Input/Output)
Example 1
```
Input:  s = "aacecaaa"
Output: "aaacecaaa"
```
Explanation: Add "a" in front.

Example 2
```
Input:  s = "abcd"
Output: "dcbabcd"
```
Explanation: Add "dcb" in front.

### Simple idea
We need the longest prefix (starting part) of `s` that is already a palindrome. If we know that length, the rest of the string is what we must mirror to the front.
We use the KMP prefix function (a method that finds where a pattern repeats as prefix and suffix). We build `temp = s + "#" + reverse(s)` and compute prefix values. The last value tells us the longest palindromic prefix length.

### Real-life analogy
Imagine holding a mirror at the front of the word. You want to find how much of the beginning already matches its mirrored form. The unmatched tail at the end is what you need to copy, reverse, and paste at the front.

### Procedure (what to do)
1. **Reverse the string.** Let `rev = reverse(s)`.
2. **Build a combined string.** `temp = s + "#" + rev`. The `#` is a separator that does not appear in the strings and prevents false matches across the boundary.
3. **Build KMP prefix table (LPS array).** For each position, LPS tells the length of longest proper prefix that is also a suffix in that prefix of `temp`.
4. **Read last LPS value.** `palPrefixLen = lps.back()`. This is the length of the longest prefix of `s` that is a palindrome.
5. **Build answer.** Take the part of `rev` that is not matched: `rev.substr(0, n - palPrefixLen)`, then add original `s`.

### Pseudo-code
```text
if s is empty: return s
rev = reverse(s)
temp = s + "#" + rev
lps = buildKMPPrefixTable(temp)
palPrefixLen = lps[last]
addPart = rev[0 : len(s)-palPrefixLen]
return addPart + s

function buildKMPPrefixTable(pattern):
    lps = array of zeros
    length = 0
    i = 1
    while i < pattern length:
        if pattern[i] == pattern[length]:
            length++
            lps[i] = length
            i++
        else if length != 0:
            length = lps[length-1]
        else:
            lps[i] = 0
            i++
    return lps
```

### Step-by-step data changes (example)
Example: `s = "aacecaaa"`, `rev = "aaacecaa"`, `temp = "aacecaaa#aaacecaa"`

| Step | Key value | Result | What happened |
|---:|---|---|---|
| 1 | `rev` | `"aaacecaa"` | Reversed the string. |
| 2 | `temp` | `"aacecaaa#aaacecaa"` | Joined with `#` separator. |
| 3 | last LPS | `7` | First 7 chars of `s` already form a palindrome prefix `"aacecaa"`. |
| 4 | missing part | `rev.substr(0, 8-7)="a"` | Only 1 char is missing at front. |
| 5 | answer | `"aaacecaaa"` | Added missing part before `s`. |

Another example: `s = "abcd"`, last LPS is 1 (`"a"`), missing is `"dcb"`, answer `"dcbabcd"`.

### Easy way to remember
- **Find palindromic prefix, add the rest in front.** The whole problem becomes "how much already matches?"
- **`s + # + reverse(s)` is the trick.** KMP last value gives the match length.
- **`#` is important.** It stops false matches across boundary.
- **KMP table is reusable knowledge.** Same LPS idea appears in string matching problems.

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
We are given a text string. We want the longest piece of text that appears at least two times in it. The two copies can overlap.

**Real-life example:** Imagine a song lyric where the same phrase "na na na" appears again later. We want the longest repeated phrase.

**What we need to return:** The longest repeated substring. If nothing repeats, return an empty string `""`.

**Input/constraints in plain words:**
- Input is a string `s`.
- `s` can be long (up to about `30,000` characters in common versions).
- We need a fast way, because checking every possible piece is too slow.

### Sample (Input/Output)
Example 1
```
Input:  s = "banana"
Output: "ana"
Explanation: "ana" appears at index 1 and index 3.
```

Example 2
```
Input:  s = "abcd"
Output: ""
Explanation: No substring appears twice.
```

### Simple idea
If a repeated piece of length 5 exists, then a repeated piece of length 4 also exists (just take first 4 letters). If length 5 does not exist, length 6 also cannot exist. This yes/no behavior lets us do binary search on length. For a fixed length, we use a rolling hash (a number fingerprint of a text window) to compare windows quickly.

### Real-life analogy
Think of sliding a small photo frame over a long sentence. Instead of comparing all letters every time, you give each frame view a quick fingerprint number. If two fingerprints match, you found a possible repeated photo.

### Procedure (what to do)
1. **Turn letters into numbers.** This makes math on the string easy. For example, `a` can become 1, `b` becomes 2.
2. **Binary search the length.** Pick a middle length `mid`. Ask: "Is there any repeated substring of length `mid`?"
3. **Check one fixed length with rolling hash.** Compute a fingerprint for the first window of length `mid`. Store it in a table.
4. **Slide the window by 1.** Remove the left letter's effect, shift the hash, and add the new right letter. This takes constant time.
5. **If fingerprint repeats, verify.** Two different texts can rarely get same fingerprint (collision). So compare actual characters to be safe.
6. **Move binary search.** If found, remember it and try longer. If not found, try shorter.
7. **Return the best found substring.**

### Pseudo-code
```text
function longestDuplicate(s):
    answer = ""
    low = 1, high = length(s)-1

    while low <= high:
        mid = (low + high) / 2
        pos = findDuplicateOfLength(s, mid)

        if pos found:
            answer = s[pos ... pos+mid-1]
            low = mid + 1        # try longer
        else:
            high = mid - 1       # try shorter

    return answer

function findDuplicateOfLength(s, L):
    make hash of first L letters
    store hash -> [starting positions]

    for each next window:
        update hash by removing left letter and adding right letter
        if hash seen before:
            compare actual strings to be safe
            if same, return current start
        store hash
    return not found
```

### Step-by-step data changes (example)
Example: `s = "banana"`, checking length `L = 3`

| Step | Window (index) | Text | Hash/fingerprint seen before? | What happened |
|------|----------------|------|-------------------------------|---------------|
| 1 | 0..2 | "ban" | No | Store "ban" fingerprint |
| 2 | 1..3 | "ana" | No | Store "ana" fingerprint |
| 3 | 2..4 | "nan" | No | Store "nan" fingerprint |
| 4 | 3..5 | "ana" | Yes | Same as step 2, verify text: match! Duplicate length 3 exists |

Binary search will then try length 4. No duplicate of length 4 exists, so answer stays `"ana"`.

### Easy way to remember
- **Binary search the answer length:** "Can we do length L?" gives yes/no.
- **Rolling hash = sliding fingerprint:** update window in one step.
- **Same fingerprint is not enough:** verify real text to avoid collision mistakes.
- **Found means go longer, not found means go shorter.**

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
We are given a string. We need the longest part inside it that reads the same from left to right and right to left.

**Real-life example:** Words like "level" or "madam" look the same in a mirror. We want the longest mirror-like piece inside the given text.

**What we need to return:** The longest palindromic substring. If there are many, any one is fine.

**Input/constraints in plain words:**
- Input is a string `s`.
- `s` can be thousands of characters long.
- We should avoid checking every substring again and again.

### Sample (Input/Output)
Example 1
```
Input:  s = "babad"
Output: "bab"
Explanation: "aba" is also correct.
```

Example 2
```
Input:  s = "cbbd"
Output: "bb"
Explanation: Both characters form the longest palindrome.
```

### Simple idea
A palindrome has a mirror. If we already know a big palindrome, the right side can copy information from the left side. Manacher uses this mirror trick so it does not expand from scratch every time. We also add `#` between letters so odd and even palindromes look the same.

### Real-life analogy
Imagine folding a paper exactly at the center of a word. The left and right sides match like a mirror. If you already checked the left fold, you can guess the right fold before checking carefully.

### Procedure (what to do)
1. **Transform the string.** Change `"abba"` to `^#a#b#b#a#$`. The `#` makes every palindrome have an odd center. `^` and `$` are safe guards at ends.
2. **Keep a radius array `p`.** `p[i]` means how far palindrome at center `i` can expand.
3. **Keep current rightmost palindrome.** Store its `center` and `right` boundary.
4. **Use mirror first.** For index `i`, mirror is `2*center - i`. If `i` is inside `right`, start with `p[i] = min(right-i, p[mirror])`.
5. **Expand carefully.** Try to expand more while left and right characters match.
6. **Update rightmost boundary.** If this palindrome goes farther right, update `center` and `right`.
7. **Convert back to original string.** The biggest `p[i]` gives start index `(centerIndex - maxLen - 1) / 2`.

### Pseudo-code
```text
function longestPalindrome(s):
    t = "^#" + join each char with "#" + "#$"
    p = array filled with 0
    center = 0, right = 0

    for i from 1 to end-1:
        mirror = 2*center - i
        if i < right:
            p[i] = min(right-i, p[mirror])

        while t[i + p[i] + 1] == t[i - p[i] - 1]:
            p[i] = p[i] + 1

        if i + p[i] > right:
            center = i
            right = i + p[i]

    find i with maximum p[i]
    start = (bestCenter - bestLen - 1) / 2
    return s[start ... start+bestLen-1]
```

### Step-by-step data changes (example)
Example: `s = "babad"` becomes `t = ^ # b # a # b # a # d # $`

| Step | i in `t` | Char | Mirror used? | Radius `p[i]` after expand | What happened |
|------|----------|------|--------------|----------------------------|---------------|
| 1 | 2 | b | No | 1 | "b" palindrome |
| 2 | 4 | a | No | 1 | "a" palindrome |
| 3 | 6 | b | Yes/inside right | 3 | Found "bab" in transformed form |
| 4 | 8 | a | Yes | 3 | Found "aba" in transformed form |
| 5 | 10 | d | Yes/limited | 1 | "d" palindrome |

Best radius is 3, so original palindrome length is 3: `"bab"` or `"aba"`.

### Easy way to remember
- **Add `#`** so odd/even cases become one case.
- **Mirror first, expand second.** Do not redo known work.
- **`right` only moves forward.** That is why it is fast.
- **`p[i]` is the original palindrome length.** Nice shortcut.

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
We have a board of letters and a list of words. We need to find which words from the list can be drawn on the board by moving up, down, left, or right. We cannot use the same cell twice in the same word.

**Real-life example:** Imagine a word puzzle game where letters are on a grid. You move your finger to nearby letters to spell a word, but you cannot touch the same tile twice.

**What we need to return:** A list of all words from the dictionary that are found on the board.

**Input/constraints in plain words:**
- `board` is an `m x n` grid of letters.
- `words` is a list of dictionary words.
- Move only in 4 directions.
- Same cell cannot be reused in one word.

### Sample (Input/Output)
Example 1
```
Input:
  board = [["o","a","a","n"],["e","t","a","e"],["i","h","k","r"],["i","f","l","v"]]
  words = ["oath","pea","eat","rain"]
Output: ["eat","oath"]
Explanation: "eat" and "oath" can be traced on the board by adjacent moves.
```

Example 2
```
Input:
  board = [["a","b"],["c","d"]]
  words = ["abcb"]
Output: []
Explanation: You cannot reuse the same cell, so "abcb" is not possible.
```

### Simple idea
Build a Trie (a prefix tree, where words with same beginning share the same path). Then search the board once using DFS (depth-first search, meaning go deep along one path, then come back). The Trie tells us quickly whether the current path can become any word.

### Real-life analogy
Think of a dictionary organized by first letter, then second letter, and so on. If you are spelling "ca..." and there is no "ca" section in the dictionary, you stop immediately instead of trying all random words.

### Procedure (what to do)
1. **Build a Trie from all words.** Each node represents a letter path. Mark the end of a word.
2. **Start DFS from every board cell.** If the cell letter exists in Trie root children, we can begin.
3. **Move to Trie child.** Current board letter matches current Trie node.
4. **If node has a complete word, save it.** Clear it in Trie so we do not add same word twice.
5. **Mark cell as visited.** Temporarily change it to `#` so we don't reuse it in this path.
6. **Try 4 neighbors.** Go up/down/left/right only when next letter exists in Trie.
7. **Backtrack.** Restore the cell letter before returning. This lets other paths use it.

### Pseudo-code
```text
build Trie from all words
answer = empty list

for each cell in board:
    DFS(cell, Trie root)

function DFS(cell, trieNode):
    if cell outside board or visited: return
    letter = board[cell]
    if letter not in trieNode.children: return

    nextNode = trieNode.children[letter]
    if nextNode has word:
        add word to answer
        clear word in nextNode

    mark cell visited
    DFS(up, nextNode)
    DFS(down, nextNode)
    DFS(left, nextNode)
    DFS(right, nextNode)
    restore cell
```

### Step-by-step data changes (example)
Example board has "o","a","t","h" path and words include `"oath","eat"`.

| Step | Board position | Current path | Trie says | What happened |
|------|----------------|--------------|-----------|---------------|
| 1 | (0,0) = 'o' | "o" | prefix exists | Continue search |
| 2 | (0,1) = 'a' | "oa" | prefix exists | Continue search |
| 3 | (1,1) = 't' | "oat" | prefix exists | Continue search |
| 4 | (1,2) = 'h' | "oath" | complete word | Add "oath" to answer |
| 5 | backtrack | "oat" | try other neighbors | Restore cells while returning |
| 6 | (1,0)='e',(1,1)='a',(1,2)='t' | "eat" | complete word | Add "eat" to answer |

### Easy way to remember
- **Trie = shared dictionary paths.** Same prefix is checked once.
- **DFS = walk and come back.** Explore path, then undo.
- **`#` means visited.** Simple way to avoid reusing a cell.
- **Clear found word.** Prevents duplicates in answer.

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
We are given a list of numbers. We can pick any two numbers and compute XOR (a bit operation: same bits give 0, different bits give 1). We want the biggest possible XOR result.

**Real-life example:** Imagine two switches for each bit position: ON or OFF. XOR gives a point when switches are different. To get maximum points, you want differences at the most important positions first.

**What we need to return:** The maximum XOR value from any pair in the array.

**Input/constraints in plain words:**
- Input is an array `nums` of non-negative integers.
- Array can have up to `10^5` numbers.
- Values can be up to `2^31 - 1`.
- Checking all pairs is too slow.

### Sample (Input/Output)
Example 1
```
Input:  nums = [3,10,5,25,2,8]
Output: 28
Explanation: 5 XOR 25 = 28 is the maximum.
```

Example 2
```
Input:  nums = [1,2,3,4]
Output: 7
Explanation: 3 XOR 4 = 7.
```

### Simple idea
In XOR, different bits give 1. High bits matter more than low bits (bit 31 is more valuable than bit 0). So for each number, we greedily try to find another number that has the opposite bit at high positions. A bit Trie (a tree where each level stores bit 0 or 1) helps us find this quickly.

### Real-life analogy
Think of comparing two ID badges bit by bit from most important digit to least important. At each step, you prefer the badge that differs from yours on that important digit.

### Procedure (what to do)
1. **Create a bit Trie.** Each node can have two children: `0` and `1`.
2. **Insert numbers as 32-bit paths.** For each number, go from bit 31 down to bit 0 and create/follow that bit.
3. **Query for best partner.** For a number, at each bit try to go to opposite child first (`1` if current is `0`).
4. **If opposite exists, add that bit value to answer.** It means we got a 1 in XOR at this important position.
5. **If opposite missing, follow same bit.** We cannot get difference here.
6. **Do query then insert.** For each number, query against previous numbers, then insert current number.

### Pseudo-code
```text
create empty bit Trie
maxXor = 0
insert(nums[0])

for each number from second onward:
    maxXor = max(maxXor, queryBestXor(number))
    insert(number)

function queryBestXor(number):
    node = root
    value = 0
    for bit from 31 down to 0:
        b = bit of number
        want = opposite of b
        if node has want child:
            value += 2^bit
            node = node.want
        else:
            node = node.b
    return value
```

### Step-by-step data changes (example)
Example: `nums = [1,2,3,4]` (showing 3 bits for simplicity: 4=100, 3=011)

| Step | Current number | Best opposite path found | XOR value | Max so far | What happened |
|------|----------------|--------------------------|-----------|------------|---------------|
| 1 | 1 (001) | - | - | 0 | Insert 1 |
| 2 | 2 (010) | 1 (001) | 011 = 3 | 3 | Query then insert 2 |
| 3 | 3 (011) | 2 or 1 gives small | 010 or 001 | 3 | No better pair |
| 4 | 4 (100) | 3 (011) | 111 = 7 | 7 | Opposite bits at all 3 positions |

Answer is `7`.

### Easy way to remember
- **XOR likes difference.** Opposite bit is good.
- **High bits first.** Big positions matter most.
- **Trie stores bit paths.** Like a dictionary of binary forms.
- **Query before insert.** Compare with numbers seen so far.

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
We are given a list of words and a fixed line width `maxWidth`. We need to place words into lines so each line has exactly `maxWidth` characters.

**Real-life example:** Think of formatting a newspaper column. Words are placed neatly so the left and right edges look straight, except the last line.

**What we need to return:** A list of lines, each line being a string of exact length `maxWidth`.

**Input/constraints in plain words:**
- `words` is a list of words.
- `maxWidth` is the required width of every line.
- Put as many words as possible in each line.
- Spaces should be spread evenly. If not equal, left gaps get one extra space.
- Last line and any line with only one word should be left-aligned (spaces at the end).

### Sample (Input/Output)
Example 1
```
Input:  words = ["This","is","an","example","of","text","justification."], maxWidth = 16
Output: [
  "This    is    an",
  "example  of text",
  "justification.  "
]
Explanation: First two lines are fully justified. Last line is left-justified.
```

Example 2
```
Input:  words = ["What","must","be","acknowledgment","shall","be"], maxWidth = 16
Output: [
  "What   must   be",
  "acknowledgment  ",
  "shall be        "
]
Explanation: Single-word middle line and last line are left-justified.
```

### Simple idea
First, decide which words fit in the current line. Second, decide how to place spaces. Normal lines get spaces spread between words. Last line or single-word line gets spaces at the end.

### Real-life analogy
Imagine placing books on a shelf of fixed length. You put as many books as fit. Then you adjust gaps between books so they fill the shelf exactly. The last shelf can just be left-packed.

### Procedure (what to do)
1. **Start at word index `i`.** This is the first word of current line.
2. **Find how many words fit.** Add next word while `line length + 1 space + next word length <= maxWidth`.
3. **Count gaps and spaces.** Gaps are `number of words in line - 1`. Total spaces = `maxWidth - total characters of words`.
4. **If last line or one word:** join words with single spaces and pad spaces at the right end.
5. **If normal line:** `spaceEach = totalSpaces / gaps`, `extra = totalSpaces % gaps`. First `extra` gaps get `spaceEach + 1`, others get `spaceEach`.
6. **Save line and move `i`** to next unused word.

### Pseudo-code
```text
i = 0
while i < number of words:
    j = i + 1
    lineLen = length(words[i])
    while j < n and lineLen + 1 + length(words[j]) <= maxWidth:
        lineLen += 1 + length(words[j])
        j++

    gaps = j - i - 1
    if last line or gaps == 0:
        line = join words with single space
        pad right side with spaces until maxWidth
    else:
        totalSpaces = maxWidth - sum of word lengths
        spaceEach = totalSpaces / gaps
        extra = totalSpaces % gaps
        build line by adding extra space to first 'extra' gaps

    add line to answer
    i = j
```

### Step-by-step data changes (example)
Example 1, first line: words `["This","is","an"]`, `maxWidth = 16`

| Step | Current info | Value | What happened |
|------|--------------|-------|---------------|
| 1 | Words in line | "This","is","an" | 3 words fit, 4th makes it too long |
| 2 | Characters total | 4+2+2 = 8 | Only letters count |
| 3 | Total spaces | 16 - 8 = 8 | Spaces must fill remaining width |
| 4 | Gaps | 2 | Between This-is and is-an |
| 5 | Space distribution | 8/2=4, extra=0 | Each gap gets 4 spaces |
| 6 | Final line | `"This    is    an"` | Exact width 16 |

### Easy way to remember
- **Pack first, format second.** Two clear phases.
- **Three cases:** normal line, last line, single-word line.
- **Left gaps get extra spaces.** Fair and simple rule.
- **Exact width always.** Every line ends at `maxWidth`.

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
We are given a string `s`. Imagine building the same string by adding characters one by one in front. The score of a built string is how many starting characters it shares with the final string `s`. We need the sum of scores for all built strings.

**Real-life example:** Think of typing a word from right to left, but after each step you compare what you have with the final correct word from the beginning. The more it matches at the start, the higher the score.

**What we need to return:** One number: total sum of all those matching-prefix scores.

**Input/constraints in plain words:**
- Input is a string `s`.
- `s` can be long (up to `10^5` characters).
- Comparing every suffix with the prefix by hand is too slow.

### Sample (Input/Output)
Example 1
```
Input:  s = "babab"
Output: 9
Explanation: Scores for suffixes "babab","abab","bab","ab","b" are 5,0,3,0,1. Sum = 9.
```

Example 2
```
Input:  s = "azbazbzaz"
Output: 14
Explanation: Matching-prefix lengths of suffixes sum to 14.
```

### Simple idea
Z-algorithm builds an array `z` where `z[i]` means: "how many characters starting at `i` match the start of the string?" Once we have this, the answer is `n + sum(z[1]...z[n-1])`. We add `n` because the whole string matches itself completely.

### Real-life analogy
Imagine two identical rulers. You slide the second ruler to the right. At each slide position, you want to know how many marks match from the start. Instead of checking from zero every time, you remember a previous matching window and reuse it.

### Procedure (what to do)
1. **Create Z array.** `z[0] = 0` by convention. Other `z[i]` will store match length.
2. **Keep a match window `[l, r]`.** This means `s[l...r]` matches the prefix `s[0...r-l]`. `r` is the farthest right we reached.
3. **For each index `i`:** if `i` is outside `[l,r]`, compare from scratch. If inside, reuse mirror value `z[i-l]` as a starting point.
4. **Extend if possible.** While characters match, increase `z[i]`.
5. **Update window.** If `i + z[i] - 1` goes past `r`, move `[l,r]` to this new window.
6. **Compute answer.** Sum all `z[i]` for `i > 0` and add `n`.

### Pseudo-code
```text
function zArray(s):
    n = length(s)
    z = array of n zeros
    l = 0, r = 0

    for i from 1 to n-1:
        if i <= r:
            z[i] = min(r-i+1, z[i-l])
        while i + z[i] < n and s[z[i]] == s[i+z[i]]:
            z[i]++
        if i + z[i] - 1 > r:
            l = i
            r = i + z[i] - 1
    return z

function sumScores(s):
    z = zArray(s)
    return length(s) + sum(z[1...end])
```

### Step-by-step data changes (example)
Example: `s = "babab"` (indexes 0..4)

| Step | i | Char at i | `[l,r]` before | `z[i]` | `[l,r]` after | What happened |
|------|---|-----------|----------------|--------|---------------|---------------|
| 1 | 1 | a | [0,0] | 0 | [0,0] | 'a' != 'b', no match |
| 2 | 2 | b | [0,0] | 3 | [2,4] | "bab" matches prefix "bab" |
| 3 | 3 | a | [2,4] | 0 | [2,4] | reuse info, 'a' != 'b' |
| 4 | 4 | b | [2,4] | 1 | [2,4] | 'b' matches 'b', next differs |

`z = [0,0,3,0,1]`. Answer = `5 + (0+3+0+1) = 9`.

### Easy way to remember
- **`z[i]` = prefix match length at i.** That is the score.
- **`[l,r]` is the memory window.** It avoids rechecking.
- **Right boundary never moves back.** This gives O(n).
- **Add `n` for the full string.** Don't forget the whole string itself.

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
We are given an array of numbers. A subarray is a continuous piece of the array. For every subarray, take its smallest number. Add all those smallest numbers together.

**Real-life example:** Imagine many groups of people standing in a line. In each group, the shortest person decides the group's "minimum height". We want the total of all those minimum heights from every possible group.

**What we need to return:** One number: the sum of minimums of all subarrays.

**Input/constraints in plain words:**
- Input is an array `arr`.
- `arr` can have up to `10^5` elements.
- Values can repeat.
- Checking every subarray one by one is too slow.

### Sample (Input/Output)
Example 1
```
Input:  arr = [3, 1, 2]
Output: 9
Explanation: Subarrays are [3],[1],[2],[3,1],[1,2],[3,1,2] with minimums 3,1,2,1,1,1. Total = 9.
```

Example 2
```
Input:  arr = [11, 81, 94, 43, 3]
Output: 444
Explanation: Adding the minimum of every continuous subarray gives 444.
```

### Simple idea
Instead of looking at subarrays, look at each number and ask: "In how many subarrays am I the minimum?" If a number appears as minimum in `count` subarrays, its contribution is `number * count`. A monotonic stack (a stack that keeps values in increasing or decreasing order) helps find this count fast.

### Real-life analogy
Imagine you are the shortest person in some photo groups. To count your groups, see how far you can stretch left and right before a shorter-or-equal person blocks you. Your total groups are left choices times right choices.

### Procedure (what to do)
1. **Find previous smaller-or-equal on left (`prev`).** For `arr[i]`, `prev[i]` is nearest left index with value `<= arr[i]`. If none, use `-1`.
2. **Find next smaller on right (`next`).** `next[i]` is nearest right index with value `< arr[i]`. If none, use `n`.
3. **Use one strict and one non-strict rule.** This avoids counting the same subarray twice when values are equal.
4. **Count subarrays where `arr[i]` is minimum.** Left choices = `i - prev[i]`. Right choices = `next[i] - i`. Count = left * right.
5. **Add contribution.** `ans += arr[i] * count`.
6. **Use 64-bit numbers for sum/count.** Counts can become large.

### Pseudo-code
```text
for each i from left to right:
    pop stack while stack top > arr[i]
    prev[i] = stack top or -1
    push i

clear stack
for each i from right to left:
    pop stack while stack top >= arr[i]
    next[i] = stack top or n
    push i

ans = 0
for each i:
    count = (i - prev[i]) * (next[i] - i)
    ans += arr[i] * count
return ans
```

### Step-by-step data changes (example)
Example: `arr = [3, 1, 2]`

| Step | i | arr[i] | prev index | next index | Left choices | Right choices | Count | Contribution |
|------|---|--------|------------|------------|--------------|---------------|-------|--------------|
| 1 | 0 | 3 | -1 | 1 | 1 | 1 | 1 | 3 |
| 2 | 1 | 1 | -1 | 3 | 2 | 2 | 4 | 4 |
| 3 | 2 | 2 | 1 | 3 | 1 | 1 | 1 | 2 |

Total = `3 + 4 + 2 = 9`.

### Easy way to remember
- **Each number gets its own share.** Contribution = value * count.
- **Left boundary and right boundary.** Two walls decide how far minimum stays.
- **One side uses `<=`, other uses `<`.** This handles duplicates safely.
- **Stack gives nearest smaller quickly.** No repeated scanning.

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
We are given a math expression as a string. We need to calculate its value.

**Real-life example:** Like using a calculator app: you must do multiply/divide before add/subtract, and you must solve brackets first.

**What we need to return:** The integer result of the expression.

**Input/constraints in plain words:**
- Calculator II: has numbers, spaces, `+ - * /`, no parentheses.
- Calculator III: also has parentheses `(` `)` and can have unary signs like `-(2+3)`.
- Division cuts toward zero (for example `-3/2 = -1`).
- Do not use built-in `eval`.

### Sample (Input/Output)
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

### Simple idea
For Calculator II, use a stack (a list where we can add/remove from end). Treat `+` and `-` as pushing numbers, and `*`/`/` as changing the last number. For Calculator III, use recursive descent (a fancy name for: write small functions that follow math rules). It naturally handles parentheses.

### Real-life analogy
Think of sorting tasks by priority. Multiplication/division are urgent tasks that must be done before addition/subtraction. Parentheses are a "do this small task first" box.

### Procedure (what to do)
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

### Step-by-step data changes (example)
Calculator II: `s = "3+2*2"`

| Step | Current number | Operator seen | Stack after action | What happened |
|------|----------------|---------------|--------------------|---------------|
| 1 | 3 | `+` | [3] | Push +3 |
| 2 | 2 | `*` | [3,2] | Push +2, next is multiply |
| 3 | 2 | end | [3,4] | Multiply top: 2*2=4 |
| 4 | - | - | sum = 7 | Add stack values |

Calculator III: `"1-(2+3)"` becomes factor sees `(`, computes `2+3=5`, returns 5, then `1-5=-4`.

### Easy way to remember
- **II = stack by operator.** `*`/`/` fix top, `+`/`-` push new value.
- **III = grammar levels.** Expression > Term > Factor.
- **Parentheses mean "solve inside first".** Factor calls expression.
- **Truncate toward zero.** Important for negative division.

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
We need three numbers in the array, in order, that look like pattern `1-3-2`: small, big, middle. The indexes must be `i < j < k`, and values must be `nums[i] < nums[k] < nums[j]`.

**Real-life example:** Imagine three people standing in a line by height order in positions: a short person, then a tall person, then a medium person. We want to know if this shape appears.

**What we need to return:** `true` if such a pattern exists, otherwise `false`.

**Input/constraints in plain words:**
- Input is an integer array `nums`.
- Array can have up to `10^5` elements.
- Three nested loops are too slow.

### Sample (Input/Output)
Example 1
```
Input:  nums = [1, 2, 3, 4]
Output: false
Explanation: The array keeps going up, so there is no middle value after a big value.
```

Example 2
```
Input:  nums = [3, 1, 4, 2]
Output: true
Explanation: Pick values 1, 4, 2 at indices 1, 2, 3. This is small, big, middle.
```

### Simple idea
Scan from right to left. Keep a stack for possible "3" (big value) candidates. When we pop from stack, popped value can become "2" (middle value). We keep the biggest valid "2" as `third`. If current value is smaller than `third`, we found "1".

### Real-life analogy
Imagine looking back from the end of a line. You remember a good middle-height person (`third`). When you see someone even shorter on the left, you have found the full 1-3-2 shape.

### Procedure (what to do)
1. **Set `third = -infinity`.** This means no middle candidate yet.
2. **Scan array from right to left.** Current value is candidate for `1`.
3. **Check success.** If `current < third`, return `true` because we already have a valid `3` and `2`.
4. **Update `third` by popping stack.** While stack top is less than current, pop it into `third`. Current becomes a bigger `3` candidate.
5. **Push current into stack.** It may act as `3` for elements on its left.
6. **If loop ends, return false.**

### Pseudo-code
```text
third = very small number
stack = empty

for i from right to left:
    x = nums[i]
    if x < third:
        return true

    while stack not empty and stack.top < x:
        third = stack.pop()   # this becomes "2"

    stack.push(x)             # this is a "3" candidate

return false
```

### Step-by-step data changes (example)
Example: `nums = [3, 1, 4, 2]`, scan right to left

| Step | i | value | Stack before | Action | `third` after | What happened |
|------|---|-------|--------------|--------|---------------|---------------|
| 1 | 3 | 2 | [] | push 2 | -∞ | 2 can be a future "2"/candidate |
| 2 | 2 | 4 | [2] | pop 2 to `third`, push 4 | 2 | 4 is bigger "3", 2 becomes "2" |
| 3 | 1 | 1 | [4] | 1 < 2 is true | 2 | Found pattern: 1 < 2 < 4 |
| 4 | - | - | - | return true | - | Answer found |

### Easy way to remember
- **Right to left scan.** We want a `3` then `2` on the right.
- **Stack holds `3` candidates.** Bigger current value creates a `2`.
- **`third` is the best `2`.** Biggest valid middle value is most useful.
- **Current < third means success.** Found the `1`.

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
We need to place `n` queens on an `n x n` chessboard so that no two queens attack each other. A queen can attack in the same row, same column, and both diagonals.

**Real-life example:** Imagine placing security cameras in rows so no two cameras can "see" each other along straight or diagonal lines. Each row gets one camera, but you must pick safe spots.

**What we need to return:** All valid boards. Each board shows `Q` for queen and `.` for empty cell.

**Input/constraints in plain words:**
- Input is one integer `n`.
- Board is `n x n`.
- Return every possible valid arrangement.
- `n` is usually small (like up to 9), but we still need smart search.

### Sample (Input/Output)
Example 1
```
Input:  n = 4
Output: [
 [".Q..","...Q","Q...","..Q."],
 ["..Q.","Q...","...Q",".Q.."]
]
Explanation: There are 2 different ways to place 4 queens safely.
```

Example 2
```
Input:  n = 1
Output: [["Q"]]
Explanation: A single queen on a 1x1 board is safe.
```

### Simple idea
Place queens row by row. For the current row, try each column. If that column or diagonal is attacked, skip it. If safe, place queen and move to next row. If we reach row `n`, we found a solution. When coming back, remove the queen (backtrack).

### Real-life analogy
Think of seating people in theater rows with a rule: no one can sit in the same column line or diagonal sight line. You fill row 1, then row 2, etc. If row 3 has no safe seat, you go back and move the person in row 2.

### Procedure (what to do)
1. **Make an empty board.** Fill `n x n` with `.`.
2. **Track used attacks.** Keep sets/arrays for used columns, used `row-col` diagonals, and used `row+col` diagonals.
3. **Go row by row.** In row `r`, try column `c` from 0 to n-1.
4. **Check safety in O(1).** Safe if column and both diagonals are not used.
5. **Place queen.** Set board cell to `Q`, mark column and diagonals used, recurse to `r+1`.
6. **Backtrack.** Remove queen, unmark column and diagonals, try next column.
7. **Save solution.** When `r == n`, all rows are filled safely.

### Pseudo-code
```text
function solveNQueens(n):
    board = n x n filled with '.'
    cols, diag1, diag2 = empty sets
    answers = []

    function backtrack(row):
        if row == n:
            save copy of board
            return

        for col from 0 to n-1:
            if col used or (row-col) used or (row+col) used:
                continue
            place Q at (row,col)
            mark col, row-col, row+col
            backtrack(row+1)
            remove Q from (row,col)
            unmark col, row-col, row+col

    backtrack(0)
    return answers
```

### Step-by-step data changes (example)
Example: `n = 4`, first few steps

| Step | Row | Col tried | Safe? | Board change | What happened |
|------|-----|-----------|-------|--------------|---------------|
| 1 | 0 | 0 | Yes | Q at (0,0) | Place first queen |
| 2 | 1 | 0,1 | No,No | - | Attacked by column/diagonal |
| 3 | 1 | 2 | Yes | Q at (1,2) | Place second queen |
| 4 | 2 | all | No | - | Dead end, backtrack |
| 5 | 1 | 2 removed | - | back to (0,0) | Try other choices |
| 6 | 0 | 1 | Yes | Q at (0,1) | Leads to full solution |

One final solution is `[".Q..","...Q","Q...","..Q."]`.

### Easy way to remember
- **One row, one queen.** Row is fixed by recursion level.
- **Try columns, skip attacks.** Only safe choices go forward.
- **Mark, go deeper, unmark.** That is backtracking.
- **Diagonals use formulas:** `row-col` and `row+col`.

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

****  
**File:** [91-sudoku-solver.md](91-sudoku-solver.md)

### Problem
You have a 9x9 Sudoku board. Some cells already have numbers from 1 to 9. Empty cells are written as `'.'`. Your job is to fill every empty cell so the board follows Sudoku rules.

- **Real-life example:** Think of arranging 9 different colored stickers in a 9x9 grid. In every row, every column, and every 3x3 box, you must not repeat any color.
- **What we need to return:** The solved board (filled in place).
- **Input/constraints in plain words:**
  - The board is always 9 rows and 9 columns.
  - Each cell is a digit `'1'` to `'9'`, or `'.'` for empty.
  - The given puzzle is expected to have a solution.

### Sample (Input/Output)
Example 1
```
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
Explanation: Every row, column, and 3x3 box contains digits 1 to 9 exactly once.
```

Example 2
```
Input: a board with only the last cell empty
Output: the same board with the last cell changed to '9'.
Explanation: That row, column, and box allow only 9.
```

### Simple idea
We fill empty cells one by one. Before placing a digit, we check if it is allowed in that row, column, and 3x3 box. If a choice leads to a dead end, we erase it and try another digit. This "try, and undo if wrong" method is called backtracking (trying choices and stepping back when stuck).

### Real-life analogy
Imagine solving a paper Sudoku with pencil. You write a number in an empty box. If later you see it causes a conflict, you erase it and try a different number. You keep going until the whole puzzle is correct.

### Procedure (what to do)
1. **Make three checklists.** For each row, column, and 3x3 box, keep a checklist of which digits are already used. This lets us quickly check if a digit is allowed.
2. **Find all empty cells.** Scan the board once and save the positions of cells with `'.'`.
3. **Pick the next empty cell.** We can pick the empty cell that has the fewest allowed digits first. This finds mistakes early and saves time.
4. **Try allowed digits.** For the chosen cell, try digits 1 to 9. Only try a digit if it is not in the same row, column, or box checklist.
5. **Place and move forward.** Put the digit on the board, mark it in the three checklists, and solve the next empty cell.
6. **Undo if stuck.** If no digit works, put `'.'` back and remove the digit from the three checklists. Then return to the previous cell and try another digit.
7. **Done when no empty cells remain.** If we filled all empty cells, the board is solved.

### Pseudo-code
```text
make used-digit checklists for rows, columns, and boxes
collect all empty cells

function solve(empty_index):
    if no empty cells left:
        return true

    pick the empty cell with fewest allowed digits
    for digit from 1 to 9:
        if digit is allowed in row, column, and box:
            place digit on board
            mark digit in checklists
            if solve(next empty cell):
                return true
            erase digit from board
            unmark digit from checklists

    return false
```

### Step-by-step data changes (example)
Small example for one empty cell at row 0, column 2. Row 0 already has 5,3,7. Column 2 already has 8. Its 3x3 box already has 5,3,6,9,8.

| Step | Current cell | Digit tried | Row/Col/Box allows? | What happened |
|------|--------------|-------------|---------------------|---------------|
| 1 | (0,2) | 1 | Yes | Place '1', move to next empty cell |
| 2 | later cell | - | No digit works | Dead end, come back to (0,2) |
| 3 | (0,2) | 1 | - | Erase '1', remove from checklists |
| 4 | (0,2) | 2 | Yes | Try '2' and continue |
| ... | ... | ... | ... | Keep trying until whole board is valid |

The real solver does this for every empty cell until all are filled correctly.

### Easy way to remember
- **Three checks:** row, column, box. A digit must pass all three.
- **Pencil method:** place a digit, move forward, erase if wrong.
- **Fewest choices first:** solve the hardest empty cell early.
- **Always undo:** every wrong guess must be cleaned up.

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

****  
**File:** [92-expression-add-operators.md](92-expression-add-operators.md)

### Problem
You are given a string of digits, like `"123"`, and a target number, like `6`. You need to put `+`, `-`, or `*` between digits so the final math result equals the target. You can also join digits together to make a bigger number, like `"12"`.

- **Real-life example:** Imagine you have number cards in a fixed order on a table. You can place operator cards between them to make an equation that reaches a target score.
- **What we need to return:** All valid expression strings that evaluate to the target.
- **Input/constraints in plain words:**
  - `num` is a string of digits.
  - `target` is an integer.
  - Use all digits in the same order.
  - Allowed operators are `+`, `-`, `*`.
  - A number cannot start with `0` unless the number is just `"0"`.

### Sample (Input/Output)
Example 1
```
Input:  num = "123", target = 6
Output: ["1+2+3", "1*2*3"]
Explanation: 1+2+3 = 6 and 1*2*3 = 6.
```

Example 2
```
Input:  num = "232", target = 8
Output: ["2+3*2", "2*3+2"]
Explanation: Both evaluate to 8; multiplication happens before addition.
```

Example 3
```
Input:  num = "105", target = 5
Output: ["1*0+5", "10-5"]
Explanation: 1*0+5 = 5 and 10-5 = 5. "05" is not allowed.
```

Example 4
```
Input:  num = "00", target = 0
Output: ["0+0", "0-0", "0*0"]
Explanation: Each single "0" is valid, but "00" as one number is not.
```

### Simple idea
We build the expression from left to right. At each position, we decide how many digits to take for the next number. Then we try adding `+`, `-`, or `*` before it (except for the first number). For multiplication, we remember the last number added/subtracted so we can fix the calculation.

### Real-life analogy
Think of writing a calculator equation one piece at a time. When you add `*2` at the end, it should multiply only the last number, not the whole result so far. So you keep the last piece separate in your mind.

### Procedure (what to do)
1. **Start at position 0.** Pick the first number by taking 1 digit, 2 digits, etc., as long as it does not have a bad leading zero.
2. **Save current result and last piece.** Keep `value` as the total value so far, and `last` as the last term (the last number's effect). For the first number, both are that number.
3. **Try operators for next numbers.** For each next number `x`:
   - `+x`: new value = `value + x`, new last = `x`.
   - `-x`: new value = `value - x`, new last = `-x`.
   - `*x`: remove old last effect and multiply it: new value = `value - last + last * x`, new last = `last * x`.
4. **Stop bad leading zeros.** If a number part starts with `'0'` and has more than one digit, do not extend it further.
5. **Check at the end.** When you have used all digits, if `value == target`, save the expression.

### Pseudo-code
```text
answers = empty list

function dfs(position, expression, value, last):
    if position is at end of num:
        if value == target:
            save expression
        return

    for end from position+1 to end of num:
        part = digits from position to end-1
        if part has leading zero and length > 1:
            break
        number = value of part

        if position == 0:
            dfs(end, part, number, number)
        else:
            dfs(end, expression + "+" + part, value + number, number)
            dfs(end, expression + "-" + part, value - number, -number)
            dfs(end, expression + "*" + part, value - last + last*number, last*number)

start dfs from position 0
```

### Step-by-step data changes (example)
Example: `num = "232"`, `target = 8`

| Step | Expression built | Current value | Last term | What happened |
|------|------------------|---------------|-----------|---------------|
| 1 | `2` | 2 | 2 | First number chosen |
| 2 | `2+3` | 5 | 3 | Added 3 |
| 3 | `2+3*2` | 8 | 6 | Did `5 - 3 + 3*2 = 8`, multiplication fixed |
| 4 | `2+3*2` | 8 | 6 | All digits used and value is 8, save it |

Another valid path gives `2*3+2 = 8`.

### Easy way to remember
- **Build left to right:** choose the next number chunk.
- **Remember `last`:** multiplication needs the last term, not the whole value.
- **Multiply fix:** `value - last + last * x`.
- **Leading zero rule:** `"0"` is okay, `"05"` is not.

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

****  
**File:** [93-partition-to-k-equal-sum-subsets.md](93-partition-to-k-equal-sum-subsets.md)

### Problem
You have a list of positive numbers and a number `k`. You want to split all numbers into `k` groups. Every group must have the same total sum. Each number can be used in only one group.

- **Real-life example:** Imagine you have bags of candies with different counts. You want to give them to `k` kids so every kid gets the same total number of candies, without opening any bag.
- **What we need to return:** `true` if this split is possible, otherwise `false`.
- **Input/constraints in plain words:**
  - `nums` is an array of positive integers.
  - `k` is the number of groups.
  - Use every number exactly once.
  - Typical size is small (like up to 16 numbers), so trying smart choices is possible.

### Sample (Input/Output)
Example 1
```
Input:  nums = [4, 3, 2, 3, 5, 2, 1], k = 4
Output: true
Explanation: Groups (5), (1,4), (2,3), (2,3) all sum to 5.
```

Example 2
```
Input:  nums = [1, 2, 3, 4], k = 3
Output: false
Explanation: Total is 10, which cannot be split equally into 3 groups.
```

Example 3
```
Input:  nums = [1, 1, 1, 1], k = 2
Output: true
Explanation: (1,1) and (1,1) both sum to 2.
```

Example 4
```
Input:  nums = [2, 2, 2, 2, 3, 4, 5], k = 4
Output: false
Explanation: Total is 20, target is 5, but the numbers cannot form four groups of 5.
```

### Simple idea
First, calculate the target sum for each group: `total / k`. Then try to place numbers into `k` buckets (groups) so no bucket goes above target. Place bigger numbers first because they are harder to fit. If a placement fails, undo it and try another bucket.

### Real-life analogy
You have `k` lunch boxes, and each must weigh exactly the same. You start by placing the heaviest items first. If an item does not fit in a box, you try another box. If nothing fits, you move the previous item to a different box.

### Procedure (what to do)
1. **Check basic rules.** Add all numbers. If total is not divisible by `k`, return `false`. Target is `total / k`.
2. **Sort big to small.** Sort numbers in descending order (largest first). If the largest number is bigger than target, return `false`.
3. **Create k buckets.** Keep an array `buckets` with `k` zeros. Each value is the current sum of that bucket.
4. **Place numbers one by one.** For the current number, try putting it into each bucket where `bucket sum + number <= target`.
5. **Skip duplicate bucket states.** If a bucket has the same sum as one you already tried for this number, skip it. It gives the same situation.
6. **Undo and try next.** After adding to a bucket, recurse to place the next number. If it fails, subtract the number back.
7. **Empty bucket shortcut.** If you tried putting a number into an empty bucket and it failed, do not try other empty buckets. Empty buckets are all the same.

### Pseudo-code
```text
total = sum of nums
if total % k != 0: return false
target = total / k
sort nums from big to small
if nums[0] > target: return false

buckets = array of k zeros

function place(index):
    if index == length of nums:
        return true

    value = nums[index]
    tried_sums = empty set
    for each bucket b:
        if buckets[b] + value > target: continue
        if buckets[b] already tried in tried_sums: continue
        remember buckets[b] in tried_sums

        buckets[b] += value
        if place(index + 1): return true
        buckets[b] -= value

        if buckets[b] == 0: break

    return false

return place(0)
```

### Step-by-step data changes (example)
Example: `nums = [4,3,2,3,5,2,1]`, `k = 4`, target = `5`. Sorted: `[5,4,3,3,2,2,1]`

| Step | Number to place | Buckets before | Choice | Buckets after | What happened |
|------|-----------------|----------------|--------|---------------|---------------|
| 1 | 5 | [0,0,0,0] | Bucket 1 | [5,0,0,0] | 5 fills bucket 1 exactly |
| 2 | 4 | [5,0,0,0] | Bucket 2 | [5,4,0,0] | 4 goes to empty bucket |
| 3 | 3 | [5,4,0,0] | Bucket 3 | [5,4,3,0] | 3 goes to next bucket |
| 4 | 3 | [5,4,3,0] | Bucket 3 too full, Bucket 4 | [5,4,3,3] | 3 fits in bucket 4 |
| 5 | 2 | [5,4,3,3] | Bucket 2 | [5,6,3,3] impossible, try Bucket 3 | 2 makes bucket 3 become 5 |
| 6 | 2,1 | ... | ... | [5,5,5,5] | All buckets reach target |

### Easy way to remember
- **Target first:** total must divide evenly by `k`.
- **Big numbers first:** hard items first reduces wasted tries.
- **Buckets are lunch boxes:** never overfill a box.
- **Undo on failure:** add, try, remove.
- **Empty buckets are identical:** do not repeat the same failed empty-bucket test.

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

**Single Number II:**  
**File:** [94-single-number-ii-iii.md](94-single-number-ii-iii.md)

### Problem
This note covers two similar problems where most numbers repeat, and a few appear only once.

- **Single Number II:** Every number appears exactly 3 times, except one number that appears once. Find that number.
- **Single Number III:** Every number appears exactly 2 times, except two numbers that appear once. Find those two numbers.

- **Real-life example:** Imagine checking attendance slips. Most names appear in piles of 2 or 3 copies, but one or two names appear only once. You need to find the rare names.
- **What we need to return:** One number for II, or two numbers for III.
- **Input/constraints in plain words:**
  - Input is an integer array.
  - Values can be negative.
  - We want a fast solution with very little extra memory (no big hash map for the optimal answer).

### Sample (Input/Output)
Single Number II:

```
Input:  nums = [2, 2, 3, 2]
Output: 3
Explanation: 2 appears three times and 3 appears once.
```

```
Input:  nums = [0, 1, 0, 1, 0, 1, 99]
Output: 99
Explanation: 0 and 1 appear three times, 99 appears once.
```

Single Number III:

```
Input:  nums = [1, 2, 1, 3, 2, 5]
Output: [3, 5]
Explanation: 1 and 2 appear twice; 3 and 5 appear once.
```

```
Input:  nums = [0, 1]
Output: [0, 1]
Explanation: Both numbers are unique.
```

### Simple idea
We look at numbers in binary form (the 0/1 bit form inside the computer). 

- For **Single Number II**, bits from numbers appearing 3 times come in groups of 3. The leftover bit belongs to the unique number.
- For **Single Number III**, XOR (a bit operation where same bits cancel: 1^1=0, 0^0=0, 1^0=1) cancels pairs. The remaining XOR tells us where the two unique numbers differ, so we can split them into two groups.

### Real-life analogy
- **II:** Imagine counting votes for each switch position. If three people flip the same switch pattern three times, it balances out. The odd one out leaves a trace.
- **III:** Imagine two different rare coins mixed in pairs of identical coins. If you sort coins by one visible difference, the two rare coins will land in different piles.

### Procedure (what to do)
#

### Pseudo-code
```text
Single Number II:
answer = 0
for bit from 0 to 31:
    count = how many numbers have this bit set
    if count % 3 == 1:
        set this bit in answer
return answer as signed 32-bit number

Single Number III:
xorAll = XOR of all numbers
diff = lowest set bit of xorAll
a = 0, b = 0
for each number:
    if number has diff bit set:
        a = a XOR number
    else:
        b = b XOR number
return [a, b]
```

### Step-by-step data changes (example)
**Single Number II:** `nums = [2,2,3,2]`

| Bit position | Values with bit set | Count | Count % 3 | What happened |
|--------------|---------------------|-------|-----------|---------------|
| 0 | 3 | 1 | 1 | Unique number has bit 0 set |
| 1 | 2,2,2 | 3 | 0 | Comes from repeated 2s, cancels |
| others | none | 0 | 0 | No effect |

Answer has only bit 0 set = `1` in decimal? Wait, bit 0 gives value 1, but 3 is `11` in binary (bits 0 and 1). Bit 0 count is 1 (from 3), bit 1 count is 3 (from 2,2,2). So answer = bit 0 set = 1? Let's check carefully: 3 is binary 11, so bit 0 and bit 1 are set. 2 is binary 10, bit 1 set. Counts: bit0 = 1 (only 3), bit1 = 4? 2 has bit1, 2 has bit1, 3 has bit1, 2 has bit1 = 4. 4%3=1. So bits 0 and 1 set => 3. Correct.

**Single Number III:** `nums = [1,2,1,3,2,5]`

| Step | Operation | Result | What happened |
|------|-----------|--------|---------------|
| 1 | XOR all | `1^2^1^3^2^5 = 6` (110) | Pairs cancel, left with 3^5 |
| 2 | Lowest set bit of 6 | `2` (010) | Bit 1 is where 3 and 5 differ |
| 3 | Split by bit 1 | Group A: 2,3,2; Group B: 1,1,5 | Unique numbers separated |
| 4 | XOR each group | A gives 3, B gives 5 | Pairs cancel inside groups |

### Easy way to remember
- **II:** Count each bit, take `% 3`. The leftover is the unique number.
- **III:** XOR all to get `a^b`, find a different bit, split into two groups.
- **XOR cancels pairs:** same number twice becomes 0.
- **Lowest set bit:** `x & -x` gives one useful difference bit.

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

****  
**File:** [95-kth-permutation-sequence.md](95-kth-permutation-sequence.md)

### Problem
You have numbers `1, 2, ..., n`. You can arrange them in different orders. If you list all possible orders in dictionary order (smallest-looking order first, like words in a dictionary), you need to return the `k`-th one.

- **Real-life example:** Imagine arranging 3 books labeled 1,2,3 on a shelf. All possible shelf orders sorted are: 123, 132, 213, 231, 312, 321. The 3rd order is 213.
- **What we need to return:** The `k`-th permutation as a string.
- **Input/constraints in plain words:**
  - `n` is between 1 and 9.
  - `k` is between 1 and `n!` (`n!` means n factorial: 1*2*...*n).
  - The answer is always unique.

### Sample (Input/Output)
### Example 1
```text
Input: n = 3, k = 3
Output: "213"
```
Explanation: All permutations in order are `123, 132, 213, 231, 312, 321`. The 3rd is `213`.

### Example 2
```text
Input: n = 4, k = 9
Output: "2314"
```
Explanation: Counting in sorted order, the 9th permutation of `1..4` is `2314`.

### Example 3
```text
Input: n = 3, k = 1
Output: "123"
```
Explanation: The first permutation in sorted order is always the numbers in increasing order.

### Simple idea
Think of permutations as blocks. If you fix the first number, the remaining `n-1` numbers can be arranged in `(n-1)!` ways. So each choice of first number creates a block of size `(n-1)!`. We find which block contains `k`, pick that number, then repeat for the next position.

### Real-life analogy
Imagine a phone book split into equal sections. Instead of reading every name from page 1, you first find which section contains the name you want, then which page inside that section, and so on.

### Procedure (what to do)
1. **Make a list of available numbers.** Start with `[1, 2, ..., n]`.
2. **Convert k to 0-based.** Do `k = k - 1` because counting from 0 makes the math easier.
3. **Know the block size.** For the first position, block size is `(n-1)!`. That means each fixed first number covers `(n-1)!` permutations.
4. **Pick the index.** `index = k / blockSize` tells which available number to pick. Add that number to answer and remove it from available list.
5. **Reduce k.** `k = k % blockSize` gives the position inside the chosen block.
6. **Repeat.** Update block size for remaining positions and repeat until all numbers are used.

### Pseudo-code
```text
numbers = [1, 2, ..., n]
k = k - 1
fact = (n-1)!
answer = ""

for remaining from n-1 down to 0:
    index = k / fact
    answer += numbers[index]
    remove numbers[index]
    if remaining > 0:
        k = k % fact
        fact = fact / remaining

return answer
```

### Step-by-step data changes (example)
Example: `n = 3, k = 3`

| Step | Available numbers | Block size `(remaining-1)!` | k (0-based before step) | index = k / block | Picked number | k after `% block` |
|------|-------------------|-----------------------------:|------------------------:|------------------:|--------------:|------------------:|
| 1 | [1,2,3] | 2 | 2 | 1 | 2 | 0 |
| 2 | [1,3] | 1 | 0 | 0 | 1 | 0 |
| 3 | [3] | 1 | 0 | 0 | 3 | 0 |

Result: `"213"`.

### Easy way to remember
- **Block thinking:** first choice splits permutations into equal blocks.
- **Divide and mod:** divide to pick block, mod to move inside block.
- **Remove used number:** each number can be used only once.
- **0-based k:** avoids off-by-one mistakes.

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

****  
**File:** [96-ncr-mod-p.md](96-ncr-mod-p.md)

### Problem
You are given `n`, `r`, and a prime number `p`. `nCr` means: how many ways can you choose `r` items from `n` items when order does not matter. The formula is `nCr = n! / (r! * (n-r)!)`.

Because `nCr` can become very huge, we return the answer modulo `p` (the remainder after dividing by `p`).

- **Real-life example:** You have 5 different fruits and want to choose 2 for a snack. The number of choices is 5C2 = 10. If numbers were huge, we would report only the remainder after dividing by `p`.
- **What we need to return:** `nCr mod p`.
- **Input/constraints in plain words:**
  - `0 <= r <= n`.
  - `p` is a prime number (like 10^9+7).
  - Normal division does not work directly with modulo, so we need a special trick.

### Sample (Input/Output)
### Example 1
```text
Input: n = 5, r = 2, p = 1000000007
Output: 10
```
Explanation: `5C2 = 10`, and `10 mod (10^9+7) = 10`.

### Example 2
```text
Input: n = 10, r = 3, p = 13
Output: 3
```
Explanation: `10C3 = 120`. `120 mod 13 = 3`.

### Example 3
```text
Input: n = 1000, r = 500, p = 1000000007
Output: 159835829
```
Explanation: The real `nCr` is huge, but modulo `p` keeps the answer in integer range.

### Simple idea
In normal math, dividing by `x` is same as multiplying by `1/x`. In modulo math, we multiply by a special number called the modular inverse (a number that acts like "1/x" under modulo). When `p` is prime, Fermat's Little Theorem gives us that inverse.

### Real-life analogy
Imagine you are in a clock arithmetic world (like hours on a clock). Division is not obvious there. But if you can find a "reverse multiplier" that undoes multiplication, you can divide by multiplying with that reverse number.

### Procedure (what to do)
1. **Understand modular inverse.** The inverse of `x` mod `p` is a number `inv(x)` such that `x * inv(x) % p == 1`.
2. **Use Fermat's Little Theorem.** If `p` is prime and `x` is not divisible by `p`, then `x^(p-2) % p` is the inverse of `x`.
3. **Precompute factorials.** Build `fact[i] = i! % p` for all `i` from 0 to `n`.
4. **Precompute inverse factorials.** Compute inverse of `fact[n]` using power `p-2`. Then fill backwards: `invFact[i-1] = invFact[i] * i % p`.
5. **Answer query.** `nCr % p = fact[n] * invFact[r] % p * invFact[n-r] % p`.

### Pseudo-code
```text
function modPow(base, exp, mod):
    result = 1
    while exp > 0:
        if exp is odd: result = result * base % mod
        base = base * base % mod
        exp = exp / 2
    return result

build fact array where fact[i] = i! % p
invFact[n] = modPow(fact[n], p-2, p)
for i from n down to 1:
    invFact[i-1] = invFact[i] * i % p

nCr = fact[n] * invFact[r] % p * invFact[n-r] % p
```

### Step-by-step data changes (example)
Example: `n = 5, r = 2, p = 13` (small prime for clarity)

| Step | Value | What happened |
|------|-------|---------------|
| 1 | `fact[5] = 120 % 13 = 3` | 5! mod 13 |
| 2 | `fact[2] = 2 % 13 = 2` | 2! mod 13 |
| 3 | `fact[3] = 6 % 13 = 6` | 3! mod 13 |
| 4 | `inv(fact[2]) = inv(2) mod 13 = 7` | because 2*7=14, 14%13=1 |
| 5 | `inv(fact[3]) = inv(6) mod 13 = 11` | because 6*11=66, 66%13=1 |
| 6 | `ans = 3 * 7 % 13 * 11 % 13 = 3` | same as 120%13 = 3 |

### Easy way to remember
- **No normal division in modulo:** divide by multiplying with inverse.
- **Prime trick:** inverse of `x` is `x^(p-2) mod p` when `p` is prime.
- **Factorials once:** precompute `fact` and `invFact` arrays.
- **Query is just multiplication:** three array values and two mods.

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

****  
**File:** [97-count-primes-segmented-sieve.md](97-count-primes-segmented-sieve.md)

### Problem
We have two related tasks:

1. **Count Primes:** Given `n`, count how many prime numbers are strictly less than `n`. A prime number is a number greater than 1 that can be divided only by 1 and itself.
2. **Segmented Sieve:** Count primes in a range `[L, R)` when `R` can be big but the range width is manageable.

- **Real-life example:** Imagine you have a row of numbered lockers from 0 to n-1. You want to mark lockers whose numbers are "special" (prime). Instead of checking each locker against every possible divider, you cross out all lockers that are multiples of 2, then multiples of 3, etc.
- **What we need to return:** The count of primes.
- **Input/constraints in plain words:**
  - For count primes: integer `n`.
  - For segmented sieve: integers `L` and `R`, range is `[L, R)` (includes L, excludes R).
  - We want an efficient way, not checking each number one by one slowly.

### Sample (Input/Output)
Example 1
```
Input: n = 10
Output: 4
Explanation: Primes below 10 are 2, 3, 5, 7.
```

Example 2
```
Input: n = 2
Output: 0
Explanation: No prime is strictly less than 2.
```

Example 3
```
Input: n = 100
Output: 25
Explanation: There are 25 primes from 2 up to 97.
```

Example 4 (segmented)
```
Input: L = 10, R = 20
Output: 4
Explanation: Primes in [10, 20) are 11, 13, 17, 19.
```

### Simple idea
Use the Sieve of Eratosthenes (a famous crossing-out method). Start assuming all numbers are prime. Then for each prime `p`, cross out its multiples: `p*p, p*p+p, ...` because they cannot be prime. What remains un-crossed are primes.

For a large range, do not make a huge array. First find small primes up to `sqrt(R)`, then use them to cross out non-primes only inside the `[L, R)` window.

### Real-life analogy
Imagine a list of students numbered 2 to 100. You ask student 2 to tap every 2nd student (4,6,8...) as "not prime captain". Then student 3 taps 9,12,15... Students already tapped are skipped. The untouched ones are prime captains.

### Procedure (what to do)
#

### Pseudo-code
```text
simple sieve up to n:
    isPrime[0..n-1] = true
    isPrime[0] = isPrime[1] = false
    for p from 2 while p*p < n:
        if isPrime[p]:
            mark p*p, p*p+p, ... as false
    return count of true

segmented sieve [L, R):
    basePrimes = simple sieve up to sqrt(R-1)
    window[0..R-L-1] = true
    for each p in basePrimes:
        start = max(p*p, first multiple of p >= L)
        mark start, start+p, ... in window as false
    return count of true in window (excluding 0,1)
```

### Step-by-step data changes (example)
Simple sieve for `n = 10`:

| Step | p | Action | Numbers still marked prime |
|------|---|--------|----------------------------|
| 1 | - | Start, mark 0,1 as not prime | 2,3,4,5,6,7,8,9 |
| 2 | 2 | Cross out 4,6,8 | 2,3,5,7,9 |
| 3 | 3 | Cross out 9 (3*3) | 2,3,5,7 |
| 4 | 4 | 4*4 >= 10, stop | 2,3,5,7 |

Count = 4.

### Easy way to remember
- **Cross out multiples:** primes survive, multiples do not.
- **Start at p*p:** earlier multiples already handled.
- **Segmented = small window:** use small primes to filter a big range.
- **`max(p*p, ceil(L/p)*p)`:** start at the right place inside the range.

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

****  
**File:** [98-reverse-nodes-in-k-group.md](98-reverse-nodes-in-k-group.md)

### Problem
You are given a linked list (a chain of nodes where each node points to the next) and a number `k`. Reverse the nodes in groups of `k`. If the last group has fewer than `k` nodes, leave it as it is.

- **Real-life example:** Imagine people standing in a line wearing number cards. You ask every group of 3 people to turn around as a group, but if the last group has only 1 or 2 people, they stay in place.
- **What we need to return:** The new head (first node) of the changed list.
- **Input/constraints in plain words:**
  - `head` is the first node of a singly linked list.
  - `k >= 1`.
  - You should change links (pointers), not just copy values.
  - The list can have up to 5000 nodes.

### Sample (Input/Output)
Example 1
```
Input: head = [1,2,3,4,5], k = 2
Output: [2,1,4,3,5]
Explanation: Two groups of two are reversed; leftover 5 stays.
```

Example 2
```
Input: head = [1,2,3,4,5], k = 3
Output: [3,2,1,4,5]
Explanation: First three reverse; last two stay because only 2 nodes remain.
```

Example 3
```
Input: head = [1,2,3,4,5], k = 1
Output: [1,2,3,4,5]
Explanation: Group of 1 means no change.
```

Example 4
```
Input: head = [1,2,3,4,5], k = 5
Output: [5,4,3,2,1]
Explanation: Whole list is one group.
```

### Simple idea
Process the list one group at a time. For each group, first check if k nodes exist. If yes, reverse those k links. Then connect the previous part to the new group front, and connect the new group end to the next part. Repeat.

### Real-life analogy
Think of a train with linked coaches. To reverse 3 coaches, you detach that block, flip the connections inside the block, then reconnect the front of the block to the previous coach and the back of the block to the next coach.

### Procedure (what to do)
1. **Use a dummy node.** Create a fake node before head. This makes head changes easy.
2. **Find the k-th node.** From the node before the group, walk k steps. If you cannot, stop; remaining group is smaller than k.
3. **Save important pointers.** Remember the node after the k-th node (`groupNext`) because the reversed group should finally point to it.
4. **Reverse k links.** Use the normal linked-list reverse loop, but stop when you reach `groupNext`.
5. **Reconnect.** The old first node of the group becomes the new tail. The old k-th node becomes the new head of this group. Connect `groupPrev.next` to k-th node.
6. **Move forward.** Set `groupPrev` to the new tail and repeat.

### Pseudo-code
```text
dummy.next = head
groupPrev = dummy

while true:
    kth = find kth node after groupPrev
    if kth does not exist: break

    groupNext = kth.next
    prev = groupNext
    curr = groupPrev.next

    while curr != groupNext:
        nextNode = curr.next
        curr.next = prev
        prev = curr
        curr = nextNode

    newTail = groupPrev.next
    groupPrev.next = kth
    groupPrev = newTail

return dummy.next
```

### Step-by-step data changes (example)
Example: `[1,2,3,4,5], k=2`

| Step | Group checked | Before group links | After reversing group | Whole list now | What happened |
|------|---------------|--------------------|-----------------------|----------------|---------------|
| 1 | 1,2 | 1->2->3 | 2->1->3 | 2,1,3,4,5 | Reversed first pair |
| 2 | 3,4 | 3->4->5 | 4->3->5 | 2,1,4,3,5 | Reversed second pair |
| 3 | 5 only | 5->null | no change | 2,1,4,3,5 | Only 1 node left, stop |

### Easy way to remember
- **Dummy node:** handles head change easily.
- **Check k first:** never reverse an incomplete group.
- **Reverse then reconnect:** reverse links inside, then stitch ends.
- **Old first becomes tail:** after reversal, the group's first node moves to the end.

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

****  
**File:** [99-lru-cache.md](99-lru-cache.md)

### Problem
Design a small memory storage called a cache with a fixed capacity. It should support two operations:

- `get(key)`: return the value if key exists, otherwise return `-1`.
- `put(key, value)`: insert or update the key. If the cache is full, remove the least recently used item first.

"Least recently used" (LRU) means the item that has not been used for the longest time.

- **Real-life example:** Think of your desk having space for only 2 books. When you read a book, you put it on top. If desk is full and you bring a new book, you remove the book that has been untouched for the longest time.
- **What we need to return:** A working data structure/class with `get` and `put` in O(1) average time.
- **Input/constraints in plain words:**
  - `capacity` is how many keys cache can hold.
  - `get` and `put` are called many times.
  - Both operations should be very fast (O(1) average).

### Sample (Input/Output)
Example 1
```
Input: capacity = 2
operations: put(1,1), put(2,2), get(1), put(3,3), get(2), put(4,4), get(1), get(3), get(4)
Output: 1, -1, -1, 3, 4
Explanation:
get(1) returns 1 and makes key 1 most recent.
put(3,3) evicts key 2 because key 2 is least recent.
get(2) returns -1.
put(4,4) evicts key 1.
get(1) returns -1, get(3) returns 3, get(4) returns 4.
```

Example 2
```
Input: capacity = 1
operations: put(2,1), put(2,2), get(2), put(3,3), get(2), get(3)
Output: 2, -1, 3
Explanation: Updating key 2 keeps one entry; put(3) evicts key 2.
```

### Simple idea
Use two things together:
- A **hash map** (key -> node) for instant access by key.
- A **doubly linked list** (each node has prev and next) to keep usage order. Front is most recently used, back is least recently used.

The hash map tells us where the node is. The doubly linked list lets us remove and move a node in O(1).

### Real-life analogy
Think of a playlist where the most recently played song moves to the top. You also keep a notebook index that tells you exactly where each song is in the playlist. So you can find a song quickly and move it to top quickly.

### Procedure (what to do)
1. **Create head and tail dummy nodes.** They mark the front and back ends. Real nodes sit between them.
2. **`get(key)`:** If key is not in map, return -1. If found, move that node to front (most recent) and return its value.
3. **`put(key, value)` when key exists:** Update value, move node to front.
4. **`put(key, value)` when key is new:** If cache is full, remove the node just before tail (least recent) from both list and map. Then create a new node, add to front, and store in map.
5. **Helper operations:** `removeNode(node)` and `addFront(node)` only change a few pointers, so they are O(1).

### Pseudo-code
```text
get(key):
    if key not in map: return -1
    node = map[key]
    remove node from list
    add node to front
    return node.value

put(key, value):
    if key in map:
        update node value
        move node to front
        return
    if cache is full:
        lru = node before tail
        remove lru from list and map
    create new node
    add node to front
    add key to map
```

### Step-by-step data changes (example)
Capacity = 2

| Step | Operation | Cache order (most recent -> least recent) | Map keys | Output | What happened |
|------|-----------|--------------------------------------------|----------|--------|---------------|
| 1 | `put(1,1)` | [1] | {1} | - | Added 1 |
| 2 | `put(2,2)` | [2,1] | {1,2} | - | Added 2 at front |
| 3 | `get(1)` | [1,2] | {1,2} | 1 | Used 1, moved to front |
| 4 | `put(3,3)` | [3,1] | {1,3} | - | Full, removed least recent key 2, added 3 |
| 5 | `get(2)` | [3,1] | {1,3} | -1 | Key 2 not found |
| 6 | `put(4,4)` | [4,3] | {3,4} | - | Full, removed key 1, added 4 |

### Easy way to remember
- **Map for find, list for order.** Map gives O(1) access; list gives O(1) move/remove.
- **Front = recent, back = old.** Most recently used goes to front.
- **Evict from back.** When full, remove tail's previous node.
- **Every use moves to front.** Both successful `get` and `put` count as use.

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

