# bi0sCTF – dream away (DR34M.exe)

**Category:** Reverse engineering\
**Author:** @0xea22\
**Flag:** `bi0sCTF{y0ur_n1ghtm4r3_1s_0v3r}`\
**Spell (input):** `nN0IvjJzQO60pFdq`

## TL;DR

`DR34M.exe` is a thin x64 loader. It drops an embedded **ARM64EC** DLL to `%TEMP%` and feeds it a 16-byte "NIGHTMARESPELL". The DLL is a self-decrypting VM. Each ARM64 instruction is stored encrypted, keyed by a hash-chained state, and executed one at a time on a Windows fiber. The state table actually holds **two** programs: a decoy that prints a fake message, and the real one that prints the flag. Both run the same invertible spell check, so the spell is recovered by inverting a short mixing function. The spell is then the XTEA key that decrypts the flag.

Everything below was done statically. I never ran the binary (it needs Windows on ARM). I validated the decrypted programs by emulating them in Unicorn.

## 1. The loader (x64 exe)

Strings and imports (`FindResourceW`, `LoadResource`, `GetTempFileNameA`, `WriteFile`, `LoadLibraryA`, `GetProcAddress`) show it extracts a resource. Resource type 10, id 101 is a PE DLL (`dr34m_lib.dll`), with exports `initialize` and `dispatcher`.

Main logic:

1. Print `Enter the NIGHTMARESPELL:` and `fread` 16 bytes from stdin.
2. Call `initialize(0x11223344, buf, 0.0, 0x85ebca6b)`.
3. Loop calling `dispatcher()` until it returns `0x10`.
4. Print `You have failed your first nightmare`.

The exe never checks anything itself, and the final message is printed regardless. The real result is a `MessageBox` shown by the DLL.

## 2. The DLL is ARM64EC, not x64

x64 disassembly of the DLL is garbage. The Machine field says `0x8664`, but there is CHPE metadata, an `.a64xrm` redirection section and a `.hexpthk` section holding the x64 export thunks. The real code in `.text` and `.dr34m` is **ARM64** (`d503201f` NOPs everywhere). The x64 export thunks are just `jmp` stubs into ARM64 code.

So it cannot be run on a normal x64 machine. Use capstone in ARM64 mode, Ghidra, or similar.

## 3. The VM

**`initialize(state, buf, _, seed)`**

- Stores `state` in a global (the VM "pc") and the seed `0x85ebca6b` in another.
- Copies the 16-byte input to a global buffer.
- Calls `ConvertThreadToFiber` and `CreateFiber`. The fiber entry point is the `.dr34m` trampoline at `0x180001000`, and its parameter is the input pointer.

**The trampoline (`.dr34m`)** begins with two NOPs. Then it does `mrs x13, nzcv`, pushes `x0..x30`, saves NZCV to a global, and calls `SwitchToFiber` back to the main fiber. When resumed, it restores all registers and flags and loops to `0x180001000`. This makes the fiber a persistent CPU: any 8 bytes written over the two NOPs run as two ARM64 instructions on a register file that survives between steps.

**`dispatcher()`** does one VM step:

1. Linear-search a 367-entry `(key, value)` table at RVA `0x9050` for the current state. If it is not found, return `0x10`.
2. Fetch the 8-byte encrypted entry at `0x9bd0 + value*8`.
3. Decrypt both 32-bit words by XORing with the 32-bit state, giving `(insn, word2)`.
4. Dispatch on the instruction:
   - **`B`**: the next state is `word2`. If `word2 == state` (a self-branch) it acts as a halt and returns `0x10`.
   - **`B.cond`**: evaluated by the dispatcher using the saved NZCV. If taken, the next state is `word2`. If not taken, it falls through as below.
   - **Anything else**: write `(insn, word2)` over the trampoline (`word2` is always a NOP), flush the instruction cache, run it on the fiber, then compute the next state.
5. The "fallthrough" next state is a hash chain:

```
w = seed*state + insn
repeat 9 times: w = w*seed + insn
next_state = w   (mod 2^32)
```

So the next state depends on the *decrypted* instruction. Without the right seed and start state you cannot decrypt the next instruction.

## 4. Recovering the seed and walking the program

