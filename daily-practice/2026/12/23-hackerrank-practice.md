# HackerRank practice · Day 4

23 December 2026 · Python 3 · AI-generated practice

Try each public challenge before opening the hints. The examples show function inputs and expected return values.

| Challenge | Task | Example |
| --- | --- | --- |
| [Lonely Integer](https://www.hackerrank.com/challenges/lonely-integer/problem) | Find the single value left when every pair is removed. | `[8, 3, 0, 8, 3] → 0` |
| [Ice Cream Parlor](https://www.hackerrank.com/challenges/icecream-parlor/problem) | Spend the exact budget on two distinct flavors. Return their one-based positions in ascending order. | `10, [5, 7, 1, 3] → [2, 4]` |
| [Sherlock and Array](https://www.hackerrank.com/challenges/sherlock-and-array/problem) | Can you choose an element so that the sums on either side match? Exclude that element. | `[1, 2, 3, 3] → "YES"` |
| [Jesse and Cookies](https://www.hackerrank.com/challenges/jesse-and-cookies/problem) | Combine the two smallest values x ≤ y into x + 2y. Count mixes until all values reach the target, or return −1 if impossible. | `5, [2, 1] → 1` |
| [Max Array Sum](https://www.hackerrank.com/challenges/max-array-sum/problem) | Choose nonadjacent elements with the largest possible total. Choosing none is allowed. | `[6, 10, 6] → 12` |

<details>
<summary>Hints</summary>

1. Which bitwise operation cancels equal values even when they are far apart?
2. Look for the remaining price among flavors you have already passed.
3. Move one number at a time from the right sum to the left. When should you compare them?
4. Which data structure lets you repeatedly remove the smallest value and insert a new one?
5. Compare skipping the current element with taking it and skipping its neighbor.

</details>

<details>
<summary>Python solutions, explanations, complexity and 23 tests</summary>

Save the block as `hackerrank_day_04.py` and run `python3 hackerrank_day_04.py`. All 23 tests passed locally. No solutions were submitted to HackerRank for judging.

```python
"""HackerRank practice | Day 4 | 23 December 2026

Run locally with Python 3
    python3 hackerrank_day_04.py

Each solution returns the value expected by the linked challenge.
Try the sample inputs in PracticeTests before reading each function.
The tests run offline and do not submit code to HackerRank.
"""

import heapq
import unittest


# 1. Lonely Integer
# https://www.hackerrank.com/challenges/lonely-integer/problem
def lonelyinteger(a):
    """Find the sole unpaired value when every other value occurs twice.

    XOR cancels identical values regardless of order. Starting at zero
    also handles an unpaired zero without a special case.
    Time O(n), extra space O(1) for the challenge's bounded integers.
    """
    unpaired = 0
    for value in a:
        unpaired ^= value
    return unpaired


# 2. Ice Cream Parlor
# https://www.hackerrank.com/challenges/icecream-parlor/problem
def icecreamParlor(m, cost):
    """Return two increasing, one-based flavor indices spending exactly m.

    Look for the missing price among earlier flavors before storing this
    one. This lets two different flavors cost the same while preventing
    a single flavor from matching itself. The problem guarantees a pair.
    Expected time O(n), extra space O(n).
    """
    first_index = {}
    for index, price in enumerate(cost, start=1):
        needed = m - price
        if needed in first_index:
            return [first_index[needed], index]
        first_index.setdefault(price, index)
    raise ValueError("No two distinct flavors match the budget")


# 3. Sherlock and Array
# https://www.hackerrank.com/challenges/sherlock-and-array/problem
def balancedSums(arr):
    """Return YES if some index has equal sums strictly to either side.

    Remove the current value from the right before comparing the sums.
    Move it to the left only after the comparison. Both sides of a
    single-element array therefore sum to zero.
    Time O(n), extra space O(1).
    """
    left = 0
    right = sum(arr)
    for value in arr:
        right -= value
        if left == right:
            return "YES"
        left += value
    return "NO"


# 4. Jesse and Cookies
# https://www.hackerrank.com/challenges/jesse-and-cookies/problem
def cookies(k, A):
    """Count forced mixes until every cookie reaches sweetness k.

    A min-heap exposes the least sweet cookie. Pop twice to obtain the
    ingredients in order, then push the combined cookie back. If just
    one cookie remains below k with no partner, mixing is impossible.
    Worst-case time O(n log n), extra space O(n) to preserve the input.
    """
    heap = list(A)
    heapq.heapify(heap)
    mixes = 0
    while heap[0] < k:
        if len(heap) < 2:
            return -1
        least = heapq.heappop(heap)
        second = heapq.heappop(heap)
        heapq.heappush(heap, least + 2 * second)
        mixes += 1
    return mixes


# 5. Max Array Sum
# https://www.hackerrank.com/challenges/max-array-sum/problem
def maxSubsetSum(arr):
    """Maximize the sum of nonadjacent entries, allowing an empty subset.

    At each value, skip it and keep the previous best, or take it and
    add the best sum ending before its neighbor. Only two prefix results
    are needed. Starting both at zero handles all-negative input.
    Time O(n), extra space O(1).
    """
    two_back = previous = 0
    for value in arr:
        take = two_back + value
        two_back, previous = previous, max(previous, take)
    return previous


class PracticeTests(unittest.TestCase):
    # Official sample cases, expressed as function inputs and returns.
    def test_lonely_sample_0(self):
        self.assertEqual(lonelyinteger([1]), 1)

    def test_lonely_sample_1(self):
        self.assertEqual(lonelyinteger([1, 1, 2]), 2)

    def test_lonely_sample_2(self):
        self.assertEqual(lonelyinteger([0, 0, 1, 2, 1]), 2)

    def test_parlor_sample_first_pair(self):
        self.assertEqual(icecreamParlor(4, [1, 4, 5, 3, 2]), [1, 4])

    def test_parlor_sample_same_price(self):
        self.assertEqual(icecreamParlor(4, [2, 2, 4, 3]), [1, 2])

    def test_balance_sample_0a(self):
        self.assertEqual(balancedSums([1, 2, 3]), "NO")

    def test_balance_sample_0b(self):
        self.assertEqual(balancedSums([1, 2, 3, 3]), "YES")

    def test_balance_sample_1a(self):
        self.assertEqual(balancedSums([1, 1, 4, 1, 1]), "YES")

    def test_balance_sample_1b(self):
        self.assertEqual(balancedSums([2, 0, 0, 0]), "YES")

    def test_balance_sample_1c(self):
        self.assertEqual(balancedSums([0, 0, 2, 0]), "YES")

    def test_cookies_sample(self):
        self.assertEqual(cookies(7, [1, 2, 3, 9, 10, 12]), 2)

    def test_subset_sample_0(self):
        self.assertEqual(maxSubsetSum([3, 7, 4, 6, 5]), 13)

    def test_subset_sample_1(self):
        self.assertEqual(maxSubsetSum([2, 1, 5, 8, 4]), 11)

    def test_subset_sample_2(self):
        self.assertEqual(maxSubsetSum([3, 5, -7, 8, 10]), 15)

    # Additional edge cases.
    def test_lonely_zero(self):
        self.assertEqual(lonelyinteger([8, 3, 0, 8, 3]), 0)

    def test_parlor_cannot_reuse_half_budget_flavor(self):
        self.assertEqual(icecreamParlor(10, [5, 7, 1, 3]), [2, 4])

    def test_balance_singleton(self):
        self.assertEqual(balancedSums([42]), "YES")

    def test_balance_cannot_split_between_elements(self):
        self.assertEqual(balancedSums([4, 4]), "NO")

    def test_cookies_already_at_threshold(self):
        self.assertEqual(cookies(5, [5, 8]), 0)

    def test_cookies_last_mix_falls_short(self):
        self.assertEqual(cookies(6, [1, 2]), -1)

    def test_cookies_exact_after_mix(self):
        self.assertEqual(cookies(5, [2, 1]), 1)

    def test_subset_all_negative(self):
        self.assertEqual(maxSubsetSum([-4, -2, -7]), 0)

    def test_subset_skip_largest_to_take_both_neighbors(self):
        self.assertEqual(maxSubsetSum([6, 10, 6]), 12)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

</details>
