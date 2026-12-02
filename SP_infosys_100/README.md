# Infosys SP (L3) / DSE - Top 100 Hard DSA Study Pack

**Purpose:** One-file-per-question deep notes for the Infosys SP/DSE coding round pattern.

**Disclaimer:** Infosys does not publish official PYQs. This pack is pattern-based and built from commonly reported SP/DSE topics.

## How to use
- **Priority:** DP -> Graphs -> Arrays/Binary Search -> Strings -> Trees/Heap/Backtracking/Design.
- **Per question:** read problem -> try 10 min -> read brute force -> learn optimal pattern -> run code -> review variations.
- **Target:** 35-40 minutes per hard question; know complexity and edge cases.
- **Each file includes:** problem, 2+ samples, brute force, optimal step-by-step, runnable C++17, complexity, edge cases, 6-10 pattern variations, revision notes, interview tips.


## Single-file walkthrough
- [ALL_100_STEP_BY_STEP.md](ALL_100_STEP_BY_STEP.md) - all 100 questions with sample I/O, procedure, and step-by-step data changes in one place.

## Quick stats
- Total: **100** question notes + this README
- All main C++17 code blocks compiled with `g++ -std=c++17` and ran successfully.

## Arrays, Sliding Window, Two Pointers (14)

| # | Problem | Pattern | File |
|---:|---|---|---|
| 01 | Trapping Rain Water | Arrays/Two Pointers | [01-trapping-rain-water.md](01-trapping-rain-water.md) |
| 02 | Sliding Window Maximum | Sliding Window/Deque | [02-sliding-window-maximum.md](02-sliding-window-maximum.md) |
| 03 | Minimum Window Substring | Sliding Window | [03-minimum-window-substring.md](03-minimum-window-substring.md) |
| 04 | Subarrays with K Different Integers | Sliding Window | [04-subarrays-with-k-different-integers.md](04-subarrays-with-k-different-integers.md) |
| 05 | First Missing Positive | Array/Indexing | [05-first-missing-positive.md](05-first-missing-positive.md) |
| 06 | Median of Two Sorted Arrays | Binary Search | [06-median-of-two-sorted-arrays.md](06-median-of-two-sorted-arrays.md) |
| 07 | Count of Smaller Numbers After Self | Merge Sort/BIT | [07-count-of-smaller-numbers-after-self.md](07-count-of-smaller-numbers-after-self.md) |
| 08 | Reverse Pairs | Merge Sort | [08-reverse-pairs.md](08-reverse-pairs.md) |
| 09 | Largest Rectangle in Histogram | Monotonic Stack | [09-largest-rectangle-in-histogram.md](09-largest-rectangle-in-histogram.md) |
| 10 | Maximal Rectangle | Stack/DP | [10-maximal-rectangle.md](10-maximal-rectangle.md) |
| 11 | Shortest Subarray with Sum at Least K | Prefix Sum/Deque | [11-shortest-subarray-with-sum-at-least-k.md](11-shortest-subarray-with-sum-at-least-k.md) |
| 12 | Max Sum of Rectangle No Larger Than K | Prefix Sum/BST | [12-max-sum-of-rectangle-no-larger-than-k.md](12-max-sum-of-rectangle-no-larger-than-k.md) |
| 13 | Count Subarrays with XOR equal to K | Prefix XOR/Hashing | [13-count-subarrays-with-xor-equal-to-k.md](13-count-subarrays-with-xor-equal-to-k.md) |
| 14 | Longest Substring with At Most K Distinct Characters | Sliding Window | [14-longest-substring-with-at-most-k-distinct-characters.md](14-longest-substring-with-at-most-k-distinct-characters.md) |

## Binary Search (7)

| # | Problem | Pattern | File |
|---:|---|---|---|
| 15 | Split Array Largest Sum | Binary Search on Answer | [15-split-array-largest-sum.md](15-split-array-largest-sum.md) |
| 16 | Aggressive Cows | Binary Search on Answer | [16-aggressive-cows.md](16-aggressive-cows.md) |
| 17 | Painter's Partition / Allocate Books | Binary Search on Answer | [17-painters-partition-allocate-books.md](17-painters-partition-allocate-books.md) |
| 18 | Kth Smallest Element in a Sorted Matrix | Binary Search/Heap | [18-kth-smallest-element-in-sorted-matrix.md](18-kth-smallest-element-in-sorted-matrix.md) |
| 19 | Find K-th Smallest Pair Distance | Binary Search on Answer | [19-find-kth-smallest-pair-distance.md](19-find-kth-smallest-pair-distance.md) |
| 20 | Median in a Row-wise Sorted Matrix | Binary Search | [20-median-in-row-wise-sorted-matrix.md](20-median-in-row-wise-sorted-matrix.md) |
| 21 | Minimize Max Distance to Gas Station | Binary Search on Answer | [21-minimize-max-distance-to-gas-station.md](21-minimize-max-distance-to-gas-station.md) |

