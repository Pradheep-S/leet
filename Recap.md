# LeetCode / TUF Learning Pattern Analysis & Revision Guide

**Prepared:** 30 November 2026  
**Based on:** the 10 recent coding conversations (9–27 November 2026) and the public repository [Pradheep-S/leet](https://github.com/Pradheep-S/leet).

---

## 1. Executive summary

You have been practising a broad set of DSA problems, but most of the solutions reduce to a relatively small collection of reusable patterns. The important revision goal is therefore **recognising the pattern and remembering its invariant**, not memorising 87 separate code files.

The strongest pattern clusters in the repository are:

1. **Sliding window + frequency maps** — longest/shortest valid substring, at-most-K constraints, and exact subarray counts.
2. **Binary search** — ordinary search, boundaries, rotated arrays, and binary search on the answer.
3. **Two pointers** — sorted-array pair/triplet problems, merging, in-place compaction, and partitioning.
4. **Dynamic programming** — 1D state transitions, 0/1 subset sum, unbounded coin change, and 2D string DP.
5. **Greedy + intervals** — reachability, scheduling, sorting by end time, merging, and sweep-line counting.
6. **Hash maps / prefix sums** — complements, frequencies, repeated prefix sums, and consecutive-sequence detection.
7. **Recursion / backtracking** — choosing, exploring, undoing, and copying a current combination.
8. **Matrix and string traversal** — boundary simulation, in-place transformations, counters, and parsing.

Your most repeated learning difficulty is not a lack of coding ability. It is usually deciding **which state to maintain**, **when a pointer should move**, or **which condition makes a window/search range valid**. Once that central rule is clear, you generally follow the implementation well.

---

## 2. How you learn: observed pattern

### What works well for you

- You usually attempt the solution yourself and then share the code. This gives us something concrete to debug instead of starting with a memorised answer.
- You ask why a line exists (for example, why `r` moves every iteration, why `ds[:]` is used, or why the first matrix row and column can be markers). These are useful questions because they expose the invariant behind the code.
- You prefer beginner-friendly Python, small helper functions, and comments that explain the purpose of a line. Dense or overly abstract solutions are less useful for your revision.
- You are willing to compare a brute-force approach with an optimised one: nested loops to a hash map, sorting to a set, a recursive recurrence to DP, or an auxiliary-array matrix method to an in-place method.
- Your repository preserves code and intermediate learning notes. That is useful, provided the files are grouped by pattern and not treated as a collection of unrelated snippets.

### Where your reasoning most often needs a pause

| Recurring area | What has happened in practice | The habit to build |
|---|---|---|
| Pattern selection | Considering sorting + two pointers for general subset sum, or concatenation for the median problem | First ask whether the problem is about a **contiguous range**, a **pair/triplet**, or an **arbitrary subset**. Those lead to different techniques. |
| Pointer movement | Asking why the right pointer advances on every sliding-window iteration | State what `l` and `r` mean. Usually `r` introduces the next element; `l` removes elements when the maintained condition is violated. |
| State meaning | Confusing the farthest reachable index with the jump length; returning a running sum rather than the best sum | Name variables by meaning: `farthest`, `current_sum`, `best_sum`, `window_sum`, `answer`. |
| Boundaries | Median indexing, inclusive/exclusive bounds, and loops that stop one position too early | Write down the valid index range and test sizes 0/1/2 before submitting. |
| Recursion/backtracking | Asking why `res.append(ds)` is unsafe | A result must preserve the current path: append `ds[:]`, then undo a choice with `pop()`. |
| Constraint assumptions | Using a shrinking window for a sum problem without checking whether values can be negative | Sliding-window sum logic usually relies on non-negative values. With negatives, consider prefix sums + a hash map. |
| Complexity | Brute-force prime counting timing out | Estimate complexity against constraints before coding; a sieve is the standard direction for many-prime queries. |
| Python details | Integer division, recursion calls, mutation/return behaviour | Use `//` for integer indices/results, `self.method(...)` for recursive class calls, and remember that in-place methods such as `list.reverse()` return `None`. |

### Overall assessment

You are most comfortable when a problem resembles a pattern you have already seen. The next step is improving **independent pattern recognition**: before coding, say in one sentence what the state represents and why the selected technique is valid. This will help more than learning another large batch of unrelated problems.

---

## 3. Pattern revision guide

## A. Hash map, set, frequency counting, and prefix sums

**Recognition clues:** “find a pair”, “frequency”, “first/longest occurrence”, “repeated prefix sum”, “consecutive values”, or “count characters”.

### 1. Complement lookup — Two Sum

**Problem:** LC 1 — Two Sum.  
**Core idea:** For each number `x`, the required partner is `target - x`. Check whether that partner has already appeared in a dictionary; if not, store the current value and index.

```python
seen = {}
for i, num in enumerate(nums):
    need = target - num
    if need in seen:
        return [seen[need], i]
    seen[num] = i
```

**Why this is better than nested loops:** each lookup is average O(1), giving O(n) average time instead of O(n²). Store the current value *after* checking the complement so an element is not paired with itself.

### 2. Frequency map / set

**Repository problems:** LC 128 Longest Consecutive Sequence, LC 169 Majority Element, LC 229 Majority Element II, LC 451 Sort Characters By Frequency, TUF second-highest/frequency problems (repo entries 742/749), LC 138 Repeating and Missing Number.

- Frequency template: `freq[x] = freq.get(x, 0) + 1`.
- A set removes duplicates and supports fast membership checks.
- For LC 128, only begin counting from `x` when `x - 1` is absent. That prevents restarting from every element in a run.
- For LC 169, Boyer–Moore voting keeps one candidate and a balance count. For LC 229, there can be up to two values occurring more than `n/3`; the repository version uses a frequency dictionary, which is simpler to understand.
- For LC 451, sort the `(character, frequency)` pairs by frequency. When frequencies tie, multiple outputs may be valid; do not assume one specific tie order unless the problem explicitly requires it.

### 3. Prefix sum + first occurrence

**Repository problems:** LC 766 Largest Subarray With Sum 0; TUF Longest Subarray With Sum K (file 178).

For a zero-sum range, if the same prefix sum appears at indices `j` and `i`, then the elements between them sum to zero. Store the **first** index of each prefix sum to maximise the length.

```python
first = {0: -1}
prefix = 0
best = 0
for i, x in enumerate(nums):
    prefix += x
    if prefix in first:
        best = max(best, i - first[prefix])
    else:
        first[prefix] = i
```

**Important distinction:** the repository's LC 178 sliding-window version assumes non-negative/positive values. If the array may contain negative values, shrinking when the sum becomes too large is not reliable; use prefix sums + a dictionary instead.

### 4. XOR for paired/repeating values

**Repository problem:** LC 138 Find the Repeating and Missing Number. The XOR technique separates the two unknown values by a differing bit. Revise the sequence carefully: XOR all array and expected values, isolate a set bit, partition into two groups, XOR within each group, then identify which candidate repeats by checking the input.

---

## B. Two pointers and in-place array operations

**Recognition clues:** sorted input, pair/triplet sum, merge two sorted sequences, remove/move elements in place, or maintain a left and right boundary.

### 1. Opposite-direction pointers on sorted input

**Problems:** LC 167 Two Sum II, LC 15 3Sum, LC 18 4Sum.

- Start `l` at the beginning and `r` at the end.
- If the sum is too small, move `l` right to increase it.
- If the sum is too large, move `r` left to decrease it.
- For 3Sum/4Sum, sort first, then skip duplicates at the fixed and moving pointers to avoid repeated triplets/quads.

**Key reason it works:** sorted order makes the sum monotonic as either pointer moves. This is why it is useful for pairs/triplets in a sorted array but is not a general answer for arbitrary subset sum.

### 2. Same-direction read/write pointers

**Problems:** LC 26 Remove Duplicates From Sorted Array, LC 283 Move Zeroes, LC 2149 Rearrange Array Elements by Sign, LC 75 Sort Colors.

- `read` scans each item.
- `write` marks the next destination for an item that should be kept/placed.
- For LC 26, compare the current read value with the last unique value at the write pointer. Move write only when a new value is found.
- For LC 283, move non-zero values forward, then fill the rest with zeroes (or swap using two pointers).
- For LC 75, your file includes counting sort and a commented Dutch National Flag approach. The latter uses `low`, `mid`, and `high`; after swapping a `2` with the high end, do **not** advance `mid`, because the swapped-in value has not been inspected yet.

### 3. Merge from the back

**Problem:** LC 88 Merge Sorted Array.

Use three indices: last valid element in `nums1`, last element in `nums2`, and last writable position in `nums1`. Compare from the end and fill backward so existing values are not overwritten. After one array is exhausted, copy any remaining values from `nums2`.

This is the clean O(m+n) in-place solution. Your earlier attempt needed care around which pointer moved and the leftover `nums2` case; the saved repository version has the correct back-to-front structure.

### 4. Reverse-based rotation / permutation

**Problems:** LC 189 Rotate Array, LC 31 Next Permutation, LC 48 Rotate Image (matrix-specific transformation).

- LC 189: `k %= n`; reverse the whole array, reverse the first `k`, then reverse the remainder.
- LC 31: find the first increasing pair from the right, swap the pivot with the smallest larger value to its right, then reverse the suffix. If no pivot exists, reverse the whole array.
- These problems are sequence transformations: write down the exact region being reversed before implementing.

---

## C. Sliding window

**Recognition clues:** contiguous subarray/substring, longest or shortest range, at most K distinct values, or a condition that can be repaired by moving the left edge.

### 1. Longest window without a repeated character

**Problem:** LC 3 Longest Substring Without Repeating Characters.

Keep the last index of each character. When a repeated character is inside the current window, move `l` to one position after its previous occurrence. Use `max(l, previous + 1)` in more general implementations so the left pointer never moves backward.

### 2. Longest window with a limit

**Problems:** LC 313 At Most K Distinct Characters, LC 904 Fruit Into Baskets, LC 1004 Max Consecutive Ones III, LC 424 Longest Repeating Character Replacement, LC 1838 Frequency of the Most Frequent Element.

Common structure:

```python
l = 0
for r in range(len(arr)):
    # Add arr[r] to the window state
    while window_is_invalid():
        # Remove arr[l] from the window state
        l += 1
    answer = max(answer, r - l + 1)
```

- LC 313 / LC 904: track frequencies; remove a key when its count becomes zero.
- LC 1004: track the number of zeroes; keep at most `k` zeroes.
- LC 424: the window can be made uniform if `window_length - highest_frequency <= k`.
- LC 1838: after sorting, treat `nums[r]` as the target value. The cost to raise every value in the window to it is `nums[r] * window_size - window_sum`. Shrink while that cost exceeds `k`.

**Pointer clarification:** `r` advances because each iteration introduces the next element. `l` advances only to remove elements that no longer fit the condition. The window is the inclusive range `[l, r]`; its length is `r - l + 1`.

**About `if` versus `while`:** your repository uses a one-step `if` shrink in some *maximum-length* windows (such as 313/904/1004). This can be a valid optimisation when the algorithm only needs the maximum length and updates the answer only for valid windows. For learning and for a reusable template, the `while invalid` form is usually easier to reason about. Do not copy the one-step variant into counting or minimum-window problems without proving it is valid there.

### 3. Minimum valid window

**Problem:** LC 76 Minimum Window Substring.

Track how many characters are still required. Expand `r` until all required characters are present. Then use a `while` loop to repeatedly record the current answer and remove characters from the left until the window becomes invalid. This is different from a longest-window problem: once the window is valid, shrinking it is exactly how we improve the minimum.

### 4. Count subarrays with exactly K

**Problems:** LC 930 Binary Subarrays With Sum, LC 992 Subarrays With K Different Integers, LC 1248 Count Number of Nice Subarrays.

The reusable identity is:

```python
exactly(k) = at_most(k) - at_most(k - 1)
```

Inside `at_most(k)`, after shrinking until the window is valid, add `r - l + 1`. This counts every valid subarray ending at `r`.

- LC 930: the window sum is bounded by `goal` (binary/non-negative values).
- LC 992: the number of distinct keys in the frequency map is bounded by `k`.
- LC 1248: count odd numbers in the window; “exactly K odd numbers” becomes the same at-most subtraction.
- LC 1358 Number of Substrings Containing All Three Characters: store the last-seen index of `a`, `b`, and `c`; once all have appeared, add `1 + min(last_seen)`.
- LC 1423 Maximum Points From Cards can be seen as taking `k` elements from the two ends, or equivalently minimising the middle window of length `n-k`.

---

## D. Binary search

**Recognition clues:** sorted input, answer lies in a range, or a yes/no feasibility test changes monotonically as a candidate answer increases.

### 1. Standard binary search and insertion boundaries

**Problems:** LC 704 Binary Search, LC 35 Search Insert Position, LC 34 Find First and Last Position, TUF Floor and Ceil (899).

```python
low, high = 0, len(nums) - 1
while low <= high:
    mid = (low + high) // 2
    if nums[mid] == target:
        return mid
    elif nums[mid] < target:
        low = mid + 1
    else:
        high = mid - 1
```

For lower bound, remember the best candidate and keep searching left when `nums[mid] >= target`. For upper bound, keep searching left when `nums[mid] > target`. LC 34 combines the two: first occurrence is lower bound; last occurrence is upper bound minus one.

### 2. Rotated arrays and special sorted patterns

**Problems:** LC 33 Search in Rotated Sorted Array, LC 81 Search in Rotated Sorted Array II, LC 153 Find Minimum in Rotated Sorted Array, LC 540 Single Element in a Sorted Array, LC 162 Find Peak Element, LC 1539 Kth Missing Positive Number.

- LC 33: at least one half is sorted. Detect it, then check whether the target lies within that half.
- LC 81: when left, middle, and right values are equal, duplicates hide the sorted half; shrink both ends by one.
- LC 540: use index parity and pair alignment to decide which half contains the single value.
- LC 162: compare `nums[mid]` with its neighbour to decide which slope contains a peak.

### 3. Binary search on the answer

**Problems:** LC 875 Koko Eating Bananas, LC 1011 Capacity To Ship Packages Within D Days, LC 1283 Smallest Divisor Given a Threshold, LC 1482 Minimum Days to Make Bouquets, TUF Nth Root (185), LC 69 Sqrt(x).

Pattern:

1. Define the minimum and maximum possible answer.
2. Write `possible(mid)` / `can(mid)` to test a candidate.
3. If `mid` is feasible and we need the minimum, save it and search left.
4. If it is not feasible, search right.

Examples:

- Koko: candidate is eating speed; sum `ceil(pile / speed)` hours.
- Shipping: candidate is capacity; greedily count how many days are needed.
- Smallest divisor: candidate is divisor; sum ceiling divisions.
- Bouquets: candidate is day; count consecutive flowers that have bloomed by that day.

**Mental shortcut:** do not binary-search the array merely because the problem contains numbers. Binary-search the *answer* when “can I do it with X?” is monotonic.

---

## E. Greedy and interval scheduling

**Recognition clues:** choose the locally best feasible option, maximise the number of non-overlapping activities, schedule by deadlines, or merge/count overlapping ranges.

### 1. Reachability / minimum jumps

**Problems:** LC 55 Jump Game, LC 45 Jump Game II.

- LC 55: maintain `farthest`, the furthest index reachable so far. If the current index is beyond it, return `False`; otherwise update with `max(farthest, i + nums[i])`.
- LC 45: maintain the current jump layer `[l, r]`, find the farthest point reachable from that layer, then advance to the next layer and increment jumps.

**Important correction from your earlier attempt:** the reachable position is `i + nums[i]`, not `nums[i]` alone. `maxInd` represents an index, not a jump length.

### 2. Activity selection / interval greedy

**Problems:** TUF N Meetings in One Room (133), LC 435 Non-overlapping Intervals, LC 56 Merge Intervals, LC 57 Insert Interval.

- For maximum non-overlapping activities, sort by **end time** and take the next interval whose start is at least the previous end (check the exact equality rule in the problem statement).
- For LC 435, the same earliest-ending greedy idea tells us which interval to keep; count the overlapping intervals to remove.
- For LC 56, sort by start time and merge into the last result interval whenever the next start is not after its end.
- For LC 57, split intervals into before, overlapping, and after the inserted interval.

### 3. Scheduling, assignment, and sweep line

**Problems:** TUF Job Sequencing (160), Fractional Knapsack (174), LC 455 Assign Cookies, LC 860 Lemonade Change, LC 135 Candy, LC 2406 Divide Intervals Into Minimum Number of Groups, LC 1762 Buildings With an Ocean View.

- Job sequencing: sort by profit descending; place each job in the latest available slot before its deadline.
- Fractional knapsack: sort by value/weight ratio; take whole items, then a fraction of the next item.
- Assign cookies: sort both lists and use two pointers to satisfy the least greedy child first.
- Lemonade Change: maintain available $5 and $10 notes; for a $20 bill, prefer one $10 + one $5 over three $5 notes.
- Candy: left-to-right and right-to-left passes; each child gets the maximum of the constraints imposed by both neighbours' directions.
- LC 2406: convert interval starts/ends into events and find the maximum running overlap. This is a sweep-line pattern.
- LC 1762: scan buildings from right to left, maintaining the tallest height seen so far.

---

## F. Dynamic programming and recursion/backtracking

**Recognition clues:** repeated subproblems, “number of ways”, minimum/maximum cost, choose/take-or-skip, subsequence, or multiple valid combinations.

### 1. 1D DP: previous states

**Problems:** LC 70 Climbing Stairs, LC 198 House Robber, LC 118 Pascal's Triangle, LC 152 Maximum Product Subarray, LC 53 Maximum Subarray (Kadane's algorithm).

