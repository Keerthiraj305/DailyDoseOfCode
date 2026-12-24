# Count misses in a least recently used cache

A cache can hold a fixed number of keys. How many requests miss if each access refreshes the key and the oldest unused key is evicted first?

<details>
<summary>Explanation and Python 3 example</summary>

Keep the most recent key at the end of an ordered dictionary. Hits move an existing key to the end. After insertion, discard the first key if capacity is exceeded.

**Complexity** — O(n) expected time for n requests and O(capacity + 1) space.

```python
from collections import OrderedDict


def misses(keys, capacity):
    if capacity < 0:
        raise ValueError("Negative capacity")
    cache = OrderedDict()
    count = 0
    for key in keys:
        if key in cache:
            cache.move_to_end(key)
        else:
            count += 1
            cache[key] = None
            if len(cache) > capacity:
                cache.popitem(last=False)
    return count


assert misses("ABACB", 2) == 4
assert misses("AAA", 1) == 1
assert misses("AAA", 0) == 3
```

</details>
