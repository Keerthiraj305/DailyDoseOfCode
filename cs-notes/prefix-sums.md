# Answer range totals with prefix sums

A dashboard often requests totals for consecutive days. How can it answer each query in constant time after one pass?

<details>
<summary>Explanation and Python 3 example</summary>

Store a leading zero followed by cumulative totals. Subtract the total before the start from the total at the exclusive end. For a valid half-open range [i, j), equal endpoints give zero.

**Complexity** — O(n) preprocessing time and space, O(1) per query.

```python
from itertools import accumulate


def build_totals(values):
    return [0, *accumulate(values)]


def range_total(prefix, i, j):
    if not 0 <= i <= j < len(prefix):
        raise IndexError("Invalid range")
    return prefix[j] - prefix[i]


p = build_totals([4, -2, 8, 3])
assert range_total(p, 1, 3) == 6
assert range_total(p, 0, 4) == 13
assert range_total(p, 4, 4) == 0
```

</details>
