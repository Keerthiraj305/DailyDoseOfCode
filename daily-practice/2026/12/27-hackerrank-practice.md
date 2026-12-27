# HackerRank practice · Day 8

27 December 2026 · Python 3

Try each example before opening the hints. Each row shows the function arguments and expected return value.

| Challenge | Task | Example |
| --- | --- | --- |
| [Pangrams](https://www.hackerrank.com/challenges/pangrams/problem) | Check whether the text covers all 26 English letters, ignoring case. | `'Quick quiz' → 'not pangram'` |
| [Migratory Birds](https://www.hackerrank.com/challenges/migratory-birds/problem) | Return the most frequent bird ID. Break ties in favor of the smaller ID. | `[5, 2, 5, 2, 1] → 2` |
| [Maximum Perimeter Triangle](https://www.hackerrank.com/challenges/maximum-perimeter-triangle/problem) | Choose three sticks forming a triangle of positive area with maximum perimeter. Return sorted sides or `[-1]`. Favor the longest maximum side, then the longest minimum side on ties. | `[2, 3, 4, 9] → [2, 3, 4]` |
| [Connected Cells in a Grid](https://www.hackerrank.com/challenges/connected-cell-in-a-grid/problem) | Find the largest group of ones connected by edges or corners. Return its cell count. | `[[1, 0], [0, 1]] → 2` |
| [Common Child](https://www.hackerrank.com/challenges/common-child/problem) | Find the longest sequence of letters you can keep in both strings by deleting characters without changing their order. Return its length. | `'ABCD', 'ACBD' → 3` |

<details>
<summary>Hints</summary>

1. **Pangrams** — Start with the letters still missing and cross them off as you scan.
2. **Migratory Birds** — What happens if you examine tied counts in ascending ID order?
3. **Maximum Perimeter Triangle** — For a fixed longest side, which two other sticks have the best chance of making a triangle?
4. **Connected Cells in a Grid** — Mark cells when you discover them so two neighbors cannot schedule the same cell twice.
5. **Common Child** — Think about two prefixes. If their last letters differ, one of those letters has to go.

</details>

<details>
<summary>Python solutions, explanations, complexity and tests</summary>

Save the code as `hackerrank_day_08.py` and run `python3 hackerrank_day_08.py`. All 12 sample cases and 15 additional cases passed locally. No solutions were submitted to HackerRank for judging.

For Connected Cells in a Grid, the sample's two columns disagree. The test uses the first row `1 1 0 0` from standard input, which matches the diagram and gives a largest region of 5.

```python
"""HackerRank practice | Day 8 | 27 December 2026

Run python3 hackerrank_day_08.py to test all five solutions offline.
Each test row holds a function, its arguments and the expected return value.
"""

from string import ascii_lowercase


# 1. Pangrams
# https://www.hackerrank.com/challenges/pangrams/problem
def pangrams(s):
    """Check for every English letter regardless of case.

    Discarding a repeated letter or a space leaves the missing set unchanged.
    The set never exceeds 26 letters. O(n) time and O(1) extra space.
    """
    missing = set(ascii_lowercase)
    for ch in s:
        missing.discard(ch.lower())
        if not missing:
            return "pangram"
    return "not pangram"


# 2. Migratory Birds
# https://www.hackerrank.com/challenges/migratory-birds/problem
def migratoryBirds(arr):
    """Return the smallest ID among the most common bird types.

    IDs range from 1 through 5. Scan the counts in that order and replace
    the winner only on a strict increase. This preserves the smaller ID
    on every tie. O(n) time and O(1) extra space.
    """
    counts = [0] * 6
    for bird in arr:
        counts[bird] += 1
    winner = 1
    for bird in range(2, 6):
        if counts[bird] > counts[winner]:
            winner = bird
    return winner


# 3. Maximum Perimeter Triangle
# https://www.hackerrank.com/challenges/maximum-perimeter-triangle/problem
def maximumPerimeterTriangle(sticks):
    """Find the largest perimeter possible with three positive lengths.

    Try the three longest remaining sticks. If the smaller two cannot
    span the longest, no other pair can, so discard that longest stick.
    The first valid triple is at least as large in each sorted position
    as every remaining alternative. Equal perimeters then imply equal sides.
    O(n log n) time and O(n) space for the sorted copy.
    """
    sizes = sorted(sticks)
    for end in range(len(sizes) - 1, 1, -1):
        a, b, c = sizes[end - 2], sizes[end - 1], sizes[end]
        if a + b > c:
            return [a, b, c]
    return [-1]


# 4. Connected Cells in a Grid
# https://www.hackerrank.com/challenges/connected-cell-in-a-grid/problem
def connectedCell(matrix):
    """Return the size of the largest eight-connected region of ones.

    Keep unvisited cells in a set. Each flood fill consumes one region.
    Removing neighbors when pushing them ensures each cell is counted
    exactly once and preserves the input grid. For R rows and C columns,
    expected time is O(R*C), with O(R*C) worst-case extra space.
    """
    unseen = {(r, c) for r, row in enumerate(matrix)
              for c, value in enumerate(row) if value == 1}
    largest = 0
    while unseen:
        stack = [unseen.pop()]
        area = 0
        while stack:
            r, c = stack.pop()
            area += 1
            for i in range(r - 1, r + 2):
                for j in range(c - 1, c + 2):
                    if (i, j) in unseen:
                        unseen.remove((i, j))
                        stack.append((i, j))
        largest = max(largest, area)
    return largest


# 5. Common Child
# https://www.hackerrank.com/challenges/common-child/problem
def commonChild(s1, s2):
    """Return the length of a longest common subsequence.

    Each row records the best lengths for prefixes of the shorter string.
    On a match, extend the previous diagonal. Otherwise keep the larger
    of the result above and the updated result to the left. Save the old
    value before overwriting it so the next diagonal stays available.
    O(m*n) time and O(min(m, n)) extra space for nonempty strings.
    """
    if len(s1) < len(s2):
        s1, s2 = s2, s1
    row = [0] * (len(s2) + 1)
    for x in s1:
        diagonal = 0
        for j, y in enumerate(s2, 1):
            above = row[j]
            if x == y:
                row[j] = diagonal + 1
            elif row[j - 1] > above:
                row[j] = row[j - 1]
            diagonal = above
    return row[-1]


# The grid follows the sample's STDIN column and region diagram.
SAMPLES = [
    (pangrams, ("We promptly judged antique ivory buckles for the next prize",),
     "pangram"),
    (pangrams, ("We promptly judged antique ivory buckles for the prize",),
     "not pangram"),
    (migratoryBirds, ([1, 4, 4, 4, 5, 3],), 4),
    (migratoryBirds, ([1, 2, 3, 4, 5, 4, 3, 2, 1, 3, 4],), 3),
    (maximumPerimeterTriangle, ([1, 1, 1, 3, 3],), [1, 3, 3]),
    (maximumPerimeterTriangle, ([1, 2, 3],), [-1]),
    (maximumPerimeterTriangle, ([1, 1, 1, 2, 3, 5],), [1, 1, 1]),
    (connectedCell, ([[1, 1, 0, 0], [0, 1, 1, 0],
                      [0, 0, 1, 0], [1, 0, 0, 0]],), 5),
    (commonChild, ("HARRY", "SALLY"), 2),
    (commonChild, ("AA", "BB"), 0),
    (commonChild, ("SHINCHAN", "NOHARAAA"), 3),
    (commonChild, ("ABCDEF", "FBDAMN"), 2),
]

EXTRA = [
    (pangrams, ("Quick quiz",), "not pangram"),
    (pangrams, (ascii_lowercase.upper(),), "pangram"),
    (pangrams, (ascii_lowercase[:-1] + " AAA",), "not pangram"),
    (migratoryBirds, ([5, 2, 5, 2, 1],), 2),  # Later, smaller ID wins
    (migratoryBirds, ([5, 5, 5, 5, 5],), 5),
    (migratoryBirds, ([5, 4, 3, 2, 1],), 1),
    (maximumPerimeterTriangle, ([2, 3, 4, 9],), [2, 3, 4]),
    (maximumPerimeterTriangle, ([4, 4, 8, 16],), [-1]),  # Zero area
    (maximumPerimeterTriangle, ([7, 7, 7, 7],), [7, 7, 7]),
    (connectedCell, ([[1, 0], [0, 1]],), 2),  # Diagonal contact
    (connectedCell, ([[0, 0], [0, 0]],), 0),
    (connectedCell, ([[1, 0, 1, 1], [1, 0, 1, 0]],), 3),
    (commonChild, ("ABCD", "ACBD"), 3),
    (commonChild, ("AAAA", "BAAB"), 2),  # Cannot reuse a position
    (commonChild, ("ABCD", "DCBA"), 1),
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
