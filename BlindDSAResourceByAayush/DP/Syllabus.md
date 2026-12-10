# **Complete Dynamic Programming (DP) Master Syllabus — Infosys L3 Preparation**

Your goal is not merely to learn standard DP questions. The goal is to develop the ability to recognize, formulate, optimize, and solve **unfamiliar and extremely difficult Dynamic Programming problems using Python**.

For Infosys L3 preparation, I recommend covering DP in a structured progression:

1. Mathematical foundations and DP fundamentals.
2. State identification and recurrence formulation.
3. Classical DP patterns.
4. Intermediate and advanced DP patterns.
5. Optimization techniques.
6. Multidimensional and state-compression DP.
7. Complex problem combinations.
8. Interview-level and competitive-programming-level challenges.

This syllabus is exclusively for **Dynamic Programming**. It does not include separate DSA topics such as graphs, trees, arrays, or strings as independent preparation modules. When they appear, they will be covered only as part of DP problem patterns.

# **PART 1 — DP FUNDAMENTALS**



Foundation

Must master



This section builds the thinking process required to solve any DP problem.

| No. | Concept                    | What you must cover                                                         |
| --- | -------------------------- | --------------------------------------------------------------------------- |
| 1   | Introduction to DP         | What is DP, why DP is needed, overlapping subproblems, optimal substructure |
| 2   | DP vs Recursion            | Recursive solutions vs DP solutions                                         |
| 3   | DP vs Divide and Conquer   | Differences and use cases                                                   |
| 4   | DP vs Greedy               | When greedy fails and DP succeeds                                           |
| 5   | State Space                | What is a DP state?                                                         |
| 6   | State Definition           | Defining states mathematically                                              |
| 7   | State Variables            | Index, capacity, sum, position, mask, previous choice, etc.                 |
| 8   | State Transition           | How to move from one state to another                                       |
| 9   | Base Cases                 | Identifying correct initialization                                          |
| 10  | Recurrence Relations       | Formulating mathematical recurrences                                        |
| 11  | Memoization                | Top-down DP                                                                 |
| 12  | Tabulation                 | Bottom-up DP                                                                |
| 13  | Memoization vs Tabulation  | Differences, advantages, disadvantages                                      |
| 14  | State Dependencies         | Understanding dependency relationships                                      |
| 15  | Evaluation Order           | Determining correct computation order                                       |
| 16  | DP Initialization          | Initializing 1D, 2D and multidimensional DP                                 |
| 17  | Answer Extraction          | Finding the final answer from the DP table                                  |
| 18  | Complexity Analysis        | Time and space complexity of DP                                             |
| 19  | Recursion Tree Analysis    | Understanding recursive state expansion                                     |
| 20  | Impossible States          | Representing unreachable states                                             |
| 21  | Reconstruction             | Recovering the actual solution, not just its value                          |
| 22  | Multiple Optimal Solutions | Counting or recovering different optimal solutions                          |
| 23  | DP Invariants              | Understanding what each state guarantees                                    |
| 24  | State Minimization         | Removing unnecessary state variables                                        |

**Target:** You should be able to look at a new problem and identify whether it can be solved using DP, what the state should represent, and how to formulate the transition.

# **PART 2 — BASIC 1D DYNAMIC PROGRAMMING**

Foundation

These are the first patterns you should master.

| No. | Pattern                              | Concepts and variations                      |
| --- | ------------------------------------ | -------------------------------------------- |
| 1   | Fibonacci DP                         | Basic recurrence, memoization, tabulation    |
| 2   | Climbing Stairs                      | 1-step, 2-step, K-step variations            |
| 3   | Minimum Cost Climbing Stairs         | Minimum-cost state transitions               |
| 4   | Frog Jump                            | Minimum energy, variable jump lengths        |
| 5   | Frog Jump with K Distance            | Generalized transitions                      |
| 6   | House Robber                         | Take or not take                             |
| 7   | House Robber II                      | Circular arrangement                         |
| 8   | Maximum Sum of Non-Adjacent Elements | Selection-based DP                           |
| 9   | Maximum Subarray                     | DP formulation and Kadane connection         |
| 10  | Maximum Product Subarray             | Tracking maximum and minimum                 |
| 11  | Decode Ways                          | Counting valid interpretations               |
| 12  | Integer Break                        | Partitioning an integer                      |
| 13  | Perfect Squares                      | Minimum number of squares                    |
| 14  | Min Cost to Reach End                | Minimum-cost path in a linear state space    |
| 15  | Number of Ways to Reach Target       | Counting transitions                         |
| 16  | Jump Game Variations                 | Reachability and minimum jumps               |
| 17  | Minimum Jumps with Constraints       | Restricted transitions                       |
| 18  | Weighted Selection                   | Maximum value under selection constraints    |
| 19  | Linear Partition DP                  | Splitting a sequence                         |
| 20  | DP with Previous Choice              | State depending on the last selected element |

### **Important variations to practice**

- Maximum vs minimum DP.
- Count the number of ways.
- Check whether a solution exists.
- Recover the chosen elements.
- Exactly K selections.
- At most K selections.
- Mandatory selection.
- Forbidden consecutive selections.
- Circular selection.
- Variable jump lengths.
- Weighted transitions.

# **PART 3 — GRID AND 2D DYNAMIC PROGRAMMING**

Foundation to Intermediate

