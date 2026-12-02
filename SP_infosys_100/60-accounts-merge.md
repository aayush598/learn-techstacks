# 60. Accounts Merge

**Difficulty:** Medium | **Pattern:** Union-Find (Disjoint Set Union) / Graph DFS | **One-line idea:** Connect emails that belong to the same account, then group connected emails by owner.

## 1. Problem (simple words)
You are given a list of accounts. Each account is a list where the first element is a person's name, and the rest are email addresses.

Two accounts belong to the same person if they share at least one common email. Merge such accounts. In merged account, keep the name and all unique emails sorted lexicographically.

An account can have the same name as another person, but they are the same person only if emails connect.

**Input:** `accounts`, a list of lists of strings.  
**Output:** merged accounts in any order.  
**Constraints:** `1 <= accounts.length <= 1000`, `2 <= accounts[i].length <= 10`, email lengths are small.

## 2. Sample Input / Output

### Example 1
```
Input:  accounts = [["John","johnsmith@mail.com","john_newyork@mail.com"],
                    ["John","johnsmith@mail.com","john00@mail.com"],
                    ["Mary","mary@mail.com"],
                    ["John","johnnybravo@mail.com"]]
Output: [["John","john00@mail.com","john_newyork@mail.com","johnsmith@mail.com"],
         ["Mary","mary@mail.com"],
         ["John","johnnybravo@mail.com"]]
```
**Explanation:** First two John accounts share `johnsmith@mail.com`, so merge them. The third John has no common email, so it stays separate.

### Example 2
```
Input:  accounts = [["Gabe","Gabe0@m.co","Gabe3@m.co","Gabe1@m.co"],
                    ["Kevin","Kevin3@m.co","Kevin5@m.co","Kevin0@m.co"],
                    ["Ethan","Ethan5@m.co","Ethan4@m.co","Ethan0@m.co"],
                    ["Hanzo","Hanzo3@m.co","Hanzo1@m.co","Hanzo0@m.co"],
                    ["Fern","Fern5@m.co","Fern1@m.co","Fern0@m.co"]]
Output: [["Ethan","Ethan0@m.co","Ethan4@m.co","Ethan5@m.co"],
         ["Gabe","Gabe0@m.co","Gabe1@m.co","Gabe3@m.co"],
         ["Hanzo","Hanzo0@m.co","Hanzo1@m.co","Hanzo3@m.co"],
         ["Kevin","Kevin0@m.co","Kevin3@m.co","Kevin5@m.co"],
         ["Fern","Fern0@m.co","Fern1@m.co","Fern5@m.co"]]
```
**Explanation:** No emails are shared across accounts, so each account remains separate with emails sorted.

## 3. Brute Force Idea
Compare every account with every other account. If they share an email, merge them and repeat until no merges happen. Comparing and merging repeatedly can be O(A^2 * E) or worse with many passes. It works for small input but is messy.

## 4. Optimal Approach (step by step)
**Pattern:** Union-Find (DSU) on emails.

**Intuition:** Emails are nodes. If two emails appear in the same account, they belong to the same component. Union-Find efficiently connects components.

**Why it works:** After unioning all emails in each account, every connected group has one root. All emails with same root belong to one merged person. We store owner name for the root's representative email.

**Dry run (Example 1):**
| Account | Union action | Email -> root owner idea |
|---------|--------------|--------------------------|
| John account 1 | union johnsmith, john_newyork | same group |
| John account 2 | union johnsmith, john00 | merges into first group |
| Mary | mary alone | separate |
| John account 3 | johnnybravo alone | separate |

Groups: {johnsmith,john_newyork,john00}, {mary}, {johnnybravo}.

**Steps:**
- Map each email to an id and to owner name.
- DSU over email ids.
- For each account, union first email with every other email in that account.
- Group emails by DSU root.
- Build result: `[name] + sorted(emails)`.

