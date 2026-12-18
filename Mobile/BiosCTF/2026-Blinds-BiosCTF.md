# Blinds: Writeup

**Category:** Reverse Engineering (Android) | **Author:** b3ytii | **Flag format:** `bi0s{...}`

> Clown blinds, jokers lie, fools follow.

**Flag:** `bi0s{ly1ng_ey3s_ly1ng_n4t1v3_plt_1n_4ndr01d}`

## TL;DR

The app checks the input through several layers, and each layer "lies" about what it does. The visible Java code is a decoy (it yields a fake flag). A bundled Frida script rewrites the Java transforms at runtime, and the native library hooks libc (`srand`, `rand`, `srandom`, `random`, `memcmp`) to change the native check. The real flag is the concatenation of the pieces recovered from the two hooked layers.

## 1. Recon

Unzipping the APK shows:

- `classes*.dex` with package `com.example.blinds`: `MainActivity`, `VaultEngine`, `KeySchedule`, `ShuffleCore`, `Sealer`, `CardLayout`.
- `lib/*/libblinds.so`: the native library.
- `lib/*/libfridagadget.so`, `libfridagadget.config.so`, `libfridagadget.script.so`: an embedded Frida gadget. The config is `{"interaction": {"type": "script", "path": "libfridagadget.script.so"}, "runtime": "qjs"}`, so the script runs automatically at startup.

`MainActivity` loads `fridagadget` in its static initializer. On click it runs:

```
valid    = VaultEngine.validateBuffer(input)   // Java
checksum = VaultEngine.computeChecksum()       // 322420958 ^ 750637595 = 0x3f8a12c5
MainActivity.run(input, checksum, valid)       // native
resultTextView.setText(R.string.msg_blind)     // always the same text
```

The UI never shows a result, which is the "blind" part.

## 2. Layer 1: the Java decoy

`validateBuffer` pads the input to 50 bytes, calls `ShuffleCore.mix_bytes(buf, 1592590353)` (a Fisher-Yates shuffle with `java.util.Random`), then `Sealer.apply_mask(buf, 2971467810)` (XOR with `Random.nextInt(256)`), and compares the result to `RAW_KEY_SEED`.

Inverting this by re-implementing `java.util.Random` gives:

```
bios{th1s_w4s_diff1cult}
```

That is a fake flag (`bios`, not `bi0s`).

## 3. Layer 2: the Frida script

The script is QuickJS bytecode (bytecode version 2). To read it I built a harness around `quickjs.c` that calls `js_dump_function_bytecode`. Two details were needed:

- Use the 2024-02 QuickJS tree, which has the matching bytecode version.
- Add one dummy atom to `quickjs-atom.h`, because Frida's fork has 228 predefined atoms and upstream has 227.

The decompiled hooks replace `ShuffleCore.mix_bytes` and `Sealer.apply_mask` (the seed arguments are ignored):

```js
// mix_bytes: fixed grid permutation
rowOrder = CardLayout.get_row_order();      // [2,4,1,3,0]
colOrder = CardLayout.get_column_order();   // [7,2,9,0,5,1,8,4,6,3]
orig = copy(data)
for i in 0..49:
    data[i] = orig[10 * rowOrder[i % 5] + colOrder[floor(i / 5)]]

// apply_mask: chained add/XOR
prev = 57
for i in 0..49:
    m   = MASK_TABLE[(17*i + 9) % 50]
    out = ((data[i] & 255) ^ (m & 255)) + prev & 255
    data[i] = out > 127 ? out - 256 : out
    prev = out
```

Both steps are invertible. Undo the chain first, then undo the permutation:

```python
prev = 57
for i in range(50):
    mixed[i] = ((T[i] - prev) & 255) ^ MASK[(17*i + 9) % 50]
    prev = T[i]
for i in range(50):
    orig[10*rowOrder[i % 5] + colOrder[i // 5]] = mixed[i]
```