| No. | Pattern                             | Concepts and variations                 |
| --- | ----------------------------------- | --------------------------------------- |
| 1   | Grid Unique Paths                   | Counting paths                          |
| 2   | Unique Paths with Obstacles         | Blocked cells                           |
| 3   | Minimum Path Sum                    | Minimum-cost traversal                  |
| 4   | Maximum Path Sum                    | Maximum-cost traversal                  |
| 5   | Triangle Minimum Path Sum           | Variable-width state space              |
| 6   | Falling Path Sum                    | Vertical and diagonal transitions       |
| 7   | Maximum Falling Path Sum            | Maximization                            |
| 8   | Two-Agent Grid DP                   | Simultaneous movement                   |
| 9   | Cherry Pickup                       | Multiple traversal optimization         |
| 10  | Cherry Pickup II                    | Two independent positions               |
| 11  | Grid with Variable Moves            | Restricted movement                     |
| 12  | Grid with Multiple Constraints      | Additional state dimensions             |
| 13  | Paths with Limited Obstacles        | Obstacle-removal budget                 |
| 14  | Grid with Limited Direction Changes | Direction as a state                    |
| 15  | Grid with Exactly K Moves           | Step-count constraints                  |
| 16  | Grid with Diagonal Movement         | Expanded transition rules               |
| 17  | Maximum Points Collection           | Multiple agents and rewards             |
| 18  | Grid DP with Bitmask                | Tracking visited or selected cells      |
| 19  | Grid DP with Probability            | Probability distribution over positions |
| 20  | Grid DP with State Compression      | Optimizing memory                       |

### **Advanced grid variations**

- Minimum cost with exactly K obstacles removed.
- Maximum reward with limited moves.
- Two agents collecting maximum rewards.
- Minimum path with direction-change penalties.
- Counting paths satisfying a given condition.
- Path optimization with checkpoints.
- Path optimization with limited resources.
- Multi-dimensional grid states.

# **PART 4 — KNAPSACK DP**

Extremely important

Knapsack is one of the most important DP families. You should master every variation.

| No. | Pattern                                | Concepts and variations            |
| --- | -------------------------------------- | ---------------------------------- |
| 1   | 0/1 Knapsack                           | Each item selected at most once    |
| 2   | Fractional Knapsack Comparison         | Why it is not ordinary DP          |
| 3   | Unbounded Knapsack                     | Unlimited item selection           |
| 4   | Bounded Knapsack                       | Limited item quantities            |
| 5   | Subset Sum                             | Whether a target sum is possible   |
| 6   | Count Subsets with Sum K               | Counting subsets                   |
| 7   | Equal Sum Partition                    | Partitioning into equal sums       |
| 8   | Minimum Subset Sum Difference          | Closest partition                  |
| 9   | Target Sum                             | Positive and negative assignments  |
| 10  | Count Partitions with Given Difference | Transformation of constraints      |
| 11  | Coin Change I                          | Minimum number of coins            |
| 12  | Coin Change II                         | Number of combinations             |
| 13  | Minimum Coins                          | Optimization                       |
| 14  | Rod Cutting                            | Unbounded selection                |
| 15  | Minimum Cost to Cut a Rod              | Partition optimization             |
| 16  | Maximum Profit with Weight Constraint  | Value maximization                 |
| 17  | Multi-Constraint Knapsack              | Weight and volume constraints      |
| 18  | Multiple Knapsack                      | Multiple capacities                |
| 19  | Group Knapsack                         | Select at most one from each group |
| 20  | Dependency Knapsack                    | Item selection dependencies        |
| 21  | Multiple Choice Knapsack               | One option from each category      |
| 22  | Exact Weight Knapsack                  | Exact capacity requirement         |
| 23  | Knapsack with Cardinality              | Exactly K or at most K items       |
| 24  | Knapsack with Negative Values          | Complex state handling             |
| 25  | Knapsack with Reconstruction           | Recovering selected items          |

### **Advanced knapsack variations**

- 0/1 knapsack with exactly K items.
- Knapsack with two capacities.
- Knapsack with three constraints.
- Knapsack with mandatory items.
- Knapsack with mutually exclusive items.
- Knapsack with prerequisite dependencies.
- Knapsack with minimum number of selected items.
- Knapsack with maximum number of selected items.
- Knapsack with item groups.
- Knapsack with bounded multiplicities.
- Knapsack with large capacity and small values.
- Knapsack with large values and small capacity.

# **PART 5 — STRING DYNAMIC PROGRAMMING**

Extremely important

String DP is particularly important because many difficult problems are based on transformations, matching, and subsequences.

| No. | Pattern                                     | Concepts and variations         |
| --- | ------------------------------------------- | ------------------------------- |
| 1   | Longest Common Subsequence (LCS)            | Standard 2D DP                  |
| 2   | Print LCS                                   | Reconstruction                  |
| 3   | Longest Common Substring                    | Contiguous matching             |
| 4   | Shortest Common Supersequence               | Combining two strings           |
| 5   | Minimum Insertions to Make Palindrome       | Palindrome transformation       |
| 6   | Minimum Deletions to Make Palindrome        | LCS-based transformation        |
| 7   | Longest Palindromic Subsequence             | Palindrome DP                   |
| 8   | Longest Palindromic Substring               | Interval-based approach         |
| 9   | Edit Distance                               | Insert, delete, replace         |
| 10  | Wildcard Matching                           | Pattern matching                |
| 11  | Regular Expression Matching                 | Pattern matching with operators |
| 12  | Distinct Subsequences                       | Counting subsequences           |
| 13  | Interleaving Strings                        | Multiple-source selection       |
| 14  | Minimum ASCII Delete Sum                    | Weighted string transformations |
| 15  | Delete Operation for Two Strings            | Minimum deletion                |
| 16  | Shortest Common Supersequence Length        | LCS relationship                |
| 17  | Word Break                                  | Dictionary segmentation         |
| 18  | Word Break II                               | Generating valid segmentations  |
| 19  | Palindrome Partitioning                     | Partition DP                    |
| 20  | Minimum Palindrome Cuts                     | Minimum partition count         |
| 21  | Count Palindromic Substrings                | Counting intervals              |
| 22  | Count Distinct Subsequences                 | Subsequence counting            |
| 23  | String Compression DP                       | Minimum encoded length          |
| 24  | Minimum Insertions and Deletions            | String conversion               |
| 25  | Longest Repeating Subsequence               | Repeated subsequence            |
| 26  | Scramble String                             | Recursive interval DP           |
| 27  | Minimum Cost to Convert Strings             | Weighted transformations        |
| 28  | Longest Common Subsequence of Three Strings | 3D DP                           |
| 29  | DP on Multiple Strings                      | Three or more input sequences   |
| 30  | Constrained Subsequence Matching            | State-dependent matching        |

