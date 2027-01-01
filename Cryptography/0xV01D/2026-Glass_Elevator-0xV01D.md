# Glass Elevator: Writeup

## Result

`0xV01D{z6ks8mpq2jkx5sma}`

## Key idea: winding on the torus

A closed route on a 9×9 torus has a winding vector. If the route takes `R`, `L`, `F`, and `B` steps, then:

```text
wx = (#R - #L) / 9
wy = (#F - #B) / 9
```

Because the route closes, both quotients are integers. Starting the log at another point on the ride does not change them. Turning the notebook can negate either component or swap the two axes, so use the orientation-independent key:

```text
key = (ride length, sorted(abs(wx), abs(wy)))
```

This is the loop class preserved between the ride record and the architect’s marked cycle. The cycles need not have identical step-by-step traces; the winding key is what pairs them. With the ride length included, every ride key resolves to one character value in the legend. A few keys occur more than once in the legend, but those repeated cycles carry the same character.

## Reconstructing coordinates for the renamed graph

`B_graph.txt` is an unlabeled 9×9 torus graph. Its room names do not reveal the coordinates, but the square-grid structure does:

1. At a room, two opposite neighbors share only that room as a common neighbor. Two perpendicular neighbors share the room and the diagonal room.
2. Choose `R00` as an origin, any neighbor as the positive horizontal direction, and a perpendicular neighbor as positive vertical.
3. Continue the first row by taking the opposite edge at each room. Build later rows by completing the unique squares.
4. Check that all 81 rooms receive coordinates and each room is adjacent to exactly the four wrapped coordinate neighbors.

The chosen axes are arbitrary. Any other valid embedding differs only by translation, axis swap, or sign flips, all of which leave the normalized winding key unchanged.

Once coordinates are assigned, convert each consecutive pair of rooms in a legend cycle into one of `R`, `L`, `F`, or `B`. Count those directions, compute its winding vector, and index the cycles by the same key used for the rides.

## Ride decoding

| Ride | Winding `(wx, wy)` | Normalized key | Character |
|---:|:---:|:---:|:---:|
| 1 | `(-2, 1)` | `(1, 2)` | `0` |
| 2 | `(-2, -4)` | `(2, 4)` | `x` |
| 3 | `(-3, -5)` | `(3, 5)` | `V` |
| 4 | `(2, 1)` | `(1, 2)` | `0` |
| 5 | `(6, -4)` | `(4, 6)` | `1` |
| 6 | `(-8, 4)` | `(4, 8)` | `D` |
| 7 | `(3, 6)` | `(3, 6)` | `{` |
| 8 | `(8, -1)` | `(1, 8)` | `z` |
| 9 | `(0, 6)` | `(0, 6)` | `6` |
| 10 | `(2, 3)` | `(2, 3)` | `k` |
| 11 | `(0, -5)` | `(0, 5)` | `s` |
| 12 | `(3, -1)` | `(1, 3)` | `8` |
| 13 | `(6, 6)` | `(6, 6)` | `m` |
| 14 | `(-4, 4)` | `(4, 4)` | `p` |
| 15 | `(7, -1)` | `(1, 7)` | `q` |
| 16 | `(-1, 0)` | `(0, 1)` | `2` |
| 17 | `(8, -3)` | `(3, 8)` | `j` |
| 18 | `(-2, -3)` | `(2, 3)` | `k` |
| 19 | `(2, -4)` | `(2, 4)` | `x` |
| 20 | `(-4, -7)` | `(4, 7)` | `5` |
| 21 | `(0, -5)` | `(0, 5)` | `s` |
| 22 | `(6, 6)` | `(6, 6)` | `m` |
| 23 | `(2, 5)` | `(2, 5)` | `a` |
| 24 | `(-4, 5)` | `(4, 5)` | `}` |

Reading the characters in ride-number order gives `0xV01D{z6ks8mpq2jkx5sma}`.

## Reproducible solver

Save as `solve.py` in the extracted challenge folder, beside `panes/`, and run `python solve.py`:

