# frostyy — FROST2 malicious-leader forgery

**Challenge:** biosCTF frostyy  
**Target:** 3.111.13.29:44197

## Result

**Flag:** bi0sCTF{frost2_ts_uf_3_a_malicious_leader_can_turn_one_honest_partial_sign_and_compromised_shares_into_a_full_forgery}

## Challenge setup

There are four Shamir shares with threshold three. The service chooses two honest parties and gives us the scalar shares of the other two. It fixes the signing set to

    S = {h0, h1, c0}

where h0 and h1 are honest, and c0 and c1 are compromised. The service issues preprocessing tokens for the honest parties, but PSignO asks only h0 to produce a partial signature.

For signer set S, that response is

    z0 = r0 + d*s0 + c*lambda_S(h0)*x_h0  (mod q)

The request commitment and challenge are

    R = product_i (R_i * S_i^d)  (mod p)
    c = H2(public_key, message, R)

The verifier only checks the ordinary Schnorr equation:

    g^z = R * public_key^c  (mod p)

It does not check that the submitted signature's R was aggregated from the same partial-signature request.

## Forgery

Use another interpolation set:

    T = {h0, c0, c1}

All scalar shares in T are available: x_h0 is represented by the honest oracle response, and x_c0 and x_c1 are printed by the service. Let lambda_T(i) be the Lagrange coefficient at zero for set T.

The oracle response uses lambda_S(h0), but interpolation over T needs lambda_T(h0). Rescale the response by

    k = lambda_T(h0) / lambda_S(h0)  (mod q)

Then k*z0 contributes the correct h0 share term. Its nonce contribution is also rescaled, so its matching commitment must be N_h0^k, where

    N_hi = R_hi * S_hi^d

The h1 PPO is required to get past the wrapper's trivial-signature check, so its token must stay in the request. The compromised signer c0 can cancel that token's commitment and replace it with (k-1) copies of h0's:

    R_c0 = R_h0^(k-1) * R_h1^(-1)  (mod p)
    S_c0 = S_h0^(k-1) * S_h1^(-1)  (mod p)

Consequently,

    N_h0 * N_h1 * (N_h0^(k-1) * N_h1^(-1)) = N_h0^k

for any binding factor d. The request's R therefore already matches k times h0's nonce response. Keep this R in the final signature so the challenge remains the same.

Complete the response using the compromised shares:

    z = k*z0 + c*(lambda_T(c0)*x_c0 + lambda_T(c1)*x_c1)  (mod q)

Lagrange interpolation over T gives

    lambda_T(h0)*x_h0 + lambda_T(c0)*x_c0 + lambda_T(c1)*x_c1 = secret_key

so the final pair verifies.

For the wrapper check, PPO is requested from both honest parties and both tokens are included. Its S2 set contains only h0, while S3 contains h0 and h1. The sets differ, so the signature is not classified as trivial.

## Solver