- Climbing Stairs: `dp[i] = dp[i-1] + dp[i-2]`.
- House Robber: `dp[i] = max(dp[i-1], nums[i] + dp[i-2])` — skip or take.
- Pascal: each inner value is the sum of the two values above it.
- Maximum Product (LC 152): your saved implementation scans prefix products from the left and suffix products from the right, resetting a running product to 1 after a zero. The broader reason is that a zero splits the array into independent product segments, and a negative count can make the best product come from either direction. Another common DP formulation tracks both current maximum and current minimum because multiplying by a negative can swap their roles.
- Kadane: maintain a running sum and a separate best answer. Update the best **before** discarding a negative running sum.

**Vocabulary correction:** the saved LC 70 code uses a bottom-up `dp` array, which is **tabulation**, not memoization. Memoization is top-down recursion plus a cache. Also, the current file sets `dp[1]`; that is fine for LC 70's normal constraint `n >= 1`, but a reusable function that permits `n == 0` should handle it before accessing index 1.

### 2. 0/1 subset sum versus unbounded coin change

**Problems:** LC 416 Partition Equal Subset Sum, LC 322 Coin Change.

These two problems are both DP, but the loop direction expresses a crucial difference.

**LC 416 — use each array element at most once:**

- If total sum is odd, partitioning equally is impossible.
- Otherwise target is `total // 2`.
- `dp[s]` means “can we form sum `s` using the elements processed so far?”
- Iterate `s` **backward** so the current number is not reused in the same iteration.

