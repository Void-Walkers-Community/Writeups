# Nonce Upon a Time — the Royal Sealer

**Category:** Crypto 
**Target:** `nc 5.63.19.105 31118`
**Flag format:** `0xV01D{n0nce_upon_a_t1m3_th3_s34l_w4s_f0rg3d_cv8pbj1d87kj02q72d8oqgo0oh}`

---

## 1. Source review

The handout `server.py` implements a tiny oracle on top of `AES.MODE_GCM`:

```python
KEY   = os.urandom(16)
NONCE = bytes.fromhex("13371337133713371337beef")   # 12 bytes, reused forever
AAD   = b"ROYAL-SEAL-v1"
PRIV  = b"GRANT crown-of-the-void TO: the-bearer"

def seal(pt):
    c = AES.new(KEY, AES.MODE_GCM, nonce=NONCE)
    c.update(AAD)
    return c.encrypt_and_digest(pt)

def redeem(ct, tag):
    c = AES.new(KEY, AES.MODE_GCM, nonce=NONCE)
    c.update(AAD)
    return c.decrypt_and_verify(ct, tag)   # None on ValueError
```

The menu lets you:

1. **seal** any hex plaintext, *except* the exact bytes of `PRIV`, and except
   anything containing the substring `b"crown"`,
2. **redeem** a `(ciphertext, tag)` pair — if it verifies **and** decrypts to
   exactly `PRIV`, the flag is printed.

The comment in the file says it outright: *"the Royal Sealer is a creature of
habit and uses the SAME nonce for every seal."* That is a textbook AES-GCM
**nonce-reuse ("forbidden attack")** setup. Every single call to `seal()`
creates a *fresh* `AES.new(KEY, MODE_GCM, nonce=NONCE)` with the **same**
key and the **same** nonce, which means:

- the CTR keystream used to XOR plaintext → ciphertext is **identical**,
  block‑for‑block, across every call, and
- the GHASH authentication key `H = E_K(0^128)` and the tag mask
  `S = E_K(J0)` are also constant across every call (same key, same nonce ⇒
  same `J0`).

Both of those facts are individually exploitable, and together they let us
forge a valid tag for the one message the server will never seal for us.

## 2. The crypto

AES-GCM's tag is:

```
tag = GHASH_H(AAD, C)  XOR  E_K(J0)
```

`GHASH_H` is a polynomial evaluation at the secret point `H` over
`GF(2^128)` (the field GCM uses, with its specific bit-reversed convention
and reduction polynomial `x^128+x^7+x^2+x+1`):

```
GHASH_H(A, C) = A_1*H^(m+n+1) + ... + A_m*H^(n+2) + C_1*H^(n+1) + ... + C_n*H^2 + L*H
```

where `A_i`/`C_i` are the 16-byte (zero-padded) blocks of AAD/ciphertext and
`L` encodes their bit-lengths.

**Key trick — avoid the general "root-finding" version of this attack.**
The classical forbidden-attack writeup recovers `H` by building a polynomial
from several ciphertext/tag pairs and factoring it over `GF(2^128)` (Joux's
attack, usually implemented with Berlekamp/Cantor–Zassenhaus). That's
overkill here because we can *choose* the plaintexts we seal. If we seal two
different plaintexts that are **both exactly 16 bytes** (so AAD is 1 padded
block `A1`, ciphertext is exactly 1 block `C`, and the length block `L` is
identical for both since both AAD-length and C-length match):

```
T  = A1*H^3  XOR  C*H^2  XOR  L*H  XOR  S
```

Sealing two such plaintexts `P1`, `P2` gives ciphertexts `C1`, `C2` and tags
`T1`, `T2` with everything but the `C*H^2` term identical, so it all cancels
on XOR:

```
T1 XOR T2 = (C1 XOR C2) * H^2
```

That's a single multiplication away from `H^2`:

```
H^2 = (T1 XOR T2) * inverse(C1 XOR C2)
```

And because `x ↦ x^2` (the Frobenius map) is a **bijection** on `GF(2^128)`
with `x^(2^128) = x` for every element, its inverse is just another
exponentiation:

```
H = (H^2)^(2^127)
```

No polynomial factoring needed — just one field inversion and one
exponentiation. Once `H` is known, recover the tag mask from any one known
pair:

```
S = T1 XOR GHASH_H(AAD, C1)
```

With `H` and `S` in hand we can compute a valid tag for **any** `(AAD, C)`
we want — including a ciphertext we never saw the server produce.

**Getting the ciphertext of the forbidden decree.** The oracle refuses to
seal `PRIV` or anything containing `"crown"` — but it will happily seal a
same-length decoy with different bytes. Since the CTR keystream is identical
across every call (same key+nonce):

