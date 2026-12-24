# Resolve build dependencies with a topological sort

Given a dictionary mapping each module to a list of prerequisites, return a valid build order. Every prerequisite must also appear as a key. Reject cycles.

<details>
<summary>Explanation and Python 3 example</summary>

Start with modules that need nothing. Completing one reduces the outstanding count of each dependent. If the queue empties before every module is built, a cycle blocks progress.

**Complexity** — O(V + E) expected time and space for V modules and E dependencies.

```python
from collections import deque


def build_order(deps):
    users = {name: [] for name in deps}
    pending = {name: len(reqs) for name, reqs in deps.items()}
    for name, reqs in deps.items():
        for req in reqs:
            users[req].append(name)
    ready = deque(name for name in deps if pending[name] == 0)
    order = []
    while ready:
        name = ready.popleft()
        order.append(name)
        for user in users[name]:
            pending[user] -= 1
            if pending[user] == 0:
                ready.append(user)
    if len(order) != len(deps):
        raise ValueError("Dependency cycle")
    return order


assert build_order({"app": ["lib"], "lib": []}) == ["lib", "app"]
assert build_order({}) == []
try:
    build_order({"a": ["b"], "b": ["a"]})
except ValueError as error:
    assert str(error) == "Dependency cycle"
else:
    raise AssertionError("Cycle was missed")
```

</details>
