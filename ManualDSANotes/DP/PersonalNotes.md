# DP
## P1 : Basic 1d DP

# **PART 2 — BASIC 1D DYNAMIC PROGRAMMING (Complete Master Preparation)**

<!-- 
## **1. What exactly is 1D DP?**

1D Dynamic Programming means that the primary DP state is represented using one index or one position.

For example:

\\[ dp[i] = \text{answer associated with position } i \\]

The answer at the current position is calculated using previously computed states.

Common examples:

- Number of ways to reach position N.
- Minimum cost to reach position N.
- Maximum sum obtainable from a sequence.
- Maximum profit from selecting non-adjacent elements.
- Minimum operations required to transform a number.
- Maximum score obtainable by jumping through positions.

However, do not assume that every 1D DP problem has only one previous state. A state can depend on many earlier positions:

\\[ dp[i] = \min\_{0 \leq j < i}(dp[j] + cost(j,i)) \\]

This is still 1D DP because the state is indexed by one primary position. -->

# **2. Complete pattern classification**

These are the patterns you must master in this section.

| No. | Pattern family                         | Priority  |
| --- | -------------------------------------- | --------- |
| 1   | Fibonacci-style DP                     | Essential |
| 2   | Climbing stairs                        | Essential |
| 3   | Variable jump DP                       | Essential |
| 4   | Minimum-cost reaching DP               | Essential |
| 5   | Take / Not Take DP                     | Essential |
| 6   | Non-adjacent selection DP              | Essential |
| 7   | Maximum sum selection DP               | Essential |
| 8   | Minimum operations DP                  | Essential |
| 9   | Counting ways DP                       | Essential |
| 10  | Maximum / minimum ending-at-index DP   | Essential |
| 11  | DP with previous decision              | High      |
| 12  | DP with restricted transitions         | High      |
| 13  | DP with penalties                      | High      |
| 14  | DP with mandatory / forbidden choices  | High      |
| 15  | DP with exactly K selections           | High      |
| 16  | DP with at most K selections           | High      |
| 17  | Circular sequence DP                   | High      |
| 18  | DP with reconstruction                 | High      |
| 19  | Multi-source 1D DP                     | High      |
| 20  | DP with arbitrary previous positions   | High      |
| 21  | DP with variable transition costs      | High      |
| 22  | DP with bounded history                | Advanced  |
| 23  | DP with alternating choices            | Advanced  |
| 24  | DP with position-dependent constraints | Advanced  |
| 25  | DP with multiple objectives            | Advanced  |
| 26  | DP with state compression              | Advanced  |
| 27  | DP with optimized transitions          | Advanced  |

# **3. Pattern 1 — Fibonacci-style DP**

Beginner

## **Core concept**

The current answer depends on a fixed number of previous states.

General recurrence:

\\[ dp[i] = dp[i-1] + dp[i-2] \\]

This pattern is not limited to Fibonacci. It applies whenever the current state can be constructed using a fixed set of previous states.

## **Concepts to cover**

1. Previous-one-state dependency.
2. Previous-two-state dependency.
3. Previous-K-state dependency.
4. Sum of previous states.
5. Minimum of previous states.
6. Maximum of previous states.
7. Weighted previous-state transitions.
8. Position-dependent recurrence.
9. Recurrence with different base cases.
10. Recurrence with modulo arithmetic.
11. Recurrence with forbidden positions.
12. Recurrence with varying transition rules.
13. Recurrence with multiple possible starting states.
14. Recurrence with negative contributions.
15. Recurrence with reconstruction.

## **Question bank**

| No. | Question                                                                                                       | Difficulty |
| --- | -------------------------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the Nth Fibonacci number.                                                                                 | Easy       |
| 2   | Find the sum of the first N Fibonacci numbers.                                                                 | Easy       |
| 3   | Find the Nth number in a custom recurrence where each term depends on the previous two terms.                  | Easy       |
| 4   | Calculate a recurrence depending on the previous three states.                                                 | Easy       |
| 5   | Find the minimum cost recurrence where each state depends on the previous two states.                          | Easy       |
| 6   | Find the maximum score when each position can be reached from the previous one or two positions.               | Easy       |
| 7   | Count the number of ways to reach position N using jumps of 1, 2 and 3.                                        | Easy       |
| 8   | Count the ways to reach N when jumping by any distance from 1 to K.                                            | Medium     |
| 9   | Find the number of ways when certain positions cannot be visited.                                              | Medium     |
| 10  | Find the maximum score when each transition has a different cost.                                              | Medium     |
| 11  | Find the number of valid sequences when consecutive choices have restrictions.                                 | Medium     |
| 12  | Calculate a recurrence where the transition weights depend on the current index.                               | Medium     |
| 13  | Find the minimum number of operations when each operation changes the state by one of several allowed amounts. | Medium     |
| 14  | Calculate a recurrence with very large N and a modulo requirement.                                             | Hard       |
| 15  | Find the number of valid paths when some jumps have position-dependent restrictions.                           | Hard       |
| 16  | Find the maximum obtainable score when negative transition rewards are allowed.                                | Hard       |

**Mastery requirement:** You should be able to recognize a fixed-predecessor recurrence immediately and identify the correct base cases without relying on memorized examples.

# **4. Pattern 2 — Climbing Stairs DP**

Beginner → Medium

## **Core concept**

You are at the starting position and must reach the final position.

At every move, you can choose from a set of permitted jump lengths.

The simplest version allows jumps of 1 or 2.
```latex
\\[ dp[i] = dp[i-1] + dp[i-2] \\]
```

But the actual pattern is much broader.

## **Concepts to cover**

1. Fixed jump lengths.
2. Variable jump lengths.
3. Arbitrary K jump lengths.
4. Restricted jump lengths.
5. Forbidden steps.
6. Mandatory steps.
7. Position-dependent jumps.
8. Different costs for different jumps.
9. Counting paths.
10. Minimum number of jumps.
11. Maximum reward.
12. Minimum energy.
13. Maximum energy.
14. Exactly K jumps.
15. At most K jumps.
16. Paths with penalties.
17. Paths with bonus positions.
18. Paths with limited special jumps.
19. Paths with no consecutive special jumps.
20. Paths with different starting positions.
21. Paths with multiple destinations.
22. Paths with a required intermediate position.
23. Paths with a maximum jump distance.
24. Paths with a minimum jump distance.

## **Question bank**

| No. | Question                                                                                | Difficulty |
| --- | --------------------------------------------------------------------------------------- | ---------- |
| 1   | Count the number of ways to climb N stairs using jumps of 1 or 2.                       | Easy       |
| 2   | Count ways using jumps of 1, 2 or 3.                                                    | Easy       |
| 3   | Count ways using jumps from 1 to K.                                                     | Easy       |
| 4   | Count ways when certain stairs are broken.                                              | Easy       |
| 5   | Find the minimum number of jumps to reach the top.                                      | Easy       |
| 6   | Find the maximum number of jumps possible while reaching the top.                       | Medium     |
| 7   | Count ways when only specific jump lengths are permitted.                               | Medium     |
| 8   | Find the number of ways when one particular jump cannot be used twice consecutively.    | Medium     |
| 9   | Find the number of ways when exactly one jump of length K must be used.                 | Medium     |
| 10  | Find the number of ways when at most two jumps of length K are allowed.                 | Medium     |
| 11  | Count paths that must pass through a specified stair.                                   | Medium     |
| 12  | Count paths that must avoid two consecutive broken stairs.                              | Medium     |
| 13  | Find the minimum cost of reaching the top when each jump has a different cost.          | Medium     |
| 14  | Count ways with a maximum of M total jumps.                                             | Hard       |
| 15  | Find the maximum reward when each stair has a reward or penalty.                        | Hard       |
| 16  | Count ways with exactly K jumps and position-dependent restrictions.                    | Hard       |
| 17  | Find the minimum-cost route when some jumps are available only at particular positions. | Hard       |
| 18  | Count the valid paths when the jump pattern must follow a specified sequence of rules.  | Hard       |

# **5. Pattern 3 — Minimum Cost / Minimum Energy DP**

Essential

## **Core concept**

You must reach a destination while minimizing the accumulated cost.

\\[ dp[i] = \min\_{j \in Prev(i)}(dp[j] + cost(j,i)) \\]

Here:

- `dp[i]` represents the minimum cost to reach position i.
- `Prev(i)` represents the valid predecessor positions.
- `cost(j,i)` represents the transition cost.

