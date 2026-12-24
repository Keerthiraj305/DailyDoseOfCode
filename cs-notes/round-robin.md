# Simulate round-robin CPU scheduling

All jobs arrive at time zero in input order. Given positive integer runtimes and a positive time slice, return completion times by original job index. Ignore switching overhead.

<details>
<summary>Explanation and Python 3 example</summary>

Each job gets at most one slice per turn. Put unfinished jobs at the back of the queue. A short final turn advances the clock only by the time actually used.

**Complexity** — O(n + t) time for n jobs and t turns, O(n) space.

```python
from collections import deque


def completion_times(jobs, quantum):
    if quantum <= 0 or any(t <= 0 for t in jobs):
        raise ValueError("Durations must be positive")
    queue = deque(enumerate(jobs))
    done = [0] * len(jobs)
    clock = 0
    while queue:
        i, left = queue.popleft()
        used = min(left, quantum)
        clock += used
        if left > used:
            queue.append((i, left - used))
        else:
            done[i] = clock
    return done


assert completion_times([5, 2, 1], 2) == [8, 4, 5]
assert completion_times([3], 8) == [3]
assert completion_times([], 1) == []
```

</details>