```python
dp = [False] * (target + 1)
dp[0] = True
for num in nums:
    for s in range(target, num - 1, -1):
        dp[s] = dp[s] or dp[s - num]
return dp[target]
```

**LC 322 — a coin can be reused:**

- `dp[a]` is the minimum coins needed for amount `a`.
- Initialise all values to infinity except `dp[0] = 0`.
- For every amount, try every coin: `dp[a] = min(dp[a], dp[a-coin] + 1)`.
- If the final value is still infinity, return `-1`.

**Memory hook:** backward loop = 0/1 (use an item once); forward amount-building loop = unbounded/reusable choices in this formulation.

### 3. 2D DP: two strings / subsequences

**Problems:** LC 1143 Longest Common Subsequence, LC 516 Longest Palindromic Subsequence.

- `dp[i][j]` stores the answer for the first `i` characters of one string and first `j` of the other.
- If characters match: `1 + dp[i-1][j-1]`.
- If they do not: `max(dp[i-1][j], dp[i][j-1])`.
- For LC 516, reverse the string and find the LCS between the original and reversed strings. The resulting LCS length is the longest palindromic subsequence length.

### 4. Recursion and backtracking

**Problem:** LC 39 Combination Sum.

At each candidate, either take it or skip it:

- Take: stay at the same index because the value may be reused; reduce the remaining target.
- Skip: move to the next index.
- When the target is met, save a **copy** of the current path.
- After returning from the take branch, `pop()` the value to undo the choice.