## 5. C++ Code
```cpp
#include <iostream>
#include <vector>
#include <string>
#include <unordered_map>
#include <algorithm>
#include <numeric>

using namespace std;

struct DSU {
    vector<int> parent, rnk;
    DSU(int n) : parent(n), rnk(n, 0) { iota(parent.begin(), parent.end(), 0); }
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }
    void unite(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return;
        if (rnk[ra] < rnk[rb]) parent[ra] = rb;
        else if (rnk[ra] > rnk[rb]) parent[rb] = ra;
        else { parent[rb] = ra; rnk[ra]++; }
    }
};

vector<vector<string>> accountsMerge(const vector<vector<string>>& accounts) {
    unordered_map<string, int> emailToId;
    unordered_map<string, string> emailToName;

    for (const auto& acc : accounts) {
        const string& name = acc[0];
        for (size_t i = 1; i < acc.size(); ++i) {
            const string& email = acc[i];
            if (!emailToId.count(email)) {
                emailToId[email] = (int)emailToId.size();
                emailToName[email] = name;
            }
        }
    }

    DSU dsu((int)emailToId.size());
    for (const auto& acc : accounts) {
        int firstId = emailToId[acc[1]];
        for (size_t i = 2; i < acc.size(); ++i) {
            dsu.unite(firstId, emailToId[acc[i]]);
        }
    }

    unordered_map<int, vector<string>> groups;
    for (auto& kv : emailToId) {
        int root = dsu.find(kv.second);
        groups[root].push_back(kv.first);
    }

    vector<vector<string>> merged;
    for (auto& kv : groups) {
        auto& emails = kv.second;
        sort(emails.begin(), emails.end());
        string name = emailToName[emails[0]];
        vector<string> row;
        row.push_back(name);
        row.insert(row.end(), emails.begin(), emails.end());
        merged.push_back(std::move(row));
    }
    return merged;
}

vector<vector<string>> normalize(vector<vector<string>> res) {
    for (auto& row : res) sort(row.begin() + 1, row.end());
    sort(res.begin(), res.end());
    return res;
}

void printAccounts(const vector<vector<string>>& accs) {
    cout << "[";
    for (size_t i = 0; i < accs.size(); ++i) {
        cout << "[";
        for (size_t j = 0; j < accs[i].size(); ++j) {
            cout << "\"" << accs[i][j] << "\"";
            if (j + 1 < accs[i].size()) cout << ",";
        }
        cout << "]";
        if (i + 1 < accs.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    vector<vector<string>> accounts1 = {
        {"John","johnsmith@mail.com","john_newyork@mail.com"},
        {"John","johnsmith@mail.com","john00@mail.com"},
        {"Mary","mary@mail.com"},
        {"John","johnnybravo@mail.com"}
    };
    printAccounts(normalize(accountsMerge(accounts1)));

    vector<vector<string>> accounts2 = {
        {"Gabe","Gabe0@m.co","Gabe3@m.co","Gabe1@m.co"},
        {"Kevin","Kevin3@m.co","Kevin5@m.co","Kevin0@m.co"},
        {"Ethan","Ethan5@m.co","Ethan4@m.co","Ethan0@m.co"},
        {"Hanzo","Hanzo3@m.co","Hanzo1@m.co","Hanzo0@m.co"},
        {"Fern","Fern5@m.co","Fern1@m.co","Fern0@m.co"}
    };
    printAccounts(normalize(accountsMerge(accounts2)));
    return 0;
}
```

## 6. Complexity

| Type | Value | Reason |
|------|-------|--------|
| Time | O(E * alpha(E) + E log E) | DSU unions/finds over emails are near linear; sorting emails per group dominates as E log E. |
| Space | O(E) | Maps, DSU arrays, and groups store emails. |

## 7. Edge Cases & Common Mistakes
- Same name does not mean same person; only shared email connects accounts.
- An email appears in multiple accounts of same person; DSU handles transitive merge.
- Forgetting to sort emails in each merged account.
- Building graph by account index only can be harder; email graph is cleaner.
- Output order can vary; normalize when testing.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Number of Provinces** - cities connected directly - DSU or DFS on adjacency matrix.
- **Redundant Connection** - find edge creating cycle in undirected graph - DSU union returns cycle edge.
- **Sentence Similarity II** - words similar transitively - DSU on words.
- **Smallest String With Swaps** - can swap pairs any number of times - DSU groups indices, sort chars in each group.
- **Satisfiability of Equality Equations** - `==` and `!=` constraints - union equals, then check not-equals.
- **Longest Consecutive Sequence** - consecutive numbers chain - hash set/DSU-like grouping.
- **Number of Islands** - connected land cells - DFS/BFS/DSU on grid.
- **Friend Circles / Accounts Merge with Phones** - merge by another key - same DSU pattern, change key.
- **Similar String Groups** - strings connected if similar - DSU + similarity check.

## 9. Quick Revision Notes
- If items merge through shared keys, think Union-Find.
- Union all emails in the same account to one component.
- Group by DSU root, then sort emails.
- Name comes from any email in that component (store email->name).
- DSU gives near-constant time per union/find with path compression.

## 10. Interview Tips
- Explain why name alone is not enough; shared email is the connection.
- Mention both DSU and DFS/graph solutions; DSU is compact.
- Clarify output order is not important unless specified.
- Time budget: 5 min modeling, 10 min code, 3 min testing.
