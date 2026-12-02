# 95. Kth Permutation Sequence

## 1. Problem (simple words)

You have numbers `1, 2, ..., n`. You can arrange them in different orders. If you list all possible orders in dictionary order (smallest-looking order first, like words in a dictionary), you need to return the `k`-th one.

- **Real-life example:** Imagine arranging 3 books labeled 1,2,3 on a shelf. All possible shelf orders sorted are: 123, 132, 213, 231, 312, 321. The 3rd order is 213.
- **What we need to return:** The `k`-th permutation as a string.
- **Input/constraints in plain words:**
  - `n` is between 1 and 9.
  - `k` is between 1 and `n!` (`n!` means n factorial: 1*2*...*n).
  - The answer is always unique.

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

Generate all permutations in sorted order and pick the `k`-th one. For small `n` (up to 9) this can pass, but it does extra work because it creates many permutations we do not need. We can jump directly to the answer using math.

## 4. Optimal Approach (step by step)

### The simple idea

Think of permutations as blocks. If you fix the first number, the remaining `n-1` numbers can be arranged in `(n-1)!` ways. So each choice of first number creates a block of size `(n-1)!`. We find which block contains `k`, pick that number, then repeat for the next position.

### Real-life analogy

Imagine a phone book split into equal sections. Instead of reading every name from page 1, you first find which section contains the name you want, then which page inside that section, and so on.

### Step-by-step procedure

1. **Make a list of available numbers.** Start with `[1, 2, ..., n]`.
2. **Convert k to 0-based.** Do `k = k - 1` because counting from 0 makes the math easier.
3. **Know the block size.** For the first position, block size is `(n-1)!`. That means each fixed first number covers `(n-1)!` permutations.
4. **Pick the index.** `index = k / blockSize` tells which available number to pick. Add that number to answer and remove it from available list.
5. **Reduce k.** `k = k % blockSize` gives the position inside the chosen block.
6. **Repeat.** Update block size for remaining positions and repeat until all numbers are used.

### Small example: see data change

Example: `n = 3, k = 3`

| Step | Available numbers | Block size `(remaining-1)!` | k (0-based before step) | index = k / block | Picked number | k after `% block` |
|------|-------------------|-----------------------------:|------------------------:|------------------:|--------------:|------------------:|
| 1 | [1,2,3] | 2 | 2 | 1 | 2 | 0 |
| 2 | [1,3] | 1 | 0 | 0 | 1 | 0 |
| 3 | [3] | 1 | 0 | 0 | 3 | 0 |

Result: `"213"`.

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

### Why this is easy to remember

- **Block thinking:** first choice splits permutations into equal blocks.
- **Divide and mod:** divide to pick block, mod to move inside block.
- **Remove used number:** each number can be used only once.
- **0-based k:** avoids off-by-one mistakes.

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

| Measure | Value | Simple reason |
|---------|-------|---------------|
| Time | O(n^2) | We pick n positions, and removing from a list/array can take O(n) each time. |
| Space | O(n) | We store available numbers and the answer. |

## 7. Edge Cases & Common Mistakes

- **Forgetting `k-1`:** Not converting to 0-based gives the wrong block.
- **Wrong factorial:** Use factorial of how many numbers are left after current position.
- **Not removing picked number:** A number cannot be reused.
- **k = 1:** Should return `123...n`.
- **k = n!:** Should return `n...321`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Next Permutation** - given one permutation, find the next lexicographic one - find pivot, swap, reverse suffix.
- **Previous Permutation** - reverse direction of next permutation - similar pivot and reverse logic.
- **Permutation Rank (reverse problem)** - given a permutation, find its `k` - count smaller unused numbers and add factorial blocks.
- **Permutations with duplicates** - generate unique permutations - sort and skip duplicates.
- **Kth permutation of string with duplicates** - characters may repeat - divide by factorial of duplicate counts.
- **Factorial Number System conversion** - represent a number in factoradic - same block-count idea.
- **Kth Smallest in Lexicographic Order** - different object, similar counting - walk by counting how many items start with a prefix.
- **Kth bit pattern / Gray Code** - another ordering - use bit formula instead of factorial blocks.

## 9. Quick Revision Notes

- Convert `k` to 0-based: `k -= 1`.
- Block size is `(remaining-1)!`.
- `index = k / fact`, pick it, then `k %= fact`.
- Remove picked number from available list.
- This is "jump directly" instead of generating all permutations.

## 10. Interview Tips

- Start by saying brute force generates all `n!` permutations.
- Draw the `n=3, k=3` table; it makes the math obvious.
- Mention 0-based indexing clearly.
- Say the time is O(n^2) because of erase; can be improved with advanced data structures, but O(n^2) is fine for n<=9.
