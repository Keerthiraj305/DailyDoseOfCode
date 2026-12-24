# Decode unsigned integers in network byte order

A packet stores a two-byte unsigned length with the most significant byte first. How do you recover the length?

<details>
<summary>Explanation and Python 3 example</summary>

The first byte counts groups of 256 and the second gives the units. Shift the first byte eight places to leave room for the second. Swapping the two bytes can change the value drastically.

**Complexity** — O(1) time and space.

```python
def read_length(data):
    if len(data) != 2:
        raise ValueError("Expected two bytes")
    high, low = data
    return (high << 8) | low


assert read_length(bytes([1, 0])) == 256
assert read_length(bytes([0, 1])) == 1
assert read_length(bytes([255, 255])) == 65535
```

</details>
