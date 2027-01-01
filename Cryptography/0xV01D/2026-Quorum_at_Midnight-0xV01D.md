Quorum at Midnight — Writeup

Flag: 0xV01D{09377b3d6e71ac7a337932b19e2cd339}

Summary of challenge:

There were 4 desks that voted on what the final schedule for the observatory was going to be. The radio kept repeating the old votes, rejecting the new messages, and approving things that had already been approved. The goal is to find out which message won in each round.

In the archive (Quorum_at_Midnight.zip) there is a README.md which has the rules on how to verify and tally the results. There is also a file called keyring.json that has the RSA public keys for each desk/epoch (ie. “A:0”, “A:1”, etc.). Lastly there is a file called ballots.json that has 320 “ballots” (signed messages).

According to the README the following is true:

1. For round r, the valid signing key for a desk is the key for epoch r // 5. If a ballot has a different epoch then it should be thrown out.
2. The signature uses RSA-PSS with SHA-256, MGF1-SHA256 and a 32 byte salt.
3. What gets signed is the canonical JSON form of the “vote”. This means the keys are sorted, there are no spaces (only commas and colons), and it is ascii escaped.
4. To do the tally, look at each round and see how many unique desks voted for each option. Only include the votes that have the correct epoch and a good signature. If a desk sends in the same vote again it doesn’t count again (i.e. the “redundant approvals”).
5. In order for an option to win a round, it needs to get at least 3 desks (out of the 4). This is a quorum.
6. The answer is the winning options (in order by round), separated by a colon. The flag is the first 32 hex digits of the sha256 hash of that answer.

Step 1:

The 320 entries in ballots.json look like:

```json
{
  "vote": {
    "desk": "A",
    "epoch": 2,
    "round": 13,
    "option": "b526dfb96eca49df"
  },
  "signature": "41b95a41bdf4934192094ea8310edf4e3a4e095e90389b0801a32a03a67daae..."
}
```

Each desk is one of {A,B,C,D}. Each epoch is {0..3} and each round is {0..19}. The signature is 512 chars long (which makes sense since the RSA key is 2048 bits). In the keyring.json the keys are mapped to <desk>:<epoch> (so there are 16 keys total – 4 desks * 4 epochs).

Step 2:

According to the README, each desk’s valid epoch for round r is r // 5. If the epoch doesn’t match this then throw out the ballot (it’s either a stale/old-epoch vote):

```python
expected_epoch = vote["round"] // 5
if vote["epoch"] != expected_epoch:
    reject()  # stale/old-epoch vote
```

Doing this to all 320 ballots ends up throwing out 80 of them. These are the “old-votes” that the radio repeats.

Step 3:

Now we need to check the RSA-PSS signature:

```python
def canonical_vote_bytes(vote):
    return json.dumps(
        vote, sort_keys=True, separators=(",", ":"), ensure_ascii=True
    ).encode("ascii")

pubkey = pubkeys[f"{desk}:{epoch}"]
pubkey.verify(
    signature,
    canonical_vote_bytes(vote),
    padding.PSS(mgf=padding.MGF1(hashes.SHA256()), salt_length=32),
    hashes.SHA256()
)
```

Note that the salt length needs to be set to 32 bytes. Depending on what libraries/versions etc… are being used PSS might not figure this out correctly (see the README).

Another 80 ballots got rejected (these are the “rejected messages”). That leaves us with 160 good ballots (320 - 80 - 80).

Step 4:

As per the README above the “redundant approvals” need to be accounted for. From looking at the data there are 140 (desk,round,option) tuples that occur more than once (eg desk A approved b526dfb96eca49df in round 13 twice, desk D approved the option in round 10 4 times).

We group the results by round -> option -> set(desks) and count the desks in the set:

```python
round_option_desks = defaultdict(lambda: defaultdict(set))
for v in valid_votes:
    round_option_desks[v["round"]][v["option"]].add(v["desk"])
```

What we see is that in each of the 20 rounds one option gets 3 desks (the other option gets 1 desk):

```
Round 0:  d1e9c18f8d7a690b -> 3 desks   (other option: 1 desk)
Round 1:  c4a3e3de3a7964be -> 3 desks
Round 2:  5661bd122ee9cfd9 -> 3 desks
…
Round 19: 68645d185c0bd469 -> 3 desks
```

Therefore all 20 rounds have a clear winner.

Step 5 — Build the Canonical Answer and Flag

Join the 20 winning option IDs (in ascending round order) together with colons:

```
d1e9c18f8d7a690b:c4a3e3de3a7964be:5661bd122ee9cfd9:3924e7118e4280db:
774799984668f709:4fb999f52a97e651:215981b7e5d43e0c:3d8b31fb9a206803:
7f934ac6a07e2b87:09fc060d9a7c31d1:264615b419e8ef39:49eb396ad5f8b0fc:
52e619c19408eecb:b526dfb96eca49df:dc121f59c9f6b03a:d553fab2708d21dd:
19a54f259caeadd0:3c59051871fb7172:1af64914eebfbb6a:68645d185c0bd469
```

The SHA-256 hash of this UTF-8 string is:

```
09377b3d6e71ac7a337932b19e2cd339a8610f5d4f7cb14d50fd256e9f0dbae9
```

Take the first 32 hex chars and stick in the right format:

```
0xV01D{09377b3d6e71ac7a337932b19e2cd339}
```

Full solve script

```python
import json
import hashlib
from collections import defaultdict
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding
from cryptography.exceptions import InvalidSignature

keyring = json.load(open('keyring.json'))
ballots = json.load(open('ballots.json'))

pubkeys = {k: serialization.load_pem_public_key(pem.encode()) for k,pem in keyring.items()}

def canonical_vote_bytes(vote):
    return json.dumps(vote, sort_keys=True, separators=(',',':'), ensure_ascii=True).encode('ascii')

valid_votes = []
for ballot in ballots:
    vote = ballot['vote']
    sig = bytes.fromhex(ballot['signature'])
    desk,epoch,rnd = vote['desk'],vote['epoch'],vote['round']

    # Reject old votes
    if epoch != rnd // 5:
        continue

    pubkey = pubkeys.get(f'{desk}:{epoch}')
    if not pubkey:
        continue

    try:
        pubkey.verify(sig,canonical_vote_bytes(vote),
                      padding.PSS(mgf=padding.MGF1(hashes.SHA256()),salt_length=32),
                      hashes.SHA256())
        valid_votes.append(vote)
    except InvalidSignature:
        pass

round_option_desks = defaultdict(lambda:defaultdict(set))
for v in valid_votes:
    round_option_desks[v['round']][v['option']].add(v['desk'])

winners = {}
for rnd,options in round_option_desks.items():
    for opt,desks in options.items():
        if len(desks)>=3:
            winners[rnd]=opt

canon = ':'.join(winners[r] for r in sorted(winners))
digest = hashlib.sha256(canon.encode('utf-8')).hexdigest()

print('FLAG:', f'0xV01D{{{digest[:32]}}}')
```

Results

|Item|Value|
|---|---|
|Total ballots|320|
|Rejected (epoch mismatch - 'old votes')|80|
|Rejected (bad rsa-pss sig - 'rejected messages')|80|
|Valid votes (after desk-dupe)|160 (collapsed desk/round/option)|
|Rounds (all won with a 3/4 quorum)|20 / 20
|**Flag**|`0xV01D{09377b3d6e71ac7a337932b19e2cd339}`



---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
