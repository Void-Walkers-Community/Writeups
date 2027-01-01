# Clock Arithmetic: Writeup

Medium 1 · Classical crypto · Offline challenge

## Flag

`0xV01D{t1cks_h4ve_a_r3fr4in}`

## Challenge

A machine shifts each letter by an amount that changes after every letter it prints. We get three plain and cipher line pairs (`plaque.txt`) and one unknown ciphertext (`message.txt`).

The description gives the important clues:

- The shift moves after every letter, so this is a Caesar cipher with a changing key.
- The machine restarts on every line, so all practice lines share one key stream.
- Only letters move the key. Spaces, digits and punctuation do not.
- The notches repeat in threes, so the step between shifts has period 3.

## Analysis

This is a known-plaintext attack. For each letter pair, compute `shift = (cipher - plain) mod 26`. All three lines give the same sequence:

```
5, 14, 16, 21, 4, 6, 11, 20, 22, 1, ...
```

The differences between neighbouring shifts, mod 26, are:

```
9, 2, 5, 9, 2, 5, 9, 2, 5, ...
```

So the first shift is 5, and the key then advances by 9, 2 and 5 in turn. For the letter at position `n`, counting from 0:

```
shift(n) = (5 + 16 * (n // 3) + [0, 9, 11][n % 3]) mod 26
```

## Solution

Subtract the key stream from each letter of the message. Digits, underscores and braces pass through unchanged and do not advance the key.

```python
def decrypt(text):
    shift, i, out = 5, 0, []
    for ch in text:
        if ch.isascii() and ch.isalpha():
            base = ord('A' if ch.isupper() else 'a')
            out.append(chr((ord(ch) - base - shift) % 26 + base))
            shift = (shift + (9, 2, 5)[i % 3]) % 26
            i += 1
        else:
            out.append(ch)
    return ''.join(out)

print(decrypt(open('message.txt').read()))
```

Output:

```
THE CLOCKMAKER SAYS THE MACHINE NEVER FORGETS A SINGLE TURN AND THE FLAG IS 0xV01D{t1cks_h4ve_a_r3fr4in} WIND IT GENTLY
```

## Verification

The same rule reproduces all three plaque lines exactly, and re-encrypting the decoded message gives back the original `message.txt`. The download's SHA-256 also matches the one in the challenge listing.

## Takeaway

A changing shift does not help if the key stream is fixed and restarts on every message. One known plaintext line, if long enough, exposes the pattern and decrypts other messages from the same machine.



---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
