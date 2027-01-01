# Layer Cake (Easy): writeup

**Flag:** `0xV01D{w31gh_th3_cr0wn}`

## Challenge

A closing note was wrapped with five moves, each used once, in an unknown order:

| Move | Unknown | Inverse |
|---|---|---|
| Reverse | none | reverse again |
| Swap adjacent pairs | none | swap again |
| Rotate left | amount (nonzero) | rotate right by the same amount |
| Shift letters | 1 to 25 | shift back by the same amount |
| Weave halves | none | even-indexed characters, then odd-indexed |

We get the wrapped note (`cake.txt`) and a reading for the original text and after each layer (`manifest.txt`). Each reading is `length:sum:weighted_sum`, with both sums modulo 99991.

## Approach

Start from the final text and work backwards. At each layer, try the inverse of every unused move, including all rotation and shift amounts. Keep a candidate only if its reading matches the manifest entry for the previous layer.

The search is tiny: at most 3 fixed moves, 95 rotations and 25 shifts, or 123 candidates per step.

The plain sum ignores character order, so it only changes at the letter shift. It goes from 6977 to 7119 between layers 3 and 4, so the shift was the fourth move. The position-weighted sum tells the reordering moves apart.

One pitfall: `cake.txt` begins with a space, which counts. Strip only the trailing newline.

## Solver

Run it in the folder containing `cake.txt` and `manifest.txt`.

```python
def weigh(t):
    return (len(t), sum(map(ord, t)) % 99991,
            sum(i * ord(c) for i, c in enumerate(t, 1)) % 99991)

def shift(t, k):
    def one(c):
        if c.isascii() and c.isalpha():
            base = ord('A') if c.isupper() else ord('a')
            return chr((ord(c) - base + k) % 26 + base)
        return c
    return ''.join(map(one, t))

def swap(t):
    a = list(t)
    for i in range(0, len(a) - 1, 2):
        a[i], a[i + 1] = a[i + 1], a[i]
    return ''.join(a)

def inverses(t):
    yield 'reverse', None, t[::-1]
    yield 'swap', None, swap(t)
    yield 'weave', None, t[::2] + t[1::2]
    for k in range(1, len(t)):
        yield 'rotate', k, t[-k:] + t[:-k]
    for k in range(1, 26):
        yield 'shift', k, shift(t, -k)

# Keep leading spaces: strip only the newline
cake = open('cake.txt').read().rstrip('\r\n')
readings = [tuple(map(int, line.split(': ')[1].split(':')))
            for line in open('manifest.txt') if line.startswith('layer ')]

def solve(text, layer, path):
    if layer == 0:
        for name, k, before, after in path:
            print(name, k if k else '', repr(after))
        print('note:', repr(text))
        return
    used = {step[0] for step in path}
    for name, k, prev in inverses(text):
        if name not in used and weigh(prev) == readings[layer - 1]:
            solve(prev, layer - 1, [(name, k, prev, text)] + path)

assert weigh(cake) == readings[-1]
solve(cake, len(readings) - 1, [])
```

## Output

Each line shows a move, its amount if any, and the text after applying it.

```text
weave  'CHOEN GFRLAATGU LIAST I0OxNVS0 1BDA{KwE3R1 gThH_Et hC3O_UcNrT0EwRn }I SS ECRLVEEA NI TA NWDA RTM'
rotate 17 'IAST I0OxNVS0 1BDA{KwE3R1 gThH_Et hC3O_UcNrT0EwRn }I SS ECRLVEEA NI TA NWDA RTMCHOEN GFRLAATGU L'
swap  'AITSI O0NxSV 0B1ADK{EwR3 1TgHhE_ tChO3U_NcTrE0Rw nI}S  SCELREVAEN  IATN DW ATRCMOHNEG RFALTAUGL '
shift 11 'LTEDT Z0YiDG 0M1LOV{PhC3 1ErSsP_ eNsZ3F_YnEcP0Ch yT}D  DNPWCPGLPY  TLEY OH LECNXZSYPR CQLWELFRW '
reverse  ' WRFLEWLQC RPYSZXNCEL HO YELT  YPLGPCWPND  D}Ty hC0PcEnY_F3ZsNe _PsSrE1 3ChP{VOL1M0 GDiY0Z TDETL'
note: 'CONGRATULATIONS BAKER THE COUNTER IS CLEAN AND THE FLAG IS 0xV01D{w31gh_th3_cr0wn} SERVE IT WARM'
```

## Solution

Order of wrapping: weave, rotate left 17, swap pairs, shift 11, reverse.

The recovered note:

> CONGRATULATIONS BAKER THE COUNTER IS CLEAN AND THE FLAG IS 0xV01D{w31gh_th3_cr0wn} SERVE IT WARM

## Takeaway

Checksums recorded after every step let each layer be solved on its own, so there is no need to brute force all orders and amounts together.

---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
