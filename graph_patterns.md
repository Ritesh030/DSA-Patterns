# Graph Patterns — Complete Practice Reference

Organized roughly from foundational to advanced. Each pattern lists the core recognition signal, the technique, and 2-3 LeetCode problems.

---

## 1. Graph Traversal Basics (DFS / BFS)
**Signal:** explore all nodes/edges reachable from a source; base skill everything else builds on.
**Technique:** adjacency list + visited set, recursive/stack DFS or queue BFS.
- LC 200 – Number of Islands
- LC 133 – Clone Graph
- LC 797 – All Paths From Source to Target

## 2. Connected Components
**Signal:** count/group nodes into separate connected clusters.
**Technique:** run DFS/BFS from every unvisited node, or Union-Find.
- LC 323 – Number of Connected Components in an Undirected Graph
- LC 547 – Number of Provinces
- LC 1319 – Number of Operations to Make Network Connected

## 3. Union-Find (Disjoint Set Union)
**Signal:** repeated "are these connected" / "merge these two groups" queries, often online.
**Technique:** parent array with union by rank + path compression.
- LC 684 – Redundant Connection
- LC 721 – Accounts Merge
- LC 305 – Number of Islands II

## 4. Topological Sort
**Signal:** ordering tasks with prerequisites / DAG linear ordering.
**Technique:** Kahn's algorithm (BFS + in-degree) or DFS with post-order + reverse.
- LC 207 – Course Schedule
- LC 210 – Course Schedule II
- LC 269 – Alien Dictionary

## 5. Cycle Detection — Directed Graph
**Signal:** need to know if a DAG assumption is violated (deadlock, invalid dependency).
**Technique:** DFS with 3-color state (white/gray/black), or topological sort fails to include all nodes.
- LC 207 – Course Schedule (cycle detection is the core of this)
- LC 802 – Find Eventual Safe States
- LC 1059 – All Paths from Source Lead to Destination

## 6. Cycle Detection — Undirected Graph
**Signal:** does adding this edge create a cycle.
**Technique:** Union-Find (if find(u) == find(v) before union, cycle found) or DFS tracking parent.
- LC 684 – Redundant Connection
- LC 261 – Graph Valid Tree
- LC 1319 – Number of Operations to Make Network Connected

## 7. Multi-Source BFS
**Signal:** several starting points spreading simultaneously (fire, rot, infection).
**Technique:** push all sources into the queue at distance 0, BFS as usual.
- LC 994 – Rotting Oranges
- LC 542 – 01 Matrix
- LC 1162 – As Far from Land as Possible

## 8. 0-1 BFS
**Signal:** shortest path where edge weights are only 0 or 1.
**Technique:** deque — push 0-weight neighbors to front, 1-weight neighbors to back (avoids full Dijkstra overhead).
- LC 1368 – Minimum Cost to Make at Least One Valid Path in a Grid
- LC 2290 – Minimum Obstacle Removal to Reach Corner
- LC 1293 – Shortest Path in a Grid with Obstacles Elimination (BFS with state, related)

## 9. Dijkstra's Algorithm
**Signal:** single-source shortest path, non-negative weights.
**Technique:** min-heap of (distance, node), relax neighbors greedily.
- LC 743 – Network Delay Time
- LC 1631 – Path With Minimum Effort
- LC 1514 – Path with Maximum Probability

## 10. Bellman-Ford
**Signal:** shortest path with possible negative edge weights, or "at most K edges" constraint.
**Technique:** relax all edges N-1 times (or K times for bounded-edge variant).
- LC 787 – Cheapest Flights Within K Stops
- LC 743 – Network Delay Time (also solvable via Bellman-Ford)
- LC 1462 – Course Schedule IV (transitive relaxation, related idea)

## 11. Floyd-Warshall (All-Pairs Shortest Path)
**Signal:** need shortest paths between every pair of nodes, small N (usually ≤ 400).
**Technique:** `dp[k][i][j] = min(dp[i][j], dp[i][k] + dp[k][j])`, iterate k outermost.
- LC 1334 – Find the City With the Smallest Number of Neighbors at a Threshold Distance
- LC 399 – Evaluate Division
- LC 2101 – Detonate the Maximum Bombs (all-pairs reachability)

