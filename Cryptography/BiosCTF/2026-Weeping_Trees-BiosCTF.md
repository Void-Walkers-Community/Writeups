# Weeping Trees — bi0sCTF writeup

**Author:** `hackerayu`
**Flag:** `bi0sCTF{h4s_i7_b33n_s0_l0ng_ymir}`

**Category:** crypto

---

## 0. TL;DR

The server gives us 24 leaked ACD-style tokens and 72 DPF public keys (48 of them
hidden). The attack is a five-stage chain:

1. **Recover `q1` and the 24 echo prefixes** from the token ratios with a scaled
   simultaneous-Diophantine lattice (LLL).
2. **Recover the 64-bit PRNG seed** from the 768 known echo bits with a SAT
   solver (CryptoMiniSat).
3. **Regenerate all 144 roots** (`SHAKE256(PRNG bytes)`) for the 72 voices.
4. **Recover the hidden slots and 16-byte messages** from the DPF correction
   words, bit by bit.
5. **Rebuild the seal** and XOR-decrypt the vault.

The two easy-to-miss details are:

* the shortest lattice vector can appear as a **negated** basis row, and
* the DPF correction word `s_cw` is for the **non-kept** child, not the kept one.

---

## 1. Challenge overview

`chall.py` creates 72 “voices”:

* **voices 0..23** are *flagged*: their tokens are exposed via `strip i`;
* **voices 24..71** are *hidden*: only their DPF key is exposed via `cmd i`;
* `vault` returns the encrypted flag.

The flag is encrypted with a SHAKE-256 stream derived from the hidden messages:

```python
seal = sha256(b"".join(msgs[N_FLAGGED:])).digest()
enc  = bytes(a ^ b for a, b in zip(FLAG, shake_256(seal).digest(len(FLAG))))
```

So the goal is to recover the 48 hidden 16-byte messages `msgs[24:72]`.
Each message is the DPF payload (`beta`) of one hidden voice.

The oracle:

| command | meaning |
|---|---|
| `1` | metadata (constants) |
| `2 i` | DPF public key for voice `i` (`cws`, `cw_last`) |
| `3 i` | token for flagged voice `i < 24` |
| `4` | encrypted flag (`SEALED`) |

The DPF key JSON is `{"cws": [[s_cw.hex(), tL_cw, tR_cw], ...], "cw_last": ...}`.

---

## 2. The primitives

### 2.1 PRNG (`prng.py`)

A 64-bit LFSR with a nonlinear output filter:

```python
W = 64
L_TAPS = (0, 1, 3, 4)
F_TAPS = (0, 13, 27, 42, 58)
F_TT   = 0xF8898537

def clock(self):
    z = f([self.s[i] for i in F_TAPS])      # 5-bit truth table
    sus = 0
    for i in L_TAPS:
        sus ^= self.s[i]
    self.s = self.s[1:] + [sus]
    return z
```

The feedback recurrence is

```
s[t+64] = s[t] ^ s[t+1] ^ s[t+3] ^ s[t+4]
```

i.e. characteristic polynomial `P(x) = x^64 + x^4 + x^3 + x + 1`.
The filter has algebraic degree 3 (16 truth-table minterms, no linear terms,
maximum Walsh correlation 0.25). That makes a plain linear/correlation attack
awkward, while a SAT solver handles it well.

`build()` consumes the PRNG as follows:

```python
echoes = [rng.getint(40) for _ in range(24)]          # 24 * 40 = 960 clocks
for a, m in zip(slots, msgs):                         # 72 voices
    root0 = shake_256(rng.getbytes(16)).digest(16)    # 128 clocks
    root1 = shake_256(rng.getbytes(16)).digest(16)    # 128 clocks
    keys.append(dpf.gen(a, m, root0, root1)[0])
```

### 2.2 Tokens

For each of the 24 flagged voices, an echo `e` is a 40-bit PRNG output. Then:

```python
q = (1 << 127) | ((e >> 8) << 95) | randbits(95)
r = randbits(1016)
t = MOD * q + r
```

where `MOD` is a 1024-bit odd integer. So:

```
q_i = 2^127 + E_i * 2^95 + u_i,     0 <= u_i < 2^95,   E_i = e_i >> 8 (32 bits)
t_i = MOD * q_i + r_i,              0 <= r_i < 2^1016
```