This is one of the most reusable 1D DP formulations.

## **Concepts to cover**

1. Minimum accumulated cost.
2. Minimum energy.
3. Minimum transition penalty.
4. Fixed transition costs.
5. Variable transition costs.
6. Position-dependent costs.
7. Cost based on jump distance.
8. Cost based on height difference.
9. Cost based on previous choice.
10. Multiple starting positions.
11. Multiple destinations.
12. Forbidden transitions.
13. Mandatory transitions.
14. Negative transition costs.
15. Minimum cost with limited resources.
16. Minimum cost with maximum jump distance.
17. Minimum cost with exactly K transitions.
18. Minimum cost with at most K transitions.
19. Minimum cost with penalties for particular choices.
20. Minimum cost with recovery of the optimal path.

## **Question bank**

| No. | Question                                                                                          | Difficulty |
| --- | ------------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the minimum cost to reach the end of a sequence when moving one or two positions.            | Easy       |
| 2   | Find minimum energy when jump cost is the absolute difference between two heights.                | Easy       |
| 3   | Find minimum energy when you can jump up to K positions.                                          | Medium     |
| 4   | Find minimum cost when each position has an entry fee.                                            | Medium     |
| 5   | Find minimum cost when transition costs depend on jump distance.                                  | Medium     |
| 6   | Find the cheapest path when certain positions are forbidden.                                      | Medium     |
| 7   | Find minimum cost when each position offers different jump costs.                                 | Medium     |
| 8   | Find minimum cost when you must use at least one long jump.                                       | Medium     |
| 9   | Find minimum cost when you cannot make two long jumps consecutively.                              | Medium     |
| 10  | Find minimum cost when every third jump incurs an additional penalty.                             | Hard       |
| 11  | Find minimum cost when a limited number of free jumps are available.                              | Hard       |
| 12  | Find the cheapest path with exactly K jumps.                                                      | Hard       |
| 13  | Find minimum cost when the cost depends on the previous jump length.                              | Hard       |
| 14  | Find minimum cost with position-specific transition restrictions.                                 | Hard       |
| 15  | Find the minimum total cost when some transitions provide discounts and others provide penalties. | Hard       |
| 16  | Find the minimum cost path when the destination can be reached from multiple starting positions.  | Hard       |

# **6. Pattern 4 — Take / Not Take DP**



Essential

Medium → Hard



## **Core concept**

At every position, you generally have two decisions:

- Take the current element.
- Do not take the current element.

The objective is to determine which decision produces the best result.

A general formulation is:

\\[ dp[i] = \max(\text{take},\text{not take}) \\]

Or, for minimization:

\\[ dp[i] = \min(\text{take},\text{not take}) \\]

This is a foundational decision-making pattern.

## **Concepts to cover**

1. Basic take/not-take decisions.
2. Maximum sum selection.
3. Minimum cost selection.
4. Selection with restrictions.
5. Selection with mandatory elements.
6. Selection with forbidden elements.
7. Selection with negative values.
8. Selection with zero values.
9. Selection with duplicate values.
10. Selection with minimum selected elements.
11. Selection with maximum selected elements.
12. Selection with exactly K elements.
13. Selection with at most K elements.
14. Selection with at least K elements.
15. Selection with selection penalties.
16. Selection with position-dependent rewards.
17. Selection with previous-choice dependencies.
18. Selection with alternating decisions.
19. Selection with reconstruction.
20. Selection with multiple optimal answers.

## **Question bank**

| No. | Question                                                                                      | Difficulty |
| --- | --------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the maximum sum obtainable by selecting elements without any restrictions.               | Easy       |
| 2   | Find the maximum sum when you cannot select adjacent elements.                                | Easy       |
| 3   | Find the minimum sum of selected elements while selecting at least one element.               | Medium     |
| 4   | Find the maximum sum by selecting exactly K elements.                                         | Medium     |
| 5   | Find the maximum sum by selecting at most K elements.                                         | Medium     |
| 6   | Find the maximum sum by selecting at least K elements.                                        | Medium     |
| 7   | Find the maximum sum when at least one element must be selected.                              | Medium     |
| 8   | Find the maximum sum when the first and last elements cannot both be selected.                | Medium     |
| 9   | Find the minimum number of elements required to achieve a sum of at least X.                  | Medium     |
| 10  | Find the maximum reward when selecting an element prevents selecting the next two elements.   | Medium     |
| 11  | Find the maximum reward when selecting an element prevents selecting the next K elements.     | Medium     |
| 12  | Find the maximum sum when selected elements must be separated by at least K positions.        | Hard       |
| 13  | Find the maximum sum when exactly one negative element must be selected.                      | Hard       |
| 14  | Find the maximum sum when no more than two consecutive elements can be selected.              | Hard       |
| 15  | Find the maximum sum when every selected element has an additional selection penalty.         | Hard       |
| 16  | Find the maximum reward when the selection decision depends on the previous selected element. | Hard       |
| 17  | Find the minimum cost of selecting elements while satisfying multiple selection restrictions. | Hard       |
| 18  | Find all selected positions that produce the maximum valid sum.                               | Hard       |

### **Important variations to distinguish**

| Variation                 | Objective                           |
| ------------------------- | ----------------------------------- |
| Take / Not Take           | Optimize a selection                |
| Must Take                 | At least one selection              |
| Exactly K                 | Fixed selection count               |
| At Most K                 | Upper selection limit               |
| At Least K                | Lower selection limit               |
| Cannot Take Consecutively | Adjacency restriction               |
| Gap of K                  | Separation restriction              |
| Mandatory Selection       | Certain elements must be selected   |
| Forbidden Selection       | Certain elements cannot be selected |

# **7. Pattern 5 — House Robber / Non-Adjacent Selection DP**



Essential

Medium → Hard



## **Core concept**

You have a sequence of values. Selecting one position prevents selecting one or more nearby positions.

The classic version prohibits selecting adjacent elements.

\\[ dp[i] = \max(dp[i-1], a[i]+dp[i-2]) \\]

The important idea is not the formula itself. It is understanding how the current selection restricts future or previous selections.

## **Concepts to cover**

1. Basic House Robber.
2. Maximum sum of non-adjacent elements.
3. Circular House Robber.
4. Non-adjacent selection with negative values.
5. Non-adjacent selection with zero values.
6. Non-adjacent selection with mandatory elements.
7. Non-adjacent selection with forbidden elements.
8. Minimum cost of non-adjacent selection.
9. Selection with a minimum gap.
10. Selection with a maximum gap.
11. Selection with a fixed gap.
12. Selection with variable gaps.
13. Selection with exactly K elements.
14. Selection with at most K elements.
15. Selection with penalties.
16. Selection with weighted restrictions.
17. Selection with multiple consecutive restrictions.
18. Recovering selected positions.
19. Counting optimal selections.
20. Handling multiple optimal configurations.

## **Question bank**

| No. | Question                                                                                                    | Difficulty |
| --- | ----------------------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the maximum sum of non-adjacent elements.                                                              | Easy       |
| 2   | Find the maximum amount that can be robbed from houses arranged in a line.                                  | Easy       |
| 3   | Find the maximum amount that can be robbed when houses form a circle.                                       | Medium     |
| 4   | Find the minimum sum of non-adjacent elements while selecting at least one.                                 | Medium     |
| 5   | Find the maximum sum when at least one house must be robbed.                                                | Medium     |
| 6   | Find the maximum sum when exactly K houses must be robbed.                                                  | Medium     |
| 7   | Find the maximum sum when at most K houses can be robbed.                                                   | Medium     |
| 8   | Find the maximum sum when two selected houses must have at least two houses between them.                   | Medium     |
| 9   | Find the maximum sum when selecting a house prevents selecting the next three houses.                       | Medium     |
| 10  | Find the maximum sum when the first and last houses are adjacent.                                           | Medium     |
| 11  | Find the maximum sum when some houses are compulsory to rob.                                                | Hard       |
| 12  | Find the maximum sum when certain houses cannot be robbed.                                                  | Hard       |
| 13  | Find the maximum sum when robbing a house incurs an additional penalty.                                     | Hard       |
| 14  | Find the maximum sum when the gap between selected houses depends on their values.                          | Hard       |
| 15  | Find the maximum sum when no more than K consecutive houses can be skipped.                                 | Hard       |
| 16  | Count the number of ways to achieve the maximum robbery amount.                                             | Hard       |
| 17  | Find the lexicographically smallest selection among all maximum-value solutions.                            | Hard       |
| 18  | Find the maximum robbery amount when the houses have a circular arrangement and exactly K must be selected. | Hard       |

