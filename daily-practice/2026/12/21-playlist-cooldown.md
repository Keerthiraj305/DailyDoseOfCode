# Which track returns too soon?

21 December 2026 · Easy · Java 17+ · AI-generated practice

A campus radio station is checking its playlist before a live show. A track may play again only after at least `k` other plays have finished. Exactly `k` is enough.

Implement `static int firstViolation(int[] tracks, int k)`. Each element is a track ID in playback order. Return the **zero-based index of the first play that breaks the rule**, or `-1` if the whole playlist is valid. Leave the input unchanged.

For example, with `k = 2`, the playlist `[7, 4, 9, 7, 9]` is valid through index 3. Track 7 waited for two plays. At index 4, track 9 has waited for only one play, so return `4`.

## Examples

| Track IDs | k | Expected return |
| --- | ---: | ---: |
| `[7, 4, 9, 7, 9]` | 2 | 4 |
| `[7, 4, 9, 7]` | 2 | -1 |
| `[8, 8, 2, 2]` | 1 | 1 |
| `[8, 8]` | 0 | -1 |
| `[]` | 3 | -1 |

## Constraints

- The array is non-null and contains up to 200,000 plays.
- Track IDs range from 1 to 1,000,000,000.
- `0 <= k <= 200000`. The cooldown may exceed the playlist length.

<details>
<summary>Hint</summary>

If a track plays at positions 2 and 5, only positions 3 and 4 lie between them. Which earlier occurrence of the current track gives it the shortest possible wait?

</details>

<details>
<summary>Solution, Java code and edge-case tests</summary>

Keep the most recent index of each track. When a track reappears at index `i` after index `previous`, the number of intervening plays is `i - previous - 1`. A violation occurs when this is less than `k`.

The most recent occurrence is enough because every earlier occurrence is farther away. Scanning in playback order makes the first violation we find the earliest one. Java's `put` returns the old value while recording the new index, so even a legal repeat restarts the cooldown.

Save this block as `Playlist.java` and run `java Playlist.java` with JDK 17 or newer. The checks run without assertion flags.

```java
import java.util.HashMap;
import java.util.Map;

public class Playlist {
    static int firstViolation(int[] tracks, int k) {
        if (k == 0) return -1;

        Map<Integer, Integer> lastPlay = new HashMap<>();
        for (int i = 0; i < tracks.length; i++) {
            Integer previous = lastPlay.put(tracks[i], i);
            if (previous != null && i - previous - 1 < k) {
                return i;
            }
        }
        return -1;
    }

    static void check(int expected, int k, int... tracks) {
        int actual = firstViolation(tracks, k);
        if (actual != expected) {
            throw new AssertionError("Expected " + expected + ", got " + actual);
        }
    }

    public static void main(String[] args) {
        check(4, 2, 7, 4, 9, 7, 9);
        check(-1, 2, 7, 4, 9, 7);       // Exactly enough plays
        check(1, 1, 8, 8, 2, 2);       // Earliest of two violations
        check(-1, 0, 8, 8);
        check(-1, 3);                   // Empty playlist
        check(5, 2, 6, 1, 2, 6, 3, 6); // Legal repeat resets the clock
        check(-1, 200_000, 42);
        check(-1, 200_000, 1, 2, 3);
        check(2, 200_000, 1_000_000_000, 4, 1_000_000_000);
        System.out.println("All 9 checks passed.");
    }
}
```

For `n` plays and `u` distinct tracks, the expected running time is **O(n)** with average constant-time map operations. The map uses **O(u)** extra space.

</details>