The top 32 bits of the 40-bit echo are hidden inside the 128-bit `q`, and the
low 8 bits of the echo are discarded.

### 2.3 DPF (`dpf.py`)

`G(seed)` expands a 16-byte seed to two children:

```python
out = shake_256(seed).digest(34)
return out[:16], out[32] & 1, out[16:32], out[33] & 1   # sL, tL, sR, tR
```

`gen(alpha, beta, root0, root1)` runs 32 levels. At each level the bit of
`alpha` selects a side. Crucially, the correction word is the XOR of the
**non-kept** children:

```python
keep = (alpha >> (31 - i)) & 1
sL, tL, sR, tR = zip(G(s[0]), G(s[1]))

s_cw = xor(sL[0], sL[1]) if keep else xor(sR[0], sR[1])
t_cw = (tL[0]^tL[1]^keep^1, tR[0]^tR[1]^keep)

ns, nt = (sR, tR) if keep else (sL, tL)       # kept side
for b in (0, 1):
    s[b] = xor(ns[b], s_cw) if t[b] else ns[b]
    t[b] = nt[b] ^ (t[b] & t_cw[keep])

cw_last = xor(xor(beta, s[0]), s[1])
```

The server stores `key0 = (root0, cws, cw_last)` and throws `root0` away in the
JSON, but both roots are deterministic once the PRNG seed is known.

DPF correctness:

```
evaluate(0, key0, x) ^ evaluate(1, key1, x) = beta   if x == alpha
                                            = 0      otherwise
```

This gives a perfect end-to-end check for every recovered message.

---

## 3. Step 1 — recover `q1` and the 24 echo prefixes

### 3.1 The ratio equation

From

```
t_i = MOD*q_i + r_i
```

we get

```
t_i / t_1 = (q_i / q_1) * (1 + O(2^-134))
```

because `r_i / (MOD*q_i) <= 2^1016 / (2^1023 * 2^127) = 2^-134`.

Equivalently, for the true `q1` and `q_i`:

```
|q1*t_i - q_i*t_1| = |q1*r_i - q_i*r_1| < 2^1145
```

and in practice the maximum over `i` is about `2^1143`. A random `q1` produces
residuals of size `~t_1 ~ 2^1151`, so the true vector is about 7–8 bits shorter
than a spurious one. This is a simultaneous Diophantine approximation (SDA)
problem: find a 128-bit `q1` such that `q1*t_i/t_1` is extremely close to an
integer for all `i`.

Individual continued fractions are not enough: the denominators grow past
`2^385`, while we need a denominator of size `2^128`.

### 3.2 The lattice

Scale the tokens so that LLL runs in seconds:

```python
K = 900
ts = [t >> K for t in tokens]
B  = 1 << (1016 - K)          # 2^116
```

Build a 24-dimensional lattice with rows:

```
row 0      : [ ts_1, ts_2, ..., ts_23, B ]
row j+1    : [ 0, ..., 0, -ts_0, 0, ..., 0 ]     (-ts_0 in coordinate j)
```

A lattice vector with coefficients `(q1, x_1, ..., x_23)` is

```
[ q1*ts_1 - x_1*ts_0, ..., q1*ts_23 - x_23*ts_0, q1*B ].
```

For `x_i = q_{i+1}` this is exactly

```
[ (q1*t_{i+1} - q_{i+1}*t_1)/2^900 + tiny, ..., q1*B ].
```

The truncation error is only `O(q) ~ 2^128`, negligible against the `2^244`
residuals. The true target vector has norm `~2^245`; a wrong `q1` gives
coordinates `~2^251`.

Sympy’s `Matrix.lll(delta=0.99)` reduces this 24×24 integer matrix in about
5.4 s. In our run the true vector appeared as the **shortest row, up to sign**. The sign
matters: in our dump the target was exactly `-row[0]`, and an extraction that
only tested positive last coordinates silently discarded it.

```python
from sympy import Matrix, QQ

R = Matrix(basis).lll(delta=QQ(99, 100))
red = [[int(x) for x in R.row(i)] for i in range(24)]

cands = []
for row in red:
    for sgn in (1, -1):
        last = sgn * row[-1]
        if last % B:
            continue
        q1 = last // B
        if not (1 << 127) <= q1 < (1 << 128):
            continue
        qs  = [(q1 * t + tokens[0] // 2) // tokens[0] for t in tokens]
        err = max(abs(q1 * tokens[i] - qs[i] * tokens[0]) for i in range(24))
        cands.append((err, q1, qs))
```

