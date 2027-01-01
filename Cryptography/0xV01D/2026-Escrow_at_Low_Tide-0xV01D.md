# Escrow at Low Tide — CTF Writeup

**Flag:** `0xV01D{fa1191130c44cb1d01b27298b2b0555d}`

## Challenge

We’re told that a flood has scattered the Harbour Controller’s Maintenance Kit over 7 safes and we need to retrieve the official list of crates.

After extracting `Escrow_at_Low_Tide.zip`, I saw there were 3 files:

- `README.md`
- `custodians.json`
- `envelopes.json`

Initially it looked like a crypto and data recovery type problem, but after reading the README it turns out that the actual challenge is to build up an AES key using Shamir Secret Sharing and then decrypt some things.

The README gives us the steps to follow, so I’ll break the challenge into 3 parts:

1. Rebuild the AES key using the valid Shamir shares.
2. Decrypt and check the validity of the encrypted envelopes.
3. Find the correct crate manifest and calculate the final flag.

## Part 1 – Rebuilding the AES key

I start by having a look at `custodians.json`.

There are 9 shares in total, however not all of them should be used (the README says to use the ones with status `current`). The secret is generated from a degree 4 polynomial, therefore I need 5 valid points.

Once I filter the entries I get:

| X-coordinate | Status |
|---|---|
| 102 | Current |
| 34 | Retired |
| 231 | Current |
| 202 | Retired |
| 133 | Current |
| 19 | Retired |
| 47 | Current |
| 180 | Retired |
| 5 | Current |

So the 5 shares I want are at:

`102, 231, 133, 47, 5`

I then need to reconstruct the secret.

Each share contains 32 numbers (one per byte of the AES key), so each byte has its own Shamir polynomial (they all have the same X-coords).

The README says to do the calculations over GF(257). Using Lagrange interpolation at `x = 0` I can get back the original secret.

Here’s the code I used for interpolation:

```python
def lagrange_at_zero(points, mod):
    total = 0
    n = len(points)

    for i in range(n):
        xi, yi = points[i]
        num, den = 1, 1

        for j in range(n):
            if i == j:
                continue

            xj, _ = points[j]

            num = (num * (-xj)) % mod
            den = (den * (xi - xj)) % mod

        total = (total + yi * num * pow(den, -1, mod)) % mod

    return total
```

I ran this on each of the 32 positions.

Finally I check that the result is in the valid byte range (0-255) (important since we are generating an AES key).

The key I get is:

```text
91746085dec4685902a7e852f31f4d842b8d553ecd459e2ff98fe90c7653df5
```

This solves part 1.

## Part 2 – Decryption of the Envelopes

Now I look at `envelopes.json`.

This contains 128 items (`harbour-0000` -> `harbour-0127`). Each item has 3 keys:

- id: The id of the envelope
- nonce: The nonce (in hex)
- payload: The encrypted data + auth tag.

The data is AES-256-GCM and I need to remember the AAD (Additional Authenticated Data). According to the README, the AAD is the id of the envelope (in UTF-8).

Therefore I can’t just decrypt the cipher text, I need to check the auth tag as well. If the decryption fails, I ignore the entry.

Using PyCryptodome, I can do this with:

```python
from Crypto.Cipher import AES

for env in envelopes:
    nonce = bytes.fromhex(env["nonce"])
    blob = bytes.fromhex(env["payload"])

    ct = blob[:-16]
    tag = blob[-16:]

    cipher = AES.new(key, AES.MODE_GCM, nonce=nonce)
    cipher.update(env["id"].encode("utf-8"))

    try:
        pt = cipher.decrypt_and_verify(ct, tag)
        # successful auth

    except ValueError:
        # auth failed so ignore this one
        pass
```

Note that the last 16 bytes of the `payload` are the GCM auth tag.

The `decrypt_and_verify()` function does both the decrypt and the auth.

Out of the 128 envelopes, **85** of them pass the auth test. The other 43 fail and I discard them.

When I parse the decrypted data (as json) and look at the `kind` field, I see:

| Record Type | Count |
|---|---:|
| `inventory` | 84 |
| `crate-manifest` | **1** |

Which is exactly what I’m looking for.

The one with the `crate-manifest` type is:

`harbor-0073`

and it contains:

