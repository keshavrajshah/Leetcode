# 104. Maximum Depth of Binary Tree

LeetCode: https://leetcode.com/problems/maximum-depth-of-binary-tree/

## Description
Given the root of a binary tree, return its maximum depth. The depth is the number of nodes on the longest path from the root down to a leaf node. An empty tree has depth 0.

## Approach
Recursion on the tree. An empty node is the base case and returns 0. For any other node, recursively find the depth of its left subtree and the depth of its right subtree. The answer for this node is 1 (for the node itself) plus the larger of those two depths. The results bubble back up from the leaves to the root.

## Complexity
- Time: O(n), where n is the number of nodes
- Space: O(h), where h is the height of the tree, for the recursion call stack
