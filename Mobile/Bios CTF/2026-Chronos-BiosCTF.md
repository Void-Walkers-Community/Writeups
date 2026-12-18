# CHRONOS: Writeup

**Category:** Reverse Engineering (Android) | **Author:** Abhijith P | **Flag:** `bi0s{CL0V3R_t1m3_st0ps_4_n0_0n3}`

## Overview

The APK is a Chaquopy app (Python inside Android) with a native library. The challenge is a layered chain:

```
6 runes → Python state machine → (state, chronicle, seed)
        → native deriveMaterial → HKDF → AES-GCM → SQLCipher passphrase
        → DB: VM bytecode + 32-byte buffer → native VM → flag
```

## 1. Recon

```
assets/chaquopy/app.imy   → chronos_engine.py (Python source)
assets/grimoire.enc       → 60 bytes (12 nonce + 32 ct + 16 tag)
assets/grimoire.db        → SQLCipher database (6 × 4096-byte pages)
lib/*/libchronos.so       → native: chronos_derive_material, chronos_run_vm
classes3.dex              → ChronosActivity, Sigil, NativeBridge, Assets
```

`app.imy` is a plain zip, so the Python source is directly readable. No decompiler was available, so I wrote a small Dalvik disassembler to read the Java logic.

## 2. Finding the six runes

`chronos_engine.Grimoire.feed()` is a six-stage check. Each stage computes:

```python
s = _step(self.s, rune, stage, k, r)
accept iff ((s >> sh) & 0xFFFF) == t
```

Every stage accepts only one byte, so the runes can be brute-forced one stage at a time (256 candidates each):

```python
for st in range(6):
    k,r,sh,t = _ST[st]
    c = [x for x in range(256) if ((_step(g.s,x,st,k,r)>>sh)&0xFFFF)==t]
    g.feed(c[0])
```

Each stage had exactly one valid value:

**Runes:** `e2 73 b2 eb 91 5c` → `e273b2eb915c`

`recover()` then returns `state:chronicle:seed`:

```
6ea94e4b : 125ff02c36735109d5d1bf46735e78b1 : e2d864e7
```

## 3. Reading the Java flow

`ChronosActivity.work()` (from my disassembly) does the following:

```
material = NativeBridge.deriveMaterial(state)          // 16 bytes
ikm      = material || HMAC-SHA256(key=INK, material)  // 48 bytes
key      = HKDF(ikm, salt=chronicle, info=MARK, L=32)
pass     = AES-GCM-Open(key, grimoire.enc, aad=SEAL)
db       = SQLCipher.open(grimoire.db, pass)
program  = concat(SELECT glyphs FROM scrolls WHERE ward='arcane' ORDER BY page)
buf      = SELECT essence FROM relics WHERE id=1
flag     = NativeBridge.runVm(seed, material, program, buf)
```

The constants come from `Sigil`:

* `INK = "julius-novachrono-grimoire-seal"`
* `MARK = "chronos/grimoire/v1"`
* `SEAL = "CHRONOS1"`

The helpers are:

* `bind(k, d)` is HMAC-SHA256.
* `stretch` is HKDF with the salt/key order swapped relative to the call site. It extracts with `HMAC(salt, ikm)`, then expands with `T(i) = HMAC(prk, T(i-1) ‖ info ‖ i)`.
* `open` is AES-GCM with the nonce taken from the first 12 bytes of the blob.

## 4. Native code

`libchronos.so` has two functions:

* **`chronos_derive_material(in4, out16)`** is a vectorized (SSE) xorshift-shuffled S-box construction. It is painful to read statically.
* **`chronos_run_vm(seed*, mat*, prog*, proglen, buf*, buflen)`** is a byte-code VM. Its opcode map is shuffled by the seed (xorshift32 Fisher–Yates), and it has opcodes such as add/sub/mul/xor/and/rol/shr/jump-if-zero and byte load/store into the buffer.

There is also an anti-debug thread (it scans `/proc/self/maps` and thread names), which doesn't matter for static work. Rather than reimplement the vectorized code, I executed the real library:

1. Create shim symlinks `libc.so`, `libm.so` and `libdl.so` pointing at the glibc equivalents.
2. Patch the dynamic section of a local copy. The `DT_VERSYM`, `DT_VERNEED` and `DT_VERNEEDNUM` tags are changed to unknown tags, because Android's `LIBC` symbol version doesn't exist in glibc.
3. Load it with `ctypes` and call the exported functions directly.

`deriveMaterial(6ea94e4b)` returns `89015210f016b8c97067def18d89af3c`.

## 5. Key and database

```python
ikm = mat + HMAC(INK, mat)
key = stretch(ikm, chronicle, MARK, 32)
    = 4f6cc9c1cc98904ef68209f494a39132cbbcce793f9e249ad8474603a31e905b
AESGCM(key).decrypt(enc[:12], enc[12:], aad=b"CHRONOS1")
    = b"8d4e985d0f97664c44cb9fd7ae2aaeaf"
```

The GCM tag verifying confirms the whole chain so far.

`grimoire.db` is SQLCipher 4 with the standard defaults:

* Key: PBKDF2-HMAC-SHA512, 256,000 iterations, salt = first 16 bytes.
* Page layout: 4096-byte pages, AES-256-CBC, 80-byte reserve (IV + HMAC-SHA512).
* MAC key: PBKDF2(key, salt ⊕ 0x3a, 2 iterations).

I decrypted it manually in Python (all 6 page HMACs verified). The tables are:

| Table | Notes |
|---|---|
| `runes`, `spells`, `time_records` | Flavor/noise |
| `scrolls` | Bytecode chunks with `ward = 'arcane'` and a decoy `ward = 'mirror'` |
| `relics` | `essence`: a 32-byte blob |

The `mirror` scrolls differ from `arcane` in only a few bytes. For example, a rune-sized constant at page 4 is `…175A…` vs `…195A…`.

## 6. Running the VM

```python
prog = b"".join(glyphs for page in arcane order)   # 360 bytes
essence = 46f89121b55395be…ef4acf50                # 32 bytes
nat.runvm(seed, material, prog, essence)
```

| Ward | Output |
|---|---|
| `arcane` | `bi0s{CL0V3R_t1m3_st0ps_4_n0_0n3}` |
| `mirror` | Random garbage (the decoy) |

## Flag

```
bi0s{CL0V3R_t1m3_st0ps_4_n0_0n3}
```

## Takeaways

* Chaquopy apps keep their Python source in `app.imy` as plain zip, so there's nothing to decompile on that side.
* When native code is heavily vectorized or obfuscated, loading and calling the real `.so` is usually faster than re-deriving it. Only the dynamic-section version tags needed patching.
* The key chain was self-checking (GCM tag, then SQLCipher page HMACs), so each step could be verified before moving on.
* The `mirror` ward is a decoy, so use the ward the app actually queries.

---
* [🔙 Back to Mobile Directory](../)
* [🔙 Back to Mobile Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
