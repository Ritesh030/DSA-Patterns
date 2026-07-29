# DP Patterns — Complete Practice Reference

Organized roughly from foundational to advanced. Each pattern lists the core recognition signal, the state definition, and 2-3 LeetCode problems.

---

## 1. Linear / 1D DP (Fibonacci-style)
**Signal:** answer at position `i` depends on a fixed small window of previous answers.
**State:** `dp[i]` = answer using first `i` elements.
- LC 70 – Climbing Stairs
- LC 746 – Min Cost Climbing Stairs
- LC 91 – Decode Ways

## 2. Adjacency-Constraint DP (House Robber family)
**Signal:** can't pick two adjacent elements / one binary choice per index affects the next.
**State:** `dp[i]` = best answer up to `i`, often tracked as (taken, not-taken).
- LC 198 – House Robber
- LC 213 – House Robber II (circular)
- LC 740 – Delete and Earn

## 3. 0/1 Knapsack
**Signal:** each item used at most once, capacity constraint.
**State:** `dp[i][cap]` = best value using first `i` items within `cap`.
- LC 416 – Partition Equal Subset Sum
- LC 494 – Target Sum
- LC 474 – Ones and Zeroes (2D knapsack)

## 4. Unbounded Knapsack
**Signal:** items can be reused unlimited times.
**State:** `dp[cap]` = best value/ways using capacity `cap`.
- LC 322 – Coin Change
- LC 518 – Coin Change II (combinations, order doesn't matter)
- LC 279 – Perfect Squares

## 5. Subset Sum / Partition DP
**Signal:** "can we split/select a subset that sums to X."
**State:** `dp[sum]` = reachable or not, or count of ways.
- LC 416 – Partition Equal Subset Sum
- LC 1049 – Last Stone Weight II
- LC 698 – Partition to K Equal Sum Subsets (subset + bitmask)

## 6. Longest Common Subsequence (LCS) Family
**Signal:** comparing two sequences, matching/skipping characters.
**State:** `dp[i][j]` = answer using first `i` of A and first `j` of B.
- LC 1143 – Longest Common Subsequence
- LC 1035 – Uncrossed Lines (LCS in disguise)
- LC 72 – Edit Distance

## 7. Longest Increasing Subsequence (LIS) Family
**Signal:** subsequence with an ordering/monotonic constraint.
**State:** `dp[i]` = length of best subsequence ending at `i`. Optimizable to O(N log N) with binary search (patience sorting).
- LC 300 – Longest Increasing Subsequence
- LC 354 – Russian Doll Envelopes (2D LIS)
- LC 1671 – Minimum Number of Removals to Make Mountain Array

## 8. Grid / Matrix Path DP
**Signal:** moving through a 2D grid with limited directions (right/down etc).
**State:** `dp[r][c]` = best answer reaching cell (r, c).
- LC 62 – Unique Paths
- LC 64 – Minimum Path Sum
- LC 174 – Dungeon Game (backward DP)

## 9. Interval DP
**Signal:** answer for a range `[i, j]` depends on splitting it at some `k` inside the range. Usually solved by increasing interval length.
**State:** `dp[i][j]` = best answer for subarray/substring from `i` to `j`.
- LC 312 – Burst Balloons
- LC 1039 – Minimum Score Triangulation of Polygon
- LC 546 – Remove Boxes

## 10. Palindrome DP
**Signal:** substring/subsequence palindrome properties.
**State:** `dp[i][j]` = is substring(i,j) a palindrome / min ops to make it one.
- LC 5 – Longest Palindromic Substring
- LC 132 – Palindrome Partitioning II
- LC 516 – Longest Palindromic Subsequence

## 11. Tree DP
**Signal:** answer at a node depends on combining answers from its children.
**State:** `dp[node]` = (often a pair) best answer considering subtree rooted at node, split by "node included" / "node excluded."
- LC 337 – House Robber III
- LC 124 – Binary Tree Maximum Path Sum
- LC 968 – Binary Tree Cameras

## 12. Tree DP with Rerooting
**Signal:** need the DP answer computed "as if rooted at every node."
**State:** first pass computes subtree answers, second pass propagates parent contribution downward.
- LC 834 – Sum of Distances in Tree
- LC 2581 – Count Number of Possible Root Nodes
- LC 310 – Minimum Height Trees (BFS-based but conceptually related; solve with rerooting DP as practice)

## 13. Bitmask DP
**Signal:** small N (usually ≤ 20), need to track "which subset of items has been used/visited."
**State:** `dp[mask][i]` = best answer having used items in `mask`, currently at `i`.
- LC 943 – Find the Shortest Superstring
- LC 1125 – Smallest Sufficient Team
- LC 847 – Shortest Path Visiting All Nodes

## 14. Digit DP
**Signal:** counting numbers ≤ N satisfying digit-level constraints.
**State:** `dp[pos][tight][extra constraints]` = count of valid completions from digit position `pos`.
- LC 902 – Numbers At Most N Given Digit Set
- LC 1012 – Numbers With Repeated Digits
- LC 2376 – Count Special Integers

## 15. Automaton / Transition DP (state = last k characters)
**Signal:** forbidden short substrings/patterns; only recent history matters.
**State:** `dp[i][last k chars]` = count of valid strings of length `i` ending in that suffix.
- LC 1220 – Count Vowels Permutation
- LC 935 – Knight Dialer
- (your original 010/0000/1111 problem is exactly this pattern)

## 16. KMP-Automaton DP (long forbidden/required pattern)
**Signal:** pattern to match/avoid is long, so tracking raw suffix is too expensive — track "how much of the pattern is currently matched" via KMP failure function instead.
**State:** `dp[pos][kmp state][tight]` = count of valid strings.
- LC 1397 – Find All Good Strings
- LC 214 – Shortest Palindrome (KMP core, adjacent skill)
- Codeforces "string matching KMP DP" tagged problems (sparse on LeetCode)

## 17. Run-Length DP (no more than K consecutive equal values)
**Signal:** constraint on consecutive repeats, tracked via a counter rather than raw characters.
**State:** `dp[i][last value][run length]`.
- LC 1223 – Dice Roll Simulation
- LC 2222 – Number of Ways to Select Buildings
- Practice-write: "count binary strings of length N with no 3 consecutive equal bits" (not on LC, good timed exercise)

## 18. State Machine DP (buy/sell/hold style)
**Signal:** entity moves between a small number of discrete states over time (holding stock, cooldown, etc).
**State:** `dp[i][state]` = best answer at day `i` in a given state.
- LC 121 – Best Time to Buy and Sell Stock
- LC 309 – Best Time to Buy and Sell Stock with Cooldown
- LC 714 – Best Time to Buy and Sell Stock with Transaction Fee

## 19. Kadane's / Maximum Subarray DP
**Signal:** best contiguous subarray/subsequence ending at each index.
**State:** `dp[i]` = best subarray ending exactly at `i`.
- LC 53 – Maximum Subarray
- LC 152 – Maximum Product Subarray
- LC 918 – Maximum Sum Circular Subarray

## 20. Probability / Expectation DP
**Signal:** "probability of ending in state X" or "expected number of steps/value."
**State:** `dp[state]` = probability or expected value from that state.
- LC 688 – Knight Probability in Chessboard
- LC 837 – New 21 Game
- LC 808 – Soup Servings

## 21. Game Theory DP (Minimax)
**Signal:** two players alternate optimal moves; want to know the winner or optimal score difference.
**State:** `dp[i][j]` = best score difference the current player can force on subarray/range `[i, j]`.
- LC 486 – Predict the Winner
- LC 877 – Stone Game
- LC 464 – Can I Win (bitmask + game DP)

## 22. Catalan-Number-Style DP
**Signal:** counting valid bracket sequences / BSTs / ways to split recursively without crossing.
**State:** `dp[n]` = count built from combining smaller independent halves.
- LC 96 – Unique Binary Search Trees
- LC 22 – Generate Parentheses (constructive, but count matches Catalan)
- LC 95 – Unique Binary Search Trees II

## 23. Counting DP with Modulo (combinatorial paths/ways)
**Signal:** "count the number of ways" with large N, answer mod 1e9+7.
**State:** varies, but always paired with modular arithmetic throughout transitions.
- LC 62 – Unique Paths (counting variant)
- LC 1220 – Count Vowels Permutation
- LC 920 – Number of Music Playlists

## 24. DP with Monotonic Deque / Sliding Window Optimization
**Signal:** naive transition is `dp[i] = max(dp[j] + cost)` over a sliding range of `j` — optimize with a monotonic deque to O(N).
**State:** same as base DP, but transition uses a deque to maintain the best candidate in range.
- LC 239 – Sliding Window Maximum (the mechanism itself)
- LC 1425 – Constrained Subsequence Sum
- LC 862 – Shortest Subarray with Sum at Least K

## 25. Divide and Conquer DP Optimization
**Signal:** `dp[i][j] = min over k of (dp[i-1][k] + cost(k,j))`, and the optimal `k` is monotonic in `j` — cuts O(N²) transition down to O(N log N).
**State:** same as a 2D partition DP, sped up via monotonicity of the optimal split point.
- LC 1547 – Minimum Cost to Cut a Stick
- LC 1000 – Minimum Cost to Merge Stones (also interval DP)
- Codeforces "Divide and Conquer DP" tagged problems (concept underrepresented on LC)

## 26. Matrix Exponentiation DP
**Signal:** linear recurrence DP where N is huge (up to 1e18), so O(N) looping is too slow — express transition as a matrix and fast-exponentiate.
**State:** same small fixed state space as pattern #15/#17, but transitions become matrix multiplication.
- LC 70 – Climbing Stairs, redone assuming N up to 1e18 (practice exercise, not the LC constraints)
- Your own 010/0000/1111 problem, redone assuming N up to 1e18
- Codeforces "matrix exponentiation" tagged problems

## 27. DP on Graphs / Shortest Path DP (Bellman-Ford style)
**Signal:** shortest/longest path with a bounded number of edges/steps, or DAG topological DP.
**State:** `dp[k][node]` = best cost to reach `node` using exactly/at most `k` edges.
- LC 787 – Cheapest Flights Within K Stops
- LC 329 – Longest Increasing Path in a Matrix (DAG memoization DP)
- LC 1976 – Number of Ways to Arrive at Destination

## 28. Prefix-Sum-Optimized DP
**Signal:** transition sums over a range of previous states — precompute prefix sums of `dp[]` to make each transition O(1).
**State:** same as the base counting DP, sped up with a running prefix sum array.
- LC 91 – Decode Ways II
- LC 2266 – Count Number of Texts
- LC 1621 – Number of Sets of K Non-Overlapping Line Segments

## 29. Subsequence Counting DP (distinct subsequences)
**Signal:** counting how many ways one sequence can be formed as a subsequence of another.
**State:** `dp[i][j]` = ways to form first `i` of target using first `j` of source.
- LC 115 – Distinct Subsequences
- LC 940 – Distinct Subsequences II
- LC 583 – Delete Operation for Two Strings

## 30. DP with Two Pointers / Greedy-DP Hybrid
**Signal:** DP transition can be simplified because the optimal choice is always the nearest/greedy one — often proven via exchange argument, then implemented with DP for correctness.
**State:** `dp[i]` = best answer, but candidates restricted using a pointer instead of a full inner loop.
- LC 45 – Jump Game II
- LC 1642 – Furthest Building You Can Reach
- LC 134 – Gas Station (greedy, good contrast case for when DP isn't even needed)

---

## Suggested practice order
1 → 2 → 8 → 6 → 7 → 3 → 4 → 5 → 9 → 10 → 15 → 17 → 14 → 18 → 19 → 11 → 12 → 13 → 20 → 21 → 22 → 23 → 24 → 25 → 26 → 16 → 27 → 28 → 29 → 30

Patterns 15–17 and 26 are the direct family for problems like the original 010/0000/1111 forbidden-substring question — worth mastering those four together before moving to the rest.
