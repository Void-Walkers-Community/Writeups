# Board of Directors — CTF Writeup

**Challenge:** Board of Directors
**Author:** hackerayu
**Category:** Crypto (threshold decryption / Hidden Number Problem)
**Flag format:** `^bi0sCTF{[a-zA-Z0-9_]+}$`
**Target:** `nc 3.111.13.29 38481` (15-minute instance)
**Flag:** `bi0sCTF{1_ju5t_h0p3_7h1s_ch4l1_w4s_3nj0y4b13_4t_7h3_l3a5t}`

---

## 1. Challenge overview

The challenge implements a **context-dependent threshold decryption** system (referencing eprint 2025/279, "Context-Dependent Threshold Decryption and its Applications" by Boneh, Bünz, Nayak, Rotem, Shoup).

- **N = 10** board members, **threshold t = 5**: any 5 valid decryption shares can recover the plaintext.
- The server encrypts `CEO_TOKEN` (the flag) under a master public key `X = x·G` on curve P256.
- We have **12 queries** total. Each `request_board_appeal` returns **t−1 = 4** valid decryption shares under a fresh context `DC = BoardAppeal{k}`. Shares are bound to their context by a Schnorr-style proof, so shares from different appeals cannot be naively combined.
- `unanimous_approval` takes 5 decryption shares, validates them under the *current* context, and if valid prints the decrypted token.

Goal: obtain 5 valid shares under one context and submit them to decrypt the flag.

---

## 2. The vulnerability

### 2.1 The scheme (from `src/dkg.py`)

`DKG.keygen()`:
- master secret `x`, master public `X = x·G`
- two degree-(t−1) = degree-4 polynomials over `q` (P256 order):
  - `Xpoly` with constant term `x` → party `i` gets `xi = Xpoly(i+1)`, public `Xi = xi·G`
  - `Zpoly` with constant term `0` → party `i` gets `zi = Zpoly(i+1)`, public `Zi = zi·G`

`DKG.encrypt(X, m, ad)`:
- `R = r·G`, `U = x·R`, AES-GCM key `k = sha256(str((R, U)))`
- plus a DLEQ proof `(R, V, e, r_pprime, c, nonce, tag)`

`DKG.decryptionsharegen(ski, ctxt, ad, dc)` — the per-party share:
- `S = sha256(str((ad, dc, ctxt)))·G`  ← binds context `dc`
- `Wi = xi·R + zi·S`  ← the actual share component
- Schnorr proof of knowledge of `(xi, zi)`:
  - blinders `xi_prime, zi_prime` ← `HKDF(seed, 23, …)`  ← **23 bytes = 184 bits**
  - `Xi_prime = xi_prime·G`, `Zi_prime = zi_prime·G`, `Wi_prime = xi_prime·R + zi_prime·S`
  - `ei = sha256(str((S, Xi, Zi, Wi, Xi_prime, Zi_prime, Wi_prime))) mod q`
  - `xi_pprime = xi_prime + ei·xi (mod q)`
  - `zi_pprime = zi_prime + ei·zi (mod q)`

`DKG.decrypt(shares, ctxt, ad)`:
- Lagrange-interpolate the 5 `Wi` values at 0 → recovers `U = x·R`
- derive AES key, decrypt, verify tag, unpad → plaintext

### 2.2 The bug

`blinders()` derives each blinder with `HKDF(seed, 23, …)` — only **184 bits** of entropy, while the group order `q` is **256 bits**. So every Schnorr response satisfies:

```
xi_pprime = xi_prime + ei·xi   (mod q),   with 0 <= xi_prime < 2^184
zi_pprime = zi_prime + ei·zi   (mod q),   with 0 <= zi_prime < 2^184
```

The 72 most significant bits of `xi_prime` / `zi_prime` are always zero. Collecting several shares of the *same* party across different appeals gives multiple Hidden Number Problem (HNP) equations for the same secret `xi` (and `zi`), each with a short unknown `d_i = xi_prime`:

```
r_i = d_i + e_i·xi   (mod q),   d_i < 2^184
```

A lattice (CVP on `qZᵗ + Z·e`) recovers `xi` from just **4 such transcripts**. Once ≥5 parties' `(xi, zi)` are known, the degree-4 polynomials `Xpoly` and `Zpoly` can be interpolated, giving **all** parties' secret shares.

---