```python
from pathlib import Path
from collections import defaultdict
import re

PANES = Path("panes")


def read_graph(path):
    graph = {}
    for line in path.read_text(encoding="utf-8").splitlines():
        if line.strip():
            room, neighbors = line.split(":", 1)
            graph[room.strip()] = neighbors.split()
    return graph


def torus_coordinates(graph):
    def common(a, b):
        return set(graph[a]) & set(graph[b])

    def opposite(room, incoming):
        candidates = [n for n in graph[room]
                      if n != incoming and len(common(incoming, n)) == 1]
        if len(candidates) != 1:
            raise ValueError(f"cannot identify opposite edge at {room}")
        return candidates[0]

    origin = "R00"
    x_plus = graph[origin][0]
    y_candidates = [n for n in graph[origin]
                    if n != x_plus and len(common(n, x_plus)) == 2]
    if not y_candidates:
        raise ValueError("cannot identify perpendicular edge at origin")
    y_plus = y_candidates[0]

    rows = [[origin, x_plus]]
    while len(rows[0]) < 9:
        rows[0].append(opposite(rows[0][-1], rows[0][-2]))

    for y in range(8):
        old = rows[y]
        new = [y_plus] if y == 0 else [opposite(old[0], rows[y - 1][0])]
        for x in range(8):
            diagonal = common(old[x + 1], new[x]) - {old[x]}
            if len(diagonal) != 1:
                raise ValueError(f"cannot complete square at ({x}, {y})")
            new.append(next(iter(diagonal)))
        rows.append(new)

    coords = {room: (x, y) for y, row in enumerate(rows)
              for x, room in enumerate(row)}
    if len(coords) != 81 or set(coords) != set(graph):
        raise ValueError("embedding did not cover all rooms")

    for room, (x, y) in coords.items():
        expected = {rows[y][(x + 1) % 9], rows[y][(x - 1) % 9],
                    rows[(y + 1) % 9][x], rows[(y - 1) % 9][x]}
        if set(graph[room]) != expected:
            raise ValueError(f"invalid torus embedding at {room}")
    return coords


def winding(directions):
    return ((directions.count("R") - directions.count("L")) // 9,
            (directions.count("F") - directions.count("B")) // 9)


def signature(length, wind):
    return length, tuple(sorted((abs(wind[0]), abs(wind[1]))))


def legend_cycles(path, coords):
    by_signature = defaultdict(list)
    for line in path.read_text(encoding="utf-8").splitlines():
        label, sequence = line[6:].split(":", 1)
        rooms = sequence.split()
        if rooms[0] != rooms[-1]:
            raise ValueError(f"cycle {label} is not closed")

        moves = []
        for a, b in zip(rooms, rooms[1:]):
            x, y = coords[a]
            xx, yy = coords[b]
            if (xx - x) % 9 == 1 and yy == y:
                moves.append("R")
            elif (x - xx) % 9 == 1 and yy == y:
                moves.append("L")
            elif (yy - y) % 9 == 1 and xx == x:
                moves.append("F")
            elif (y - yy) % 9 == 1 and xx == x:
                moves.append("B")
            else:
                raise ValueError(f"non-edge in cycle {label}: {a} -> {b}")

        moves = "".join(moves)
        by_signature[signature(len(moves), winding(moves))].append(label.strip())
    return by_signature


graph = read_graph(PANES / "B_graph.txt")
coords = torus_coordinates(graph)
labels = legend_cycles(PANES / "B_legend.txt", coords)
message = []
rides = []

for line in (PANES / "A_rides.txt").read_text(encoding="utf-8").splitlines():
    match = re.fullmatch(r"ride\s+(\d+):\s*([FBLR]+)", line.strip())
    if not match:
        raise ValueError(f"bad ride line: {line}")
    number, moves = int(match.group(1)), match.group(2)
    rides.append((number, moves))

for number, moves in sorted(rides):
    key = signature(len(moves), winding(moves))
    candidates = set(labels.get(key, []))
    if len(candidates) != 1:
        raise ValueError(f"ride {number}: key {key} maps to {sorted(candidates)}")
    message.append(next(iter(candidates)))

print("".join(message))
```


---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