This uses only Python's standard library. The modulus is copied from frost2.py in the challenge archive.

    import ast
    import hashlib
    import json
    import re
    import socket

    HOST, PORT = "3.111.13.29", 44197
    P = int("FFFFFFFFFFFFFFFFC90FDAA22168C234C4C6628B80DC1CD129024E088A67CC74020BBEA63B139B22514A08798E3404DDEF9519B3CD3A431B302B0A6DF25F14374FE1356D6D51C245E485B576625E7EC6F44C42E9A637ED6B0BFF5CB6F406B7EDEE386BFB5A899FA5AE9F24117C4B1FE649286651ECE45B3DC2007CB8A163BF0598DA48361C55D39A69163FA8FD24CF5F83655D23DCA3AD961C62F356208552BB9ED529077096966D670C354E4ABC9804F1746C08CA18217C32905E462E36CE3BE39E772C180E86039B2783A2EC07A28FB5C55DF06F4C52C9DE2BCBF6955817183995497CEA956AE515D2261898FA051015728E5A8AAAC42DAD33170D04507A33A85521ABDF1CBA64ECFB850458DBEF0A8AEA71575D060C7DB3970F85A6E1E4C7ABF5AE8CDB0933D71E8C94E04A25619DCEE3D2261AD2EE6BF12FFA06D98A0864D87602733EC86A64521F2B18177B200CBBE117577A615D6C770988C0BAD946E208E24FA074E5AB3143DB5BFCE0FD108E4B82D120A93AD2CAFFFFFFFFFFFFFFFF", 16)
    Q = (P - 1) // 2
    G = 2
    EB = (P.bit_length() + 7) // 8
    SB = (Q.bit_length() + 7) // 8


    def recv_until(sock, marker, buf=b""):
        while marker not in buf:
            chunk = sock.recv(4096)
            if not chunk:
                raise RuntimeError("connection closed: " + buf.decode(errors="replace"))
            buf += chunk
        end = buf.index(marker) + len(marker)
        return buf[:end], buf[end:]


    def lagrange(i, ids):
        num = den = 1
        for j in ids:
            if j != i:
                num = num * j % Q
                den = den * (j - i) % Q
        return num * pow(den, -1, Q) % Q


    def hash_scalar(domain, *parts):
        data = domain + b"".join(
            len(part).to_bytes(8, "big") + part for part in parts
        )
        wide = hashlib.shake_256(data).digest(2 * SB)
        return int.from_bytes(wide, "big") % Q


    with socket.create_connection((HOST, PORT), timeout=15) as sock:
        sock.settimeout(15)
        buf = b""
        initial, buf = recv_until(sock, b"> ", buf)
        banner = initial.decode()

        pk = int(re.search(r"Public key: (0x[0-9a-fA-F]+)", banner).group(1), 16)
        message = bytes.fromhex(re.search(r"Message: ([0-9a-f]+)", banner).group(1))
        honest = ast.literal_eval(
            re.search(r"Honest parties: (\[[^\]]+\])", banner).group(1)
        )
        corrupt = ast.literal_eval(
            re.search(r"Compromised parties: (\[[^\]]+\])", banner).group(1)
        )
        shares_block = re.search(
            r"Your shares:\s*(.*?)\s*Signing request set:", banner, re.S
        ).group(1)
        shares = {
            int(i): int(x, 16)
            for i, x in re.findall(r"x_(\d+) = (0x[0-9a-fA-F]+)", shares_block)
        }

        h0, h1 = honest
        c0, c1 = corrupt
        signers = sorted((h0, h1, c0))
        alternate = sorted((h0, c0, c1))

        tokens = {}
        for party in honest:
            sock.sendall(b"1\n")
            _, buf = recv_until(sock, b"Honest party ID: ", buf)
            sock.sendall(f"{party}\n".encode())
            out, buf = recv_until(sock, b"> ", buf)
            token = re.search(
                rb"Token: \['(0x[0-9a-fA-F]+)', '(0x[0-9a-fA-F]+)'\]", out
            )
            tokens[party] = (int(token.group(1), 16), int(token.group(2), 16))

        k = lagrange(h0, alternate) * pow(lagrange(h0, signers), -1, Q) % Q
        e = (k - 1) % Q
        tokens[c0] = (
            pow(tokens[h0][0], e, P) * pow(tokens[h1][0], -1, P) % P,
            pow(tokens[h0][1], e, P) * pow(tokens[h1][1], -1, P) % P,
        )

        token_map = {
            str(i): [hex(tokens[i][0]), hex(tokens[i][1])] for i in signers
        }
        sock.sendall(b"2\n")
        _, buf = recv_until(sock, b"JSON: ", buf)
        sock.sendall((json.dumps(token_map) + "\n").encode())
        out, buf = recv_until(sock, b"> ", buf)

        partial = re.search(
            r"Partial signature: R=(0x[0-9a-fA-F]+), z=(0x[0-9a-fA-F]+)",
            out.decode(),
        )
        R = int(partial.group(1), 16)
        z0 = int(partial.group(2), 16)
        c = hash_scalar(
            b"FROST2-H2-v1",
            pk.to_bytes(EB, "big"),
            message,
            R.to_bytes(EB, "big"),
        )
        z = (
            k * z0
            + c * (
                lagrange(c0, alternate) * shares[c0]
                + lagrange(c1, alternate) * shares[c1]
            )
        ) % Q

        assert pow(G, z, P) == R * pow(pk, c, P) % P

        sock.sendall(b"3\n")
        _, buf = recv_until(sock, b"R (hex): ", buf)
        sock.sendall((hex(R) + "\n").encode())
        _, buf = recv_until(sock, b"z (hex): ", buf)
        sock.sendall((hex(z) + "\n").encode())

        sock.settimeout(3)
        result = buf
        try:
            while True:
                chunk = sock.recv(4096)
                if not chunk:
                    break
                result += chunk
        except socket.timeout:
            pass
        print(result.decode(errors="replace")) 
    ```

---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
