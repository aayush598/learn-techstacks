# 46. Word Ladder II

## 1. Problem (simple words)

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

Try every possible word chain by changing one letter at a time. Save chains that reach `endWord`, then keep only shortest ones. This creates too many chains and is very slow.

## 4. Optimal Approach (step by step)

### The simple idea

Use two passes. First, BFS (breadth-first search, exploring level by level) finds the shortest distance from `beginWord` to every reachable word. Second, DFS (depth-first search, going deep along one path) builds paths but only moves to words whose distance is exactly one more. This gives all shortest paths.

### Real-life analogy

Imagine finding shortest routes in a city map. First you mark every place with "how far from start". Then you walk only along roads that go one step farther from start, so you never take a longer route.

### Step-by-step procedure

1. **Check if `endWord` exists.** If not in `wordList`, return empty list immediately.
2. **Build pattern buckets.** For a word like `hot`, make patterns `*ot`, `h*t`, `ho*`. Words sharing a pattern differ by one letter. This helps find neighbors quickly.
3. **Run BFS from `beginWord`.** Record `dist[word]` = shortest distance from start. Stop expanding deeper after reaching `endWord` level.
4. **Run DFS from `beginWord`.** From current word, try neighbors whose `dist` is `currentDist + 1`.
5. **When `endWord` is reached, save path.** Make a copy of the current path.
6. **Backtrack.** Remove last word and try another neighbor. Backtracking means "undo last choice and try another".

### Small example: see data change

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

### Why this is easy to remember

- **BFS gives shortest distance.** It explores by levels.
- **DFS builds paths only on `dist+1` edges.** This keeps paths shortest.
- **Pattern buckets find neighbors fast.** `h*t` connects `hot`, `hit`, etc.
- **Backtrack means undo and try another path.**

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

| Time | Space | Why in simple words |
|------|-------|---------------------|
| O(N * L^2 + output size) | O(N * L) | N words of length L. Building patterns and BFS take N*L^2. DFS can also take time proportional to all shortest paths returned. |

## 7. Edge Cases & Common Mistakes

- **`endWord` not in list:** return `[]` immediately.
- **`beginWord == endWord`:** answer is `[[beginWord]]`.
- **Not using distance +1 rule:** DFS may create longer paths.
- **Forgetting backtrack pop:** path will keep old words and become wrong.
- **Duplicate words in list:** use a set to handle them.
- **Large output:** many shortest paths can use a lot of memory.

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

- BFS first to get shortest distances.
- DFS second, only move where `dist[next] == dist[cur] + 1`.
- Pattern bucket `h*t` is the fast neighbor trick.
- Save a copy of path at `endWord`.
- Backtrack after DFS call.

## 10. Interview Tips

- Clearly explain "BFS for distance, DFS for paths".
- Mention the pattern-bucket trick to avoid checking every word pair.
- Say output size can dominate complexity.
- Test with no path, one path, and multiple shortest paths.
