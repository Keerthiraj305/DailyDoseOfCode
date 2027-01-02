# HackerRank practice · 2 January 2027

Python 3.8+ · Five interview exercises

Each example gives the function arguments and expected return value. For the final challenge, try explaining why the answer can be a day when production jumps past the target.

| Challenge | Task | Example |
| --- | --- | --- |
| [Sherlock and Squares](https://www.hackerrank.com/challenges/sherlock-and-squares/problem) | Count perfect squares in the inclusive positive range from a to b. | `16, 25 → 2` |
| [Gemstones](https://www.hackerrank.com/challenges/gem-stones/problem) | Count distinct lowercase letters present in every rock description. | `['aabb', 'ba', 'ac'] → 1` |
| [Cut the sticks](https://www.hackerrank.com/challenges/cut-the-sticks/problem) | Record the number of sticks before each round. Subtract the shortest length from every stick and discard those that reach zero. | `[3, 1, 3, 5] → [4, 3, 1]` |
| [Grid Challenge](https://www.hackerrank.com/challenges/grid-challenge/problem) | Rearrange letters within each row. Can every row and column be nondecreasing? | `['za', 'bc'] → 'NO'` |
| [Minimum Time Required](https://www.hackerrank.com/challenges/minimum-time-required/problem) | Machines work in parallel. Given days per item for each machine and an order size, find the first day the combined output reaches the goal. | `[3, 3], 3 → 6` |

<details>
<summary>Hints</summary>

1. **Sherlock and Squares** — Subtract the number of squares strictly below a from the count through b.
2. **Gemstones** — Repeated letters within one rock count only once.
3. **Cut the sticks** — Which original lengths disappear in the same round?
4. **Grid Challenge** — Sorting fixes the order of each row. Compare neighboring rows one column at a time.
5. **Minimum Time Required** — If a day is sufficient, what can you conclude about every later day?

</details>

<details>
<summary>Python solutions, explanations, complexity and tests</summary>

Save the code as `hackerrank_2027_01_02.py` and run `python3 hackerrank_2027_01_02.py`. All nine sample cases and 15 additional cases passed locally. No solutions were submitted to HackerRank for judging.

```python
"""HackerRank practice | 2 January 2027

Run python3 hackerrank_2027_01_02.py offline with Python 3.8 or newer.
Each test contains a function, arguments and the expected return value.
"""

from collections import Counter
from math import isqrt
from string import ascii_lowercase


# 1. Sherlock and Squares
# https://www.hackerrank.com/challenges/sherlock-and-squares/problem
def squares(a, b):
    """Count squares without scanning every number in the range.

    isqrt(x) counts positive square roots whose squares are at most x.
    Using a - 1 retains a when it is a square. Integer roots avoid rounding.
    O(1) time and space for the challenge's bounded integers.
    """
    return isqrt(b) - isqrt(a - 1)


# 2. Gemstones
# https://www.hackerrank.com/challenges/gem-stones/problem
def gemstones(arr):
    """Keep letters that have appeared in every rock processed so far.

    Intersection ignores duplicates. An empty intersection cannot recover.
    O(L) time for L total letters and O(1) space for a fixed alphabet.
    """
    common = set(ascii_lowercase)
    for rock in arr:
        common.intersection_update(rock)
        if not common:
            return 0
    return len(common)


# 3. Cut the sticks
# https://www.hackerrank.com/challenges/cut-the-sticks/problem
def cutTheSticks(arr):
    """Return the size of each round without simulating individual cuts.

    Every surviving stick loses the same amount, preserving length order.
    One group of equal original lengths disappears per round, shortest first.
    For n sticks and d distinct lengths, expected O(n + d log d) time
    and O(d) space including the output.
    """
    groups = Counter(arr)
    remaining = len(arr)
    rounds = []
    for length in sorted(groups):
        rounds.append(remaining)
        remaining -= groups[length]
    return rounds


# 4. Grid Challenge
# https://www.hackerrank.com/challenges/grid-challenge/problem
def gridChallenge(grid):
    """Check whether the sorted rows also give sorted columns.

    Each row has only one nondecreasing arrangement. A column inversion
    between consecutive rows therefore rules out every valid arrangement.
    Keep only two rows. O(n^2 log n) time and O(n) space for an n by n grid.
    """
    previous = None
    for row in grid:
        current = sorted(row)
        if previous is not None:
            if any(a > b for a, b in zip(previous, current)):
                return "NO"
        previous = current
    return "YES"


# 5. Minimum Time Required
# https://www.hackerrank.com/challenges/minimum-time-required/problem
def minTime(machines, goal):
    """Find the earliest day with enough completed items.

    In d days a machine with cycle length t finishes d // t items.
    Total output never decreases, and the fastest machine can finish
    alone by day U = min(machines) * goal. Binary search that range.
    Keep a successful midpoint because it might be the first valid day.
    O(n log(U + 1)) time and O(1) extra space for n machines.
    """
    low, high = 1, min(machines) * goal
    while low < high:
        day = (low + high) // 2
        if sum(day // t for t in machines) >= goal:
            high = day
        else:
            low = day + 1
    return low


# The problem description also uses the longer function name.
minimumTime = minTime


SAMPLES = [
    (squares, (3, 9), 2),
    (squares, (17, 24), 0),
    (gemstones, (["abcdde", "baccd", "eeabg"],), 2),
    (cutTheSticks, ([5, 4, 4, 2, 2, 8],), [6, 4, 2, 1]),
    (cutTheSticks, ([1, 2, 3, 4, 3, 3, 2, 1],), [8, 6, 4, 1]),
    (gridChallenge, (["ebacd", "fghij", "olmkn", "trpqs", "xywuv"],), "YES"),
    (minTime, ([2, 3], 5), 6),
    (minTime, ([1, 3, 4], 10), 7),
    (minTime, ([4, 5, 6], 12), 20),
]

EXTRA = [
    (squares, (16, 25), 2),  # Both endpoints count
    (squares, (1, 1), 1),
    (squares, (15, 15), 0),
    (gemstones, (["aabb", "ba", "ac"],), 1),
    (gemstones, (["aaa", "bbb"],), 0),
    (gemstones, (["aaaa", "aa", "a"],), 1),
    (cutTheSticks, ([3, 1, 3, 5],), [4, 3, 1]),
    (cutTheSticks, ([7, 7, 7],), [3]),  # All disappear together
    (cutTheSticks, ([4],), [1]),
    (gridChallenge, (["za", "bc"],), "NO"),  # Only column two fails
    (gridChallenge, (["ba", "ab"],), "YES"),
    (gridChallenge, (["z"],), "YES"),
    (minTime, ([3, 3], 3), 6),  # Output jumps from two to four
    (minimumTime, ([7, 11], 1), 7),
    (minTime, ([10**9], 10**9), 10**18),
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
