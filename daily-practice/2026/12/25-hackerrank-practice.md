# HackerRank practice · Day 6

25 December 2026 · Python 3

Each example shows the function arguments followed by the expected return value. Try Maximum Element before Largest Rectangle to practice deciding what to store on a stack.

| Challenge | Task | Example |
| --- | --- | --- |
| [Repeated String](https://www.hackerrank.com/challenges/repeated-string/problem) | Count the letter a in the first n characters of a repeating string. | `'abac', 6 → 3` |
| [Missing Numbers](https://www.hackerrank.com/challenges/missing-numbers/problem) | Return each value with fewer copies in the first list than in the second, once in ascending order. | `[7, 5], [7, 7, 5, 6] → [6, 7]` |
| [Maximum Element](https://www.hackerrank.com/challenges/maximum-element/problem) | Process stack commands. Push with 1 x, pop with 2 and record the current maximum with 3. | `['1 8', '1 9', '3', '2', '3'] → [9, 8]` |
| [Max Min](https://www.hackerrank.com/challenges/angry-children/problem) | Pick k entries with the smallest possible difference between the largest and smallest selected values. | `3, [9, 2, 5, 8, 7] → 2` |
| [Largest Rectangle](https://www.hackerrank.com/challenges/largest-rectangle/problem) | Find the largest rectangle under consecutive unit-width bars. | `[2, 1, 5, 6, 2, 3] → 10` |

<details>
<summary>Hints</summary>

1. **Repeated String** — Split the length into complete copies and a leftover prefix.
2. **Missing Numbers** — A set loses duplicates. What would a count per value tell you?
3. **Maximum Element** — What information would let a pop restore the previous maximum immediately?
4. **Max Min** — In sorted order, can skipping an interior value improve the spread?
5. **Largest Rectangle** — When a shorter bar appears, which earlier heights can no longer extend right?

</details>

<details>
<summary>Python solutions, explanations, complexity and tests</summary>

Save the block as `hackerrank_day_06.py` and run `python3 hackerrank_day_06.py`. All eight sample cases and 16 additional cases passed locally. No solutions were submitted to HackerRank for judging.

```python
"""HackerRank practice | Day 6 | 25 December 2026

Run offline with python3 hackerrank_day_06.py
All five functions return their answers. The tests use only standard Python.
"""

from collections import Counter
from itertools import chain


# 1. Repeated String
# https://www.hackerrank.com/challenges/repeated-string/problem
def repeatedString(s, n):
    """Count lowercase a's without constructing the repeated string.

    Each full copy contributes the same count. The end argument to count
    limits the last scan to the leftover prefix without copying it.
    O(len(s)) time and O(1) extra space.
    """
    copies, tail = divmod(n, len(s))
    return copies * s.count("a") + s.count("a", 0, tail)


# 2. Missing Numbers
# https://www.hackerrank.com/challenges/missing-numbers/problem
def missingNumbers(arr, brr):
    """Return sorted distinct values whose counts dropped from brr to arr.

    Counter subtraction keeps positive differences. Sorting its keys gives
    one entry even when several copies of a value disappeared.
    For n and m input items, d distinct values and k output keys, expected
    time is O(n + m + k log k) and space is O(d).
    """
    shortages = Counter(brr) - Counter(arr)
    return sorted(shortages)


# 3. Maximum Element
# https://www.hackerrank.com/challenges/maximum-element/problem
def getMax(operations):
    """Return the maximum at each query in a valid stack command sequence.

    Only maxima are queried, so each entry stores the maximum at its depth.
    Even a smaller or equal push adds an entry. A pop then restores exactly
    the maximum at the previous depth.
    O(q) time and O(q) space for q commands with bounded integers.
    """
    peaks = []
    answers = []
    for command in operations:
        parts = command.split()
        if parts[0] == "1":
            value = int(parts[1])
            peaks.append(max(peaks[-1], value) if peaks else value)
        elif parts[0] == "2":
            peaks.pop()
        else:  # Command 3
            answers.append(peaks[-1])
    return answers


# 4. Max Min
# https://www.hackerrank.com/challenges/angry-children/problem
def maxMin(k, arr):
    """Minimize the range of a selection of k elements.

    Once the leftmost selected index in sorted order is fixed, the next
    k - 1 consecutive items give the smallest possible right endpoint.
    Check each start using only its two endpoints.
    O(n log n) time and O(n) extra space for the sorted copy.
    """
    values = sorted(arr)
    return min(values[i + k - 1] - values[i]
               for i in range(len(values) - k + 1))


# 5. Largest Rectangle
# https://www.hackerrank.com/challenges/largest-rectangle/problem
def largestRectangle(h):
    """Return the maximum area under consecutive unit-width bars.

    Keep increasing heights with their earliest possible starting indices.
    A shorter bar closes every taller rectangle immediately to its left.
    It can extend back to the earliest start of those popped heights.
    Equal heights share the earlier start. A final zero closes open bars.
    Each entry is pushed and popped at most once, so time and space are O(n).
    """
    stack = []
    best = 0
    for right, height in enumerate(chain(h, (0,))):
        start = right
        while stack and stack[-1][1] > height:
            start, old_height = stack.pop()
            best = max(best, old_height * (right - start))
        if height and (not stack or stack[-1][1] < height):
            stack.append((start, height))
    return best


# Each row holds the function, its arguments and the expected return value.
SAMPLES = [
    (repeatedString, ("aba", 10), 7),
    (repeatedString, ("a", 10**12), 10**12),
    (missingNumbers, ([203, 204, 205, 206, 207, 208, 203, 204, 205, 206],
                      [203, 204, 204, 205, 206, 207, 205, 208, 203, 206,
                       205, 206, 204]), [204, 205, 206]),
    (getMax, (["1 97", "2", "1 20", "2", "1 26", "1 20", "2", "3",
               "1 91", "3"],), [26, 91]),
    (maxMin, (3, [10, 100, 300, 200, 1000, 20, 30]), 20),
    (maxMin, (4, [1, 2, 3, 4, 10, 20, 30, 40, 100, 200]), 3),
    (maxMin, (2, [1, 2, 1, 2, 1]), 0),
    (largestRectangle, ([1, 2, 3, 4, 5],), 9),
]

EXTRA = [
    (repeatedString, ("abac", 6), 3),
    (repeatedString, ("baaa", 1), 0),  # Shorter than one copy
    (repeatedString, ("xyz", 10**12), 0),
    (missingNumbers, ([7, 5], [7, 7, 5, 6]), [6, 7]),
    (missingNumbers, ([4], [4, 4, 4]), [4]),  # One key for two missing copies
    (missingNumbers, ([2, 1], [1, 2]), []),
    (getMax, (["1 8", "1 9", "3", "2", "3"],), [9, 8]),
    (getMax, (["1 7", "1 7", "2", "3"],), [7]),  # Tied maximum
    (getMax, (["1 5", "1 2", "3", "2", "3"],), [5, 5]),
    (maxMin, (3, [9, 2, 5, 8, 7]), 2),
    (maxMin, (3, [9, 1, 2]), 8),  # Must take every item
    (maxMin, (2, [2, 90, 99, 100]), 1),
    (largestRectangle, ([2, 1, 5, 6, 2, 3],), 10),
    (largestRectangle, ([4, 4, 4],), 12),  # One plateau
    (largestRectangle, ([5, 4, 3, 2, 1],), 9),
    (largestRectangle, ([8],), 8),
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
