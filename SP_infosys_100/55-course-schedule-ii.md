# 55. Course Schedule II (Topological Sort)

## 1. Problem (simple words)

You have `numCourses` courses labeled `0` to `numCourses-1`. Some courses have prerequisites. A pair `[a, b]` means: to take course `a`, you must finish course `b` first.

You need to return an order in which you can take all courses. If it is impossible because of a cycle, return an empty list.

**Real-life example:** You want to learn topics. "Math before Physics" is a prerequisite. You need a valid learning order.

**What we need to return:** A valid course order list, or `[]` if impossible.

**Input/constraints in plain words:**
- `numCourses` is total number of courses.
- `prerequisites` is a list of `[course, prerequisite]`.
- You may return any valid order.
- There can be a cycle, which makes it impossible.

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

Try every possible order of courses and check if all prerequisite rules are satisfied. There are too many orders (`n!`), so this is impossible for normal input sizes.

## 4. Optimal Approach (step by step)

### The simple idea
Use **Kahn's algorithm** (a BFS, Breadth-First Search, meaning we process level by level using a queue). Always take courses that currently have no remaining prerequisites. When you take a course, remove its effect from dependent courses.

### Real-life analogy
Imagine tasks on a board. Some tasks are locked until others are done. You first do tasks with no locks. Each time you finish one, you unlock dependent tasks. If tasks remain locked forever, there is a loop.

### Step-by-step procedure
1. **Build graph and indegree.** Make `graph[b]` contain `a` for edge `b -> a`. `indegree[a]` means how many prerequisites `a` still needs.
2. **Add ready courses to queue.** All courses with `indegree == 0` can be taken now.
3. **Process queue.** Pop a course, add it to answer order.
4. **Unlock neighbors.** For each neighbor course, reduce its indegree by 1. If indegree becomes 0, push it into queue.
5. **Check if all taken.** If answer has all courses, return it. Otherwise there was a cycle, return empty list.

### Small example: see data change

Example 1: `n=4`, prereqs `[[1,0],[2,0],[3,1],[3,2]]`

| Step | Queue before | Take course | Order | Indegree changes | Queue after |
|------|--------------|-------------|-------|------------------|-------------|
| 1 | [0] | 0 | [0] | indeg[1]:1->0, indeg[2]:1->0 | [1,2] |
| 2 | [1,2] | 1 | [0,1] | indeg[3]:2->1 | [2] |
| 3 | [2] | 2 | [0,1,2] | indeg[3]:1->0 | [3] |
| 4 | [3] | 3 | [0,1,2,3] | none | [] |

All 4 courses taken, so order is valid.

### Pseudo-code
```text
build graph and indegree for all courses
queue = all courses with indegree 0
order = empty

while queue not empty:
    course = queue.pop()
    order.add(course)
    for next in graph[course]:
        indegree[next]--
        if indegree[next] == 0:
            queue.push(next)

if order.size == numCourses: return order
else return empty list
```

### Why this is easy to remember
- **Indegree = number of locks.** Zero locks means ready.
- **Take ready, unlock others.** Queue does this naturally.
- **If stuck, cycle exists.** Not all courses can be taken.
- **Any valid order is fine.** Queue order may vary.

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

| Time | Space | Why |
|------|-------|-----|
| `O(V + E)` | `O(V + E)` | We look at each course and prerequisite once. We store graph, indegree array, and queue. |

## 7. Edge Cases & Common Mistakes

- **Cycle:** return empty list, not a partial order.
- **No prerequisites:** any order is valid; algorithm will return one.
- **Wrong edge direction:** `[a,b]` means `b -> a`, not the reverse.
- **Multiple valid answers:** do not assume one exact order unless problem states.
- **Disconnected courses:** courses with no prereqs should be added at start.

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

- Topological sort works on directed acyclic graphs (DAGs).
- Kahn: queue all indegree-zero nodes.
- Pop, add to order, reduce neighbor indegrees.
- Processed count < total means cycle.
- Edge direction is the most common bug.

## 10. Interview Tips

- State clearly what `[a,b]` means before coding.
- Mention both Kahn (BFS) and DFS topological sort.
- Explain cycle detection simply: "some nodes never became ready."
- Give a cycle example in your head to verify.
