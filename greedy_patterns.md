# Greedy Patterns — Complete Practice Reference

Organized roughly from foundational to advanced. Each pattern lists the core recognition signal, the technique, and 2-3 LeetCode problems.

Note: greedy is harder to "pattern-match" than DP/graphs because correctness usually rests on an exchange argument or proof, not a fixed template. Treat each entry below as "sort/process by X, then commit to the locally best choice" — and always ask *why* the locally best choice can't be beaten before trusting it.

---

## 1. Sort + Greedy (Exchange Argument Basics)
**Signal:** answer improves if you process elements in some sorted order (by value, ratio, deadline, etc). The foundational skill everything else builds on.
**Technique:** sort by the right key, then make one pass committing to each choice.
- LC 455 – Assign Cookies
- LC 1288 – Remove Covered Intervals
- LC 621 – Task Scheduler (intro version, see also pattern 14)

## 2. Interval Scheduling (Maximum Non-Overlapping Intervals)
**Signal:** pick the maximum number of non-overlapping intervals/activities.
**Technique:** sort by end time, greedily take an interval if it doesn't overlap the last one taken.
- LC 435 – Non-overlapping Intervals
- LC 452 – Minimum Number of Arrows to Burst Balloons
- LC 646 – Maximum Length of Pair Chain

## 3. Interval Merging
**Signal:** combine overlapping intervals into consolidated ranges.
**Technique:** sort by start time, merge while the next interval's start ≤ current end.
- LC 56 – Merge Intervals
- LC 57 – Insert Interval
- LC 986 – Interval List Intersections

## 4. Minimum Points/Resources to Cover All Intervals
**Signal:** minimum number of "darts"/removals/resources to hit or cover every interval.
**Technique:** sort by end time, place a point at the end of the first uncovered interval, skip all intervals it now covers.
- LC 452 – Minimum Number of Arrows to Burst Balloons
- LC 1326 – Minimum Number of Taps to Open to Water a Garden
- LC 435 – Non-overlapping Intervals (dual framing of the same idea)

## 5. Two-Pointer Greedy
**Signal:** two sorted sequences, greedily matching from both ends inward.
**Technique:** sort both arrays, use two pointers (often one from each end) and commit greedily.
- LC 881 – Boats to Save People
- LC 455 – Assign Cookies
- LC 392 – Is Subsequence

## 6. Greedy with Priority Queue / Heap
**Signal:** repeatedly need "the current best/smallest/largest" as state changes over time.
**Technique:** maintain a heap, pop the extreme element, possibly push a modified version back.
- LC 767 – Reorganize String
- LC 1642 – Furthest Building You Can Reach
- LC 2402 – Meeting Rooms III

## 7. Jump Game / Reachability Greedy
**Signal:** determine furthest reachable position / minimum jumps, one pass.
**Technique:** track the farthest index reachable so far, greedily extend it each step.
- LC 55 – Jump Game
- LC 45 – Jump Game II
- LC 1024 – Video Stitching

## 8. Gas Station / Circular Tour Greedy
**Signal:** circular array, find valid starting point, feasibility depends on running total never going negative.
**Technique:** track running sum; if it drops below zero, the start must be after the current index — reset and continue.
- LC 134 – Gas Station
- LC 2202 – Maximize the Topmost Element After K Moves (circular reasoning, adjacent)
- LC 1560 – Most Visited Sector in a Circular Track (circular greedy simulation)

## 9. Greedy Scheduling with Deadlines / Profits
**Signal:** jobs each have a deadline and profit, maximize total profit while respecting deadlines.
**Technique:** sort by profit descending, greedily assign each job to the latest available slot ≤ its deadline (often via Union-Find or a heap).
- LC 630 – Course Schedule III
- LC 1235 – Maximum Profit in Job Scheduling (DP-flavored but greedy sorting helps set it up)
- LC 2054 – Two Best Non-Overlapping Events

## 10. Huffman-Style Merge Greedy (always combine two smallest)
**Signal:** repeatedly combine the two cheapest/smallest items, cost accumulates each merge.
**Technique:** min-heap, pop two smallest, combine, push back, repeat.
- LC 1962 – Remove Stones to Minimize the Total
- LC 1029 – Two City Scheduling (sorting variant of the same idea)
- LC 2551 – Put Marbles in Bags (related "merge the extremes" reasoning)

## 11. Fractional/Ratio-Based Greedy
**Signal:** take items in the best ratio order (value/weight, value/cost) — includes fractional knapsack-style problems.
**Technique:** sort by ratio descending, take greedily until constraint is exhausted.
- LC 1710 – Maximum Units on a Truck
- Practice exercise: classic Fractional Knapsack (not on LC — implement from scratch to solidify the ratio-sort idea)
- LC 630 – Course Schedule III (ratio/deadline hybrid)

## 12. Lexicographically Smallest / Largest Construction
**Signal:** build the smallest/largest valid string or number under some constraint.
**Technique:** greedy digit-by-digit or character-by-character choice, often paired with a monotonic stack.
- LC 316 – Remove Duplicate Letters
- LC 402 – Remove K Digits
- LC 1673 – Find the Most Competitive Subsequence

