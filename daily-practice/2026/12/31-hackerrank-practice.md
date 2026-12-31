# HackerRank practice · 31 December 2026

Python 3 · Five interview exercises

Try the first two problems together. Both rely on frequencies, but the first asks what to delete and the second asks what to keep. Each example gives the function arguments and expected return value.

| Challenge | Task | Example |
| --- | --- | --- |
| [Making Anagrams](https://www.hackerrank.com/challenges/making-anagrams/problem) | Delete the fewest letters across two lowercase strings so the leftovers can be rearranged to match. | `'abb', 'bcc' → 4` |
| [Picking Numbers](https://www.hackerrank.com/challenges/picking-numbers/problem) | Select as many entries as possible with no two values differing by more than one. Positions need not be consecutive. | `[3, 1, 3, 2, 5] → 3` |
| [Hackerland Radio Transmitters](https://www.hackerrank.com/challenges/hackerland-radio-transmitters/problem) | Install the fewest transmitters on houses so every house is within distance k of one. | `[1, 3, 5, 9], 2 → 2` |
| [Array Manipulation](https://www.hackerrank.com/challenges/crush/problem) | Start with n zeros. Each [a, b, k] adds k at every index from a through b, using one-based indexing. Return the final maximum. | `4, [[1, 3, 4], [3, 4, 2]] → 6` |
| [The Maximum Subarray](https://www.hackerrank.com/challenges/maxsubarray/problem) | Return the best nonempty contiguous sum and the best nonempty subsequence sum, in that order. | `[4, -6, 5, 2] → [7, 11]` |

<details>
<summary>Hints</summary>

1. **Making Anagrams** — For each letter, count the extra copies on either side.
2. **Picking Numbers** — Once you know the minimum selected value, which other value is allowed?
3. **Hackerland Radio Transmitters** — Which house reaches farthest right while still covering the first uncovered house?
4. **Array Manipulation** — Record where each increase starts and where its effect stops.
5. **The Maximum Subarray** — At each index, decide whether to restart the contiguous run. What if all entries are negative?

</details>

<details>
<summary>Python solutions, explanations, complexity and tests</summary>

Save the code as `hackerrank_2026_12_31.py` and run `python3 hackerrank_2026_12_31.py`. All nine sample cases and 15 additional cases passed locally. No solutions were submitted to HackerRank for judging.

```python
"""HackerRank practice | 31 December 2026

Run python3 hackerrank_2026_12_31.py for offline checks.
Each test row contains a function, its arguments and the expected return value.
"""

from collections import Counter


# 1. Making Anagrams
# https://www.hackerrank.com/challenges/making-anagrams/problem
def makingAnagrams(s1, s2):
    """Count deletions needed to equalize the two letter inventories.

    Subtract the second string's counts from the first. A positive balance
    means deleting from s1 and a negative one means deleting from s2.
    Each deletion fixes one excess copy, so the absolute balances sum to
    the minimum. O(len(s1) + len(s2)) time and O(1) space for 26 letters.
    """
    balance = Counter(s1)
    balance.subtract(s2)
    return sum(abs(delta) for delta in balance.values())


# 2. Picking Numbers
# https://www.hackerrank.com/challenges/picking-numbers/problem
def pickingNumbers(a):
    """Return the largest selection with a maximum gap of one.

    For minimum x, every chosen integer must be x or x + 1. All copies
    of both can coexist. Missing neighbors contribute zero.
    Expected O(n) time and O(d) extra space for d distinct values.
    """
    counts = Counter(a)
    return max(count + counts[x + 1] for x, count in counts.items())


# 3. Hackerland Radio Transmitters
# https://www.hackerrank.com/challenges/hackerland-radio-transmitters/problem
def hackerlandRadioTransmitters(x, k):
    """Count transmitters needed to cover all houses.

    Sort the positions. For the first uncovered house, pick the rightmost
    site still within range. Moving a feasible site there preserves coverage
    of this house and every later house the old site covered. Skip all
    houses covered by the new site and repeat.
    O(n log n) time and O(n) extra space for the sorted copy.
    """
    houses = sorted(x)
    i = installed = 0
    while i < len(houses):
        limit = houses[i] + k
        while i < len(houses) and houses[i] <= limit:
            i += 1
        reach = houses[i - 1] + k
        installed += 1
        while i < len(houses) and houses[i] <= reach:
            i += 1
    return installed


# 4. Array Manipulation
# https://www.hackerrank.com/challenges/crush/problem
def arrayManipulation(n, queries):
    """Find the peak after nonnegative additions to inclusive ranges.

    Each update starts at left and expires just after right. A running
    sum recovers the value at each index. Two spare slots allow one-based
    indexing and an expiration at n + 1 even for a full-array update.
    O(n + q) time for q updates and O(n) extra space.
    """
    delta = [0] * (n + 2)
    for left, right, amount in queries:
        delta[left] += amount
        delta[right + 1] -= amount
    current = peak = 0
    for i in range(1, n + 1):
        current += delta[i]
        peak = max(peak, current)
    return peak


# 5. The Maximum Subarray
# https://www.hackerrank.com/challenges/maxsubarray/problem
def maxSubarray(arr):
    """Return the best contiguous and unrestricted nonempty sums.

    A contiguous run ending here either starts here or extends the best
    run ending one step earlier. For the subsequence, take all positives.
    If there are none, the best contiguous sum is also the largest single
    element, which handles zero and all-negative inputs.
    O(n) time and O(1) extra space.
    """
    ending = best = arr[0]
    positives = max(0, arr[0])
    for i in range(1, len(arr)):
        value = arr[i]
        ending = max(value, ending + value)
        best = max(best, ending)
        positives += max(0, value)
    return [best, positives if positives else best]


SAMPLES = [
    (makingAnagrams, ("cde", "abc"), 4),
    (pickingNumbers, ([4, 6, 5, 3, 3, 1],), 3),
    (pickingNumbers, ([1, 2, 2, 3, 1, 2],), 5),
    (hackerlandRadioTransmitters, ([1, 2, 3, 4, 5], 1), 2),
    (hackerlandRadioTransmitters, ([7, 2, 4, 6, 5, 9, 12, 11], 2), 3),
    (arrayManipulation, (5, [[1, 2, 100], [2, 5, 100], [3, 4, 100]]), 200),
    (maxSubarray, ([1, 2, 3, 4],), [10, 10]),
    (maxSubarray, ([2, -1, 2, 3, 4, -5],), [10, 11]),
    (maxSubarray, ([-2, -3, -1, -4, -6],), [-1, -1]),
]

EXTRA = [
    (makingAnagrams, ("abb", "bcc"), 4),
    (makingAnagrams, ("listen", "silent"), 0),
    (makingAnagrams, ("aaaa", "a"), 3),
    (pickingNumbers, ([3, 1, 3, 2, 5],), 3),
    (pickingNumbers, ([7, 7, 7],), 3),
    (pickingNumbers, ([1, 2, 3, 2],), 3),  # Cannot include both 1 and 3
    (hackerlandRadioTransmitters, ([1, 3, 5, 9], 2), 2),
    (hackerlandRadioTransmitters, ([1, 5], 2), 2),  # No house at the midpoint
    (hackerlandRadioTransmitters, ([5, 1, 3], 2), 1),
    (arrayManipulation, (4, [[1, 3, 4], [3, 4, 2]]), 6),
    (arrayManipulation, (5, [[1, 5, 2], [5, 5, 7]]), 9),
    (arrayManipulation, (4, [[1, 2, 5], [3, 4, 8]]), 8),  # Disjoint ranges
    (maxSubarray, ([4, -6, 5, 2],), [7, 11]),
    (maxSubarray, ([-8],), [-8, -8]),
    (maxSubarray, ([-2, 0, -1],), [0, 0]),
]


def run_tests():
    for label, cases in [("sample", SAMPLES), ("additional", EXTRA)]:
        for fn, args, expected in cases:
            actual = fn(*args)
            if actual != expected:
                raise AssertionError(
                    f"{fn.__name__}{args} returned {actual!r}, expected {expected!r}"
                )
        print(f"{len(cases)} {label} cases passed")


if __name__ == "__main__":
    run_tests()
```

</details>