```python
if target == 0:
    result.append(path[:])  # save this combination, not the mutable list itself
    return

path.append(candidates[i])
backtrack(i, target - candidates[i])  # reuse current value
path.pop()                           # undo the choice
backtrack(i + 1, target)             # skip current value
```

**Your recurring question:** why `res.append(ds[:])` rather than `res.append(ds)`? Because `ds` is one mutable list reused by every recursive branch. Appending it directly stores the same list reference; later `pop()` operations change what every saved entry appears to contain. `ds[:]` creates a snapshot.

---

## G. Matrix and traversal patterns

**Problems:** LC 73 Set Matrix Zeroes, LC 48 Rotate Image, LC 54 Spiral Matrix.

- LC 73: mark rows and columns that contain zero. The optimal version uses the first row and first column as marker storage, plus a separate boolean for whether the first column itself must become zero. Process the interior first, then apply the markers.
- LC 48: transpose the square matrix, then reverse each row to rotate clockwise by 90 degrees.
- LC 54: maintain four exclusive boundaries: `top`, `bottom`, `left`, `right`. Traverse top row, right column, bottom row, left column; move the corresponding boundary inward after each traversal. Re-check boundaries before traversing the reverse directions to avoid duplicates in a one-row or one-column remainder.

Your matrix learning progression was good: you first understood separate row/column marker arrays, then asked for the O(1)-extra-space first-row/first-column marker method.