## 3. Exploit strategy

### 3.1 Why context-binding doesn't stop us

Each appeal emits only 4 of the 5 needed shares, and `S = H(ad, dc, ctxt)·G` binds shares to a context. So we cannot combine shares across appeals. Instead, we:

1. Collect shares across **10 appeals** (40 shares total).
2. Recover ≥5 parties' secrets via the HNP lattice.
3. Interpolate `Xpoly`/`Zpoly` → know every party's `(xi, zi)`.
4. Pick the **final appeal's context** `dc*`. From two genuine shares of that appeal, solve the 2×2 linear system over scalars to recover the EC points `R` and `S(dc*)`:
   ```
   [xi1 zi1] [R]   [Wi1]
   [xi2 zi2] [S] = [Wi2]
   ```
   (No need to know the hidden AES ciphertext.)
5. Forge 5 valid shares at indices 0–4 under `dc*`, each with a fresh Schnorr proof computed using the known witnesses `(xi, zi)` and the recovered points `R, S`.
6. Submit to `unanimous_approval` → server validates and decrypts.

### 3.2 Query budget

- 10× `request_board_appeal` = 10 queries
- 1× `unanimous_approval` = 1 query
- Total: **11 of 12** queries used. `register` is not needed (keeps the pool at the 10 real parties so sampling stays `t−1 = 4`).

### 3.3 Self-check before spending the final query

Before forging, we recompute a genuine share's `ei` from `S, Xi, Zi, Wi, Xi', Zi', Wi'` using our serialization and compare to the server's value. This confirms `R`, `S`, and the fastecdsa `Point` string format (`X: 0x…\nY: 0x…\n(Affine point on curve "P256")`) match the server exactly. In the live run this passed 4/4.

---

## 4. Live execution

Ran `live_attack.py` against `3.111.13.29:38481`:

```
appeal 1: 4 shares
appeal 2: 4 shares
appeal 3: 4 shares
appeal 4: 4 shares
appeal 5: 4 shares
appeal 6: 4 shares
appeal 7: 4 shares
appeal 8: 4 shares
appeal 9: 4 shares
appeal 10: 4 shares
recovered parties: [1, 2, 3, 4, 5, 6, 8] (7)
R, S solved and consistent with genuine shares
genuine shares fully verified: 4
approval response: {'decrypted_token': 'bi0sCTF{1_ju5t_h0p3_7h1s_ch4l1_w4s_3nj0y4b13_4t_7h3_l3a5t}'}
FLAG: bi0sCTF{1_ju5t_h0p3_7h1s_ch4l1_w4s_3nj0y4b13_4t_7h3_l3a5t}
```

- 7 of 10 parties recovered (only ≥5 needed).
- All 4 checked genuine shares verified → serialization confirmed.
- Flag decrypted and returned by the server.

### 4.1 Offline validation

Before touching the live target, the entire pipeline was validated 10/10 times against the real `src/dkg.py` with different random seeds (5–7 parties recovered each run, forged shares validated, token decrypted). The lattice formulation that works is CVP on `qZᵗ + Z·e` built from the column-HNF of `[qI | e]`; earlier naive SVP embeddings failed because they placed the secret itself as a lattice coordinate.

---

## 5. Proof

The flag appeared verbatim in the server's `unanimous_approval` response:

```
{'decrypted_token': 'bi0sCTF{1_ju5t_h0p3_7h1s_ch4l1_w4s_3nj0y4b13_4t_7h3_l3a5t}'}
```

It matches the required format `^bi0sCTF{[a-zA-Z0-9_]+}$`.

---

## 6. Files

- `src/chall.py` — server protocol
- `src/dkg.py` — threshold decryption implementation (contains the bug)
- `src/position.py` — `CEO_TOKEN` (fake flag placeholder; real flag encrypted server-side)
- `verify_local.py` — offline end-to-end validation against `src/dkg.py` (10/10 seeds)
- `live_attack.py` — the live exploit (captured the flag)
- `notes.md` — round-by-round notes
- `writeup.md` — this document

---

## 7. Mitigation

Derive the Schnorr blinders over the full field size (e.g. `HKDF(seed, 32, …)` → 256 bits, reduced mod `q`), so the HNP no longer has a usable short-unknown bias. Alternatively, use deterministic nonces derived from the secret and message (RFC 6979 style) so no short random blinder exists at all.


---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
