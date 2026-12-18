# Last Voyage - Writeup

**Author:** parachyut  
**Challenge:** Last Voyage  
**Challenge Author:** Spartan  
**Category:** Forensics / RF Signal Analysis  
**Flag:** `bi0sctf{r37urn_t0_er1d}`

---

## Challenge Description

> The mission succeeded, but the crew exhausted its fuel reserves and became stranded in deep space. Months passed, and hope of rescue began to fade. Suddenly, an unidentified spacecraft appeared nearby. The crew intercepted a transmission from the mysterious vessel, but its contents were fragmented and unreadable. Reconstruct the transmission and uncover the hidden message revealing the spacecraft's identity and intentions.

The provided file, `last_voyage.wav`, contains a digital radio transmission. The objective is to decode its images, reconstruct the hidden data packets, and decrypt the flag.

---

## Architecture Overview

The transmission has three relevant layers:

1. **Radio signal:** 16-bit stereo I/Q samples at 288,000 samples per second. The WAV's auxiliary metadata specifies a center frequency of 137.9 MHz.
2. **Satellite framing:** A 72 ksymbol/s OQPSK signal carrying Meteor LRPT data, decoded into 1,024-byte CADU frames and CCSDS packets.
3. **Challenge payload:** A star-chart image supplies the password, while separate packet streams contain encryption metadata and ciphertext.

| Packet APID | Contents |
| --- | --- |
| 64, 65, 66 | Image channels containing the star chart |
| 70 | Repeated encrypted payload |
| 71 | Fragmented ASN.1 DER encryption metadata |

---

## Signal and Payload Analysis

### 1. Identifying the Radio Format

The high sample rate and two channels suggested I/Q data rather than ordinary audio. Frequency analysis showed a 72 kHz clock component. Together with the 137.9 MHz metadata, this pointed to a Meteor LRPT decoder.

Using SatDump 1.2.2's `meteor_m2-x_lrpt` pipeline recovered **1,374 CADU frames** and three image channels.

### 2. Recovering the Password

The recovered image is labeled **ORION-7** and contains three numbered paths with the clue:

```text
KEY = I+II+III
```

Reading each path from left to right gives:

```text
I:   1 12 24 14 19 20 6 10 1
II:  3 21 24
III: 19 13 10
```

Applying A1Z26 (`1=A`, `2=B`, ..., `26=Z`) produces:

```text
I:   ALXNSTFJA
II:  CUX
III: SMJ
```

Concatenating the three sequences gives the case-sensitive password:

```text
ALXNSTFJACUXSMJ
```

### 3. Finding the Encrypted Data

Searching the decoded frames revealed:

```text
ORION-7|LAST-VOYAGE|V3.1|APID=70
```

The CADU frames contain packet data at byte offsets `[14:896]`. Concatenating those regions reconstructs the CCSDS packet stream. Each packet has a six-byte primary header; the length field stores the payload length minus one.

APID 71 contains a DER record split across three packets. Reassembling it reveals:

| Parameter | Value |
| --- | --- |
| Key derivation | PBKDF2-HMAC-SHA256 |
| Iterations | 600,000 |
| Derived key length | 32 bytes |
| Salt | `93493cfc0a15ee80b073fbba232816f4` |
| Encryption | AES-256-GCM |
| Nonce | `031e041cc61ef6d6db6fc043` |
| Authentication tag length | 16 bytes |
| Associated data | `ORION-7\|LAST-VOYAGE\|V3.1\|APID=70` |
| Ciphertext location | APID 70, payload offset 21, length 39 |

The 39-byte encrypted field includes the 16-byte GCM authentication tag. All **116 copies** of that field agree.

---

## Exploit Chain

### Step 1: Decode the WAV

Using **SatDump 1.2.2**:

```bash
satdump meteor_m2-x_lrpt baseband last_voyage.wav decoded \
  --samplerate 288000 --baseband_format cs16
```

The relevant outputs are:

