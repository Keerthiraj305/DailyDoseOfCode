# HackerRank practice · 1 January 2027

Python 3

| Challenge | Task | Example |
| --- | --- | --- |
| [The Hurdle Race](https://www.hackerrank.com/challenges/the-hurdle-race/problem) | Find the fewest one-unit boosts needed to clear every hurdle. | `(5, [5, 5]) → 0` |
| [String Construction](https://www.hackerrank.com/challenges/string-construction/problem) | Build a string by paying one per new character or copying any existing substring free. | `("abab",) → 2` |
| [Flatland Space Stations](https://www.hackerrank.com/challenges/flatland-space-stations/problem) | Find the largest distance from a city to its nearest station on a line numbered from zero. | `(8, [2]) → 5` |
| [Luck Balance](https://www.hackerrank.com/challenges/luck-balance/problem) | Maximize luck by losing at most k important events. Losses add luck and wins subtract it. | `(0, [[4, 1], [2, 0]]) → -2` |
| [Greedy Florist](https://www.hackerrank.com/challenges/greedy-florist/problem) | Minimize the total flower bill when each buyer’s multiplier starts at one and rises after every purchase. | `(2, [2, 5, 6]) → 15` |

<details>
<summary>Hints</summary>

1. **The Hurdle Race** — Only the tallest hurdle sets the required jump height.
2. **String Construction** — Even a single character can be copied.
3. **Flatland Space Stations** — Check both ends of the line and each gap midpoint.
4. **Luck Balance** — Which wins would cost the most luck?
5. **Greedy Florist** — How many purchases can share each multiplier?

</details>

<details>
<summary>Python solutions, complexity and tests</summary>

Save as `hackerrank_2027_01_01.py` and run `python3 hackerrank_2027_01_01.py`. All 15 checks passed locally. No answers were submitted to HackerRank.

```python
"""HackerRank practice | 1 January 2027

Run python3 hackerrank_2027_01_01.py to check all five functions offline.
"""


# 1. The Hurdle Race
# https://www.hackerrank.com/challenges/the-hurdle-race/problem
def hurdleRace(k, height):
    """Clamp the gap to zero when the jump is sufficient.
    O(n) time and O(1) extra space.
    """
    return max(0, max(height) - k)


# 2. String Construction
# https://www.hackerrank.com/challenges/string-construction/problem
def stringConstruction(s):
    """Each first occurrence costs one. Later copies are free.
    O(n) time and O(1) space for lowercase English letters.
    """
    return len(set(s))


# 3. Flatland Space Stations
# https://www.hackerrank.com/challenges/flatland-space-stations/problem
def flatlandSpaceStations(n, c):
    """Outside the stations, the farthest cities are endpoints. Between
    stations, the worst distance is half the gap rounded down.
    O(m log m) time and O(m) extra space for m stations.
    """
    sites = sorted(c)
    worst = max(sites[0], n - 1 - sites[-1])
    for i in range(1, len(sites)):
        worst = max(worst, (sites[i] - sites[i-1]) // 2)
    return worst


# 4. Luck Balance
# https://www.hackerrank.com/challenges/luck-balance/problem
def luckBalance(k, contests):
    """Start by losing every event. Flip the cheapest required important
    events to wins, subtracting twice each value to reverse its sign.
    O(n log n) time and O(n) extra space.
    """
    total = sum(v for v, _ in contests)
    important = sorted(v for v, flag in contests if flag)
    wins = max(0, len(important) - k)
    return total - 2 * sum(important[:wins])


# 5. Greedy Florist
# https://www.hackerrank.com/challenges/greedy-florist/problem
def getMinimumCost(k, c):
    """Give each friend one flower per round. Assign the largest prices
    to the cheapest rounds. Swapping any inverted pair cannot raise cost.
    O(n log n) time and O(n) extra space for the sorted prices.
    """
    return sum(price * (1 + i // k)
               for i, price in enumerate(sorted(c, reverse=True)))


# Each case contains the function, arguments and expected return value.
CASES = [
    (hurdleRace, (4, [1, 6, 3, 5, 2]), 2),
    (hurdleRace, (5, [5, 5]), 0),
    (hurdleRace, (9, [1, 2]), 0),
    (stringConstruction, ("abcd",), 4),
    (stringConstruction, ("abab",), 2),
    (stringConstruction, ("zzzzz",), 1),
    (flatlandSpaceStations, (5, [0, 4]), 2),
    (flatlandSpaceStations, (8, [2]), 5),
    (flatlandSpaceStations, (6, [5, 0]), 2),
    (luckBalance, (3, [[5, 1], [2, 1], [1, 1], [8, 1], [10, 0], [5, 0]]), 29),
    (luckBalance, (0, [[4, 1], [2, 0]]), -2),
    (luckBalance, (2, [[3, 0], [4, 1]]), 7),
    (getMinimumCost, (3, [2, 5, 6]), 13),
    (getMinimumCost, (2, [2, 5, 6]), 15),
    (getMinimumCost, (1, [3, 3, 3]), 18),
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