### **Important conceptual distinction**

Do not confuse these three problems:

- Maximum sum of non-adjacent elements.
- Maximum sum of a contiguous subarray.
- Maximum sum of a subsequence with arbitrary selection restrictions.

They have different state meanings and transition rules. The first belongs here; the second is covered in the next pattern.

# **8. Pattern 6 — Maximum Subarray / Ending-at-Index DP**



Essential

Medium → Hard



## **Core concept**

You need to calculate an optimal answer for a sequence, often with the condition that the selected segment must end at the current position.

For maximum subarray sum:

\\[ dp[i] = \max(a[i],a[i]+dp[i-1]) \\]

The key decision is:

- Start a new segment at the current position.
- Extend the previous segment.

This pattern is different from non-adjacent selection because the chosen elements must be contiguous.

## **Concepts to cover**

1. Maximum subarray sum.
2. Minimum subarray sum.
3. Maximum subarray ending at each index.
4. Minimum subarray ending at each index.
5. Maximum subarray with all-negative values.
6. Maximum subarray with all-positive values.
7. Maximum subarray with zero values.
8. Maximum subarray with exactly K elements.
9. Maximum subarray with length at most K.
10. Maximum subarray with length at least K.
11. Maximum subarray with length in a specified range.
12. Maximum subarray with mandatory elements.
13. Maximum subarray with forbidden positions.
14. Maximum subarray with penalties.
15. Maximum subarray with one deletion.
16. Maximum subarray with multiple deletions.
17. Maximum subarray with circular arrangement.
18. Maximum subarray with reconstruction.
19. Counting maximum-sum subarrays.
20. Handling multiple optimal subarrays.

## **Question bank**

| No. | Question                                                                                         | Difficulty |
| --- | ------------------------------------------------------------------------------------------------ | ---------- |
| 1   | Find the maximum sum of a contiguous subarray.                                                   | Easy       |
| 2   | Find the minimum sum of a contiguous subarray.                                                   | Easy       |
| 3   | Find the maximum sum when all array elements are negative.                                       | Easy       |
| 4   | Find the maximum sum subarray and its starting and ending indices.                               | Easy       |
| 5   | Find the maximum sum of a subarray of exactly K elements.                                        | Medium     |
| 6   | Find the maximum sum of a subarray having length at most K.                                      | Medium     |
| 7   | Find the maximum sum of a subarray having length at least K.                                     | Medium     |
| 8   | Find the maximum sum of a subarray whose length is between L and R.                              | Medium     |
| 9   | Find the maximum sum after deleting at most one element.                                         | Medium     |
| 10  | Find the maximum circular subarray sum.                                                          | Medium     |
| 11  | Find the maximum sum of two non-overlapping subarrays.                                           | Hard       |
| 12  | Find the maximum sum of K non-overlapping subarrays.                                             | Hard       |
| 13  | Find the maximum sum when at least one specified position must be included.                      | Hard       |
| 14  | Find the maximum sum when the subarray cannot contain more than M consecutive negative elements. | Hard       |
| 15  | Find the maximum sum when exactly one negative element must be removed.                          | Hard       |
| 16  | Count the number of subarrays having the maximum possible sum.                                   | Hard       |
| 17  | Find the maximum sum of a subarray after changing at most K elements.                            | Hard       |
| 18  | Find the maximum sum of a subarray with a position-dependent penalty.                            | Hard       |

**Mastery checkpoint:** You should be able to explain why starting a new segment and extending an existing segment are the only two possibilities in the basic maximum-subarray recurrence.

# **9. Pattern 7 — Maximum Product Subarray DP**

Medium → Hard

## **Core concept**

Maximum product problems behave differently from maximum sum problems.

A negative number can turn a previously minimum product into a maximum product.

Therefore, the state generally needs to track:

- Maximum product ending at the current position.
- Minimum product ending at the current position.

This is a particularly important example of why a DP state may need more than one value even when it is indexed by a single position.

## **Concepts to cover**

1. Maximum product ending at an index.
2. Minimum product ending at an index.
3. Positive numbers.
4. Negative numbers.
5. Zero handling.
6. Multiple negative values.
7. Maximum product of a contiguous segment.
8. Minimum product of a contiguous segment.
9. Maximum product with exactly K elements.
10. Maximum product with length constraints.
11. Maximum product with one deletion.
12. Maximum product with multiple deletions.
13. Product overflow considerations in other languages.
14. Recovering the optimal subarray.
15. Multiple optimal products.

## **Question bank**

| No. | Question                                                                      | Difficulty |
| --- | ----------------------------------------------------------------------------- | ---------- |
| 1   | Find the maximum product of a contiguous subarray.                            | Medium     |
| 2   | Find the minimum product of a contiguous subarray.                            | Medium     |
| 3   | Find the maximum product when the array contains zeros and negative values.   | Medium     |
| 4   | Find the maximum product subarray and its boundaries.                         | Medium     |
| 5   | Find the maximum product subarray of exactly K elements.                      | Hard       |
| 6   | Find the maximum product subarray with length at most K.                      | Hard       |
| 7   | Find the maximum product after deleting one element.                          | Hard       |
| 8   | Find the maximum product when at least one negative element must be included. | Hard       |
| 9   | Find the maximum product when zero cannot be included.                        | Hard       |
| 10  | Find the maximum product among all subarrays after at most K deletions.       | Hard       |
| 11  | Find the longest subarray having the maximum possible product.                | Hard       |
| 12  | Count the subarrays attaining the maximum product.                            | Hard       |

# **10. Pattern 8 — Jump Game DP**



Essential

Medium → Hard



## **Core concept**

Each position tells you how far you can jump.

You need to determine whether the final position can be reached, how many jumps are needed, or what the best achievable result is.

This is a 1D DP family when approached through position states.

## **Concepts to cover**

1. Basic reachability.
2. Minimum jumps.
3. Maximum jumps.
4. Number of ways to reach the destination.
5. Variable jump lengths.
6. Restricted jump lengths.
7. Position-dependent jump limits.
8. Forbidden positions.
9. Mandatory positions.
10. Jumping with costs.
11. Jumping with rewards.
12. Jumping with penalties.
13. Exactly K jumps.
14. At most K jumps.
15. Limited special jumps.
16. Multiple starting positions.
17. Multiple destinations.
18. Recovering the jump sequence.
19. Unreachable destinations.
20. Large jump ranges.

## **Question bank**

| No. | Question                                                                                     | Difficulty |
| --- | -------------------------------------------------------------------------------------------- | ---------- |
| 1   | Determine whether the last index can be reached.                                             | Easy       |
| 2   | Find the minimum number of jumps needed to reach the last index.                             | Medium     |
| 3   | Count the number of different ways to reach the last index.                                  | Medium     |
| 4   | Find the maximum number of jumps before reaching the destination.                            | Medium     |
| 5   | Find the minimum cost of reaching the end when each jump has a cost.                         | Medium     |
| 6   | Determine whether the destination can be reached using exactly K jumps.                      | Medium     |
| 7   | Count paths that reach the destination using at most K jumps.                                | Medium     |
| 8   | Find the minimum jumps when certain positions are blocked.                                   | Medium     |
| 9   | Find the maximum score when every landing position gives a reward.                           | Medium     |
| 10  | Find the minimum cost when jumping over a position incurs a penalty.                         | Hard       |
| 11  | Find the minimum jumps when jump lengths depend on the previous jump.                        | Hard       |
| 12  | Find the number of paths when consecutive jump lengths cannot be equal.                      | Hard       |
| 13  | Find the minimum cost when only a limited number of long jumps are available.                | Hard       |
| 14  | Find the minimum jumps when every jump must alternate between two permitted jump categories. | Hard       |
| 15  | Find the maximum reward when certain jump sequences are prohibited.                          | Hard       |
| 16  | Find the lexicographically smallest minimum-jump path.                                       | Hard       |
| 17  | Count the minimum-jump paths when multiple optimal paths exist.                              | Hard       |

# **11. Pattern 9 — Minimum Operations / Number Reduction DP**



Essential

Medium → Hard



## **Core concept**

You are given a starting number or state and must reach a target using permitted operations.