### **Advanced string DP variations**

- Count distinct ways to transform one string into another.
- Minimum cost to convert a string into a target.
- Longest subsequence satisfying multiple conditions.
- Minimum deletions to satisfy a pattern.
- String matching with optional wildcards.
- Palindrome partitioning with minimum cost.
- Count all valid palindrome partitions.
- Find the K-th lexicographically smallest valid subsequence.
- String segmentation with minimum number of words.
- String segmentation with maximum total score.

# **PART 6 — SUBSEQUENCE DYNAMIC PROGRAMMING**

Extremely important

This is a separate pattern family from ordinary string DP. It includes sequences of numbers, characters, and other ordered elements.

| No. | Pattern                                   | Concepts and variations       |
| --- | ----------------------------------------- | ----------------------------- |
| 1   | Longest Increasing Subsequence (LIS)      | Basic LIS                     |
| 2   | LIS using Tabulation                      | O(N²) approach                |
| 3   | LIS using Binary Search                   | O(N log N) approach           |
| 4   | Print LIS                                 | Reconstruction                |
| 5   | Number of LIS                             | Counting optimal subsequences |
| 6   | Longest Decreasing Subsequence            | Reverse ordering              |
| 7   | Longest Non-Decreasing Subsequence        | Duplicate handling            |
| 8   | Longest Bitonic Subsequence               | Increasing then decreasing    |
| 9   | Maximum Sum Increasing Subsequence        | Weighted LIS                  |
| 10  | Minimum Removals to Make Mountain Array   | LIS and LDS                   |
| 11  | Largest Divisible Subset                  | Divisibility-based LIS        |
| 12  | Longest String Chain                      | Ordered string transitions    |
| 13  | Russian Doll Envelopes                    | Multidimensional LIS          |
| 14  | Building Bridges                          | Sorting and LIS               |
| 15  | Weighted Increasing Subsequence           | Maximum weighted selection    |
| 16  | Increasing Subsequence with K Constraints | Restricted transitions        |
| 17  | LIS with Mandatory Elements               | Constrained subsequence       |
| 18  | LIS with Forbidden Elements               | Restricted selection          |
| 19  | Maximum Length Valid Subsequence          | Custom transition rules       |
| 20  | K-th Increasing Subsequence               | Counting and ranking          |

### **Advanced subsequence variations**

- Longest subsequence with alternating parity.
- Longest subsequence with alternating signs.
- Longest subsequence with bounded differences.
- Longest subsequence with maximum sum.
- Longest subsequence with minimum cost.
- Count subsequences satisfying a mathematical condition.
- Longest subsequence with at most K changes.
- Longest subsequence with exactly K changes.
- Longest subsequence with limited distinct values.
- Longest subsequence satisfying multiple constraints.

# **PART 7 — INTERVAL AND RANGE DP**

Advanced

Interval DP is essential for solving difficult partitioning and range-based optimization problems.

| No. | Pattern                            | Concepts and variations        |
| --- | ---------------------------------- | ------------------------------ |
| 1   | Matrix Chain Multiplication        | Optimal multiplication order   |
| 2   | Burst Balloons                     | Interval maximization          |
| 3   | Minimum Cost to Cut a Stick        | Optimal cutting                |
| 4   | Palindrome Partitioning            | Interval partitioning          |
| 5   | Boolean Parenthesization           | Counting valid expressions     |
| 6   | Scramble String                    | Splitting intervals            |
| 7   | Optimal Binary Search Tree         | Weighted interval optimization |
| 8   | Minimum Score Triangulation        | Polygon partitioning           |
| 9   | Strange Printer                    | Interval compression           |
| 10  | Remove Boxes                       | Three-dimensional interval DP  |
| 11  | Minimum Cost to Merge Stones       | Multi-group merging            |
| 12  | Predict the Winner                 | Game-based interval DP         |
| 13  | Stone Game                         | Strategic interval selection   |
| 14  | Stone Game II                      | Variable-size choices          |
| 15  | Stone Game III                     | Score-difference DP            |
| 16  | Optimal Game Strategy              | Maximum achievable score       |
| 17  | Minimum Operations on Intervals    | Interval transformation        |
| 18  | Maximum Profit from Partitioning   | Partition optimization         |
| 19  | Count Different Parenthesizations  | Expression evaluation          |
| 20  | Minimum Cost Expression Evaluation | Weighted expression splitting  |

### **Advanced interval DP variations**

- Partition an array into exactly K segments.
- Partition an array into at most K segments.
- Minimum cost of merging adjacent intervals.
- Maximum score from removing elements.
- Optimal strategy for two competing players.
- Count all valid ways of partitioning.
- Interval DP with additional state variables.
- Circular interval DP.
- Interval DP with reconstruction.
- Interval DP with optimized split transitions.

