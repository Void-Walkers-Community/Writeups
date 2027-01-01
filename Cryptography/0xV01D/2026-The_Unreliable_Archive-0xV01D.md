### The Unreliable Archive — Writeup

**Flag:** `0xV01D{22d3cd9ca1d662ee21693c932558c1ab}`

---

#### Challenge summary

> The archive mirror serves convincing copies. The printout of the root
> survived the outage. Reconcile the accessions using it.

The archive (`The_Unreliable_Archive.zip`) contains a `README.md` file which outlines the merkle-proof rules and how to tally; a `root.txt` file (containing one hash – the “trusted” root) and `proofs.json` (which contains 768 “entries”).

Each entry is an `(index, record, siblings)` merkle-inclusion proof.

The `README.md` says exactly how to construct this (each leaf is `SHA256(0x00||canonical_JSON(record))` and each internal node is `SHA256(0x01||left_hash||right_hash)`. The “bits” of the `index` tell the order of the siblings (bit 0 is the first level – i.e., am i the left child or not? Bit 1 is the second level, etc.). Canonical json means the keys are sorted, the separators are compact and any non-ASCII is escaped.

Entries that don’t match the “trusted” root in `root.txt` are invalid. Out of the valid entries, only keep those where `action == “accept”` and `case` starts with an “M”. Once done, sort the results by leaf index and join the parcel id’s with a “:”. The flag is the first 32 hex chars of the sha256-hash of this string.

---

### Step 1 – Inspect the data

`root.txt` contains the 64-char hex (32 bytes) SHA-256 hash:

```
d47d3a0ac341d75115dd1332ae79bac36019bf29d4737ee79bd7bbdf6be998d0
```

The 768 entries in `proofs.json` are structured like:

```json
{
  "index": 164,
  "record": {
    "parcel": "a50a11142fb3c358fe",
    "action": "accept",
    "case": "M2d4ade"
  },
  "siblings": [ "6836a1e0...", "...", /* 8 hashes */]
}
```

There are 256 different values for the “index” (between 0 and 255), each appearing 3 times:

```
768 / 256 = 3
```

i.e. the “mirror” is serving up convincing copies (for each real entry there are 2 more that look reasonable but don’t add up to the “real” root).

---

### Step 2 – Compute the merkle proofs

For each entry, calculate the hash of the record (the “leaf”) and then walk the 8 siblings hashes (remembering that the bits of the index tell which side to put the current hash):

```python
def canonical_record_bytes(record):
    return json.dumps(
        record, sort_keys=True, separators=(",", ":"), ensure_ascii=True
    ).encode("ascii")

def leaf_hash(record):
    return hashlib.sha256(b"\x00" + canonical_record_bytes(record)).digest()

def internal_hash(left, right):
    return hashlib.sha256(b"\x01" + left + right).digest()

def compute_root(entry):
    cur = leaf_hash(entry["record"])
    idx = entry["index"]
    for level, sib_hex in enumerate(entry["siblings"]):
        sib = bytes.fromhex(sib_hex)
        bit = (idx >> level) & 1
        cur = internal_hash(cur, sib) if bit == 0 else internal_hash(sib, cur)
    return cur
```

If `compute_root(entry)` == the value in `root.txt` then the entry is valid (there are 256 valid entries – one for each index from 0-255 and no duplicates). The other 512 entries are the “convincing copies”.

---

### Step 3 – Filter & sort

The 256 valid entries have some mix of `action`s:

| Action  | Count |
|---------|-------|
| hold    | 99    |
| accept  | 80    |
| reject  | 77    |

and some mix of `case` prefixes:

| Case Prefix | Count |
|-------------|-------|
| A...        | 100   |
| M...        | 83    |
| X...        | 73    |

However the challenge asks for just the `action == "accept"` where `case` starts with an “M”. This yields 28 entries.

Sort these 28 by the `index` (ascending) and get the accession route.

---

### Step 4 – Get the answer

Join the 28 parcel ids (in the above order) with a “:”

```
a7c15d489c0729c5bb:3b276cdf008cf387e6:87a88a30d753612dc1:7afa2e0a6f598d1a02:
74a10f7f3a0ec51891:c094455d472f546e83:105880cf39468e1331:40020f8f0deadc2e46:
c06da1eae005bd5846:a2f7558b3cc1fa0d50:b5146813da5d9ff900:458363e039d94c7a5d:
95283b3a4614cf4023:304dddd1ae91db8781:7386f08d1602a22041:810b77670cc7bd9c04:
ebd19accdfc1ebc8be:41f456585e3d53e20e:a50a11142fb3c358fe:bd50b5c085235a1ad8:
465b9b249c9b10d20a:1f64a42b272d7573a9:e2062a676abf9a4ad9:d7e1f919251763f798:
48a33d8111403880ab:b2d7d4f5cee31af38e:35d3805b6041a005b4:18cd12aab6cd649474
```

sha256-hash this (UTF-8)

```
22d3cd9ca1d662ee21693c932558c1ab560e10c6b8fe312c8f64c6857389e3c0
```

take the first 32 characters (lower-case hex):

```
22d3cd9ca1d662ee21693c932558c1ab
```

wrap appropriately:

```
0xV01D{22d3cd9ca1d662ee21693c932558c1ab}
```

---

### Full solve script

```python
import json
import hashlib

root = bytes.fromhex(open("root.txt").read().strip())
proofs = json.load(open("proofs.json"))

def canonical_record_bytes(record):
    return json.dumps(
        record, sort_keys=True, separators=(",", ":"), ensure_ascii=True
    ).encode("ascii")

def leaf_hash(record):
    return hashlib.sha256(b"\x00" + canonical_record_bytes(record)).digest()

def internal_hash(left, right):
    return hashlib.sha256(b"\x01" + left + right).digest()

def compute_root(entry):
    cur = leaf_hash(entry["record"])
    idx = entry["index"]
    for level, sib_hex in enumerate(entry["siblings"]):
        sib = bytes.fromhex(sib_hex)
        bit = (idx >> level) & 1
        cur = internal_hash(cur, sib) if bit == 0 else internal_hash(sib, cur)
    return cur

# Step 1: keep the entries that “add up”
valid = [e for e in proofs if compute_root(e) == root]

# Step 2: keep the “accept” rows where the case starts with “M”
filtered = [
    e for e in valid
    if e["record"]["action"] == "accept" and e["record"]["case"].startswith("M")
]

# Step 3: sort by the index and build the answer
filtered.sort(key=lambda e: e["index"])
canon = ":".join(e["record"]["parcel"] for e in filtered)
digest = hashlib.sha256(canon.encode("utf-8")).hexdigest()
print("FLAG:", f"0xV01D{{{digest[:32]}}}")
```

---

### Result

| Item             | Value                                      |
|------------------|--------------------------------------------|
| Trusted root     | d47d3a0ac341d75115dd1332ae79bac36019bf29d4737ee79bd7bbdf6be998d0 |
| Total ledger entries | 768                                       |
| Distinct leaf indices | 256 (3 entries each)                     |
| Valid entries (root reconstructs) | 256 - one per index              |
| Forged “convincing copies” | 512                                      |
| Valid `accept` rows with `case` starting `M` | 28                                          |
| **Flag**         | 0xV01D{22d3cd9ca1d662ee21693c932558c1ab} |



---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
