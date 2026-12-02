# 84. Maximum XOR of Two Numbers (Trie)

**Difficulty:** Medium | **Pattern:** Bit Trie (Binary Trie) | **One-line idea:** Store numbers as bits and, for each number, try to pick the opposite bit at every high position.

## 1. Problem (simple words)

We are given a list of numbers. We can pick any two numbers and compute XOR (a bit operation: same bits give 0, different bits give 1). We want the biggest possible XOR result.

**Real-life example:** Imagine two switches for each bit position: ON or OFF. XOR gives a point when switches are different. To get maximum points, you want differences at the most important positions first.

**What we need to return:** The maximum XOR value from any pair in the array.

**Input/constraints in plain words:**
- Input is an array `nums` of non-negative integers.
- Array can have up to `10^5` numbers.
- Values can be up to `2^31 - 1`.
- Checking all pairs is too slow.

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

Try every pair of numbers and compute their XOR. Keep the biggest one. This is easy, but with `10^5` numbers there are too many pairs, so it will be too slow.

## 4. Optimal Approach (step by step)

### The simple idea
In XOR, different bits give 1. High bits matter more than low bits (bit 31 is more valuable than bit 0). So for each number, we greedily try to find another number that has the opposite bit at high positions. A bit Trie (a tree where each level stores bit 0 or 1) helps us find this quickly.

### Real-life analogy
Think of comparing two ID badges bit by bit from most important digit to least important. At each step, you prefer the badge that differs from yours on that important digit.

### Step-by-step procedure
1. **Create a bit Trie.** Each node can have two children: `0` and `1`.
2. **Insert numbers as 32-bit paths.** For each number, go from bit 31 down to bit 0 and create/follow that bit.
3. **Query for best partner.** For a number, at each bit try to go to opposite child first (`1` if current is `0`).
4. **If opposite exists, add that bit value to answer.** It means we got a 1 in XOR at this important position.
5. **If opposite missing, follow same bit.** We cannot get difference here.
6. **Do query then insert.** For each number, query against previous numbers, then insert current number.

### Small example: see data change

Example: `nums = [1,2,3,4]` (showing 3 bits for simplicity: 4=100, 3=011)

| Step | Current number | Best opposite path found | XOR value | Max so far | What happened |
|------|----------------|--------------------------|-----------|------------|---------------|
| 1 | 1 (001) | - | - | 0 | Insert 1 |
| 2 | 2 (010) | 1 (001) | 011 = 3 | 3 | Query then insert 2 |
| 3 | 3 (011) | 2 or 1 gives small | 010 or 001 | 3 | No better pair |
| 4 | 4 (100) | 3 (011) | 111 = 7 | 7 | Opposite bits at all 3 positions |

Answer is `7`.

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

### Why this is easy to remember

- **XOR likes difference.** Opposite bit is good.
- **High bits first.** Big positions matter most.
- **Trie stores bit paths.** Like a dictionary of binary forms.
- **Query before insert.** Compare with numbers seen so far.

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

| Measure | Value | Plain-language reason |
|---------|-------|-----------------------|
| Time | O(n * B) | For each number, we walk `B` bits (`B` is 32). This is much faster than checking all pairs. |
| Space | O(n * B) | Trie can store bit paths for numbers. |

## 7. Edge Cases & Common Mistakes

- **Less than 2 numbers:** answer is 0.
- **All numbers same:** XOR of same numbers is 0.
- **Querying empty Trie:** insert first number before querying others.
- **Wrong bit order:** always go from high bit to low bit.
- **Bit extraction bug:** use `(num >> b) & 1` carefully.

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

- XOR is best when bits are different.
- Check bits from most important to least important.
- Bit Trie gives fast opposite-bit lookup.
- Insert and query in one pass.

## 10. Interview Tips

- Start with brute force O(n^2) and why it fails.
- Explain "high bit first" greedy choice.
- Draw 3-bit Trie for small example.
- Mention memory tradeoff: faster time, extra space.
