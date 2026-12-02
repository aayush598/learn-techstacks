# 60. Accounts Merge

## 1. Problem (simple words)

You are given a list of accounts. Each account has a name and some email addresses.

If two accounts share at least one common email, they belong to the same person. Merge them into one account. In the merged account, keep the name and all unique emails in sorted order.

Same name does not always mean same person. Emails are the real connection.

**Real-life example:** A person may have signed up twice with different emails, but used one common email in both accounts. That common email proves both accounts are the same person.

**What we need to return:** The merged accounts.

**Input/constraints in plain words:**
- Each account: `[name, email1, email2, ...]`.
- Shared email means same person.
- Emails in merged account must be unique and sorted.
- Same name can appear for different people.

## 2. Sample Input / Output

Example 1
```
Input:  accounts = [["John","johnsmith@mail.com","john_newyork@mail.com"],
                    ["John","johnsmith@mail.com","john00@mail.com"],
                    ["Mary","mary@mail.com"],
                    ["John","johnnybravo@mail.com"]]
Output: [["John","john00@mail.com","john_newyork@mail.com","johnsmith@mail.com"],
         ["Mary","mary@mail.com"],
         ["John","johnnybravo@mail.com"]]
```
Explanation: First two John accounts share `johnsmith@mail.com`, so merge them. The third John has no common email, so it stays separate.

Example 2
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
Explanation: No emails are shared across accounts, so each account remains separate with emails sorted.

## 3. Brute Force Idea

Compare every account with every other account. If they share an email, merge them. After merging, new common emails may appear, so repeat until no change. This repeated merging is messy and can be slow.

## 4. Optimal Approach (step by step)

### The simple idea
Treat emails as connected items. If emails appear in the same account, connect them. Use **Union-Find (DSU)** to group connected emails. Then collect emails by group leader and attach the owner's name.

### Real-life analogy
Think of email addresses as people holding hands. If two emails appear in the same account, they hold hands. If one of them also holds hands with another email from another account, all three become one connected group.

### Step-by-step procedure
1. **Give each email an ID.** Create maps: `email -> id` and `email -> name`.
2. **Union emails in same account.** For each account, connect the first email with every other email in that account using DSU.
3. **Find group leader for every email.** The DSU `find` gives a root/leader ID.
4. **Group emails by leader.** Put all emails with same leader into one list.
5. **Build result.** For each group, sort emails, get name from any email in that group, create `[name, sorted emails...]`.
6. **Return merged accounts.** Order of accounts may vary.

### Small example: see data change

Example 1:

| Step | Account processed | Union action | Groups (by leader) idea |
|------|-------------------|--------------|-------------------------|
| 1 | John: johnsmith, john_newyork | union(johnsmith, john_newyork) | {johnsmith, john_newyork} |
| 2 | John: johnsmith, john00 | union(johnsmith, john00) | {johnsmith, john_newyork, john00} |
| 3 | Mary: mary | no union needed | {mary} separate |
| 4 | John: johnnybravo | no union needed | {johnnybravo} separate |

Final groups become 3 merged accounts. The first group is sorted as `john00, john_newyork, johnsmith`.

### Pseudo-code
```text
map email -> id, email -> name
DSU over all emails

for each account:
    first = account[1]
    for each other email e in account:
        union(first, e)

groups = map root -> list of emails
for each email:
    root = find(email)
    groups[root].add(email)

result = []
for each group:
    sort emails
    name = emailToName[emails[0]]
    result.add([name] + emails)
return result
```

### Why this is easy to remember
- **Shared email = connection.** Connect them with DSU.
- **First email is enough.** Union first with others in same account.
- **Group by root.** Root is the group leader.
- **Sort emails at the end.** Problem requires sorted emails.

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

| Time | Space | Why |
|------|-------|-----|
| `O(E * alpha(E) + E log E)` | `O(E)` | DSU unions/finds over emails are almost linear. Sorting emails in groups gives `E log E`. We store maps, DSU arrays, and groups. |

`E` is total number of emails.

## 7. Edge Cases & Common Mistakes

- **Same name, different person:** do not merge by name. Only emails connect accounts.
- **Duplicate emails in account:** handle safely; maps/sets help.
- **Forgetting to sort emails:** output requires sorted emails.
- **Not using email owner name:** each group should keep the correct name.
- **Output order:** usually any order is accepted; normalize only for testing.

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

- Merge by shared key? Think DSU.
- Union emails inside same account.
- Group emails by DSU root.
- Sort emails, keep owner name.
- Same name is not enough for merging.

## 10. Interview Tips

- Clarify: "Do we merge by name or by email?" Answer: email.
- Mention DSU and also graph+DFS alternative.
- Explain why first-email union is enough.
- Check the sample with two Johns carefully.
