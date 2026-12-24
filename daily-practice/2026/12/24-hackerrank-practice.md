# HackerRank practice · Day 5

24 December 2026 · Python 3 · AI-generated practice

Try the public problems first. Each example shows the function arguments followed by the expected return value.

| Challenge | Task | Example |
| --- | --- | --- |
| [Alternating Characters](https://www.hackerrank.com/challenges/alternating-characters/problem) | Delete as few letters as possible so adjacent letters differ. | `'ABBBA' → 2` |
| [Two Strings](https://www.hackerrank.com/challenges/two-strings/problem) | Decide whether the strings share a nonempty substring. | `'kite', 'ink' → YES` |
| [Mark and Toys](https://www.hackerrank.com/challenges/mark-and-toys/problem) | Buy the most toys within a fixed budget, using each item once. | `[5, 2, 2], 4 → 2` |
| [Minimum Swaps 2](https://www.hackerrank.com/challenges/minimum-swaps-2/problem) | Sort a permutation of 1 through n using the fewest swaps of any two positions. | `[2, 1, 4, 3] → 2` |
| [Breadth First Search: Shortest Reach](https://www.hackerrank.com/challenges/bfsshortreach/problem) | Find undirected distances at six units per edge. List nodes in numerical order, omit the source and use −1 for unreachable nodes. | `4, 2, [[1, 2], [2, 3]], 2 → [6, 6, -1]` |

<details>
<summary>Hints for all five problems</summary>

1. How many letters can survive in each uninterrupted run?
2. Consider the shortest possible substring.
3. What is the cheapest possible collection of a given size?
4. Follow each value to its intended index until you return to the starting index.
5. Explore all nodes one step away before exploring nodes two steps away.

</details>

<details>
<summary>Python solutions, explanations, complexity and tests</summary>

Save the code as `hackerrank_day_05.py` and run `python3 hackerrank_day_05.py`. All 13 sample cases and 10 extra cases passed locally. HackerRank did not judge these solutions.

```python
"""HackerRank practice | Day 5 | 24 December 2026 | AI-generated practice

Run offline with python3 hackerrank_day_05.py
Each function returns the answer for one case. Tests use only the standard
library. Running this file never contacts HackerRank.
"""

from collections import deque
import unittest


# 1. Alternating Characters
# https://www.hackerrank.com/challenges/alternating-characters/problem
def alternatingCharacters(s):
    """Return the fewest deletions needed to alternate A and B.

    A run of length r can contribute at most one letter. Keeping one from
    each run works because consecutive runs differ. Each equal neighboring
    pair adds one to the r - 1 deletions for that run.
    Time O(n), extra space O(1).
    """
    return sum(s[i] == s[i - 1] for i in range(1, len(s)))


# 2. Two Strings
# https://www.hackerrank.com/challenges/two-strings/problem
def twoStrings(s1, s2):
    """Return YES for a shared nonempty substring and NO otherwise.

    Every common substring contains a shared character, and a single
    shared character is a valid substring. Store the first string's letters
    and stop at the first match in the second.
    Time O(len(s1) + len(s2)), extra space O(1) for 26 lowercase letters.
    """
    letters = set(s1)
    return "YES" if any(ch in letters for ch in s2) else "NO"


# 3. Mark and Toys
# https://www.hackerrank.com/challenges/mark-and-toys/problem
def maximumToys(prices, k):
    """Return the most items affordable with budget k.

    The cheapest t prices give the lowest cost for any t items. As soon
    as that prefix exceeds the budget, no selection of t items will fit.
    Time O(n log n), extra space O(n) for the sorted copy.
    """
    bought = 0
    for price in sorted(prices):
        if price > k:
            break
        k -= price
        bought += 1
    return bought


# 4. Minimum Swaps 2
# https://www.hackerrank.com/challenges/minimum-swaps-2/problem
def minimumSwaps(arr):
    """Count the minimum swaps needed to sort a permutation of 1 through n.

    Each index points to its value's destination. A cycle of length r
    needs r - 1 swaps to become r fixed points. A swap can increase the
    cycle count by at most one, and fixing one element at a time achieves
    this bound. Count each cycle once, including fixed points.
    Time O(n), extra space O(n) for visited flags.
    """
    seen = bytearray(len(arr))
    swaps = 0
    for start in range(len(arr)):
        if seen[start]:
            continue
        i = start
        length = 0
        while not seen[i]:
            seen[i] = 1
            length += 1
            i = arr[i] - 1
        swaps += length - 1
    return swaps


# 5. Breadth First Search: Shortest Reach
# https://www.hackerrank.com/challenges/bfsshortreach/problem
def bfs(n, m, edges, s):
    """Return distances in node order, skipping source s. Each edge costs 6.

    Build both directions of each of the m edges. The queue processes
    nodes in increasing hop count, so first discovery gives the shortest
    distance. Mark nodes when enqueuing to avoid repeats in cycles.
    Unvisited nodes keep -1. Time O(n + m), extra space O(n + m).
    """
    neighbors = [[] for _ in range(n + 1)]
    for u, v in edges:
        neighbors[u].append(v)
        neighbors[v].append(u)
    distance = [-1] * (n + 1)
    distance[s] = 0
    queue = deque([s])
    while queue:
        u = queue.popleft()
        for v in neighbors[u]:
            if distance[v] == -1:
                distance[v] = distance[u] + 6
                queue.append(v)
    return [distance[i] for i in range(1, n + 1) if i != s]


# Each row contains a function, its positional arguments and its expected return.
SAMPLES = [
    (alternatingCharacters, ("AAAA",), 3),
    (alternatingCharacters, ("BBBBB",), 4),
    (alternatingCharacters, ("ABABABAB",), 0),
    (alternatingCharacters, ("BABABA",), 0),
    (alternatingCharacters, ("AAABBB",), 4),
    (twoStrings, ("hello", "world"), "YES"),
    (twoStrings, ("hi", "world"), "NO"),
    (maximumToys, ([1, 12, 5, 111, 200, 1000, 10], 50), 4),
    (minimumSwaps, ([4, 3, 1, 2],), 3),
    (minimumSwaps, ([2, 3, 4, 1, 5],), 3),
    (minimumSwaps, ([1, 3, 5, 2, 4, 6, 7],), 3),
    (bfs, (4, 2, [[1, 2], [1, 3]], 1), [6, 6, -1]),
    (bfs, (3, 1, [[2, 3]], 2), [-1, 6]),
]

EDGE_CASES = [
    (alternatingCharacters, ("A",), 0),
    (alternatingCharacters, ("ABBBA",), 2),
    (twoStrings, ("kite", "ink"), "YES"),
    (twoStrings, ("aaaa", "bbbb"), "NO"),
    (maximumToys, ([5, 2, 2], 4), 2),  # Duplicate prices, exact budget
    (maximumToys, ([8, 9], 7), 0),
    (minimumSwaps, ([1, 2, 3],), 0),
    (minimumSwaps, ([2, 1, 4, 3],), 2),  # Independent cycles
    (bfs, (4, 2, [[1, 2], [2, 3]], 2), [6, 6, -1]),
    (bfs, (5, 4, [[2, 3], [3, 1], [1, 2], [4, 1]], 3), [6, 6, 12, -1]),
]


def run_tests():
    suite = unittest.TestSuite()
    for group, cases in [("sample", SAMPLES), ("edge", EDGE_CASES)]:
        for number, (fn, args, expected) in enumerate(cases, 1):
            def check(fn=fn, args=args, expected=expected):
                unittest.TestCase().assertEqual(fn(*args), expected)
            label = f"{fn.__name__} {group} {number}"
            suite.addTest(unittest.FunctionTestCase(check, description=label))
    return unittest.TextTestRunner(verbosity=2).run(suite)


if __name__ == "__main__":
    raise SystemExit(0 if run_tests().wasSuccessful() else 1)
```

</details>
