# HackerRank practice · Day 7

26 December 2026 · Python 3

Each example shows the function arguments and expected return value. For the two pair problems, pay attention to whether the answer counts index pairs or lists values.

| Challenge | Task | Example |
| --- | --- | --- |
| [Super Reduced String](https://www.hackerrank.com/challenges/reduced-string/problem) | Remove matching adjacent pairs until none remain. Return `Empty String` if everything cancels. | `'azxxzy' → 'ay'` |
| [Divisible Sum Pairs](https://www.hackerrank.com/challenges/divisible-sum-pairs/problem) | Count index pairs i < j whose values sum to a multiple of k. | `4, 4, [2, 2, 2, 1] → 3` |
| [Closest Numbers](https://www.hackerrank.com/challenges/closest-numbers/problem) | List all pairs of distinct input values with the smallest gap. Flatten the sorted pairs into one list. | `[8, 1, 6, 3] → [1, 3, 6, 8]` |
| [Dynamic Array](https://www.hackerrank.com/challenges/dynamic-array/problem) | Start with n empty lists and last = 0. For [type, x, y], choose list (x XOR last) mod n. Type 1 appends y. Type 2 reads index y mod list length, updates last and records it. | `1, [[1,0,5],[1,0,8],[2,0,3]] → [8]` |
| [The Coin Change Problem](https://www.hackerrank.com/challenges/coin-change/problem) | Count unordered ways to reach a target with unlimited copies of each distinct coin denomination. | `6, [2, 3, 4] → 3` |

<details>
<summary>Hints</summary>

1. **Super Reduced String** — After a deletion, which earlier letter becomes exposed?
2. **Divisible Sum Pairs** — For a value with remainder r, which earlier remainders complete a multiple of k?
3. **Closest Numbers** — Could a third distinct value lie strictly between the two closest values?
4. **Dynamic Array** — Keep the lists independent. Update last only after a read.
5. **The Coin Change Problem** — Process one denomination at a time. What should the count for an amount of zero be?

</details>

<details>
<summary>Python solutions, explanations, complexity and tests</summary>

Save the code as `hackerrank_day_07.py` and run `python3 hackerrank_day_07.py`. All 10 sample cases and 15 additional cases passed locally. No solutions were submitted to HackerRank for judging.

```python
"""HackerRank practice | Day 7 | 26 December 2026

Run python3 hackerrank_day_07.py to check all five functions offline.
Each test gives the function arguments and expected return value.
"""


# 1. Super Reduced String
# https://www.hackerrank.com/challenges/reduced-string/problem
def superReducedString(s):
    """Remove adjacent equal pairs, including pairs exposed by deletions.

    The stack holds the reduced prefix. Only its final letter can match
    the next input letter. Popping that match exposes the next candidate.
    Each letter enters and leaves at most once. O(n) time and O(n) space.
    """
    stack = []
    for ch in s:
        if stack and stack[-1] == ch:
            stack.pop()
        else:
            stack.append(ch)
    return "".join(stack) or "Empty String"


# 2. Divisible Sum Pairs
# https://www.hackerrank.com/challenges/divisible-sum-pairs/problem
def divisibleSumPairs(n, k, ar):
    """Count pairs of different indices whose values sum to a multiple of k.

    Look up the complementary remainder before counting the current value.
    This counts each pair at its later index and prevents self-pairing,
    even for a remainder of zero or k/2.
    O(n + k) time including initialization and O(k) extra space.
    """
    seen = [0] * k
    pairs = 0
    for value in ar:
        remainder = value % k
        pairs += seen[(-remainder) % k]
        seen[remainder] += 1
    return pairs


# 3. Closest Numbers
# https://www.hackerrank.com/challenges/closest-numbers/problem
def closestNumbers(arr):
    """Return a flat list of every closest pair in ascending order.

    In sorted order, any skipped value would give a smaller gap. Scan
    neighbors and discard earlier pairs whenever the best gap improves.
    O(n log n) time and O(n) space including the sorted copy and output.
    """
    values = sorted(arr)
    best = float("inf")
    result = []
    for i in range(1, len(values)):
        a, b = values[i - 1], values[i]
        gap = b - a
        if gap < best:
            best = gap
            result.clear()
        if gap == best:
            result.extend((a, b))
    return result


# 4. Dynamic Array
# https://www.hackerrank.com/challenges/dynamic-array/problem
def dynamicArray(n, queries):
    """Collect type 2 results in order. Each read affects later routing.

    Allocate separate lists and select one using XOR with the previous
    answer before processing each operation. Valid reads always select
    a nonempty list, so the index can wrap around its current length.
    O(n + q) total amortized time and O(n + q) space for q queries.
    """
    buckets = [[] for _ in range(n)]
    last = 0
    results = []
    for kind, x, y in queries:
        bucket = buckets[(x ^ last) % n]
        if kind == 1:
            bucket.append(y)
        else:
            last = bucket[y % len(bucket)]
            results.append(last)
    return results


# 5. The Coin Change Problem
# https://www.hackerrank.com/challenges/coin-change/problem
def getWays(n, c):
    """Count combinations of unlimited positive coins with distinct values.

    There is one way to form zero, using no coins. For each new coin,
    keep the old ways to make a total and add those using at least one
    copy. Ascending totals allow reuse. Processing coins on the outside
    counts each combination once regardless of payment order.
    O(n*m) time for m denominations and positive n, O(n) extra space.
    """
    ways = [1] + [0] * n
    for coin in c:
        for total in range(coin, n + 1):
            ways[total] += ways[total - coin]
    return ways[n]


NUMBERS = [-20, -3916237, -357920, -3620601, 7374819,
           -7330761, 30, 6246457, -6461594, 266854]

SAMPLES = [
    (superReducedString, ("aaabccddd",), "abd"),
    (superReducedString, ("aa",), "Empty String"),
    (superReducedString, ("baab",), "Empty String"),
    (divisibleSumPairs, (6, 3, [1, 3, 2, 6, 1, 2]), 5),
    (closestNumbers, (NUMBERS,), [-20, 30]),
    (closestNumbers, (NUMBERS + [-520, -470],), [-520, -470, -20, 30]),
    (closestNumbers, ([5, 4, 3, 2],), [2, 3, 3, 4, 4, 5]),
    (dynamicArray, (2, [[1, 0, 5], [1, 1, 7], [1, 0, 3],
                        [2, 1, 0], [2, 1, 1]]), [7, 3]),
    (getWays, (4, [1, 2, 3]), 4),
    (getWays, (10, [2, 5, 3, 6]), 5),
]

EXTRA = [
    (superReducedString, ("azxxzy",), "ay"),  # Two cascading deletions
    (superReducedString, ("q",), "q"),
    (superReducedString, ("abccba",), "Empty String"),
    (divisibleSumPairs, (4, 4, [2, 2, 2, 1]), 3),
    (divisibleSumPairs, (4, 1, [1, 2, 3, 4]), 6),  # All pairs
    (divisibleSumPairs, (3, 7, [1, 2, 3]), 0),
    (closestNumbers, ([8, 1, 6, 3],), [1, 3, 6, 8]),
    (closestNumbers, ([-9, -3, 5, 6],), [5, 6]),  # Best gap comes last
    (closestNumbers, ([2, -2],), [-2, 2]),
    (dynamicArray, (1, [[1, 0, 5], [1, 0, 8], [2, 0, 3]]), [8]),
    (dynamicArray, (2, [[1, 0, 3], [2, 0, 0], [1, 0, 9], [2, 0, 0]]),
     [3, 9]),  # The first read redirects the next write
    (dynamicArray, (3, [[1, 1, 4]]), []),
    (getWays, (6, [2, 3, 4]), 3),
    (getWays, (7, [2, 4]), 0),  # An odd total is unreachable
    (getWays, (12, [3]), 1),
]


def run_tests():
    for label, cases in [("sample", SAMPLES), ("additional", EXTRA)]:
        for fn, args, expected in cases:
            answer = fn(*args)
            if answer != expected:
                raise AssertionError(
                    f"{fn.__name__}{args} returned {answer!r}, expected {expected!r}"
                )
        print(f"{len(cases)} {label} cases passed")


if __name__ == "__main__":
    run_tests()
```

</details>
