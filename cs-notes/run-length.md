# Encode consecutive pixel runs

Compress a row of pixels into ordered (color, count) tuples. Can two red segments separated by blue share a tuple?

<details>
<summary>Explanation and Python 3 example</summary>

A tuple represents one uninterrupted stretch. Extend the last tuple only when its color matches the new pixel. This preserves the original order and works with a stream of pixels.

**Complexity** — O(n) time and O(r) output space for r runs.

```python
def encode(row):
    runs = []
    for color in row:
        if runs and runs[-1][0] == color:
            runs[-1] = (color, runs[-1][1] + 1)
        else:
            runs.append((color, 1))
    return runs


assert encode("RRBR") == [("R", 2), ("B", 1), ("R", 1)]
assert encode("") == []
assert encode([0, 0, 0]) == [(0, 3)]
```

</details>
