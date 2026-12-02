# 46. Word Ladder II

**Difficulty:** Hard | **Pattern:** BFS layers + DFS backtracking | **One-line idea:** Build shortest-path layers with BFS, then collect every shortest path with DFS.

## 1. Problem (simple words)

You get two words, `beginWord` and `endWord`, and a list `wordList`. In one move you may
change exactly one letter of the current word, and the new word must be inside `wordList`.
Find **all shortest sequences** that turn `beginWord` into `endWord`.

Input: `beginWord`, `endWord`, `wordList`.
Output: a list of all shortest transformation sequences (any order).
Constraints: words are lowercase, all same length; up to a few thousand words; word length
up to about 10. If no path exists, return an empty list.

Important: only shortest paths. Longer valid paths must NOT be printed.

## 2. Sample Input / Output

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

## 3. Brute Force Idea

Do DFS over all reachable words and record every chain that ends at `endWord`, then keep
only the shortest ones. The number of chains grows exponentially, so this is far too slow.

## 4. Optimal Approach (step by step)

Pattern: **BFS to find shortest distance, then DFS only along edges that shorten distance.**

Why BFS works: BFS visits nodes in order of distance from the start, so the first time we
reach a word we know its shortest distance. By keeping a `dist` map we can later backtrack
only along edges where `dist[next] = dist[cur] + 1`.

A faster neighbor trick: instead of comparing every pair of words, replace each letter with
`*`. Words sharing a pattern like `h*t` are neighbors. This precomputation avoids O(n^2)
string checks.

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

Pseudo-code:
```
BFS: queue=[begin], dist[begin]=0
for each popped word: for each pattern: for each neighbor not visited: dist=nb=d+1
DFS(word, path): if word==end: add copy; else for nb with dist[nb]==dist[word]+1: DFS(nb)
```

## 5. C++ Code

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

Output:
```
[["hit","hot","dot","dog","cog"], ["hit","hot","lot","log","cog"]]
[]
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(N * L^2 + paths) | O(N * L) | N words, length L; building patterns and BFS cost N*L^2, plus output size for paths. |

## 7. Edge Cases & Common Mistakes

- `endWord` not in `wordList`: return `[]` immediately.
- `beginWord == endWord`: the answer is a single path with one word.
- Do not stop BFS too early; keep visiting the whole layer at the endWord distance.
- Avoid revisiting words in BFS, otherwise distances get wrong and loops appear.
- Duplicate words in `wordList`: converting to a set removes them.
- Very long output can be huge; memory is bounded by number of shortest paths.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Word Ladder I (minimum length)** - return only the length of the shortest chain - same BFS but stop at `endWord`, no DFS.
- **Word Ladder with wildcard patterns** - dictionary given as patterns - build a graph on patterns and BFS.
- **All shortest paths in a grid** - grid moves instead of letters - BFS distances, then DFS along `dist+1` edges.
- **Shortest path with forbidden words** - some words blocked - skip them during BFS.
- **Bidirectional BFS word ladder** - speed up with search from both ends - meet in the middle to cut work.
- **Word Ladder with repeated letters allowed** - reuse words - track visited per path instead of globally.
- **k-length shortest paths** - allow paths up to k longer than shortest - adapt DFS with a slack counter.
- **Reverse the problem: given paths, rebuild dictionary** - validate chains - check each adjacent pair differs by one letter.
- **Edit distance one graph** - only one insert/delete - same neighbor generation, different move rule.

## 9. Quick Revision Notes

- BFS gives distances; DFS over `dist[next] == dist[cur] + 1` gives shortest paths.
- Pattern map `h*t` is the fast neighbor trick; cost is O(L) per word.
- Always check `endWord in wordList` first.
- Store distance in a dict, not a visited set, so DFS can test the +1 rule.
- Copy the path when saving a result.

## 10. Interview Tips

- Explain BFS-then-DFS clearly; this is the expected optimal design.
- Mention the wildcard bucket optimization to show you know why naive O(N^2) is slow.
- State complexity honestly, including output size.
- Time budget: about 25-30 minutes; get BFS correct before adding DFS.
