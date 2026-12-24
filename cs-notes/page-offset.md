# Split a virtual address into a page number and offset

Given a nonnegative byte address and a positive page size in bytes, which page contains the byte and how far is it from the page start?

<details>
<summary>Explanation and Python 3 example</summary>

Number pages from zero. Each complete page contributes one to the quotient. The leftover bytes give the offset. At an exact boundary the offset resets to zero.

**Complexity** — O(1) time and space for machine-sized addresses.

```python
def locate(address, page_size):
    if address < 0 or page_size <= 0:
        raise ValueError("Invalid address or page size")
    return divmod(address, page_size)


assert locate(4095, 4096) == (0, 4095)
assert locate(4096, 4096) == (1, 0)
assert locate(9000, 4096) == (2, 808)
```

</details>
