# 84. Maximum XOR of Two Numbers (Trie)

**Difficulty:** Medium | **Pattern:** Bit Trie (Binary Trie) | **One-line idea:** Insert binary forms in a Trie and for each number greedily pick opposite bit to maximize XOR.

## 1. Problem (simple words)

You are given an array of non-negative integers `nums`. Pick two numbers `a` and `b` and compute `a XOR b`.
Return the maximum XOR value you can get.

Input: integer array, `n` up to `10^5`, values up to `2^31-1`.
Output: maximum XOR integer.

## 2. Sample Input / Output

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

## 3. Brute Force Idea

Try every pair `(i, j)` and compute XOR. Keep maximum.

Time O(n^2), space O(1). With `n=10^5`, O(n^2) is too slow.

## 4. Optimal Approach (step by step)

Pattern: **Bit Trie (Trie over bits)**.

Intuition:
- XOR is 1 when bits are different. To maximize XOR, we want different bits at highest positions.
- For a number, check bits from most significant to least significant.
- Store previous numbers in a Trie by bits. For each bit, try to go to opposite branch first.

### Bit Trie structure
Each node has two children: bit 0 and bit 1.
Insert number: for bit from 31 down to 0, follow/create that bit.
Query number: for each bit, if opposite bit exists, take it and add that bit value to answer; else take same bit.

Dry run sample 2, numbers `[1,2,3,4]` (3-bit view):
- 1=`001`,2=`010`,3=`011`,4=`100`.
- Query 4=`100`: best opposite path gives 3=`011`, XOR=`111`=7.

Pseudo-code:
```text
trie = empty
ans = 0
for num in nums:
    ans = max(ans, query(trie,num))
    insert(trie,num)
```

## 5. C++ Code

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

## 6. Complexity

| Measure | Value | Reason |
|---------|-------|--------|
| Time | O(n * B) | For each number, insert/query walks `B` bits (`B<=32`). |
| Space | O(n * B) | Trie nodes for inserted bits in worst case. |

## 7. Edge Cases & Common Mistakes

- Less than 2 numbers: answer is 0.
- All numbers same: answer is 0.
- Querying before inserting any number: handle first element.
- Bit order must be high to low.
- Not using fixed max bit for all numbers can give inconsistent paths.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Maximum XOR With Element From Array (queries with limit)** - online queries with `x <= m` - sort nums/queries + insert allowed nums in Trie.
- **Maximum XOR of Two Numbers in Two Arrays** - pick one from each array - insert one array, query other.
- **Count pairs with XOR in range** - harder - bit Trie with counts.
- **Find maximum subarray XOR** - subarray XOR - prefix XOR + bit Trie.
- **Minimum XOR pair** - reverse objective - Trie query prefers same bit when possible.
- **Total XOR of all pairings** - different - bit counting math, not Trie.
- **Kth largest XOR pair** - harder - Trie/heap techniques.
- **XOR queries on tree/path** - tree variant - persistent Trie or DFS prefix XOR.
- **Maximum AND pair** - different bit operation - greedy by setting bits, not XOR Trie.

## 9. Quick Revision Notes

- XOR wants opposite bits at high positions.
- Bit Trie: insert bits 31..0, query tries opposite first.
- Insert before or after query consistently; avoid empty query.
- Works because highest bit decisions dominate.

## 10. Interview Tips

- Explain greedy bit choice from most significant bit.
- Mention O(n^2) brute force and why not enough.
- Keep Trie simple with `zero/one` children.
- Time budget: 3 min idea, 7 min code, 2 min complexity.