# **PART 8 — STOCK BUY AND SELL DP**

Advanced

This is a very important family because the same state-transition idea can be extended to multiple transaction rules.

| No. | Pattern                              | Concepts and variations      |
| --- | ------------------------------------ | ---------------------------- |
| 1   | Best Time to Buy and Sell Stock I    | Single transaction           |
| 2   | Best Time to Buy and Sell Stock II   | Unlimited transactions       |
| 3   | Best Time to Buy and Sell Stock III  | At most two transactions     |
| 4   | Best Time to Buy and Sell Stock IV   | At most K transactions       |
| 5   | Stock with Cooldown                  | Waiting period after selling |
| 6   | Stock with Transaction Fee           | Cost of selling              |
| 7   | Stock with Multiple Restrictions     | Combined constraints         |
| 8   | Stock with Exactly K Transactions    | Exact transaction count      |
| 9   | Stock with Limited Buying Days       | Restricted decisions         |
| 10  | Stock with Multiple Assets           | Multi-dimensional state      |
| 11  | Stock with Holding Cost              | Cost of retaining an asset   |
| 12  | Stock with Variable Transaction Fees | Time-dependent costs         |
| 13  | Stock with Minimum Holding Period    | Holding constraints          |
| 14  | Stock with Mandatory Selling         | Forced transitions           |
| 15  | Stock with Multiple Cooldowns        | Extended state modeling      |

### **Core state dimensions**

- Day index.
- Buying or selling permission.
- Number of transactions remaining.
- Holding or not holding.
- Cooldown status.
- Transaction fee.

# **PART 9 — BITMASK DYNAMIC PROGRAMMING**

Advanced

Bitmask DP is useful when the number of elements is small, but the number of possible combinations is large.

| No. | Pattern                       | Concepts and variations              |
| --- | ----------------------------- | ------------------------------------ |
| 1   | Bitmask Fundamentals for DP   | Representing subsets                 |
| 2   | DP over Subsets               | Processing selected elements         |
| 3   | Traveling Salesperson Problem | Minimum Hamiltonian tour             |
| 4   | Assignment Problem            | Assigning people to tasks            |
| 5   | Minimum Cost Assignment       | Weighted matching                    |
| 6   | Maximum Compatibility Score   | Pairing elements                     |
| 7   | Count Valid Assignments       | Counting combinations                |
| 8   | Hamiltonian Path Counting     | Path construction                    |
| 9   | Shortest Hamiltonian Path     | Minimum-cost traversal               |
| 10  | Set Partition DP              | Dividing into groups                 |
| 11  | Minimum Number of Groups      | Subset partitioning                  |
| 12  | DP over Permutations          | Permutation-based states             |
| 13  | Subset Ordering               | Ordering selected elements           |
| 14  | Bitmask with Additional State | Combining masks and numerical states |
| 15  | SOS DP                        | Sum over subsets                     |
| 16  | Submask Enumeration           | Enumerating submasks                 |
| 17  | Subset Convolution            | Combining subset states              |
| 18  | Profile DP                    | Bitmask representation of boundaries |
| 19  | Broken Profile DP             | Grid tiling                          |
| 20  | Bitmask with Constraints      | Compatibility and exclusions         |

### **Advanced bitmask variations**

- Assign N jobs to N people at minimum cost.
- Find the optimal order of visiting locations.
- Count all valid permutations satisfying constraints.
- Partition elements into minimum valid groups.
- Find minimum cost to cover all required elements.
- Solve grid tiling using profile DP.
- Combine bitmask DP with probability.
- Combine bitmask DP with optimization and counting.

# **PART 10 — TREE-STRUCTURED DYNAMIC PROGRAMMING**

Advanced

Only tree problems that fundamentally use DP are included here.

| No. | Pattern                      | Concepts and variations         |
| --- | ---------------------------- | ------------------------------- |
| 1   | Basic Tree DP                | State definition over subtrees  |
| 2   | Maximum Independent Set      | Select non-adjacent nodes       |
| 3   | Tree Matching DP             | Maximum matching                |
| 4   | Diameter through DP          | Combining child contributions   |
| 5   | Maximum Path Sum             | Best path through a node        |
| 6   | Minimum Vertex Cover         | Minimum node selection          |
| 7   | Subtree Knapsack             | Combining child states          |
| 8   | Tree Partition DP            | Dividing a tree                 |
| 9   | Rerooting DP                 | Changing the root               |
| 10  | DP on Rooted Trees           | Parent-child dependencies       |
| 11  | DP with Node Selection       | Selected/not-selected states    |
| 12  | Tree DP with K Constraints   | Limited selections              |
| 13  | Tree DP with Distances       | Distance-dependent states       |
| 14  | Tree DP with Colors          | Coloring constraints            |
| 15  | Tree DP with Probabilities   | Expected values                 |
| 16  | Tree DP with Multiple States | Complex transitions             |
| 17  | Tree DP with Reconstruction  | Recovering optimal nodes        |
| 18  | Virtual Tree DP              | Advanced compressed tree states |

### **Advanced variations**

- Maximum weighted independent set.
- Minimum cost to dominate every node.
- Count valid tree colorings.
- Minimum operations to satisfy subtree constraints.
- Maximum reward with distance restrictions.
- Rerooting for all-node answers.
- Tree DP combined with knapsack.
- Tree DP combined with bitmask.

# **PART 11 — DAG AND GRAPH-STRUCTURED DP**

Advanced

This section covers DP over directed acyclic dependencies and graph states.

