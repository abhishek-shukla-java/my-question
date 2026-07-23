# Longest Valid Parentheses

## Problem Statement
Given a string containing just the characters `(` and `)`, this program calculates the length of the longest valid (well-formed) parentheses substring.

**Example:**
* **Input:** `s = ")()())"`
* **Output:** `4` (The longest valid substring is `"()()"`)

## Approach: Optimal Two-Pass Algorithm
Most standard solutions for this problem rely on a `Stack`, which requires $O(N)$ extra memory. This repository implements an optimized two-pass approach (left-to-right, then right-to-left) using simple counters to track the parenthesis balance. 

* **Time Complexity:** $O(N)$ — The string is traversed exactly twice, making it highly performant for large inputs.
* **Space Complexity:** $O(1)$ — Zero dynamic data structures are used. The logic relies entirely on two integer variables, strictly adhering to enterprise memory constraints.

## How to Run
1. Compile the code: `javac my-code.java`
2. Execute: `java Solution`
