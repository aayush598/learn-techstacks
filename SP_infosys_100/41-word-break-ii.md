# 41. Word Break II

## 1. Problem (simple words)

You are given a string with no spaces and a list of allowed words (a dictionary). You need to break the string into pieces so that every piece is a valid dictionary word. Return all possible sentences you can make.

**Real-life example:** Imagine reading "catsanddog" with no spaces. You know the words "cat", "cats", "and", "sand", "dog". You want all ways to put spaces back in so every word is real.

**What we need to return:** A list of all valid sentences. Each sentence is the original string split into dictionary words with spaces.

**Input/constraints in plain words:**
- `s`: the string we want to split.
- `wordDict`: the list of allowed words.
- We can use the same dictionary word more than once.
- There can be many answers, so the output itself can be large.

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

Try every possible place to cut the string. At each position, try every dictionary word that fits. This works, but it is slow because the same remaining part of the string gets solved again and again.

## 4. Optimal Approach (step by step)

### The simple idea

Start at index 0. Try every word that matches the beginning of the remaining string. When a word matches, solve the rest of the string in the same way. Save answers for each starting index so we do not repeat the same work. Saving answers for smaller parts is called memoization (remembering results so we can reuse them).

### Real-life analogy

Think of choosing the first train ticket from a station. After you pick one valid ticket, you still need all ways to finish the rest of the journey from the next station. If you already know all ways to finish from that next station, you just reuse them.

### Step-by-step procedure

1. **Put dictionary words in a fast lookup set.** A set is a collection where checking "is this word here?" is quick.
2. **Define `dfs(i)` as "all sentences from index `i` to end".** `dfs` just means a function that keeps going deeper by calling itself.
3. **Base case:** if `i` is at the end of the string, return `[""]`. This means we finished the split perfectly.
4. **Check memory:** if index `i` was solved before, return the saved list. This avoids repeated work.
5. **Try all cut points `j`:** take `part = s[i:j]`. If `part` is in the dictionary, it is a valid first piece.
6. **Combine with rest:** for every sentence returned by `dfs(j)`, put `part` in front. Add a space only if the rest is not empty.
7. **Save and return:** store the list for `i` in memo, then return it.

### Small example: see data change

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

### Why this is easy to remember

- **Pick a valid first word, then solve the rest.**
- **Memo saves work for the same ending position.**
- **End of string returns `[""]` as a success signal.**
- **No extra space when rest is empty.**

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

| Time | Space | Why in simple words |
|------|-------|---------------------|
| O(n^2 + total output size) | O(n^2 + total output size) | We try many split points, and memo saves repeated work. We also must build and store every sentence in the answer, so output size matters. |

## 7. Edge Cases & Common Mistakes

- **No valid split:** return an empty list, like `"catsandog"`.
- **Same word reused:** allowed; do not remove words from dictionary.
- **Extra space at end:** do not add a space when rest is empty.
- **Forgetting memo:** the same suffix (ending part) gets solved many times and becomes very slow.
- **Duplicate words in dictionary:** a set handles this naturally.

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

- Think: "first valid word + all sentences for the rest".
- `dfs(i)` gives all answers starting at index `i`.
- Memo by index is the main speedup.
- Base case at end returns `[""]`.
- Time includes output size because we must create all answers.

## 10. Interview Tips

- Explain the recursion in plain words before writing code.
- Say clearly that the answer can be large, so output size affects time.
- Mention memoization as the key improvement.
- Test with: no answer, one answer, many answers.
