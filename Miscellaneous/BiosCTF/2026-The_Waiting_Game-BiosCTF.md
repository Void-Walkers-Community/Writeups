The Waiting Game — Solution Writeup
Challenge: The Waiting Game (Misc, 100 pts) — http://3.111.13.29:38333/
Flag: bi0s{IbieD/mG0Bawba7s7NIABA==}
Recovered secret: 327c433c883379e4eb (18 hex chars)

The service
Each session gets a secret: 18 chars from 0123456789abcdef, padded with "x"*6.
POST /check {"pattern": ...} runs re.match(pattern, secret + "xxxxxx") in a
subprocess and returns the exact CPU time of the match (worker.py).
Limits: 300 requests/session, 300-char patterns, 3s hard timeout.
No other feedback — the timing is the only oracle.
Vulnerability: regex backtracking as a timing amplifier
Python's re backtracks. The pattern (?:[0-9a-f]|.)*! (with ! absent from the
target) has two ways to consume every hex character and one way for every x,
so when the overall match fails it enumerates ~2^18 = 262k combinations — a
measurable ~60–100 ms — while a pattern that fails early costs ~0 ms.

Turning it into a 1-bit oracle per request
Gate the blowup behind a lookahead that tests position j against a candidate set S:

text
(?=.{j}[S])(?:[0-9a-f]|.)*!
char at position j in S → lookahead passes → full 2^18 blowup (~90 ms)
char at position j not in S → lookahead fails instantly (~0 ms)
The two regimes are separated by ~90 ms against ~0.1 ms of noise, so a 3 ms
threshold is unambiguous.

Recovery: binary search per position
For each of the 18 positions, binary-search the 16-char alphabet (4 requests each,
splitting S in half every step). Total: ~75 requests out of the 300 budget.

Final one-query verification: (?=<full guess>)(?:[0-9a-f]|.)*! blows up only if
the entire 18-char guess is correct — it passed (98 ms), then
POST /submit {"guess": "327c433c883379e4eb"} returned the flag.

---
* [🔙 Back to Miscallaneous Directory](../)
* [🔙 Back to Miscellaneous Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
