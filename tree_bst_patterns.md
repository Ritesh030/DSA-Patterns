# Tree & BST Patterns — Complete Practice Reference

Organized roughly from foundational to advanced. Each pattern lists the core recognition signal, the technique, and 2-3 LeetCode problems.

---

## 1. Tree Traversal Basics (Pre/In/Post-order)
**Signal:** need to visit every node in a specific order; base skill everything else builds on.
**Technique:** recursive DFS, or iterative with an explicit stack.
- LC 144 – Binary Tree Preorder Traversal
- LC 94 – Binary Tree Inorder Traversal
- LC 145 – Binary Tree Postorder Traversal

## 2. Level Order Traversal (BFS on Trees)
**Signal:** need results grouped/processed level by level.
**Technique:** queue-based BFS, track level size at each iteration to separate levels.
- LC 102 – Binary Tree Level Order Traversal
- LC 103 – Binary Tree Zigzag Level Order Traversal
- LC 199 – Binary Tree Right Side View

## 3. Top-Down DFS (pass info down via parameters)
**Signal:** each node's answer depends on information accumulated from its ancestors (depth, running sum, path so far).
**Technique:** recursive function takes extra parameter(s) carrying state from parent to child.
- LC 112 – Path Sum
- LC 129 – Sum Root to Leaf Numbers
- LC 987 – Vertical Order Traversal of a Binary Tree

## 4. Bottom-Up DFS (return info up via recursion / subtree aggregation)
**Signal:** each node's answer depends on combining results from its own children.
**Technique:** recursive function returns a value (or tuple) computed from children's return values.
- LC 104 – Maximum Depth of Binary Tree
- LC 543 – Diameter of Binary Tree
- LC 124 – Binary Tree Maximum Path Sum

## 5. BST Property / Search Space Pruning
**Signal:** tree is a BST — left subtree < node < right subtree lets you discard half the tree each step.
**Technique:** compare target to current node, recurse/iterate into only one side.
- LC 700 – Search in a Binary Search Tree
- LC 701 – Insert into a Binary Search Tree
- LC 450 – Delete Node in a BST

## 6. BST Validation
**Signal:** confirm a tree satisfies the BST invariant globally, not just locally between parent and child.
**Technique:** DFS carrying a valid (min, max) range, or inorder traversal checking strictly increasing order.
- LC 98 – Validate Binary Search Tree
- LC 1305 – All Elements in Two Binary Search Trees (validates + merges BSTs)
- LC 333 – Largest BST Subtree

## 7. Kth Smallest/Largest in BST (Inorder Order Property)
**Signal:** BST inorder traversal visits nodes in sorted order — exploit this instead of sorting explicitly.
**Technique:** inorder DFS with an early-stop counter, or Morris inorder for O(1) space.
- LC 230 – Kth Smallest Element in a BST
- LC 897 – Increasing Order Search Tree
- LC 538 – Convert BST to Greater Tree (reverse-inorder variant)

## 8. Tree Construction from Traversals
**Signal:** given one or two traversal orders, rebuild the original tree.
**Technique:** use one traversal to find the root, use it to split the other traversal into left/right subtree ranges, recurse.
- LC 105 – Construct Binary Tree from Preorder and Inorder Traversal
- LC 106 – Construct Binary Tree from Inorder and Postorder Traversal
- LC 1008 – Construct Binary Search Tree from Preorder Traversal

## 9. Path Sum Patterns
**Signal:** find/count paths (root-to-leaf, or any-node-to-any-node) matching a sum condition.
**Technique:** DFS tracking running sum; for "any path" variants, combine with prefix-sum hashing.
- LC 112 – Path Sum
- LC 113 – Path Sum II
- LC 437 – Path Sum III (prefix-sum + hashmap trick)

