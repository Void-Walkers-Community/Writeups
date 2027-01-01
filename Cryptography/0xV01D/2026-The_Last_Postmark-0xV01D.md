The Last Postmark is a cryptography challenge about recovering a message from a satellite modem buffer. The challenge description mentions authenticated traffic and key rotation, which are important hints about how the receiver decides whether a packet can be trusted. The objective is to reconstruct the original binary data from the valid fragments and calculate the flag from its SHA-256 hash.

I started by inspecting the provided ZIP archive. It contained three files: keys.json, packets.json, and README.md. The README explained the receiver protocol, the encryption algorithm, and the exact procedure for generating the flag. The keys.json file contained ten hexadecimal encryption keys associated with epochs 2 through 11. Each key was 32 bytes long, which corresponds to a 256-bit AES key. The packets.json file contained 390 captured packet records.

Every packet had five fields called epoch, serial, fragment, nonce, and payload. The epoch identifies the key that was active when the packet was encrypted. The serial is a packet identifier, and the fragment is the index of the piece of data carried by the packet. The nonce is stored as a hexadecimal string representing 12 bytes. The payload is also hexadecimal and includes both the ciphertext and the 16-byte authentication tag at the end.

The README specified that the receiver used AES-256-GCM. GCM stands for Galois/Counter Mode, an authenticated encryption mode that provides confidentiality and integrity. With a valid key and nonce, the receiver can decrypt the ciphertext and verify its authentication tag. If any authenticated part of the packet has been modified, the tag verification should fail. This property is useful in this challenge because the capture contains packets that must be rejected before attempting to reconstruct the original message.

Since the keys had already been supplied, there was no need to brute-force AES or recover a secret key. The first step was to select the correct key for each record using the epoch value. JSON object keys are strings, so I converted the numerical epoch to a string when looking up the key. I decoded the key, nonce, and payload from hexadecimal into raw bytes before passing them to the decryption function.

An important detail was the additional authenticated data, also known as AAD. GCM can authenticate extra information that is transmitted outside the ciphertext. Here, that information consists of the epoch, serial, and fragment fields. The receiver expects these fields to be encoded as a binary wire header rather than as a JSON string.

The specified Python struct format is >HIH. The greater-than sign selects big-endian byte order, H represents an unsigned 16-bit integer, and I represents an unsigned 32-bit integer. Therefore, the epoch occupies two bytes, the serial occupies four bytes, and the fragment index occupies two bytes. Together they form an eight-byte AAD header.

For example, the first packet in the capture has epoch 8, serial 5338, and fragment 34. Packing those values with struct.pack(">HIH", 8, 5338, 34) produces the hexadecimal header 0008000014da0022. Using the wrong byte order, field sizes, or a textual representation of the header would cause tag verification to fail even for an otherwise valid packet.

I used the AESGCM class from Python's cryptography package. Its decrypt method accepts a nonce, a ciphertext with the appended authentication tag, and the AAD. Because the packet payload already included the final 16 bytes of the tag, I could pass the entire decoded payload directly. When the authentication tag was invalid, the library raised an InvalidTag exception. I caught that exception and skipped the packet entirely.

After processing all 390 packets, 155 failed authentication and 235 passed. Successful authentication established that the ciphertext and associated header were valid for the supplied key. However, the challenge also had a second filtering condition. The decrypted payloads were JSON objects with two fields called message and data. Some messages were marked as receipt, while others were marked as noise.

For example, one valid packet with fragment index 39 decrypted to the following JSON object.

{"data":"faa93acf06a75da58b77bf32","message":"receipt"}

Another authenticated packet, with fragment index 27, decrypted to this object.

{"data":"90f8ca81b4426a7135b80f60","message":"noise"}

The second packet had a valid authentication tag, but its message type was noise, so it was excluded from the reconstructed message. Of the 235 authenticated packets, 155 contained noise and 80 contained receipts. The distinction between authentication and application-level filtering was essential because including authenticated noise would corrupt the final result.

