# Lighthouse Keeper: Writeup

## Result

`0xV01D{b34c0n_9v2jm4}`

## Approach

Each sample has the shape `[tick, angle, shutter, gear]`. Samples are seven ticks apart. The firmware label is the same throughout, so classify each night by checking which allowed controller parameters reproduce every observed transition.

The controller's one-tick update is:

1. `gear' = (gear + gs) mod 5`
2. `shutter' = (shutter + ss) mod 3`
3. `angle' = (angle + A*gear' + B*shutter' + C) mod 12`

The angle update uses the new gear and shutter values.

### Recovering the profiles

For a seven-tick gap, the gear change is `7*gs mod 5`. Since `7 mod 5 = 2`, the observed gear change identifies `gs` uniquely in the allowed range 1–4. Similarly, `7 mod 3 = 1`, so the shutter change identifies `ss` uniquely in the allowed range 1–2.

For each night, enumerate the remaining allowed values `A`, `B`, and `C` from 0 to 11. Keep a parameter tuple only when simulating seven ticks from every sample reproduces the next sample exactly. The eight observed intervals constrain the tuple; each night has exactly one fitting tuple:

- 179 nights match the manual: `(gs, ss, A, B, C) = (1, 1, 2, 1, 3)`.
- 21 nights use the alternate profile: `(2, 2, 1, 3, 4)`.

The misbehaving nights, in ascending order, are:

`7, 13, 20, 25, 30, 40, 45, 52, 98, 101, 125, 137, 140, 141, 150, 160, 163, 173, 186, 189, 194`.

### Rewind to tick 5

The first sample is at tick 14, so rewind each alternate-profile night by nine ticks. Given the state at tick `n`, the inverse update is:

```text
g_{n-1}     = (g_n - gs) mod 5
shutter_{n-1} = (shutter_n - ss) mod 3
angle_{n-1}  = (angle_n - A*g_n - B*shutter_n - C) mod 12
```

The angle subtraction uses the current gear and shutter because those were the new values in the forward update. This gives the following states and characters:

| Night | State at tick 5 `(angle, shutter, gear)` | Digit `angle*15 + shutter*5 + gear` | Character |
|---:|:---:|---:|:---:|
| 7 | `(0, 0, 0)` | 0 | `0` |
| 13 | `(2, 0, 3)` | 33 | `x` |
| 20 | `(2, 1, 4)` | 39 | `V` |
| 25 | `(0, 0, 0)` | 0 | `0` |
| 30 | `(0, 0, 1)` | 1 | `1` |
| 40 | `(2, 2, 0)` | 40 | `D` |
| 45 | `(2, 1, 2)` | 37 | `{` |
| 52 | `(0, 2, 1)` | 11 | `b` |
| 98 | `(0, 0, 3)` | 3 | `3` |
| 101 | `(0, 0, 4)` | 4 | `4` |
| 125 | `(0, 2, 2)` | 12 | `c` |
| 137 | `(0, 0, 0)` | 0 | `0` |
| 140 | `(1, 1, 3)` | 23 | `n` |
| 141 | `(2, 1, 1)` | 36 | `_` |
| 150 | `(0, 1, 4)` | 9 | `9` |
| 160 | `(2, 0, 1)` | 31 | `v` |
| 163 | `(0, 0, 2)` | 2 | `2` |
| 173 | `(1, 0, 4)` | 19 | `j` |
| 186 | `(1, 1, 2)` | 22 | `m` |
| 189 | `(0, 0, 4)` | 4 | `4` |
| 194 | `(2, 1, 3)` | 38 | `}` |

All extracted digits are within the table's range. Reading the characters in night order gives `0xV01D{b34c0n_9v2jm4}`.

## Reproducible solver

Save this as `solve.py` beside `nights.jsonl`, then run `python solve.py`:

```python
import json

TABLE = "0123456789abcdefghijklmnopqrstuvwxyz_{}VD"
DOCUMENTED = (1, 1, 2, 1, 3)


def step(state, params):
    angle, shutter, gear = state
    gs, ss, A, B, C = params
    gear = (gear + gs) % 5
    shutter = (shutter + ss) % 3
    angle = (angle + A * gear + B * shutter + C) % 12
    return angle, shutter, gear


def advance(state, ticks, params):
    for _ in range(ticks):
        state = step(state, params)
    return state


def infer_params(row):
    samples = [(angle, shutter, gear)
               for _, angle, shutter, gear in row["samples"]]

    # The gear and shutter deltas across seven ticks constrain gs and ss.
    gs_values = [gs for gs in range(1, 5)
                 if all((g2 - g1) % 5 == (7 * gs) % 5
                        for (_, _, g1), (_, _, g2)
                        in zip(samples, samples[1:]))]
    ss_values = [ss for ss in range(1, 3)
                 if all((s2 - s1) % 3 == (7 * ss) % 3
                        for (_, s1, _), (_, s2, _)
                        in zip(samples, samples[1:]))]

    matches = []
    for gs in gs_values:
        for ss in ss_values:
            for A in range(12):
                for B in range(12):
                    for C in range(12):
                        params = (gs, ss, A, B, C)
                        if all(advance(start, 7, params) == end
                               for start, end
                               in zip(samples, samples[1:])):
                            matches.append(params)
    return matches


def rewind(state, ticks, params):
    angle, shutter, gear = state
    gs, ss, A, B, C = params
    for _ in range(ticks):
        previous_angle = (angle - A * gear - B * shutter - C) % 12
        gear = (gear - gs) % 5
        shutter = (shutter - ss) % 3
        angle = previous_angle
    return angle, shutter, gear


with open("nights.jsonl", encoding="utf-8") as source:
    nights = [json.loads(line) for line in source if line.strip()]

characters = []
for row in nights:
    matches = infer_params(row)
    if len(matches) != 1:
        raise ValueError(f"night {row['night']}: expected one profile, got {matches}")

    params = matches[0]
    if params == DOCUMENTED:
        continue

    tick, angle, shutter, gear = row["samples"][0]
    state5 = rewind((angle, shutter, gear), tick - 5, params)
    digit = state5[0] * 15 + state5[1] * 5 + state5[2]
    if digit < len(TABLE):
        char = TABLE[digit]
        characters.append(char)
        print(row["night"], state5, digit, repr(char))

print("".join(characters))
```

---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