## 10. Diameter / Depth Patterns
**Signal:** longest path, height, or balance property involving combining left and right subtree depths.
**Technique:** bottom-up DFS returning height, updating a global/outer answer using left-height + right-height at each node.
- LC 104 – Maximum Depth of Binary Tree
- LC 543 – Diameter of Binary Tree
- LC 110 – Balanced Binary Tree

## 11. Lowest Common Ancestor (LCA)
**Signal:** find the deepest node that is an ancestor of two given nodes.
**Technique:** DFS returning whether target(s) found in subtree; for BST, exploit ordering to skip subtrees.
- LC 236 – Lowest Common Ancestor of a Binary Tree
- LC 235 – Lowest Common Ancestor of a Binary Search Tree
- LC 1650 – Lowest Common Ancestor of a Binary Tree III (parent pointers, no root)

## 12. Tree Serialization / Deserialization
**Signal:** convert a tree to a string/array and rebuild it exactly.
**Technique:** preorder DFS with explicit null markers, split/parse back with the same order.
- LC 297 – Serialize and Deserialize Binary Tree
- LC 449 – Serialize and Deserialize BST (can skip null markers, use BST property instead)
- LC 428 – Serialize and Deserialize N-ary Tree

## 13. Symmetric / Mirror / Tree Comparison
**Signal:** compare two trees (or a tree against its own mirror) structurally and by value.
**Technique:** recursive pairwise comparison of two nodes/subtrees at a time.
- LC 101 – Symmetric Tree
- LC 100 – Same Tree
- LC 572 – Subtree of Another Tree

## 14. Tree Flattening / Conversion to List or Linked List
**Signal:** restructure a tree into a linear structure (linked list, sorted doubly-linked list) in place.
**Technique:** DFS (often reverse preorder or postorder) rewiring `left`/`right` pointers as you go.
- LC 114 – Flatten Binary Tree to Linked List
- LC 426 – Convert Binary Search Tree to Sorted Doubly Linked List
- LC 116 – Populating Next Right Pointers in Each Node

## 15. Vertical Order / Boundary / View Traversals
**Signal:** need a specific non-standard traversal — by column, by outline, by visible side.
**Technique:** DFS/BFS tracking (row, col) coordinates, then group/sort by the coordinate that matters.
- LC 199 – Binary Tree Right Side View
- LC 987 – Vertical Order Traversal of a Binary Tree
- LC 545 – Boundary of Binary Tree

## 16. Morris Traversal (O(1) Space Traversal)
**Signal:** need traversal without recursion or an explicit stack — O(1) extra space required.
**Technique:** temporarily thread the tree using leaf-to-successor pointers, then undo the threading as you go.
- LC 94 – Binary Tree Inorder Traversal (solve with Morris as the O(1)-space practice variant)
- LC 99 – Recover Binary Search Tree (classic Morris application)
- LC 173 – Binary Search Tree Iterator (compare Morris vs stack-based approach)

## 17. Trie (Prefix Tree)
**Signal:** repeated prefix-based lookups/insertions on strings (autocomplete, word search, prefix matching).
**Technique:** tree where each node represents one character; children keyed by next character.
- LC 208 – Implement Trie (Prefix Tree)
- LC 211 – Design Add and Search Words Data Structure
- LC 212 – Word Search II

## 18. Segment Tree
**Signal:** range queries (sum/min/max) with point or range updates, need better than O(N) per query.
**Technique:** binary tree over array indices, each node stores an aggregate of its range; build/query/update in O(log N).
- LC 307 – Range Sum Query – Mutable
- LC 315 – Count of Smaller Numbers After Self (segment tree over value range)
- LC 732 – My Calendar III

## 19. Binary Indexed Tree / Fenwick Tree
**Signal:** same range-query-with-updates need as segment tree, but simpler to implement when the operation is a prefix sum/count.
**Technique:** implicit tree over bit representations of indices; update/query in O(log N) with compact code.
- LC 307 – Range Sum Query – Mutable (BIT as the alternate implementation)
- LC 315 – Count of Smaller Numbers After Self (BIT as the alternate implementation)
- LC 1649 – Create Sorted Array through Instructions