The modem had also repeated its receipts across key rotations. A repeated receipt could appear with a different epoch, serial, nonce, or ciphertext, even though its decrypted fragment index and data were identical. Therefore, deduplicating the encrypted packets themselves would be insufficient. I grouped the authenticated receipts by fragment index and stored their decoded data in sets. This allowed identical fragment/data pairs to collapse into a single entry.

After deduplication, exactly 40 unique fragments remained. Their indices covered the complete range from 0 to 39, and every index had exactly one unique data value. I checked for missing fragment indices and conflicting data before constructing the final message. Since there were 80 valid receipt packets and 40 unique fragment/data pairs, 40 redundant copies were removed.

The next step was to order the fragments by their numerical indices. The capture was not arranged in reconstruction order, so simply joining the decrypted receipts as they appeared in packets.json would have produced an incorrect result. I decoded every receipt's data field from hexadecimal into bytes and concatenated the fragments in ascending order, starting with fragment 0.

The reconstructed binary message contained 480 bytes. The README instructed me to calculate SHA-256 over these exact bytes. Hashing the hexadecimal representation of the message, a JSON serialization, or a string containing extra whitespace would produce a different digest. I passed the reconstructed bytes directly to hashlib.sha256 and converted the full digest into lowercase hexadecimal.

The complete SHA-256 digest was

368de096fa3a7f65bc73a980e220fa48561acd19e53e47783779dcf064e15b49

The flag requires only the first 32 hexadecimal characters of this digest, which are 368de096fa3a7f65bc73a980e220fa48.

Here is the complete Python script used to reproduce the solution. Save it as solve.py in the same directory as The Last Postmark.zip and execute it with python solve.py. It requires the cryptography package.

import json
import struct
import hashlib
from collections import Counter, defaultdict
from zipfile import ZipFile
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.exceptions import InvalidTag

with ZipFile("The Last Postmark.zip") as archive:
    keys = json.loads(archive.read("keys.json"))
    packets = json.loads(archive.read("packets.json"))

counts = Counter()
fragments = defaultdict(set)

for packet in packets:
    epoch = packet["epoch"]
    serial = packet["serial"]
    index = packet["fragment"]

    key = bytes.fromhex(keys[str(epoch)])
    nonce = bytes.fromhex(packet["nonce"])
    payload = bytes.fromhex(packet["payload"])
    aad = struct.pack(">HIH", epoch, serial, index)

    try:
        plaintext = AESGCM(key).decrypt(nonce, payload, aad)
    except InvalidTag:
        counts["invalid_tag"] += 1
        continue

    message = json.loads(plaintext)
    counts[message["message"]] += 1

    if message["message"] == "receipt":
        data = bytes.fromhex(message["data"])
        fragments[index].add(data)

assert set(fragments) == set(range(40))
assert all(len(values) == 1 for values in fragments.values())

recovered = b"".join(
    next(iter(fragments[i])) for i in sorted(fragments)
)

digest = hashlib.sha256(recovered).hexdigest()
flag = "0xV01D{" + digest[:32] + "}"

print("Total packets:", len(packets))
print("Rejected tags:", counts["invalid_tag"])
print("Authenticated noise:", counts["noise"])
print("Authenticated receipts:", counts["receipt"])
print("Unique fragments:", len(fragments))
print("Recovered bytes:", len(recovered))
print("SHA-256:", digest)
print("Flag:", flag)

Running the script produces the following output.

Total packets: 390
Rejected tags: 155
Authenticated noise: 155
Authenticated receipts: 80
Unique fragments: 40
Recovered bytes: 480
SHA-256: 368de096fa3a7f65bc73a980e220fa48561acd19e53e47783779dcf064e15b49
Flag: 0xV01D{368de096fa3a7f65bc73a980e220fa48}

The main difficulty of the challenge was correctly reproducing the receiver's behavior. AES-GCM authentication had to be performed using the appropriate key for each epoch and the exact binary header. Once the invalid packets were removed, the receipt type filter and fragment deduplication gave a complete and consistent reconstruction. The final SHA-256 calculation then produced the requested flag.

Final flag: 0xV01D{368de096fa3a7f65bc73a980e220fa48}


---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
