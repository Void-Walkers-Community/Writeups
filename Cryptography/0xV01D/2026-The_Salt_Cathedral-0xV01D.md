The Salt Cathedral – write-up

flag: `0xV01D{the_bells_below_the_tide_3ff04ea03de2a0ec5690cb55}`

There are five sealed stages. Each one decrypts the next directory via an authenticated-encryption “vault” (vault.py). The answers are all binary and have been checked with python vault.py NN NN.bin.

Stage 01 – Soundings (beacon-scanner + mirrored echoes)

`01/choir.json` has 8 “choir stalls” each with 40 int 3d-points (overlap=12). This is the classic advent of code 2021 day 19 beacon-scanner problem. The twist is that “half the statues raised the wrong hand”, “some echoes came back through a looking glass” and “all the builders were right-handed”.

• `R` must be one of the 24 proper-signed permutation matrices (i.e., det=+1), because the installer was right-handed.
• However, sometimes matching two stalls requires one of the 24 improper matrices (det=-1) - a “mirrored” echo.

Generate the 48 matrices (6*8) and try each orientation against all pairs of stalls. Histogram the translation vectors and those that occur >12 times are “certified”. This gives an 8-cycle – i.e., stall i is properly (det=+1) connected to stalls i±1 but is also improperly (det=-1) connected to the “opposite” stall i+4 (looking-glass). Thus the cycle is sufficient to connect all 8 stalls.

Run a BFS from stall 0 on the det=+1 connections only (ignoring the “diagonal” mirror edges). Each new child gets `Q_child = Q_parent * O_edge` and `T_child = Q_parent*t_edge + T_parent`. The result was always proper handed (det=+1) without any need to fix reflections.

Format: 8 poses (9 signed bytes for `R`, 3 BE signed 32-bit ints for `t`) = 168 bytes. Opened 02/.

Stage 02 – A quorum below the waterline (Ed25519 ballot-quorum)

`02/ballots.json` has 8 Ed25519 public-keys (one per stall) and 272 signed “slips” in the form `[stall_index, body_hex(48-bytes), sig_hex(64-bytes)]`. The first 12-bytes of the body encodes the XYZ point as 3 BE signed 32-bit integers.

Apply the following rules from FIELD.md in order:

1. `Ed25519-verify(pubkey[stall],sig,b"SALT/1" + b"\x00" + body)`
2. The XYZ can only vote if it appeared in the sounding of 3 stalls (i.e., in the world-transformed points of 3 out of the 8 stalls – see stage-01).
3. The stall can only vote for something that it saw (i.e., its own world-transformed points).
4. The specific “body” (i.e., 48-bytes) has to be voted on by at least 2 different stalls.

The result was 32 “votes” – i.e., 32 places each got voted on by 2 distinct stalls (this ties-in with the “32” elsewhere). Concatenate the 32 bodies (sorted by their XYZ in signed order) for 1536 bytes. Opened 03/.

Stage 03 – The Three Watermarks (Hermite Interpolation over GF(65537))

Take the 32 bodies (from stage 02) and put them in the same order as the 32 x-values in 03/depths.json[abscissae]. Ignore the 12-coords and the result is 4 lanes of 12 3-byte BE integers (for k=0..2).

The lane-value is the coefficient of `Z^k` in `F(X+Z)` where F is some polynomial of degree < 96. This is the same as the k’th derivative scaled appropriately. Hence,

```F(X+Z) = sum_j a_j (X+Z)^j = sum_j a_j sum_k C(j,k) X^(j-k) Z^k
=> [Z^k] F(X+Z) = sum_{j>=k} C(j,k) . X^(j-k) . a_j
```

Thus, we have 32 nodes and 3 derivatives – hence 96 equations in the 96 unknowns a_0..a_95. This is exactly what we need for Hermite interpolation over GF(65537) (using multiplicity-3 nodes). The 96x96 matrix (same for all lanes) was built once and then each lane’s RHS was solved via Gauss-Jordan elim (mod p=65537 – a Fermat-prime).

Format: a_0..a_95 (with lanes 0..3 inter-leaved) as 3-byte BE residues – 1152 bytes. Opened 04/.

Stage 04 – One hundred and thirty seven tides (L-system + range-query automaton)

The 384-field-residues above become 24 4x4-matrices (over GF(65537)). The file 04/tide.json describes a simple CFG (with 6 symbols), where rewrite[s] gives the 3 children. Also included is a “shift-table” (small automaton) where shift[s][phase] gives the next phase. There is also a root-symbol, an initial phase and a depth=137.

This means that starting from “root” we replace every symbol 137-times and end up with a string of length 3^137 ≈ 2.3e65. We only care about the interval [start, end) (≈ 1.8e68) – but it is way too long to actually do. Read the symbols left-to-right and start the automaton in the given phase (note that the discarded prefix does not affect this phase). The memoized function full(s,d,phase) does an entire uncut expansion of symbol s at depth d (starting from phase) and returns the resulting phase and the 4×4 matrix operator such that acc’ = M · acc. This is done recursively via its three children. At the base case (d=0), it uses MATS[4*s+phase] and sets the next phase to shift[s][phase]. This requires 6 × 138 × 4 = 3312 memo entries.

The function query(s,d,lo,hi,phase) does a segment-tree style range-query over the [0, 3^d) span of s. If the call covers the whole span, use the memoized value from full(...). Otherwise recurse into at most 3 children with locally shifted bounds. O(depth) work (regardless of the huge total length).

Each time a symbol in the interval is hit, multiply the accumulator by MATS[4*s+phase] and update the phase as required.

The answer is one byte (for the phase) followed by the 4×4 matrix in row-major order (with 3 big-endian bytes per entry), totalling 49 bytes. Opened 05/.

### Stage 05 – Who heard the last bell? (X25519 + permutation ledgers by inversion count mod 4)

In the file 05/bells.json there are 16 raw X25519 listener private keys and 16 raw X25519 bell public keys. Given the 49-byte Stage-04 answer (T), compute S_ij = X25519(listener_i,bell_j) (raw 32-byte ECDH result) and then w_ij = SHA256(b”BELL” + 0x00 + T + i + j + S_ij) mod p where p=2^61-1.

For each bijection π between the bells and the listeners, compute the product Π w[i,π(i)] and put the answers together into 4 ledgers based on inv(π) mod 4. There are 16! ~ 2.09e13 such bijections, which is way too many to do naively.

Using efficient dynamic programming (DP): build up the permutation by assigning the listeners 0,1,…,15 in turn. When bell j gets assigned to listener c, add exactly popcount(mask>>(j+1)) (number of bigger-indexed bells already placed) to the inversion count. This is the standard way to decompose the inversion statistic during an insertion. The DP state is (bitmask of bells used, inv-count mod 4) (there are 2^16 * 4 = 1M states, and at most 16 transitions per state -> ~4M multiply-adds, taking about 1 second).

Answer: The 4 ledgers (0,1,2,3) as 4 unsigned 64-bit big-endian values (32 bytes). This opened finish/flag.txt:

```python
0xV01D{the_bells_below_the_tide_3ff04ea03de2a0ec5690cb55}
```

---

## Tools

Python 3.11 venv with `cryptography>=44` (AEAD suites, Ed25519, X25519). All 5 stage-solvers (`solve01.py`, …, `solve05.py`) are simple scripts (no dependencies). Each stage was checked immediately with `vault.py NN NN.bin`, so no guesswork went into any stage’s answer.


---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