---

## H. String, stack/counter, and parsing patterns

**Problems:** LC 8 String to Integer (atoi), LC 13 Roman to Integer, LC 14 Longest Common Prefix, LC 1021 Remove Outermost Parentheses, LC 205 Isomorphic Strings, LC 796 Rotate String, LC 5 Longest Palindromic Substring, LC 1781 Sum of Beauty of All Substrings, LC 678 Valid Parenthesis String.

- LC 1021: track parenthesis depth; an opening bracket is outermost when depth is zero before increasing, and a closing bracket is outermost when depth returns to zero.
- LC 205: maintain a one-to-one character mapping. A source character cannot map to two target characters, and two source characters cannot map to the same target character.
- LC 796: a string is a rotation if it is a substring of `s + s` (after checking equal lengths).
- LC 5: expand around each possible odd/even palindrome centre.
- LC 678: greedy lower/upper bounds track the possible range of unmatched opening parentheses; `*` can act as `(`, `)`, or empty.
- LC 8: parse whitespace, sign, digits, stop at the first non-digit, then clamp to the 32-bit signed range.
- LC 451 belongs to both strings and frequency maps: count first, sort by count, then rebuild.

**Recent string mistakes worth remembering:** when searching from the end for the largest odd-number substring (LC 1903), do not return an empty string merely because the last digit is even; keep moving left until an odd digit is found. For reversing a list/string, distinguish an in-place mutating method such as `.reverse()` (returns `None`) from the iterator-producing `reversed(...)`.

