# Compute edit distance with two rows of memory

How many single-character insertions, deletions or substitutions transform one string into another? Each edit costs one.

<details>
<summary>Explanation and Python 3 example</summary>

Each cell compares prefixes. Its left neighbor covers insertion, the cell above covers deletion, and the diagonal covers matching or replacing the final character. Keep the shorter string across the columns to reduce memory.

**Complexity** — O((m + 1)(n + 1)) time and O(min(m, n) + 1) space.

```python
def distance(a, b):
    if len(a) < len(b):
        a, b = b, a
    prev = list(range(len(b) + 1))
    for i, x in enumerate(a, 1):
        row = [i]
        for j, y in enumerate(b, 1):
            row.append(min(row[-1] + 1, prev[j] + 1,
                           prev[j - 1] + (x != y)))
        prev = row
    return prev[-1]


assert distance("kitten", "sitting") == 3
assert distance("", "abc") == 3
assert distance("code", "code") == 0
```

</details>
