# HackerRank practice · Day 9

28 December 2026 · Python 3

Try predicting each return value before opening the hints. For the last two problems, consider which earlier scores or starting points you can safely skip.

| Challenge | Task | Example |
| --- | --- | --- |
| [CamelCase](https://www.hackerrank.com/challenges/camelcase/problem) | Count words in a nonempty camelCase identifier that starts with a lowercase letter. | `'readCSV' → 4` |
| [Minimum Distances](https://www.hackerrank.com/challenges/minimum-distances/problem) | Return the smallest index gap between equal values, or −1 if every value is distinct. | `[4, 7, 8, 4, 4] → 1` |
| [Permuting Two Arrays](https://www.hackerrank.com/challenges/two-arrays/problem) | Reorder two equal-length lists so every aligned pair sums to at least k. Return YES if possible and NO otherwise. | `8, [1, 4], [4, 7] → YES` |
| [Climbing the Leaderboard](https://www.hackerrank.com/challenges/climbing-the-leaderboard/problem) | Return the dense rank of each new score. The board is in descending order, ties share a rank and player scores never decrease. | `[90, 90, 60], [50, 60, 95] → [3, 2, 1]` |
| [Truck Tour](https://www.hackerrank.com/challenges/truck-tour/problem) | Each stop gives fuel and a distance to the next stop. Starting empty and spending one unit per kilometre, find the earliest zero-based start that completes a lap. | `[[2, 4], [4, 1], [1, 2]] → 1` |

<details>
<summary>Hints</summary>

1. **CamelCase** — The first word has no uppercase marker. Count each capital after it, including consecutive ones.
2. **Minimum Distances** — Which earlier occurrence of the current value gives the smallest gap?
3. **Permuting Two Arrays** — Which partner gives the smallest number the best chance of reaching k?
4. **Climbing the Leaderboard** — Count distinct scores strictly above the player. Which ones can you stop checking after a tie?
5. **Truck Tour** — If the truck runs out on a segment, could a later start inside that segment have reached farther?

</details>

<details>
<summary>Python solutions, explanations, complexity and tests</summary>

Save the code as `hackerrank_day_09.py` and run `python3 hackerrank_day_09.py`. All 7 sample cases and 15 additional cases passed locally. No solutions were submitted to HackerRank for judging.

```python
"""HackerRank practice | Day 9 | 28 December 2026

Run python3 hackerrank_day_09.py to check all five solutions offline.
Each test specifies a function, its arguments and its expected return value.
"""


# 1. CamelCase
# https://www.hackerrank.com/challenges/camelcase/problem
def camelcase(s):
    """Count words in a valid nonempty camelCase identifier.

    The initial lowercase word contributes one. Every uppercase letter
    begins another word, even when it stands alone.
    O(n) time and O(1) extra space.
    """
    return 1 + sum(ch.isupper() for ch in s)


# 2. Minimum Distances
# https://www.hackerrank.com/challenges/minimum-distances/problem
def minimumDistances(a):
    """Find the shortest gap between equal values.

    Only the most recent index of each value can minimize the gap to
    its next occurrence. A gap of one is already optimal. The sentinel
    len(a) exceeds every possible gap, so it also detects no match.
    Expected O(n) time and O(d) space for d distinct values.
    """
    last = {}
    best = len(a)
    for i, value in enumerate(a):
        if value in last:
            best = min(best, i - last[value])
            if best == 1:
                return 1
        last[value] = i
    return best if best < len(a) else -1


# 3. Permuting Two Arrays
# https://www.hackerrank.com/challenges/two-arrays/problem
def twoArrays(k, A, B):
    """Decide whether every pair can reach the threshold.

    Match the smallest remaining A with the largest remaining B. If that
    fails, no partner can save this A. In any feasible matching we can
    exchange partners to make this pair, since the displaced A is at
    least as large and can use the smaller partner.
    O(n log n) time and O(n) extra space for sorted copies.
    """
    left = sorted(A)
    right = sorted(B, reverse=True)
    for x, y in zip(left, right):
        if x + y < k:
            return "NO"
    return "YES"


# 4. Climbing the Leaderboard
# https://www.hackerrank.com/challenges/climbing-the-leaderboard/problem
def climbingLeaderboard(ranked, player):
    """Return dense ranks for nondecreasing player scores.

    Collapse adjacent ties on the descending board. Start with every
    distinct score above the player and remove scores matched or beaten.
    They stay beaten as the player improves, so the pointer moves only
    one way. Rank equals one plus the number of scores still above.
    O(n + m) time, O(d) working space plus O(m) output for n board
    entries, d distinct scores and m player scores.
    """
    board = []
    for score in ranked:
        if not board or board[-1] != score:
            board.append(score)
    above = len(board)
    ranks = []
    for score in player:
        while above and board[above - 1] <= score:
            above -= 1
        ranks.append(above + 1)
    return ranks


# 5. Truck Tour
# https://www.hackerrank.com/challenges/truck-tour/problem
def truckTour(petrolpumps):
    """Find the first feasible start on a circular route.

    A negative tank rules out every start since the last reset. Each
    skipped prefix had nonnegative fuel, so dropping it cannot help.
    The final candidate follows the first lowest cumulative balance.
    If total fuel covers the lap, that minimum also makes the wrapped
    portion feasible. Return -1 defensively if total fuel falls short.
    O(n) time and O(1) extra space.
    """
    start = tank = total = 0
    for i, (fuel, distance) in enumerate(petrolpumps):
        delta = fuel - distance
        total += delta
        tank += delta
        if tank < 0:
            start = i + 1
            tank = 0
    return start if total >= 0 else -1


SAMPLES = [
    (camelcase, ("saveChangesInTheEditor",), 5),
    (minimumDistances, ([7, 1, 3, 4, 1, 7],), 3),
    (twoArrays, (10, [2, 1, 3], [7, 8, 9]), "YES"),
    (twoArrays, (5, [1, 2, 2, 1], [3, 3, 3, 4]), "NO"),
    (climbingLeaderboard, ([100, 100, 50, 40, 40, 20, 10], [5, 25, 50, 120]),
     [6, 4, 2, 1]),
    (climbingLeaderboard, ([100, 90, 90, 80, 75, 60], [50, 65, 77, 90, 102]),
     [6, 5, 4, 2, 1]),
    (truckTour, ([[1, 5], [10, 3], [3, 4]],), 1),
]

EXTRA = [
    (camelcase, ("readCSV",), 4),
    (camelcase, ("x",), 1),
    (camelcase, ("userIdX",), 3),
    (minimumDistances, ([4, 7, 8, 4, 4],), 1),
    (minimumDistances, ([2, 8, 9],), -1),
    (minimumDistances, ([8, 1, 2, 8, 3, 8],), 2),
    (twoArrays, (8, [1, 4], [4, 7]), "YES"),  # Exactly meets k
    (twoArrays, (6, [1, 9], [4, 4]), "NO"),  # Enough total, poor distribution
    (twoArrays, (3, [1], [2]), "YES"),
    (climbingLeaderboard, ([90, 90, 60], [50, 60, 95]), [3, 2, 1]),
    (climbingLeaderboard, ([7, 7, 7], [6, 7, 7, 8]), [2, 1, 1, 1]),
    (climbingLeaderboard, ([9, 5], [10, 11]), [1, 1]),
    (truckTour, ([[2, 4], [4, 1], [1, 2]],), 1),  # Exact fuel for a lap
    (truckTour, ([[2, 2], [3, 3]],), 0),  # Both starts work
    (truckTour, ([[1, 3], [2, 4], [6, 2]],), 2),
]


def run_tests():
    for label, cases in [("sample", SAMPLES), ("additional", EXTRA)]:
        for fn, args, expected in cases:
            result = fn(*args)
            if result != expected:
                raise AssertionError(
                    f"{fn.__name__}{args} returned {result!r}, expected {expected!r}"
                )
        print(f"{len(cases)} {label} cases passed")


if __name__ == "__main__":
    run_tests()
```

</details>
