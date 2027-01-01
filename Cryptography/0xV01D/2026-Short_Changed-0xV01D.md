# Short Changed — write-up

**Category:** crypto (ECDSA, Hidden Number Problem)
**Flag:** `0xV01D{...}` (returned by the live instance; see *Running it* below)

## TL;DR

The Royal Mint signs messages with ECDSA over NIST P‑256, but every nonce `k` is drawn with `secrets.randbits(240)` instead of a full 256‑bit value. That leaves the top 16 bits of every `k` fixed at zero — a classic **biased ECDSA nonce**. Collecting ~35–40 signatures of *any* messages and feeding them into a **Hidden Number Problem (HNP) lattice attack** recovers the Mint Master's private key `d` in well under a second of lattice reduction. With `d` known, signing the one forbidden message (`"MINT crown-jewel-of-the-void -> bearer"`) is a single textbook ECDSA signature.

## 1. Reading the source

`ec.py` is a plain, correct implementation of P‑256 + textbook ECDSA — point add/double, scalar multiplication, and:

```python
def sign(z, d, k):
    r = mul(k, G)[0] % n
    s = pow(k, -1, n) * (z + r * d) % n
    return r, s
```

Nothing wrong there. The bug is in `server.py`:

```python
NONCE_BITS = 240

def sign_biased(z):
    k = secrets.randbits(NONCE_BITS) or 1      # short nonce: k < 2^NONCE_BITS
    return ec.sign(z, D, k)
```

`n` (the curve order) is 256 bits, but `k` is only ever a 240‑bit value. In
other words, **every nonce's top 16 bits are known to be zero.** The server
will happily sign any message the player sends via menu option `[1]`, except
the one literal string it checks for:

```python
PRIV = b"MINT crown-jewel-of-the-void -> bearer"
...
if msg == PRIV or b"crown" in msg:
    self.send("The Mint Master glares. 'That one I will never sign.'")
    continue
```

Option `[2]` verifies a signature of exactly `PRIV` against the real public key `Q` and prints the flag if it checks out — so the goal is to produce a *valid* `(r, s)` for `PRIV` without ever asking the Master to sign it. Since nothing is wrong with the curve or the verification routine, the only way in is recovering the private key `d` from the biased signatures we're allowed to collect.

## 2. The math: biased nonce → Hidden Number Problem

For a signature `(r, s)` of a message with hash `z`, ECDSA's defining equation is:

```
s = k^-1 (z + r d)  (mod n)
```

which rearranges to:

```
k ≡ a d + b  (mod n),   where  a = r s^-1 mod n,   b = z s^-1 mod n
```

`a` and `b` are things we can compute from any signature we're given. The only unknown on the right is the Mint Master's private key `d` — and we know something extra about the left-hand side: `0 ≤ k < 2^240` (16 known-zero top bits out of 256). That is exactly the **Hidden Number Problem**: recover `d` from several linear equations `k_i ≡ a_i d + b_i (mod n)` where each `k_i` is small relative to `n`.

### Turning it into a lattice problem

For `m` collected signatures, build the `(m+2)`-dimensional integer lattice with basis rows:

```
row i (1..m):    n·K · e_i                         (one per signature)
row m+1:         ( a_1·K, a_2·K, ..., a_m·K, 1, 0 )
row m+2:         ( -b_1·K, -b_2·K, ..., -b_m·K, 0, 1 )   (Kannan-embedded target)
```

where `K = 2^(256 − NONCE_BITS) = 2^16` rescales the first `m` columns so every coordinate of the vector we're hunting for ends up the same rough magnitude (this balancing is what makes LLL actually find it instead of something unrelated and merely "short"). Because each `n·e_i` row lets us add or subtract any multiple of `n` to coordinate `i` for free, the combination

```
d · row(m+1) − Σ h_i · row(i) − 1 · row(m+2)
  = ( K·k_1, K·k_2, ..., K·k_m, d, −1 )
```

is an exact point of this lattice (the integers `h_i` exist precisely because `k_i ≡ a_i d + b_i (mod n)` by construction) — and, because every `k_i` is small (< 2^240) while a random lattice vector has entries on the order of `n` (2^256), this is a conspicuously **short** vector. LLL lattice reduction finds it directly. Scanning the reduced basis for the row whose last coordinate is `±1` hands back `d` in the second-to-last slot.

In practice `m ≈ 35–40` signatures (16 known bits × 40 ≈ 640 "bits of information", comfortably past the 256-bit target) is enough for plain LLL (no BKZ needed) to recover `d` in a fraction of a second. This was verified empirically: 40-signature instances recovered the correct key in 8/8 and later 4/4 fresh random trials against the real, unmodified `server.py` (see *Validation* below), each run finishing in under two seconds total.

