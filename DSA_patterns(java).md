# DSA Interview Patterns — Complete Problem Reference
---

## Table of Contents

- [1. Arrays](#1-arrays)
  - [Linear Traversal](#pattern-linear-traversal)
  - [Two Pointers](#pattern-two-pointers)
  - [Sliding Window Fixed](#pattern-sliding-window-fixed)
  - [Sliding Window Variable](#pattern-sliding-window-variable)
  - [Prefix Sum](#pattern-prefix-sum)
  - [Difference Array](#pattern-difference-array)
  - [Kadane's Algorithm](#pattern-kadanes-algorithm)
  - [Binary Search](#pattern-binary-search)
  - [Binary Search on Answer](#pattern-binary-search-on-answer)
  - [Sorting Based](#pattern-sorting-based)
  - [Merge Intervals](#pattern-merge-intervals)
  - [Matrix Traversal](#pattern-matrix-traversal)
  - [Dutch National Flag](#pattern-dutch-national-flag)
  - [Cyclic Sort](#pattern-cyclic-sort)

- [2. Strings](#2-strings)
  - [Two Pointers (Strings)](#pattern-two-pointers-strings)
  - [Sliding Window (Strings)](#pattern-sliding-window-strings)
  - [Character Frequency](#pattern-character-frequency)
  - [Hashing (Strings)](#pattern-hashing-strings)
  - [String Parsing](#pattern-string-parsing)
  - [KMP](#pattern-kmp)
  - [Trie](#pattern-trie)

- [3. Hashing](#3-hashing)
  - [Frequency Count](#pattern-frequency-count)
  - [HashMap Lookup](#pattern-hashmap-lookup)
  - [Prefix Sum + HashMap](#pattern-prefix-sum--hashmap)
  - [HashSet](#pattern-hashset)
  - [Grouping](#pattern-grouping)

- [4. Linked List](#4-linked-list)
  - [Fast & Slow Pointer](#pattern-fast--slow-pointer)
  - [Reverse](#pattern-reverse)
  - [Merge](#pattern-merge)
  - [Dummy Node](#pattern-dummy-node)

- [5. Stack](#5-stack)
  - [Basic Stack](#pattern-basic-stack)
  - [Monotonic Stack Decreasing](#pattern-monotonic-stack-decreasing)
  - [Monotonic Stack Increasing](#pattern-monotonic-stack-increasing)
  - [Expression Evaluation](#pattern-expression-evaluation)

- [6. Queue / Deque](#6-queue--deque)
  - [BFS Queue](#pattern-bfs-queue)
  - [Monotonic Deque](#pattern-monotonic-deque)

- [7. Heap](#7-heap)
  - [Top K](#pattern-top-k)
  - [Running Median](#pattern-running-median)
  - [Greedy Heap](#pattern-greedy-heap)

- [8. Trees](#8-trees)
  - [DFS (Trees)](#pattern-dfs-trees)
  - [BFS (Trees)](#pattern-bfs-trees)
  - [BST](#pattern-bst)
  - [Tree Construction](#pattern-tree-construction)
  - [Tree DP](#pattern-tree-dp)

- [9. Graphs](#9-graphs)
  - [DFS (Graphs)](#pattern-dfs-graphs)
  - [BFS (Graphs)](#pattern-bfs-graphs)
  - [Topological Sort](#pattern-topological-sort)
  - [Union Find](#pattern-union-find)
  - [Dijkstra](#pattern-dijkstra)

- [10. Backtracking](#10-backtracking)
  - [Subsets](#pattern-subsets)
  - [Permutations](#pattern-permutations)
  - [Combination](#pattern-combination)
  - [Grid Backtracking](#pattern-grid-backtracking)

- [11. Dynamic Programming](#11-dynamic-programming)
  - [1D DP](#pattern-1d-dp)
  - [2D DP](#pattern-2d-dp)
  - [Knapsack](#pattern-knapsack)
  - [LIS](#pattern-lis)
  - [DP on Strings](#pattern-dp-on-strings)
  - [Interval DP](#pattern-interval-dp)

- [12. Greedy](#12-greedy)
  - [Interval Greedy](#pattern-interval-greedy)
  - [Jump Problems](#pattern-jump-problems)

- [13. Bit Manipulation](#13-bit-manipulation)
  - [XOR](#pattern-xor)
  - [Bitmask](#pattern-bitmask)

- [14. Segment Tree / BIT](#14-segment-tree--bit-fenwick-tree)
  - [Range Queries](#pattern-range-queries)

- [15. Multi-Source BFS](#15-multi-source-bfs)

- [16. Bellman-Ford](#16-bellman-ford)

- [17. Minimum Spanning Tree](#17-minimum-spanning-tree)

- [18. DP + Bitmask](#18-dp--bitmask)

- [19. Floyd's Cycle Detection](#19-floyds-cycle-detection-standalone)

---

## Problem Index (by LeetCode number)

| # | Problem | Pattern | Section |
|---|---------|---------|---------|
| 1 | Two Sum | HashMap Lookup | [Hashing](#pattern-hashmap-lookup) |
| 3 | Longest Substring Without Repeating Characters | Sliding Window Variable | [Arrays](#pattern-sliding-window-variable) |
| 8 | String to Integer (atoi) | String Parsing | [Strings](#pattern-string-parsing) |
| 11 | Container With Most Water | Two Pointers | [Arrays](#pattern-two-pointers) |
| 15 | 3Sum | Sorting Based | [Arrays](#pattern-sorting-based) |
| 18 | 4Sum | Sorting Based | [Arrays](#pattern-sorting-based) |
| 19 | Remove Nth Node From End | Dummy Node | [Linked List](#pattern-dummy-node) |
| 20 | Valid Parentheses | Basic Stack | [Stack](#pattern-basic-stack) |
| 21 | Merge Two Sorted Lists | Merge | [Linked List](#pattern-merge) |
| 23 | Merge K Sorted Lists | Merge / K-way | [Linked List](#pattern-merge) |
| 24 | Swap Nodes in Pairs | Dummy Node | [Linked List](#pattern-dummy-node) |
| 25 | Reverse Nodes in k-Group | Reverse | [Linked List](#pattern-reverse) |
| 28 | Find Index of First Occurrence | KMP | [Strings](#pattern-kmp) |
| 33 | Search in Rotated Sorted Array | Binary Search | [Arrays](#pattern-binary-search) |
| 35 | Search Insert Position | Binary Search | [Arrays](#pattern-binary-search) |
| 37 | Sudoku Solver | Grid Backtracking | [Backtracking](#pattern-grid-backtracking) |
| 39 | Combination Sum | Combination | [Backtracking](#pattern-combination) |
| 40 | Combination Sum II | Combination | [Backtracking](#pattern-combination) |
| 41 | First Missing Positive | Cyclic Sort | [Arrays](#pattern-cyclic-sort) |
| 45 | Jump Game II | Jump Problems | [Greedy](#pattern-jump-problems) |
| 46 | Permutations | Permutations | [Backtracking](#pattern-permutations) |
| 47 | Permutations II | Permutations | [Backtracking](#pattern-permutations) |
| 48 | Rotate Image | Matrix Traversal | [Arrays](#pattern-matrix-traversal) |
| 49 | Group Anagrams | Hashing | [Strings](#pattern-hashing-strings) |
| 51 | N-Queens | Grid Backtracking | [Backtracking](#pattern-grid-backtracking) |
| 53 | Maximum Subarray | Kadane's | [Arrays](#pattern-kadanes-algorithm) |
| 54 | Spiral Matrix | Matrix Traversal | [Arrays](#pattern-matrix-traversal) |
| 55 | Jump Game | Jump Problems | [Greedy](#pattern-jump-problems) |
| 56 | Merge Intervals | Merge Intervals | [Arrays](#pattern-merge-intervals) |
| 57 | Insert Interval | Merge Intervals | [Arrays](#pattern-merge-intervals) |
| 62 | Unique Paths | 2D DP | [DP](#pattern-2d-dp) |
| 70 | Climbing Stairs | 1D DP | [DP](#pattern-1d-dp) |
| 72 | Edit Distance | 2D DP | [DP](#pattern-2d-dp) |
| 73 | Set Matrix Zeroes | Matrix Traversal | [Arrays](#pattern-matrix-traversal) |
| 75 | Sort Colors | Dutch National Flag | [Arrays](#pattern-dutch-national-flag) |
| 76 | Minimum Window Substring | Sliding Window | [Strings](#pattern-sliding-window-strings) |
| 78 | Subsets | Subsets | [Backtracking](#pattern-subsets) |
| 79 | Word Search | Grid Backtracking | [Backtracking](#pattern-grid-backtracking) |
| 84 | Largest Rectangle in Histogram | Monotonic Stack | [Stack](#pattern-monotonic-stack-increasing) |
| 90 | Subsets II | Subsets | [Backtracking](#pattern-subsets) |
| 92 | Reverse Linked List II | Reverse | [Linked List](#pattern-reverse) |
| 98 | Validate BST | BST | [Trees](#pattern-bst) |
| 102 | Binary Tree Level Order Traversal | BFS | [Trees](#pattern-bfs-trees) |
| 103 | Zigzag Level Order Traversal | BFS | [Trees](#pattern-bfs-trees) |
| 104 | Maximum Depth of Binary Tree | DFS | [Trees](#pattern-dfs-trees) |
| 105 | Construct Binary Tree | Tree Construction | [Trees](#pattern-tree-construction) |
| 112 | Path Sum | DFS | [Trees](#pattern-dfs-trees) |
| 124 | Binary Tree Maximum Path Sum | Tree DP | [Trees](#pattern-tree-dp) |
| 125 | Valid Palindrome | Two Pointers | [Strings](#pattern-two-pointers-strings) |
| 127 | Word Ladder | BFS | [Graphs](#pattern-bfs-graphs) |
| 128 | Longest Consecutive Sequence | HashSet | [Hashing](#pattern-hashset) |
| 133 | Clone Graph | DFS | [Graphs](#pattern-dfs-graphs) |
| 136 | Single Number | XOR | [Bit Manipulation](#pattern-xor) |
| 141 | Linked List Cycle | Fast & Slow Pointer | [Linked List](#pattern-fast--slow-pointer) |
| 150 | Evaluate Reverse Polish Notation | Expression Eval | [Stack](#pattern-expression-evaluation) |
| 155 | Min Stack | Basic Stack | [Stack](#pattern-basic-stack) |
| 167 | Two Sum II | Two Pointers | [Arrays](#pattern-two-pointers) |
| 169 | Majority Element | Linear Traversal | [Arrays](#pattern-linear-traversal) |
| 179 | Largest Number | Sorting Based | [Arrays](#pattern-sorting-based) |
| 197 | House Robber | 1D DP | [DP](#pattern-1d-dp) |
| 199 | Binary Tree Right Side View | BFS | [Trees](#pattern-bfs-trees) |
| 200 | Number of Islands | DFS | [Graphs](#pattern-dfs-graphs) |
| 202 | Happy Number | HashMap Lookup | [Hashing](#pattern-hashmap-lookup) |
| 205 | Isomorphic Strings | Hashing | [Strings](#pattern-hashing-strings) |
| 206 | Reverse Linked List | Reverse | [Linked List](#pattern-reverse) |
| 207 | Course Schedule | Topological Sort | [Graphs](#pattern-topological-sort) |
| 208 | Implement Trie | Trie | [Strings](#pattern-trie) |
| 209 | Minimum Size Subarray Sum | Sliding Window | [Arrays](#pattern-sliding-window-variable) |
| 210 | Course Schedule II | Topological Sort | [Graphs](#pattern-topological-sort) |
| 215 | Kth Largest Element | Top K | [Heap](#pattern-top-k) |
| 217 | Contains Duplicate | HashMap Lookup | [Hashing](#pattern-hashmap-lookup) |
| 230 | Kth Smallest in BST | BST | [Trees](#pattern-bst) |
| 235 | LCA of BST | BST | [Trees](#pattern-bst) |
| 239 | Sliding Window Maximum | Monotonic Deque | [Queue](#pattern-monotonic-deque) |
| 242 | Valid Anagram | Character Frequency | [Strings](#pattern-character-frequency) |
| 260 | Single Number III | XOR | [Bit Manipulation](#pattern-xor) |
| 268 | Missing Number | XOR | [Bit Manipulation](#pattern-xor) |
| 283 | Move Zeroes | Two Pointers | [Arrays](#pattern-two-pointers) |
| 287 | Find the Duplicate Number | Cyclic Sort / Floyd's | [Arrays](#pattern-cyclic-sort) |
| 290 | Word Pattern | Hashing | [Strings](#pattern-hashing-strings) |
| 295 | Find Median from Data Stream | Running Median | [Heap](#pattern-running-median) |
| 300 | Longest Increasing Subsequence | LIS | [DP](#pattern-lis) |
| 303 | Range Sum Query | Prefix Sum | [Arrays](#pattern-prefix-sum) |
| 307 | Range Sum Query Mutable | Segment Tree/BIT | [Segment Tree](#pattern-range-queries) |
| 312 | Burst Balloons | Interval DP | [DP](#pattern-interval-dp) |
| 315 | Count of Smaller Numbers After Self | BIT | [Segment Tree](#pattern-range-queries) |
| 318 | Maximum Product of Word Lengths | Bitmask | [Bit Manipulation](#pattern-bitmask) |
| 322 | Coin Change | 1D DP | [DP](#pattern-1d-dp) |
| 337 | House Robber III | Tree DP | [Trees](#pattern-tree-dp) |
| 338 | Counting Bits | Bitmask | [Bit Manipulation](#pattern-bitmask) |
| 344 | Reverse String | Two Pointers | [Strings](#pattern-two-pointers-strings) |
| 345 | Reverse Vowels | Two Pointers | [Strings](#pattern-two-pointers-strings) |
| 347 | Top K Frequent Elements | Frequency Count / Top K | [Hashing](#pattern-frequency-count) |
| 349 | Intersection of Two Arrays | HashSet | [Hashing](#pattern-hashset) |
| 383 | Ransom Note | Character Frequency | [Strings](#pattern-character-frequency) |
| 389 | Find the Difference | Character Frequency | [Strings](#pattern-character-frequency) |
| 394 | Decode String | String Parsing | [Strings](#pattern-string-parsing) |
| 410 | Split Array Largest Sum | Binary Search on Answer | [Arrays](#pattern-binary-search-on-answer) |
| 416 | Partition Equal Subset Sum | Knapsack | [DP](#pattern-knapsack) |
| 417 | Pacific Atlantic Water Flow | Multi-Source BFS | [Multi-Source BFS](#15-multi-source-bfs) |
| 435 | Non-overlapping Intervals | Merge Intervals | [Arrays](#pattern-merge-intervals) |
| 448 | Find All Disappeared Numbers | Cyclic Sort | [Arrays](#pattern-cyclic-sort) |
| 451 | Sort Characters by Frequency | Frequency Count | [Hashing](#pattern-frequency-count) |
| 452 | Min Arrows to Burst Balloons | Interval Greedy | [Greedy](#pattern-interval-greedy) |
| 494 | Target Sum | Knapsack | [DP](#pattern-knapsack) |
| 496 | Next Greater Element I | Monotonic Stack | [Stack](#pattern-monotonic-stack-decreasing) |
| 502 | IPO | Greedy Heap | [Heap](#pattern-greedy-heap) |
| 516 | Longest Palindromic Subsequence | DP on Strings | [DP](#pattern-dp-on-strings) |
| 523 | Continuous Subarray Sum | Prefix Sum | [Arrays](#pattern-prefix-sum) |
| 525 | Contiguous Array | Prefix Sum + HashMap | [Hashing](#pattern-prefix-sum--hashmap) |
| 542 | 01 Matrix | Multi-Source BFS | [Multi-Source BFS](#15-multi-source-bfs) |
| 543 | Diameter of Binary Tree | DFS | [Trees](#pattern-dfs-trees) |
| 547 | Number of Provinces | Union Find | [Graphs](#pattern-union-find) |
| 560 | Subarray Sum Equals K | Prefix Sum + HashMap | [Arrays](#pattern-prefix-sum) |
| 567 | Permutation in String | Sliding Window | [Strings](#pattern-sliding-window-strings) |
| 609 | Find Duplicate File in System | Grouping | [Hashing](#pattern-grouping) |
| 643 | Maximum Average Subarray I | Sliding Window Fixed | [Arrays](#pattern-sliding-window-fixed) |
| 647 | Palindromic Substrings | DP on Strings | [DP](#pattern-dp-on-strings) |
| 684 | Redundant Connection | Union Find | [Graphs](#pattern-union-find) |
| 695 | Max Area of Island | DFS | [Graphs](#pattern-dfs-graphs) |
| 704 | Binary Search | Binary Search | [Arrays](#pattern-binary-search) |
| 721 | Accounts Merge | Union Find | [Graphs](#pattern-union-find) |
| 739 | Daily Temperatures | Monotonic Stack | [Stack](#pattern-monotonic-stack-decreasing) |
| 743 | Network Delay Time | Dijkstra | [Graphs](#pattern-dijkstra) |
| 787 | Cheapest Flights Within K Stops | Bellman-Ford | [Bellman-Ford](#16-bellman-ford) |
| 847 | Shortest Path Visiting All Nodes | DP + Bitmask | [DP + Bitmask](#18-dp--bitmask) |
| 875 | Koko Eating Bananas | Binary Search on Answer | [Arrays](#pattern-binary-search-on-answer) |
| 876 | Middle of Linked List | Fast & Slow Pointer | [Linked List](#pattern-fast--slow-pointer) |
| 904 | Fruit Into Baskets | Sliding Window Variable | [Arrays](#pattern-sliding-window-variable) |
| 973 | K Closest Points to Origin | Top K | [Heap](#pattern-top-k) |
| 994 | Rotting Oranges | BFS Queue | [Queue](#pattern-bfs-queue) |
| 1011 | Capacity to Ship Packages | Binary Search on Answer | [Arrays](#pattern-binary-search-on-answer) |
| 1094 | Car Pooling | Difference Array | [Arrays](#pattern-difference-array) |
| 1109 | Corporate Flight Bookings | Difference Array | [Arrays](#pattern-difference-array) |
| 1631 | Path With Minimum Effort | Dijkstra | [Graphs](#pattern-dijkstra) |
| 1642 | Furthest Building You Can Reach | Greedy Heap | [Heap](#pattern-greedy-heap) |
| 1749 | Maximum Absolute Sum | Kadane's | [Arrays](#pattern-kadanes-algorithm) |
| 1868 | Min Cost to Connect All Points | MST (Kruskal) | [MST](#17-minimum-spanning-tree) |
| 2461 | Max Sum of Distinct Subarrays | Sliding Window Fixed | [Arrays](#pattern-sliding-window-fixed) |
## 1. ARRAYS

### Pattern: Linear Traversal

---

#### Find Maximum in Array
**Link:** [https://leetcode.com/problems/find-maximum-in-array/](https://leetcode.com/problems/find-maximum-in-array/)  
**Problem:** Given an integer array `nums`, return the maximum element.

```java
public int findMax(int[] nums) {
    int maxVal = Integer.MIN_VALUE;
    for (int n : nums) maxVal = Math.max(maxVal, n);
    return maxVal;
}
```

**Example 1:**
**Input:** `nums = [1, 5, 3, 9, 2]`
**Output:** `9`
**Explanation:** The maximum value in the array is 9.

**Example 2:**
**Input:** `nums = [-1, -5, -3]`
**Output:** `-1`
**Explanation:** The maximum value in the array is -1.

---

#### 121. Best Time to Buy and Sell Stock
**Link:** [https://leetcode.com/problems/best-time-to-buy-and-sell-stock/](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)  
**Problem:** You are given an array `prices` where `prices[i]` is the price of a given stock on the ith day. You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock. Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.

```java
public int maxProfit(int[] prices) {
    int minPrice = Integer.MAX_VALUE, maxProfit = 0;
    for (int p : prices) {
        minPrice = Math.min(minPrice, p);
        maxProfit = Math.max(maxProfit, p - minPrice);
    }
    return maxProfit;
}
```

**Example 1:**
**Input:** `prices = [7,1,5,3,6,4]`
**Output:** `5`
**Explanation:** Buy on day 2 (price = 1) and sell on day 5 (price = 6), profit = 6-1 = 5. Note that buying on day 2 and selling on day 1 is not allowed because you must buy before you sell.

**Example 2:**
**Input:** `prices = [7,6,4,3,1]`
**Output:** `0`
**Explanation:** In this case, no transactions are done and the max profit = 0.

---

#### 169. Majority Element
**Link:** [https://leetcode.com/problems/majority-element/](https://leetcode.com/problems/majority-element/)  
**Problem:** Given an array `nums` of size `n`, return the majority element. The majority element is the element that appears more than `⌊n / 2⌋` times. You may assume that the majority element always exists in the array.

```java
public int majorityElement(int[] nums) {
    int count = 0, candidate = 0;
    for (int n : nums) {
        if (count == 0) candidate = n;
        count += (n == candidate) ? 1 : -1;
    }
    return candidate;
}
```

**Example 1:**
**Input:** `nums = [3,2,3]`
**Output:** `3`
**Explanation:** The element 3 appears 2 times, which is > 3/2.

**Example 2:**
**Input:** `nums = [2,2,1,1,1,2,2]`
**Output:** `2`
**Explanation:** The element 2 appears 4 times, which is > 7/2.

---

### Pattern: Two Pointers

---

#### 167. Two Sum II
**Link:** [https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)  
**Problem:** Given a 1-indexed array of integers `numbers` that is already sorted in non-decreasing order, find two numbers such that they add up to a specific `target` number. Return the indices of the two numbers as an integer array `[index1, index2]` of length 2.

```java
public int[] twoSum(int[] numbers, int target) {
    int l = 0, r = numbers.length - 1;
    while (l < r) {
        int sum = numbers[l] + numbers[r];
        if (sum == target) return new int[]{l + 1, r + 1};
        else if (sum < target) l++;
        else r--;
    }
    return new int[]{};
}
```

**Example 1:**
**Input:** `numbers = [2,7,11,15], target = 9`
**Output:** `[1,2]`
**Explanation:** The sum of 2 and 7 is 9. Therefore, index1 = 1, index2 = 2. We return [1, 2].

**Example 2:**
**Input:** `numbers = [2,3,4], target = 6`
**Output:** `[1,3]`
**Explanation:** The sum of 2 and 4 is 6. Therefore index1 = 1, index2 = 3. We return [1, 3].

---

#### 11. Container With Most Water
**Link:** [https://leetcode.com/problems/container-with-most-water/](https://leetcode.com/problems/container-with-most-water/)  
**Problem:** You are given an integer array `height` of length `n`. There are `n` vertical lines drawn such that the two endpoints of the ith line are `(i, 0)` and `(i, height[i])`. Find two lines that together with the x-axis form a container, such that the container contains the most water. Return the maximum amount of water a container can store.

```java
public int maxArea(int[] height) {
    int l = 0, r = height.length - 1, res = 0;
    while (l < r) {
        res = Math.max(res, Math.min(height[l], height[r]) * (r - l));
        if (height[l] < height[r]) l++;
        else r--;
    }
    return res;
}
```

**Example 1:**
**Input:** `height = [1,8,6,2,5,4,8,3,7]`
**Output:** `49`
**Explanation:** The above vertical lines are represented by array [1,8,6,2,5,4,8,3,7]. In this case, the max area of water (blue section) the container can contain is 49.

**Example 2:**
**Input:** `height = [1,1]`
**Output:** `1`
**Explanation:** The max area is 1 * 1 = 1.

---

#### 283. Move Zeroes
**Link:** [https://leetcode.com/problems/move-zeroes/](https://leetcode.com/problems/move-zeroes/)  
**Problem:** Given an integer array `nums`, move all 0's to the end of it while maintaining the relative order of the non-zero elements. Note that you must do this in-place without making a copy of the array.

```java
public void moveZeroes(int[] nums) {
    int pos = 0;
    for (int n : nums) if (n != 0) nums[pos++] = n;
    while (pos < nums.length) nums[pos++] = 0;
}
```

**Example 1:**
**Input:** `nums = [0,1,0,3,12]`
**Output:** `[1,3,12,0,0]`
**Explanation:** Move all zeros to the end, keeping the original order of 1, 3, 12.

**Example 2:**
**Input:** `nums = [0]`
**Output:** `[0]`
**Explanation:** A single zero remains as is.

---

### Pattern: Sliding Window (Fixed)

---

#### 643. Maximum Average Subarray I
**Link:** [https://leetcode.com/problems/maximum-average-subarray-i/](https://leetcode.com/problems/maximum-average-subarray-i/)  
**Problem:** You are given an integer array `nums` consisting of `n` elements, and an integer `k`. Find a contiguous subarray whose length is equal to `k` that has the maximum average value and return this value.

```java
public double findMaxAverage(int[] nums, int k) {
    double sum = 0;
    for (int i = 0; i < k; i++) sum += nums[i];
    double maxSum = sum;
    for (int i = k; i < nums.length; i++) {
        sum += nums[i] - nums[i - k];
        maxSum = Math.max(maxSum, sum);
    }
    return maxSum / k;
}
```

**Example 1:**
**Input:** `nums = [1,12,-5,-6,50,3], k = 4`
**Output:** `12.75000`
**Explanation:** Maximum average is (12 - 5 - 6 + 50) / 4 = 51 / 4 = 12.75

**Example 2:**
**Input:** `nums = [5], k = 1`
**Output:** `5.00000`
**Explanation:** Maximum average is 5 / 1 = 5.

---

#### 2461. Maximum Sum of Distinct Subarrays With Length K
**Link:** [https://leetcode.com/problems/maximum-sum-of-distinct-subarrays-with-length-k/](https://leetcode.com/problems/maximum-sum-of-distinct-subarrays-with-length-k/)  
**Problem:** You are given an integer array `nums` and an integer `k`. Find the maximum subarray sum of all the subarrays of `nums` that meet the following conditions: the length of the subarray is `k`, and all the elements of the subarray are distinct. Return the maximum subarray sum of all the subarrays that meet the conditions. If no subarray meets the conditions, return 0.

```java
public long maximumSubarraySum(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    long sum = 0, res = 0;
    for (int i = 0; i < nums.length; i++) {
        freq.put(nums[i], freq.getOrDefault(nums[i], 0) + 1);
        sum += nums[i];
        if (i >= k) {
            int remove = nums[i - k];
            freq.put(remove, freq.get(remove) - 1);
            if (freq.get(remove) == 0) freq.remove(remove);
            sum -= remove;
        }
        if (i >= k - 1 && freq.size() == k) res = Math.max(res, sum);
    }
    return res;
}
```

**Example 1:**
**Input:** `nums = [1,5,4,2,9,9,9], k = 3`
**Output:** `15`
**Explanation:** The subarrays of nums with length 3 are:
- [1,5,4] which meets the requirements and has a sum of 10.
- [5,4,2] which meets the requirements and has a sum of 11.
- [4,2,9] which meets the requirements and has a sum of 15.
- [2,9,9] which does not meet the requirements because the element 9 is repeated.
- [9,9,9] which does not meet the requirements because the element 9 is repeated.
We return 15 because it is the maximum subarray sum of all the subarrays that meet the conditions.

**Example 2:**
**Input:** `nums = [4,4,4], k = 3`
**Output:** `0`
**Explanation:** The subarrays of nums with length 3 are:
- [4,4,4] which does not meet the requirements because the element 4 is repeated.
We return 0 because no subarrays meet the conditions.

---

### Pattern: Sliding Window (Variable)

---

#### 3. Longest Substring Without Repeating Characters
**Link:** [https://leetcode.com/problems/longest-substring-without-repeating-characters/](https://leetcode.com/problems/longest-substring-without-repeating-characters/)  
**Problem:** Given a string `s`, find the length of the longest substring without repeating characters.

```java
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> mp = new HashMap<>();
    int l = 0, res = 0;
    for (int r = 0; r < s.length(); r++) {
        char c = s.charAt(r);
        if (mp.containsKey(c)) l = Math.max(l, mp.get(c) + 1);
        mp.put(c, r);
        res = Math.max(res, r - l + 1);
    }
    return res;
}
```

**Example 1:**
**Input:** `s = "abcabcbb"`
**Output:** `3`
**Explanation:** The answer is "abc", with the length of 3.

**Example 2:**
**Input:** `s = "bbbbb"`
**Output:** `1`
**Explanation:** The answer is "b", with the length of 1.

---

#### 209. Minimum Size Subarray Sum
**Link:** [https://leetcode.com/problems/minimum-size-subarray-sum/](https://leetcode.com/problems/minimum-size-subarray-sum/)  
**Problem:** Given an array of positive integers `nums` and a positive integer `target`, return the minimal length of a subarray whose sum is greater than or equal to `target`. If there is no such subarray, return 0 instead.

```java
public int minSubArrayLen(int target, int[] nums) {
    int l = 0, sum = 0, res = Integer.MAX_VALUE;
    for (int r = 0; r < nums.length; r++) {
        sum += nums[r];
        while (sum >= target) {
            res = Math.min(res, r - l + 1);
            sum -= nums[l++];
        }
    }
    return res == Integer.MAX_VALUE ? 0 : res;
}
```

**Example 1:**
**Input:** `target = 7, nums = [2,3,1,2,4,3]`
**Output:** `2`
**Explanation:** The subarray [4,3] has the minimal length under the problem constraint.

**Example 2:**
**Input:** `target = 4, nums = [1,4,4]`
**Output:** `1`
**Explanation:** The subarray [4] has length 1.

---

#### 904. Fruit Into Baskets
**Link:** [https://leetcode.com/problems/fruit-into-baskets/](https://leetcode.com/problems/fruit-into-baskets/)  
**Problem:** You are visiting a farm that has a single row of fruit trees arranged from left to right. The trees are represented by an integer array `fruits` where `fruits[i]` is the type of fruit the ith tree produces. You want to collect as much fruit as possible with two baskets, where each basket can only hold a single type of fruit. Starting from any tree, you must pick exactly one fruit from every tree (including the start tree) while moving to the right. Return the maximum number of fruits you can pick.

```java
public int totalFruit(int[] fruits) {
    Map<Integer, Integer> basket = new HashMap<>();
    int l = 0, res = 0;
    for (int r = 0; r < fruits.length; r++) {
        basket.put(fruits[r], basket.getOrDefault(fruits[r], 0) + 1);
        while (basket.size() > 2) {
            basket.put(fruits[l], basket.get(fruits[l]) - 1);
            if (basket.get(fruits[l]) == 0) basket.remove(fruits[l]);
            l++;
        }
        res = Math.max(res, r - l + 1);
    }
    return res;
}
```

**Example 1:**
**Input:** `fruits = [1,2,1]`
**Output:** `3`
**Explanation:** We can pick from all 3 trees.

**Example 2:**
**Input:** `fruits = [0,1,2,2]`
**Output:** `3`
**Explanation:** We can pick from trees [1,2,2].

---

### Pattern: Prefix Sum

---

#### 303. Range Sum Query - Immutable
**Link:** [https://leetcode.com/problems/range-sum-query-immutable/](https://leetcode.com/problems/range-sum-query-immutable/)  
**Problem:** Given an integer array `nums`, handle multiple queries of the following type: Calculate the sum of the elements of `nums` between indices `left` and `right` inclusive where `left <= right`.

```java
class NumArray {
    private int[] prefix;

    public NumArray(int[] nums) {
        prefix = new int[nums.length + 1];
        for (int i = 0; i < nums.length; i++)
            prefix[i + 1] = prefix[i] + nums[i];
    }

    public int sumRange(int left, int right) {
        return prefix[right + 1] - prefix[left];
    }
}
```

**Example 1:**
**Input:** 
`["NumArray", "sumRange", "sumRange", "sumRange"]`
`[[[-2, 0, 3, -5, 2, -1]], [0, 2], [2, 5], [0, 5]]`
**Output:** `[null, 1, -1, -3]`
**Explanation:** 
NumArray numArray = new NumArray([-2, 0, 3, -5, 2, -1]);
numArray.sumRange(0, 2); // return (-2) + 0 + 3 = 1
numArray.sumRange(2, 5); // return 3 + (-5) + 2 + (-1) = -1
numArray.sumRange(0, 5); // return (-2) + 0 + 3 + (-5) + 2 + (-1) = -3

---

#### 560. Subarray Sum Equals K
**Link:** [https://leetcode.com/problems/subarray-sum-equals-k/](https://leetcode.com/problems/subarray-sum-equals-k/)  
**Problem:** Given an array of integers `nums` and an integer `k`, return the total number of subarrays whose sum equals to `k`.

```java
public int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> mp = new HashMap<>();
    mp.put(0, 1);
    int sum = 0, res = 0;
    for (int n : nums) {
        sum += n;
        res += mp.getOrDefault(sum - k, 0);
        mp.put(sum, mp.getOrDefault(sum, 0) + 1);
    }
    return res;
}
```

**Example 1:**
**Input:** `nums = [1,1,1], k = 2`
**Output:** `2`
**Explanation:** Subarrays are [1,1] from index 0-1 and [1,1] from index 1-2.

**Example 2:**
**Input:** `nums = [1,2,3], k = 3`
**Output:** `2`
**Explanation:** Subarrays are [1,2] and [3].

---

#### 523. Continuous Subarray Sum
**Link:** [https://leetcode.com/problems/continuous-subarray-sum/](https://leetcode.com/problems/continuous-subarray-sum/)  
**Problem:** Given an integer array `nums` and an integer `k`, return true if `nums` has a good subarray or false otherwise. A good subarray is a subarray where its length is at least two, and the sum of the elements of the subarray is a multiple of `k`.

```java
public boolean checkSubarraySum(int[] nums, int k) {
    Map<Integer, Integer> mp = new HashMap<>();
    mp.put(0, -1);
    int sum = 0;
    for (int i = 0; i < nums.length; i++) {
        sum = (sum + nums[i]) % k;
        if (mp.containsKey(sum)) {
            if (i - mp.get(sum) >= 2) return true;
        } else mp.put(sum, i);
    }
    return false;
}
```

**Example 1:**
**Input:** `nums = [23,2,4,6,7], k = 6`
**Output:** `true`
**Explanation:** [2, 4] is a continuous subarray of size 2 whose elements sum up to 6.

**Example 2:**
**Input:** `nums = [23,2,6,4,7], k = 13`
**Output:** `false`
**Explanation:** No subarray has sum multiple of 13.

---

### Pattern: Difference Array

---

#### 1109. Corporate Flight Bookings
**Link:** [https://leetcode.com/problems/corporate-flight-bookings/](https://leetcode.com/problems/corporate-flight-bookings/)  
**Problem:** There are `n` flights and they are labeled from 1 to `n`. You are given an array of flight bookings `bookings`, where `bookings[i] = [firsti, lasti, seatsi]` represents a booking for flights `firsti` through `lasti` (inclusive) with `seatsi` seats reserved for each flight. Return an array `answer` of length `n`, where `answer[i]` is the total number of seats reserved for flight `i`.

```java
public int[] corpFlightBookings(int[][] bookings, int n) {
    int[] diff = new int[n + 1];
    for (int[] b : bookings) {
        diff[b[0] - 1] += b[2];
        if (b[1] < n) diff[b[1]] -= b[2];
    }
    for (int i = 1; i < n; i++) diff[i] += diff[i - 1];
    int[] res = new int[n];
    System.arraycopy(diff, 0, res, 0, n);
    return res;
}
```

**Example 1:**
**Input:** `bookings = [[1,2,10],[2,3,20],[2,5,25]], n = 5`
**Output:** `[10,55,45,25,25]`
**Explanation:** 
Flight labels:        1   2   3   4   5
Booking 1 reserved:  10  10
Booking 2 reserved:      20  20
Booking 3 reserved:      25  25  25  25
Total seats:         10  55  45  25  25

---

#### 1094. Car Pooling
**Link:** [https://leetcode.com/problems/car-pooling/](https://leetcode.com/problems/car-pooling/)  
**Problem:** There is a car with `capacity` empty seats. The vehicle only drives east (i.e., it cannot turn around and drive west). You are given the integer `capacity` and an array `trips` where `trips[i] = [numPassengersi, fromi, toi]` indicates that the ith trip has `numPassengersi` passengers and the passengers must be picked up at location `fromi` and dropped off at location `toi`. Return true if it is possible to pick up and drop off all passengers for all the given trips, or false otherwise.

```java
public boolean carPooling(int[][] trips, int capacity) {
    int[] diff = new int[1001];
    for (int[] t : trips) {
        diff[t[1]] += t[0];
        diff[t[2]] -= t[0];
    }
    int cur = 0;
    for (int d : diff) {
        cur += d;
        if (cur > capacity) return false;
    }
    return true;
}
```

**Example 1:**
**Input:** `trips = [[2,1,5],[3,3,7]], capacity = 4`
**Output:** `false`
**Explanation:** We pick up 2 passengers at 1. We pick up 3 passengers at 3 (total 5), which exceeds capacity 4.

**Example 2:**
**Input:** `trips = [[2,1,5],[3,3,7]], capacity = 5`
**Output:** `true`

---

### Pattern: Kadane's Algorithm

---

#### 53. Maximum Subarray
**Link:** [https://leetcode.com/problems/maximum-subarray/](https://leetcode.com/problems/maximum-subarray/)  
**Problem:** Given an integer array `nums`, find the subarray with the largest sum, and return its sum.

```java
public int maxSubArray(int[] nums) {
    int cur = nums[0], res = nums[0];
    for (int i = 1; i < nums.length; i++) {
        cur = Math.max(nums[i], cur + nums[i]);
        res = Math.max(res, cur);
    }
    return res;
}
```

**Example 1:**
**Input:** `nums = [-2,1,-3,4,-1,2,1,-5,4]`
**Output:** `6`
**Explanation:** The subarray [4,-1,2,1] has the largest sum 6.

**Example 2:**
**Input:** `nums = [1]`
**Output:** `1`
**Explanation:** The subarray [1] has the largest sum 1.

---

#### 1749. Maximum Absolute Sum of Any Subarray
**Link:** [https://leetcode.com/problems/maximum-absolute-sum-of-any-subarray/](https://leetcode.com/problems/maximum-absolute-sum-of-any-subarray/)  
**Problem:** You are given an integer array `nums`. The absolute sum of a subarray `[numsl, numsl+1, ..., numsr-1, numsr]` is `abs(numsl + numsl+1 + ... + numsr-1 + numsr)`. Return the maximum absolute sum of any (possibly empty) subarray of `nums`.

```java
public int maxAbsoluteSum(int[] nums) {
    int maxSum = 0, minSum = 0, curMax = 0, curMin = 0;
    for (int n : nums) {
        curMax = Math.max(n, curMax + n);
        curMin = Math.min(n, curMin + n);
        maxSum = Math.max(maxSum, curMax);
        minSum = Math.min(minSum, curMin);
    }
    return Math.max(maxSum, -minSum);
}
```

**Example 1:**
**Input:** `nums = [1,-3,2,3,-4]`
**Output:** `5`
**Explanation:** The absolute sum of subarray [2,3] is |5| = 5.

**Example 2:**
**Input:** `nums = [2,-5,1,-4,3,-2]`
**Output:** `8`
**Explanation:** The absolute sum of subarray [-5,1,-4] is |-8| = 8.

---

### Pattern: Binary Search

---

#### 704. Binary Search
**Link:** [https://leetcode.com/problems/binary-search/](https://leetcode.com/problems/binary-search/)  
**Problem:** Given an array of integers `nums` which is sorted in ascending order, and an integer `target`, write a function to search target in nums. If target exists, then return its index. Otherwise, return -1.

```java
public int search(int[] nums, int target) {
    int l = 0, r = nums.length - 1;
    while (l <= r) {
        int mid = l + (r - l) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) l = mid + 1;
        else r = mid - 1;
    }
    return -1;
}
```

**Example 1:**
**Input:** `nums = [-1,0,3,5,9,12], target = 9`
**Output:** `4`
**Explanation:** 9 exists in nums and its index is 4.

**Example 2:**
**Input:** `nums = [-1,0,3,5,9,12], target = 2`
**Output:** `-1`
**Explanation:** 2 does not exist in nums so return -1.

---

#### 35. Search Insert Position
**Link:** [https://leetcode.com/problems/search-insert-position/](https://leetcode.com/problems/search-insert-position/)  
**Problem:** Given a sorted array of distinct integers and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.

```java
public int searchInsert(int[] nums, int target) {
    int l = 0, r = nums.length - 1;
    while (l <= r) {
        int mid = l + (r - l) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) l = mid + 1;
        else r = mid - 1;
    }
    return l;
}
```

**Example 1:**
**Input:** `nums = [1,3,5,6], target = 5`
**Output:** `2`

**Example 2:**
**Input:** `nums = [1,3,5,6], target = 2`
**Output:** `1`

---

#### 33. Search in Rotated Sorted Array
**Link:** [https://leetcode.com/problems/search-in-rotated-sorted-array/](https://leetcode.com/problems/search-in-rotated-sorted-array/)  
**Problem:** There is an integer array `nums` sorted in ascending order (with distinct values). Prior to being passed to your function, `nums` is possibly rotated at an unknown pivot index `k`. Given the array `nums` after the possible rotation and an integer `target`, return the index of `target` if it is in `nums`, or -1 if it is not in `nums`.

```java
public int search(int[] nums, int target) {
    int l = 0, r = nums.length - 1;
    while (l <= r) {
        int mid = l + (r - l) / 2;
        if (nums[mid] == target) return mid;
        if (nums[l] <= nums[mid]) {
            if (nums[l] <= target && target < nums[mid]) r = mid - 1;
            else l = mid + 1;
        } else {
            if (nums[mid] < target && target <= nums[r]) l = mid + 1;
            else r = mid - 1;
        }
    }
    return -1;
}
```

**Example 1:**
**Input:** `nums = [4,5,6,7,0,1,2], target = 0`
**Output:** `4`

**Example 2:**
**Input:** `nums = [4,5,6,7,0,1,2], target = 3`
**Output:** `-1`

---

### Pattern: Binary Search on Answer

---

#### 875. Koko Eating Bananas
**Link:** [https://leetcode.com/problems/koko-eating-bananas/](https://leetcode.com/problems/koko-eating-bananas/)  
**Problem:** Koko loves to eat bananas. There are `n` piles of bananas, the ith pile has `piles[i]` bananas. Koko can decide her bananas-per-hour eating speed of `k`. Each hour, she chooses some pile of bananas and eats `k` bananas from that pile. She likes to eat slowly but still wants to finish eating all the bananas before the guards return in `h` hours. Return the minimum integer `k` such that she can eat all the bananas within `h` hours.

```java
public int minEatingSpeed(int[] piles, int h) {
    int l = 1, r = 0;
    for (int p : piles) r = Math.max(r, p);
    while (l < r) {
        int mid = l + (r - l) / 2;
        long hours = 0;
        for (int p : piles) hours += (p + mid - 1) / mid;
        if (hours <= h) r = mid;
        else l = mid + 1;
    }
    return l;
}
```

**Example 1:**
**Input:** `piles = [3,6,7,11], h = 8`
**Output:** `4`

**Example 2:**
**Input:** `piles = [30,11,23,4,20], h = 5`
**Output:** `30`

---

#### 1011. Capacity to Ship Packages Within D Days
**Link:** [https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/)  
**Problem:** A conveyor belt has packages that must be shipped from one port to another within `days` days. The ith package on the conveyor belt has a weight of `weights[i]`. Each day, we load the ship with packages on the conveyor belt (in the order given by weights). We may not load more weight than the maximum weight capacity of the ship. Return the least weight capacity of the ship that will result in all the packages on the conveyor belt being shipped within `days` days.

```java
public int shipWithinDays(int[] weights, int days) {
    int l = 0, r = 0;
    for (int w : weights) {
        l = Math.max(l, w);
        r += w;
    }
    while (l < r) {
        int mid = l + (r - l) / 2, need = 1, cur = 0;
        for (int w : weights) {
            if (cur + w > mid) { need++; cur = 0; }
            cur += w;
        }
        if (need <= days) r = mid;
        else l = mid + 1;
    }
    return l;
}
```

**Example 1:**
**Input:** `weights = [1,2,3,4,5,6,7,8,9,10], days = 5`
**Output:** `15`
**Explanation:** A ship capacity of 15 is the minimum to ship all the packages in 5 days like this:
1st day: 1, 2, 3, 4, 5
2nd day: 6, 7
3rd day: 8
4th day: 9
5th day: 10

**Example 2:**
**Input:** `weights = [3,2,2,4,1,4], days = 3`
**Output:** `6`

---

#### 410. Split Array Largest Sum
**Link:** [https://leetcode.com/problems/split-array-largest-sum/](https://leetcode.com/problems/split-array-largest-sum/)  
**Problem:** Given an integer array `nums` and an integer `k`, split `nums` into `k` non-empty subarrays such that the largest sum of any subarray is minimized. Return the minimized largest sum of the split.

```java
public int splitArray(int[] nums, int k) {
    int l = 0, r = 0;
    for (int n : nums) {
        l = Math.max(l, n);
        r += n;
    }
    while (l < r) {
        int mid = l + (r - l) / 2, parts = 1, cur = 0;
        for (int n : nums) {
            if (cur + n > mid) { parts++; cur = 0; }
            cur += n;
        }
        if (parts <= k) r = mid;
        else l = mid + 1;
    }
    return l;
}
```

**Example 1:**
**Input:** `nums = [7,2,5,10,8], k = 2`
**Output:** `18`
**Explanation:** There are four ways to split nums into two subarrays. The best way is to split it into [7,2,5] and [10,8], where the largest sum among the two subarrays is only 18.

**Example 2:**
**Input:** `nums = [1,2,3,4,5], k = 2`
**Output:** `9`

---

### Pattern: Sorting Based

---

#### 15. 3Sum
**Link:** [https://leetcode.com/problems/3sum/](https://leetcode.com/problems/3sum/)  
**Problem:** Given an integer array `nums`, return all the triplets `[nums[i], nums[j], nums[k]]` such that `i != j`, `i != k`, and `j != k`, and `nums[i] + nums[j] + nums[k] == 0`. Notice that the solution set must not contain duplicate triplets.

```java
public List<List<Integer>> threeSum(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> res = new ArrayList<>();
    for (int i = 0; i < nums.length; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue;
        int l = i + 1, r = nums.length - 1;
        while (l < r) {
            int sum = nums[i] + nums[l] + nums[r];
            if (sum == 0) {
                res.add(Arrays.asList(nums[i], nums[l], nums[r]));
                while (l < r && nums[l] == nums[l + 1]) l++;
                while (l < r && nums[r] == nums[r - 1]) r--;
                l++; r--;
            } else if (sum < 0) l++;
            else r--;
        }
    }
    return res;
}
```

**Example 1:**
**Input:** `nums = [-1,0,1,2,-1,-4]`
**Output:** `[[-1,-1,2],[-1,0,1]]`

**Example 2:**
**Input:** `nums = [0,1,1]`
**Output:** `[]`

---

#### 18. 4Sum
**Link:** [https://leetcode.com/problems/4sum/](https://leetcode.com/problems/4sum/)  
**Problem:** Given an array `nums` of `n` integers and an integer `target`, return an array of all the unique quadruplets `[nums[a], nums[b], nums[c], nums[d]]` such that their sum equals `target`.

```java
public List<List<Integer>> fourSum(int[] nums, int target) {
    Arrays.sort(nums);
    List<List<Integer>> res = new ArrayList<>();
    int n = nums.length;
    for (int i = 0; i < n - 3; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue;
        for (int j = i + 1; j < n - 2; j++) {
            if (j > i + 1 && nums[j] == nums[j - 1]) continue;
            int l = j + 1, r = n - 1;
            while (l < r) {
                long sum = (long) nums[i] + nums[j] + nums[l] + nums[r];
                if (sum == target) {
                    res.add(Arrays.asList(nums[i], nums[j], nums[l], nums[r]));
                    while (l < r && nums[l] == nums[l + 1]) l++;
                    while (l < r && nums[r] == nums[r - 1]) r--;
                    l++; r--;
                } else if (sum < target) l++;
                else r--;
            }
        }
    }
    return res;
}
```

**Example 1:**
**Input:** `nums = [1,0,-1,0,-2,2], target = 0`
**Output:** `[[-2,-1,1,2],[-2,0,0,2],[-1,0,0,1]]`

**Example 2:**
**Input:** `nums = [2,2,2,2,2], target = 8`
**Output:** `[[2,2,2,2]]`

---

#### 179. Largest Number
**Link:** [https://leetcode.com/problems/largest-number/](https://leetcode.com/problems/largest-number/)  
**Problem:** Given a list of non-negative integers `nums`, arrange them such that they form the largest number and return it as a string. Since the result may be very large, so you need to return a string instead of an integer.

```java
public String largestNumber(int[] nums) {
    String[] strs = new String[nums.length];
    for (int i = 0; i < nums.length; i++) strs[i] = String.valueOf(nums[i]);
    Arrays.sort(strs, (a, b) -> (b + a).compareTo(a + b));
    if (strs[0].equals("0")) return "0";
    StringBuilder res = new StringBuilder();
    for (String s : strs) res.append(s);
    return res.toString();
}
```

**Example 1:**
**Input:** `nums = [10,2]`
**Output:** `"210"`

**Example 2:**
**Input:** `nums = [3,30,34,5,9]`
**Output:** `"9534330"`

---

### Pattern: Merge Intervals

---

#### 56. Merge Intervals
**Link:** [https://leetcode.com/problems/merge-intervals/](https://leetcode.com/problems/merge-intervals/)  
**Problem:** Given an array of `intervals` where `intervals[i] = [starti, endi]`, merge all overlapping intervals, and return an array of the non-overlapping intervals that cover all the intervals in the input.

```java
public int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
    List<int[]> res = new ArrayList<>();
    for (int[] iv : intervals) {
        if (!res.isEmpty() && iv[0] <= res.get(res.size() - 1)[1])
            res.get(res.size() - 1)[1] = Math.max(res.get(res.size() - 1)[1], iv[1]);
        else res.add(iv);
    }
    return res.toArray(new int[res.size()][]);
}
```

**Example 1:**
**Input:** `intervals = [[1,3],[2,6],[8,10],[15,18]]`
**Output:** `[[1,6],[8,10],[15,18]]`
**Explanation:** Since intervals [1,3] and [2,6] overlap, merge them into [1,6].

**Example 2:**
**Input:** `intervals = [[1,4],[4,5]]`
**Output:** `[[1,5]]`
**Explanation:** Intervals [1,4] and [4,5] are considered overlapping.

---

#### 57. Insert Interval
**Link:** [https://leetcode.com/problems/insert-interval/](https://leetcode.com/problems/insert-interval/)  
**Problem:** You are given an array of non-overlapping intervals `intervals` sorted in ascending order by start point and a new interval `newInterval`. Insert `newInterval` into `intervals` such that the intervals remain sorted and non-overlapping (merge overlapping intervals if necessary). Return the resulting array of intervals.

```java
public int[][] insert(int[][] intervals, int[] newInterval) {
    List<int[]> res = new ArrayList<>();
    int i = 0, n = intervals.length;
    while (i < n && intervals[i][1] < newInterval[0]) res.add(intervals[i++]);
    while (i < n && intervals[i][0] <= newInterval[1]) {
        newInterval[0] = Math.min(newInterval[0], intervals[i][0]);
        newInterval[1] = Math.max(newInterval[1], intervals[i][1]);
        i++;
    }
    res.add(newInterval);
    while (i < n) res.add(intervals[i++]);
    return res.toArray(new int[res.size()][]);
}
```

**Example 1:**
**Input:** `intervals = [[1,3],[6,9]], newInterval = [2,5]`
**Output:** `[[1,5],[6,9]]`

**Example 2:**
**Input:** `intervals = [[1,2],[3,5],[6,7],[8,10],[12,16]], newInterval = [4,8]`
**Output:** `[[1,2],[3,10],[12,16]]`
**Explanation:** Because the new interval [4,8] overlaps with [3,5],[6,7],[8,10].

---

#### 435. Non-overlapping Intervals
**Link:** [https://leetcode.com/problems/non-overlapping-intervals/](https://leetcode.com/problems/non-overlapping-intervals/)  
**Problem:** Given an array of intervals `intervals` where `intervals[i] = [starti, endi]`, return the minimum number of intervals you need to remove to make the rest of the intervals non-overlapping.

```java
public int eraseOverlapIntervals(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> Integer.compare(a[1], b[1]));
    int res = 0, prevEnd = Integer.MIN_VALUE;
    for (int[] iv : intervals) {
        if (iv[0] >= prevEnd) prevEnd = iv[1];
        else res++;
    }
    return res;
}
```

**Example 1:**
**Input:** `intervals = [[1,2],[2,3],[3,4],[1,3]]`
**Output:** `1`
**Explanation:** [1,3] can be removed and the rest of the intervals are non-overlapping.

**Example 2:**
**Input:** `intervals = [[1,2],[1,2],[1,2]]`
**Output:** `2`

---

### Pattern: Matrix Traversal

---

#### 54. Spiral Matrix
**Link:** [https://leetcode.com/problems/spiral-matrix/](https://leetcode.com/problems/spiral-matrix/)  
**Problem:** Given an `m x n` matrix, return all elements of the matrix in spiral order.

```java
public List<Integer> spiralOrder(int[][] matrix) {
    List<Integer> res = new ArrayList<>();
    int top = 0, bottom = matrix.length - 1, left = 0, right = matrix[0].length - 1;
    while (top <= bottom && left <= right) {
        for (int i = left; i <= right; i++) res.add(matrix[top][i]); top++;
        for (int i = top; i <= bottom; i++) res.add(matrix[i][right]); right--;
        if (top <= bottom) { for (int i = right; i >= left; i--) res.add(matrix[bottom][i]); bottom--; }
        if (left <= right) { for (int i = bottom; i >= top; i--) res.add(matrix[i][left]); left++; }
    }
    return res;
}
```

**Example 1:**
**Input:** `matrix = [[1,2,3],[4,5,6],[7,8,9]]`
**Output:** `[1,2,3,6,9,8,7,4,5]`

**Example 2:**
**Input:** `matrix = [[1,2,3,4],[5,6,7,8],[9,10,11,12]]`
**Output:** `[1,2,3,4,8,12,11,10,9,5,6,7]`

---

#### 48. Rotate Image
**Link:** [https://leetcode.com/problems/rotate-image/](https://leetcode.com/problems/rotate-image/)  
**Problem:** You are given an `n x n` 2D `matrix` representing an image, rotate the image by 90 degrees (clockwise). You have to rotate the image in-place.

```java
public void rotate(int[][] matrix) {
    int n = matrix.length;
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            int tmp = matrix[i][j];
            matrix[i][j] = matrix[j][i];
            matrix[j][i] = tmp;
        }
    }
    for (int i = 0; i < n; i++) {
        int l = 0, r = n - 1;
        while (l < r) {
            int tmp = matrix[i][l];
            matrix[i][l] = matrix[i][r];
            matrix[i][r] = tmp;
            l++; r--;
        }
    }
}
```

**Example 1:**
**Input:** `matrix = [[1,2,3],[4,5,6],[7,8,9]]`
**Output:** `[[7,4,1],[8,5,2],[9,6,3]]`

**Example 2:**
**Input:** `matrix = [[5,1,9,11],[2,4,8,10],[13,3,6,7],[15,14,12,16]]`
**Output:** `[[15,13,2,5],[14,3,4,1],[12,6,8,9],[16,7,10,11]]`

---

#### 73. Set Matrix Zeroes
**Link:** [https://leetcode.com/problems/set-matrix-zeroes/](https://leetcode.com/problems/set-matrix-zeroes/)  
**Problem:** Given an `m x n` integer matrix, if an element is 0, set its entire row and column to 0's. You must do it in place.

```java
public void setZeroes(int[][] matrix) {
    int m = matrix.length, n = matrix[0].length;
    boolean firstRow = false, firstCol = false;
    for (int j = 0; j < n; j++) if (matrix[0][j] == 0) firstRow = true;
    for (int i = 0; i < m; i++) if (matrix[i][0] == 0) firstCol = true;
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            if (matrix[i][j] == 0) { matrix[i][0] = 0; matrix[0][j] = 0; }
        }
    }
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            if (matrix[i][0] == 0 || matrix[0][j] == 0) matrix[i][j] = 0;
        }
    }
    if (firstRow) for (int j = 0; j < n; j++) matrix[0][j] = 0;
    if (firstCol) for (int i = 0; i < m; i++) matrix[i][0] = 0;
}
```

**Example 1:**
**Input:** `matrix = [[1,1,1],[1,0,1],[1,1,1]]`
**Output:** `[[1,0,1],[0,0,0],[1,0,1]]`

**Example 2:**
**Input:** `matrix = [[0,1,2,0],[3,4,5,2],[1,3,1,5]]`
**Output:** `[[0,0,0,0],[0,4,5,0],[0,3,1,0]]`

---

### Pattern: Dutch National Flag

---

#### 75. Sort Colors
**Link:** [https://leetcode.com/problems/sort-colors/](https://leetcode.com/problems/sort-colors/)  
**Problem:** Given an array `nums` with `n` objects colored red, white, or blue, sort them in-place so that objects of the same color are adjacent, with the colors in the order red, white, and blue. We will use the integers 0, 1, and 2 to represent the color red, white, and blue, respectively.

```java
public void sortColors(int[] nums) {
    int lo = 0, mid = 0, hi = nums.length - 1;
    while (mid <= hi) {
        if (nums[mid] == 0) {
            int tmp = nums[lo]; nums[lo++] = nums[mid]; nums[mid++] = tmp;
        } else if (nums[mid] == 1) mid++;
        else {
            int tmp = nums[mid]; nums[mid] = nums[hi]; nums[hi--] = tmp;
        }
    }
}
```

**Example 1:**
**Input:** `nums = [2,0,2,1,1,0]`
**Output:** `[0,0,1,1,2,2]`

**Example 2:**
**Input:** `nums = [2,0,1]`
**Output:** `[0,1,2]`

---

### Pattern: Cyclic Sort

---

#### 41. First Missing Positive
**Link:** [https://leetcode.com/problems/first-missing-positive/](https://leetcode.com/problems/first-missing-positive/)  
**Problem:** Given an unsorted integer array `nums`, return the smallest missing positive integer. You must implement an algorithm that runs in O(n) time and uses O(1) auxiliary space.

```java
public int firstMissingPositive(int[] nums) {
    int n = nums.length;
    for (int i = 0; i < n; i++) {
        while (nums[i] > 0 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
            int tmp = nums[nums[i] - 1];
            nums[nums[i] - 1] = nums[i];
            nums[i] = tmp;
        }
    }
    for (int i = 0; i < n; i++) if (nums[i] != i + 1) return i + 1;
    return n + 1;
}
```

**Example 1:**
**Input:** `nums = [1,2,0]`
**Output:** `3`
**Explanation:** The numbers in the range [1,2] are all in the array.

**Example 2:**
**Input:** `nums = [3,4,-1,1]`
**Output:** `2`
**Explanation:** 1 is in the array but 2 is missing.

---

#### 448. Find All Numbers Disappeared in an Array
**Link:** [https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/)  
**Problem:** Given an array `nums` of `n` integers where `nums[i]` is in the range `[1, n]`, return an array of all the integers in the range `[1, n]` that do not appear in `nums`.

```java
public List<Integer> findDisappearedNumbers(int[] nums) {
    for (int i = 0; i < nums.length; i++) {
        int idx = Math.abs(nums[i]) - 1;
        if (nums[idx] > 0) nums[idx] = -nums[idx];
    }
    List<Integer> res = new ArrayList<>();
    for (int i = 0; i < nums.length; i++) if (nums[i] > 0) res.add(i + 1);
    return res;
}
```

**Example 1:**
**Input:** `nums = [4,3,2,7,8,2,3,1]`
**Output:** `[5,6]`

**Example 2:**
**Input:** `nums = [1,1]`
**Output:** `[2]`

---

#### 287. Find the Duplicate Number
**Link:** [https://leetcode.com/problems/find-the-duplicate-number/](https://leetcode.com/problems/find-the-duplicate-number/)  
**Problem:** Given an array of integers `nums` containing `n + 1` integers where each integer is in the range `[1, n]` inclusive, there is only one repeated number in `nums`, return this repeated number. You must solve the problem without modifying the array and uses only constant extra space.

```java
public int findDuplicate(int[] nums) {
    int slow = nums[0], fast = nums[0];
    do {
        slow = nums[slow];
        fast = nums[nums[fast]];
    } while (slow != fast);
    slow = nums[0];
    while (slow != fast) {
        slow = nums[slow];
        fast = nums[fast];
    }
    return slow;
}
```

**Example 1:**
**Input:** `nums = [1,3,4,2,2]`
**Output:** `2`

**Example 2:**
**Input:** `nums = [3,1,3,4,2]`
**Output:** `3`

---

## 2. STRINGS

### Pattern: Two Pointers

---

#### 125. Valid Palindrome
**Link:** [https://leetcode.com/problems/valid-palindrome/](https://leetcode.com/problems/valid-palindrome/)  
**Problem:** A phrase is a palindrome if, after converting all uppercase letters into lowercase letters and removing all non-alphanumeric characters, it reads the same forward and backward. Given a string `s`, return true if it is a palindrome, or false otherwise.

```java
public boolean isPalindrome(String s) {
    int l = 0, r = s.length() - 1;
    while (l < r) {
        while (l < r && !Character.isLetterOrDigit(s.charAt(l))) l++;
        while (l < r && !Character.isLetterOrDigit(s.charAt(r))) r--;
        if (Character.toLowerCase(s.charAt(l++)) != Character.toLowerCase(s.charAt(r--))) return false;
    }
    return true;
}
```

**Example 1:**
**Input:** `s = "A man, a plan, a canal: Panama"`
**Output:** `true`
**Explanation:** "amanaplanacanalpanama" is a palindrome.

**Example 2:**
**Input:** `s = "race a car"`
**Output:** `false`
**Explanation:** "raceacar" is not a palindrome.

---

#### 344. Reverse String
**Link:** [https://leetcode.com/problems/reverse-string/](https://leetcode.com/problems/reverse-string/)  
**Problem:** Write a function that reverses a string. The input string is given as an array of characters `s`. You must do this by modifying the input array in-place with O(1) extra memory.

```java
public void reverseString(char[] s) {
    int l = 0, r = s.length - 1;
    while (l < r) {
        char tmp = s[l];
        s[l++] = s[r];
        s[r--] = tmp;
    }
}
```

**Example 1:**
**Input:** `s = ["h","e","l","l","o"]`
**Output:** `["o","l","l","e","h"]`

**Example 2:**
**Input:** `s = ["H","a","n","n","a","h"]`
**Output:** `["h","a","n","n","a","H"]`

---

#### 345. Reverse Vowels of a String
**Link:** [https://leetcode.com/problems/reverse-vowels-of-a-string/](https://leetcode.com/problems/reverse-vowels-of-a-string/)  
**Problem:** Given a string `s`, reverse only all the vowels in the string and return it.

```java
public String reverseVowels(String s) {
    String vowels = "aeiouAEIOU";
    char[] chars = s.toCharArray();
    int l = 0, r = chars.length - 1;
    while (l < r) {
        while (l < r && vowels.indexOf(chars[l]) == -1) l++;
        while (l < r && vowels.indexOf(chars[r]) == -1) r--;
        if (l < r) {
            char tmp = chars[l];
            chars[l++] = chars[r];
            chars[r--] = tmp;
        }
    }
    return new String(chars);
}
```

**Example 1:**
**Input:** `s = "hello"`
**Output:** `"holle"`

**Example 2:**
**Input:** `s = "leetcode"`
**Output:** `"leotcede"`

---

### Pattern: Sliding Window (Strings)

---

#### 76. Minimum Window Substring
**Link:** [https://leetcode.com/problems/minimum-window-substring/](https://leetcode.com/problems/minimum-window-substring/)  
**Problem:** Given two strings `s` and `t` of lengths `m` and `n` respectively, return the minimum window substring of `s` such that every character in `t` (including duplicates) is included in the window. If there is no such substring, return the empty string "".

```java
public String minWindow(String s, String t) {
    Map<Character, Integer> need = new HashMap<>();
    Map<Character, Integer> have = new HashMap<>();
    for (char c : t.toCharArray()) need.put(c, need.getOrDefault(c, 0) + 1);
    int formed = 0, required = need.size(), l = 0, minLen = Integer.MAX_VALUE, start = 0;
    for (int r = 0; r < s.length(); r++) {
        char c = s.charAt(r);
        have.put(c, have.getOrDefault(c, 0) + 1);
        if (need.containsKey(c) && have.get(c).intValue() == need.get(c).intValue()) formed++;
        while (formed == required) {
            if (r - l + 1 < minLen) { minLen = r - l + 1; start = l; }
            char leftChar = s.charAt(l);
            have.put(leftChar, have.get(leftChar) - 1);
            if (need.containsKey(leftChar) && have.get(leftChar) < need.get(leftChar)) formed--;
            l++;
        }
    }
    return minLen == Integer.MAX_VALUE ? "" : s.substring(start, start + minLen);
}
```

**Example 1:**
**Input:** `s = "ADOBECODEBANC", t = "ABC"`
**Output:** `"BANC"`
**Explanation:** The minimum window substring "BANC" includes 'A', 'B', and 'C' from string t.

**Example 2:**
**Input:** `s = "a", t = "a"`
**Output:** `"a"`

---

#### 567. Permutation in String
**Link:** [https://leetcode.com/problems/permutation-in-string/](https://leetcode.com/problems/permutation-in-string/)  
**Problem:** Given two strings `s1` and `s2`, return true if `s2` contains a permutation of `s1`, or false otherwise. In other words, return true if one of `s1`'s permutations is the substring of `s2`.

```java
public boolean checkInclusion(String s1, String s2) {
    if (s1.length() > s2.length()) return false;
    int[] need = new int[26], have = new int[26];
    for (char c : s1.toCharArray()) need[c - 'a']++;
    for (int i = 0; i < s1.length(); i++) have[s2.charAt(i) - 'a']++;
    if (Arrays.equals(need, have)) return true;
    for (int i = s1.length(); i < s2.length(); i++) {
        have[s2.charAt(i) - 'a']++;
        have[s2.charAt(i - s1.length()) - 'a']--;
        if (Arrays.equals(need, have)) return true;
    }
    return false;
}
```

**Example 1:**
**Input:** `s1 = "ab", s2 = "eidbaooo"`
**Output:** `true`
**Explanation:** s2 contains one permutation of s1 ("ba").

**Example 2:**
**Input:** `s1 = "ab", s2 = "eidboaoo"`
**Output:** `false`

---

### Pattern: Character Frequency

---

#### 242. Valid Anagram
**Link:** [https://leetcode.com/problems/valid-anagram/](https://leetcode.com/problems/valid-anagram/)  
**Problem:** Given two strings `s` and `t`, return true if `t` is an anagram of `s`, and false otherwise.

```java
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    int[] cnt = new int[26];
    for (int i = 0; i < s.length(); i++) {
        cnt[s.charAt(i) - 'a']++;
        cnt[t.charAt(i) - 'a']--;
    }
    for (int c : cnt) if (c != 0) return false;
    return true;
}
```

**Example 1:**
**Input:** `s = "anagram", t = "nagaram"`
**Output:** `true`

**Example 2:**
**Input:** `s = "rat", t = "car"`
**Output:** `false`

---

#### 383. Ransom Note
**Link:** [https://leetcode.com/problems/ransom-note/](https://leetcode.com/problems/ransom-note/)  
**Problem:** Given two strings `ransomNote` and `magazine`, return true if `ransomNote` can be constructed by using the letters from `magazine` and false otherwise. Each letter in `magazine` can only be used once in `ransomNote`.

```java
public boolean canConstruct(String ransomNote, String magazine) {
    int[] cnt = new int[26];
    for (char c : magazine.toCharArray()) cnt[c - 'a']++;
    for (char c : ransomNote.toCharArray()) if (--cnt[c - 'a'] < 0) return false;
    return true;
}
```

**Example 1:**
**Input:** `ransomNote = "a", magazine = "b"`
**Output:** `false`

**Example 2:**
**Input:** `ransomNote = "aa", magazine = "ab"`
**Output:** `false`

**Example 3:**
**Input:** `ransomNote = "aa", magazine = "aab"`
**Output:** `true`

---

#### 389. Find the Difference
**Link:** [https://leetcode.com/problems/find-the-difference/](https://leetcode.com/problems/find-the-difference/)  
**Problem:** You are given two strings `s` and `t`. String `t` is generated by random shuffling string `s` and then add one more letter at a random position. Return the letter that was added to `t`.

```java
public char findTheDifference(String s, String t) {
    char res = 0;
    for (char c : s.toCharArray()) res ^= c;
    for (char c : t.toCharArray()) res ^= c;
    return res;
}
```

**Example 1:**
**Input:** `s = "abcd", t = "abcde"`
**Output:** `"e"`
**Explanation:** 'e' is the letter that was added.

**Example 2:**
**Input:** `s = "", t = "y"`
**Output:** `"y"`

---

### Pattern: Hashing (Strings)

---

#### 49. Group Anagrams
**Link:** [https://leetcode.com/problems/group-anagrams/](https://leetcode.com/problems/group-anagrams/)  
**Problem:** Given an array of strings `strs`, group the anagrams together. You can return the answer in any order.

```java
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> mp = new HashMap<>();
    for (String s : strs) {
        char[] ca = s.toCharArray();
        Arrays.sort(ca);
        String key = new String(ca);
        mp.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(mp.values());
}
```

**Example 1:**
**Input:** `strs = ["eat","tea","tan","ate","nat","bat"]`
**Output:** `[["bat"],["nat","tan"],["ate","eat","tea"]]`

**Example 2:**
**Input:** `strs = [""]`
**Output:** `[[""]]`

**Example 3:**
**Input:** `strs = ["a"]`
**Output:** `[["a"]]`

---

#### 205. Isomorphic Strings
**Link:** [https://leetcode.com/problems/isomorphic-strings/](https://leetcode.com/problems/isomorphic-strings/)  
**Problem:** Given two strings `s` and `t`, determine if they are isomorphic. Two strings `s` and `t` are isomorphic if the characters in `s` can be replaced to get `t`.

```java
public boolean isIsomorphic(String s, String t) {
    Map<Character, Character> s2t = new HashMap<>();
    Map<Character, Character> t2s = new HashMap<>();
    for (int i = 0; i < s.length(); i++) {
        char sc = s.charAt(i), tc = t.charAt(i);
        if (s2t.containsKey(sc) && s2t.get(sc) != tc) return false;
        if (t2s.containsKey(tc) && t2s.get(tc) != sc) return false;
        s2t.put(sc, tc);
        t2s.put(tc, sc);
    }
    return true;
}
```

**Example 1:**
**Input:** `s = "egg", t = "add"`
**Output:** `true`

**Example 2:**
**Input:** `s = "foo", t = "bar"`
**Output:** `false`

**Example 3:**
**Input:** `s = "paper", t = "title"`
**Output:** `true`

---

#### 290. Word Pattern
**Link:** [https://leetcode.com/problems/word-pattern/](https://leetcode.com/problems/word-pattern/)  
**Problem:** Given a `pattern` and a string `s`, find if `s` follows the same pattern. Here, "follow" means a full match, such that there is a bijection between a letter in `pattern` and a non-empty word in `s`.

```java
public boolean wordPattern(String pattern, String s) {
    Map<Character, String> c2w = new HashMap<>();
    Map<String, Character> w2c = new HashMap<>();
    String[] words = s.split(" ");
    if (words.length != pattern.length()) return false;
    for (int i = 0; i < pattern.length(); i++) {
        char c = pattern.charAt(i);
        String word = words[i];
        if (c2w.containsKey(c) && !c2w.get(c).equals(word)) return false;
        if (w2c.containsKey(word) && w2c.get(word) != c) return false;
        c2w.put(c, word);
        w2c.put(word, c);
    }
    return true;
}
```

**Example 1:**
**Input:** `pattern = "abba", s = "dog cat cat dog"`
**Output:** `true`

**Example 2:**
**Input:** `pattern = "abba", s = "dog cat cat fish"`
**Output:** `false`

**Example 3:**
**Input:** `pattern = "aaaa", s = "dog cat cat dog"`
**Output:** `false`

---

### Pattern: String Parsing

---

#### 8. String to Integer (atoi)
**Link:** [https://leetcode.com/problems/string-to-integer-atoi/](https://leetcode.com/problems/string-to-integer-atoi/)  
**Problem:** Implement the `myAtoi(string s)` function, which converts a string to a 32-bit signed integer.

```java
public int myAtoi(String s) {
    int i = 0, sign = 1;
    long res = 0;
    while (i < s.length() && s.charAt(i) == ' ') i++;
    if (i < s.length() && (s.charAt(i) == '-' || s.charAt(i) == '+')) {
        sign = (s.charAt(i++) == '+') ? 1 : -1;
    }
    while (i < s.length() && Character.isDigit(s.charAt(i))) {
        res = res * 10 + (s.charAt(i++) - '0');
        if (res * sign > Integer.MAX_VALUE) return Integer.MAX_VALUE;
        if (res * sign < Integer.MIN_VALUE) return Integer.MIN_VALUE;
    }
    return (int) (res * sign);
}
```

**Example 1:**
**Input:** `s = "42"`
**Output:** `42`

**Example 2:**
**Input:** `s = "   -42"`
**Output:** `-42`

**Example 3:**
**Input:** `s = "4193 with words"`
**Output:** `4193`

---

#### 394. Decode String
**Link:** [https://leetcode.com/problems/decode-string/](https://leetcode.com/problems/decode-string/)  
**Problem:** Given an encoded string, return its decoded string. The encoding rule is: `k[encoded_string]`, where the `encoded_string` inside the square brackets is being repeated exactly `k` times.

```java
public String decodeString(String s) {
    Deque<Integer> counts = new ArrayDeque<>();
    Deque<StringBuilder> stk = new ArrayDeque<>();
    StringBuilder cur = new StringBuilder();
    int k = 0;
    for (char c : s.toCharArray()) {
        if (Character.isDigit(c)) {
            k = k * 10 + (c - '0');
        } else if (c == '[') {
            counts.push(k);
            stk.push(cur);
            k = 0;
            cur = new StringBuilder();
        } else if (c == ']') {
            int n = counts.pop();
            StringBuilder prev = stk.pop();
            while (n-- > 0) prev.append(cur);
            cur = prev;
        } else {
            cur.append(c);
        }
    }
    return cur.toString();
}
```

**Example 1:**
**Input:** `s = "3[a]2[bc]"`
**Output:** `"aaabcbc"`

**Example 2:**
**Input:** `s = "3[a2[c]]"`
**Output:** `"accaccacc"`

**Example 3:**
**Input:** `s = "2[abc]3[cd]ef"`
**Output:** `"abcabccdcdcdef"`

---

### Pattern: KMP

---

#### 28. Find the Index of the First Occurrence in a String
**Link:** [https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/)  
**Problem:** Given two strings `needle` and `haystack`, return the index of the first occurrence of `needle` in `haystack`, or -1 if `needle` is not part of `haystack`.

```java
public int strStr(String haystack, String needle) {
    int m = needle.length(), n = haystack.length();
    int[] lps = new int[m];
    for (int i = 1, j = 0; i < m; ) {
        if (needle.charAt(i) == needle.charAt(j)) lps[i++] = ++j;
        else if (j > 0) j = lps[j - 1];
        else lps[i++] = 0;
    }
    for (int i = 0, j = 0; i < n; ) {
        if (haystack.charAt(i) == needle.charAt(j)) { i++; j++; }
        if (j == m) return i - j;
        else if (i < n && haystack.charAt(i) != needle.charAt(j)) {
            if (j > 0) j = lps[j - 1];
            else i++;
        }
    }
    return -1;
}
```

**Example 1:**
**Input:** `haystack = "sadbutsad", needle = "sad"`
**Output:** `0`
**Explanation:** "sad" occurs at index 0 and 6. The first occurrence is at index 0, so we return 0.

**Example 2:**
**Input:** `haystack = "leetcode", needle = "leeto"`
**Output:** `-1`
**Explanation:** "leeto" did not occur in "leetcode", so we return -1.

---

### Pattern: Trie

---

#### 208. Implement Trie (Prefix Tree)
**Link:** [https://leetcode.com/problems/implement-trie-prefix-tree/](https://leetcode.com/problems/implement-trie-prefix-tree/)  
**Problem:** A trie (pronounced as "try") or prefix tree is a tree data structure used to efficiently store and retrieve keys in a dataset of strings. Implement the Trie class with `insert`, `search`, and `startsWith` methods.

```java
class TrieNode {
    TrieNode[] children = new TrieNode[26];
    boolean isEnd = false;
}

class Trie {
    private TrieNode root = new TrieNode();

    public void insert(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            if (node.children[c - 'a'] == null) node.children[c - 'a'] = new TrieNode();
            node = node.children[c - 'a'];
        }
        node.isEnd = true;
    }

    public boolean search(String word) {
        TrieNode node = root;
        for (char c : word.toCharArray()) {
            if (node.children[c - 'a'] == null) return false;
            node = node.children[c - 'a'];
        }
        return node.isEnd;
    }

    public boolean startsWith(String prefix) {
        TrieNode node = root;
        for (char c : prefix.toCharArray()) {
            if (node.children[c - 'a'] == null) return false;
            node = node.children[c - 'a'];
        }
        return true;
    }
}
```

**Example 1:**
**Input:**
`["Trie", "insert", "search", "search", "startsWith", "insert", "search"]`
`[[], ["apple"], ["apple"], ["app"], ["app"], ["app"], ["app"]]`
**Output:**
`[null, null, true, false, true, null, true]`
**Explanation:**
Trie trie = new Trie();
trie.insert("apple");
trie.search("apple");   // return True
trie.search("app");     // return False
trie.startsWith("app"); // return True
trie.insert("app");
trie.search("app");     // return True

---

## 3. HASHING

### Pattern: Frequency Count

---

#### 347. Top K Frequent Elements
**Link:** [https://leetcode.com/problems/top-k-frequent-elements/](https://leetcode.com/problems/top-k-frequent-elements/)  
**Problem:** Given an integer array `nums` and an integer `k`, return the `k` most frequent elements. You may return the answer in any order.

```java
public int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.put(n, freq.getOrDefault(n, 0) + 1);
    List<Integer>[] bucket = new List[nums.length + 1];
    for (int n : freq.keySet()) {
        int f = freq.get(n);
        if (bucket[f] == null) bucket[f] = new ArrayList<>();
        bucket[f].add(n);
    }
    int[] res = new int[k];
    int idx = 0;
    for (int i = bucket.length - 1; i >= 0 && idx < k; i--) {
        if (bucket[i] != null) {
            for (int n : bucket[i]) {
                res[idx++] = n;
                if (idx == k) break;
            }
        }
    }
    return res;
}
```

**Example 1:**
**Input:** `nums = [1,1,1,2,2,3], k = 2`
**Output:** `[1,2]`

**Example 2:**
**Input:** `nums = [1], k = 1`
**Output:** `[1]`

---

#### 451. Sort Characters By Frequency
**Link:** [https://leetcode.com/problems/sort-characters-by-frequency/](https://leetcode.com/problems/sort-characters-by-frequency/)  
**Problem:** Given a string `s`, sort it in decreasing order based on the frequency of the characters. The frequency of a character is the number of times it appears in the string. Return the sorted string. If there are multiple answers, return any of them.

```java
public String frequencySort(String s) {
    Map<Character, Integer> freq = new HashMap<>();
    for (char c : s.toCharArray()) freq.put(c, freq.getOrDefault(c, 0) + 1);
    PriorityQueue<Map.Entry<Character, Integer>> pq = 
        new PriorityQueue<>((a, b) -> b.getValue() - a.getValue());
    pq.addAll(freq.entrySet());
    StringBuilder res = new StringBuilder();
    while (!pq.isEmpty()) {
        Map.Entry<Character, Integer> entry = pq.poll();
        char c = entry.getKey();
        int f = entry.getValue();
        for (int i = 0; i < f; i++) res.append(c);
    }
    return res.toString();
}
```

**Example 1:**
**Input:** `s = "tree"`
**Output:** `"eert"`
**Explanation:** 'e' appears twice while 'r' and 't' both appear once. So 'e' must appear before both 'r' and 't'.

**Example 2:**
**Input:** `s = "cccaaa"`
**Output:** `"aaaccc"`
**Explanation:** Both 'c' and 'a' appear three times, so both "cccaaa" and "aaaccc" are valid answers.

**Example 3:**
**Input:** `s = "Aabb"`
**Output:** `"bbAa"`

---

### Pattern: HashMap Lookup

---

#### 1. Two Sum
**Link:** [https://leetcode.com/problems/two-sum/](https://leetcode.com/problems/two-sum/)  
**Problem:** Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to `target`. You may assume that each input would have exactly one solution, and you may not use the same element twice.

```java
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> mp = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int comp = target - nums[i];
        if (mp.containsKey(comp)) return new int[]{mp.get(comp), i};
        mp.put(nums[i], i);
    }
    return new int[]{};
}
```

**Example 1:**
**Input:** `nums = [2,7,11,15], target = 9`
**Output:** `[0,1]`
**Explanation:** Because nums[0] + nums[1] == 9, we return [0, 1].

**Example 2:**
**Input:** `nums = [3,2,4], target = 6`
**Output:** `[1,2]`

**Example 3:**
**Input:** `nums = [3,3], target = 6`
**Output:** `[0,1]`

---

#### 217. Contains Duplicate
**Link:** [https://leetcode.com/problems/contains-duplicate/](https://leetcode.com/problems/contains-duplicate/)  
**Problem:** Given an integer array `nums`, return true if any value appears at least twice in the array, and return false if every element is distinct.

```java
public boolean containsDuplicate(int[] nums) {
    Set<Integer> seen = new HashSet<>();
    for (int n : nums) {
        if (!seen.add(n)) return true;
    }
    return false;
}
```

**Example 1:**
**Input:** `nums = [1,2,3,1]`
**Output:** `true`

**Example 2:**
**Input:** `nums = [1,2,3,4]`
**Output:** `false`

**Example 3:**
**Input:** `nums = [1,1,1,3,3,4,3,2,4,2]`
**Output:** `true`

---

#### 202. Happy Number
**Link:** [https://leetcode.com/problems/happy-number/](https://leetcode.com/problems/happy-number/)  
**Problem:** Write an algorithm to determine if a number `n` is happy. A happy number is a number defined by the following process: Starting with any positive integer, replace the number by the sum of the squares of its digits, and repeat the process until the number equals 1 (where it will stay), or it loops endlessly in a cycle which does not include 1.

```java
public boolean isHappy(int n) {
    Set<Integer> seen = new HashSet<>();
    while (n != 1) {
        int sum = 0;
        while (n > 0) {
            int digit = n % 10;
            sum += digit * digit;
            n /= 10;
        }
        if (!seen.add(sum)) return false;
        n = sum;
    }
    return true;
}
```

**Example 1:**
**Input:** `n = 19`
**Output:** `true`
**Explanation:**
1^2 + 9^2 = 82
8^2 + 2^2 = 68
6^2 + 8^2 = 100
1^2 + 0^2 + 0^2 = 1

**Example 2:**
**Input:** `n = 2`
**Output:** `false`

---

### Pattern: Prefix Sum + HashMap

---

#### 525. Contiguous Array
**Link:** [https://leetcode.com/problems/contiguous-array/](https://leetcode.com/problems/contiguous-array/)  
**Problem:** Given a binary array `nums`, return the maximum length of a contiguous subarray with an equal number of 0 and 1.

```java
public int findMaxLength(int[] nums) {
    Map<Integer, Integer> mp = new HashMap<>();
    mp.put(0, -1);
    int sum = 0, res = 0;
    for (int i = 0; i < nums.length; i++) {
        sum += (nums[i] == 1 ? 1 : -1);
        if (mp.containsKey(sum)) res = Math.max(res, i - mp.get(sum));
        else mp.put(sum, i);
    }
    return res;
}
```

**Example 1:**
**Input:** `nums = [0,1]`
**Output:** `2`
**Explanation:** [0, 1] is the longest contiguous subarray with an equal number of 0 and 1.

**Example 2:**
**Input:** `nums = [0,1,0]`
**Output:** `2`
**Explanation:** [0, 1] (or [1, 0]) is a longest contiguous subarray with equal number of 0 and 1.

---

### Pattern: HashSet

---

#### 128. Longest Consecutive Sequence
**Link:** [https://leetcode.com/problems/longest-consecutive-sequence/](https://leetcode.com/problems/longest-consecutive-sequence/)  
**Problem:** Given an unsorted array of integers `nums`, return the length of the longest consecutive elements sequence. You must write an algorithm that runs in O(n) time.

```java
public int longestConsecutive(int[] nums) {
    Set<Integer> st = new HashSet<>();
    for (int n : nums) st.add(n);
    int res = 0;
    for (int n : st) {
        if (!st.contains(n - 1)) {
            int len = 1;
            while (st.contains(n + len)) len++;
            res = Math.max(res, len);
        }
    }
    return res;
}
```

**Example 1:**
**Input:** `nums = [100,4,200,1,3,2]`
**Output:** `4`
**Explanation:** The longest consecutive elements sequence is [1, 2, 3, 4]. Therefore its length is 4.

**Example 2:**
**Input:** `nums = [0,3,7,2,5,8,4,6,0,1]`
**Output:** `9`

---

#### 349. Intersection of Two Arrays
**Link:** [https://leetcode.com/problems/intersection-of-two-arrays/](https://leetcode.com/problems/intersection-of-two-arrays/)  
**Problem:** Given two integer arrays `nums1` and `nums2`, return an array of their intersection. Each element in the result must be unique and you may return the result in any order.

```java
public int[] intersection(int[] nums1, int[] nums2) {
    Set<Integer> s = new HashSet<>();
    for (int n : nums1) s.add(n);
    Set<Integer> intersect = new HashSet<>();
    for (int n : nums2) if (s.contains(n)) intersect.add(n);
    int[] res = new int[intersect.size()];
    int idx = 0;
    for (int n : intersect) res[idx++] = n;
    return res;
}
```

**Example 1:**
**Input:** `nums1 = [1,2,2,1], nums2 = [2,2]`
**Output:** `[2]`

**Example 2:**
**Input:** `nums1 = [4,9,5], nums2 = [9,4,9,8,4]`
**Output:** `[9,4]`
**Explanation:** [4,9] is also accepted.

---

### Pattern: Grouping

---

#### 609. Find Duplicate File in System
**Link:** [https://leetcode.com/problems/find-duplicate-file-in-system/](https://leetcode.com/problems/find-duplicate-file-in-system/)  
**Problem:** Given a list `paths` of directory info, find all the groups of duplicate files. A group of duplicate files consists of at least two files that have the same content.

```java
public List<List<String>> findDuplicate(String[] paths) {
    Map<String, List<String>> mp = new HashMap<>();
    for (String path : paths) {
        String[] parts = path.split(" ");
        String dir = parts[0];
        for (int i = 1; i < parts.length; i++) {
            int l = parts[i].indexOf('('), r = parts[i].indexOf(')');
            String content = parts[i].substring(l + 1, r);
            String name = dir + "/" + parts[i].substring(0, l);
            mp.computeIfAbsent(content, k -> new ArrayList<>()).add(name);
        }
    }
    List<List<String>> res = new ArrayList<>();
    for (List<String> list : mp.values()) {
        if (list.size() > 1) res.add(list);
    }
    return res;
}
```

**Example 1:**
**Input:** `paths = ["root/a 1.txt(abcd) 2.txt(efgh)","root/c 3.txt(abcd)","root/c/d 4.txt(efgh)","root 4.txt(efgh)"]`
**Output:** `[["root/a/2.txt","root/c/d/4.txt","root/4.txt"],["root/a/1.txt","root/c/3.txt"]]`

**Example 2:**
**Input:** `paths = ["root/a 1.txt(abcd) 2.txt(efgh)","root/c 3.txt(abcd)","root/c/d 4.txt(efgh)"]`
**Output:** `[["root/a/2.txt","root/c/d/4.txt"],["root/a/1.txt","root/c/3.txt"]]`

---

## 4. LINKED LIST

### Pattern: Fast & Slow Pointer

---

#### 141. Linked List Cycle
**Link:** [https://leetcode.com/problems/linked-list-cycle/](https://leetcode.com/problems/linked-list-cycle/)  
**Problem:** Given `head`, the head of a linked list, determine if the linked list has a cycle in it. Return true if there is a cycle in the linked list, otherwise, return false.

```java
public boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```

**Example 1:**
**Input:** `head = [3,2,0,-4], pos = 1`
**Output:** `true`
**Explanation:** There is a cycle in the linked list, where the tail connects to the 1st node (0-indexed).

**Example 2:**
**Input:** `head = [1,2], pos = 0`
**Output:** `true`
**Explanation:** There is a cycle in the linked list, where the tail connects to the 0th node.

**Example 3:**
**Input:** `head = [1], pos = -1`
**Output:** `false`

---

#### 876. Middle of the Linked List
**Link:** [https://leetcode.com/problems/middle-of-the-linked-list/](https://leetcode.com/problems/middle-of-the-linked-list/)  
**Problem:** Given the `head` of a singly linked list, return the middle node of the linked list. If there are two middle nodes, return the second middle node.

```java
public ListNode middleNode(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
```

**Example 1:**
**Input:** `head = [1,2,3,4,5]`
**Output:** `[3,4,5]`
**Explanation:** The middle node of the list is node 3.

**Example 2:**
**Input:** `head = [1,2,3,4,5,6]`
**Output:** `[4,5,6]`
**Explanation:** Since the list has two middle nodes with values 3 and 4, we return the second one.

---

### Pattern: Reverse

---

#### 206. Reverse Linked List
**Link:** [https://leetcode.com/problems/reverse-linked-list/](https://leetcode.com/problems/reverse-linked-list/)  
**Problem:** Given the `head` of a singly linked list, reverse the list, and return the reversed list.

```java
public ListNode reverseList(ListNode head) {
    ListNode prev = null, cur = head;
    while (cur != null) {
        ListNode nxt = cur.next;
        cur.next = prev;
        prev = cur;
        cur = nxt;
    }
    return prev;
}
```

**Example 1:**
**Input:** `head = [1,2,3,4,5]`
**Output:** `[5,4,3,2,1]`

**Example 2:**
**Input:** `head = [1,2]`
**Output:** `[2,1]`

**Example 3:**
**Input:** `head = []`
**Output:** `[]`

---

#### 92. Reverse Linked List II
**Link:** [https://leetcode.com/problems/reverse-linked-list-ii/](https://leetcode.com/problems/reverse-linked-list-ii/)  
**Problem:** Given the `head` of a singly linked list and two integers `left` and `right` where `left <= right`, reverse the nodes of the list from position `left` to position `right`, and return the reversed list.

```java
public ListNode reverseBetween(ListNode head, int left, int right) {
    ListNode dummy = new ListNode(0, head);
    ListNode pre = dummy;
    for (int i = 1; i < left; i++) pre = pre.next;
    ListNode cur = pre.next;
    for (int i = 0; i < right - left; i++) {
        ListNode nxt = cur.next;
        cur.next = nxt.next;
        nxt.next = pre.next;
        pre.next = nxt;
    }
    return dummy.next;
}
```

**Example 1:**
**Input:** `head = [1,2,3,4,5], left = 2, right = 4`
**Output:** `[1,4,3,2,5]`

**Example 2:**
**Input:** `head = [5], left = 1, right = 1`
**Output:** `[5]`

---

#### 25. Reverse Nodes in k-Group
**Link:** [https://leetcode.com/problems/reverse-nodes-in-k-group/](https://leetcode.com/problems/reverse-nodes-in-k-group/)  
**Problem:** Given the `head` of a linked list, reverse the nodes of the list `k` at a time, and return the modified list. If the number of nodes is not a multiple of `k` then left-out nodes in the end should remain as it is.

```java
public ListNode reverseKGroup(ListNode head, int k) {
    ListNode cur = head;
    int count = 0;
    while (cur != null && count < k) { cur = cur.next; count++; }
    if (count < k) return head;
    ListNode prev = null, node = head;
    for (int i = 0; i < k; i++) {
        ListNode nxt = node.next;
        node.next = prev;
        prev = node;
        node = nxt;
    }
    head.next = reverseKGroup(node, k);
    return prev;
}
```

**Example 1:**
**Input:** `head = [1,2,3,4,5], k = 2`
**Output:** `[2,1,4,3,5]`

**Example 2:**
**Input:** `head = [1,2,3,4,5], k = 3`
**Output:** `[3,2,1,4,5]`

---

### Pattern: Merge

---

#### 21. Merge Two Sorted Lists
**Link:** [https://leetcode.com/problems/merge-two-sorted-lists/](https://leetcode.com/problems/merge-two-sorted-lists/)  
**Problem:** You are given the heads of two sorted linked lists `list1` and `list2`. Merge the two lists into one sorted list. The list should be made by splicing together the nodes of the first two lists. Return the head of the merged linked list.

```java
public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0);
    ListNode cur = dummy;
    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) { cur.next = l1; l1 = l1.next; }
        else { cur.next = l2; l2 = l2.next; }
        cur = cur.next;
    }
    cur.next = l1 != null ? l1 : l2;
    return dummy.next;
}
```

**Example 1:**
**Input:** `list1 = [1,2,4], list2 = [1,3,4]`
**Output:** `[1,1,2,3,4,4]`

**Example 2:**
**Input:** `list1 = [], list2 = []`
**Output:** `[]`

**Example 3:**
**Input:** `list1 = [], list2 = [0]`
**Output:** `[0]`

---

#### 23. Merge K Sorted Lists
**Link:** [https://leetcode.com/problems/merge-k-sorted-lists/](https://leetcode.com/problems/merge-k-sorted-lists/)  
**Problem:** You are given an array of `k` linked-lists lists, each linked-list is sorted in ascending order. Merge all the linked-lists into one sorted linked-list and return it.

```java
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> pq = new PriorityQueue<>((a, b) -> Integer.compare(a.val, b.val));
    for (ListNode l : lists) if (l != null) pq.add(l);
    ListNode dummy = new ListNode(0);
    ListNode cur = dummy;
    while (!pq.isEmpty()) {
        ListNode node = pq.poll();
        cur.next = node;
        cur = cur.next;
        if (node.next != null) pq.add(node.next);
    }
    return dummy.next;
}
```

**Example 1:**
**Input:** `lists = [[1,4,5],[1,3,4],[2,6]]`
**Output:** `[1,1,2,3,4,4,5,6]`
**Explanation:** The linked-lists are:
[
  1->4->5,
  1->3->4,
  2->6
]
merging them into one sorted list:
1->1->2->3->4->4->5->6

**Example 2:**
**Input:** `lists = []`
**Output:** `[]`

**Example 3:**
**Input:** `lists = [[]]`
**Output:** `[]`

---

### Pattern: Dummy Node

---

#### 19. Remove Nth Node From End of List
**Link:** [https://leetcode.com/problems/remove-nth-node-from-end-of-list/](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)  
**Problem:** Given the `head` of a linked list, remove the nth node from the end of the list and return its head.

```java
public ListNode removeNthFromEnd(ListNode head, int n) {
    ListNode dummy = new ListNode(0, head);
    ListNode fast = dummy, slow = dummy;
    for (int i = 0; i <= n; i++) fast = fast.next;
    while (fast != null) {
        fast = fast.next;
        slow = slow.next;
    }
    slow.next = slow.next.next;
    return dummy.next;
}
```

**Example 1:**
**Input:** `head = [1,2,3,4,5], n = 2`
**Output:** `[1,2,3,5]`

**Example 2:**
**Input:** `head = [1], n = 1`
**Output:** `[]`

**Example 3:**
**Input:** `head = [1,2], n = 1`
**Output:** `[1]`

---

#### 24. Swap Nodes in Pairs
**Link:** [https://leetcode.com/problems/swap-nodes-in-pairs/](https://leetcode.com/problems/swap-nodes-in-pairs/)  
**Problem:** Given a linked list, swap every two adjacent nodes and return its head. You must solve the problem without modifying the values in the list's nodes.

```java
public ListNode swapPairs(ListNode head) {
    ListNode dummy = new ListNode(0, head);
    ListNode pre = dummy;
    while (pre.next != null && pre.next.next != null) {
        ListNode a = pre.next, b = pre.next.next;
        pre.next = b;
        a.next = b.next;
        b.next = a;
        pre = a;
    }
    return dummy.next;
}
```

**Example 1:**
**Input:** `head = [1,2,3,4]`
**Output:** `[2,1,4,3]`

**Example 2:**
**Input:** `head = []`
**Output:** `[]`

**Example 3:**
**Input:** `head = [1]`
**Output:** `[1]`

---

## 5. STACK

### Pattern: Basic Stack

---

#### 20. Valid Parentheses
**Link:** [https://leetcode.com/problems/valid-parentheses/](https://leetcode.com/problems/valid-parentheses/)  
**Problem:** Given a string `s` containing just the characters `'('`, `')'`, `'{'`, `'}'`, `'['` and `']'`, determine if the input string is valid.

```java
public boolean isValid(String s) {
    Deque<Character> st = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '{' || c == '[') st.push(c);
        else {
            if (st.isEmpty()) return false;
            if (c == ')' && st.peek() != '(') return false;
            if (c == '}' && st.peek() != '{') return false;
            if (c == ']' && st.peek() != '[') return false;
            st.pop();
        }
    }
    return st.isEmpty();
}
```

**Example 1:**
**Input:** `s = "()"`
**Output:** `true`

**Example 2:**
**Input:** `s = "()[]{}"`
**Output:** `true`

**Example 3:**
**Input:** `s = "(]"`
**Output:** `false`

---

#### 155. Min Stack
**Link:** [https://leetcode.com/problems/min-stack/](https://leetcode.com/problems/min-stack/)  
**Problem:** Design a stack that supports push, pop, top, and retrieving the minimum element in constant time.

```java
class MinStack {
    private Deque<int[]> st = new ArrayDeque<>();

    public void push(int val) {
        int minVal = st.isEmpty() ? val : Math.min(val, st.peek()[1]);
        st.push(new int[]{val, minVal});
    }

    public void pop() {
        st.pop();
    }

    public int top() {
        return st.peek()[0];
    }

    public int getMin() {
        return st.peek()[1];
    }
}
```

**Example 1:**
**Input:**
`["MinStack","push","push","push","getMin","pop","top","getMin"]`
`[[],[-2],[0],[-3],[],[],[],[]]`
**Output:**
`[null,null,null,null,-3,null,0,-2]`
**Explanation:**
MinStack minStack = new MinStack();
minStack.push(-2);
minStack.push(0);
minStack.push(-3);
minStack.getMin(); // return -3
minStack.pop();
minStack.top();    // return 0
minStack.getMin(); // return -2

---

### Pattern: Monotonic Stack (Decreasing)

---

#### 496. Next Greater Element I
**Link:** [https://leetcode.com/problems/next-greater-element-i/](https://leetcode.com/problems/next-greater-element-i/)  
**Problem:** The next greater element of some element `x` in an array is the first greater element that is to the right of `x` in the same array. Given two distinct 0-indexed integer arrays `nums1` and `nums2`, return an array `ans` of length `nums1.length` such that `ans[i]` is the next greater element of `nums1[i]` in `nums2`.

```java
public int[] nextGreaterElement(int[] nums1, int[] nums2) {
    Map<Integer, Integer> nge = new HashMap<>();
    Deque<Integer> st = new ArrayDeque<>();
    for (int n : nums2) {
        while (!st.isEmpty() && st.peek() < n) {
            nge.put(st.pop(), n);
        }
        st.push(n);
    }
    int[] res = new int[nums1.length];
    for (int i = 0; i < nums1.length; i++) {
        res[i] = nge.getOrDefault(nums1[i], -1);
    }
    return res;
}
```

**Example 1:**
**Input:** `nums1 = [4,1,2], nums2 = [1,3,4,2]`
**Output:** `[-1,3,-1]`
**Explanation:**
- 4 is underlined in nums2 = [1,3,4,2]. There is no next greater element, so the answer is -1.
- 1 is underlined in nums2 = [1,3,4,2]. The next greater element is 3.
- 2 is underlined in nums2 = [1,3,4,2]. There is no next greater element, so the answer is -1.

**Example 2:**
**Input:** `nums1 = [2,4], nums2 = [1,2,3,4]`
**Output:** `[3,-1]`

---

#### 739. Daily Temperatures
**Link:** [https://leetcode.com/problems/daily-temperatures/](https://leetcode.com/problems/daily-temperatures/)  
**Problem:** Given an array of integers `temperatures` represents the daily temperatures, return an array `answer` such that `answer[i]` is the number of days you have to wait after the ith day to get a warmer temperature. If there is no future day for which this is possible, keep `answer[i] == 0` instead.

```java
public int[] dailyTemperatures(int[] temperatures) {
    int n = temperatures.length;
    int[] res = new int[n];
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && temperatures[i] > temperatures[st.peek()]) {
            int prevIdx = st.pop();
            res[prevIdx] = i - prevIdx;
        }
        st.push(i);
    }
    return res;
}
```

**Example 1:**
**Input:** `temperatures = [73,74,75,71,69,72,76,73]`
**Output:** `[1,1,4,2,1,1,0,0]`

**Example 2:**
**Input:** `temperatures = [30,40,50,60]`
**Output:** `[1,1,1,0]`

**Example 3:**
**Input:** `temperatures = [30,60,90]`
**Output:** `[1,1,0]`

---

### Pattern: Monotonic Stack (Increasing)

---

#### 84. Largest Rectangle in Histogram
**Link:** [https://leetcode.com/problems/largest-rectangle-in-histogram/](https://leetcode.com/problems/largest-rectangle-in-histogram/)  
**Problem:** Given an array of integers `heights` representing the histogram's bar height where the width of each bar is 1, return the area of the largest rectangle in the histogram.

```java
public int largestRectangleArea(int[] heights) {
    Deque<Integer> st = new ArrayDeque<>();
    int res = 0;
    int n = heights.length;
    int[] h = Arrays.copyOf(heights, n + 1);
    for (int i = 0; i <= n; i++) {
        while (!st.isEmpty() && h[i] < h[st.peek()]) {
            int height = h[st.pop()];
            int width = st.isEmpty() ? i : i - st.peek() - 1;
            res = Math.max(res, height * width);
        }
        st.push(i);
    }
    return res;
}
```

**Example 1:**
**Input:** `heights = [2,1,5,6,2,3]`
**Output:** `10`
**Explanation:** The above is a histogram where width of each bar is 1. The largest rectangle is shown in the red area, which has an area = 10 units.

**Example 2:**
**Input:** `heights = [2,4]`
**Output:** `4`

---

### Pattern: Expression Evaluation

---

#### 150. Evaluate Reverse Polish Notation
**Link:** [https://leetcode.com/problems/evaluate-reverse-polish-notation/](https://leetcode.com/problems/evaluate-reverse-polish-notation/)  
**Problem:** You are given an array of strings `tokens` that represents an arithmetic expression in Reverse Polish Notation. Evaluate the expression. Return an integer that represents the value of the expression.

```java
public int evalRPN(String[] tokens) {
    Deque<Long> st = new ArrayDeque<>();
    for (String t : tokens) {
        if (t.equals("+") || t.equals("-") || t.equals("*") || t.equals("/")) {
            long b = st.pop();
            long a = st.pop();
            if (t.equals("+")) st.push(a + b);
            else if (t.equals("-")) st.push(a - b);
            else if (t.equals("*")) st.push(a * b);
            else st.push(a / b);
        } else {
            st.push(Long.parseLong(t));
        }
    }
    return st.pop().intValue();
}
```

**Example 1:**
**Input:** `tokens = ["2","1","+","3","*"]`
**Output:** `9`
**Explanation:** ((2 + 1) * 3) = 9

**Example 2:**
**Input:** `tokens = ["4","13","5","/","+"]`
**Output:** `6`
**Explanation:** (4 + (13 / 5)) = 6

**Example 3:**
**Input:** `tokens = ["10","6","9","3","+","-11","*","/","*","17","+","5","+"]`
**Output:** `22`
**Explanation:** ((10 * (6 / ((9 + 3) * -11))) + 17) + 5

---

## 6. QUEUE / DEQUE

### Pattern: BFS Queue

---

#### 102. Binary Tree Level Order Traversal
**Link:** [https://leetcode.com/problems/binary-tree-level-order-traversal/](https://leetcode.com/problems/binary-tree-level-order-traversal/)  
**Problem:** Given the `root` of a binary tree, return the level order traversal of its nodes' values (i.e., from left to right, level by level).

```java
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    if (root == null) return res;
    Queue<TreeNode> q = new LinkedList<>();
    q.add(root);
    while (!q.isEmpty()) {
        int sz = q.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < sz; i++) {
            TreeNode node = q.poll();
            level.add(node.val);
            if (node.left != null) q.add(node.left);
            if (node.right != null) q.add(node.right);
        }
        res.add(level);
    }
    return res;
}
```

**Example 1:**
**Input:** `root = [3,9,20,null,null,15,7]`
**Output:** `[[3],[9,20],[15,7]]`

**Example 2:**
**Input:** `root = [1]`
**Output:** `[[1]]`

**Example 3:**
**Input:** `root = []`
**Output:** `[]`

---

#### 994. Rotting Oranges
**Link:** [https://leetcode.com/problems/rotting-oranges/](https://leetcode.com/problems/rotting-oranges/)  
**Problem:** You are given an `m x n` grid where each cell can have one of three values: 0 (empty), 1 (fresh orange), or 2 (rotten orange). Every minute, any fresh orange that is 4-directionally adjacent to a rotten orange becomes rotten. Return the minimum number of minutes that must elapse until no cell has a fresh orange. If this is impossible, return -1.

```java
public int orangesRotting(int[][] grid) {
    int m = grid.length, n = grid[0].length, fresh = 0, time = 0;
    Queue<int[]> q = new LinkedList<>();
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == 2) q.add(new int[]{i, j});
            if (grid[i][j] == 1) fresh++;
        }
    }
    int[][] dirs = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};
    while (!q.isEmpty() && fresh > 0) {
        time++;
        int sz = q.size();
        for (int i = 0; i < sz; i++) {
            int[] cell = q.poll();
            for (int[] d : dirs) {
                int nr = cell[0] + d[0], nc = cell[1] + d[1];
                if (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                    grid[nr][nc] = 2;
                    fresh--;
                    q.add(new int[]{nr, nc});
                }
            }
        }
    }
    return fresh == 0 ? time : -1;
}
```

**Example 1:**
**Input:** `grid = [[2,1,1],[1,1,0],[0,1,1]]`
**Output:** `4`

**Example 2:**
**Input:** `grid = [[2,1,1],[0,1,1],[1,0,1]]`
**Output:** `-1`
**Explanation:** The orange in the bottom left corner (row 2, column 0) is never rotten, because rotting only happens 4-directionally.

**Example 3:**
**Input:** `grid = [[0,2]]`
**Output:** `0`

---

### Pattern: Monotonic Deque

---

#### 239. Sliding Window Maximum
**Link:** [https://leetcode.com/problems/sliding-window-maximum/](https://leetcode.com/problems/sliding-window-maximum/)  
**Problem:** You are given an array of integers `nums`, there is a sliding window of size `k` which is moving from the very left of the array to the very right. You can only see the `k` numbers in the window. Each time the sliding window moves right by one position. Return the max sliding window.

```java
public int[] maxSlidingWindow(int[] nums, int k) {
    Deque<Integer> dq = new ArrayDeque<>();
    int[] res = new int[nums.length - k + 1];
    int idx = 0;
    for (int i = 0; i < nums.length; i++) {
        while (!dq.isEmpty() && dq.peekFirst() < i - k + 1) dq.pollFirst();
        while (!dq.isEmpty() && nums[dq.peekLast()] < nums[i]) dq.pollLast();
        dq.addLast(i);
        if (i >= k - 1) res[idx++] = nums[dq.peekFirst()];
    }
    return res;
}
```

**Example 1:**
**Input:** `nums = [1,3,-1,-3,5,3,6,7], k = 3`
**Output:** `[3,3,5,5,6,7]`
**Explanation:**
Window position                Max
---------------               -----
[1  3  -1] -3  5  3  6  7       3
 1 [3  -1  -3] 5  3  6  7       3
 1  3 [-1  -3  5] 3  6  7       5
 1  3  -1 [-3  5  3] 6  7       5
 1  3  -1  -3 [5  3  6] 7       6
 1  3  -1  -3  5 [3  6  7]      7

**Example 2:**
**Input:** `nums = [1], k = 1`
**Output:** `[1]`

---

## 7. HEAP

### Pattern: Top K

---

#### 973. K Closest Points to Origin
**Link:** [https://leetcode.com/problems/k-closest-points-to-origin/](https://leetcode.com/problems/k-closest-points-to-origin/)  
**Problem:** Given an array of `points` where `points[i] = [xi, yi]` represents a point on the X-Y plane and an integer `k`, return the `k` closest points to the origin (0, 0). The distance between two points on the X-Y plane is the Euclidean distance.

```java
public int[][] kClosest(int[][] points, int k) {
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> 
        Integer.compare((b[0] * b[0] + b[1] * b[1]), (a[0] * a[0] + a[1] * a[1])));
    for (int[] p : points) {
        pq.add(p);
        if (pq.size() > k) pq.poll();
    }
    int[][] res = new int[k][2];
    for (int i = 0; i < k; i++) res[i] = pq.poll();
    return res;
}
```

**Example 1:**
**Input:** `points = [[1,3],[-2,2]], k = 1`
**Output:** `[[-2,2]]`
**Explanation:**
The distance between (1, 3) and the origin is sqrt(10).
The distance between (-2, 2) and the origin is sqrt(8).
Since sqrt(8) < sqrt(10), (-2, 2) is closer to the origin.

**Example 2:**
**Input:** `points = [[3,3],[5,-1],[-2,4]], k = 2`
**Output:** `[[3,3],[-2,4]]`

---

#### 215. Kth Largest Element in an Array
**Link:** [https://leetcode.com/problems/kth-largest-element-in-an-array/](https://leetcode.com/problems/kth-largest-element-in-an-array/)  
**Problem:** Given an integer array `nums` and an integer `k`, return the kth largest element in the array. Note that it is the kth largest element in the sorted order, not the kth distinct element.

```java
public int findKthLargest(int[] nums, int k) {
    PriorityQueue<Integer> pq = new PriorityQueue<>();
    for (int n : nums) {
        pq.add(n);
        if (pq.size() > k) pq.poll();
    }
    return pq.peek();
}
```

**Example 1:**
**Input:** `nums = [3,2,1,5,6,4], k = 2`
**Output:** `5`

**Example 2:**
**Input:** `nums = [3,2,3,1,2,4,5,5,6], k = 4`
**Output:** `4`

---

### Pattern: Running Median

---

#### 295. Find Median from Data Stream
**Link:** [https://leetcode.com/problems/find-median-from-data-stream/](https://leetcode.com/problems/find-median-from-data-stream/)  
**Problem:** The MedianFinder class finds the median of a data stream. Implement the `addNum` and `findMedian` methods.

```java
class MedianFinder {
    private PriorityQueue<Integer> lo = new PriorityQueue<>(Collections.reverseOrder());
    private PriorityQueue<Integer> hi = new PriorityQueue<>();

    public void addNum(int num) {
        lo.add(num);
        hi.add(lo.poll());
        if (hi.size() > lo.size()) {
            lo.add(hi.poll());
        }
    }

    public double findMedian() {
        return lo.size() > hi.size() ? lo.peek() : (lo.peek() + hi.peek()) / 2.0;
    }
}
```

**Example 1:**
**Input:**
`["MedianFinder", "addNum", "addNum", "findMedian", "addNum", "findMedian"]`
`[[], [1], [2], [], [3], []]`
**Output:**
`[null, null, null, 1.5, null, 2.0]`
**Explanation:**
MedianFinder medianFinder = new MedianFinder();
medianFinder.addNum(1);    // arr = [1]
medianFinder.addNum(2);    // arr = [1, 2]
medianFinder.findMedian(); // return 1.5 (i.e., (1 + 2) / 2)
medianFinder.addNum(3);    // arr[1, 2, 3]
medianFinder.findMedian(); // return 2.0

---

### Pattern: Greedy Heap

---

#### 502. IPO
**Link:** [https://leetcode.com/problems/ipo/](https://leetcode.com/problems/ipo/)  
**Problem:** Suppose LeetCode will start its IPO soon. In order to sell a good price of its shares to Venture Capital, LeetCode would like to work on some projects to increase its capital before the IPO. Given `n` projects where the ith project has a pure profit `profits[i]` and a minimum capital `capital[i]` required, design a way to maximize the final capital, doing at most `k` distinct projects.

```java
public int findMaximizedCapital(int k, int w, int[] profits, int[] capital) {
    int n = profits.length;
    int[][] proj = new int[n][2];
    for (int i = 0; i < n; i++) {
        proj[i][0] = capital[i];
        proj[i][1] = profits[i];
    }
    Arrays.sort(proj, (a, b) -> Integer.compare(a[0], b[0]));
    PriorityQueue<Integer> pq = new PriorityQueue<>(Collections.reverseOrder());
    int i = 0;
    while (k-- > 0) {
        while (i < n && proj[i][0] <= w) pq.add(proj[i++][1]);
        if (pq.isEmpty()) break;
        w += pq.poll();
    }
    return w;
}
```

**Example 1:**
**Input:** `k = 2, w = 0, profits = [1,2,3], capital = [0,1,1]`
**Output:** `4`
**Explanation:**
Since your initial capital is 0, you can only start the project indexed 0.
After finishing it you will obtain profit 1 and your capital becomes 1.
With capital 1, you can either start the project indexed 1 or the project indexed 2.
Since you can choose at most 2 projects, you need to finish the project indexed 2 to get the maximum capital.
Therefore, output the final maximized capital, which is 0 + 1 + 3 = 4.

**Example 2:**
**Input:** `k = 3, w = 0, profits = [1,2,3], capital = [0,1,2]`
**Output:** `6`

---

## 8. TREES

### Pattern: DFS

---

#### 104. Maximum Depth of Binary Tree
**Link:** [https://leetcode.com/problems/maximum-depth-of-binary-tree/](https://leetcode.com/problems/maximum-depth-of-binary-tree/)  
**Problem:** Given the `root` of a binary tree, return its maximum depth. A binary tree's maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.

```java
public int maxDepth(TreeNode root) {
    if (root == null) return 0;
    return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
}
```

**Example 1:**
**Input:** `root = [3,9,20,null,null,15,7]`
**Output:** `3`

**Example 2:**
**Input:** `root = [1,null,2]`
**Output:** `2`

---

#### 112. Path Sum
**Link:** [https://leetcode.com/problems/path-sum/](https://leetcode.com/problems/path-sum/)  
**Problem:** Given the `root` of a binary tree and an integer `targetSum`, return true if the tree has a root-to-leaf path such that adding up all the values along the path equals `targetSum`.

```java
public boolean hasPathSum(TreeNode root, int targetSum) {
    if (root == null) return false;
    if (root.left == null && root.right == null) return targetSum == root.val;
    return hasPathSum(root.left, targetSum - root.val) ||
           hasPathSum(root.right, targetSum - root.val);
}
```

**Example 1:**
**Input:** `root = [5,4,8,11,null,13,4,7,2,null,null,null,1], targetSum = 22`
**Output:** `true`
**Explanation:** The root-to-leaf path with the target sum is shown.

**Example 2:**
**Input:** `root = [1,2,3], targetSum = 5`
**Output:** `false`

**Example 3:**
**Input:** `root = [], targetSum = 0`
**Output:** `false`

---

#### 543. Diameter of Binary Tree
**Link:** [https://leetcode.com/problems/diameter-of-binary-tree/](https://leetcode.com/problems/diameter-of-binary-tree/)  
**Problem:** Given the `root` of a binary tree, return the length of the diameter of the tree. The diameter of a binary tree is the length of the longest path between any two nodes in a tree. This path may or may not pass through the root.

```java
private int res = 0;

public int diameterOfBinaryTree(TreeNode root) {
    res = 0;
    dfs(root);
    return res;
}

private int dfs(TreeNode node) {
    if (node == null) return 0;
    int l = dfs(node.left), r = dfs(node.right);
    res = Math.max(res, l + r);
    return 1 + Math.max(l, r);
}
```

**Example 1:**
**Input:** `root = [1,2,3,4,5]`
**Output:** `3`
**Explanation:** 3 is the length of the path [4,2,1,3] or [5,2,1,3].

**Example 2:**
**Input:** `root = [1,2]`
**Output:** `1`

---

### Pattern: BFS (Trees)

---

#### 199. Binary Tree Right Side View
**Link:** [https://leetcode.com/problems/binary-tree-right-side-view/](https://leetcode.com/problems/binary-tree-right-side-view/)  
**Problem:** Given the `root` of a binary tree, imagine yourself standing on the right side of it, return the values of the nodes you can see ordered from top to bottom.

```java
public List<Integer> rightSideView(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    if (root == null) return res;
    Queue<TreeNode> q = new LinkedList<>();
    q.add(root);
    while (!q.isEmpty()) {
        int sz = q.size();
        for (int i = sz; i > 0; i--) {
            TreeNode node = q.poll();
            if (i == 1) res.add(node.val);
            if (node.left != null) q.add(node.left);
            if (node.right != null) q.add(node.right);
        }
    }
    return res;
}
```

**Example 1:**
**Input:** `root = [1,2,3,null,5,null,4]`
**Output:** `[1,3,4]`

**Example 2:**
**Input:** `root = [1,null,3]`
**Output:** `[1,3]`

**Example 3:**
**Input:** `root = []`
**Output:** `[]`

---

#### 103. Binary Tree Zigzag Level Order Traversal
**Link:** [https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/)  
**Problem:** Given the `root` of a binary tree, return the zigzag level order traversal of its nodes' values (i.e., from left to right, then right to left for the next level and alternate between).

```java
public List<List<Integer>> zigzagLevelOrder(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    if (root == null) return res;
    Queue<TreeNode> q = new LinkedList<>();
    q.add(root);
    boolean leftToRight = true;
    while (!q.isEmpty()) {
        int sz = q.size();
        LinkedList<Integer> level = new LinkedList<>();
        for (int i = 0; i < sz; i++) {
            TreeNode node = q.poll();
            if (leftToRight) level.addLast(node.val);
            else level.addFirst(node.val);
            if (node.left != null) q.add(node.left);
            if (node.right != null) q.add(node.right);
        }
        res.add(level);
        leftToRight = !leftToRight;
    }
    return res;
}
```

**Example 1:**
**Input:** `root = [3,9,20,null,null,15,7]`
**Output:** `[[3],[20,9],[15,7]]`

**Example 2:**
**Input:** `root = [1]`
**Output:** `[[1]]`

**Example 3:**
**Input:** `root = []`
**Output:** `[]`

---

### Pattern: BST

---

#### 98. Validate Binary Search Tree
**Link:** [https://leetcode.com/problems/validate-binary-search-tree/](https://leetcode.com/problems/validate-binary-search-tree/)  
**Problem:** Given the `root` of a binary tree, determine if it is a valid binary search tree (BST).

```java
public boolean isValidBST(TreeNode root) {
    return isValidBST(root, Long.MIN_VALUE, Long.MAX_VALUE);
}

private boolean isValidBST(TreeNode root, long lo, long hi) {
    if (root == null) return true;
    if (root.val <= lo || root.val >= hi) return false;
    return isValidBST(root.left, lo, root.val) &&
           isValidBST(root.right, root.val, hi);
}
```

**Example 1:**
**Input:** `root = [2,1,3]`
**Output:** `true`

**Example 2:**
**Input:** `root = [5,1,4,null,null,3,6]`
**Output:** `false`
**Explanation:** The root node's value is 5 but its right child's value is 4.

---

#### 230. Kth Smallest Element in a BST
**Link:** [https://leetcode.com/problems/kth-smallest-element-in-a-bst/](https://leetcode.com/problems/kth-smallest-element-in-a-bst/)  
**Problem:** Given the `root` of a binary search tree, and an integer `k`, return the kth smallest value (1-indexed) of all the values of the nodes in the tree.

```java
private int count = 0;
private int res = 0;

public int kthSmallest(TreeNode root, int k) {
    count = k;
    res = 0;
    inorder(root);
    return res;
}

private void inorder(TreeNode node) {
    if (node == null) return;
    inorder(node.left);
    if (--count == 0) {
        res = node.val;
        return;
    }
    inorder(node.right);
}
```

**Example 1:**
**Input:** `root = [3,1,4,null,2], k = 1`
**Output:** `1`

**Example 2:**
**Input:** `root = [5,3,6,2,4,null,null,1], k = 3`
**Output:** `3`

---

#### 235. Lowest Common Ancestor of a BST
**Link:** [https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/)  
**Problem:** Given a binary search tree (BST), find the lowest common ancestor (LCA) node of two given nodes in the BST.

```java
public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (p.val < root.val && q.val < root.val) return lowestCommonAncestor(root.left, p, q);
    if (p.val > root.val && q.val > root.val) return lowestCommonAncestor(root.right, p, q);
    return root;
}
```

**Example 1:**
**Input:** `root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 8`
**Output:** `6`
**Explanation:** The LCA of nodes 2 and 8 is 6.

**Example 2:**
**Input:** `root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 4`
**Output:** `2`
**Explanation:** The LCA of nodes 2 and 4 is 2, since a node can be a descendant of itself according to the LCA definition.

---

### Pattern: Tree Construction

---

#### 105. Construct Binary Tree from Preorder and Inorder Traversal
**Link:** [https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)  
**Problem:** Given two integer arrays `preorder` and `inorder` where `preorder` is the preorder traversal of a binary tree and `inorder` is the inorder traversal of the same tree, construct and return the binary tree.

```java
private int pre = 0;
private Map<Integer, Integer> idx = new HashMap<>();

public TreeNode buildTree(int[] preorder, int[] inorder) {
    pre = 0;
    idx.clear();
    for (int i = 0; i < inorder.length; i++) idx.put(inorder[i], i);
    return build(preorder, 0, inorder.length - 1);
}

private TreeNode build(int[] preorder, int l, int r) {
    if (l > r) return null;
    int val = preorder[pre++];
    TreeNode node = new TreeNode(val);
    node.left = build(preorder, l, idx.get(val) - 1);
    node.right = build(preorder, idx.get(val) + 1, r);
    return node;
}
```

**Example 1:**
**Input:** `preorder = [3,9,20,15,7], inorder = [9,3,15,20,7]`
**Output:** `[3,9,20,null,null,15,7]`

**Example 2:**
**Input:** `preorder = [-1], inorder = [-1]`
**Output:** `[-1]`

---

### Pattern: Tree DP

---

#### 337. House Robber III
**Link:** [https://leetcode.com/problems/house-robber-iii/](https://leetcode.com/problems/house-robber-iii/)  
**Problem:** The thief has found himself a new place for his thievery again. There is only one entrance to this area, called `root`. Besides the root, each house has one and only one parent house. After a tour, the smart thief realized that all houses in this place form a binary tree. Determine the maximum amount of money the thief can rob tonight without alerting the police.

```java
public int rob(TreeNode root) {
    int[] res = dfs(root);
    return Math.max(res[0], res[1]);
}

private int[] dfs(TreeNode node) {
    if (node == null) return new int[]{0, 0};
    int[] left = dfs(node.left);
    int[] right = dfs(node.right);
    int rob = node.val + left[1] + right[1];
    int skip = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);
    return new int[]{rob, skip};
}
```

**Example 1:**
**Input:** `root = [3,2,3,null,3,null,1]`
**Output:** `7`
**Explanation:** Maximum amount of money the thief can rob = 3 + 3 + 1 = 7.

**Example 2:**
**Input:** `root = [3,4,5,1,3,null,1]`
**Output:** `9`
**Explanation:** Maximum amount of money the thief can rob = 4 + 5 = 9.

---

#### 124. Binary Tree Maximum Path Sum
**Link:** [https://leetcode.com/problems/binary-tree-maximum-path-sum/](https://leetcode.com/problems/binary-tree-maximum-path-sum/)  
**Problem:** A path in a binary tree is a sequence of nodes where each pair of adjacent nodes in the sequence has an edge connecting them. A node can only appear in the sequence at most once. Note that the path does not need to pass through the root. Given the `root` of a binary tree, return the maximum path sum of any non-empty path.

```java
private int res = Integer.MIN_VALUE;

public int maxPathSum(TreeNode root) {
    res = Integer.MIN_VALUE;
    dfs(root);
    return res;
}

private int dfs(TreeNode node) {
    if (node == null) return 0;
    int l = Math.max(0, dfs(node.left));
    int r = Math.max(0, dfs(node.right));
    res = Math.max(res, node.val + l + r);
    return node.val + Math.max(l, r);
}
```

**Example 1:**
**Input:** `root = [1,2,3]`
**Output:** `6`
**Explanation:** The optimal path is 2 -> 1 -> 3 with a path sum of 2 + 1 + 3 = 6.

**Example 2:**
**Input:** `root = [-10,9,20,null,null,15,7]`
**Output:** `42`
**Explanation:** The optimal path is 15 -> 20 -> 7 with a path sum of 15 + 20 + 7 = 42.

---

## 9. GRAPHS

### Pattern: DFS (Graphs)

---

#### 200. Number of Islands
**Link:** [https://leetcode.com/problems/number-of-islands/](https://leetcode.com/problems/number-of-islands/)  
**Problem:** Given an `m x n` 2D binary grid `grid` which represents a map of '1's (land) and '0's (water), return the number of islands. An island is surrounded by water and is formed by connecting adjacent lands horizontally or vertically.

```java
public int numIslands(char[][] grid) {
    int m = grid.length, n = grid[0].length, res = 0;
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == '1') {
                res++;
                dfs(grid, i, j);
            }
        }
    }
    return res;
}

private void dfs(char[][] grid, int r, int c) {
    int m = grid.length, n = grid[0].length;
    if (r < 0 || r >= m || c < 0 || c >= n || grid[r][c] != '1') return;
    grid[r][c] = '0';
    dfs(grid, r + 1, c);
    dfs(grid, r - 1, c);
    dfs(grid, r, c + 1);
    dfs(grid, r, c - 1);
}
```

**Example 1:**
**Input:** `grid = [["1","1","1","1","0"],["1","1","0","1","0"],["1","1","0","0","0"],["0","0","0","0","0"]]`
**Output:** `1`

**Example 2:**
**Input:** `grid = [["1","1","0","0","0"],["1","1","0","0","0"],["0","0","1","0","0"],["0","0","0","1","1"]]`
**Output:** `3`

---

#### 133. Clone Graph
**Link:** [https://leetcode.com/problems/clone-graph/](https://leetcode.com/problems/clone-graph/)  
**Problem:** Given a reference of a node in a connected undirected graph, return a deep copy (clone) of the graph. Each node in the graph contains a value (int) and a list (List[Node]) of its neighbors.

```java
private Map<Node, Node> mp = new HashMap<>();

public Node cloneGraph(Node node) {
    if (node == null) return null;
    if (mp.containsKey(node)) return mp.get(node);
    Node clone = new Node(node.val);
    mp.put(node, clone);
    for (Node nb : node.neighbors) {
        clone.neighbors.add(cloneGraph(nb));
    }
    return clone;
}
```

**Example 1:**
**Input:** `adjList = [[2,4],[1,3],[2,4],[1,3]]`
**Output:** `[[2,4],[1,3],[2,4],[1,3]]`
**Explanation:** There are 4 nodes in the graph.
1st node (val = 1)'s neighbors are 2nd node (val = 2) and 4th node (val = 4).
2nd node (val = 2)'s neighbors are 1st node (val = 1) and 3rd node (val = 3).
3rd node (val = 3)'s neighbors are 2nd node (val = 2) and 4th node (val = 4).
4th node (val = 4)'s neighbors are 1st node (val = 1) and 3rd node (val = 3).

**Example 2:**
**Input:** `adjList = [[]]`
**Output:** `[[]]`

**Example 3:**
**Input:** `adjList = []`
**Output:** `[]`

---

#### 695. Max Area of Island
**Link:** [https://leetcode.com/problems/max-area-of-island/](https://leetcode.com/problems/max-area-of-island/)  
**Problem:** You are given an `m x n` binary matrix `grid`. An island is a group of 1's (representing land) connected 4-directionally. Return the maximum area of an island in `grid`. If there is no island, return 0.

```java
public int maxAreaOfIsland(int[][] grid) {
    int m = grid.length, n = grid[0].length, res = 0;
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            res = Math.max(res, dfs(grid, i, j));
        }
    }
    return res;
}

private int dfs(int[][] grid, int r, int c) {
    int m = grid.length, n = grid[0].length;
    if (r < 0 || r >= m || c < 0 || c >= n || grid[r][c] == 0) return 0;
    grid[r][c] = 0;
    return 1 + dfs(grid, r + 1, c) + dfs(grid, r - 1, c) + dfs(grid, r, c + 1) + dfs(grid, r, c - 1);
}
```

**Example 1:**
**Input:** `grid = [[0,0,1,0,0,0,0,1,0,0,0,0,0],[0,0,0,0,0,0,0,1,1,1,0,0,0],[0,1,1,0,1,0,0,0,0,0,0,0,0],[0,1,0,0,1,1,0,0,1,0,1,0,0],[0,1,0,0,1,1,0,0,1,1,1,0,0],[0,0,0,0,0,0,0,0,0,0,1,0,0],[0,0,0,0,0,0,0,1,1,1,0,0,0],[0,0,0,0,0,0,0,1,1,0,0,0,0]]`
**Output:** `6`
**Explanation:** The answer is not 11, because the island must be connected 4-directionally.

**Example 2:**
**Input:** `grid = [[0,0,0,0,0,0,0,0]]`
**Output:** `0`

---

### Pattern: BFS (Graphs)

---

#### 127. Word Ladder
**Link:** [https://leetcode.com/problems/word-ladder/](https://leetcode.com/problems/word-ladder/)  
**Problem:** A transformation sequence from word `beginWord` to word `endWord` using a dictionary `wordList` is a sequence of words where each adjacent pair differs by a single character, and each word is in the dictionary. Given `beginWord`, `endWord`, and `wordList`, return the number of words in the shortest transformation sequence, or 0 if no such sequence exists.

```java
public int ladderLength(String beginWord, String endWord, List<String> wordList) {
    Set<String> wordSet = new HashSet<>(wordList);
    if (!wordSet.contains(endWord)) return 0;
    Queue<String> q = new LinkedList<>();
    q.add(beginWord);
    int steps = 1;
    while (!q.isEmpty()) {
        int sz = q.size();
        for (int k = 0; k < sz; k++) {
            String word = q.poll();
            if (word.equals(endWord)) return steps;
            char[] chars = word.toCharArray();
            for (int i = 0; i < chars.length; i++) {
                char orig = chars[i];
                for (char c = 'a'; c <= 'z'; c++) {
                    chars[i] = c;
                    String next = new String(chars);
                    if (wordSet.contains(next)) {
                        q.add(next);
                        wordSet.remove(next);
                    }
                }
                chars[i] = orig;
            }
        }
        steps++;
    }
    return 0;
}
```

**Example 1:**
**Input:** `beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log","cog"]`
**Output:** `5`
**Explanation:** One shortest transformation sequence is "hit" -> "hot" -> "dot" -> "dog" -> cog", which is 5 words long.

**Example 2:**
**Input:** `beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log"]`
**Output:** `0`
**Explanation:** The endWord "cog" is not in wordList, therefore there is no valid transformation sequence.

---

### Pattern: Topological Sort

---

#### 207. Course Schedule
**Link:** [https://leetcode.com/problems/course-schedule/](https://leetcode.com/problems/course-schedule/)  
**Problem:** There are a total of `numCourses` courses you have to take, labeled from 0 to `numCourses - 1`. You are given an array `prerequisites` where `prerequisites[i] = [ai, bi]` indicates that you must take course `bi` first if you want to take course `ai`. Return true if you can finish all courses.

```java
public boolean canFinish(int numCourses, int[][] prerequisites) {
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < numCourses; i++) adj.add(new ArrayList<>());
    int[] indegree = new int[numCourses];
    for (int[] p : prerequisites) {
        adj.get(p[1]).add(p[0]);
        indegree[p[0]]++;
    }
    Queue<Integer> q = new LinkedList<>();
    for (int i = 0; i < numCourses; i++) if (indegree[i] == 0) q.add(i);
    int count = 0;
    while (!q.isEmpty()) {
        int node = q.poll();
        count++;
        for (int nb : adj.get(node)) {
            if (--indegree[nb] == 0) q.add(nb);
        }
    }
    return count == numCourses;
}
```

**Example 1:**
**Input:** `numCourses = 2, prerequisites = [[1,0]]`
**Output:** `true`
**Explanation:** There are a total of 2 courses to take. To take course 1 you should have finished course 0. So it is possible.

**Example 2:**
**Input:** `numCourses = 2, prerequisites = [[1,0],[0,1]]`
**Output:** `false`
**Explanation:** There are a total of 2 courses to take. To take course 1 you should have finished course 0, and to take course 0 you should also have finished course 1. So it is impossible.

---

#### 210. Course Schedule II
**Link:** [https://leetcode.com/problems/course-schedule-ii/](https://leetcode.com/problems/course-schedule-ii/)  
**Problem:** Return the ordering of courses you should take to finish all courses. If there are many valid answers, return any of them. If it is impossible to finish all courses, return an empty array.

```java
public int[] findOrder(int numCourses, int[][] prerequisites) {
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < numCourses; i++) adj.add(new ArrayList<>());
    int[] indegree = new int[numCourses];
    for (int[] p : prerequisites) {
        adj.get(p[1]).add(p[0]);
        indegree[p[0]]++;
    }
    Queue<Integer> q = new LinkedList<>();
    for (int i = 0; i < numCourses; i++) if (indegree[i] == 0) q.add(i);
    int[] order = new int[numCourses];
    int idx = 0;
    while (!q.isEmpty()) {
        int node = q.poll();
        order[idx++] = node;
        for (int nb : adj.get(node)) {
            if (--indegree[nb] == 0) q.add(nb);
        }
    }
    return idx == numCourses ? order : new int[0];
}
```

**Example 1:**
**Input:** `numCourses = 2, prerequisites = [[1,0]]`
**Output:** `[0,1]`
**Explanation:** There are a total of 2 courses to take. To take course 1 you should have finished course 0. So the correct course order is [0,1].

**Example 2:**
**Input:** `numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]`
**Output:** `[0,2,1,3]`
**Explanation:** There are a total of 4 courses to take. To take course 3 you should have finished both courses 1 and 2. Both courses 1 and 2 should be taken after you finished course 0. So one correct course order is [0,1,2,3]. Another correct ordering is [0,2,1,3].

**Example 3:**
**Input:** `numCourses = 1, prerequisites = []`
**Output:** `[0]`

---

### Pattern: Union Find

---

#### 684. Redundant Connection
**Link:** [https://leetcode.com/problems/redundant-connection/](https://leetcode.com/problems/redundant-connection/)  
**Problem:** In this problem, a tree is an undirected graph that is connected and has no cycles. You are given a graph that started as a tree with `n` nodes labeled from 1 to `n`, with one additional edge added. Return an edge that can be removed so that the resulting graph is a tree of `n` nodes.

```java
public int[] findRedundantConnection(int[][] edges) {
    int n = edges.length;
    int[] parent = new int[n + 1];
    for (int i = 0; i <= n; i++) parent[i] = i;
    for (int[] e : edges) {
        int u = find(parent, e[0]), v = find(parent, e[1]);
        if (u == v) return e;
        parent[u] = v;
    }
    return new int[0];
}

private int find(int[] parent, int x) {
    return parent[x] == x ? x : (parent[x] = find(parent, parent[x]));
}
```

**Example 1:**
**Input:** `edges = [[1,2],[1,3],[2,3]]`
**Output:** `[2,3]`

**Example 2:**
**Input:** `edges = [[1,2],[2,3],[3,4],[1,4],[1,5]]`
**Output:** `[1,4]`

---

#### 547. Number of Provinces
**Link:** [https://leetcode.com/problems/number-of-provinces/](https://leetcode.com/problems/number-of-provinces/)  
**Problem:** There are `n` cities. Some of them are connected, while some are not. If city `a` is connected directly with city `b`, and city `b` is connected directly with city `c`, then city `a` is connected indirectly with city `c`. A province is a group of directly or indirectly connected cities. Given an `n x n` matrix `isConnected`, return the total number of provinces.

```java
public int findCircleNum(int[][] isConnected) {
    int n = isConnected.length;
    int[] parent = new int[n];
    for (int i = 0; i < n; i++) parent[i] = i;
    int res = n;
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            if (isConnected[i][j] == 1) {
                int u = find(parent, i), v = find(parent, j);
                if (u != v) {
                    parent[u] = v;
                    res--;
                }
            }
        }
    }
    return res;
}

private int find(int[] parent, int x) {
    return parent[x] == x ? x : (parent[x] = find(parent, parent[x]));
}
```

**Example 1:**
**Input:** `isConnected = [[1,1,0],[1,1,0],[0,0,1]]`
**Output:** `2`

**Example 2:**
**Input:** `isConnected = [[1,0,0],[0,1,0],[0,0,1]]`
**Output:** `3`

---

### Pattern: Dijkstra

---

#### 743. Network Delay Time
**Link:** [https://leetcode.com/problems/network-delay-time/](https://leetcode.com/problems/network-delay-time/)  
**Problem:** You are given a network of `n` nodes, labeled from 1 to `n`. You are also given times, a list of travel times as directed edges `times[i] = (ui, vi, wi)`, where `ui` is the source node, `vi` is the target node, and `wi` is the time it takes for a signal to travel from source to target. Return the minimum time it takes for all the `n` nodes to receive the signal. If it is impossible for all the `n` nodes to receive the signal, return -1.

```java
public int networkDelayTime(int[][] times, int n, int k) {
    List<List<int[]>> adj = new ArrayList<>();
    for (int i = 0; i <= n; i++) adj.add(new ArrayList<>());
    for (int[] t : times) adj.get(t[0]).add(new int[]{t[1], t[2]});
    int[] dist = new int[n + 1];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[k] = 0;
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
    pq.add(new int[]{0, k});
    while (!pq.isEmpty()) {
        int[] top = pq.poll();
        int d = top[0], u = top[1];
        if (d > dist[u]) continue;
        for (int[] edge : adj.get(u)) {
            int v = edge[0], w = edge[1];
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.add(new int[]{dist[v], v});
            }
        }
    }
    int res = 0;
    for (int i = 1; i <= n; i++) {
        if (dist[i] == Integer.MAX_VALUE) return -1;
        res = Math.max(res, dist[i]);
    }
    return res;
}
```

**Example 1:**
**Input:** `times = [[2,1,1],[2,3,1],[3,4,1]], n = 4, k = 2`
**Output:** `2`

**Example 2:**
**Input:** `times = [[1,2,1]], n = 2, k = 1`
**Output:** `1`

**Example 3:**
**Input:** `times = [[1,2,1]], n = 2, k = 2`
**Output:** `-1`

---

#### 1631. Path With Minimum Effort
**Link:** [https://leetcode.com/problems/path-with-minimum-effort/](https://leetcode.com/problems/path-with-minimum-effort/)  
**Problem:** You are a hiker preparing for an upcoming hike. You are given `heights`, a 2D array of size `rows x columns`, where `heights[row][col]` represents the height of cell `(row, col)`. A route's effort is the maximum absolute difference in heights between two consecutive cells of the route. Return the minimum effort required to travel from the top-left cell to the bottom-right cell.

```java
public int minimumEffortPath(int[][] heights) {
    int m = heights.length, n = heights[0].length;
    int[][] effort = new int[m][n];
    for (int[] row : effort) Arrays.fill(row, Integer.MAX_VALUE);
    effort[0][0] = 0;
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
    pq.add(new int[]{0, 0, 0});
    int[][] dirs = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};
    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        int e = cur[0], r = cur[1], c = cur[2];
        if (r == m - 1 && c == n - 1) return e;
        if (e > effort[r][c]) continue;
        for (int[] d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n) {
                int newEffort = Math.max(e, Math.abs(heights[nr][nc] - heights[r][c]));
                if (newEffort < effort[nr][nc]) {
                    effort[nr][nc] = newEffort;
                    pq.add(new int[]{newEffort, nr, nc});
                }
            }
        }
    }
    return 0;
}
```

**Example 1:**
**Input:** `heights = [[1,2,2],[3,8,2],[5,3,5]]`
**Output:** `2`
**Explanation:** The route of [1,3,5,3,5] has a maximum absolute difference of 2 in consecutive cells. This is better than the route of [1,2,2,2,5], where the maximum absolute difference is 3.

**Example 2:**
**Input:** `heights = [[1,2,3],[3,8,4],[5,3,5]]`
**Output:** `1`
**Explanation:** The route of [1,2,3,4,5] has a maximum absolute difference of 1 in consecutive cells, which is better than route [1,3,5,3,5].

**Example 3:**
**Input:** `heights = [[1,2,1,1,1],[1,2,1,2,1],[1,2,1,2,1],[1,2,1,2,1],[1,1,1,2,1]]`
**Output:** `0`
**Explanation:** This route does not require any effort.

---

## 10. BACKTRACKING

### Pattern: Subsets

---

#### 78. Subsets
**Link:** [https://leetcode.com/problems/subsets/](https://leetcode.com/problems/subsets/)  
**Problem:** Given an integer array `nums` of unique elements, return all possible subsets (the power set). The solution set must not contain duplicate subsets. Return the solution in any order.

```java
public List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> res = new ArrayList<>();
    bt(nums, 0, new ArrayList<>(), res);
    return res;
}

private void bt(int[] nums, int start, List<Integer> cur, List<List<Integer>> res) {
    res.add(new ArrayList<>(cur));
    for (int i = start; i < nums.length; i++) {
        cur.add(nums[i]);
        bt(nums, i + 1, cur, res);
        cur.remove(cur.size() - 1);
    }
}
```

**Example 1:**
**Input:** `nums = [1,2,3]`
**Output:** `[[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]`

**Example 2:**
**Input:** `nums = [0]`
**Output:** `[[],[0]]`

---

#### 90. Subsets II
**Link:** [https://leetcode.com/problems/subsets-ii/](https://leetcode.com/problems/subsets-ii/)  
**Problem:** Given an integer array `nums` that may contain duplicates, return all possible subsets (the power set). The solution set must not contain duplicate subsets. Return the solution in any order.

```java
public List<List<Integer>> subsetsWithDup(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> res = new ArrayList<>();
    bt(nums, 0, new ArrayList<>(), res);
    return res;
}

private void bt(int[] nums, int start, List<Integer> cur, List<List<Integer>> res) {
    res.add(new ArrayList<>(cur));
    for (int i = start; i < nums.length; i++) {
        if (i > start && nums[i] == nums[i - 1]) continue;
        cur.add(nums[i]);
        bt(nums, i + 1, cur, res);
        cur.remove(cur.size() - 1);
    }
}
```

**Example 1:**
**Input:** `nums = [1,2,2]`
**Output:** `[[],[1],[1,2],[1,2,2],[2],[2,2]]`

**Example 2:**
**Input:** `nums = [0]`
**Output:** `[[],[0]]`

---

### Pattern: Permutations

---

#### 46. Permutations
**Link:** [https://leetcode.com/problems/permutations/](https://leetcode.com/problems/permutations/)  
**Problem:** Given an array `nums` of distinct integers, return all the possible permutations. You can return the answer in any order.

```java
public List<List<Integer>> permute(int[] nums) {
    List<List<Integer>> res = new ArrayList<>();
    boolean[] used = new boolean[nums.length];
    bt(nums, used, new ArrayList<>(), res);
    return res;
}

private void bt(int[] nums, boolean[] used, List<Integer> cur, List<List<Integer>> res) {
    if (cur.size() == nums.length) {
        res.add(new ArrayList<>(cur));
        return;
    }
    for (int i = 0; i < nums.length; i++) {
        if (!used[i]) {
            used[i] = true;
            cur.add(nums[i]);
            bt(nums, used, cur, res);
            used[i] = false;
            cur.remove(cur.size() - 1);
        }
    }
}
```

**Example 1:**
**Input:** `nums = [1,2,3]`
**Output:** `[[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]`

**Example 2:**
**Input:** `nums = [0,1]`
**Output:** `[[0,1],[1,0]]`

**Example 3:**
**Input:** `nums = [1]`
**Output:** `[[1]]`

---

#### 47. Permutations II
**Link:** [https://leetcode.com/problems/permutations-ii/](https://leetcode.com/problems/permutations-ii/)  
**Problem:** Given a collection of numbers, `nums`, that might contain duplicates, return all possible unique permutations in any order.

```java
public List<List<Integer>> permuteUnique(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> res = new ArrayList<>();
    boolean[] used = new boolean[nums.length];
    bt(nums, used, new ArrayList<>(), res);
    return res;
}

private void bt(int[] nums, boolean[] used, List<Integer> cur, List<List<Integer>> res) {
    if (cur.size() == nums.length) {
        res.add(new ArrayList<>(cur));
        return;
    }
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;
        used[i] = true;
        cur.add(nums[i]);
        bt(nums, used, cur, res);
        used[i] = false;
        cur.remove(cur.size() - 1);
    }
}
```

**Example 1:**
**Input:** `nums = [1,1,2]`
**Output:** `[[1,1,2],[1,2,1],[2,1,1]]`

**Example 2:**
**Input:** `nums = [1,2,3]`
**Output:** `[[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]`

---

### Pattern: Combination

---

#### 39. Combination Sum
**Link:** [https://leetcode.com/problems/combination-sum/](https://leetcode.com/problems/combination-sum/)  
**Problem:** Given an array of distinct integers `candidates` and a target integer `target`, return a list of all unique combinations of candidates where the chosen numbers sum to target. You may return the combinations in any order. The same number may be chosen from candidates an unlimited number of times.

```java
public List<List<Integer>> combinationSum(int[] candidates, int target) {
    Arrays.sort(candidates);
    List<List<Integer>> res = new ArrayList<>();
    bt(candidates, 0, target, new ArrayList<>(), res);
    return res;
}

private void bt(int[] candidates, int start, int rem, List<Integer> cur, List<List<Integer>> res) {
    if (rem == 0) {
        res.add(new ArrayList<>(cur));
        return;
    }
    for (int i = start; i < candidates.length; i++) {
        if (candidates[i] > rem) break;
        cur.add(candidates[i]);
        bt(candidates, i, rem - candidates[i], cur, res);
        cur.remove(cur.size() - 1);
    }
}
```

**Example 1:**
**Input:** `candidates = [2,3,6,7], target = 7`
**Output:** `[[2,2,3],[7]]`
**Explanation:**
2 and 3 are candidates, and 2 + 2 + 3 = 7. Note that 2 can be used multiple times.
7 is a candidate, and 7 = 7.
These are the only two combinations.

**Example 2:**
**Input:** `candidates = [2,3,5], target = 8`
**Output:** `[[2,2,2,2],[2,3,3],[3,5]]`

**Example 3:**
**Input:** `candidates = [2], target = 1`
**Output:** `[]`

---

### Pattern: Grid Backtracking

---

#### 79. Word Search
**Link:** [https://leetcode.com/problems/word-search/](https://leetcode.com/problems/word-search/)  
**Problem:** Given an `m x n` grid of characters `board` and a string `word`, return true if `word` exists in the grid. The word can be constructed from letters of sequentially adjacent cells, where adjacent cells are horizontally or vertically neighboring. The same letter cell may not be used more than once.

```java
public boolean exist(char[][] board, String word) {
    int m = board.length, n = board[0].length;
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (dfs(board, word, i, j, 0)) return true;
        }
    }
    return false;
}

private boolean dfs(char[][] board, String word, int r, int c, int idx) {
    if (idx == word.length()) return true;
    int m = board.length, n = board[0].length;
    if (r < 0 || r >= m || c < 0 || c >= n || board[r][c] != word.charAt(idx)) return false;
    char tmp = board[r][c];
    board[r][c] = '#';
    boolean found = dfs(board, word, r + 1, c, idx + 1) ||
                    dfs(board, word, r - 1, c, idx + 1) ||
                    dfs(board, word, r, c + 1, idx + 1) ||
                    dfs(board, word, r, c - 1, idx + 1);
    board[r][c] = tmp;
    return found;
}
```

**Example 1:**
**Input:** `board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "ABCCED"`
**Output:** `true`

**Example 2:**
**Input:** `board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "SEE"`
**Output:** `true`

**Example 3:**
**Input:** `board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "ABCB"`
**Output:** `false`

---

#### 51. N-Queens
**Link:** [https://leetcode.com/problems/n-queens/](https://leetcode.com/problems/n-queens/)  
**Problem:** The n-queens puzzle is the problem of placing `n` queens on an `n x n` chessboard such that no two queens attack each other. Given an integer `n`, return all distinct solutions to the n-queens puzzle. You may return the answer in any order.

```java
public List<List<String>> solveNQueens(int n) {
    List<List<String>> res = new ArrayList<>();
    char[][] board = new char[n][n];
    for (char[] row : board) Arrays.fill(row, '.');
    Set<Integer> cols = new HashSet<>(), diag1 = new HashSet<>(), diag2 = new HashSet<>();
    bt(0, n, board, cols, diag1, diag2, res);
    return res;
}

private void bt(int row, int n, char[][] board, Set<Integer> cols, Set<Integer> diag1, Set<Integer> diag2, List<List<String>> res) {
    if (row == n) {
        List<String> b = new ArrayList<>();
        for (char[] r : board) b.add(new String(r));
        res.add(b);
        return;
    }
    for (int col = 0; col < n; col++) {
        if (cols.contains(col) || diag1.contains(row - col) || diag2.contains(row + col)) continue;
        cols.add(col); diag1.add(row - col); diag2.add(row + col);
        board[row][col] = 'Q';
        bt(row + 1, n, board, cols, diag1, diag2, res);
        cols.remove(col); diag1.remove(row - col); diag2.remove(row + col);
        board[row][col] = '.';
    }
}
```

**Example 1:**
**Input:** `n = 4`
**Output:** `[[".Q..","...Q","Q...","..Q."],["..Q.","Q...","...Q",".Q.."]]`
**Explanation:** There exist two distinct solutions to the 4-queens puzzle as shown above.

**Example 2:**
**Input:** `n = 1`
**Output:** `[["Q"]]`

---

## 11. DYNAMIC PROGRAMMING

### Pattern: 1D DP

---

#### 70. Climbing Stairs
**Link:** [https://leetcode.com/problems/climbing-stairs/](https://leetcode.com/problems/climbing-stairs/)  
**Problem:** You are climbing a staircase. It takes `n` steps to reach the top. Each time you can either climb 1 or 2 steps. In how many distinct ways can you climb to the top?

```java
public int climbStairs(int n) {
    if (n <= 2) return n;
    int a = 1, b = 2;
    for (int i = 3; i <= n; i++) {
        int c = a + b;
        a = b;
        b = c;
    }
    return b;
}
```

**Example 1:**
**Input:** `n = 2`
**Output:** `2`
**Explanation:** There are two ways to climb to the top.
1. 1 step + 1 step
2. 2 steps

**Example 2:**
**Input:** `n = 3`
**Output:** `3`
**Explanation:** There are three ways to climb to the top.
1. 1 step + 1 step + 1 step
2. 1 step + 2 steps
3. 2 steps + 1 step

---

#### 198. House Robber
**Link:** [https://leetcode.com/problems/house-robber/](https://leetcode.com/problems/house-robber/)  
**Problem:** You are a professional robber planning to rob houses along a street. Each house has a certain amount of money stashed. You cannot rob two adjacent houses. Given an integer array `nums` representing the amount of money of each house, return the maximum amount of money you can rob tonight without alerting the police.

```java
public int rob(int[] nums) {
    int prev = 0, cur = 0;
    for (int n : nums) {
        int tmp = Math.max(cur, prev + n);
        prev = cur;
        cur = tmp;
    }
    return cur;
}
```

**Example 1:**
**Input:** `nums = [1,2,3,1]`
**Output:** `4`
**Explanation:** Rob house 1 (money = 1) and then rob house 3 (money = 3).
Total amount you can rob = 1 + 3 = 4.

**Example 2:**
**Input:** `nums = [2,7,9,3,1]`
**Output:** `12`
**Explanation:** Rob house 1 (money = 2), rob house 3 (money = 9) and rob house 5 (money = 1).
Total amount you can rob = 2 + 9 + 1 = 12.

---

#### 322. Coin Change
**Link:** [https://leetcode.com/problems/coin-change/](https://leetcode.com/problems/coin-change/)  
**Problem:** You are given an integer array `coins` representing coins of different denominations and an integer `amount` representing a total amount of money. Return the fewest number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return -1.

```java
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);
    dp[0] = 0;
    for (int i = 1; i <= amount; i++) {
        for (int c : coins) {
            if (c <= i) dp[i] = Math.min(dp[i], dp[i - c] + 1);
        }
    }
    return dp[amount] > amount ? -1 : dp[amount];
}
```

**Example 1:**
**Input:** `coins = [1,2,5], amount = 11`
**Output:** `3`
**Explanation:** 11 = 5 + 5 + 1

**Example 2:**
**Input:** `coins = [2], amount = 3`
**Output:** `-1`

**Example 3:**
**Input:** `coins = [1], amount = 0`
**Output:** `0`

---

### Pattern: 2D DP

---

#### 62. Unique Paths
**Link:** [https://leetcode.com/problems/unique-paths/](https://leetcode.com/problems/unique-paths/)  
**Problem:** There is a robot on an `m x n` grid. The robot is initially located at the top-left corner and wants to reach the bottom-right corner. The robot can only move either down or right at any point in time. How many possible unique paths are there?

```java
public int uniquePaths(int m, int n) {
    int[] dp = new int[n];
    Arrays.fill(dp, 1);
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) dp[j] += dp[j - 1];
    }
    return dp[n - 1];
}
```

**Example 1:**
**Input:** `m = 3, n = 7`
**Output:** `28`

**Example 2:**
**Input:** `m = 3, n = 2`
**Output:** `3`
**Explanation:** From the top-left corner, there are a total of 3 ways to reach the bottom-right corner:
1. Right -> Down -> Down
2. Down -> Down -> Right
3. Down -> Right -> Down

---

#### 72. Edit Distance
**Link:** [https://leetcode.com/problems/edit-distance/](https://leetcode.com/problems/edit-distance/)  
**Problem:** Given two strings `word1` and `word2`, return the minimum number of operations required to convert `word1` to `word2`. You have three operations: insert a character, delete a character, or replace a character.

```java
public int minDistance(String word1, String word2) {
    int m = word1.length(), n = word2.length();
    int[][] dp = new int[m + 1][n + 1];
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1.charAt(i - 1) == word2.charAt(j - 1)) dp[i][j] = dp[i - 1][j - 1];
            else dp[i][j] = 1 + Math.min(dp[i - 1][j - 1], Math.min(dp[i - 1][j], dp[i][j - 1]));
        }
    }
    return dp[m][n];
}
```

**Example 1:**
**Input:** `word1 = "horse", word2 = "ros"`
**Output:** `3`
**Explanation:**
horse -> rorse (replace 'h' with 'r')
rorse -> rose (remove 'r')
rose -> ros (remove 'e')

**Example 2:**
**Input:** `word1 = "intention", word2 = "execution"`
**Output:** `5`
**Explanation:**
intention -> inention (remove 't')
inention -> enention (replace 'i' with 'e')
enention -> exention (replace 'n' with 'x')
exention -> exection (replace 'n' with 'c')
exection -> execution (insert 'u')

---

### Pattern: Knapsack

---

#### 416. Partition Equal Subset Sum
**Link:** [https://leetcode.com/problems/partition-equal-subset-sum/](https://leetcode.com/problems/partition-equal-subset-sum/)  
**Problem:** Given an integer array `nums`, return true if you can partition the array into two subsets such that the sum of the elements in both subsets is equal or false otherwise.

```java
public boolean canPartition(int[] nums) {
    int sum = 0;
    for (int n : nums) sum += n;
    if (sum % 2 != 0) return false;
    int target = sum / 2;
    boolean[] dp = new boolean[target + 1];
    dp[0] = true;
    for (int n : nums) {
        for (int j = target; j >= n; j--) dp[j] = dp[j] || dp[j - n];
    }
    return dp[target];
}
```

**Example 1:**
**Input:** `nums = [1,5,11,5]`
**Output:** `true`
**Explanation:** The array can be partitioned as [1, 5, 5] and [11].

**Example 2:**
**Input:** `nums = [1,2,3,5]`
**Output:** `false`
**Explanation:** The array cannot be partitioned into equal sum subsets.

---

#### 494. Target Sum
**Link:** [https://leetcode.com/problems/target-sum/](https://leetcode.com/problems/target-sum/)  
**Problem:** You are given an integer array `nums` and an integer `target`. You want to build an expression out of nums by adding one of the symbols '+' and '-' before each integer in nums and then concatenate all the integers. Return the number of different expressions that you can build which evaluates to `target`.

```java
public int findTargetSumWays(int[] nums, int target) {
    Map<Integer, Integer> dp = new HashMap<>();
    dp.put(0, 1);
    for (int n : nums) {
        Map<Integer, Integer> next = new HashMap<>();
        for (Map.Entry<Integer, Integer> entry : dp.entrySet()) {
            int sum = entry.getKey(), cnt = entry.getValue();
            next.put(sum + n, next.getOrDefault(sum + n, 0) + cnt);
            next.put(sum - n, next.getOrDefault(sum - n, 0) + cnt);
        }
        dp = next;
    }
    return dp.getOrDefault(target, 0);
}
```

**Example 1:**
**Input:** `nums = [1,1,1,1,1], target = 3`
**Output:** `5`
**Explanation:** There are 5 ways to assign symbols to make the sum of nums be target 3.
-1 + 1 + 1 + 1 + 1 = 3
+1 - 1 + 1 + 1 + 1 = 3
+1 + 1 - 1 + 1 + 1 = 3
+1 + 1 + 1 - 1 + 1 = 3
+1 + 1 + 1 + 1 - 1 = 3

**Example 2:**
**Input:** `nums = [1], target = 1`
**Output:** `1`

---

### Pattern: LIS

---

#### 300. Longest Increasing Subsequence
**Link:** [https://leetcode.com/problems/longest-increasing-subsequence/](https://leetcode.com/problems/longest-increasing-subsequence/)  
**Problem:** Given an integer array `nums`, return the length of the longest strictly increasing subsequence.

```java
public int lengthOfLIS(int[] nums) {
    List<Integer> tails = new ArrayList<>();
    for (int n : nums) {
        int idx = Collections.binarySearch(tails, n);
        if (idx < 0) idx = -(idx + 1);
        if (idx == tails.size()) tails.add(n);
        else tails.set(idx, n);
    }
    return tails.size();
}
```

**Example 1:**
**Input:** `nums = [10,9,2,5,3,7,101,18]`
**Output:** `4`
**Explanation:** The longest increasing subsequence is [2,3,7,101], therefore the length is 4.

**Example 2:**
**Input:** `nums = [0,1,0,3,2,3]`
**Output:** `4`

**Example 3:**
**Input:** `nums = [7,7,7,7,7,7,7]`
**Output:** `1`

---

### Pattern: DP on Strings

---

#### 516. Longest Palindromic Subsequence
**Link:** [https://leetcode.com/problems/longest-palindromic-subsequence/](https://leetcode.com/problems/longest-palindromic-subsequence/)  
**Problem:** Given a string `s`, find the longest palindromic subsequence's length in `s`.

```java
public int longestPalindromeSubseq(String s) {
    int n = s.length();
    int[][] dp = new int[n][n];
    for (int i = 0; i < n; i++) dp[i][i] = 1;
    for (int len = 2; len <= n; len++) {
        for (int i = 0; i <= n - len; i++) {
            int j = i + len - 1;
            if (s.charAt(i) == s.charAt(j)) dp[i][j] = dp[i + 1][j - 1] + 2;
            else dp[i][j] = Math.max(dp[i + 1][j], dp[i][j - 1]);
        }
    }
    return dp[0][n - 1];
}
```

**Example 1:**
**Input:** `s = "bbbab"`
**Output:** `4`
**Explanation:** One possible longest palindromic subsequence is "bbbb".

**Example 2:**
**Input:** `s = "cbbd"`
**Output:** `2`
**Explanation:** One possible longest palindromic subsequence is "bb".

---

#### 647. Palindromic Substrings
**Link:** [https://leetcode.com/problems/palindromic-substrings/](https://leetcode.com/problems/palindromic-substrings/)  
**Problem:** Given a string `s`, return the number of palindromic substrings in it. A string is a palindrome when it reads the same backward as forward.

```java
public int countSubstrings(String s) {
    int n = s.length(), res = 0;
    for (int center = 0; center < 2 * n - 1; center++) {
        int l = center / 2, r = l + center % 2;
        while (l >= 0 && r < n && s.charAt(l--) == s.charAt(r++)) res++;
    }
    return res;
}
```

**Example 1:**
**Input:** `s = "abc"`
**Output:** `3`
**Explanation:** Three palindromic strings: "a", "b", "c".

**Example 2:**
**Input:** `s = "aaa"`
**Output:** `6`
**Explanation:** Six palindromic strings: "a", "a", "a", "aa", "aa", "aaa".

---

### Pattern: Interval DP

---

#### 312. Burst Balloons
**Link:** [https://leetcode.com/problems/burst-balloons/](https://leetcode.com/problems/burst-balloons/)  
**Problem:** You are given `n` balloons, indexed from 0 to `n - 1`. Each balloon is painted with a number on it represented by an array `nums`. You are asked to burst all the balloons. If you burst the ith balloon, you will get `nums[i - 1] * nums[i] * nums[i + 1]` coins. Return the maximum coins you can collect by bursting the balloons wisely.

```java
public int maxCoins(int[] nums) {
    int[] arr = new int[nums.length + 2];
    arr[0] = 1;
    arr[arr.length - 1] = 1;
    System.arraycopy(nums, 0, arr, 1, nums.length);
    int n = arr.length;
    int[][] dp = new int[n][n];
    for (int len = 2; len < n; len++) {
        for (int l = 0; l < n - len; l++) {
            int r = l + len;
            for (int k = l + 1; k < r; k++) {
                dp[l][r] = Math.max(dp[l][r], arr[l] * arr[k] * arr[r] + dp[l][k] + dp[k][r]);
            }
        }
    }
    return dp[0][n - 1];
}
```

**Example 1:**
**Input:** `nums = [3,1,5,8]`
**Output:** `167`
**Explanation:**
nums = [3,1,5,8] --> [3,5,8] --> [3,8] --> [8] --> []
coins =  3*1*5    +   3*5*8   +  1*3*8  + 1*8*1 = 167

**Example 2:**
**Input:** `nums = [1,5]`
**Output:** `10`

---

## 12. GREEDY

### Pattern: Interval Greedy

---

#### 452. Minimum Number of Arrows to Burst Balloons
**Link:** [https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/)  
**Problem:** There are some spherical balloons taped onto a flat wall. The balloons are represented by a 2D array `points` where `points[i] = [xstart, xend]`. An arrow can be shot up at any x-coordinate. A balloon with `xstart` and `xend` is burst by an arrow shot at x if `xstart <= x <= xend`. Return the minimum number of arrows that must be shot to burst all balloons.

```java
public int findMinArrowShots(int[][] points) {
    Arrays.sort(points, (a, b) -> Integer.compare(a[1], b[1]));
    int arrows = 1;
    long end = points[0][1];
    for (int i = 1; i < points.length; i++) {
        if (points[i][0] > end) {
            arrows++;
            end = points[i][1];
        }
    }
    return arrows;
}
```

**Example 1:**
**Input:** `points = [[10,16],[2,8],[1,6],[7,12]]`
**Output:** `2`
**Explanation:** The balloons can be burst by 2 arrows:
- Shoot an arrow at x = 6, bursting the balloons [2,8] and [1,6].
- Shoot an arrow at x = 11, bursting the balloons [10,16] and [7,12].

**Example 2:**
**Input:** `points = [[1,2],[3,4],[5,6],[7,8]]`
**Output:** `4`

---

### Pattern: Jump Problems

---

#### 55. Jump Game
**Link:** [https://leetcode.com/problems/jump-game/](https://leetcode.com/problems/jump-game/)  
**Problem:** You are given an integer array `nums`. You are initially positioned at the first index of the array. Each element in the array represents your maximum jump length at that position. Return true if you can reach the last index, or false otherwise.

```java
public boolean canJump(int[] nums) {
    int maxReach = 0;
    for (int i = 0; i < nums.length; i++) {
        if (i > maxReach) return false;
        maxReach = Math.max(maxReach, i + nums[i]);
    }
    return true;
}
```

**Example 1:**
**Input:** `nums = [2,3,1,1,4]`
**Output:** `true`
**Explanation:** Jump 1 step from index 0 to 1, then 3 steps to the last index.

**Example 2:**
**Input:** `nums = [3,2,1,0,4]`
**Output:** `false`
**Explanation:** You will always arrive at index 3 no matter what. Its maximum jump length is 0, which makes it impossible to reach the last index.

---

#### 45. Jump Game II
**Link:** [https://leetcode.com/problems/jump-game-ii/](https://leetcode.com/problems/jump-game-ii/)  
**Problem:** You are given a 0-indexed array of integers `nums` of length `n`. You are initially positioned at `nums[0]`. Each element `nums[i]` represents the maximum length of a forward jump from index `i`. Return the minimum number of jumps to reach `nums[n - 1]`.

```java
public int jump(int[] nums) {
    int jumps = 0, curEnd = 0, farthest = 0;
    for (int i = 0; i < nums.length - 1; i++) {
        farthest = Math.max(farthest, i + nums[i]);
        if (i == curEnd) {
            jumps++;
            curEnd = farthest;
        }
    }
    return jumps;
}
```

**Example 1:**
**Input:** `nums = [2,3,1,1,4]`
**Output:** `2`
**Explanation:** The minimum number of jumps to reach the last index is 2. Jump 1 step from index 0 to 1, then 3 steps to the last index.

**Example 2:**
**Input:** `nums = [2,3,0,1,4]`
**Output:** `2`

---

## 13. BIT MANIPULATION

### Pattern: XOR

---

#### 136. Single Number
**Link:** [https://leetcode.com/problems/single-number/](https://leetcode.com/problems/single-number/)  
**Problem:** Given a non-empty array of integers `nums`, every element appears twice except for one. Find that single one. You must implement a solution with a linear runtime complexity and use only constant extra space.

```java
public int singleNumber(int[] nums) {
    int res = 0;
    for (int n : nums) res ^= n;
    return res;
}
```

**Example 1:**
**Input:** `nums = [2,2,1]`
**Output:** `1`

**Example 2:**
**Input:** `nums = [4,1,2,1,2]`
**Output:** `4`

---

#### 268. Missing Number
**Link:** [https://leetcode.com/problems/missing-number/](https://leetcode.com/problems/missing-number/)  
**Problem:** Given an array `nums` containing `n` distinct numbers in the range `[0, n]`, return the only number in the range that is missing from the array.

```java
public int missingNumber(int[] nums) {
    int res = nums.length;
    for (int i = 0; i < nums.length; i++) res ^= i ^ nums[i];
    return res;
}
```

**Example 1:**
**Input:** `nums = [3,0,1]`
**Output:** `2`

**Example 2:**
**Input:** `nums = [0,1]`
**Output:** `2`

---

#### 260. Single Number III
**Link:** [https://leetcode.com/problems/single-number-iii/](https://leetcode.com/problems/single-number-iii/)  
**Problem:** Given an integer array `nums`, in which exactly two elements appear only once and all the other elements appear exactly twice. Find the two elements that appear only once. You can return the answer in any order.

```java
public int[] singleNumber(int[] nums) {
    int xorAll = 0;
    for (int n : nums) xorAll ^= n;
    int bit = xorAll & (-xorAll);
    int a = 0, b = 0;
    for (int n : nums) {
        if ((n & bit) != 0) a ^= n;
        else b ^= n;
    }
    return new int[]{a, b};
}
```

**Example 1:**
**Input:** `nums = [1,2,1,3,2,5]`
**Output:** `[3,5]`
**Explanation:**  [5, 3] is also a valid answer.

**Example 2:**
**Input:** `nums = [-1,0]`
**Output:** `[-1,0]`

---

### Pattern: Bitmask

---

#### 338. Counting Bits
**Link:** [https://leetcode.com/problems/counting-bits/](https://leetcode.com/problems/counting-bits/)  
**Problem:** Given an integer `n`, return an array `ans` of length `n + 1` such that for each `i` (0 <= i <= n), `ans[i]` is the number of 1's in the binary representation of `i`.

```java
public int[] countBits(int n) {
    int[] dp = new int[n + 1];
    for (int i = 1; i <= n; i++) dp[i] = dp[i >> 1] + (i & 1);
    return dp;
}
```

**Example 1:**
**Input:** `n = 2`
**Output:** `[0,1,1]`
**Explanation:**
0 --> 0
1 --> 1
2 --> 10

**Example 2:**
**Input:** `n = 5`
**Output:** `[0,1,1,2,1,2]`

---

#### 318. Maximum Product of Word Lengths
**Link:** [https://leetcode.com/problems/maximum-product-of-word-lengths/](https://leetcode.com/problems/maximum-product-of-word-lengths/)  
**Problem:** Given a string array `words`, return the maximum value of `length(word[i]) * length(word[j])` where the two words do not share common letters. If no such two words exist, return 0.

```java
public int maxProduct(String[] words) {
    int n = words.length;
    int[] mask = new int[n];
    for (int i = 0; i < n; i++) {
        for (char c : words[i].toCharArray()) mask[i] |= (1 << (c - 'a'));
    }
    int res = 0;
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            if ((mask[i] & mask[j]) == 0) {
                res = Math.max(res, words[i].length() * words[j].length());
            }
        }
    }
    return res;
}
```

**Example 1:**
**Input:** `words = ["abcw","baz","foo","bar","xtfn","abcdef"]`
**Output:** `16`
**Explanation:** The two words can be "abcw", "xtfn".

**Example 2:**
**Input:** `words = ["a","ab","abc","d","cd","bcd","abcd"]`
**Output:** `4`
**Explanation:** The two words can be "ab", "cd".

---

## 14. SEGMENT TREE / BIT (FENWICK TREE)

### Pattern: Range Queries

---

#### 307. Range Sum Query - Mutable
**Link:** [https://leetcode.com/problems/range-sum-query-mutable/](https://leetcode.com/problems/range-sum-query-mutable/)  
**Problem:** Given an integer array `nums`, handle multiple queries of the following types: update the value of an element in `nums`, and calculate the sum of the elements of `nums` between indices `left` and `right` inclusive.

```java
class NumArray {
    private int n;
    private int[] bit;
    private int[] nums;

    private void updateBIT(int i, int delta) {
        for (i++; i <= n; i += i & (-i)) bit[i] += delta;
    }

    private int query(int i) {
        int s = 0;
        for (i++; i > 0; i -= i & (-i)) s += bit[i];
        return s;
    }

    public NumArray(int[] nums) {
        this.n = nums.length;
        this.bit = new int[n + 1];
        this.nums = Arrays.copyOf(nums, n);
        for (int i = 0; i < n; i++) updateBIT(i, nums[i]);
    }

    public void update(int index, int val) {
        updateBIT(index, val - nums[index]);
        nums[index] = val;
    }

    public int sumRange(int left, int right) {
        return query(right) - (left > 0 ? query(left - 1) : 0);
    }
}
```

**Example 1:**
**Input:**
`["NumArray", "sumRange", "update", "sumRange"]`
`[[[1, 3, 5]], [0, 2], [1, 2], [0, 2]]`
**Output:**
`[null, 9, null, 8]`
**Explanation:**
NumArray numArray = new NumArray([1, 3, 5]);
numArray.sumRange(0, 2); // return 1 + 3 + 5 = 9
numArray.update(1, 2);   // nums = [1, 2, 5]
numArray.sumRange(0, 2); // return 1 + 2 + 5 = 8

---

#### 315. Count of Smaller Numbers After Self
**Link:** [https://leetcode.com/problems/count-of-smaller-numbers-after-self/](https://leetcode.com/problems/count-of-smaller-numbers-after-self/)  
**Problem:** Given an integer array `nums`, return an integer array `counts` where `counts[i]` is the number of smaller elements to the right of `nums[i]`.

```java
public List<Integer> countSmaller(int[] nums) {
    int n = nums.length;
    int[] sorted = Arrays.stream(nums).distinct().sorted().toArray();
    int m = sorted.length;
    int[] bit = new int[m + 1];

    Integer[] res = new Integer[n];
    for (int i = n - 1; i >= 0; i--) {
        int idx = Arrays.binarySearch(sorted, nums[i]) + 1;
        int s = 0;
        for (int j = idx - 1; j > 0; j -= j & (-j)) s += bit[j];
        res[i] = s;
        for (int j = idx; j <= m; j += j & (-j)) bit[j]++;
    }
    return Arrays.asList(res);
}
```

**Example 1:**
**Input:** `nums = [5,2,6,1]`
**Output:** `[2,1,1,0]`
**Explanation:**
To the right of 5 there are 2 smaller elements (2 and 1).
To the right of 2 there is only 1 smaller element (1).
To the right of 6 there is 1 smaller element (1).
To the right of 1 there is 0 smaller element.

**Example 2:**
**Input:** `nums = [-1]`
**Output:** `[0]`

**Example 3:**
**Input:** `nums = [-1,-1]`
**Output:** `[0,0]`

---

## 15. MULTI-SOURCE BFS

---

#### 542. 01 Matrix
**Link:** [https://leetcode.com/problems/01-matrix/](https://leetcode.com/problems/01-matrix/)  
**Problem:** Given an `m x n` binary matrix `mat`, return the distance of the nearest 0 for each cell. The distance between two adjacent cells is 1.

```java
public int[][] updateMatrix(int[][] mat) {
    int m = mat.length, n = mat[0].length;
    int[][] dist = new int[m][n];
    Queue<int[]> q = new LinkedList<>();
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (mat[i][j] == 0) {
                dist[i][j] = 0;
                q.add(new int[]{i, j});
            } else {
                dist[i][j] = Integer.MAX_VALUE;
            }
        }
    }
    int[][] dirs = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};
    while (!q.isEmpty()) {
        int[] cell = q.poll();
        int r = cell[0], c = cell[1];
        for (int[] d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n && dist[nr][nc] > dist[r][c] + 1) {
                dist[nr][nc] = dist[r][c] + 1;
                q.add(new int[]{nr, nc});
            }
        }
    }
    return dist;
}
```

**Example 1:**
**Input:** `mat = [[0,0,0],[0,1,0],[0,0,0]]`
**Output:** `[[0,0,0],[0,1,0],[0,0,0]]`

**Example 2:**
**Input:** `mat = [[0,0,0],[0,1,0],[1,1,1]]`
**Output:** `[[0,0,0],[0,1,0],[1,2,1]]`

---

#### 417. Pacific Atlantic Water Flow
**Link:** [https://leetcode.com/problems/pacific-atlantic-water-flow/](https://leetcode.com/problems/pacific-atlantic-water-flow/)  
**Problem:** There is an `m x n` rectangular island that borders both the Pacific Ocean and Atlantic Ocean. The Pacific Ocean touches the island's left and top edges, and the Atlantic Ocean touches the island's right and bottom edges. Water can flow to a neighboring cell (north, south, east, west) if the neighboring cell's height is less than or equal to the current cell's height. Return a list of grid coordinates `result` where `result[i] = [ri, ci]` denotes that rain water can flow from cell `(ri, ci)` to both the Pacific and Atlantic oceans.

```java
public List<List<Integer>> pacificAtlantic(int[][] heights) {
    int m = heights.length, n = heights[0].length;
    boolean[][] pac = new boolean[m][n], atl = new boolean[m][n];
    Queue<int[]> pq = new LinkedList<>(), aq = new LinkedList<>();
    for (int i = 0; i < m; i++) {
        pq.add(new int[]{i, 0}); pac[i][0] = true;
        aq.add(new int[]{i, n - 1}); atl[i][n - 1] = true;
    }
    for (int j = 0; j < n; j++) {
        pq.add(new int[]{0, j}); pac[0][j] = true;
        aq.add(new int[]{m - 1, j}); atl[m - 1][j] = true;
    }
    int[][] dirs = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};
    bfs(pq, pac, heights, dirs, m, n);
    bfs(aq, atl, heights, dirs, m, n);
    List<List<Integer>> res = new ArrayList<>();
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (pac[i][j] && atl[i][j]) res.add(Arrays.asList(i, j));
        }
    }
    return res;
}

private void bfs(Queue<int[]> q, boolean[][] visited, int[][] heights, int[][] dirs, int m, int n) {
    while (!q.isEmpty()) {
        int[] cell = q.poll();
        int r = cell[0], c = cell[1];
        for (int[] d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n && !visited[nr][nc] && heights[nr][nc] >= heights[r][c]) {
                visited[nr][nc] = true;
                q.add(new int[]{nr, nc});
            }
        }
    }
}
```

**Example 1:**
**Input:** `heights = [[1,2,2,3,5],[3,2,3,4,4],[2,4,5,3,1],[6,7,1,4,5],[5,1,1,2,4]]`
**Output:** `[[0,4],[1,3],[1,4],[2,2],[3,0],[3,1],[4,0]]`

**Example 2:**
**Input:** `heights = [[1]]`
**Output:** `[[0,0]]`

---

## 16. BELLMAN-FORD

---

#### 787. Cheapest Flights Within K Stops
**Link:** [https://leetcode.com/problems/cheapest-flights-within-k-stops/](https://leetcode.com/problems/cheapest-flights-within-k-stops/)  
**Problem:** There are `n` cities connected by some number of flights. You are given an array `flights` where `flights[i] = [fromi, toi, pricei]`. You are also given three integers `src`, `dst`, and `k`. Return the cheapest price from `src` to `dst` with at most `k` stops. If there is no such route, return -1.

```java
public int findCheapestPrice(int n, int[][] flights, int src, int dst, int k) {
    int[] prices = new int[n];
    Arrays.fill(prices, Integer.MAX_VALUE);
    prices[src] = 0;
    for (int i = 0; i <= k; i++) {
        int[] tmp = Arrays.copyOf(prices, n);
        for (int[] f : flights) {
            int u = f[0], v = f[1], w = f[2];
            if (prices[u] != Integer.MAX_VALUE && prices[u] + w < tmp[v]) {
                tmp[v] = prices[u] + w;
            }
        }
        prices = tmp;
    }
    return prices[dst] == Integer.MAX_VALUE ? -1 : prices[dst];
}
```

**Example 1:**
**Input:** `n = 4, flights = [[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]], src = 0, dst = 3, k = 1`
**Output:** `700`

**Example 2:**
**Input:** `n = 3, flights = [[0,1,100],[1,2,100],[0,2,500]], src = 0, dst = 2, k = 1`
**Output:** `200`

**Example 3:**
**Input:** `n = 3, flights = [[0,1,100],[1,2,100],[0,2,500]], src = 0, dst = 2, k = 0`
**Output:** `500`

---

## 17. MINIMUM SPANNING TREE

---

#### Kruskal's MST (classic template)
**Link:** [https://leetcode.com/problems/min-cost-to-connect-all-points/](https://leetcode.com/problems/min-cost-to-connect-all-points/)  
**Problem:** You are given an array `points` representing integer coordinates of some points on a 2D-plane, where `points[i] = [xi, yi]`. The cost of connecting two points is the Manhattan distance between them. Return the minimum cost to make all points connected.

```java
public int minCostConnectPoints(int[][] points) {
    int n = points.length;
    int[] parent = new int[n];
    for (int i = 0; i < n; i++) parent[i] = i;
    List<int[]> edges = new ArrayList<>();
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            int dist = Math.abs(points[i][0] - points[j][0]) + Math.abs(points[i][1] - points[j][1]);
            edges.add(new int[]{dist, i, j});
        }
    }
    edges.sort((a, b) -> Integer.compare(a[0], b[0]));
    int res = 0, cnt = 0;
    for (int[] e : edges) {
        int d = e[0], u = e[1], v = e[2];
        int pu = find(parent, u), pv = find(parent, v);
        if (pu != pv) {
            parent[pu] = pv;
            res += d;
            cnt++;
        }
        if (cnt == n - 1) break;
    }
    return res;
}

private int find(int[] parent, int x) {
    return parent[x] == x ? x : (parent[x] = find(parent, parent[x]));
}
```

**Example 1:**
**Input:** `points = [[0,0],[2,2],[3,10],[5,2],[7,0]]`
**Output:** `20`

**Example 2:**
**Input:** `points = [[3,12],[-2,5],[-4,1]]`
**Output:** `18`

---

## 18. DP + BITMASK

---

#### 847. Shortest Path Visiting All Nodes
**Link:** [https://leetcode.com/problems/shortest-path-visiting-all-nodes/](https://leetcode.com/problems/shortest-path-visiting-all-nodes/)  
**Problem:** You have an undirected, connected graph of `n` nodes labeled from 0 to `n - 1`. Given an array `graph` where `graph[i]` is a list of all the nodes connected with node `i` by an edge, return the length of the shortest path that visits every node. You may start and stop at any node, you may revisit nodes multiple times, and you can reuse edges.

```java
public int shortestPathLength(int[][] graph) {
    int n = graph.length, full = (1 << n) - 1;
    Queue<int[]> q = new LinkedList<>();
    boolean[][] visited = new boolean[n][1 << n];
    for (int i = 0; i < n; i++) {
        q.add(new int[]{i, 1 << i, 0});
        visited[i][1 << i] = true;
    }
    while (!q.isEmpty()) {
        int[] cur = q.poll();
        int node = cur[0], mask = cur[1], dist = cur[2];
        if (mask == full) return dist;
        for (int nb : graph[node]) {
            int newMask = mask | (1 << nb);
            if (!visited[nb][newMask]) {
                visited[nb][newMask] = true;
                q.add(new int[]{nb, newMask, dist + 1});
            }
        }
    }
    return -1;
}
```

**Example 1:**
**Input:** `graph = [[1,2,3],[0],[0],[0]]`
**Output:** `4`
**Explanation:** One possible path is [1,0,2,0,3]

**Example 2:**
**Input:** `graph = [[1],[0,2,4],[1,3,4],[2],[1,2]]`
**Output:** `4`
**Explanation:** One possible path is [0,1,4,2,3]

---

## 19. FLOYD'S CYCLE DETECTION (Standalone)

---

#### 287. Find the Duplicate Number (Floyd's)
**Link:** [https://leetcode.com/problems/find-the-duplicate-number/](https://leetcode.com/problems/find-the-duplicate-number/)  
**Problem:** Given an array of integers `nums` containing `n + 1` integers where each integer is in the range `[1, n]`, there is only one repeated number — find it using Floyd's cycle detection without modifying the array.

```java
// Already covered above under Cyclic Sort section — Floyd's variant:
public int findDuplicate(int[] nums) {
    int slow = nums[0], fast = nums[0];
    do {
        slow = nums[slow];
        fast = nums[nums[fast]];
    } while (slow != fast);
    slow = nums[0];
    while (slow != fast) {
        slow = nums[slow];
        fast = nums[fast];
    }
    return slow;
}
```

**Example 1:**
**Input:** `nums = [1,3,4,2,2]`
**Output:** `2`

**Example 2:**
**Input:** `nums = [3,1,3,4,2]`
**Output:** `3`

**Example 3:**
**Input:** `nums = [3,3,3,3,3]`
**Output:** `3`

---
