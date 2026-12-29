# 100. Same Tree

[LeetCode link](https://leetcode.com/problems/same-tree/)

Given the roots of two binary trees `p` and `q`, check whether they are the same tree. Two trees are the same when they have the same shape and every matching node holds the same value. Return `true` if they are the same, otherwise return `false`.

## Approach

Compare the two trees node by node with recursion:

1. If both nodes are empty (`nullptr`), this part matches, so return `true`.
2. If only one node is empty, the shapes differ, so return `false`.
3. If the two values differ, return `false`.
4. Otherwise, recursively check the left children together and the right children together. Both sides must match.

## Complexity

- Time: O(n), where n is the number of nodes visited. In the worst case every node is checked once.
- Space: O(h) for the recursion call stack, where h is the height of the tree.