## Dynamic Programming (24)

| # | Problem | Pattern | File |
|---:|---|---|---|
| 22 | Edit Distance | 2D String DP | [22-edit-distance.md](22-edit-distance.md) |
| 23 | Regular Expression Matching | 2D String DP | [23-regular-expression-matching.md](23-regular-expression-matching.md) |
| 24 | Wildcard Matching | 2D String DP | [24-wildcard-matching.md](24-wildcard-matching.md) |
| 25 | Longest Palindromic Subsequence | String DP | [25-longest-palindromic-subsequence.md](25-longest-palindromic-subsequence.md) |
| 26 | Palindrome Partitioning II | Interval DP | [26-palindrome-partitioning-ii.md](26-palindrome-partitioning-ii.md) |
| 27 | Burst Balloons | Interval DP | [27-burst-balloons.md](27-burst-balloons.md) |
| 28 | Matrix Chain Multiplication | Interval DP | [28-matrix-chain-multiplication.md](28-matrix-chain-multiplication.md) |
| 29 | Egg Dropping Puzzle | DP/Optimization | [29-egg-dropping-puzzle.md](29-egg-dropping-puzzle.md) |
| 30 | Partition Equal Subset Sum / Min Subset Sum Difference | Knapsack DP | [30-partition-equal-subset-sum.md](30-partition-equal-subset-sum.md) |
| 31 | Target Sum (count ways) | Knapsack DP | [31-target-sum.md](31-target-sum.md) |
| 32 | Russian Doll Envelopes / LIS in O(n log n) | LIS/Binary Search | [32-russian-doll-envelopes-lis.md](32-russian-doll-envelopes-lis.md) |
| 33 | Maximum Profit in Job Scheduling | DP + Binary Search | [33-maximum-profit-in-job-scheduling.md](33-maximum-profit-in-job-scheduling.md) |
| 34 | Best Time to Buy and Sell Stock IV | State DP | [34-best-time-to-buy-and-sell-stock-iv.md](34-best-time-to-buy-and-sell-stock-iv.md) |
| 35 | Distinct Subsequences | 2D String DP | [35-distinct-subsequences.md](35-distinct-subsequences.md) |
| 36 | Interleaving String | 2D String DP | [36-interleaving-string.md](36-interleaving-string.md) |
| 37 | Shortest Common Supersequence | 2D String DP | [37-shortest-common-supersequence.md](37-shortest-common-supersequence.md) |
| 38 | Cherry Pickup | Grid DP | [38-cherry-pickup.md](38-cherry-pickup.md) |
| 39 | Dungeon Game | Grid DP | [39-dungeon-game.md](39-dungeon-game.md) |
| 40 | Longest Valid Parentheses | DP/Stack | [40-longest-valid-parentheses.md](40-longest-valid-parentheses.md) |
| 41 | Word Break II | DP + Backtracking | [41-word-break-ii.md](41-word-break-ii.md) |
| 42 | Decode Ways II | State DP | [42-decode-ways-ii.md](42-decode-ways-ii.md) |
| 43 | Numbers At Most N Given Digit Set (Digit DP) | Digit DP | [43-numbers-at-most-n-given-digit-set.md](43-numbers-at-most-n-given-digit-set.md) |
| 44 | Shortest Path Visiting All Nodes / TSP (Bitmask DP) | Bitmask DP/BFS | [44-shortest-path-visiting-all-nodes.md](44-shortest-path-visiting-all-nodes.md) |
| 45 | Minimum Cost to Cut a Stick | Interval DP | [45-minimum-cost-to-cut-a-stick.md](45-minimum-cost-to-cut-a-stick.md) |

## Graphs (18)

