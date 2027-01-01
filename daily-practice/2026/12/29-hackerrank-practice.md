# HackerRank practice · 29 December 2026

Python 3 · Catch-up set published 1 January 2027

| Challenge | Task | Example |
| --- | --- | --- |
| [Counting Valleys](https://www.hackerrank.com/challenges/counting-valleys/problem) | Count excursions below sea level that finish at sea level. | `(4, "DUDU") → 2` |
| [Beautiful Triplets](https://www.hackerrank.com/challenges/beautiful-triplets/problem) | Count increasing index triples with successive gaps of d in a sorted list. | `(1, [1, 1, 2, 3, 3]) → 4` |
| [Marc's Cakewalk](https://www.hackerrank.com/challenges/marcs-cakewalk/problem) | Order cupcakes to minimize the sum of calories multiplied by successive powers of two. | `([4, 4],) → 12` |
| [Sherlock and the Valid String](https://www.hackerrank.com/challenges/sherlock-and-valid-string/problem) | Can all present letters have equal counts after at most one deletion? | `("aaabbbz",) → "YES"` |
| [Recursive Digit Sum](https://www.hackerrank.com/challenges/recursive-digit-sum/problem) | Repeat a numeric string k times, then sum digits repeatedly to one digit. | `("9", 100000) → 9` |

<details>
<summary>Hints</summary>

1. **Counting Valleys** — When is a valley complete?
2. **Beautiful Triplets** — Fix the middle value and count choices on both sides.
3. **Marc's Cakewalk** — Which calorie count should receive the smallest multiplier?
4. **Sherlock and the Valid String** — Count how many letters have each frequency.
5. **Recursive Digit Sum** — The first digit sum scales directly with k.

</details>

<details>
<summary>Python solutions, complexity and tests</summary>

Save as `hackerrank_2026_12_29.py` and run `python3 hackerrank_2026_12_29.py`. All 15 checks passed locally. No answers were submitted to HackerRank.

```python
"""HackerRank practice | 29 December 2026

Run python3 hackerrank_2026_12_29.py to check all five functions offline.
"""

from collections import Counter


# 1. Counting Valleys
# https://www.hackerrank.com/challenges/counting-valleys/problem
def countingValleys(steps, path):
    """Each uphill return to zero ends one valley. O(n) time, O(1) space."""
    level = count = 0
    for step in path:
        level += 1 if step == "U" else -1
        if step == "U" and level == 0:
            count += 1
    return count


# 2. Beautiful Triplets
# https://www.hackerrank.com/challenges/beautiful-triplets/problem
def beautifulTriplets(d, arr):
    """For positive d, sorting guarantees the three values occur in order.
    Multiply their frequencies to count all choices of duplicate indices.
    Expected O(n) time and O(u) space for u distinct values.
    """
    freq = Counter(arr)
    return sum(freq[x - d] * count * freq[x + d]
               for x, count in freq.items())


# 3. Marc's Cakewalk
# https://www.hackerrank.com/challenges/marcs-cakewalk/problem
def marcsCakewalk(calorie):
    """Swapping a larger calorie count earlier never increases the cost.
    Sort descending and double the multiplier at each step.
    O(n log n) time and O(n) space under the challenge bounds.
    """
    return sum(value << i for i, value in enumerate(sorted(calorie, reverse=True)))


# 4. Sherlock and the Valid String
# https://www.hackerrank.com/challenges/sherlock-and-valid-string/problem
def isValid(s):
    """Remove a singleton entirely or trim one letter that is one over.
    With more than two frequencies one deletion cannot equalize them.
    O(n) time and O(1) space for the fixed alphabet.
    """
    groups = Counter(Counter(s).values())
    if len(groups) == 1:
        return "YES"
    if len(groups) != 2:
        return "NO"
    low, high = sorted(groups)
    remove = low == 1 and groups[low] == 1
    trim = high == low + 1 and groups[high] == 1
    return "YES" if remove or trim else "NO"


# 5. Recursive Digit Sum
# https://www.hackerrank.com/challenges/recursive-digit-sum/problem
def superDigit(n, k):
    """Multiply one copy's digit sum by k to avoid constructing the copies.
    Repeated decimal sums shrink the result. O(len(n)) time and O(1)
    extra space with bounded k and machine-sized intermediate sums.
    """
    total = sum(map(int, n)) * k
    while total >= 10:
        total = sum(map(int, str(total)))
    return total


# Each case contains the function, arguments and expected return value.
CASES = [
    (countingValleys, (8, "UDDDUDUU"), 1),
    (countingValleys, (4, "DUDU"), 2),
    (countingValleys, (4, "UUDD"), 0),
    (beautifulTriplets, (3, [1, 2, 4, 5, 7, 8, 10]), 3),
    (beautifulTriplets, (1, [1, 1, 2, 3, 3]), 4),
    (beautifulTriplets, (2, [1, 2, 3]), 0),
    (marcsCakewalk, ([1, 3, 2],), 11),
    (marcsCakewalk, ([4, 4],), 12),
    (marcsCakewalk, ([7],), 7),
    (isValid, ("aabbcd",), "NO"),
    (isValid, ("aaabbbz",), "YES"),
    (isValid, ("aabbccc",), "YES"),
    (superDigit, ("148", 3), 3),
    (superDigit, ("9", 100000), 9),
    (superDigit, ("100", 1), 1),
]


def run_tests():
    for function, args, expected in CASES:
        result = function(*args)
        if result != expected:
            raise AssertionError(
                f"{function.__name__}{args} returned {result!r}, expected {expected!r}"
            )
    print(f"{len(CASES)} local checks passed")


if __name__ == "__main__":
    run_tests()
```

</details>