The goal can be:

- Minimum number of operations.
- Number of possible operation sequences.
- Minimum operation cost.
- Maximum reward.

A typical mathematical formulation is:

\\[ dp[n] = 1+\min\_{x\in ValidPredecessors(n)}dp[x] \\]

The key is to identify which smaller states can lead to the current state.

## **Concepts to cover**

1. Reduction by subtraction.
2. Reduction by division.
3. Reduction using multiple divisors.
4. Reduction by arbitrary permitted values.
5. Minimum operation count.
6. Number of operation sequences.
7. Minimum operation cost.
8. Weighted operations.
9. Restricted operations.
10. Position-dependent operations.
11. Mandatory operations.
12. Forbidden operations.
13. Exactly K operations.
14. At most K operations.
15. Operations with penalties.
16. Operations with bonuses.
17. Reconstruction of the operation sequence.
18. Multiple optimal sequences.

## **Question bank**

| No. | Question                                                                                                | Difficulty |
| --- | ------------------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the minimum operations required to reduce N to 1 using subtraction by 1.                           | Easy       |
| 2   | Reduce N to 1 using division by 2 or subtraction by 1.                                                  | Easy       |
| 3   | Reduce N to 1 using division by 2, division by 3, or subtraction by 1.                                  | Easy       |
| 4   | Find the minimum number of operations to reach zero using a given set of subtraction values.            | Easy       |
| 5   | Find the minimum operations required to reach a target using permitted additions and subtractions.      | Medium     |
| 6   | Find the minimum cost to reduce N to 1 when each operation has a different cost.                        | Medium     |
| 7   | Count the number of optimal ways to reduce N to 1.                                                      | Medium     |
| 8   | Find the minimum operations when division is permitted only if the number is divisible.                 | Medium     |
| 9   | Find the minimum operations when certain intermediate values are forbidden.                             | Medium     |
| 10  | Find the minimum operations when exactly one multiplication must be performed.                          | Hard       |
| 11  | Find the minimum operations when each operation can be used at most K times.                            | Hard       |
| 12  | Find the minimum cost when the cost depends on the current number.                                      | Hard       |
| 13  | Find the number of distinct operation sequences that reach the target.                                  | Hard       |
| 14  | Find the lexicographically smallest optimal operation sequence.                                         | Hard       |
| 15  | Find the minimum number of operations when operation availability changes based on previous operations. | Hard       |

# **12. Pattern 10 — Integer Break / Number Decomposition DP**

Medium → Hard

## **Core concept**

You are given an integer and need to divide it into smaller positive integers to maximize or minimize an objective.

Typical objectives include:

- Maximum product.
- Minimum number of parts.
- Maximum number of parts.
- Minimum decomposition cost.
- Maximum decomposition score.

A basic mathematical form is:

\\[ dp[n] = \max\_{1\leq k\<n} \left(f(k,n-k)\right) \\]

The exact state and recurrence depend on whether the decomposition must contain two parts, multiple parts, or satisfy additional restrictions.

## **Concepts to cover**

1. Two-part decomposition.
2. Multi-part decomposition.
3. Maximum product.
4. Minimum product.
5. Maximum number of parts.
6. Minimum number of parts.
7. Restricted part sizes.
8. Distinct part sizes.
9. Repeated part sizes.
10. Minimum part value.
11. Maximum part value.
12. Exactly K parts.
13. At most K parts.
14. At least K parts.
15. Weighted decomposition.
16. Decomposition with penalties.
17. Decomposition with mandatory values.
18. Decomposition with forbidden values.
19. Counting valid decompositions.
20. Reconstructing the decomposition.

## **Question bank**

| No. | Question                                                                                   | Difficulty |
| --- | ------------------------------------------------------------------------------------------ | ---------- |
| 1   | Break N into two positive integers to maximize their product.                              | Easy       |
| 2   | Break N into at least two positive integers to maximize their product.                     | Easy       |
| 3   | Find the maximum product when each part must be at least 2.                                | Medium     |
| 4   | Find the minimum number of parts whose sum is N.                                           | Medium     |
| 5   | Find the maximum number of parts when every part must be positive.                         | Medium     |
| 6   | Break N into exactly K positive integers to maximize their product.                        | Medium     |
| 7   | Break N into distinct positive integers to maximize their product.                         | Hard       |
| 8   | Break N into parts selected from a given set of permitted values.                          | Medium     |
| 9   | Find the maximum product when no value can appear more than twice.                         | Hard       |
| 10  | Find the minimum decomposition cost when each part has a different cost.                   | Hard       |
| 11  | Count the number of ordered decompositions of N.                                           | Hard       |
| 12  | Count the number of decompositions satisfying a minimum and maximum part-size restriction. | Hard       |
| 13  | Find the maximum score when each part contributes a value depending on its size.           | Hard       |
| 14  | Find the optimal decomposition when exactly one part must be prime.                        | Hard       |
| 15  | Find the decomposition with maximum product and minimum number of parts among ties.        | Hard       |

# **13. Pattern 11 — DP with Previous Decision / Previous Choice**

Advanced

## **Core concept**

The current decision depends on what you selected at the previous position.

For example:

- You cannot select the same category twice consecutively.
- You must alternate between two types of decisions.
- You receive a bonus for changing your previous decision.
- You receive a penalty for repeating your previous decision.

The state must preserve enough information about the previous decision to calculate the next state.

## **Concepts to cover**

1. Previous decision tracking.
2. Previous selected category.
3. Previous selected value.
4. Previous jump length.
5. Previous operation type.
6. Alternating decisions.
7. Repeated decision restrictions.
8. Consecutive decision restrictions.
9. Transition bonuses.
10. Transition penalties.
11. State-dependent rewards.
12. Multiple decision categories.
13. Mandatory alternation.
14. Optional alternation.
15. Maximum consecutive repetitions.
16. Minimum consecutive repetitions.
17. Decision-history compression.
18. Recovering the optimal decision sequence.

## **Question bank**

| No. | Question                                                                                                         | Difficulty |
| --- | ---------------------------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the maximum score when you cannot choose the same action twice consecutively.                               | Medium     |
| 2   | Find the maximum score when two types of actions must alternate.                                                 | Medium     |
| 3   | Find the minimum cost when repeating an action incurs a penalty.                                                 | Medium     |
| 4   | Find the maximum reward when changing actions gives a bonus.                                                     | Medium     |
| 5   | Find the maximum score when an action can be repeated at most twice consecutively.                               | Medium     |
| 6   | Find the maximum score when at least two identical actions must be performed consecutively.                      | Hard       |
| 7   | Find the maximum reward when three action categories are available and consecutive categories must differ.       | Hard       |
| 8   | Find the minimum cost when the previous jump length affects the current jump cost.                               | Hard       |
| 9   | Find the maximum reward when the same category cannot be selected again within the last K positions.             | Hard       |
| 10  | Find the maximum score when each action has a different reward depending on the previous action.                 | Hard       |
| 11  | Find the optimal sequence when switching between action categories has a fixed cost.                             | Hard       |
| 12  | Find the maximum reward when the number of consecutive repetitions is limited and the limit changes by position. | Hard       |
| 13  | Find the minimum number of changes required to satisfy an alternating-choice condition.                          | Hard       |
| 14  | Find the maximum reward when every decision depends on the previous two decisions.                               | Hard       |
| 15  | Find the maximum reward when decisions have a history-dependent transition cost.                                 | Hard       |

# **14. Pattern 12 — DP with Restricted Transitions**

Medium → Hard

## **Core concept**

A position may have many possible predecessors, but only some transitions are allowed.

The general formulation:

\\[ dp[i] = \operatorname{opt}\_{j\in P(i)} \left(dp[j]+cost(j,i)\right) \\]

Here, \\(P(i)\\) is the set of permitted predecessors.

The main challenge is identifying the valid transitions correctly.

## **Concepts to cover**

1. Fixed predecessor restrictions.
2. Variable predecessor restrictions.
3. Maximum distance restrictions.
4. Minimum distance restrictions.
5. Range-based predecessor restrictions.
6. Forbidden predecessor positions.
7. Mandatory predecessor positions.
8. Parity-based restrictions.
9. Value-based restrictions.
10. Index-based restrictions.
11. Modular restrictions.
12. Position-dependent transition rules.
13. Multiple transition categories.
14. Asymmetric transitions.
15. Conditional transition costs.
16. Transition eligibility based on previous decisions.
17. Transition eligibility based on accumulated score.
18. Unreachable states.

