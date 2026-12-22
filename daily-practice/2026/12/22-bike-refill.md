# Which bike stations need a refill?

22 December 2026 · Medium · SQL (SQLite 3.25+) · AI-generated practice

A campus bike-share van is about to leave the depot. Each station reports how many bikes are available, but reports can arrive late and sensors sometimes send corrections. The driver wants a delivery list with the largest shortages first.

## Your task

Write one SQL query using these two tables. All columns are non-null integers.

| Table | Columns in order |
| --- | --- |
| `stations` | `station_id` (primary key), `minimum_bikes` |
| `readings` | `reading_id` (primary key), `station_id` (foreign key), `observed_at`, `bikes` |

- Use the greatest observation time for each station. If two reports share that time, the larger `reading_id` wins.
- Skip stations with no reports and stations that already meet or exceed their minimum.
- Return one row per remaining station with `station_id` and `bikes_needed`, the number of bikes required to reach its minimum.
- Sort by `bikes_needed` descending, then by `station_id` ascending. An empty result is valid.

There are 1 to 100,000 stations and up to 1,000,000 readings. Bike counts and minimums range from 0 to 1,000. Observation times are nonnegative seconds since the system started. Reading IDs reflect arrival order.

## Example 1 · Morning route

**Stations**

| station_id | minimum_bikes |
| ---: | ---: |
| 1 | 6 |
| 2 | 5 |
| 3 | 4 |
| 4 | 3 |
| 5 | 8 |

**Readings**

| reading_id | station_id | observed_at | bikes |
| ---: | ---: | ---: | ---: |
| 11 | 1 | 90 | 2 |
| 12 | 2 | 95 | 0 |
| 13 | 3 | 80 | 1 |
| 14 | 3 | 100 | 4 |
| 15 | 4 | 95 | 3 |
| 16 | 4 | 95 | 1 |
| 17 | 1 | 70 | 6 |

**Expected output**

| station_id | bikes_needed |
| ---: | ---: |
| 2 | 5 |
| 1 | 4 |
| 4 | 2 |

Station 1's last arrival describes an older observation. Station 4's correction leaves it with one bike. Station 3 has reached its minimum, and station 5 has yet to report.

## Example 2 · Equal shortages

The station rows are `(7, 5)` and `(3, 4)`. The reading rows are `(1, 7, 50, 3)` and `(2, 3, 60, 2)`, using the column order above.

**Expected output**

| station_id | bikes_needed |
| ---: | ---: |
| 3 | 2 |
| 7 | 2 |

<details>
<summary>Hint</summary>

Station 3 in the first example used to need bikes. What would happen if you discarded every reading that met the minimum before deciding which report to use?

</details>

<details>
<summary>Solution, runnable SQL and edge-case tests</summary>

Use `ROW_NUMBER()` to number each station's reports independently. Sorting by observation time and then reading ID, both descending, gives the winning report position 1. The unique reading ID resolves every tie.

Join that report to its station and keep positive shortages. The inner join excludes stations without readings. Because the ranking includes every report, an older shortage cannot reappear after a station recovers.

Run the entire block with Python 3 and SQLite 3.25+ using the standard library. The SQL in `QUERY` also runs directly against the two tables.

```python
import sqlite3

QUERY = """
WITH ranked AS (
    SELECT station_id, bikes,
           ROW_NUMBER() OVER (
               PARTITION BY station_id
               ORDER BY observed_at DESC, reading_id DESC
           ) AS position
    FROM readings
)
SELECT s.station_id, s.minimum_bikes - r.bikes AS bikes_needed
FROM ranked AS r
JOIN stations AS s ON s.station_id = r.station_id
WHERE r.position = 1 AND r.bikes < s.minimum_bikes
ORDER BY bikes_needed DESC, s.station_id ASC
"""

db = sqlite3.connect(":memory:")
db.executescript("""
    CREATE TABLE stations (
        station_id INTEGER PRIMARY KEY,
        minimum_bikes INTEGER NOT NULL
    );
    CREATE TABLE readings (
        reading_id INTEGER PRIMARY KEY,
        station_id INTEGER NOT NULL REFERENCES stations(station_id),
        observed_at INTEGER NOT NULL,
        bikes INTEGER NOT NULL
    );
""")


def check(label, stations, readings, expected):
    db.execute("DELETE FROM readings")
    db.execute("DELETE FROM stations")
    db.executemany("INSERT INTO stations VALUES (?, ?)", stations)
    db.executemany("INSERT INTO readings VALUES (?, ?, ?, ?)", readings)
    actual = db.execute(QUERY).fetchall()
    assert actual == expected, (label, actual, expected)
    print(label, actual)


check("Morning route", [(1, 6), (2, 5), (3, 4), (4, 3), (5, 8)],
      [(11, 1, 90, 2), (12, 2, 95, 0), (13, 3, 80, 1),
       (14, 3, 100, 4), (15, 4, 95, 3), (16, 4, 95, 1),
       (17, 1, 70, 6)],
      [(2, 5), (1, 4), (4, 2)])
check("Equal shortages", [(7, 5), (3, 4)],
      [(1, 7, 50, 3), (2, 3, 60, 2)], [(3, 2), (7, 2)])
check("No reports", [(1, 8)], [], [])
check("Above target", [(1, 2)], [(1, 1, 10, 3)], [])
check("Correction cancels delivery", [(1, 4)],
      [(9, 1, 10, 4), (8, 1, 10, 0)], [])
check("Zero target", [(1, 0)], [(1, 1, 0, 0)], [])
db.close()
```

**Complexity.** Let R be the number of readings, S the number of stations and K the number of deliveries. With a sorting plan and primary-key lookups, allow O(R log R) time to rank reports, O(R log(S + 1)) for lookups and O(K log K) for the final sort. Temporary space is O(R + K). The query plan and available indexes can change these costs.

</details>
