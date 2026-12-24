# Measure binary tree depth without recursion

Represent each node as (value, left, right) and an absent child as None. Count the nodes on the longest path from root to leaf.

<details>
<summary>Explanation and Python 3 example</summary>

Store each pending node with its depth on an explicit stack. Each child sits one level below its parent. An empty stack at the start gives an empty tree depth of zero.

**Complexity** — O(n) time and O(h) extra space for a tree of height h.

```python
def depth(root):
    stack = [(root, 1)] if root is not None else []
    best = 0
    while stack:
        node, level = stack.pop()
        best = max(best, level)
        for child in node[1:]:
            if child is not None:
                stack.append((child, level + 1))
    return best


leaf = (5, None, None)
assert depth(None) == 0
assert depth(leaf) == 1
assert depth((1, leaf, (2, (3, None, None), None))) == 3
```

</details>