---

## 4. Recent 10 conversation sessions: what we practised and what to remember

| Session | Main work | Main learning point / correction |
|---|---|---|
| 27 Nov | Subset Sum, LC 416, 322, 1143, 516 | General subset sum is not a sorted two-pointer problem. We moved to DP; distinguished 0/1 subset sum from reusable coin change; built 2D LCS and reused it for palindromic subsequence. |
| 25 Nov | LC 39 Combination Sum, LC 70 Climbing Stairs | Take/skip recursion, staying on the same index when reuse is allowed, copying the current path with `ds[:]`, and converting a recurrence into bottom-up DP. |
| 23 Nov | Shortest Job First, LC 55 Can Jump | Greedy scheduling; corrected reachability to track `max(farthest, i + nums[i])`, not just the jump value. |
| 19 Nov | TUF K Distinct Characters | Sliding-window frequency map; why `r` advances on each iteration and why `l` moves only to restore/maintain the window rule. |
| 17 Nov | LC 162 Find Peak, LC 4 Median of Two Sorted Arrays | Binary-search direction from the slope; the submitted median attempt concatenated the arrays without sorting them, and its even-length middle indices were shifted. Concatenation alone does not preserve sorted order; first merge/sort for a simple correct solution, or use the optimal partition-based binary search. |
| 16 Nov | Count Occurrences in a Sorted Array | First/last occurrence from lower and upper bounds; count = `upper_bound - lower_bound`. |
| 13 Nov | LC 88 Merge Sorted Array | Three pointers from the end; avoid overwriting `nums1`, and copy leftover `nums2` elements. |
| 12 Nov | LC 73 Set Matrix Zeroes, Two Sum | First learn marker arrays, then reuse first row/column as markers for O(1) extra space; hashmap complement for Two Sum. |
| 11 Nov | Missing Number, union/intersection of sorted arrays, array movement | Arithmetic/XOR reasoning and two-pointer traversal of sorted arrays; use integer division `//` for integer answers. |
| 9 Nov | Palindrome, LC 1903, LC 14, LC 205 | Two-pointer/string scanning; continue scanning instead of returning too early; map consistency for isomorphic strings; common-prefix comparison. |

Other recent attempts worth revisiting: LC 7 Reverse Integer (32-bit overflow), LC 204 Count Primes (brute force/TLE versus Sieve of Eratosthenes), LC 53 Maximum Subarray (return the best-so-far value, not the final running sum), LC 1838 Max Frequency, LC 451 Frequency Sort, LC 26 Remove Duplicates, LC 31 Next Permutation, and LC 75 Sort Colors.

---

## 5. Common bug checklist before submitting

Use this as a final scan after writing any solution.

