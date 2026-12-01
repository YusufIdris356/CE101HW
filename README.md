# CE101 – LeetCode 121: Best Time to Buy and Sell Stock

**Student:** Yusuf Abdulkadir Idris (240170356)
**Course:** CE101 – Algorithms and Computer Programming I, Altınbaş University 
**Problem:** [LeetCode 121 – Best Time to Buy and Sell Stock]
(https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)

## Problem

Given an array of daily stock prices, buy once and sell once on a later day to get the largest possible profit. If no profitable trade exists, return 0. Selling before buying is never allowed.

## Files

| File | Description |
|---|---|
| `original.c` | Starter brute-force solution, O(n²) time, O(n) extra space |
| `optimized_time.c` | One-pass solution, O(n) time, O(1) extra space |
| `optimized_space.c` | Same one-pass program (it already uses O(1) extra space, so no further reduction is possible) |
| `Yusuf Abdulkadir Idris CE101 Assignment` | Written report with answers to Questions 1–5 and the AI-use disclosure |
| `screenshots/test_original.png` | Compile and run of `original.c` on the starter tests |
| `screenshots/extra_tests.png` | Run with the two extra test arrays |


## Tests

| Input | Expected | Notes |
|---|---|---|
| `[7, 1, 5, 3, 6, 4]` | 5 | Buy at 1, sell at 6 |
| `[7, 6, 4, 3, 1]` | 0 | Prices only fall |
| `[5]` | 0 | Edge case: one price |
| `[3, 11, 2]` | 8 | Buy at 3, sell at 11; the later drop is unusable |

All versions give the expected results.

## Complexity summary

| Version | Time | Auxiliary space |
|---|---|---|
| `original.c` | O(n²) | O(n) (`bestForBuy` array) |
| `optimized_time.c` / `optimized_space.c` | O(n) | O(1) |

**Main idea of the optimization:** scan the prices once and remember the lowest price seen so far. For each day, the best profit from selling that day is `price - lowestSoFar`. Keep the largest value.

## AI use

I used Claude.ai as a learning aid. 
