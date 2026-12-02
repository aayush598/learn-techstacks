# 47. Alien Dictionary

## 1. Problem (simple words)

You are given words sorted by an unknown alien alphabet. You need to find the order of letters in that alien alphabet. If there are many valid orders, any one is fine. If it is impossible, return an empty string.

**Real-life example:** Imagine you see a dictionary from another planet. You don't know their alphabet order, but you see words in sorted order. By comparing words, you can guess which letter comes before which.

**What we need to return:** A string with letters in a valid alien order, or `""` if impossible.

**Input/constraints in plain words:**
- `words`: a list of words sorted by alien rules.
- Words contain lowercase letters.
- If no valid order exists, return `""`.
- If many orders exist, return any one.

## 2. Sample Input / Output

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

## 3. Brute Force Idea

Try every possible order of letters and check whether the word list is sorted in that order. There can be up to 26! orders, which is impossible. We should only use the useful comparisons between adjacent words.

## 4. Optimal Approach (step by step)

### The simple idea

Compare adjacent words. The first different letter gives a rule: "this letter comes before that letter". Build a graph (a map of arrows) from these rules. Then do a topological sort (put items in an order that respects all "before" arrows). If there is a cycle (a loop), no valid order exists.

### Real-life analogy

Think of class prerequisites: you must take Math before Physics, Physics before Robotics. You draw arrows for "before" rules. Then you list subjects so every arrow goes forward. If rules make a loop, it is impossible.

### Step-by-step procedure

1. **Create a node for every letter seen.** Every letter in any word must appear in the answer.
2. **Compare adjacent words only.** `words[i]` and `words[i+1]` are enough because the list is sorted.
3. **Find first different character.** If `a[j] != b[j]`, add rule `a[j] -> b[j]`.
4. **Check prefix problem.** If all compared chars are same but first word is longer (like `"abc"` before `"ab"`), return `""`.
5. **Run topological sort (Kahn's algorithm).** Start with letters that have no incoming arrow (in-degree 0). Remove them one by one and reduce neighbors' in-degree.
6. **Check cycle.** If output length is smaller than number of unique letters, some letters are stuck in a cycle, so return `""`.

### Small example: see data change

Example 1: `["wrt","wrf","er","ett","rftt"]`

| Step | Compare words | First difference | Rule added | In-degree idea |
|------|---------------|------------------|------------|----------------|
| 1 | `wrt` vs `wrf` | index 2: `t` vs `f` | `t -> f` | `f` needs `t` first |
| 2 | `wrf` vs `er` | index 0: `w` vs `e` | `w -> e` | `e` needs `w` |
| 3 | `er` vs `ett` | index 1: `r` vs `t` | `r -> t` | `t` needs `r` |
| 4 | `ett` vs `rftt` | index 0: `e` vs `r` | `e -> r` | `r` needs `e` |

Topological order: `w, e, r, t, f` -> `"wertf"`.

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

### Why this is easy to remember

- **Only adjacent words matter.**
- **Only first difference gives a rule.**
- **Prefix conflict is invalid:** `"abc"` cannot come before `"ab"`.
- **Topological sort respects all arrows.**
- **Missing letters in result means cycle.**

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

Output:
```
wertf
""
```

## 6. Complexity

| Time | Space | Why in simple words |
|------|-------|---------------------|
| O(total characters) | O(1) for letters, O(edges) | We compare adjacent words once. There are at most 26 letters, so graph size is small. |

## 7. Edge Cases & Common Mistakes

- **Prefix conflict:** `["abc","ab"]` is invalid, return `""`.
- **Cycle:** rules contradict each other, return `""`.
- **Single word:** return its unique letters in any valid order.
- **Duplicate edge:** do not increase in-degree twice for same rule.
- **Missing letters:** include every letter that appears in any word.
- **Many valid answers:** returning any one is fine unless problem states otherwise.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Course Schedule I** - only yes/no if all courses can be finished - topo sort, check count.
- **Course Schedule II** - return an actual valid order - same Kahn algorithm.
- **Alien Dictionary with guaranteed valid input** - skip the cycle check - still do topo sort.
- **Reverse the problem: verify a given alphabet order** - check the words are sorted under it - compare letters by rank.
- **Stable alien order** - return lexicographically smallest - use a min-heap instead of a queue.
- **Longest chain in alien order** - find longest path in the DAG - DP on topological order.
- **Multiple valid orders count** - count topological orders - DP with bitmask (small alphabet).
- **Task scheduling with cooldown** - different twist, still dependency based - use counts and greedy.
- **Build order from partial pairs** - edges given directly, not words - pure Kahn without comparison step.

## 9. Quick Revision Notes

- Compare adjacent words, first difference gives one edge.
- Prefix conflict: longer before shorter prefix is invalid.
- Kahn's algorithm: start with in-degree 0 nodes.
- If result misses letters, there is a cycle.
- Avoid duplicate edges.

## 10. Interview Tips

- Say "only adjacent words and first difference matter."
- Mention both invalid cases: prefix conflict and cycle.
- Explain topological sort in simple words: "order that respects all before rules."
- Test with a normal case, cycle case, and prefix case.