For the real dump this produced 7 candidates; the shortest had
`max |q1*t_i - q_i*t_1|` of 1144 bits, while all others were 1145–1146 bits.
That shortest candidate was the true `q1`:

```
q1 = 190258867251761990424977944836738233678
```

Then:

```python
q_i = round(q1 * t_i / t_1)
E_i = (q_i - 2^127) >> 95          # 32-bit echo prefix
```

The 24 `E_i` are the known PRNG output bits. The result was saved to
`q1_echoes.json`.

---

## 4. Step 2 — recover the PRNG seed

### 4.1 What is known

The echoes are 40 consecutive PRNG bits each. The token keeps the **first 32**
of each 40-bit block:

```
known positions:  40*i + j   for i = 0..23, j = 0..31     (768 bits)
unknown:          40*i + 32..39                            (192 bits)
```

768 bits is far more than the 64-bit state, so the seed should be unique.

### 4.2 SAT encoding

The state evolution is linear; only the filter output is nonlinear. We encode:

* 64 Boolean variables `x[0..63]` for the initial state.
* For every time `t` and every filter tap `p`, a Boolean `b[t][p]` defined by a
  **linear form** of the seed. Precompute the 64-bit mask of state bit `p` at
  time `t`:

```python
masks = [[1 << i for i in range(64)]]
for t in range(960):
    m = masks[-1]
    masks.append(m[1:] + [m[0] ^ m[1] ^ m[3] ^ m[4]])
```

  Then add the XOR clause

```
b[t][p] = XOR { x[i] : bit i of masks[t][p] is 1 }
```

* For every known output bit, forbid the 16 five-bit patterns for which
  `F_TT` is 0. If `row = [b[t][p] for p in F_TAPS]`, then for each pattern `v`
  with `((F_TT >> v) & 1) == 0`, add the clause

```
(row[0] != v0) OR (row[1] != v1) OR ... OR (row[4] != v4)
```

This is 64 + 4800 Boolean variables, 4800 XOR clauses and 768·16 = 12288 CNF
clauses.

### 4.3 Solving

CryptoMiniSat (`pycryptosat`) handles the XOR constraints natively. The real
instance was solved with 2 threads in about 30 seconds:

```python
import pycryptosat
s = pycryptosat.Solver(threads=2)
# ... add_xor_clause(...) and add_clause(...) ...
sat, model = s.solve()
```

Recovered seed:

```
seed = 0x30d4007aa294783f
```

Verification: re-run the PRNG from this seed and regenerate the 24 echoes; all
24 32-bit prefixes match the `E_i` recovered from the tokens.

A Z3 encoding was tried first (smaller model, 64 + 4800 variables), and it
solved the synthetic instance but did not finish the real instance within 50 s.
CryptoMiniSat’s native XOR reasoning was the decisive improvement.

---

## 5. Step 3 — regenerate the roots

After the 24 echoes the PRNG has advanced `24*40 = 960` clocks. Then each voice
consumes two 128-bit outputs, each hashed to a 16-byte root:

```python
rng = PRNG([(seed >> i) & 1 for i in reversed(range(64))])
for _ in range(24):
    rng.getint(40)

roots = []
for i in range(72):
    r0 = shake_256(rng.getbytes(16)).digest(16)
    r1 = shake_256(rng.getbytes(16)).digest(16)
    roots.append((r0, r1))
```

`roots[i]` is the `(root0, root1)` pair used by `dpf.gen` for voice `i`.

---

## 6. Step 4 — recover the hidden DPF slots and messages

### 6.1 The correction word is for the non-kept child

At each level, `gen` computes the two children of both parties and keeps the
side selected by the `alpha` bit. The correction word is the XOR of the
**other** side:

| `keep` | kept side | `s_cw` | `t_cw` |
|---|---|---|---|
| 0 | left (`sL`) | `sR0 ^ sR1` | `(tL0^tL1^1, tR0^tR1)` |
| 1 | right (`sR`) | `sL0 ^ sL1` | `(tL0^tL1, tR0^tR1^1)` |