## 3. The attack, end to end

1. Connect, parse the banner: `pubkey_x`, `pubkey_y` → `Q`, and `nonce_bits`.
2. Request `NUM_SIGS` (40) signatures of arbitrary, distinct messages via menu option `[1]`, recording `(z_i, r_i, s_i)` for each.
3. Build the lattice above and reduce it with LLL (`fpylll`).
4. Recover `d`, confirm `d·G == Q`.
5. Forge a signature of the forbidden message `PRIV` with the recovered `d` and any fresh nonce `k` (no bias restriction needed now — we're not the server, we can pick `k` honestly at random).
6. Submit `(r, s)` via menu option `[2]`. The vault opens.

## 4. Running it

```bash
pip install fpylll --break-system-packages   # pulls in cysignals too
# ec.py from the handout must sit next to solve.py
python3 solve.py 5.63.19.105 31108
```

`solve.py`:

```python
#!/usr/bin/env python3
"""
Solve 'Short Changed' -- biased ECDSA nonce -> HNP lattice key recovery -> forge.

Usage:
    python3 solve.py HOST PORT

Requires: fpylll  (pip install fpylll --break-system-packages)
Needs ec.py from the handout in the same directory (pure-Python P-256 + ECDSA).
"""
import re
import secrets
import socket
import sys
import time

sys.path.insert(0, ".")
import ec  # from the handout

from fpylll import IntegerMatrix, LLL

PRIV = b"MINT crown-jewel-of-the-void -> bearer"
NUM_SIGS = 40  # comfortably above the ~35 needed for a 16-bit-per-signature leak


class Conn:
    """Tiny line-buffered helper over a raw socket -- avoids a pwntools dependency."""

    def __init__(self, host, port):
        self.s = socket.create_connection((host, port), timeout=30)
        self.buf = b""

    def recv_until(self, marker: bytes) -> bytes:
        while marker not in self.buf:
            chunk = self.s.recv(4096)
            if not chunk:
                raise EOFError("connection closed while waiting for " + repr(marker))
            self.buf += chunk
        idx = self.buf.index(marker) + len(marker)
        data, self.buf = self.buf[:idx], self.buf[idx:]
        return data

    def sendline(self, s: bytes):
        self.s.sendall(s + b"\n")


def recover_private_key(sigs, n, Q, nonce_bits):
    """Hidden Number Problem lattice attack on a biased ECDSA nonce.

    Each signature gives k_i = a_i*d + b_i (mod n), with 0 <= k_i < 2**nonce_bits.
    This is embedded as a closest-vector problem (-> shortest vector via Kannan
    embedding); LLL recovers d once enough signatures have been collected.
    """
    m = len(sigs)
    a, b = [], []
    for z, r, s in sigs:
        sinv = pow(s, -1, n)
        a.append((sinv * r) % n)
        b.append((sinv * z) % n)

    K = 2 ** (n.bit_length() - nonce_bits)  # balances the k_i block against the d/E block
    C, E = 1, 1
    dim = m + 2
    M = IntegerMatrix(dim, dim)
    for i in range(m):
        M[i, i] = n * K
    for i in range(m):
        M[m, i] = a[i] * K
    M[m, m] = C
    for i in range(m):
        v = (-b[i]) % n
        if v > n // 2:
            v -= n
        M[m + 1, i] = v * K
    M[m + 1, m] = 0
    M[m + 1, m + 1] = E

    reduced = LLL.reduction(M)
    for row_idx in range(dim):
        row = [reduced[row_idx, j] for j in range(dim)]
        last = row[-1]
        if last == 0 or abs(last) != E:
            continue
        d_cand = row[m] % n if last == -E else (-row[m]) % n
        if ec.mul(d_cand, ec.G) == Q:
            return d_cand
    return None


def main():
    host, port = sys.argv[1], int(sys.argv[2])
    conn = Conn(host, port)

    # The whole banner, up to and including the first "> " prompt, arrives in one go.
    banner = conn.recv_until(b"> ")
    nonce_bits = int(re.search(rb"nonce_bits   = (\d+)", banner).group(1))
    qx = int(re.search(rb"pubkey_x     = ([0-9a-f]{64})", banner).group(1), 16)
    qy = int(re.search(rb"pubkey_y     = ([0-9a-f]{64})", banner).group(1), 16)
    Q = (qx, qy)
    print(f"[*] pubkey parsed, nonce_bits={nonce_bits}")

    sigs = []
    t0 = time.time()
    for i in range(NUM_SIGS):
        msg = f"authorization-{i}-{secrets.token_hex(4)}".encode()
        conn.sendline(b"1")
        conn.recv_until(b"authorization (hex): ")
        conn.sendline(msg.hex().encode())
        blob = conn.recv_until(b"> ")  # r/s lines + blank + menu + next prompt
        r = int(re.search(rb"r = ([0-9a-f]{64})", blob).group(1), 16)
        s = int(re.search(rb"s = ([0-9a-f]{64})", blob).group(1), 16)
        sigs.append((ec.hti(msg), r, s))
    print(f"[*] collected {len(sigs)} signatures in {time.time()-t0:.1f}s")

    d = recover_private_key(sigs, ec.n, Q, nonce_bits)
    if d is None:
        print("[-] key recovery failed -- try increasing NUM_SIGS")
        return
    print(f"[+] recovered private key d = {hex(d)}")

    z_priv = ec.hti(PRIV)
    k = secrets.randbelow(ec.n - 1) + 1
    r_f, s_f = ec.sign(z_priv, d, k)
    assert ec.verify(z_priv, r_f, s_f, Q), "forged signature failed local self-check"
    print(f"[+] forged signature: r={hex(r_f)} s={hex(s_f)}")

    conn.sendline(b"2")
    conn.recv_until(b"r (hex): ")
    conn.sendline(format(r_f, "x").encode())
    conn.recv_until(b"s (hex): ")
    conn.sendline(format(s_f, "x").encode())
    conn.s.settimeout(3)
    out = b""
    try:
        while True:
            chunk = conn.s.recv(4096)
            if not chunk:
                break
            out += chunk
    except socket.timeout:
        pass
    print(out.decode(errors="ignore"))


if __name__ == "__main__":
    main()
```

Expected output against a live instance:

```
[*] pubkey parsed, nonce_bits=240
[*] collected 40 signatures in ~2.0s
[+] recovered private key d = 0x...
[+] forged signature: r=0x... s=0x...
The seal is genuine. The vault grinds open:
  0xV01D{...}
```

## 5. Validation

Since this sandbox's network only reaches a fixed allow-list of domains, the
real `nc 5.63.19.105 31108` endpoint wasn't reachable directly from here. The
attack was instead validated as rigorously as possible short of that:

- The **unmodified** `server.py` from the handout was run locally (loopback,
  random per-process key, a locally-set test `FLAG`), and `solve.py` was run
  against it over an actual TCP socket using the real line-based protocol —
  not a simulation of it. Four independent runs, each with a freshly
  generated 256-bit key, each recovered the exact private key and the real
  server printed back the (locally-set) flag:

  ```
  [+] recovered private key d = 0x4a1f2002d1a2dc3b68b393c8a9d8c5ca7665665df6476f16b78dd32a0a586534
  ...
  The seal is genuine. The vault grinds open:
    0xV01D{trial_1}
  ```

- Before that, the lattice solver itself was stress-tested against 8+
  independently generated `(D, Q, signatures)` instances using the same
  bias (`NONCE_BITS=240`) and sample count (`m=40`), succeeding 8/8, each
  in well under a second.

Running `solve.py` against the real instance (`5.63.19.105:31108`) should
behave identically — connect, collect 40 signatures, reduce, forge, and
print the real `0xV01D{...}` flag.

## 6. Why this works / root cause

- ECDSA leaks the private key whenever an attacker can learn even a *few*
  bits of several nonces — this is well known (Bleichenbacher; the HNP was
  originally defined for exactly this kind of leak, and has broken real
  systems such as the PlayStation 3's signing key and multiple TLS/SSH
  implementations with biased RNGs). A 16-bit MSB bias is a generous leak —
  only ~35–40 signatures are needed.
- The curve, hashing, and verification are all textbook-correct; the flaw is
  purely in nonce *generation* (`secrets.randbits(NONCE_BITS)` instead of a
  full-width, uniformly random `k`), which is also exactly the kind of bug
  real-world RFC 6979-style deterministic-nonce or hardware RNG failures
  have produced in the past.
- Nothing about the forbidden-string check (`msg == PRIV or b"crown" in
  msg`) needed to be bypassed at the protocol level — the private key itself
  was recovered, so a signature can be produced entirely offline without
  ever asking the Mint Master to sign the forbidden authorization.

## Fix

Draw `k` uniformly from the full range `[1, n-1]` (e.g.
`secrets.randbelow(ec.n - 1) + 1`), or — better — use deterministic nonces
per RFC 6979, which removes the RNG from the trust boundary entirely.



---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