### Index and boundary checks

- Is the loop inclusive (`<=`) or exclusive (`<`)?
- Is the middle index `(low + high) // 2`?
- For an even-length median, are the two middle indices `n//2 - 1` and `n//2`?
- Have I tested empty input (if allowed), one element, two elements, and duplicates?
- In matrix traversal, can a final single row/column be visited twice?

### Pointer and window checks

- What exactly do `l` and `r` represent?
- Is the window `[l, r]`, making its length `r-l+1`?
- What value/frequency/sum is added when `r` moves?
- What exact state is removed when `l` moves?
- Does the problem ask for the longest, shortest, or number of windows? These use different update rules.
- Are negative numbers allowed? If yes, a simple sum-based shrinking window may fail.

### DP and recursion checks

- What does `dp[i]` or `dp[i][j]` mean in one sentence?
- What is the base case?
- Is the current item reusable? This affects loop direction.
- In backtracking, do I undo every choice with `pop()`?
- Am I saving a copy of the current list with `path[:]`?

### Python checks

- Use `//` when an integer result/index is required.
- In a class, recursive calls normally use `self.method(...)`.
- Method names are case-sensitive (`climbStairs` is not `climbstairs`).
- `list.reverse()` mutates and returns `None`; `reversed(list)` produces an iterator.
- Update the answer variable (`best`, `maxi`, `minlen`) separately from the running state (`total`, `window_sum`).

### Complexity checks

- Nested full scans often mean O(n²); can a set, map, prefix sum, or sort + two pointers reduce it?
- Sorting usually costs O(n log n); include it in the complexity.
- Binary search on an answer costs O(log range × feasibility-check cost).
- A 2D DP table commonly costs O(mn) time and O(mn) space.

---

## 6. A practical revision order

Instead of revising all 87 files one by one, revise by pattern and solve one representative problem from memory.

| Revision block | Revise these first | Then test yourself with |
|---|---|---|
| 1. Hash maps + prefix sums | LC 1, 128, 169, 766 | LC 178; explain why negatives change the approach |
| 2. Two pointers | LC 167, 26, 88 | LC 15; explain duplicate skipping |
| 3. Sliding window — longest | LC 3, 313, 1004, 1838 | LC 424 and LC 904 |
| 4. Sliding window — minimum/count | LC 76, 930, 992 | LC 1248; derive `atMost(k) - atMost(k-1)` |
| 5. Binary search | LC 704, 34, 33 | LC 875 or 1011; define `possible(mid)` before coding |
| 6. Greedy + intervals | LC 55, 45, 435, 56 | LC 2406; explain why sorting by end time is greedy |
| 7. DP + backtracking | LC 70, 416, 322, 39 | LC 1143, then LC 516 |
| 8. Matrix + strings | LC 73, 48, 54, 205 | LC 1021 and LC 5 |

### How to revise each problem

1. **Identify:** write the pattern name before looking at the solution.
2. **State:** explain what each variable represents (especially pointers and DP states).
3. **Predict:** trace a tiny example by hand, including one edge case.
4. **Code:** implement without looking at the repository.
5. **Verify:** compare against the saved code and record only the mistake you made.

A useful revision note for each problem should contain just four things: **pattern, invariant, one tricky edge case, complexity**. That is faster to review than rereading a full solution every time.

---

## 7. The most important mental models to retain

- **Two pointers:** move the pointer that makes the sorted condition move toward the target.
- **Sliding window:** expand right to include; move left to restore validity or improve the minimum; update according to whether the task asks for longest, shortest, or count.
- **Prefix sum:** equal prefix sums enclose a zero-sum subarray; store the first index for maximum length.
- **Binary search:** maintain a search range and discard the half that cannot contain the answer; for answer search, feasibility must be monotonic.
- **Greedy:** sort by the resource that makes the local choice safest (often end time, profit, or ratio), then preserve the invariant.
- **DP:** define the state, write the transition, set base cases, then choose iteration order.
- **Backtracking:** choose → recurse → undo; copy the path when recording a result.
- **Matrix traversal:** maintain boundaries and shrink them after each completed edge.

**Bottom line:** the next level for you is not learning more syntax. It is becoming consistent at explaining *why this pattern applies* and *what each variable means* before writing code. Your saved solutions already provide a strong base; revise the invariants and the edge cases, and the code will become much easier to reconstruct.

---


## 8. Repository problem index by pattern

