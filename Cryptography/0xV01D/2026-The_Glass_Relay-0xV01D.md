# The Glass Relay — Writeup

**Flag:** `0xV01D{3c3f7e9d0e4997aae888e2384ef8f451}`

## Challenge Summary

> A mirror copied the observatory dispatch log, including unsigned rumors
> and valid dispatches that were never commissioned. Reassemble the
> commissioned route.

The archive (`The_Glass_Relay.zip`) contains:

- `README.md` — the verification and chain-walking rules
- `root.txt` — a single raw hex Ed25519 public key (the trust root)
- `schedule.txt` — a string of lane letters that encodes the commissioned
  route
- `dispatch.json` — 459 signed "dispatch" records, forming the log the
  mirror copied

The README specifies the exact procedure:

1. The hex key in `root.txt` is the trusted Ed25519 public key.
2. Verify every record's Ed25519 signature over the **canonical JSON** of
   its `message` field only (sorted keys, compact separators, ASCII
   escapes).
3. The chain starts with predecessor `ORIGIN`.
4. At step `i` (0-indexed), the next dispatch in the route must have:
   - `previous` equal to the ID of the dispatch chosen at step `i-1`
     (or `ORIGIN` at `i=0`),
   - `step == i`,
   - `lane` equal to the character at position `i` of the commissioning
     schedule.
5. Walk until the schedule is exhausted.
6. The canonical answer is all chosen dispatch IDs, joined with `:`, in
   walk order. The flag is the first 32 hex digits of SHA-256 of that
   string.

## Step 1 — Inspect the Data

`root.txt` holds a 64-character hex string:

```
f4c8edc677cfb742c266385e91a3025e733e668ae91944106412f7cfcec4250c
```

That decodes to exactly 32 raw bytes — a standard Ed25519 public key.

`schedule.txt` is a 51-character string over the alphabet `{A, B, C, D}`:

```
DBADCDABCCBABABDAABCDBADBCDCBDDBBCDABDCACAAAACCDCAC
```

So the commissioned route is exactly **51 hops** long (steps `0` through
`50`), and each hop must land on whichever "lane" the schedule dictates.

`dispatch.json` contains **459** records shaped like:

```json
{
  "message": {
    "id": "1553839d47dde510c41f",
    "step": 40,
    "lane": "A",
    "previous": "b279e633c70c0995e1af"
  },
  "signature": "af5ee23d98ef8960415c57f01628916157dfbdb7f737ea2ec4dc48d53ae371e..."
}
```

## Step 2 — Verify Ed25519 Signatures

Only the `message` sub-object is signed, serialized canonically:

```python
def canonical_message_bytes(msg):
    return json.dumps(
        msg, sort_keys=True, separators=(",", ":"), ensure_ascii=True
    ).encode("ascii")
```

We verify every one of the 459 records against the single trusted root key:

```python
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PublicKey
from cryptography.exceptions import InvalidSignature

pubkey = Ed25519PublicKey.from_public_bytes(bytes.fromhex(root_hex))

for d in dispatches:
    try:
        pubkey.verify(bytes.fromhex(d["signature"]), canonical_message_bytes(d["message"]))
        # keep it
    except InvalidSignature:
        pass  # unsigned "rumor" — discard
```

Of the 459 records, **408 have valid signatures** and **51 fail
verification outright** — these are the "unsigned rumors" the README warns
about, injected noise that never came from the trusted root at all.

## Step 3 — Walk the Commissioned Chain

408 validly-signed dispatches is still far more than the 51 hops the
schedule calls for — most of them are genuine, validly-signed dispatches
that simply were **never commissioned** into this particular route (same
signer, same format, just not part of the walk). The README's chain rule
is what separates the real route from this noise: only a message whose
`(previous, step, lane)` triple exactly matches the walk's current position
can be the next hop.

We index all valid messages by that triple and then deterministically walk
from `ORIGIN`:

```python
lookup = {}
for msg in valid_messages:
    key = (msg["previous"], msg["step"], msg["lane"])
    lookup.setdefault(key, []).append(msg)

chain = []
prev = "ORIGIN"
for i, lane in enumerate(schedule):
    msg = lookup[(prev, i, lane)][0]   # unique match at every step
    chain.append(msg["id"])
    prev = msg["id"]
```

Even though the full keyspace of `(previous, step, lane)` triples among the
408 valid dispatches has plenty of internal collisions (217 duplicate keys
overall — more red-herring "valid but never commissioned" branches), the
walk never hits an ambiguous choice: at each of the 51 steps, exactly one
valid dispatch matches the required `(previous, step, lane)` triple, so the
route resolves deterministically all the way to the end of the schedule.