## 20. Tree Rerooting DP
**Signal:** need an answer computed "as if rooted at every node," not just the given root.
**Technique:** one DFS pass computes subtree-local answers, a second DFS pass propagates the "rest of the tree" contribution from parent to child.
- LC 834 – Sum of Distances in Tree
- LC 2581 – Count Number of Possible Root Nodes
- LC 1245 – Tree Diameter (can be reframed with rerooting reasoning)

## 21. BST Iterator / Controlled Inorder Generation
**Signal:** need to generate BST elements in sorted order lazily, one at a time, with O(1)-ish amortized cost per call.
**Technique:** maintain an explicit stack pre-populated with the leftmost path, pop and push right-subtree's leftmost path on each `next()`.
- LC 173 – Binary Search Tree Iterator
- LC 230 – Kth Smallest Element in a BST (iterator-style early stop variant)
- LC 285 – Inorder Successor in BST

## 22. Recover / Repair BST
**Signal:** a BST has been slightly corrupted (two nodes swapped) and must be fixed without rebuilding it.
**Technique:** inorder traversal to find the two out-of-order elements, then swap their values back.
- LC 99 – Recover Binary Search Tree
- LC 530 – Minimum Absolute Difference in BST (inorder-adjacent-difference reasoning)
- LC 501 – Find Mode in Binary Search Tree

## 23. N-ary Tree Patterns
**Signal:** node has an arbitrary number of children instead of exactly two.
**Technique:** same DFS/BFS templates as binary trees, just iterate over a children list instead of left/right.
- LC 429 – N-ary Tree Level Order Traversal
- LC 559 – Maximum Depth of N-ary Tree
- LC 1490 – Clone N-ary Tree

## 24. Greedy/Optimal Choice on Trees (cross-reference)
**Signal:** local greedy decision per node (place resource here or defer to parent) provably doesn't lose global optimality.
**Technique:** post-order DFS, decide bottom-up based on children's state.
- LC 968 – Binary Tree Cameras
- LC 979 – Distribute Coins in Binary Tree
- LC 1372 – Longest ZigZag Path in a Binary Tree

## 25. Two-BST / Merge Operations
**Signal:** operate across two separate BSTs (merge, compare all elements, find closest pair across both).
**Technique:** inorder traversal of both into sorted lists, then merge like sorted arrays — or interleave traversal directly.
- LC 1305 – All Elements in Two Binary Search Trees
- LC 1214 – Two Sum BSTs
- LC 99 – Recover Binary Search Tree (single-BST variant of value-repair reasoning)

---

## Suggested practice order
1 → 2 → 4 → 3 → 10 → 9 → 13 → 5 → 6 → 7 → 11 → 8 → 14 → 15 → 12 → 21 → 23 → 25 → 22 → 16 → 24 → 20 → 17 → 18 → 19

Patterns 3 and 4 (top-down vs bottom-up DFS) are the single most important distinction to internalize early — almost every tree problem is one or the other, and misidentifying which one you need is the most common reason a tree solution goes wrong or gets needlessly complicated. Patterns 17–19 (Trie, Segment Tree, Fenwick Tree) are technically trees but function more like specialized data structures — worth treating as a separate practice block once the core traversal patterns (1–16) feel automatic.

## A note on top-down vs. bottom-up
Before coding any tree DFS, ask: **does this node need information from its ancestors, or from its descendants?**
- If ancestors → **top-down**: pass state down as function parameters, and the "answer" is usually built as you go (often via an outer variable or when you hit a leaf).
- If descendants → **bottom-up**: let each recursive call return a value, and combine children's returned values at the current node.
- Some problems (like diameter) need bottom-up ONLY, but still explain informally as "top-down" — the depth returned bottom-up is used to update a running maximum at each node, no parameter passing needed.
Misdiagnosing this is the most common source of overly convoluted tree code.