| No. | Pattern                                | Concepts and variations         |
| --- | -------------------------------------- | ------------------------------- |
| 1   | DP on DAG                              | Topological dependency ordering |
| 2   | Longest Path in DAG                    | Maximum path length             |
| 3   | Shortest Path in DAG                   | Minimum path cost               |
| 4   | Number of Paths in DAG                 | Path counting                   |
| 5   | Maximum Weighted Path                  | Weighted optimization           |
| 6   | Minimum Cost Path                      | Cost minimization               |
| 7   | DP on Topological Ordering             | Processing dependencies         |
| 8   | DAG with Multiple Sources              | Multi-source initialization     |
| 9   | DAG with Multiple Destinations         | Multiple final states           |
| 10  | DP on Graph Subsets                    | Combining graph and bitmask     |
| 11  | Hamiltonian Path DP                    | Visiting every vertex           |
| 12  | Counting Hamiltonian Paths             | Counting permutations           |
| 13  | Shortest Supersequence on State Graphs | State-transition optimization   |
| 14  | Probability DP on DAG                  | Probability propagation         |
| 15  | DP on Condensation DAG                 | Component-based states          |

# **PART 12 — PROBABILITY AND EXPECTATION DP**

Advanced

| No. | Pattern                          | Concepts and variations        |
| --- | -------------------------------- | ------------------------------ |
| 1   | Basic Probability DP             | Probability states             |
| 2   | Expected Value DP                | Mathematical expectation       |
| 3   | Dice Throw DP                    | Probability distribution       |
| 4   | Coin Toss DP                     | Success/failure states         |
| 5   | Random Walk DP                   | Position-based probabilities   |
| 6   | Probability of Reaching a Target | Absorbing states               |
| 7   | Expected Number of Operations    | Expected steps                 |
| 8   | Expected Remaining Value         | Expected reward                |
| 9   | Probability of Winning a Game    | Game outcome probability       |
| 10  | Markov Chain DP                  | State transition probabilities |
| 11  | Coupon Collector Variations      | Expected collection time       |
| 12  | Occupancy Probability DP         | Distribution across containers |
| 13  | Probability with Constraints     | Multiple state dimensions      |
| 14  | Probability with Bitmask         | Tracking visited states        |
| 15  | Expected Cost DP                 | Expected optimization cost     |

# **PART 13 — DIGIT DP**

Advanced

Digit DP is a powerful technique for problems involving very large numerical ranges.

| No. | Pattern                                | Concepts and variations                 |
| --- | -------------------------------------- | --------------------------------------- |
| 1   | Digit DP Fundamentals                  | Digit-by-digit state construction       |
| 2   | Tight State                            | Restricting digits using an upper bound |
| 3   | Leading Zeros                          | Handling shorter numbers                |
| 4   | Digit Sum DP                           | Sum of digits                           |
| 5   | Count Numbers with Given Digit Sum     | Counting                                |
| 6   | Numbers with Distinct Digits           | Digit tracking                          |
| 7   | Numbers with Repeated Digits           | Frequency restrictions                  |
| 8   | Numbers with No Adjacent Equal Digits  | Previous digit state                    |
| 9   | Numbers with Forbidden Patterns        | Constraint tracking                     |
| 10  | Numbers Divisible by K                 | Modulo state                            |
| 11  | Numbers with Digit Product Constraints | Product tracking                        |
| 12  | Numbers with Alternating Digits        | Position-dependent constraints          |
| 13  | Sum of All Valid Numbers               | Aggregation                             |
| 14  | Count Numbers in Range [L, R]          | Range transformation                    |
| 15  | Digit DP with Bitmask                  | Tracking used digits                    |
| 16  | Digit DP with Multiple Constraints     | Complex states                          |
| 17  | Digit DP with Automata                 | Pattern recognition                     |
| 18  | K-th Valid Number                      | Counting and reconstruction             |

### **Difficult digit DP variations**

- Count numbers whose digit sum is divisible by K.
- Count numbers with no consecutive equal digits.
- Count numbers with exactly K distinct digits.
- Count numbers containing a specific digit pattern.
- Count numbers whose adjacent digits satisfy a condition.
- Find the sum of all valid numbers in a range.
- Find the K-th number satisfying multiple digit restrictions.

# **PART 14 — ADVANCED OPTIMIZATION TECHNIQUES**

Expert level

This section separates someone who can solve standard DP from someone who can handle difficult optimization problems.

| No. | Technique                          | What you must master                  |
| --- | ---------------------------------- | ------------------------------------- |
| 1   | Space Optimization                 | Reducing dimensions                   |
| 2   | Rolling Array DP                   | Maintaining only necessary rows       |
| 3   | State Compression                  | Removing redundant states             |
| 4   | Monotonic Queue Optimization       | Optimizing sliding-window transitions |
| 5   | Monotonic Stack DP                 | Stack-based transition optimization   |
| 6   | Prefix Sum Optimization            | Reducing repeated summations          |
| 7   | Suffix Sum Optimization            | Efficient range aggregation           |
| 8   | Binary Search + DP                 | Optimizing decision boundaries        |
| 9   | Coordinate Compression + DP        | Reducing state ranges                 |
| 10  | Divide and Conquer DP Optimization | Reducing partition transitions        |
| 11  | Knuth Optimization                 | Optimizing interval DP                |
| 12  | Convex Hull Trick                  | Optimizing linear transitions         |
| 13  | Li Chao Tree DP                    | Dynamic line queries                  |
| 14  | SMAWK Optimization                 | Finding row minima efficiently        |
| 15  | Bitset Optimization                | Fast subset-sum operations            |
| 16  | Matrix Exponentiation DP           | Accelerating repeated transitions     |
| 17  | Linear Recurrence Optimization     | Fast recurrence evaluation            |
| 18  | Fast Walsh-Hadamard Transform      | XOR/OR/AND convolution                |
| 19  | FFT-Based DP Optimization          | Polynomial convolution                |
| 20  | Generating Functions               | Counting combinatorial structures     |
| 21  | Meet-in-the-Middle DP              | Splitting state spaces                |
| 22  | Sparse DP                          | Processing only reachable states      |
| 23  | Offline DP Optimization            | Reordering queries and transitions    |
| 24  | Parallel Binary Search with DP     | Answering multiple threshold queries  |

