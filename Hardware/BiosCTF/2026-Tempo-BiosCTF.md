# TEMPO — CTF Write-up

## Overview

The first useful clue in the service output is that `ASSEMBLED` does not identify a flag. The initial assembled hex

```
7431636b5f6e30706b5f7363683364756c337221
```

decodes to `t1ck_n0pk_sch3dul3r!`. It is a decoy. The firmware prints a real `FLAG:` line only after a short three-command exchange.

## 1. Find the command words

The ELF is a 32-bit ARM Thumb Zephyr image. In the line-input routine, the text before the first space is processed byte by byte using the FNV-1a offset basis `0x811c9dc5` and prime `0x01000193`. The comparison uses the state just before multiplying the final byte. The three target states have the short preimages:

| Target state | Command |
| --- | --- |
| `0xc0589a3e` | `sync` |
| `0x5acad8da` | `bind` |
| `0xae2289b3` | `open` |

The rest of each line is parsed as a hexadecimal 32-bit value.

## 2. Reconstruct the board seed

The firmware’s hash/finalizer is:

```text
h(x):
  x ^= x >> 16
  x *= 0x7feb352d
  x ^= x >> 15
  x *= 0x846ca68b
  x ^= x >> 16
```

All arithmetic wraps modulo `2^32`. The second multiplier is built by adding three immediates to `0x7feb352d` in the code.

At startup, the program reads 11 words from the board and folds them into a seed. For each word `v`, starting with `r = 0x9e3779b9`, it does:

```text
r = h(v ^ r) + (r << 5) + v
```

The first six values are the Stellaris LM3S6965 system-controller registers. The final five are peripheral ID bytes returned as zero-extended words by the GPIO, SSI, and Luminary watchdog models. Those ID-register reads are easy to mistake for empty peripheral reads; QEMU exposes them in its [PL061](https://qemu.googlesource.com/qemu/+/92122685e5ed95c143fdfa223c170f11867db7bd/hw/gpio/pl061.c), [PL022](https://qemu.googlesource.com/qemu/+/0b8fa32f551e863bb548a11394239239270dd3dc/hw/ssi/pl022.c), and [Luminary watchdog](https://qemu.googlesource.com/qemu/+/0b8fa32f551e863bb548a11394239239270dd3dc/hw/watchdog/cmsdk-apb-watchdog.c) models. The board register constants are in QEMU’s [Stellaris board definition](https://qemu.googlesource.com/qemu/+/38c5ab40031966943b05e540a8a09c9bd1ce7543/hw/arm/stellaris.c).

```text
values = [
  0x1073402e, 0x00ff007f, 0x001133ff,
  0x030f5317, 0x0f0f87ff, 0x5000007f,
  0x61, 0x22, 0x10, 0x05, 0x18
]
seed = 0xb55e1ffe
```

## 3. Follow the exchange

The service accepts the current nonce or the immediately previous nonce for the first step.

### `sync`

For the displayed nonce `n`, calculate:

```text
sync_value = h((n * 0x85ebca6b) ^ seed ^ 0x27d4eb2d)
```

Send `sync <sync_value>`. The service replies with an `ACK`; call its value `ack1`.

### `bind`

Use the `sync` value and `ack1`:

```text
bind_value = h(seed ^ (0xc2b2ae35 * ROR32(ack1 ^ sync_value, 19)))
```

Send `bind <bind_value>`. The next `ACK` value is `ack2`.

### `open`

The firmware builds a 256-byte permutation by starting with `[0, 1, ..., 255]`, then performing this Fisher–Yates shuffle for `i = 255` down to `1`:

```text
state = h(state + 0x9e3779b9)
j = state % (i + 1)
swap(permutation[i], permutation[j])
```

The initial `state` is the seed. Then:

```text
word = seed ^ ack2 ^ ROR32(bind_value, 23)
permuted = apply permutation independently to each byte of word
open_value = h(permuted + 0x7f4a7c15)
```

Send `open <open_value>`. The board then prints the real flag.

## 4. Reproduce the solve

This client automates the three steps:

```python
import re
import socket
import time

MASK = 0xffffffff
SEED = 0xb55e1ffe
C1 = 0x7feb352d
C2 = 0x846ca68b

def h(x):
    x &= MASK
    x ^= x >> 16
    x = (x * C1) & MASK
    x ^= x >> 15
    x = (x * C2) & MASK
    x ^= x >> 16
    return x & MASK

def ror32(x, n):
    return ((x >> n) | (x << (32 - n))) & MASK

def recv_match(sock, pattern, timeout=5):
    data = b""
    deadline = time.monotonic() + timeout
    while time.monotonic() < deadline:
        try:
            chunk = sock.recv(4096)
            if not chunk:
                break
            data += chunk
            match = re.search(pattern, data)
            if match:
                return match
        except socket.timeout:
            pass
    raise TimeoutError(f"did not receive {pattern!r}")

host, port = "3.111.13.29", 39427
sock = socket.create_connection((host, port), timeout=5)
sock.settimeout(0.1)

try:
    m = recv_match(sock, rb"NONCE: ([0-9a-f]{8})")
    nonce = int(m.group(1), 16)
    sync_value = h(
        ((nonce * 0x85ebca6b) & MASK) ^ SEED ^ 0x27d4eb2d
    )
    sock.sendall(f"sync {sync_value:08x}\n".encode())

    m = recv_match(sock, rb"ACK: ([0-9a-f]{8})", timeout=2)
    ack1 = int(m.group(1), 16)

    bind_value = h(
        SEED ^ ((0xc2b2ae35 * ror32(ack1 ^ sync_value, 19)) & MASK)
    )
    sock.sendall(f"bind {bind_value:08x}\n".encode())

    m = recv_match(sock, rb"ACK: ([0-9a-f]{8})", timeout=2)
    ack2 = int(m.group(1), 16)

    permutation = list(range(256))
    state = SEED
    for i in range(255, 0, -1):
        state = h((state + 0x9e3779b9) & MASK)
        j = state % (i + 1)
        permutation[i], permutation[j] = permutation[j], permutation[i]

    word = SEED ^ ack2 ^ ror32(bind_value, 23)
    permuted = sum(
        permutation[(word >> (8 * i)) & 0xff] << (8 * i)
        for i in range(4)
    ) & MASK
    open_value = h((permuted + 0x7f4a7c15) & MASK)
    sock.sendall(f"open {open_value:08x}\n".encode())

    flag = recv_match(sock, rb"FLAG: [^\r\n]+", timeout=10)
    print(flag.group().decode())
finally:
    sock.close()
```

A successful session on port `39427` returned:

```text
NONCE: dba829bd
sync 4cb28d69
ACK: edfd076a
bind f717a8c5
ACK: 01d91a01
open 20a5c3c6
FLAG: bi0s{t1ck_t0ck_sch3dul3r!}
```

## Flag

`bi0s{t1ck_t0ck_sch3dul3r!}` 

---
* [🔙 Back to Hardware Directory](../)
* [🔙 Back to Hardware Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
