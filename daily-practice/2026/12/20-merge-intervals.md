# Merge overlapping recording sessions

20 December 2026 · Medium · Sorting and intervals · Python 3.9+

A studio records several microphones at once. Each microphone reports a list of time ranges in seconds. Given all the ranges in any order, return the fewest ranges that cover exactly the times when at least one microphone was recording.

Each pair `(start, end)` includes both endpoints. Merge ranges that share an endpoint. Return the result in increasing order of start time and leave the input unchanged. Raise `ValueError` if a range ends before it starts.

## Examples

| Input | Expected output |
| --- | --- |
| `[(15, 18), (2, 6), (8, 10), (1, 3)]` | `[(1, 6), (8, 10), (15, 18)]` |
| `[(1, 8), (2, 3), (8, 10)]` | `[(1, 10)]` |
| `[(1, 2), (3, 4)]` | `[(1, 2), (3, 4)]` |
| `[]` | `[]` |

Can you handle 100,000 ranges without comparing every pair?

<details>
<summary>Hint</summary>

Sort the ranges by start time. If the next range begins after the latest merged range ends, can any later range fill that gap?

</details>

<details>
<summary>Python solution and runnable tests</summary>

After sorting, only the last merged range can still grow. If a new range starts inside it, keep the larger end time. This matters when a short recording sits entirely inside a longer one. Otherwise, start a new range.

```python
"""Merge overlapping closed time intervals. Run this file to check the examples."""


def merge_intervals(intervals: list[tuple[int, int]]) -> list[tuple[int, int]]:
    """Return the union in start-time order, leaving the input unchanged.

    Once sorted, only the last merged interval can overlap the next one.
    Sorting takes O(n log n) time and the copy uses O(n) space.
    """
    merged = []
    for start, end in sorted(intervals):
        if start > end:
            raise ValueError("Start time must be at or before end time")
        if not merged or start > merged[-1][1]:
            merged.append((start, end))
        else:
            left, right = merged[-1]
            merged[-1] = (left, max(right, end))
    return merged


if __name__ == "__main__":
    assert merge_intervals([]) == []
    assert merge_intervals([(1, 2), (3, 4)]) == [(1, 2), (3, 4)]
    assert merge_intervals([(5, 5)]) == [(5, 5)]
    assert merge_intervals([(1, 8), (2, 3), (8, 10)]) == [(1, 10)]
    times = [(15, 18), (2, 6), (8, 10), (1, 3)]
    original = times.copy()
    assert merge_intervals(times) == [(1, 6), (8, 10), (15, 18)]
    assert times == original
    try:
        merge_intervals([(3, 1)])
    except ValueError:
        pass
    else:
        raise AssertionError("Reversed interval was accepted")
```

Sorting takes **O(n log n)** time. The scan takes **O(n)** time. The sorted copy uses **O(n)** extra space.

</details>

*AI-generated practice question and solution.*
