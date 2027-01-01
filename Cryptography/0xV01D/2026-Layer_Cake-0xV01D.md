Layer Cake

Flag: 0xV01D{w31gh_th3_cr0wn}

Problem

Five operations (each used once) were used to wrap up a message – but we do not know the order in which they were applied.

Operation    Unknown   Reverse Reverse     –         reverse Swap        –         swap Rotate left  non-zero  rotate right (same amount) Shift        1-25      shift back (same amount) Weave       –         even then odd indexed chars

We are given ‘cake.txt’ (the wrapped message) and ‘manifest.txt’ (the checksums for the original and post-each-layer messages). Both checksums are given as ‘length:sum:weighted_sum’ where sum and weighted_sum are taken modulo 99991.

Method

Starting with the last message, we attempt (for each unused operation – and all rotation/shift values where appropriate) its reverse operation. We retain an option only if its checksums correspond to the ‘manifest’ for the prior layer.

At most 3 operations, 95 rotations and 25 shifts give 123 options per layer.

As mentioned above, plain sum does not take into account the order of characters – hence it only changes when performing a letter shift. Between layers 3 and 4, the plain sum changed from 6977 to 7119 – therefore the 4th operation was a letter shift. Position-based weighted sum is used to distinguish between the re-arrangement operations.

Note that ‘cake.txt’ starts with a space (which is included in the message). Only remove the final newline from ‘cake.txt’.

Program

Execute the program in the directory containing ‘cake.txt’ and ‘manifest.txt’.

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


Output

For each operation (and associated value where applicable), the program outputs the message following application of that operation.

```text
weave  'CHOEN GFRLAATGU LIAST I0OxNVS0 1BDA{KwE3R1 gThH_Et hC3O_UcNrT0EwRn }I SS ECRLVEEA NI TA NWDA RTM'
rotate 17 'IAST I0OxNVS0 1BDA{KwE3R1 gThH_Et hC3O_UcNrT0EwRn }I SS ECRLVEEA NI TA NWDA RTMCHOEN GFRLAATGU L'
swap  'AITSI O0NxSV 0B1ADK{EwR3 1TgHhE_ tChO3U_NcTrE0Rw nI}S  SCELREVAEN  IATN DW ATRCMOHNEG RFALTAUGL '
shift 11 'LTEDT Z0YiDG 0M1LOV{PhC3 1ErSsP_ eNsZ3F_YnEcP0Ch yT}D  DNPWCPGLPY  TLEY OH LECNXZSYPR CQLWELFRW '
reverse  ' WRFLEWLQC RPYSZXNCEL HO YELT  YPLGPCWPND  D}Ty hC0PcEnY_F3ZsNe _PsSrE1 3ChP{VOL1M0 GDiY0Z TDETL'
note: 'CONGRATULATIONS BAKER THE COUNTER IS CLEAN AND THE FLAG IS 0xV01D{w31gh_th3_cr0wn} SERVE IT WARM'
```


Solution

Operations (in order) used to wrap up the message: weave, rotate-left-17, swap, shift-11 and reverse.

Recovered message:

CONGRATULATIONS BAKER THE COUNTER IS CLEAN AND THE FLAG IS 0xV01D{w31gh_th3_cr0wn} SERVE IT WARM

Note

Checksums were stored following each operation. Hence, each layer can be analysed separately and all possible orders and values do not have to be tested.
