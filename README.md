# Two Pointers Pattern Explained: Opposite Direction, Sliding Window, Fast and Slow Pointers, and Why Two Sum II Hits O(n) in One Pass (With a Four-Way Complexity Comparison)

The two pointers pattern uses two index variables to scan an array, string, or linked list in a single pass, replacing the nested loop that would otherwise cost O(n²). For most problems it lands at O(n) time with O(1) extra space; if the input has to be sorted first, the overall cost becomes O(n log n), dominated by the sort.

This guide covers the four main variants, a full walkthrough of Two Sum II with all four solution approaches compared, the proof that the technique never misses a valid pair, and the specific situations where two pointers is the wrong tool.

> **Quick take before the details:** most people searching this topic need structured practice more than another explanation. AlgoMonster teaches interview prep by pattern (its template library covers roughly 48 of them) and offers a free plan you can try before paying anything. There is no monthly plan, so the real choice is Yearly vs Lifetime. The official special-offer page lists Pro Lifetime at **$170.10 one-time** with code **LEARNPATTERNS** (10% off).
> 👉 [Check AlgoMonster's free lessons and current plan prices](https://algo.monster/subscribe?fpr=li69)

## AlgoMonster plans at a glance

| Plan | Price & billing | What you get | Best for | Link |
| --- | --- | --- | --- | --- |
| Free | $0 | Sample lessons to test the teaching style | Deciding whether the text-and-template format works for you | [Try the free plan](https://algo.monster/subscribe?fpr=li69) |
| Pro – Yearly | $99 shown on the pricing page at 50% off (AlgoMonster's own blog has listed $119; prices move) | Full Pro content: Core Patterns, Company Question Banks, AI Coding Interviews, Low-Level Design, Foundation, LLM Fundamentals, Agentic Workflows, plus free updates | Preparing for interviews within the next year | [Start Pro Yearly](https://algo.monster/subscribe?fpr=li69) |
| Pro – Lifetime | $170.10 one-time with code LEARNPATTERNS | Same content as Yearly, one payment, free updates | Interview prep stretched over more than a year, or repeated job changes | [Get Pro Lifetime with LEARNPATTERNS](https://algo.monster/special-offer?fpr=li69) |

Two billing caveats worth knowing before any purchase. There is no monthly plan, so full access means paying for at least a year up front. And no published refund policy appeared on the Terms and Conditions page in the most recent third-party checks; users on AlgoMonster's own forum have reported that cancelling stops only the next billing period rather than refunding a charge already taken. If you pick Yearly, set a calendar reminder a week before renewal. Lifetime sidesteps the renewal issue entirely.

## What the two pointers pattern actually does

Instead of checking every pair with two nested loops, you maintain two indices and move them according to a comparison at each step. Each pointer advances at most n times, so the whole scan stays linear.

The two pointers can play different roles depending on the problem:

- Left and right boundaries of a range (pair-sum problems, container problems)
- A write pointer and a compare pointer (removing duplicates in place)
- One pointer per array (merging or comparing two sorted sequences)
- Two traversal speeds (cycle detection in linked lists)

That flexibility is why one pattern covers problems that look unrelated on the surface.

## The main variants

### Opposite direction (converging pointers)

One pointer starts at index 0, the other at the last index, and they move toward each other. This is the variant behind Two Sum II (LeetCode 167): given a sorted, non-decreasing array, return the 1-indexed positions of two numbers that sum to a target. Constraints: 2 ≤ length ≤ 30,000, values and target between −1000 and 1000, and the solution must use O(1) additional space.

The algorithm:

1. Set `left = 0` and `right = n − 1`.
2. Compute `sum = arr[left] + arr[right]`.
3. If `sum == target`, return both indices.
4. If `sum < target`, increment `left` to raise the sum.
5. If `sum > target`, decrement `right` to lower the sum.
6. Stop when `left >= right` with no match.

A concrete run: `arr = [-8, 1, 4, 6, 10, 45]`, target 16. Start with −8 + 45 = 37, too big, move `right`. Then −8 + 10 = 2, too small, move `left`. Then 1 + 10 = 11, move `left`. Then 4 + 10 = 14, move `left`. Then 6 + 10 = 16. Found the pair (6, 10).

The intuition that makes this work is **eliminating pairs in batches**. When the current two-end sum exceeds the target, every other pair ending at the right pointer also exceeds the target, because those pairs involve numbers even larger than the current left value. Moving `right` left discards an entire batch of candidate pairs in one step. The same logic applies in reverse when the sum falls short.

This depends on **monotonicity**: increasing `left` can only increase the sum, and decreasing `right` can only decrease it. Lose that property and you cannot decide which pointer to move.

### Why it never misses a valid pair

Say we increment `left` because `arr[left] + arr[right] < target`. Every element between `left` and `right` is at least as large as `arr[left]`... actually the relevant claim runs the other way. Pairing the current `arr[left]` with anything at or before the current `right` gives a sum no larger than what we just measured, so none of those pairs can hit the target. And everything after the current `right` was already ruled out earlier, at the moment we moved `right` left, when we confirmed no valid pair could include that position. The argument mirrors itself for decrementing `right`. No valid pair is ever skipped.

### Same direction (read/write partition)

Both pointers start at the beginning and move forward, usually at different rates. One pointer marks the boundary of the "clean" region; the other scans ahead. This handles Remove Duplicates from Sorted Array, Move Zeroes, and Sort Colors (the Dutch National Flag problem). Each pointer crosses the array at most once, giving O(n) time and O(1) space.

### Sliding window (a same-direction special case)

The two pointers maintain a dynamic range. In a **fixed window** of size k, you compute the answer for the first window, then slide: subtract the element leaving, add the element entering. For `arr = [5, 2, -1, 0, 3]` with k = 3, the first window sums to 6; sliding right gives 6 − 5 + 0 = 1, then 1 − 2 + 3 = 2, so the maximum stays 6. Each slide is O(1) instead of recomputing from scratch.

A **variable window** expands while a condition holds and contracts when it breaks. Classic problems: longest substring without repeating characters, smallest subarray with sum ≥ K, and minimum window covering all characters of another string.

### Fast and slow pointers

The slow pointer moves 1 step per iteration, the fast pointer 2. Floyd's cycle detection works because of relative speed: once both pointers are inside a cycle, the fast pointer gains exactly 1 step on the slow one per iteration. With a cycle length L, they collide within at most L iterations. If there is no cycle, the fast pointer simply reaches `null` first.

The standard interview follow-up asks for the cycle's entry node. After the two pointers meet, reset one to the head and advance both at 1 step per iteration. They meet again at the entry node.

### Fixed-offset pointers

A narrower same-direction case: advance one pointer n steps first, then move both together until the lead pointer hits the end. The trailing pointer now sits at the Nth node from the end.

## Four ways to solve Two Sum II, compared

Most articles show two of these. All four matter, because the O(1) extra space requirement in the problem statement eliminates one popular approach.

| Approach | Time | Extra space | Notes |
| --- | --- | --- | --- |
| Brute force, all pairs | O(n²) | O(1) | Ignores the sorted property entirely |
| Per-element + binary search for the complement | O(n log n) | O(1) | Uses sorted order to shrink the inner search to O(log n) |
| Hash map of seen complements | O(n) | O(n) | Correct, but the O(n) space violates this problem's constraint and wastes the fact that the array is sorted |
| Two pointers | O(n) | O(1) | Optimal here; exploits sortedness directly |

## When to reach for two pointers, and when not to

Five signals that the pattern fits:

1. A sorted array (or one you can sort) where you search for a pair or triplet
2. An in-place array modification with an O(1) extra space requirement
3. Palindrome or symmetry checks, which rely on positional mirroring rather than sorting
4. Merging or comparing two sorted sequences, one pointer per array
5. Subarray problems where growing the window moves the condition monotonically (the sliding window overlap)

Four situations where it fails:

- The array is unsorted and sorting would destroy the answer, for example when you must return original indices
- No monotonic relationship exists between pointer positions and the condition, so comparisons cannot tell you which pointer to move
- You need to enumerate every valid pair rather than confirm existence, which may still cost O(n²)
- The problem requires arbitrary combinations of non-contiguous elements

## Mistakes that fail real submissions

Reviewers of LeetCode 167 flag three recurring errors. Returning 0-indexed results when the problem demands 1-indexed. Using a hash map on an already sorted array, which passes correctness checks but burns O(n) space the problem forbids. And moving both pointers in the same direction, or moving the wrong one, which skips the valid pair or sends the loop into an infinite spin.

## How to practice the pattern efficiently

Two pointers and its variants show up across a recognizable problem set: palindrome checks, array reversal, Dutch National Flag, 3Sum, 4Sum, Container With Most Water, Trapping Rain Water, Move Zeroes, and Valid Palindrome on the pointer side; maximum sum in a k-size subarray, longest substring with at most two distinct integers, and minimum window substring on the window side. LeetCode hosts these (167, 15, 11, 42 among them) for free.

The hard part is not solving one problem cold, it's recognizing which variant applies in ten seconds and having a clean template ready. That's where a pattern-first curriculum pays off: AlgoMonster pairs a decision flowchart (problem → pattern) with a curated set of around 300 problems that teach the patterns, plus speedrun drills to verify a template actually stuck.

👉 [See AlgoMonster's templates library and curated problem set](https://algo.monster/special-offer?fpr=li69)

## Which plan makes sense

If your interviews are more than a year out, or you expect to interview repeatedly across job changes, Pro Lifetime at $170.10 with LEARNPATTERNS beats paying roughly $99–$119 per year. If you have a phone screen in four weeks, Yearly covers you, just confirm the renewal date before you buy. Either way, work the free lessons first to make sure the text-and-template format matches how you learn.

One last check at checkout: verify the price shown matches the figure on the page you clicked through from, since AlgoMonster runs seasonal promotions and its listed prices have moved during 2026.

👉 [Get Pro Lifetime at $170.10 with code LEARNPATTERNS](https://algo.monster/special-offer?fpr=li69)
