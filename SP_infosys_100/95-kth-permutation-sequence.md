# 95. Kth Permutation Sequence

**Difficulty:** Hard | **Pattern:** Math / Factorial number system | **One-line idea:** Build the answer digit by digit by deciding which unused number goes at each position using factorial counts.

## 1. Problem (simple words)
You are given two integers `n` and `k`.
- The numbers `1, 2, ..., n` can be arranged in many different orders. Each order is a permutation.
- If we list all permutations in sorted (lexicographic, dictionary) order, we get a sequence.

Return the `k`-th permutation in that list as a string.

Constraints:
- `1 <= n <= 9`
- `1 <= k <= n!`
- The answer is unique.

## 2. Sample Input / Output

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

## 3. Brute Force Idea
Generate all permutations in sorted order, then return the `k`-th one.
- We can use backtracking or a standard library permutation function.
- There are `n!` permutations, and each has length `n`.

Time: `O(n * n!)` in total. Space: `O(n)` extra if we stop at `k`, or more if we store all.
This is too much work conceptually for larger factorial thinking, but for `n <= 9` it still passes. The optimal method avoids generating all permutations.

## 4. Optimal Approach (step by step)
**Pattern:** Factorial number system (also called factoradic / combinadic counting).

### Intuition
If we fix the first digit, the remaining `n-1` digits can form `(n-1)!` permutations.
So the first digit tells us which block of size `(n-1)!` contains the answer.

We repeat this for every position:
- count how many complete blocks fit before `k`
- pick that unused number
- remove it from available numbers
- reduce `k` to the position inside that block

### Why it works
Permutations are grouped by first digit in sorted order. Each group has the same size `(n-1)!`. Choosing the group is the same as dividing `k-1` by `(n-1)!`. Repeating gives the exact permutation without generating others.

### Convert k to 0-based
Use `k = k - 1` so indexing is easier: block index = `k / fact`, remainder = `k % fact`.

### Dry run (n = 3, k = 3)
Available numbers: `[1,2,3]`, `k = 2` (0-based), `fact = 2! = 2`.

| Step | fact = (remaining-1)! | index = k / fact | pick | remaining nums | k = k % fact |
|---|---:|---:|---:|---|---:|
| 1 | 2 | 1 | 2 | [1,3] | 0 |
| 2 | 1 | 0 | 1 | [3] | 0 |
| 3 | 1 | 0 | 3 | [] | 0 |

Answer: `"213"`.

### Pseudo-code
```text
nums = [1..n]
k = k - 1
fact = (n-1)!
ans = []
for i from n-1 down to 0:
    idx = k / fact
    ans.append(nums.remove(idx))
    if i > 0:
        k = k % fact
        fact = fact / i
return join(ans)
```

## 5. C++ Code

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

## 6. Complexity

| Measure | Value | Reason |
|---|---:|---|
| Time | `O(n^2)` | For each of `n` positions we pick and erase from a vector; erase by index is `O(n)`. |
| Space | `O(n)` | The numbers list and answer string store `n` items. |

## 7. Edge Cases & Common Mistakes
- **Forgetting 0-based conversion:** use `k-1`; otherwise you pick one block too far.
- **Wrong factorial update:** after choosing a position, use factorial of remaining count.
- **Off-by-one in loop:** you must place exactly `n` digits.
- **Using erase index carefully:** erasing the chosen element is required so it is not reused.
- **n = 1:** answer should be `"1"`.
- **k = 1:** should return the sorted sequence `123...n`.
- **k = n!:** should return the reverse sequence `n...321`.

## 8. Pattern Family / Variations (important - cover many similar questions)
- **Next Permutation** - given one permutation, find the next lexicographic one - find pivot, swap with next greater from right, reverse suffix.
- **Previous Permutation** - reverse direction of next permutation - find pivot, swap with next smaller from right, reverse suffix.
- **Permutation Rank (reverse problem)** - given a permutation, find its `k` - for each position count how many unused smaller numbers appear, add `count * (remaining-1)!`.
- **Permutations of array with duplicates** - generate unique permutations - sort and skip used duplicates in backtracking.
- **Kth Permutation of a string with duplicates** - like this problem but characters may repeat - divide by factorial of duplicate counts in each block.
- **Factorial Number System conversion** - represent a number in factoradic - same block-count idea, useful for permutation indexing.
- **Kth Smallest in Lexicographic Order of numbers 1..n** - different object, similar lex order counting - walk a prefix tree by counting how many numbers start with prefix.
- **Gray Code / kth bit pattern** - kth sequence in another ordering - use bit formula instead of factorial blocks.
- **Derangement count / kth derangement** - permutations where no element stays in place - counting changes, often DP/combinatorics.
- **Josephus / kth removal** - repeated kth elimination - order statistic tree or math recurrence, another "kth in sequence" pattern.

## 9. Quick Revision Notes
- Convert `k` to 0-based first: `k -= 1`.
- Block size at first step is `(n-1)!`.
- `index = k / fact`, pick `nums[index]`, then `k %= fact`.
- Removing the picked number is important because permutations use each number once.
- Reverse problem: permutation rank uses the same factorial blocks.

## 10. Interview Tips
- Start by saying brute force is `n!`; then explain factorial blocks to avoid generating all permutations.
- Do the `n=3,k=3` dry run on paper; it makes the index math clear.
- Mention the 0-based conversion; interviewers often check off-by-one handling.
- Time budget: 5 minutes for idea and dry run, 10 minutes for clean code.