## **Question bank**

| No. | Question                                                                                                             | Difficulty |
| --- | -------------------------------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the minimum cost when position i can only be reached from i-1 or i-2.                                           | Easy       |
| 2   | Find the maximum score when jumps cannot exceed K positions.                                                         | Medium     |
| 3   | Find the minimum cost when only even-length jumps are permitted.                                                     | Medium     |
| 4   | Find the maximum score when the difference between predecessor and current positions must be prime.                  | Medium     |
| 5   | Find the minimum cost when the predecessor must have a smaller value than the current position.                      | Medium     |
| 6   | Find the maximum reward when transitions are permitted only between positions having the same parity.                | Medium     |
| 7   | Find the minimum cost when the jump distance must be within a specified interval.                                    | Medium     |
| 8   | Find the maximum score when transitions between certain pairs of positions are forbidden.                            | Medium     |
| 9   | Find the maximum reward when the transition is allowed only if the previous accumulated score satisfies a condition. | Hard       |
| 10  | Find the minimum cost when each position has a different set of valid predecessors.                                  | Hard       |
| 11  | Find the number of valid sequences under multiple transition restrictions.                                           | Hard       |
| 12  | Find the optimal sequence when transition eligibility depends on the last selected position.                         | Hard       |
| 13  | Find the maximum reward when each transition must satisfy two mathematical conditions simultaneously.                | Hard       |
| 14  | Find the minimum cost when transitions alternate between two different rule sets.                                    | Hard       |
| 15  | Find the optimal path when allowed transitions change according to the current position.                             | Hard       |

# **15. Pattern 13 — DP with Penalties, Bonuses and Rewards**

Medium → Hard

## **Core concept**

Each decision or transition contributes a reward, cost, penalty, or bonus.

The objective is to maximize or minimize the total accumulated value.

\\[ dp[i] = \operatorname{opt}\_{j} (dp[j]+reward(j,i)) \\]

This pattern appears frequently in scheduling-like sequence problems, scoring problems, and constrained decision-making.

## **Concepts to cover**

1. Fixed rewards.
2. Variable rewards.
3. Negative rewards.
4. Fixed penalties.
5. Variable penalties.
6. Transition bonuses.
7. Position-dependent rewards.
8. Consecutive-selection penalties.
9. Switching penalties.
10. Delay penalties.
11. Skipping bonuses.
12. Repetition bonuses.
13. Cumulative penalties.
14. Threshold-based bonuses.
15. Reward maximization with minimum cost.
16. Cost minimization with minimum reward.
17. Reward recovery and reconstruction.

## **Question bank**

| No. | Question                                                                                      | Difficulty |
| --- | --------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the maximum total score when each position has a reward.                                 | Easy       |
| 2   | Find the maximum score when skipping a position gives a bonus.                                | Medium     |
| 3   | Find the maximum reward when consecutive selections incur a penalty.                          | Medium     |
| 4   | Find the maximum score when switching between two decision types incurs a cost.               | Medium     |
| 5   | Find the minimum cost when each jump has a different penalty.                                 | Medium     |
| 6   | Find the maximum reward when every third selected element gives an additional bonus.          | Hard       |
| 7   | Find the maximum score when the reward depends on the distance between selected positions.    | Hard       |
| 8   | Find the maximum reward when skipping consecutive positions increases the next reward.        | Hard       |
| 9   | Find the minimum total penalty while satisfying a minimum accumulated reward.                 | Hard       |
| 10  | Find the maximum reward when penalties depend on the previous two decisions.                  | Hard       |
| 11  | Find the optimal sequence when every action has a base reward and a state-dependent bonus.    | Hard       |
| 12  | Find the maximum achievable score when rewards can be negative and penalties can be positive. | Hard       |

# **16. Pattern 14 — DP with Mandatory and Forbidden Choices**

Medium → Hard

## **Core concept**

Some positions must be selected, some must be skipped, and some can be chosen freely.

This changes the valid state transitions.

## **Concepts to cover**

1. Mandatory selection.
2. Forbidden selection.
3. Mandatory skipping.
4. Optional selection.
5. Multiple mandatory positions.
6. Consecutive mandatory positions.
7. Mandatory selection with adjacency restrictions.
8. Forbidden selection with adjacency restrictions.
9. Mandatory starting position.
10. Mandatory ending position.
11. At least one mandatory choice.
12. Exactly one mandatory choice.
13. Multiple constraint satisfaction.
14. Impossible configurations.
15. Minimum and maximum optimization under restrictions.

## **Question bank**

| No. | Question                                                                                        | Difficulty |
| --- | ----------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the maximum sum when certain positions must be selected.                                   | Medium     |
| 2   | Find the maximum sum when certain positions cannot be selected.                                 | Easy       |
| 3   | Find the maximum sum when the first position must be selected.                                  | Medium     |
| 4   | Find the maximum sum when the last position cannot be selected.                                 | Medium     |
| 5   | Find the maximum sum when at least one element from a specified set must be selected.           | Medium     |
| 6   | Find the minimum cost when exactly one of the mandatory positions must be selected.             | Hard       |
| 7   | Find the maximum sum when two consecutive positions are mandatory but cannot both be selected.  | Hard       |
| 8   | Find the maximum score when certain positions are forbidden and others are compulsory.          | Hard       |
| 9   | Find the minimum number of selected positions while satisfying all mandatory conditions.        | Hard       |
| 10  | Determine whether a valid selection exists under multiple mandatory and forbidden constraints.  | Hard       |
| 11  | Find the maximum reward when every interval of K positions must contain at least one selection. | Hard       |
| 12  | Find the optimal selection when mandatory and forbidden conditions change by position.          | Hard       |

# **17. Pattern 15 — DP with Exactly K / At Most K / At Least K Operations**

Advanced

## **Core concept**

A normal 1D DP may track the current position, but a restricted version must also account for how many times a particular action has occurred.

For example:

- Exactly K selections.
- At most K selections.
- At least K selections.
- Exactly K special jumps.
- At most K skips.

The important distinction is that the number of operations becomes part of the state.

## **Concepts to cover**

1. Exactly K selections.
2. At most K selections.
3. At least K selections.
4. Exactly K skips.
5. At most K skips.
6. Exactly K jumps of a special type.
7. Limited special operations.
8. Minimum operations under a fixed limit.
9. Maximum score under an operation limit.
10. Minimum cost with a required operation count.
11. Counting sequences with exactly K operations.
12. Counting sequences with at most K operations.
13. Operations with different costs.
14. Operations with position-dependent availability.
15. Reconstruction of the selected operations.

## **Question bank**

| No. | Question                                                                                                         | Difficulty |
| --- | ---------------------------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the maximum sum by selecting exactly K elements.                                                            | Medium     |
| 2   | Find the maximum sum by selecting at most K elements.                                                            | Medium     |
| 3   | Find the minimum cost by making exactly K jumps.                                                                 | Medium     |
| 4   | Count the ways to reach N using exactly K jumps.                                                                 | Medium     |
| 5   | Find the maximum reward when at most K long jumps are allowed.                                                   | Medium     |
| 6   | Find the minimum cost when exactly two special operations must be performed.                                     | Hard       |
| 7   | Find the maximum score when exactly K positions must be skipped.                                                 | Hard       |
| 8   | Find the minimum number of operations when no more than K expensive operations can be used.                      | Hard       |
| 9   | Find the maximum reward when at least K selections must be made.                                                 | Hard       |
| 10  | Count the number of valid sequences using exactly K special decisions.                                           | Hard       |
| 11  | Find the minimum cost when exactly K operations of one type and L operations of another type are required.       | Hard       |
| 12  | Find the maximum score when the total number of special operations is limited and consecutive use is prohibited. | Hard       |

# **18. Pattern 16 — Circular 1D DP**

Medium → Hard

## **Core concept**

The first and last positions are considered adjacent.

This creates an additional restriction that does not exist in a normal linear sequence.

Typical example: selecting non-adjacent elements from a circular arrangement.

## **Concepts to cover**

1. Linear vs circular sequence.
2. First-last adjacency.
3. Circular selection.
4. Circular non-adjacent maximum sum.
5. Circular minimum-cost selection.
6. Circular selection with exactly K elements.
7. Circular selection with at most K elements.
8. Circular selection with a minimum gap.
9. Circular selection with forbidden positions.
10. Circular selection with mandatory positions.
11. Circular sequence with negative values.
12. Circular reconstruction.
13. Multiple optimal circular configurations.

