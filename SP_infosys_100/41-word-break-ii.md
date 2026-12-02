# 41. Word Break II

**Difficulty:** Hard | **Pattern:** DFS + memoization (backtracking) | **One-line idea:** From each index, try every dictionary word that matches a prefix, and memoize all sentences from that index.

## 1. Problem (simple words)

You get a string `s` and a dictionary `wordDict`. Add spaces to `s` so that every
piece is a word in the dictionary. Return all possible sentences. The same dictionary
word can be used many times.

Input: string `s`, list of words. Output: list of all valid sentences.
Constraints: `len(s)` up to about 20-30 in the classic version; `wordDict` up to 1000 words.
The number of answers can be large, so output size matters.

## 2. Sample Input / Output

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

## 3. Brute Force Idea

Try every possible split point at every position. This forms a recursion tree with many
branches, about `O(2^n)`. Many suffixes repeat, so we memoize answers per starting index.

## 4. Optimal Approach (step by step)

Pattern: **DFS with memoization**. Let `dfs(i)` return all sentences that can be made
from `s[i:]`.

Steps for `dfs(i)`:
1. If `i == len(s)`, return `[""]` (one empty sentence).
2. If `i` is already in the memo, return the stored list.
3. Try every end `j` from `i+1` to `len(s)`. Let `part = s[i:j]`.
   - If `part` is in the dictionary, get all sentences for `dfs(j)`.
   - For each `rest`, add `part` and `" " + rest` (if rest is non-empty).
4. Store the list in the memo and return it.

Why it works: every valid sentence has a first word that is a dictionary word ending at
some `j`. Trying all `j` covers all choices. The memo avoids recomputing the same suffix.

Dry run on sample 1:
- `dfs(0)` tries `"cat"` (valid) and `"cats"` (valid).
- From after `"cat"`, `"sand"` then `"dog"` gives `"cat sand dog"`.
- From after `"cats"`, `"and"` then `"dog"` gives `"cats and dog"`.

Pseudo-code:
```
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

## 5. C++ Code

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

Output:
```
["cat sand dog", "cats and dog"]
["pine apple pen apple", "pine applepen apple", "pineapple pen apple"]
[]
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n^2 + total output) | O(n^2 + total output) | `n` start states, each tries `O(n)` splits; memo stores all sentences. |

## 7. Edge Cases & Common Mistakes

- Empty string: depending on the problem, return `[]` or `[""]`; here `dfs(0)` gives `[""]`.
- Words may be reused; do not remove them from the set.
- Duplicate dictionary words: use a set to avoid duplicates.
- A single word equal to `s` should return just that word (no leading space).
- Handle `rest == ""` so no trailing space is added.
- Memoize only after the loop to avoid returning partial results.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Word Break I** - only need true/false - boolean DP over reachable indices.
- **Palindrome Partitioning** - split into palindromes - DFS plus palindrome check.
- **Restore IP Addresses** - split into exactly 4 valid parts - DFS with a part limit.
- **Concatenated Words** - find words made of other words - run word break on each word.
- **Word Break with at most k words** - add the number of parts to the DP state.
- **Word Ladder** - shortest transformation path - BFS over words.
- **Word Break with wildcard `.`** - match any letter in the pattern - DFS with matching.
- **Decode Ways** - count segmentations instead of listing them - DP counting.
- **Sentence Screen Fitting** - pack sentences into rows - different greedy/DP.
- **Word Break II with a trie** - faster prefix lookup - traverse a trie while walking `j`.

## 9. Quick Revision Notes

- `dfs(i)` = all sentences from suffix starting at `i`.
- Base: end of string gives one empty sentence.
- Try every `j`; if `s[i:j]` is a word, combine with `dfs(j)`.
- Memoize per index; this is the key speedup.
- Avoid leading or trailing spaces.

## 10. Interview Tips

- Explain the recursion on the starting index before writing code.
- Point out that the answer size can be exponential, so complexity includes output.
- Mention using a set for O(1) word lookup (and a trie as an upgrade).
- Time budget: 5 minutes for idea, 10 minutes for code, 3 minutes for tests.