```json
{
  "crates": [
    "f1f737b4794c80",
    "c2426c1562f824",
    "9cf6b064b49b4d",
    "9a79254590d36a",
    "9856068dde62bc",
    "9726a7a5854981",
    "8c9251b269335a",
    "82f6ebaab25f51",
    "5ea9e739c2d0c5",
    "58606bdded1936",
    "5514e5d18dc7d3",
    "059d8ceec1c98f"
  ],
  "kind": "crate-manifest"
}
```

So now I have the authorised manifest (12 crate ids).

## Part 3 – Generating the Flag

This was pretty straight-forward, but the order does matter.

The README states that I can’t just hash the crate-ids as they appear in the json file. Instead I need to sort them lexicographically and then join them up with `:`.

In python this is done via:

```python
import hashlib

canon = ":".join(sorted(manifest["crates"]))

digest = hashlib.sha256(
    canon.encode("utf-8")
).hexdigest()

flag = f"0xV01D{{{digest[:32]}}}"

print(flag)
```

The hash (in hex) is:

```text
fa1191130c44cb1d01b27298b2b0555da594860275765ada2a2705fc1a9204d2
```

But I just need the first 32 hex chars in the required format.

## Full Solve Script

Once I had all the above working I put it all in one python script so that I could solve the whole thing in one go.

```python
import json
import hashlib
from Crypto.Cipher import AES

P = 257

def lagrange_at_zero(points, mod):
    total = 0
    n = len(points)

    for i in range(n):
        xi,yi = points[i]
        num,den = 1,1

        for j in range(n):
            if i == j:
                continue

            xj,_ = points[j]

            num = (num * (-xj)) % mod
            den = (den * (xi - xj)) % mod

        total = (total + yi * num * pow(den, -1, mod)) % mod

    return total


# Step 1 - Recover the AES key

with open('custodians.json','r') as f:
    custodians = json.load(f)

current = [d for d in custodians if d['status'] == 'current']

assert(len(current) == 5)

key = bytes(lagrange_at_zero([(d['x'],d['values'][pos]) for d in current],P) for pos in range(32))

print('[+] Recovered AES key:',key.hex())

# Step 2 - Decrypt and authenticate the envelopes

with open('envelopes.json', 'r') as f:
    envelopes = json.load(f)

authed = 0
manifest = None

for e in envelopes:
    nonce = bytes.fromhex(e['nonce'])
    blob = bytes.fromhex(e['payload'])

    ct = blob[:-16]
    tag = blob[-16:]

    cipher = AES.new(key,AES.MODE_GCM,nonce=nonce)
    cipher.update(e['id'].encode('utf-8'))

    try:
        pt = cipher.decrypt_and_verify(ct,tag)
        authed += 1

    except ValueError:
        continue

    o = json.loads(pt)

    if o.get('kind') == 'crate-manifest':
        manifest = o
        print('[+] Manifest found:',e['id'])

# Step 3 - Generate the flag

assert(manifest is not None)

canon = ':'.join(sorted(manifest['crates']))

digest = hashlib.sha256(canon.encode('utf-8')).hexdigest()

flag = f'0xV01D{{{digest[:32]}}}'


print('[+] Authenticated envelopes:',authed)
print('[+] Crates recovered:',len(manifest['crates']))
print('[+] Final flag:',flag)
```

## Final Result

All went well and the 5 valid shares were enough to get the AES key and hence I could decrypt and authenticate the envelope records.

Below are the results:

|Item|Result|
|---|---|
|Number of valid shamir shares|5|
|Rebuilt AES key|Yes|
|Total number of envelopes|128|
|Authenticated envelopes|85|
|Manifest located in|`harbor-0073`|
|Crates recovered|12|
|Hashing alg.|SHA-256|

**Final Flag**

```text
0xV01D{fa1191130c44cb1d01b27298b2b0555d}
```

## What I took away from this

It was nice to put all the pieces together rather than rely on just one thing (like in other crypto challenges).

I had to get my head around how Shamir Secret Sharing works over a finite field, do some Lagrange interpolation correctly and remember that AES-GCM needed authenticating (not just decrypting).

Lastly, it was important to stick to the exact rules of the canonicalisation (even though the crate ids were correct), otherwise you get an entirely different hash (due to ordering and separators).

Really, the challenge was to get the correct key, use only the authenticated data and do the right hashing.



---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