| # | Problem | Pattern | File |
|---:|---|---|---|
| 46 | Word Ladder II | BFS + Backtracking | [46-word-ladder-ii.md](46-word-ladder-ii.md) |
| 47 | Alien Dictionary | Topological Sort | [47-alien-dictionary.md](47-alien-dictionary.md) |
| 48 | Cheapest Flights Within K Stops | BFS/Bellman-Ford | [48-cheapest-flights-within-k-stops.md](48-cheapest-flights-within-k-stops.md) |
| 49 | Network Delay Time (Dijkstra) | Dijkstra | [49-network-delay-time.md](49-network-delay-time.md) |
| 50 | Number of Islands II (DSU) | DSU | [50-number-of-islands-ii.md](50-number-of-islands-ii.md) |
| 51 | Making A Large Island | DSU/Grid | [51-making-a-large-island.md](51-making-a-large-island.md) |
| 52 | Critical Connections in a Network (Bridges) | Tarjan | [52-critical-connections-in-a-network.md](52-critical-connections-in-a-network.md) |
| 53 | Articulation Points | Tarjan | [53-articulation-points.md](53-articulation-points.md) |
| 54 | Strongly Connected Components (Kosaraju/Tarjan) | SCC | [54-strongly-connected-components.md](54-strongly-connected-components.md) |
| 55 | Course Schedule II (Topological Sort) | Topological Sort | [55-course-schedule-ii.md](55-course-schedule-ii.md) |
| 56 | Min Cost to Connect All Points (MST) | MST | [56-min-cost-to-connect-all-points.md](56-min-cost-to-connect-all-points.md) |
| 57 | Swim in Rising Water | Dijkstra/DSU+BS | [57-swim-in-rising-water.md](57-swim-in-rising-water.md) |
| 58 | Shortest Path in Grid with Obstacles Elimination | BFS/State | [58-shortest-path-in-grid-with-obstacles-elimination.md](58-shortest-path-in-grid-with-obstacles-elimination.md) |
| 59 | Find the City with Smallest Number of Neighbors (Floyd-Warshall) | Floyd-Warshall | [59-find-the-city-with-smallest-number-of-neighbors.md](59-find-the-city-with-smallest-number-of-neighbors.md) |
| 60 | Accounts Merge | DSU/Graph | [60-accounts-merge.md](60-accounts-merge.md) |
| 61 | Reconstruct Itinerary | Eulerian Path | [61-reconstruct-itinerary.md](61-reconstruct-itinerary.md) |
| 62 | Number of Ways to Arrive at Destination | Dijkstra+DP | [62-number-of-ways-to-arrive-at-destination.md](62-number-of-ways-to-arrive-at-destination.md) |
| 63 | Minimum Height Trees | Topological Trim | [63-minimum-height-trees.md](63-minimum-height-trees.md) |

## Trees (9)

| # | Problem | Pattern | File |
|---:|---|---|---|
| 64 | Binary Tree Maximum Path Sum | Tree DP | [64-binary-tree-maximum-path-sum.md](64-binary-tree-maximum-path-sum.md) |
| 65 | Serialize and Deserialize Binary Tree | Tree Design | [65-serialize-and-deserialize-binary-tree.md](65-serialize-and-deserialize-binary-tree.md) |
| 66 | Largest BST in Binary Tree | Tree DP | [66-largest-bst-in-binary-tree.md](66-largest-bst-in-binary-tree.md) |
| 67 | Binary Tree Cameras | Greedy Tree DP | [67-binary-tree-cameras.md](67-binary-tree-cameras.md) |
| 68 | Recover Binary Search Tree | BST Inorder | [68-recover-binary-search-tree.md](68-recover-binary-search-tree.md) |
| 69 | Vertical Order Traversal of a Binary Tree | Tree/BFS | [69-vertical-order-traversal-of-a-binary-tree.md](69-vertical-order-traversal-of-a-binary-tree.md) |
| 70 | Time to Burn a Binary Tree / Nodes at Distance K | Tree/Graph BFS | [70-time-to-burn-binary-tree-nodes-at-distance-k.md](70-time-to-burn-binary-tree-nodes-at-distance-k.md) |
| 71 | Construct Tree from Inorder and Postorder | Tree Construction | [71-construct-tree-from-inorder-and-postorder.md](71-construct-tree-from-inorder-and-postorder.md) |
| 72 | Count Complete Tree Nodes | Binary Search/Tree | [72-count-complete-tree-nodes.md](72-count-complete-tree-nodes.md) |

## Heap, Greedy, Intervals (7)

| # | Problem | Pattern | File |
|---:|---|---|---|
| 73 | Merge K Sorted Lists | Heap/Divide&Conquer | [73-merge-k-sorted-lists.md](73-merge-k-sorted-lists.md) |
| 74 | Find Median from Data Stream | Two Heaps | [74-find-median-from-data-stream.md](74-find-median-from-data-stream.md) |
| 75 | IPO | Greedy+Heap | [75-ipo.md](75-ipo.md) |
| 76 | Minimum Number of Refueling Stops | Greedy+Heap/DP | [76-minimum-number-of-refueling-stops.md](76-minimum-number-of-refueling-stops.md) |
| 77 | The Skyline Problem | Sweep Line/Heap | [77-the-skyline-problem.md](77-the-skyline-problem.md) |
| 78 | Smallest Range Covering Elements from K Lists | Heap/Sliding Window | [78-smallest-range-covering-elements-from-k-lists.md](78-smallest-range-covering-elements-from-k-lists.md) |
| 79 | Candy / Task Scheduler (greedy) | Greedy | [79-candy-task-scheduler.md](79-candy-task-scheduler.md) |