## **Question bank**

| No. | Question                                                                                                                         | Difficulty |
| --- | -------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the maximum sum of non-adjacent elements arranged in a circle.                                                              | Medium     |
| 2   | Find the minimum cost of selecting non-adjacent elements in a circle.                                                            | Medium     |
| 3   | Find the maximum sum when exactly K circular positions must be selected.                                                         | Hard       |
| 4   | Find the maximum reward when selected positions must have at least one unselected position between them, including the boundary. | Hard       |
| 5   | Find the maximum sum when the first position is mandatory.                                                                       | Hard       |
| 6   | Find the maximum sum when one specified circular position is forbidden.                                                          | Medium     |
| 7   | Find the minimum number of selected positions needed to satisfy a circular coverage condition.                                   | Hard       |
| 8   | Find the maximum sum with a circular separation requirement of K positions.                                                      | Hard       |
| 9   | Count all optimal non-adjacent selections in a circular arrangement.                                                             | Hard       |
| 10  | Find the lexicographically smallest optimal circular selection.                                                                  | Hard       |

# **19. Pattern 17 — DP with Multiple Starting Points and Endpoints**

Medium → Hard

## **Core concept**

Not every sequence DP problem starts from index zero or ends at the last index.

Sometimes:

- You can start from any permitted position.
- You can finish at any permitted position.
- You must choose the best starting and ending positions.
- You must pass through one or more required positions.

## **Concepts to cover**

1. Single starting position.
2. Multiple starting positions.
3. Multiple ending positions.
4. Free starting positions.
5. Restricted starting positions.
6. Restricted ending positions.
7. Minimum-cost starting position.
8. Maximum-reward starting position.
9. Required intermediate position.
10. Multiple required intermediate positions.
11. Independent starting costs.
12. Independent ending rewards.
13. Unreachable endpoints.
14. Path reconstruction.

## **Question bank**

| No. | Question                                                                                        | Difficulty |
| --- | ----------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the minimum cost to reach the end when starting from any of the first three positions.     | Medium     |
| 2   | Find the maximum score when starting from any position and ending at the last position.         | Medium     |
| 3   | Find the maximum score when both the starting and ending positions are unrestricted.            | Medium     |
| 4   | Find the minimum cost when the path must pass through a specified position.                     | Medium     |
| 5   | Find the maximum reward when one of several positions must be selected as the starting point.   | Medium     |
| 6   | Find the maximum reward when the path must visit two required positions in order.               | Hard       |
| 7   | Find the minimum cost among all valid starting and ending combinations.                         | Hard       |
| 8   | Find the maximum score when each starting position has a different initial reward.              | Hard       |
| 9   | Count the number of optimal sequences when multiple starting positions are allowed.             | Hard       |
| 10  | Find the best path when several intermediate checkpoints must be visited in a particular order. | Hard       |

# **20. Pattern 18 — DP with Bounded History / Limited Memory**

Advanced

## **Core concept**

Sometimes the current decision depends on more than the immediately previous choice.

However, you do not need to remember the entire history. You only need to preserve the relevant recent decisions.

Examples:

- Cannot select the same value within the last three positions.
- Cannot make the same jump twice consecutively.
- No more than two consecutive skips.
- A decision depends on the last two operations.

This is a useful state-design challenge.

## **Concepts to cover**

1. Previous-one-decision tracking.
2. Previous-two-decision tracking.
3. Previous-K-decision tracking.
4. Limited consecutive selections.
5. Limited consecutive skips.
6. Forbidden recent patterns.
7. Repeated action restrictions.
8. Alternating patterns.
9. Sliding history representation.
10. Minimum history required.
11. State compression.
12. History-dependent penalties.
13. History-dependent rewards.
14. Multiple recent decision categories.

## **Question bank**

| No. | Question                                                                                        | Difficulty |
| --- | ----------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the maximum score when three consecutive positions cannot all be selected.                 | Medium     |
| 2   | Find the maximum score when no more than K consecutive positions can be skipped.                | Hard       |
| 3   | Find the maximum reward when the same action cannot occur in the previous two positions.        | Hard       |
| 4   | Count sequences that do not contain three consecutive identical decisions.                      | Medium     |
| 5   | Find the minimum cost when the current jump cannot equal either of the previous two jumps.      | Hard       |
| 6   | Find the maximum sum when at least one position must be skipped in every window of K positions. | Hard       |
| 7   | Find the number of valid sequences that avoid a given set of recent decision patterns.          | Hard       |
| 8   | Find the maximum reward when a bonus depends on the last three decisions.                       | Hard       |
| 9   | Find the optimal sequence when the previous K decisions determine which actions are allowed.    | Hard       |
| 10  | Find the minimum number of changes required to avoid a prohibited sequence of decisions.        | Hard       |

# **21. Pattern 19 — DP with Alternating Choices and Signs**

Medium → Hard

## **Core concept**

The selected elements or operations must satisfy an alternating condition.

Examples:

- Positive, negative, positive, negative.
- Even, odd, even, odd.
- Increase, decrease, increase, decrease.
- Select, skip, select, skip.

The state must track which type of decision is currently expected.

## **Concepts to cover**

1. Alternating positive and negative values.
2. Alternating even and odd values.
3. Alternating increase and decrease.
4. Alternating selection and skipping.
5. Alternating operation types.
6. Alternating jump lengths.
7. Alternating categories.
8. Maximum alternating sum.
9. Minimum alternating cost.
10. Longest alternating sequence.
11. Counting alternating sequences.
12. Alternating sequences with penalties.
13. Exactly K alternations.
14. At most K alternations.
15. Alternating sequences with mandatory starting conditions.

## **Question bank**

| No. | Question                                                                                       | Difficulty |
| --- | ---------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the maximum alternating sum of a subsequence.                                             | Medium     |
| 2   | Find the maximum sum of a sequence that alternates between even and odd elements.              | Medium     |
| 3   | Find the maximum score when positive and negative selections must alternate.                   | Medium     |
| 4   | Find the minimum cost when two types of operations must alternate.                             | Medium     |
| 5   | Count all valid sequences with alternating decision categories.                                | Medium     |
| 6   | Find the maximum reward with exactly K alternations.                                           | Hard       |
| 7   | Find the minimum number of changes needed to make a sequence alternate between two categories. | Hard       |
| 8   | Find the maximum alternating sum when certain positions cannot be selected.                    | Hard       |
| 9   | Find the maximum score when alternation must begin with a specified category.                  | Hard       |
| 10  | Find the maximum reward when alternating decisions also have transition penalties.             | Hard       |

# **22. Pattern 20 — DP with Position-Dependent Rules**

Advanced

## **Core concept**

The available choices or transition costs change depending on the current index.

Unlike basic Fibonacci-style DP, you cannot assume the same transition rule applies at every position.

## **Concepts to cover**

1. Position-dependent jump lengths.
2. Position-dependent costs.
3. Position-dependent rewards.
4. Position-dependent penalties.
5. Position-dependent restrictions.
6. Periodic transition rules.
7. Rules that change after a threshold.
8. Rules that change at special positions.
9. Different rules for odd/even positions.
10. Different rules for prime/non-prime indices.
11. Rules depending on the position modulo K.
12. Rules with multiple phases.
13. Dynamic transition availability.
14. Position-specific mandatory decisions.

## **Question bank**

| No. | Question                                                                                                 | Difficulty |
| --- | -------------------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the minimum cost when each position permits a different set of jump lengths.                        | Medium     |
| 2   | Find the maximum score when odd and even positions have different rewards.                               | Medium     |
| 3   | Find the number of ways when jump rules change after position K.                                         | Medium     |
| 4   | Find the minimum cost when every third position has a special transition rule.                           | Medium     |
| 5   | Find the maximum reward when prime-indexed positions provide a bonus.                                    | Hard       |
| 6   | Find the minimum cost when allowed operations change periodically.                                       | Hard       |
| 7   | Find the maximum score when the rules change after a specific number of selections.                      | Hard       |
| 8   | Count valid sequences when each position has a different set of permitted decisions.                     | Hard       |
| 9   | Find the optimal path when the transition rules have multiple phases.                                    | Hard       |
| 10  | Find the maximum reward when position-dependent rules and previous-choice restrictions operate together. | Hard       |