```text
decoded/meteor_m2-x_lrpt.cadu
decoded/MSU-MR/MSU-MR-2.png
```

### Step 2: Read the Star Chart

Convert the three numbered sequences using A1Z26 and concatenate them:

```text
ALXNSTFJA + CUX + SMJ = ALXNSTFJACUXSMJ
```

### Step 3: Reassemble the Metadata and Extract the Ciphertext

Parse the CCSDS packets. Reassemble APID 71 using its first, continuation, and last segment flags. Its DER metadata specifies that bytes `[21:60]` of an APID 70 payload contain the encrypted message and tag.

### Step 4: Derive the Key and Decrypt

Derive a 32-byte key from the password using PBKDF2-HMAC-SHA256 with the recovered salt and 600,000 iterations. Decrypt with AES-GCM using the recovered nonce and associated data.

The authentication tag verifies successfully, yielding:

```text
bi0sctf{r37urn_t0_er1d}
```

The chart identifies **ORION-7**; the flag reads **“return to Erid.”**

---

## Full Exploit Script

This compact script takes SatDump's decoded CADU file and uses the parameters recovered from APID 71.

Install the dependency and run:

```bash
python3 -m pip install cryptography
python3 solve.py decoded/meteor_m2-x_lrpt.cadu
```

```python
#!/usr/bin/env python3
import hashlib
import sys
from pathlib import Path
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

raw = Path(sys.argv[1]).read_bytes()
assert len(raw) % 1024 == 0
frames = [raw[i:i + 1024] for i in range(0, len(raw), 1024)]
assert all(frame[:4] == bytes.fromhex("1acffc1d") for frame in frames)

# Remove frame headers and Reed-Solomon parity.
stream = b"".join(frame[14:896] for frame in frames)
position = 0
ciphertexts = set()

while position + 6 <= len(stream):
    header = stream[position:position + 6]
    apid = int.from_bytes(header[:2], "big") & 0x7ff
    length = int.from_bytes(header[4:6], "big") + 1
    end = position + 6 + length
    if end > len(stream):
        break
    payload = stream[position + 6:end]
    if apid == 70:
        ciphertexts.add(payload[21:60])
    position = end

assert len(ciphertexts) == 1, "Missing or inconsistent ciphertext"
ciphertext = ciphertexts.pop()

sequences = [
    [1, 12, 24, 14, 19, 20, 6, 10, 1],
    [3, 21, 24],
    [19, 13, 10],
]
password = "".join(chr(64 + n) for seq in sequences for n in seq)
salt = bytes.fromhex("93493cfc0a15ee80b073fbba232816f4")
nonce = bytes.fromhex("031e041cc61ef6d6db6fc043")
aad = b"ORION-7|LAST-VOYAGE|V3.1|APID=70"

key = hashlib.pbkdf2_hmac(
    "sha256", password.encode(), salt, 600000, dklen=32
)
plaintext = AESGCM(key).decrypt(nonce, ciphertext, aad)
print(plaintext.decode())
```

Output:

```text
bi0sctf{r37urn_t0_er1d}
```

---

## Lessons Learned

1. **A WAV file can contain radio samples.** Check the sample rate, channel layout, metadata, and spectrum before treating it as audio.
2. **Images may be only one part of a transmission.** Inspect additional packet APIDs for hidden data and metadata.
3. **Reassemble packets before interpreting their contents.** The encryption parameters were split across multiple packets.
4. **Verify the result cryptographically.** Successful AES-GCM authentication confirms that the password, key derivation, nonce, associated data, and ciphertext are consistent.

---

## References

- [SatDump 1.2.2](https://github.com/SatDump/SatDump/releases/tag/1.2.2)
- [SatDump 1.2.2 Meteor Pipeline Configuration](https://github.com/SatDump/SatDump/blob/1.2.2/pipelines/Meteor-M.json)

---
* [🔙 Back to Hardware Directory](../)
* [🔙 Back to Hardware Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