where `T = RAW_KEY_SEED` and `MASK = KeySchedule.MASK_TABLE`. The result is:

```
bi0s{ly1ng_ey3s_ + 34 NUL bytes
```

This is the first half of the flag.

## 4. Layer 3: native libc hooks

`libblinds.so` registers `MainActivity.run(String,int,int)V` in `JNI_OnLoad`. Its strings are XOR-encoded with `0x5a`; decoding shows that it hooks `srand`, `rand`, `srandom`, `random` and `memcmp`. Hook behaviour:

| Hook | Behaviour |
| --- | --- |
| `srand(seed)` | If `seed == 0x616700f1`, switch on the deterministic mode and reset counters. Otherwise switch it off. The real `srand` is never called. |
| `rand()` | In deterministic mode, call number `n` returns `(T_rand[n] ^ K(n)) & 0x7fffffff`, and `0` after 49 calls. |
| `srandom(seed)` | In deterministic mode, only reset the counter. |
| `random()` | Same as `rand`, using `T_random`, for 50 calls. |
| `memcmp(a, b, 50)` | In deterministic mode, ignore `b` and compare against a hidden array `ddf0[i] ^ dc40[i & 15]`. |

Here `K(n)` is a 32-bit word built from `dc40[(4n+j) & 15]`. All tables are in `.rodata`.

The app's checksum is `0x3f8a12c5`, and `0x3f8a12c5 ^ 0x5eed1234 = 0x616700f1`, so the native path runs with the hooks active. The `memcmp` pointer that the code passes in (`dbd0 ^ dc00`) is a decoy.

The native transform in `0x1bda0` is:

1. XOR each byte with `(valid & 0xff) >> (i & 3)`. This is a no-op, since the low byte of both result codes is 0.
2. Fisher-Yates shuffle: for `n = 50 .. 2`, `j = rand() % n`, swap `buf[n-1]` and `buf[j]`.
3. `buf[i] ^= random() & 0xff`.
4. `buf[i] = buf[i] * 151 + (i ^ 0xa5)` (mod 256).
5. Forward prefix sum, then backward cumulative sum.
6. `memcmp` against the hidden array.

To invert, undo each step in reverse order using the hooked `rand` and `random` values:

```python
# backward sum: old[49] = b[49]; old[i] = b[i] - b[i+1]
# prefix sum:   old[i] = b[i] - b[i-1]
# affine:       a = (b - (i ^ 0xa5)) * pow(151, -1, 256)
# XOR with hrandom(i) & 0xff
# undo swaps in reverse order, using hrand(ctr) % n
```

The inverse of the hidden array is:

```
ly1ng_n4t1v3_plt_1n_4ndr01d}
```

This is the second half of the flag.

## 5. Assembling the flag

The Java layer accepts only the 16-character prefix and the native layer only the 28-character suffix, so no single typed string satisfies both. I assumed the flag is the two pieces joined, and the result reads as "lying eyes, lying native PLT in Android":

```
bi0s{ly1ng_ey3s_  +  ly1ng_n4t1v3_plt_1n_4ndr01d}
= bi0s{ly1ng_ey3s_ly1ng_n4t1v3_plt_1n_4ndr01d}
```

## Notes

- This was solved by static analysis only; the app was not run on a device or emulator.
- The assembled flag has not been submitted, so the join of the two pieces is an inference.
- The `rand`/`random` hooks never call the real libc seeding, so the non-deterministic native path (`0x1bb50`) is unreliable and is treated as another decoy. `checkNativeKey` and `getSecretKey` are never called.

## Takeaways

- Inspect any bundled Frida gadget or script; it can change the program's real behaviour.
- Native hooks on libc functions can silently change what "standard" calls do, so read the hook before trusting the call.
- A flag with a wrong prefix (`bios{...}`) is a decoy.

---
* [🔙 Back to Mobile Directory](../)
* [🔙 Back to mobile Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