# **PART 15 — ADVANCED COMBINATORIAL DP**

Expert level

| No. | Pattern                      | Concepts and variations           |
| --- | ---------------------------- | --------------------------------- |
| 1   | Counting Partitions          | Integer partitions                |
| 2   | Set Partition DP             | Partitioning distinct elements    |
| 3   | Stirling Numbers DP          | Counting partitions into groups   |
| 4   | Catalan Number DP            | Parenthesization and structures   |
| 5   | Derangement DP               | Permutations with restrictions    |
| 6   | Inclusion-Exclusion + DP     | Counting with exclusions          |
| 7   | Permutation DP               | Counting constrained permutations |
| 8   | Matching DP                  | Pairing elements                  |
| 9   | Subset Counting DP           | Counting valid subsets            |
| 10  | Multiset DP                  | Handling repeated elements        |
| 11  | Combinatorial Probability DP | Counting and probability          |
| 12  | Partition Function DP        | Integer decomposition             |
| 13  | Non-crossing Matching DP     | Interval-based matching           |
| 14  | Counting Trees DP            | Combinatorial structures          |
| 15  | Restricted Composition DP    | Ordered integer decompositions    |

# **PART 16 — GAME THEORY DP**

Expert level

| No. | Pattern                          | Concepts and variations            |
| --- | -------------------------------- | ---------------------------------- |
| 1   | Introduction to Game DP          | State and winning/losing positions |
| 2   | Minimax DP                       | Maximizing and minimizing players  |
| 3   | Optimal Play DP                  | Best strategy                      |
| 4   | Stone Game Family                | Competitive selection              |
| 5   | Nim Variations                   | Winning-state DP                   |
| 6   | Grundy Numbers                   | Sprague-Grundy theory              |
| 7   | XOR-Based Game DP                | Nim-sum relationships              |
| 8   | Interval Game DP                 | Optimal decisions over ranges      |
| 9   | Take-Away Games                  | Restricted move sets               |
| 10  | Multi-Pile Games                 | Multiple independent piles         |
| 11  | Games with Multiple Actions      | Complex transitions                |
| 12  | Games with Costs                 | Minimum or maximum score           |
| 13  | Games with Probability           | Stochastic game states             |
| 14  | Games with Limited Turns         | Turn-dependent DP                  |
| 15  | Games with Imperfect Information | Advanced state modeling            |

# **PART 17 — AUTOMATON AND ADVANCED STATE DP**

Expert level

| No. | Pattern                     | Concepts and variations              |
| --- | --------------------------- | ------------------------------------ |
| 1   | Finite State Machine DP     | State-machine modeling               |
| 2   | DP over Automata            | Automaton-state transitions          |
| 3   | Aho-Corasick + DP           | Multiple pattern constraints         |
| 4   | KMP Automaton + DP          | Prefix-state transitions             |
| 5   | Regular Language Counting   | Counting accepted strings            |
| 6   | Forbidden Substring DP      | Avoiding patterns                    |
| 7   | Required Pattern DP         | Ensuring pattern occurrence          |
| 8   | Multiple Pattern DP         | Several simultaneous conditions      |
| 9   | State Transition Matrix     | Matrix-based transitions             |
| 10  | DP with Modular Constraints | Remainder states                     |
| 11  | DP with Last K Elements     | Limited history                      |
| 12  | DP with History Compression | Storing only relevant history        |
| 13  | Product State DP            | Combining independent state machines |
| 14  | Automaton + Digit DP        | Digit restrictions                   |
| 15  | Automaton + Counting DP     | Counting accepted sequences          |

# **PART 18 — EXPECTED ADVANCED PROBLEM COMBINATIONS**

Expert / Very Hard

The most difficult DP questions often combine two or more patterns. You must practice recognizing these combinations rather than treating every question as an entirely new technique.

| No. | Combination                  | What to practice                         |
| --- | ---------------------------- | ---------------------------------------- |
| 1   | Knapsack + Bitmask           | Resource allocation with subset tracking |
| 2   | Knapsack + Tree DP           | Resource allocation across subtrees      |
| 3   | Knapsack + Group Constraints | Selection with category restrictions     |
| 4   | LIS + Binary Search          | Optimized subsequence DP                 |
| 5   | LIS + Fenwick Tree           | Efficient prefix maximum queries         |
| 6   | LIS + Segment Tree           | Range-based transition optimization      |
| 7   | String DP + Bitmask          | String constraints with subset tracking  |
| 8   | String DP + Automaton        | Pattern-constrained transformations      |
| 9   | Digit DP + Bitmask           | Tracking distinct digits                 |
| 10  | Digit DP + Automaton         | Pattern-constrained number counting      |
| 11  | Interval DP + Bitmask        | Partitioning with subset conditions      |
| 12  | Interval DP + Game Theory    | Optimal competitive decisions            |
| 13  | Tree DP + Rerooting          | Answers for every possible root          |
| 14  | Tree DP + Knapsack           | Resource allocation in subtrees          |
| 15  | Tree DP + Bitmask            | Small-state combinations per node        |
| 16  | DAG DP + Bitmask             | Dependency and subset constraints        |
| 17  | Probability DP + Bitmask     | Random processes with visited states     |
| 18  | Probability DP + Game Theory | Stochastic decision-making               |
| 19  | DP + Binary Search           | Optimization over an answer threshold    |
| 20  | DP + Monotonic Queue         | Restricted transition windows            |
| 21  | DP + Convex Hull Trick       | Linear-function optimization             |
| 22  | DP + Divide and Conquer      | Optimized partitioning                   |
| 23  | DP + Matrix Exponentiation   | Large transition counts                  |
| 24  | DP + Coordinate Compression  | Large value ranges                       |
| 25  | DP + Segment Tree            | Dynamic transition queries               |
| 26  | DP + Fenwick Tree            | Prefix aggregation                       |
| 27  | DP + Meet in the Middle      | Exponential state-space reduction        |
| 28  | DP + Inclusion-Exclusion     | Complex counting                         |
| 29  | DP + Generating Functions    | Advanced combinatorial counting          |
| 30  | DP + Multiple Constraints    | Multi-dimensional optimization           |