So the recovery rule is:

```python
if s_cw == sR0 ^ sR1:
    keep = 0
    assert (tL_cw, tR_cw) == (tL0^tL1^1, tR0^tR1)
elif s_cw == sL0 ^ sL1:
    keep = 1
    assert (tL_cw, tR_cw) == (tL0^tL1, tR0^tR1^1)
else:
    raise ValueError("correction word does not match")
```

Then update both parties exactly as `gen` does, and continue. After 32 levels:

```python
beta = xor(xor(cw_last, s[0]), s[1])
```

### 6.2 The pitfall

A natural but wrong first attempt is to compare `s_cw` with the **kept** child,
i.e. “if `s_cw == sL0^sL1` then `keep = 0`”. That inverts the alpha bit: the
level-0 `s_cw` still matches (because it is the opposite side’s XOR), but the
state update follows the wrong child and level 1 immediately fails. Matching
both `s_cw` and the full `(tL_cw, tR_cw)` tuple removes the ambiguity.

### 6.3 Verification

For every hidden voice `i = 24..71`:

```python
key0 = (roots[i][0], cws, cw_last)
key1 = (roots[i][1], cws, cw_last)
check = dpf.evaluate(0, key0, alpha) ^ dpf.evaluate(1, key1, alpha)
assert check == beta
```

All 48 voices passed. The recovered messages form `msgs[24:72]`.

---

## 7. Step 5 — decrypt the flag

```python
seal = sha256(b"".join(msgs[24:72])).digest()
enc  = bytes.fromhex(vault["SEALED"])
flag = bytes(a ^ b for a, b in zip(enc, shake_256(seal).digest(len(enc))))
```

Output:

```
FLAG bi0sCTF{h4s_i7_b33n_s0_l0ng_ymir}
```

---

## 8. Dead ends and lessons

* **H2 — linear algebra on the DPF correction words.**
  We tried to express `cw_last` (and the `cws`/`t` bits) as a linear system over
  GF(2) and solve directly for the root/message bits. Rank test: 4289 features,
  and 128/128 target bits were outside the span. Rejected.

* **Continued fractions on individual token ratios.**
  The denominators grow beyond `2^385`; we need a denominator of size `2^128`.
  Rejected in favour of the 24-dimensional lattice.

* **Unscaled LLL.**
  Sympy’s LLL on 1152-bit entries timed out at 30 s. Scaling by `2^900` makes
  the matrix small enough for a 5.4 s reduction, and the truncation error is
  negligible (`2^128` vs `2^244`).

* **`fpylll` installation.**
  The pip install failed in this environment; sympy’s pure-Python LLL was
  sufficient after scaling.

* **Z3.**
  A compact encoding (64 + 4800 variables) solved the synthetic instance but
  returned `unknown` on the real instance after 50 s. CryptoMiniSat solved the
  real one in ~30 s.

* **Lattice sign bug.**
  The true SDA vector was `-row[0]`. The first extractor only tested
  `last // B` for positive `last`, so it discarded the real `q1` and kept only
  spurious rows. Testing both `row` and `-row` fixed it.

* **DPF kept/non-kept bug.**
  `s_cw` is the correction word for the **non-kept** child. Comparing it with
  the kept child inverts the first alpha bit and desynchronises the whole
  state. This was the last bug before the flag.

---

## 9. Artifacts

| file | contents |
|---|---|
| `dump.json` | 24 tokens, 72 DPF keys, encrypted vault |
| `q1_echoes.json` | recovered `q1`, `q_i`, 24 echo prefixes |
| `seed.json` | recovered PRNG seed |
| `solved.json` | recovered alphas, 48 messages, flag hex |
| `enum_try.py` | scaled SDA lattice prototype |
| `writeup.md` | this writeup |

Minimal reproduction order:

1. `grab.py` (or the oracle) → `dump.json`
2. `enum_try.py`-style LLL → `q1_echoes.json`
3. SAT model → `seed.json`
4. regenerate roots, recover `alpha`/`beta` for voices 24..71
5. `sha256` seal → `shake_256` XOR → flag

---

## 10. Flag

```
bi0sCTF{h4s_i7_b33n_s0_l0ng_ymir}
```

---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