## 13. Monotonic Stack Greedy
**Signal:** maintain increasing/decreasing order while processing, popping elements that are no longer optimal.
**Technique:** stack that enforces a monotonic invariant; pop while the top violates it.
- LC 402 – Remove K Digits
- LC 316 – Remove Duplicate Letters
- LC 84 – Largest Rectangle in Histogram

## 14. Task Scheduler / Cooldown Greedy
**Signal:** schedule repeated tasks with a mandatory cooldown/gap between identical ones.
**Technique:** greedily place the most frequent remaining task first, or compute via frequency-count formula.
- LC 621 – Task Scheduler
- LC 767 – Reorganize String
- LC 1953 – Maximum Number of Weeks for Which You Can Work

## 15. Two-Pass Assignment Greedy (Candy-style)
**Signal:** each element's value depends on comparisons with both neighbors — single pass isn't enough.
**Technique:** one left-to-right pass enforcing one direction's constraint, one right-to-left pass enforcing the other, combine with max.
- LC 135 – Candy
- LC 42 – Trapping Rain Water (two-pass greedy variant, also solvable other ways)
- LC 2100 – Find Good Days to Rob the Bank (two-pass condition building)

## 16. Prefix Sum + Greedy Decision
**Signal:** decision at index `i` depends on an aggregate (sum/count) of everything before it.
**Technique:** maintain running prefix sum/count, make the greedy call using that running value.
- LC 1005 – Maximize Sum Of Array After K Negations
- LC 122 – Best Time to Buy and Sell Stock II
- LC 918 – Maximum Sum Circular Subarray (prefix/suffix greedy variant)

## 17. Partition / Splitting Greedy
**Signal:** split array/string into the maximum/minimum number of valid parts.
**Technique:** greedily extend the current partition as far as constraints allow, cut when forced.
- LC 763 – Partition Labels
- LC 927 – Three Equal Parts
- LC 2483 – Minimum Penalty for a Shop

## 18. Regret-Based Greedy (heap for undoing a bad choice)
**Signal:** greedy choice now might turn out suboptimal later — allow "swapping it out" retroactively via a heap.
**Technique:** make the greedy choice, but push it to a heap; if a better option appears later, pop/replace the worst prior choice.
- LC 630 – Course Schedule III
- LC 502 – IPO
- LC 1362 – Maximum Candies Allocated to K Children (binary search + greedy check, adjacent skill)

## 19. Greedy on Trees
**Signal:** tree structure where a local greedy choice (cover this node now, or defer) provably doesn't lose optimality.
**Technique:** post-order DFS, decide greedily bottom-up (e.g., "place a camera/resource here only if forced").
- LC 968 – Binary Tree Cameras
- LC 1245 – Tree Diameter (greedy two-pass reasoning)
- LC 979 – Distribute Coins in Binary Tree

## 20. Line Sweep Greedy
**Signal:** events over a timeline/number line, process in sorted order tracking a running state (count, coverage).
**Technique:** sort events (often start/+1 and end/-1), sweep left to right maintaining a counter.
- LC 253 – Meeting Rooms II
- LC 850 – Rectangle Area II
- LC 731 – My Calendar II

## 21. Greedy for MST (Kruskal's / Prim's)
**Signal:** minimum spanning tree — greedy exchange argument applied to graphs (cross-listed with graph patterns).
**Technique:** Kruskal's (sort edges, add via Union-Find) or Prim's (grow from a node via min-heap).
- LC 1584 – Min Cost to Connect All Points
- LC 1135 – Connecting Cities With Minimum Cost
- LC 1489 – Find Critical and Pseudo-Critical Edges in MST

## 22. Greedy Simulation (step-by-step local optimum)
**Signal:** no clean sort exists — you simulate the process and make the obviously-best move at each step.
**Technique:** direct simulation with a greedy rule at each decision point, usually proven correct via a short exchange argument rather than a named algorithm.
- LC 860 – Lemonade Change
- LC 122 – Best Time to Buy and Sell Stock II
- LC 738 – Monotone Increasing Digits

---

## Suggested practice order
1 → 2 → 3 → 4 → 7 → 8 → 5 → 16 → 22 → 17 → 6 → 14 → 12 → 13 → 15 → 20 → 9 → 18 → 11 → 10 → 19 → 21

Patterns 1–4 (sort-and-greedy, interval scheduling, merging, point-covering) are the most reused building blocks — most other entries are one of these plus an extra twist (a heap for dynamic state, a monotonic stack for construction order, or two passes instead of one).

## A note on proving greedy correctness
Unlike DP, a greedy solution that "looks right" can quietly be wrong on an edge case. Before trusting a greedy idea, try to state one of these in a sentence:
- **Exchange argument:** if an optimal solution didn't make my greedy choice, I can swap it in without making the answer worse.
- **Matroid/independence structure:** the constraint set has a structure (like intervals or spanning trees) where the greedy choice is always safe.
- **Staying ahead:** after each step, my greedy solution's progress is provably ≥ any other valid solution's progress so far.
If you can't articulate one of these, it's worth stress-testing against brute force on small inputs before trusting the greedy solution.