## 12. Minimum Spanning Tree — Kruskal's
**Signal:** connect all nodes with minimum total edge weight, no cycles.
**Technique:** sort edges by weight, add via Union-Find, skip if already connected.
- LC 1584 – Min Cost to Connect All Points
- LC 1135 – Connecting Cities With Minimum Cost
- LC 1168 – Optimize Water Distribution in a Village

## 13. Minimum Spanning Tree — Prim's
**Signal:** same MST goal, but graph is dense (adjacency matrix) — Prim's often faster there.
**Technique:** grow tree from one node, min-heap of frontier edges.
- LC 1584 – Min Cost to Connect All Points (solve with Prim's as the alternate practice)
- LC 1135 – Connecting Cities With Minimum Cost (redo with Prim's)
- LC 1489 – Find Critical and Pseudo-Critical Edges in MST

## 14. Bipartite Graph / 2-Coloring
**Signal:** can nodes be split into two groups with no same-group edge; "is this graph odd-cycle-free."
**Technique:** BFS/DFS coloring, alternate colors, fail if conflict found.
- LC 785 – Is Graph Bipartite?
- LC 886 – Possible Bipartition
- LC 1129 – Shortest Path with Alternating Colors

## 15. Bridges and Articulation Points (Tarjan's Low-Link)
**Signal:** find edges/nodes whose removal disconnects the graph.
**Technique:** DFS with discovery time + low-link value.
- LC 1192 – Critical Connections in a Network
- LC 1568 – Minimum Number of Days to Disconnect Island (uses articulation-point-like reasoning)
- GFG/Codeforces "articulation points" tagged problems (underrepresented on LC)

## 16. Strongly Connected Components (Tarjan's / Kosaraju's)
**Signal:** in a directed graph, group nodes that can all reach each other.
**Technique:** Tarjan's single-pass low-link, or Kosaraju's two-pass (DFS + reverse graph DFS).
- LC 1192 – Critical Connections in a Network (SCC-adjacent)
- LC 2360 – Longest Cycle in a Graph (SCC/functional graph reasoning)
- LC 1557 – Minimum Number of Vertices to Reach All Nodes (condensation-graph idea)

## 17. Eulerian Path / Circuit
**Signal:** traverse every edge exactly once.
**Technique:** Hierholzer's algorithm; check degree parity conditions first.
- LC 332 – Reconstruct Itinerary
- LC 753 – Cracking the Safe
- LC 2097 – Valid Arrangement of Pairs

## 18. Grid as Implicit Graph (flood fill / islands)
**Signal:** 2D grid where adjacent cells are edges; no explicit adjacency list needed.
**Technique:** DFS/BFS directly on grid coordinates, mark visited in place or with a set.
- LC 200 – Number of Islands
- LC 130 – Surrounded Regions
- LC 1020 – Number of Enclaves

## 19. Implicit Graph BFS (state-space search)
**Signal:** "graph" isn't given explicitly — states are transformations (word changes, puzzle moves).
**Technique:** treat each valid state as a node, BFS for shortest transformation sequence.
- LC 127 – Word Ladder
- LC 752 – Open the Lock
- LC 773 – Sliding Puzzle

## 20. Graph DP / DAG Memoization
**Signal:** longest/shortest/count of paths in a DAG — no cycles, so memoize per node.
**Technique:** DFS + memo table, process in topological order (implicitly or explicitly).
- LC 329 – Longest Increasing Path in a Matrix
- LC 1976 – Number of Ways to Arrive at Destination
- LC 2246 – Longest Path With Different Adjacent Characters

## 21. Dijkstra with Extra State
**Signal:** shortest path but the "cost" depends on more than just position (fuel left, stops used, keys collected).
**Technique:** min-heap where the node is `(position, extra state)` instead of just `position`.
- LC 787 – Cheapest Flights Within K Stops (state = stops remaining)
- LC 864 – Shortest Path to Get All Keys (state = keys collected, bitmask)
- LC 1928 – Minimum Cost to Reach Destination in Time (state = time spent)

## 22. Network Flow / Max Flow – Min Cut
**Signal:** maximum "throughput" through a capacitated graph, or min cut to disconnect source from sink.
**Technique:** Ford-Fulkerson / Edmonds-Karp (BFS-based augmenting paths).
- LC 1615 – Maximal Network Rank (flow-adjacent, degree-based)
- LC 1298 – Maximum Candies You Can Get from Boxes (flow-of-resources style, BFS/DFS based)
- Codeforces/GFG "max flow min cut" tagged problems (core algorithm underrepresented on LC directly)

## 23. Bipartite Matching
**Signal:** pairing two disjoint sets optimally (jobs to workers, tasks to slots).
**Technique:** Hungarian algorithm or Hopcroft-Karp; on LC often solvable via simpler backtracking/DFS augmenting path.
- LC 1349 – Maximum Students Taking Exam (bitmask + bipartite matching flavor)
- LC 1947 – Maximum Compatibility Score Sum (assignment problem, small N)
- LC 1066 – Campus Bikes II (assignment problem)

## 24. Lowest Common Ancestor (LCA) and Tree Queries
**Signal:** repeated "common ancestor" or "distance between nodes" queries on a tree.
**Technique:** binary lifting, Euler tour + sparse table, or simple parent-pointer walk for one-off queries.
- LC 236 – Lowest Common Ancestor of a Binary Tree
- LC 1483 – Kth Ancestor of a Tree Node (binary lifting)
- LC 1650 – Lowest Common Ancestor of a Binary Tree III

## 25. Tree Diameter / Tree-Specific Graph Techniques
**Signal:** longest path in a tree, or tree-only structural properties (since a tree is a special graph: N-1 edges, no cycles).
**Technique:** two-pass BFS/DFS (farthest node from any node, then farthest from that node), or DP on subtree depths.
- LC 543 – Diameter of Binary Tree
- LC 1245 – Tree Diameter
- LC 2246 – Longest Path With Different Adjacent Characters

## 26. Hamiltonian Path (Bitmask + Graph)
**Signal:** visit every node exactly once — NP-hard in general, feasible only for small N (≤ ~20) via bitmask DP.
**Technique:** `dp[mask][node]` = can/best way to have visited exactly `mask`, currently at `node`.
- LC 943 – Find the Shortest Superstring
- LC 847 – Shortest Path Visiting All Nodes
- LC 980 – Unique Paths III

## 27. Graph Coloring
**Signal:** assign labels/colors to nodes so no adjacent nodes share one, minimize colors or check feasibility.
**Technique:** backtracking for exact coloring (small N), or 2-coloring BFS/DFS for the bipartite special case.
- LC 785 – Is Graph Bipartite? (2-coloring case)
- LC 1042 – Flower Planting With No Adjacent
- LC 1129 – Shortest Path with Alternating Colors

## 28. Union-Find with Weighted/Ratio Relations
**Signal:** union-find where merging also carries a relationship (ratio, offset) between elements, not just connectivity.
**Technique:** parent array stores a weight/ratio relative to parent, updated during path compression.
- LC 399 – Evaluate Division
- LC 1697 – Checking Existence of Edge Length Limited Paths
- LC 990 – Satisfiability of Equality Equations

## 29. Reconstructing Paths / Itinerary (Eulerian + lexical order)
**Signal:** must use every edge exactly once AND return the specific path/order (not just existence).
**Technique:** Hierholzer's algorithm with a priority structure for tie-breaking (e.g., lexical order).
- LC 332 – Reconstruct Itinerary
- LC 2097 – Valid Arrangement of Pairs
- LC 753 – Cracking the Safe

## 30. Shortest Path in Binary/Weighted Grid (BFS/Dijkstra hybrid on grids)
**Signal:** grid-based shortest path but cells have costs or the grid isn't unit-weight — bridges pattern 7-9 with pattern 18.
**Technique:** BFS if unweighted moves, Dijkstra/0-1 BFS if weighted or obstacle-cost grid.
- LC 1091 – Shortest Path in Binary Matrix
- LC 1293 – Shortest Path in a Grid with Obstacles Elimination
- LC 1631 – Path With Minimum Effort

---

## Suggested practice order
1 → 18 → 2 → 3 → 6 → 4 → 5 → 7 → 30 → 9 → 8 → 19 → 20 → 14 → 27 → 10 → 21 → 11 → 12 → 13 → 28 → 15 → 16 → 24 → 25 → 26 → 17 → 29 → 23 → 22

Patterns 3, 4, 9, and 14 (Union-Find, Topological Sort, Dijkstra, Bipartite check) are the four most commonly reused building blocks — nearly every harder graph problem is some combination of these plus one extra twist (extra state, weighted union, or a DP layer on top).
