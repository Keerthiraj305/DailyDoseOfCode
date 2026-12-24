# Find the first matching position with binary search

Where should a new score go in an ascending list if it must precede equal scores?

<details>
<summary>Explanation and Python 3 example</summary>

Keep every smaller score to the left of lo. An equal midpoint can still have an earlier match, so move hi to that midpoint. The two bounds meet at the insertion index.

**Complexity** — O(log n) time and O(1) extra space.

```python
def lower_bound(scores, target):
    lo, hi = 0, len(scores)
    while lo < hi:
        mid = (lo + hi) // 2
        if scores[mid] < target:
            lo = mid + 1
        else:
            hi = mid
    return lo


assert lower_bound([1, 4, 4, 9], 4) == 1
assert lower_bound([], 7) == 0
assert lower_bound([2, 5], 8) == 2
```

</details>
