# CDAC Longest Valid Parentheses

## Problem Statement

Given a string containing only '(' and ')',
find the length of the longest valid
well-formed parentheses substring.

## Programming Language

Java

## Approach

Stack-based approach is used to store the
indices of parentheses.

The initial index -1 is used as a base index
to calculate the length of valid substrings.

## Complexity

Time Complexity: O(n)

Space Complexity: O(n)

## Sample Test Cases

Input: "(()"
Output: 2

Input: ")()())"
Output: 4

Input: ""
Output: 0
