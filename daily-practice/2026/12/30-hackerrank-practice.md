# HackerRank practice · 30 December 2026

Python 3 · Catch-up set published 1 January 2027

| Challenge | Task | Example |
| --- | --- | --- |
| [Breaking the Records](https://www.hackerrank.com/challenges/breaking-best-and-worst-records/problem) | Count strict new highs and lows after the opening score. | `([3, 3, 3],) → [0, 0]` |
| [The Love-Letter Mystery](https://www.hackerrank.com/challenges/the-love-letter-mystery/problem) | Make a palindrome with the fewest one-letter decrements. | `("abcba",) → 0` |
| [Priyanka and Toys](https://www.hackerrank.com/challenges/priyanka-and-toys/problem) | Minimize containers when each can span at most four weight units. | `([5, 1, 6],) → 2` |
| [Minimum Loss](https://www.hackerrank.com/challenges/minimum-loss/problem) | Buy a house and sell later at a strictly lower price. Minimize the loss. | `([1, 2, 10, 5],) → 5` |
| [Palindrome Index](https://www.hackerrank.com/challenges/palindrome-index/problem) | Return a zero-based deletion index that makes a palindrome, or −1 if already symmetric or impossible. | `("baa",) → 0` |

<details>
<summary>Hints</summary>

1. **Breaking the Records** — Initialize both records with the first game.
2. **The Love-Letter Mystery** — Compare mirrored positions independently.
3. **Priyanka and Toys** — Start each group with the lightest unpacked toy.
4. **Minimum Loss** — Sort prices but keep the original year of each.
5. **Palindrome Index** — Test both ends of the first mismatch.

</details>

<details>
<summary>Python solutions, complexity and tests</summary>

Save as `hackerrank_2026_12_30.py` and run `python3 hackerrank_2026_12_30.py`. All 15 checks passed locally. No answers were submitted to HackerRank.

```python
"""HackerRank practice | 30 December 2026

Run python3 hackerrank_2026_12_30.py to check all five functions offline.
"""


# 1. Breaking the Records
# https://www.hackerrank.com/challenges/breaking-best-and-worst-records/problem
def breakingRecords(scores):
    """Only strict comparisons update the records. O(n) time, O(1) space."""
    high = low = scores[0]
    up = down = 0
    for score in scores:
        if score > high:
            high = score
            up += 1
        elif score < low:
            low = score
            down += 1
    return [up, down]


# 2. The Love-Letter Mystery
# https://www.hackerrank.com/challenges/the-love-letter-mystery/problem
def theLoveLetterMystery(s):
    """Lower each larger letter to its mirror. Each step closes one unit
    of their gap. The center needs no work. O(n) time and O(1) space.
    """
    return sum(abs(ord(s[i]) - ord(s[-1-i])) for i in range(len(s) // 2))


# 3. Priyanka and Toys
# https://www.hackerrank.com/challenges/priyanka-and-toys/problem
def toys(w):
    """The lightest remaining item limits its group. Include everything
    that fits for free. O(n log n) time and O(n) space for sorting.
    """
    limit = None
    boxes = 0
    for weight in sorted(w):
        if limit is None or weight > limit:
            boxes += 1
            limit = weight + 4
    return boxes


# 4. Minimum Loss
# https://www.hackerrank.com/challenges/minimum-loss/problem
def minimumLoss(price):
    """For distinct prices, an intermediate price would improve a valid
    loss by replacing the buy if later than the buy, or the sale otherwise.
    Check adjacent sorted prices in chronological order. A loss is guaranteed.
    O(n log n) time and O(n) extra space.
    """
    ordered = sorted((p, year) for year, p in enumerate(price))
    return min(high - low for (low, sale), (high, buy)
               in zip(ordered, ordered[1:]) if buy < sale)


# 5. Palindrome Index
# https://www.hackerrank.com/challenges/palindrome-index/problem
def palindromeIndex(s):
    """An unmatched endpoint must be skipped. Try each side with two
    pointers, avoiding substring copies. O(n) time and O(1) extra space.
    """
    def matches(i, j):
        while i < j:
            if s[i] != s[j]:
                return False
            i += 1
            j -= 1
        return True

    left, right = 0, len(s) - 1
    while left < right and s[left] == s[right]:
        left += 1
        right -= 1
    if left >= right:
        return -1
    if matches(left + 1, right):
        return left
    return right if matches(left, right - 1) else -1


# Each case contains the function, arguments and expected return value.
CASES = [
    (breakingRecords, ([10, 5, 20, 20, 4, 5, 2, 25, 1],), [2, 4]),
    (breakingRecords, ([3, 3, 3],), [0, 0]),
    (breakingRecords, ([1, 2, 3],), [2, 0]),
    (theLoveLetterMystery, ("abcd",), 4),
    (theLoveLetterMystery, ("abcba",), 0),
    (theLoveLetterMystery, ("az",), 25),
    (toys, ([1, 2, 3, 21, 7, 12, 14, 21],), 4),
    (toys, ([5, 1, 6],), 2),
    (toys, ([7, 7],), 1),
    (minimumLoss, ([5, 10, 3],), 2),
    (minimumLoss, ([1, 2, 10, 5],), 5),
    (minimumLoss, ([8, 7],), 1),
    (palindromeIndex, ("aaab",), 3),
    (palindromeIndex, ("baa",), 0),
    (palindromeIndex, ("aaa",), -1),
]


def run_tests():
    for function, args, expected in CASES:
        result = function(*args)
        if result != expected:
            raise AssertionError(
                f"{function.__name__}{args} returned {result!r}, expected {expected!r}"
            )
    print(f"{len(CASES)} local checks passed")


if __name__ == "__main__":
    run_tests()
```

</details>