# **23. Pattern 21 — DP with Multiple Objectives and Tie-Breaking**

Advanced

## **Core concept**

Sometimes maximizing or minimizing one quantity is not sufficient.

You may have to optimize multiple objectives in a particular order.

For example:

1. Maximize total reward.
2. Among maximum-reward solutions, minimize the number of selections.
3. Among those solutions, select the lexicographically smallest sequence.

## **Concepts to cover**

1. Maximum reward with minimum operations.
2. Minimum cost with maximum reward.
3. Maximum score with minimum selections.
4. Minimum cost with maximum number of steps.
5. Lexicographical tie-breaking.
6. Counting optimal configurations.
7. Multiple equal optimal solutions.
8. Recovering one optimal solution.
9. Recovering all optimal solutions where feasible.
10. Comparing multiple objectives consistently.

## **Question bank**

| No. | Question                                                                                                       | Difficulty |
| --- | -------------------------------------------------------------------------------------------------------------- | ---------- |
| 1   | Find the maximum sum and, among all maximum-sum solutions, minimize the number of selected elements.           | Medium     |
| 2   | Find the minimum cost and, among minimum-cost solutions, minimize the number of jumps.                         | Medium     |
| 3   | Find the maximum reward and, among ties, select the lexicographically smallest sequence.                       | Hard       |
| 4   | Count the number of ways to achieve the maximum possible score.                                                | Hard       |
| 5   | Find the minimum number of operations among all solutions achieving a specified reward.                        | Hard       |
| 6   | Find the maximum score with the minimum number of consecutive selections.                                      | Hard       |
| 7   | Find the optimal sequence under three priorities: maximum reward, minimum cost, minimum length.                | Hard       |
| 8   | Find the maximum value and the number of ways to achieve it.                                                   | Hard       |
| 9   | Find the minimum cost path and count all minimum-cost paths.                                                   | Hard       |
| 10  | Recover the lexicographically smallest solution among all solutions satisfying multiple optimization criteria. | Hard       |

# **24. Pattern 22 — DP with Reconstruction**

Essential skill

## **Core concept**

Many DP questions do not stop at asking for the optimal value.

They ask you to return the actual sequence of decisions that produces the answer.

For example:

- Maximum sum = 25.
- Which positions were selected?
- Which jumps were performed?
- Which operations were used?

## **Concepts to cover**

1. Recovering selected positions.
2. Recovering skipped positions.
3. Recovering jump sequences.
4. Recovering operation sequences.
5. Recovering minimum-cost paths.
6. Recovering maximum-reward paths.
7. Handling multiple optimal paths.
8. Lexicographical reconstruction.
9. Reconstruction with negative values.
10. Reconstruction after space optimization.
11. Parent-state tracking.
12. Tie-breaking during reconstruction.

## **Question bank**

| No. | Question                                                                      | Difficulty |
| --- | ----------------------------------------------------------------------------- | ---------- |
| 1   | Print the elements that form the maximum non-adjacent sum.                    | Easy       |
| 2   | Print the minimum-cost sequence of jumps.                                     | Medium     |
| 3   | Print the sequence of operations required to reduce N to 1 optimally.         | Medium     |
| 4   | Print the maximum-sum contiguous subarray.                                    | Easy       |
| 5   | Print the positions selected in an exactly-K selection problem.               | Medium     |
| 6   | Print the lexicographically smallest maximum-score sequence.                  | Hard       |
| 7   | Recover all optimal decisions when multiple solutions have the same score.    | Hard       |
| 8   | Recover an optimal sequence after reducing the DP space complexity.           | Hard       |
| 9   | Recover the minimum-cost path when multiple predecessors produce equal costs. | Hard       |
| 10  | Recover the optimal sequence satisfying multiple tie-breaking conditions.     | Hard       |

# **25. Pattern 23 — Space-Optimized 1D DP**

Advanced implementation skill

## **Core concept**

Sometimes the current state depends only on a small number of previous states.

Instead of storing the entire DP array, you can maintain only the states that are still needed.

Concepts:

1. Full DP array.
2. Previous-state storage.
3. Two-variable optimization.
4. Rolling variables.
5. In-place updates.
6. Forward versus backward iteration.
7. Dependency preservation.
8. Reconstruction without a complete DP table.
9. Space optimization with multiple state values.
10. Identifying when optimization is unsafe.

## **Question bank**

| No. | Question                                                                    | Difficulty |
| --- | --------------------------------------------------------------------------- | ---------- |
| 1   | Solve Fibonacci with constant auxiliary space.                              | Easy       |
| 2   | Solve climbing stairs with constant auxiliary space.                        | Easy       |
| 3   | Solve minimum energy frog jump with constant auxiliary space.               | Easy       |
| 4   | Optimize House Robber space complexity.                                     | Easy       |
| 5   | Optimize maximum subarray DP space complexity.                              | Easy       |
| 6   | Optimize a K-step recurrence while preserving the required previous states. | Medium     |
| 7   | Perform in-place DP updates without corrupting previous dependencies.       | Hard       |
| 8   | Reduce memory for a multi-state 1D recurrence.                              | Hard       |
| 9   | Recover the optimal sequence without storing the complete DP table.         | Hard       |
| 10  | Determine the minimum possible auxiliary memory for a given 1D recurrence.  | Hard       |

# **26. Pattern 24 — Large N / Recurrence-Based 1D DP**

Advanced

## **Core concept**

The input size may be so large that computing every state individually becomes impractical.

You must recognize when a recurrence has additional mathematical structure.

This subsection stays focused on 1D recurrences rather than introducing unrelated DP families.

## **Concepts to cover**

1. Linear recurrence relations.
2. Higher-order recurrence.
3. Recurrence with constant coefficients.
4. Recurrence with periodic coefficients.
5. Recurrence with modular arithmetic.
6. Repeated transition patterns.
7. Fast recurrence evaluation.
8. Matrix representation of a recurrence.
9. Exponentiation of transition matrices.
10. Identifying when ordinary tabulation is too slow.

## **Question bank**

| No. | Question                                                                          | Difficulty |
| --- | --------------------------------------------------------------------------------- | ---------- |
| 1   | Calculate the Nth Fibonacci number for very large N.                              | Medium     |
| 2   | Calculate a recurrence depending on the previous three values for very large N.   | Medium     |
| 3   | Find a recurrence result modulo a large prime.                                    | Medium     |
| 4   | Calculate a recurrence with periodic transition coefficients.                     | Hard       |
| 5   | Find the Nth term of a custom fourth-order recurrence.                            | Hard       |
| 6   | Calculate a recurrence when N is as large as \\(10^{18}\\).                       | Hard       |
| 7   | Find the sum of the first N recurrence terms for very large N.                    | Hard       |
| 8   | Calculate a recurrence with multiple initial conditions and modular restrictions. | Hard       |

# **27. Additional 1D DP problem variations**

These are cross-pattern challenges. They do not introduce separate DP modules; they test your ability to adapt the basic 1D state and transition.

| No. | Challenge                                                                                                   | Difficulty |
| --- | ----------------------------------------------------------------------------------------------------------- | ---------- |
| 1   | Maximum score with a penalty for every skipped position.                                                    | Medium     |
| 2   | Minimum cost with a discount after every third move.                                                        | Medium     |
| 3   | Maximum sum with no two selected positions having the same parity.                                          | Medium     |
| 4   | Minimum number of selections required to reach a target score.                                              | Medium     |
| 5   | Maximum reward with a limited number of consecutive selections.                                             | Hard       |
| 6   | Maximum score with a mandatory skip after every K selections.                                               | Hard       |
| 7   | Minimum cost when the transition cost depends on the previous transition cost.                              | Hard       |
| 8   | Count valid sequences with no repeated decision pattern of length three.                                    | Hard       |
| 9   | Find the maximum score when the reward depends on the number of positions skipped since the last selection. | Hard       |
| 10  | Find the maximum sum when selected positions must satisfy a distance-dependent restriction.                 | Hard       |
| 11  | Find the minimum cost when each position has multiple alternative transition rules.                         | Hard       |
| 12  | Find the maximum score when the first decision determines the permitted choices for all later positions.    | Hard       |
| 13  | Find the optimal sequence when every Kth decision is compulsory.                                            | Hard       |
| 14  | Count all valid sequences with a specified number of transitions.                                           | Hard       |
| 15  | Find the maximum reward when rewards change according to the number of previous selections.                 | Hard       |
| 16  | Find the minimum cost when a transition is available only after a specific previous action.                 | Hard       |
| 17  | Find the maximum score when a position can be visited only if the accumulated score satisfies a condition.  | Very Hard  |
| 18  | Find the maximum reward with simultaneous selection, gap, and repetition restrictions.                      | Very Hard  |
| 19  | Find the optimal sequence when transition costs depend on both position and previous choice.                | Very Hard  |
| 20  | Count the number of optimal sequences under multiple simultaneous constraints.                              | Very Hard  |

