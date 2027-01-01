Passenger 625 – Writeup

Flag: `0xV01D{the_clock_kept_my_seat_900d4d7f2ae81c0eb90c2a37}`

I did the 5 seals in order. Key things were the orientation rules on the plates, keeping the CPython exact MT19937 draw behaviour, and constructing the final Merkle proof (unpadded).

1. Rebuilt the contact sheet

`negatives.json` describes a 6x8 photo, where each plate’s 4 edge codes are in N,E,S,W order. If a plate is rotated r quarter-turns clockwise, then the installed edge d = storage[(d-r)%4]. Reflections aren’t allowed, and outer edges should be 0, while the sum of the non-zero edges between neighbouring plates should be 0.

I fixed the serial 45008 in the NW and then worked backwards through the grid (in row-major order). By indexing the orientations by their N/W edge I could constrain the next orientation based upon what had been installed already. Serials and clockwise turns were:

```text
serials
45008  5990 24155 59920 37396 60213 34194 32586
43930 21028 18590 15435 53253 24904 23780 17997
30330 14587  9396 53651 38881 63589 64706 29397
49408 41790 23523 58785 54566 18596 18642 50145
53277 37113 45143 21174 61273 35959 13431 23605
40847 64157 44479 17070 48707 22770 26589 42248

clockwise turns
2 3 1 0 0 1 2 0
3 3 0 2 3 1 0 3
0 3 1 2 1 2 3 3
2 0 0 2 3 0 1 2
3 2 1 2 3 3 1 2
0 1 1 1 3 3 0 3
```

The collector order went left-right, then right-left etc., so I wrote out the serial (as an unsigned 16-bit BE value) followed by the turn byte. This was 144 bytes which opened up stage 2.

2. Fix the 624 word check-point

The 48 strips were already in order (according to the collector order). For each of the 13 rows I read off one cell from each strip in that order. If the turn was odd then the strip was reversed (source index = 12-row), else the source index was just row.

I created a variable for each NULL cell, XORed out the known cells and got an XOR equation from each receipt. After Gaussian elimination over GF(2) I got a rank of 217 on 217 unknowns (no contradictory rows). After filling the recovered words into the 624 word sequence I checked all 245 receipts (the head is 592).

The answer is the 624 unsigned words (little-endian 32-bit integers) followed by the head (an unsigned little-endian 16-bit integer). This was 2498 bytes and opened stage 3.

### 3. Rebuild the midnight service

I did this by restoring the rng state as:

```python
rng.setstate((3, tuple(words) + (head,), None))
```

Then D(n) is just repeatedly getrandbits(n.bit_length()) until < n (this works for powers of 2). I then visited the stations in increasing order, and made an ascending bag (containing all other stations) for each one. Then for each slot I drew (bag-index, 1+D(9), B(12) non-zero, D(4), B(64)).

I packed this as >BBHBQ (dest, dur, mask, tone, ticket). My first record was 3f010a15021496889cc31ff6f9 (which matches the engine-card). There were 534 records totalling 6942 bytes which opened up stage 4.

### 4. Get the winning trip

This was a search over a time-dependent graph where the state was (station, stamps, minute % 12). At the current absolute minute the slot s was available if the mask had the correct bit (i.e. minute % 12) set. Taking the train increased the time by the duration. Action 6 was wait for one minute. When arriving at inspector station u the inspector [u, ink] would stamp the ticket if (tone + arrival minute) % 4 == ink. The stamps stay.

I used (absolute arrival minute, action count, action bytes) as the priority function for Dijkstra’s (to satisfy the 3 tie-breakers). The solution was station 88 @ minute 85, 7 stamps taken in 35 actions:

```text
0006020606010206020106030405060200060603000605010606020604000100020605
```

where the action byte 00..05 means take the train in slot 0..5, and 06 means wait. This opened up stage 5.

### 5. Build the simultaneous reveal proof

With 35 actions and 7 possible slots per action I had 245 leaves (action-major then slot-major). I took all 7 hashes (even those for closed gates) for each row and hashed that.

Each leaf is 21 bytes (>HIBBBBHBQ):

```text
u16 action number | u32 minute before action | u8 station | u8 slot | 
u8 dest | u8 dur | u16 mask | u8 tone | u64 ticket
```

The hash is SHA256(00 || punch.bin || raw). The internal nodes are SHA256(01 || left || right). For n > 1 leaves the cut point is the largest power of two < n.

I then revealed the chosen slot in each row, and if the action was wait or at an inspector station then I also revealed (slot+3)%7 (total 55 revealed). Starting at the root I printed out the subtree hash if the interval did not contain any revealed leaves; otherwise I went left then right. This gave 112 hashes (3584 bytes) LTR and opened up the finish archive.

Result: `0xV01D{the_clock_kept_my_seat_900d4d7f2ae81c0eb90c2a37}`



---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