# **PART 19 — DP PROBLEM-SOLVING PATTERNS YOU MUST RECOGNIZE**

This is one of the most important sections. Learn these patterns independently of individual problem names.

| No. | Pattern                             | Recognition signal                           |
| --- | ----------------------------------- | -------------------------------------------- |
| 1   | Take / Not Take                     | Each element has a selection decision        |
| 2   | Pick One of Multiple Choices        | Multiple transitions per state               |
| 3   | Minimum / Maximum Cost              | Optimization objective                       |
| 4   | Count the Number of Ways            | Counting valid configurations                |
| 5   | Boolean DP                          | Existence of a valid configuration           |
| 6   | Prefix DP                           | Answer depends on previous prefixes          |
| 7   | Suffix DP                           | Answer depends on remaining suffix           |
| 8   | Two-Index DP                        | Two positions evolve together                |
| 9   | Previous-State DP                   | Current decision depends on prior choice     |
| 10  | Last-Selected DP                    | Transition depends on the last selected item |
| 11  | Capacity DP                         | Remaining resources determine feasibility    |
| 12  | Partition DP                        | Divide input into segments                   |
| 13  | Interval DP                         | Optimize over subintervals                   |
| 14  | Subset DP                           | Selected elements determine state            |
| 15  | Permutation DP                      | Ordering determines state                    |
| 16  | Digit DP                            | Process a number digit by digit              |
| 17  | Tree DP                             | Subtree results combine                      |
| 18  | DAG DP                              | Dependencies form an acyclic state graph     |
| 19  | Probability DP                      | Transition probabilities                     |
| 20  | Game DP                             | Opponent's optimal response                  |
| 21  | State Machine DP                    | Finite decision states                       |
| 22  | Profile DP                          | Small boundary configuration                 |
| 23  | Rerooting DP                        | Answers depend on root choice                |
| 24  | Multi-Agent DP                      | Several positions evolve simultaneously      |
| 25  | Resource-Constrained DP             | Multiple limited resources                   |
| 26  | History-Dependent DP                | Previous choices affect future decisions     |
| 27  | DP with Reconstruction              | Actual optimal configuration required        |
| 28  | DP with Counting Optimal Solutions  | Count solutions attaining the optimum        |
| 29  | DP with Lexicographical Constraints | Ordering among valid solutions               |
| 30  | DP with Dynamic Transitions         | Transition structure changes over time       |

# **PART 20 — QUESTION DIFFICULTY AND PRACTICE CLASSIFICATION**

You should not practice randomly. Divide your problem-solving journey into these levels.

**Level 1 — Beginner**

Foundation

- Fibonacci and climbing stairs.
- Basic 1D DP.
- Basic grid DP.
- Simple take/not-take.
- Basic memoization and tabulation.

**Level 2 — Easy to Medium**

Core

- 0/1 and unbounded knapsack.
- Subset sum and partition.
- Basic LCS and LIS.
- Minimum and maximum path problems.
- Basic stock DP.

**Level 3 — Medium to Hard**

Intermediate

- Advanced string DP.
- Interval DP.
- Multi-dimensional DP.
- Bitmask fundamentals.
- Tree DP.
- DP reconstruction.
- Complex constraints.

**Level 4 — Hard**

Advanced

- Digit DP.
- Advanced bitmask DP.
- Rerooting DP.
- Probability DP.
- Game theory DP.
- DP with multiple combined constraints.
- Optimization of state transitions.

**Level 5 — Very Hard / Expert**

Expert

- Convex Hull Trick.
- Divide and Conquer DP.
- Knuth Optimization.
- SOS DP.
- Profile DP.
- Automaton DP.
- Advanced combinatorial DP.
- Complex hybrid DP problems.

# **PART 21 — PYTHON-SPECIFIC DP MASTERY**

Since Python is your programming language, these are the implementation concepts you must cover separately while learning the patterns.

