# 1137. N-th Tribonacci Number

LeetCode: https://leetcode.com/problems/n-th-tribonacci-number/

## Description
The Tribonacci sequence starts with `T0 = 0`, `T1 = 1`, and `T2 = 1`. Every later term is the sum of the previous three terms: `Tn = Tn-1 + Tn-2 + Tn-3`. Given `n`, return `Tn`.

## Approach
Recursion with memoization. The base cases are `T0 = 0`, `T1 = 1`, and `T2 = 1`. For any larger `n`, recursively find the previous three terms and add them. A memo array stores each term after it is calculated once, so the same term is never calculated again. This keeps the recursion fast even though each call makes three smaller calls.

## Complexity
- Time: O(n)
- Space: O(n)