The exe passes `ecx = 0x11223344` as the initial state. Decrypting that entry gives `sub sp, sp, #0x50`, a sane instruction, which confirms the XOR scheme. For the seed I tried the obvious constants. `0x85ebca6b` (the exe's 4th argument, a murmur3 constant) produced a next state that exists in the table. A full static walk from there reaches **186 states with no missing key**, which confirms it.

A static walker follows `B` to `word2`, `B.cond` to both `word2` and the hash successor, and everything else to the hash successor.

## 5. Program 1: the decoy

The decrypted program does the following.

**Spell check.** The input is read as two 64-bit words `(a, b)` from `[x0]` and `[x0+8]`, and stored on the stack as the key. Then:

```
a ^= b;  a = ror(a, 13);  a += 0x9e3779b97f4a7c15
b ^= a;  b = ror(b, 27);  b += 0xc2b2ae3d27d4eb4f
a ^= b;  a = ror(a, 41);  a += 0x165667b19e3779f9
```

The result must equal `(0x0f9d849b12b947da, 0xabb410d8514796ac)`, otherwise it jumps to the failure path.

**Failure path.** Resolve `MessageBoxA` by hand: walk the PEB (`[x18+0x60]`, then `Ldr`, then the module list) and match the module name hash `0xb4c88397` (`user32`), where the hash is `ror 13` plus add of the lower-cased name. Then walk the export table for hash `0xbc4da2a8`. It calls `MessageBoxA(0, "WRONG", "NAH", 0)`.

**Success path.** XTEA-decrypt 5 embedded 8-byte blocks with the spell as the 128-bit key (32 rounds, delta `0x9e3779b9`, starting sum `0xc6ef3720`), then call `MessageBoxA(0, plaintext, "YAY", 0)`.

The decoy plaintext is `n1ghtm4r3_sp3ll_st1ll_h0lds_y0u_tight`. It has no flag wrapper, which is the first hint that it is fake.

## 6. Inverting the spell check

Every step is invertible. Given `(a', b') = (0x0f9d849b12b947da, 0xabb410d8514796ac)`:

```
a = a' - 0x165667b19e3779f9;  a = rol(a, 41)        # a after the first add
a ^= b'                                              # undo the last xor
b = b' - 0xc2b2ae3d27d4eb4f;  b = rol(b, 27);  b ^= a   # original b
a = a - 0x9e3779b97f4a7c15;   a = rol(a, 13);  a ^= b   # original a
```

Packing `a` and `b` little-endian gives the 16-byte spell **`nN0IvjJzQO60pFdq`** (`6e4e3049766a4a7a514f363070466471`). A forward re-implementation confirms it reproduces the target constants.

## 7. The twist: a second program

My first answer used the decoy's plaintext and was wrong. The clue I missed: only 186 of the 367 table keys were reachable. The other 181 entries also decrypt cleanly under their own keys, but they do not chain under seed `0x85ebca6b`, so they belong to a second program.

To find it:

1. Find a likely entry state. `0xea223344` stands out because it shares its low 24 bits with `0x11223344`, and it decrypts to `sub sp, sp, #0x40`.
2. Brute-force all 2^32 seeds in C, keeping seeds whose first hashed successor is a table key.
3. About 367 seeds pass by chance, so filter by walking the full chain for each. Exactly one gives a fully consistent chain: **`0xc2b2ae35`** (the other murmur3 constant), covering exactly the remaining 181 states.

Program 2 is structurally identical to program 1, with these differences:

- It runs the same spell check with the same constants, so the same spell passes.
- It has 4 encrypted blocks instead of 5, with the XTEA key at `sp+0x20`.
- The decrypted text is the real flag, shown in a `MessageBox` captioned "YAY".

## 8. Solve

A small Unicorn harness reproduces the VM:

1. Decrypt the table entry for the current state with `insn = enc ^ state`.
2. Emulate `B` and `B.cond` in Python (conditions evaluated against Unicorn's NZCV).
3. Execute every other instruction in Unicorn with a persistent register file, starting with `x0` pointing at the spell.
4. Advance with the hash chain.

Running program 2 with the spell stops at the PEB access (`ldr x19, [x18,#0x60]`), which is expected because there is no TEB in the emulator. The stack at that point already holds `bi0sCTF{y0ur_n1ghtm4r3_1s_0v3r}` and the caption `YAY`.

```
Flag: bi0sCTF{y0ur_n1ghtm4r3_1s_0v3r}
```

## Open question

The exe passes `0x11223344` and `0x85ebca6b`, which select the decoy in my analysis. I did not determine how the real flag program is meant to be selected at runtime. It may be an ARM64EC argument-mapping quirk or something I did not trace. The spell is the same for both programs, so entering `nN0IvjJzQO60pFdq` works either way.

## Takeaways

- A hybrid or ARM64EC PE is an ARM64 reverse. Check the machine type, load config and CHPE metadata when x64 disassembly looks like noise.
- State-keyed, hash-chained code means static walking works as long as you recover the seed and start state. A wrong seed shows up as missing keys.
- Count unreachable table entries. If a chain leaves a large share of the table unused, there is probably a second program.
- A flag-shaped answer should carry the flag wrapper. If it doesn't, keep looking.

---
* [🔙 Back to Reverse Engineering Directory](../)
* [🔙 Back to Rev Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