This index is intentionally compact: use it to find a saved file when you remember the technique but not the problem number. Some problems naturally fit more than one category; they are listed under the main pattern used in the saved solution.

| Pattern | Saved files / problems |
|---|---|
| Hash maps, sets, frequency, prefix sums | LC 1 Two Sum; LC 128 Longest Consecutive Sequence; LC 138 Repeating and Missing Number; LC 169 Majority Element; LC 229 Majority Element II; LC 451 Sort Characters By Frequency; LC 766 Largest Subarray With Sum 0; TUF 742 Second Highest Occurring Element; TUF 749 Sum of Highest and Lowest Frequency; TUF 178 Longest Subarray With Sum K; LC 1781 Sum of Beauty of All Substrings |
| Two pointers / sorted arrays / in-place arrays | LC 15 3Sum; LC 18 4Sum; LC 26 Remove Duplicates; LC 75 Sort Colors; LC 88 Merge Sorted Array; LC 167 Two Sum II; LC 189 Rotate Array; LC 2149 Rearrange Array by Sign; LC 283 Move Zeroes; LC 31 Next Permutation; LC 455 Assign Cookies; LC 48 Rotate Image |
| Sliding window | LC 3 Longest Substring Without Repeating Characters; LC 76 Minimum Window Substring; LC 1004 Max Consecutive Ones III; LC 1248 Count Nice Subarrays; LC 1358 Substrings Containing All Three Characters; LC 1423 Maximum Points From Cards; LC 1838 Frequency of the Most Frequent Element; LC 313 At Most K Distinct Characters; LC 424 Longest Repeating Character Replacement; LC 904 Fruit Into Baskets; LC 930 Binary Subarrays With Sum; LC 992 Subarrays With K Different Integers; TUF 178 Longest Subarray With Sum K (non-negative values only) |
| Binary search in sorted/special arrays | LC 33 Search in Rotated Sorted Array; LC 34 First and Last Position; LC 35 Search Insert Position; LC 69 Sqrt(x); LC 704 Binary Search; LC 81 Search in Rotated Sorted Array II; LC 153 Find Minimum in Rotated Sorted Array; LC 1539 Kth Missing Positive; LC 162 Find Peak; LC 540 Single Element in Sorted Array; TUF 899 Floor and Ceil |
| Binary search on answer | LC 875 Koko Eating Bananas; LC 1011 Capacity to Ship Packages; LC 1283 Smallest Divisor; LC 1482 Minimum Days to Make Bouquets; TUF 185 Find Nth Root |
| Greedy / intervals / scheduling | LC 45 Jump Game II; LC 55 Jump Game; LC 56 Merge Intervals; LC 57 Insert Interval; LC 135 Candy; LC 2406 Divide Intervals Into Minimum Groups; LC 435 Non-overlapping Intervals; LC 678 Valid Parenthesis String; LC 860 Lemonade Change; LC 1762 Buildings With an Ocean View; TUF 133 N Meetings; TUF 160 Job Sequencing; TUF 174 Fractional Knapsack; LC 455 Assign Cookies |
| DP / recursion / backtracking | LC 39 Combination Sum; LC 53 Maximum Subarray; LC 70 Climbing Stairs; LC 118 Pascal's Triangle; LC 152 Maximum Product Subarray; LC 198 House Robber; TUF 321 Frog Jump; LC 322 Coin Change; LC 416 Partition Equal Subset Sum; TUF 714 Frog Jump With K Distances; LC 1143 Longest Common Subsequence; LC 516 Longest Palindromic Subsequence |
| Matrix traversal / transformation | LC 48 Rotate Image; LC 54 Spiral Matrix; LC 73 Set Matrix Zeroes |
| String / stack / parsing | LC 5 Longest Palindromic Substring; LC 8 String to Integer (atoi); LC 13 Roman to Integer; LC 14 Longest Common Prefix; LC 1021 Remove Outermost Parentheses; LC 205 Isomorphic Strings; LC 796 Rotate String; LC 678 Valid Parenthesis String |
| Sorting / divide and conquer | Merge Sort; LC 4 Median of Two Sorted Arrays (the problem's optimal technique is binary search on a partition; the simple merge/sort approach is a useful baseline) |


## Repository reference

Main repository: https://github.com/Pradheep-S/leet  
The repo contains the saved problem-wise Markdown/code files; this guide groups the solutions by technique for revision. The guide is based on reviewing the repository listing and representative solution files alongside the recent conversation history; it is not a claim that every file has been executed against every test case.