# **28. Most important recurrence formulations to memorize conceptually**

Do not memorize solutions. Memorize the types of decisions that produce these recurrences.

| Problem type                | Mathematical structure                     |
| --------------------------- | ------------------------------------------ |
| Previous two states         | \\(dp[i]=f(dp[i-1],dp[i-2])\\)             |
| Previous K states           | \\(dp[i]=f(dp[i-1],...,dp[i-K])\\)         |
| Minimum cost                | \\(dp[i]=\min(dp[j]+cost(j,i))\\)          |
| Maximum reward              | \\(dp[i]=\max(dp[j]+reward(j,i))\\)        |
| Take / Not Take             | \\(dp[i]=opt(take,skip)\\)                 |
| Non-adjacent selection      | \\(dp[i]=opt(dp[i-1],a[i]+dp[i-2])\\)      |
| Maximum subarray            | \\(dp[i]=\max(a[i],a[i]+dp[i-1])\\)        |
| Maximum product             | Track maximum and minimum ending products  |
| Exactly K decisions         | \\(dp[i][k]\\)                             |
| Previous decision           | \\(dp[i][previous]\\)                      |
| Bounded history             | \\(dp[i][history]\\)                       |
| Circular sequence           | Consider boundary dependencies             |
| Multiple starting positions | Initialize all valid starting states       |
| Reconstruction              | Preserve predecessor decisions             |
| Large recurrence            | Identify mathematical recurrence structure |

# **29. How to recognize which 1D DP pattern a question belongs to**

This is especially important for unfamiliar Infosys questions.

| If the question says...                 | First pattern to investigate |
| --------------------------------------- | ---------------------------- |
| Number of ways to reach N               | Fibonacci / Climbing Stairs  |
| Minimum cost to reach the end           | Minimum Cost DP              |
| Jump from one position to another       | Jump DP                      |
| Select elements to maximize sum         | Take / Not Take              |
| Cannot select adjacent elements         | House Robber                 |
| Contiguous segment with maximum sum     | Maximum Subarray             |
| Contiguous segment with maximum product | Maximum Product              |
| Reduce N using operations               | Minimum Operations           |
| Divide N into smaller parts             | Integer Break                |
| Previous action affects current action  | Previous Decision DP         |
| Some transitions are prohibited         | Restricted Transition DP     |
| Every decision has a penalty            | Penalty / Reward DP          |
| Select exactly K elements               | K-Selection DP               |
| First and last elements are adjacent    | Circular DP                  |
| You can start from any position         | Multiple Starting Points     |
| Last few choices affect the next choice | Bounded History DP           |
| Choices must alternate                  | Alternating Decision DP      |
| Return the actual selected positions    | Reconstruction DP            |
| N is extremely large                    | Recurrence Optimization      |

# **30. Common mistakes in Basic 1D DP**

These are the mistakes you should actively check while solving problems.

| No. | Mistake                                    | Why it causes problems                         |
| --- | ------------------------------------------ | ---------------------------------------------- |
| 1   | Defining the DP state incorrectly          | Every later transition becomes incorrect       |
| 2   | Confusing index with number of elements    | Causes off-by-one errors                       |
| 3   | Incorrect base cases                       | Produces incorrect results for small inputs    |
| 4   | Ignoring negative values                   | Can produce incorrect maximum/minimum answers  |
| 5   | Initializing every state to zero           | Makes impossible states appear reachable       |
| 6   | Forgetting the empty-selection restriction | Can return zero when selection is mandatory    |
| 7   | Treating circular input as linear          | Misses first-last restrictions                 |
| 8   | Using the wrong previous states            | Violates transition dependencies               |
| 9   | Ignoring transition restrictions           | Counts invalid paths                           |
| 10  | Updating states in the wrong order         | Can overwrite required previous information    |
| 11  | Tracking only maximum product              | Loses information needed after negative values |
| 12  | Forgetting multiple optimal solutions      | Produces incorrect counts                      |
| 13  | Confusing exactly K with at most K         | Changes the valid solution space               |
| 14  | Ignoring unreachable states                | Creates invalid transitions                    |
| 15  | Incorrect reconstruction                   | Returns an invalid optimal sequence            |
| 16  | Using recursion without considering depth  | May exceed Python's recursion limit            |
| 17  | Storing unnecessary states                 | Can cause memory problems                      |
| 18  | Applying greedy choices without proof      | Can miss the globally optimal solution         |

# **31. Recommended question practice distribution**

For this specific Basic 1D DP section, I recommend the following target.

**Suggested practice allocation**

# **180–220**

Target questions for this module, not a guarantee of assessment coverage.

Beginner

35 questions

Easy–Medium

50 questions

Medium

55 questions

Hard

45 questions

Very Hard

25 questions

## **How to approach each question**

For every problem, follow this exact thinking process:

1. **Understand the objective:** Is it asking for maximum, minimum, counting, or reachability?
2. **Identify the state:** What does the answer at position `i` represent?
3. **Identify the decisions:** What can you do at the current position?
4. **Identify dependencies:** Which previous positions or decisions matter?
5. **Write the recurrence:** Formulate the mathematical transition.
6. **Determine base cases:** What are the smallest valid states?
7. **Check impossible states:** What must be treated as unreachable?
8. **Analyze complexity:** Determine time and auxiliary space.
9. **Optimize:** Check whether the full DP array is necessary.
10. **Test edge cases:** Negative values, zeros, small inputs, impossible configurations, and maximum constraints.

# **32. Final preparation tracker — Basic 1D DP**

Use this tracker to monitor your progress through this section.

**Basic 1D DP progress**

# **0%**

0/28 milestones completed

**Fundamental patterns**

Fibonacci-style DP

Climbing Stairs

Minimum Cost / Minimum Energy DP

Take / Not Take DP

House Robber / Non-Adjacent Selection

Maximum Subarray DP

Maximum Product Subarray

Jump Game DP

Minimum Operations / Number Reduction

Integer Break / Number Decomposition

**Intermediate and advanced patterns**

Previous Decision DP

Restricted Transitions DP

Penalties, Bonuses and Rewards

Mandatory and Forbidden Choices

Exactly K / At Most K / At Least K

Circular 1D DP

Multiple Starting Points and Endpoints

Bounded History DP

Alternating Choices and Signs

Position-Dependent Rules

**Advanced problem-solving skills**

Multiple Objectives and Tie-Breaking

DP with Reconstruction

Space-Optimized 1D DP

Large N / Recurrence-Based DP

Combined 1D DP challenges

Edge cases and adversarial testing

Independent recurrence derivation

Solving unseen variations

Reset progress

## **33. When can you consider Basic 1D DP complete?**

You should be able to do all of the following without looking at a solution:

- Identify the correct 1D DP pattern from an unfamiliar problem.
- Define a meaningful DP state independently.
- Derive the recurrence from the problem constraints.
- Handle unusual base cases and negative values.
- Distinguish contiguous selection from non-contiguous selection.
- Handle exactly-K and at-most-K restrictions.
- Handle previous-decision dependencies.
- Reconstruct the actual optimal sequence.
- Optimize time and space where possible.
- Solve unfamiliar combinations of multiple 1D DP patterns.

## **Important preparation rule**

Do not move to the next DP module merely because you have understood the examples.

For each pattern, aim to solve:

- 3 basic questions independently.
- 5 medium questions independently.
- 3 hard questions independently.
- 2 unfamiliar variations without hints.

If you cannot derive the recurrence yourself, the pattern is not mastered yet.

**Scope boundary:** This resource covers Basic 1D DP only. Knapsack, coin change, string DP, LIS, interval DP, stock DP, grid DP, and other separately allocated modules remain outside this section.

**Next step:** Start with Pattern 1 (Fibonacci-style DP). Study its concepts first, then solve its questions in increasing difficulty. No need to jump between patterns until you can independently derive their recurrences.