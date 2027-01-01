# Vending Machine: Writeup

**Flag:** `0xV01D{drum_t4pe_7s5k}`

## Challenge

A KOBRA-12 vending machine has 12 drum positions and 4 buttons (A to D). Each press prints one symbol, chosen by the current position and the button, and then turns the drum by a fixed permutation. We get the printed tape (66 symbols) and the final drum position (5), but not the starting position or the button presses. The presses encode the flag.

## Analysis

This is a finite state machine with hidden inputs:

- **State:** the drum position (0 to 11).
- **Input:** the button pressed.
- **Output:** `PRINT[position][button]`.
- **Transition:** `next = BUTTON[button][position]`.

Trying every button sequence means 4^66 = 2^132 candidates, which is not feasible. There are two observations that make it easy.

1. Each button's turn table is a permutation of 0 to 11, so it can be undone. Given the position after a press and the button, there is exactly one position before it.
2. We know the final position, so we can walk the tape **backwards** from it.

At each step, try all four buttons. For each one, find the previous position and keep it only if that position and button would have printed the observed symbol. A single step can have several matches, so all of them must be kept. Wrong branches die off as they stop matching the tape.

The work is at most about 66 steps x 12 positions x 4 buttons, as long as the number of surviving histories stays small.

## Result

Exactly **one** history fits the tape and the final position. It starts at drum position **0**. The flag format was not needed to choose between candidates.

The log also has many `drum-check ok` lines. Their timestamps are out of order and their positions jump around. They are noise, and only the receipt block is needed.

Button sequence, in groups of three:

```
AAA CAB CBA AAA AAB CBB CBD ADB BCD BDC BBC CBC BDB ABA BCB ADC CBC ABD BDA ABB BBA CCA
```

## Decoding

Each triple is a base-4 number (A=0, B=1, C=2, D=3), `v = 16*d1 + 4*d2 + d3`, used as an index into `TABLE`.

| # | Presses | v | Char |
|---|---------|---|------|
| 1 | AAA | 0 | `0` |
| 2 | CAB | 33 | `x` |
| 3 | CBA | 36 | `V` |
| 4 | AAA | 0 | `0` |
| 5 | AAB | 1 | `1` |
| 6 | CBB | 37 | `D` |
| 7 | CBD | 39 | `{` |
| 8 | ADB | 13 | `d` |
| 9 | BCD | 27 | `r` |
| 10 | BDC | 30 | `u` |
| 11 | BBC | 22 | `m` |
| 12 | CBC | 38 | `_` |
| 13 | BDB | 29 | `t` |
| 14 | ABA | 4 | `4` |
| 15 | BCB | 25 | `p` |
| 16 | ADC | 14 | `e` |
| 17 | CBC | 38 | `_` |
| 18 | ABD | 7 | `7` |
| 19 | BDA | 28 | `s` |
| 20 | ABB | 5 | `5` |
| 21 | BBA | 20 | `k` |
| 22 | CCA | 40 | `}` |

## Verification

Replaying the recovered presses forward from position 0 reproduces all 66 symbols and ends at position 5.

## Solver

Save this next to `spec.md` and `session.log`, then run `python3 solve.py`.

```python
import re

spec = open('spec.md').read()
log = open('session.log').read()

T = [list(map(int, re.search(rf'BUTTON {b}: (.*)', spec)[1].split())) for b in 'ABCD']
P = {int(s): r.split() for s, r in re.findall(r'PRINT (\d+): (.*)', spec)}
TABLE = re.search(r'TABLE: (.*)', spec)[1]
tape = re.search(r'symbols: (\S+)', log)[1]
end = int(re.search(r'final drum position: (\d+)', log)[1])

# Map each reachable position to every (start, buttons) history that leads to it
states = {end: ['']}          # position -> button suffixes that finish at `end`
for symbol in reversed(tape):
    prev = {}
    for b in range(4):
        for p in range(12):
            q = T[b][p]
            if P[p][b] == symbol and q in states:
                prev.setdefault(p, []).extend('ABCD'[b] + s for s in states[q])
    states = prev

for start, seqs in states.items():
    for seq in seqs:
        text = ''
        for i in range(0, len(seq), 3):
            d = ['ABCD'.index(c) for c in seq[i:i+3]]
            text += TABLE[16*d[0] + 4*d[1] + d[2]]
        print('start:', start)
        print('buttons:', seq)
        print('flag:', text)
```

---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
