# 47. Alien Dictionary

**Difficulty:** Hard | **Pattern:** Graph + Topological Sort | **One-line idea:** Compare adjacent words to get letter ordering rules, then topologically sort the letters.

## 1. Problem (simple words)

You are given a list of words `words` that is sorted according to an unknown alphabet.
Find the order of letters in that alien alphabet.

Input: `words`, a list of strings (all lowercase letters).
Output: a string with the letters in the correct order. If many orders are possible, return
any one. If the input is invalid (no valid order exists), return `""`.
Constraints: up to about 100 words, total characters up to 10^4, only lowercase letters.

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

Try every permutation of letters and test if the given list is sorted. That is up to 26!
orders, impossible. We only need the pairwise rules, not all permutations.

## 4. Optimal Approach (step by step)

Pattern: **build a directed graph of "letter a comes before letter b", then topologically
sort it.**

Key observation: in a sorted list, for two adjacent words, the first position where they
differ gives one rule: the letter in the earlier word comes before the letter in the later
word. All later letters give no info.

Why it works: topological order is exactly an order where every "before" rule is respected.
If there is a cycle, no such order exists.

Dry run on sample 1:
- `wrt` vs `wrf`: first diff index 2 => `t -> f`.
- `wrf` vs `er`: first diff index 0 => `w -> e`.
- `er` vs `ett`: first diff index 1 => `r -> t`.
- `ett` vs `rftt`: first diff index 0 => `e -> r`.
- Edges: w->e, e->r, r->t, t->f. Topo order: w, e, r, t, f => "wertf".

Invalid cases:
1. A word is a prefix of an earlier word, e.g. `["abcd","abc"]`
   means a longer word comes before its prefix, impossible -> return "".
2. The rule graph has a cycle -> return "".

Steps:
1. Create an edge set and in-degree map for all letters seen.
2. For each adjacent pair, find first differing char; if none and left is longer -> invalid.
3. Add edge `left[j] -> right[j]`.
4. Kahn's BFS: push letters with in-degree 0, pop, append, reduce neighbors.
5. If the output length is less than the number of distinct letters, there was a cycle.

Pseudo-code:
```
for words[i], words[i+1]:
   find first j with different char
   if none: if len(left) > len(right): return ""
   else: add edge left[j] -> right[j]
Kahn -> order; if len(order) < letters: return ""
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

| Time | Space | Reason |
|------|-------|--------|
| O(total chars) | O(1) letters, O(edges) | Compare adjacent words once; at most 26 letters and O(26^2) edges. |

## 7. Edge Cases & Common Mistakes

- Prefix conflict: `["abc","ab"]` is invalid; return `""`.
- Cycle in rules: return `""`.
- Only one word: any order of its letters is fine (just output its distinct letters).
- Duplicate edges must be avoided, or in-degrees become wrong.
- Use a set for letters so you do not miss letters that appear only inside words.
- Return any valid order; do not assume uniqueness.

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

- Adjacent words only: first different letter gives one edge.
- Prefix rule: a longer word before a shorter prefix is invalid.
- Kahn: start from in-degree 0, decrement neighbors.
- Cycle check: `len(order) < number of distinct letters`.
- Deduplicate edges before counting in-degree.

## 10. Interview Tips

- Say clearly that only adjacent pairs matter and only the first difference.
- Mention both invalid conditions: prefix conflict and cycle.
- Explain why topological sort models the "before" relation.
- Time budget: about 25 minutes; validate input carefully.