| No. | Concept                   | What to master                 |
| --- | ------------------------- | ------------------------------ |
| 1   | Python Recursion          | Recursive function design      |
| 2   | Recursion Limits          | Deep recursion handling        |
| 3   | `functools.lru_cache`     | Memoization                    |
| 4   | `functools.cache`         | Unbounded memoization          |
| 5   | `@cache`                  | Clean top-down DP              |
| 6   | Lists as DP Tables        | 1D, 2D and 3D DP               |
| 7   | Dictionary-Based DP       | Sparse state storage           |
| 8   | Tuple-Based States        | Complex state representation   |
| 9   | Nested Lists              | Multidimensional DP            |
| 10  | List Comprehensions       | Efficient table initialization |
| 11  | In-place DP               | Memory optimization            |
| 12  | Rolling Arrays            | Space reduction                |
| 13  | Bitwise Operators         | Bitmask DP                     |
| 14  | Integer Bitsets           | Fast subset operations         |
| 15  | `collections.defaultdict` | Sparse transitions             |
| 16  | `collections.deque`       | Monotonic queue optimization   |
| 17  | `bisect`                  | Binary search-based DP         |
| 18  | `heapq`                   | Heap-assisted state processing |
| 19  | `math.inf`                | Unreachable/minimum states     |
| 20  | Modular Arithmetic        | Counting DP                    |
| 21  | Python Integer Behavior   | Large integer handling         |
| 22  | Memory Complexity         | Python object overhead         |
| 23  | Time Complexity           | Identifying TLE risks          |
| 24  | Fast Input Handling       | Large DP test cases            |
| 25  | Recursion vs Iteration    | Performance trade-offs         |

# **PART 22 — DP TESTING AND EDGE-CASE MASTERY**

A solution that works on sample tests is not necessarily a strong solution. You must systematically practice the following cases.

| No. | Test category             | What to test                                                                           |
| --- | ------------------------- | -------------------------------------------------------------------------------------- |
| 1   | Minimum input             | Smallest valid input                                                                   |
| 2   | Maximum input             | Upper constraint limits                                                                |
| 3   | Empty input               | If allowed                                                                             |
| 4   | Single element            | One-state edge cases                                                                   |
| 5   | All zeros                 | Zero-value transitions                                                                 |
| 6   | All negative values       | Negative-state handling                                                                |
| 7   | Duplicate elements        | Repeated values                                                                        |
| 8   | Strictly increasing       | Ordered input                                                                          |
| 9   | Strictly decreasing       | Reverse ordering                                                                       |
| 10  | Large repeated values     | State collisions                                                                       |
| 11  | Impossible solution       | Unreachable target                                                                     |
| 12  | Multiple optimal answers  | Tie handling                                                                           |
| 13  | Large answer              | Integer overflow considerations in other languages; Python handles arbitrary precision |
| 14  | Exact constraint boundary | Exactly K / capacity                                                                   |
| 15  | Off-by-one errors         | State and index boundaries                                                             |
| 16  | Memory stress             | Large multidimensional states                                                          |
| 17  | Recursion depth           | Deep recursive dependencies                                                            |
| 18  | Modulo edge cases         | Counting under modulus                                                                 |
| 19  | Reconstruction errors     | Incorrect parent/state tracking                                                        |
| 20  | Adversarial cases         | Inputs designed to break naive solutions                                               |

# **Recommended study order**

Do not attempt all 22 parts simultaneously. Follow this sequence:

| Phase | Topics                       | Priority  |
| ----- | ---------------------------- | --------- |
| 1     | DP fundamentals + 1D DP      | Essential |
| 2     | Grid DP + Knapsack           | Essential |
| 3     | String DP + Subsequence DP   | Essential |
| 4     | Stock DP + Interval DP       | Very high |
| 5     | Bitmask DP + Tree DP         | High      |
| 6     | DAG DP + Probability DP      | High      |
| 7     | Digit DP + Game DP           | High      |
| 8     | Optimization techniques      | Advanced  |
| 9     | Combinatorial + Automaton DP | Expert    |
| 10    | Hybrid DP problems           | Expert    |

## **How many problems should you target?**

For serious preparation, use this as a target rather than a guarantee of placement success.

| Difficulty                   | Target questions |
| ---------------------------- | ---------------- |
| Easy                         | 40               |
| Medium                       | 70               |
| Hard                         | 60               |
| Very Hard                    | 40               |
| Expert / Unseen combinations | 30               |
| **Total**                    | **240**          |

The number matters less than whether you can independently derive the recurrence and solve a new variation without memorizing an existing solution.

# **Your DP mastery checklist**

**DP preparation tracker**

# **0%**

0 of 29 concepts completed

**Fundamentals**

DP recognition and optimal substructure

State design and recurrence formulation

Memoization and tabulation

Complexity analysis and reconstruction

**Core patterns**

1D DP

Grid and 2D DP

Knapsack DP

String DP

Subsequence DP

Stock DP

Interval DP

**Advanced patterns**

Bitmask DP

Tree DP and rerooting

DAG DP

Probability DP

Digit DP

Game theory DP

**Expert patterns**

State compression and profile DP

Divide and Conquer Optimization

Knuth Optimization

Convex Hull Trick

SOS DP and subset convolution

Automaton DP

Hybrid DP problems

**Python implementation**

Top-down and bottom-up implementation

Cache and sparse states

Bitmask and optimized transitions

Memory and time optimization

Edge cases and reconstruction

Reset tracker

## **My recommendation for your Infosys L3 preparation**

Three things should be non-negotiable:

1. **Do not memorize DP solutions.** Learn how to derive states and transitions from problem statements.
2. **Practice variations of the same pattern.** For example, after mastering 0/1 knapsack, solve exact-K, bounded, grouped, multidimensional, and reconstruction variations.
3. **Practice unseen combinations.** A difficult assessment problem may combine two or three familiar DP patterns with an unfamiliar constraint.

**One important distinction:** This is an exhaustive learning roadmap, not a claim that every expert-level technique is equally likely to appear in Infosys L3. Prioritize the core patterns first, then progress to the advanced material.

The next stage should be to take **Part 1: DP Fundamentals** and turn it into a dedicated preparation resource with detailed concepts, pattern recognition rules, progressively difficult questions, edge cases, and Python implementations—without mixing in other DSA topics.