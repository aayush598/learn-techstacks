# 55. Course Schedule II (Topological Sort)

**Difficulty:** Medium | **Pattern:** Kahn's topological sort (BFS) | **One-line idea:** Repeatedly take courses with in-degree 0; if you finish all, the order is valid, else there is a cycle.

## 1. Problem (simple words)

You must take `numCourses` courses numbered `0..numCourses-1`. Some courses have
prerequisites given as `[a, b]`, meaning you must finish `b` before `a`. Return a valid order
to finish all courses. If it is impossible (a cycle), return an empty list.

Input: `numCourses`, `prerequisites` as `[a, b]` pairs.
Output: a valid course order, or `[]` if impossible.
Constraints: up to about 10^5 courses and prerequisites. Multiple valid answers are allowed.

## 2. Sample Input / Output

Example 1
```
Input: numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]
Output: [0,1,2,3]   (or [0,2,1,3])
Explanation: 0 first; then 1 and 2; finally 3. Both satisfy all prerequisites.
```

Example 2
```
Input: numCourses = 2, prerequisites = [[1,0]]
Output: [0,1]
Explanation: Take course 0, then course 1.
```

Example 3
```
Input: numCourses = 2, prerequisites = [[1,0],[0,1]]
Output: []
Explanation: Each needs the other first; a cycle makes it impossible.
```

## 3. Brute Force Idea

Try all permutations of courses and check the prerequisites. That is O(n!), impossible.
We only need a linear order respecting edges, which is exactly topological sort.

## 4. Optimal Approach (step by step)

Pattern: **Kahn's algorithm.** Build a directed graph `b -> a` (prerequisite to dependent)
and count in-degrees.

Why it works: a course with in-degree 0 has no unfinished prerequisite, so it is safe to take
now. Removing it reduces the in-degree of its dependents. If the process stalls before taking
all courses, the remaining vertices form a cycle.

Dry run on sample 1:
- Edges: 0->1, 0->2, 1->3, 2->3.
- In-degree: 0:0, 1:1, 2:1, 3:2.
- Queue starts `[0]`. Pop 0, order=[0]; 1 and 2 become 0 -> push.
- Pop 1, order=[0,1]; 3 in-degree 1. Pop 2, order=[0,1,2]; 3 becomes 0 -> push.
- Pop 3, order=[0,1,2,3]. All done, valid.

Steps:
1. Build `graph[b].append(a)` for each `[a, b]`.
2. Compute `indeg[a] += 1`.
3. Push all vertices with `indeg == 0` into a queue.
4. Pop u, append to order; for each v in `graph[u]`, `indeg[v] -= 1`; if 0 push v.
5. If `len(order) == numCourses` return order, else return `[]`.

Pseudo-code:
```
graph, indeg from prerequisites
queue = all nodes with indeg 0
order = []
while queue:
    u = pop
    order.append(u)
    for v in graph[u]:
        indeg[v] -= 1
        if indeg[v] == 0: push v
return order if len(order) == n else []
```

## 5. C++ Code

```cpp
#include <iostream>
#include <vector>
#include <queue>

using namespace std;

vector<int> findOrder(int numCourses, const vector<vector<int>>& prerequisites) {
    vector<vector<int>> graph(numCourses);
    vector<int> indeg(numCourses, 0);

    for (const auto& p : prerequisites) { // b must come before a
        int a = p[0], b = p[1];
        graph[b].push_back(a);
        indeg[a]++;
    }

    queue<int> q;
    for (int i = 0; i < numCourses; ++i) {
        if (indeg[i] == 0) q.push(i);
    }

    vector<int> order;
    order.reserve(numCourses);
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        order.push_back(u);
        for (int v : graph[u]) {
            indeg[v]--;
            if (indeg[v] == 0) q.push(v);
        }
    }

    if ((int)order.size() == numCourses) return order;
    return {};
}

bool validOrder(const vector<int>& order, int n, const vector<vector<int>>& prereqs) {
    if ((int)order.size() != n) return false;
    vector<int> pos(n, -1);
    for (int i = 0; i < n; ++i) pos[order[i]] = i;
    for (const auto& p : prereqs) {
        if (pos[p[1]] > pos[p[0]]) return false;
    }
    return true;
}

void printOrder(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        cout << v[i];
        if (i + 1 < v.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    auto o1 = findOrder(4, {{1,0},{2,0},{3,1},{3,2}});
    cout << (validOrder(o1, 4, {{1,0},{2,0},{3,1},{3,2}}) ? "true" : "false") << "\n";
    printOrder(findOrder(2, {{1,0}}));
    printOrder(findOrder(2, {{1,0},{0,1}}));
    return 0;
}
```

Output:
```
true
[0,1]
[]
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(V + E) | O(V + E) | Each vertex enters the queue once and each edge is scanned once. |

## 7. Edge Cases & Common Mistakes

- No prerequisites: any order of `0..n-1` works.
- Cycle in prerequisites: fewer than `n` courses processed -> return `[]`.
- Duplicate prerequisite pairs can inflate in-degree; deduplicate if needed.
- Course numbering may be `1..n` in some versions; map indices correctly.
- Self-prerequisite `[a,a]` creates an immediate cycle.
- Edge direction is easy to reverse; always confirm `b -> a`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Course Schedule I** - only yes/no if all courses can be finished - return `len(order)==n`.
- **Alien Dictionary** - infer a letter order from sorted words - build edges, then Kahn.
- **Task scheduling order** - tasks with dependencies - same topological sort.
- **Reverse the problem: is a given order valid?** - check every prerequisite appears earlier - build positions and verify each edge.
- **Lexicographically smallest order** - use a min-heap instead of a queue - same algorithm.
- **Parallel courses (minimum semesters)** - group by levels - BFS by layers, count rounds.
- **Longest path in a DAG** - DP on topological order - relax distances in order.
- **All topological orders** - enumerate with backtracking - small n only.
- **Detect cycle in directed graph** - Kahn count or DFS colors - topological sort is one way.

## 9. Quick Revision Notes

- Edge direction: prerequisite `b -> a` (b before a).
- In-degree = number of unfinished prerequisites.
- Start queue with all in-degree 0.
- Cycle iff processed count < n.
- Kahn order is not unique; any valid order is correct.

## 10. Interview Tips

- Clarify the edge direction out loud; reversing it is the top bug.
- Explain the cycle test via the processed count.
- Mention the min-heap variant for lexicographic output.
- Time budget: about 15-20 minutes.