## Strings and Tries (7)

| # | Problem | Pattern | File |
|---:|---|---|---|
| 80 | Shortest Palindrome (KMP) | KMP/Prefix Function | [80-shortest-palindrome-kmp.md](80-shortest-palindrome-kmp.md) |
| 81 | Longest Duplicate Substring (rolling hash) | Rolling Hash+BS | [81-longest-duplicate-substring.md](81-longest-duplicate-substring.md) |
| 82 | Longest Palindromic Substring (Manacher) | Manacher | [82-longest-palindromic-substring-manacher.md](82-longest-palindromic-substring-manacher.md) |
| 83 | Word Search II (Trie) | Trie+Backtracking | [83-word-search-ii.md](83-word-search-ii.md) |
| 84 | Maximum XOR of Two Numbers (Trie) | Bit Trie | [84-maximum-xor-of-two-numbers.md](84-maximum-xor-of-two-numbers.md) |
| 85 | Text Justification | String Simulation | [85-text-justification.md](85-text-justification.md) |
| 86 | Sum of Scores of Built Strings (Z-algorithm) | Z-Algorithm | [86-sum-of-scores-of-built-strings-z-algorithm.md](86-sum-of-scores-of-built-strings-z-algorithm.md) |

## Stack and Monotonic Structures (3)

| # | Problem | Pattern | File |
|---:|---|---|---|
| 87 | Sum of Subarray Minimums | Monotonic Stack | [87-sum-of-subarray-minimums.md](87-sum-of-subarray-minimums.md) |
| 88 | Basic Calculator II / III | Stack/Recursion | [88-basic-calculator-ii-iii.md](88-basic-calculator-ii-iii.md) |
| 89 | 132 Pattern | Monotonic Stack | [89-132-pattern.md](89-132-pattern.md) |

## Backtracking (4)

| # | Problem | Pattern | File |
|---:|---|---|---|
| 90 | N-Queens | Backtracking | [90-n-queens.md](90-n-queens.md) |
| 91 | Sudoku Solver | Backtracking | [91-sudoku-solver.md](91-sudoku-solver.md) |
| 92 | Expression Add Operators | Backtracking | [92-expression-add-operators.md](92-expression-add-operators.md) |
| 93 | Partition to K Equal Sum Subsets | Backtracking | [93-partition-to-k-equal-sum-subsets.md](93-partition-to-k-equal-sum-subsets.md) |

## Bit Manipulation and Math (4)

| # | Problem | Pattern | File |
|---:|---|---|---|
| 94 | Single Number II / III | Bit Manipulation | [94-single-number-ii-iii.md](94-single-number-ii-iii.md) |
| 95 | Kth Permutation Sequence | Math/Factorial | [95-kth-permutation-sequence.md](95-kth-permutation-sequence.md) |
| 96 | nCr mod p (modular inverse) | Modular Math | [96-ncr-mod-p.md](96-ncr-mod-p.md) |
| 97 | Count Primes / Segmented Sieve | Number Theory | [97-count-primes-segmented-sieve.md](97-count-primes-segmented-sieve.md) |

## Linked List and Design (3)

| # | Problem | Pattern | File |
|---:|---|---|---|
| 98 | Reverse Nodes in K-Group | Linked List | [98-reverse-nodes-in-k-group.md](98-reverse-nodes-in-k-group.md) |
| 99 | LRU Cache | Design/Hash+DLL | [99-lru-cache.md](99-lru-cache.md) |
| 100 | LFU Cache | Design/Hash+DLL | [100-lfu-cache.md](100-lfu-cache.md) |

## Pattern map (learn these templates)
- **Sliding window:** 2,3,4,14 - variable/fixed window, at-most-k trick.
- **Binary search on answer:** 15,16,17,19,21 - feasibility check + min/max answer.
- **2D string DP:** 22,23,24,35,36,37 - `dp[i][j]` over prefixes.
- **Interval/partition DP:** 26,27,28,45 - split at k.
- **Knapsack/subset DP:** 30,31 - sum/ways DP.
- **Graph templates:** BFS, Dijkstra, DSU, Tarjan, topo sort, MST, Floyd-Warshall.
- **Tree DP:** 64,66,67 - return info upward, update global answer.
- **Monotonic stack:** 9,10,87,89 - next smaller/greater, contribution.
- **String algorithms:** KMP, rolling hash, Manacher, Trie, Z-algorithm.
- **Design:** 99,100 - hash map + doubly linked list / freq lists.