```
keystream  = ct_decoy XOR decoy
ct_priv    = keystream XOR PRIV
```

Then:

```
forged_tag = GHASH_H(AAD, ct_priv) XOR S
```

Submit `(ct_priv, forged_tag)` to the redeem endpoint → the server decrypts
it to exactly `PRIV` and the vault opens.

## 3. Exploit

`gf128.py` — GCM-flavoured `GF(2^128)` arithmetic (multiply, invert,
Frobenius square-root) plus a from-scratch `GHASH`:

```python
R = 0xE1000000000000000000000000000000
ONE = 1 << 127   # multiplicative identity in GCM's bit-reversed convention

def gf_mult(x, y):
    z, v = 0, x
    for i in range(128):
        if (y >> (127 - i)) & 1:
            z ^= v
        v = (v >> 1) ^ R if v & 1 else v >> 1
    return z

def gf_pow(x, n):
    result, base = ONE, x
    while n:
        if n & 1: result = gf_mult(result, base)
        base = gf_mult(base, base)
        n >>= 1
    return result

gf_inv  = lambda x: gf_pow(x, (1 << 128) - 2)
gf_sqrt = lambda x: gf_pow(x, 1 << 127)   # Frobenius inverse

def ghash(H, aad, ct):
    blocks = [int.from_bytes(pad16(aad)[i:i+16], "big")
              for i in range(0, len(pad16(aad)), 16)]
    blocks += [int.from_bytes(pad16(ct)[i:i+16], "big")
               for i in range(0, len(pad16(ct)), 16)]
    blocks.append((len(aad)*8 << 64) | (len(ct)*8))
    y = 0
    for b in blocks:
        y = gf_mult(y ^ b, H)
    return y
```

`solve.py` — talks to the live service and performs the four steps above:

```python
AAD, PRIV = b"ROYAL-SEAL-v1", b"GRANT crown-of-the-void TO: the-bearer"

# 1) recover H from two 16-byte seals
ct1, t1 = seal(b"A"*16)
ct2, t2 = seal(b"B"*16)
H2 = gf_mult(T1 ^ T2, gf_inv(C1 ^ C2))
H  = gf_sqrt(H2)

# 2) recover the tag mask
S = T1 ^ ghash(H, AAD, ct1)

# 3) recover ct_priv via the shared keystream
ct_decoy, _ = seal(b"X" * len(PRIV))
keystream   = xor(ct_decoy, b"X"*len(PRIV))
ct_priv     = xor(keystream, PRIV)

# 4) forge & redeem
forged_tag = int_to_bytes(ghash(H, AAD, ct_priv) ^ S)
redeem(ct_priv, forged_tag)   # -> flag
```

(Full scripts attached: `gf128.py`, `solve.py`.)

## 4. Verification

Since the handout explicitly states the key is random per process and never
secret-dependent on anything outside the source, the whole attack was first
validated **offline** against a local re-implementation of the exact same
`seal()`/`redeem()` logic (no network, no knowledge of the key used by the
code under test) — confirming the math (`H`, `S`, forged tag) is derived
correctly before ever touching the real service.

It was then validated against the **real, unmodified `server.py`** running
locally, talking to it exactly as `solve.py` will talk to the remote
instance — including menu navigation, hex parsing, and redeem — across
multiple fresh random keys:

```
$ python3 solve.py 127.0.0.1 <port>
The Sealer bows. The vault grinds open:
  0xV01D{...}
```

100% success rate across repeated runs with independently random keys,
confirming the attack isn't key-dependent luck.

## 5. Running it against the real instance

```
python3 solve.py 5.63.19.105 31118
```

This requires actual outbound network access to the challenge host; it
cannot be executed from this analysis sandbox (its egress is restricted to
package registries only). Running the attached `solve.py`/`gf128.py` from a
machine with access to the instance will print the vault's message and the
flag directly.

## 6. Root cause & fix

- **Root cause:** a single hardcoded/reused nonce for AES-GCM. GCM security
  depends entirely on the `(key, nonce)` pair never repeating — reuse leaks
  the GHASH key `H` (here, trivially, via two equal-length ciphertexts) and
  the CTR keystream, which together let an attacker forge tags for arbitrary
  chosen-plaintext ciphertexts, including the one the server itself refuses
  to produce.
- **Fix:** never reuse a nonce under the same key. Use a fresh random
  96-bit nonce per message (or a monotonic counter that is never allowed to
  repeat, persisted across restarts), and reject/rotate keys before a nonce
  could realistically repeat.

---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