This produces a clean 51-ID chain, e.g. beginning:

```
45537fc086cff9241c8b → 51a9b3ac6201a0b1b80c → 59d6a858d066b409e972 → ...
→ 93140fe136f5aee5209f → 92360c9774d8946a6136
```

## Step 4 — Build the Canonical Answer and Flag

Joining all 51 chosen dispatch IDs with `:`, in walk order:

```
45537fc086cff9241c8b:51a9b3ac6201a0b1b80c:59d6a858d066b409e972:9b9b53b16cee4aa28028:
dda2dca7a4f8f311427f:2923d52159ab8e842b15:3ed042440e16d73a2f09:3e15916675d094a293a4:
dd039d1979f02127412f:951ff9a1e952f6bf6961:4643e07f50bcd9f943f7:34b19bb59c0d4ceb5450:
6bc761c3fc16167a9699:7d5b1b63a489cc2e1177:ebd23f18020b839bcbef:a9c67c0faaf64b73e66b:
042ddb494bfd0bdf1ffc:35d070dcf025862b7dc1:d77da99a410231ae1e60:ee2be9c73415bfd7f4c0:
2752a1bc5c5b84a26c26:aeef4e958f529b23fdbc:2e0c0310c5b4d3f5af15:f8da860139af1aafa341:
44d684a505a6f919aec4:64b6e1d84aa210aef32b:f297ea14e81b945f6314:dd5a99a6dd9dbc475fd3:
c289cf6a5196085ffabd:11549aecf50d72ce562a:f7a06d051414be91b8a2:7f9ff8587eee19c7a1db:
7046b7c7df92b8d29d30:60a08f594c3f88b59a99:a01bccf4af5e82a7bdda:3276f7c1e0f2f7c4b643:
33258eb7c0eec847f83b:ca062e78dadedd241b19:8037058d53013d9d74f5:b279e633c70c0995e1af:
8e77dc755395ef0b871b:8e648d1f331bbfc7dcac:c26a047c089c89262e0e:02d330af3da0cf6559fd:
f0349e0409adf9c462be:2eeac260b2c7b1df7219:7df9fcd0bdef7f2a17d1:3b35034737511623d50b:
d48996c95683a96963b7:93140fe136f5aee5209f:92360c9774d8946a6136
```

SHA-256 of the UTF-8 bytes of this string:

```
3c3f7e9d0e4997aae888e2384ef8f4510fade8e7e8cd143d5f152f3f3c8c9a2c
```

Taking the first 32 lowercase hex digits and wrapping per the required
format:

```
0xV01D{3c3f7e9d0e4997aae888e2384ef8f451}
```

## Full Solve Script

```python
import json
import hashlib
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PublicKey
from cryptography.exceptions import InvalidSignature

root_hex = open("root.txt").read().strip()
pubkey = Ed25519PublicKey.from_public_bytes(bytes.fromhex(root_hex))

schedule = open("schedule.txt").read().strip()
dispatches = json.load(open("dispatch.json"))

def canonical_message_bytes(msg):
    return json.dumps(
        msg, sort_keys=True, separators=(",", ":"), ensure_ascii=True
    ).encode("ascii")

# --- Step 1: keep only validly-signed dispatches (drop unsigned "rumors") ---
valid = []
for d in dispatches:
    msg = d["message"]
    try:
        pubkey.verify(bytes.fromhex(d["signature"]), canonical_message_bytes(msg))
        valid.append(msg)
    except InvalidSignature:
        continue

# --- Step 2: index by (previous, step, lane) and walk the chain ---
lookup = {}
for msg in valid:
    key = (msg["previous"], msg["step"], msg["lane"])
    lookup.setdefault(key, []).append(msg)

chain = []
prev = "ORIGIN"
for i, lane in enumerate(schedule):
    msg = lookup[(prev, i, lane)][0]
    chain.append(msg["id"])
    prev = msg["id"]

# --- Step 3: build canonical answer and flag ---
canon = ":".join(chain)
digest = hashlib.sha256(canon.encode("utf-8")).hexdigest()
print("FLAG:", f"0xV01D{{{digest[:32]}}}")
```

## Result

| Item | Value |
|---|---|
| Trusted Ed25519 root key | `f4c8edc677cfb742c266385e91a3025e733e668ae91944106412f7cfcec4250c` |
| Total dispatch records | 459 |
| Rejected — invalid signature ("unsigned rumors") | 51 |
| Validly signed but never commissioned ("red herring" branches) | 357 |
| Commissioned chain length (schedule length) | 51 |
| **Flag** | `0xV01D{3c3f7e9d0e4997aae888e2384ef8f451}` |

---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
