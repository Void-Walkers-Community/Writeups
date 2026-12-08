Through The Gates — bi0sCTF (crypto, easy) — writeup
Flag: bi0sCTF{7h3_d347hc47ch3r_c0uld_n0_l0ng3r_c47ch_m3}

Challenge: a toy KZG/PLONK-style verifier (kzg.py, chall.py). You must submit a
JSON with selector (16 field elements), W_zeta, W_zomega (G1 points). The
verifier checks (1) commit(sorted(selector)) == C_qL, then (2) a KZG multi-opening
pairing equation. Passing prints the flag.

Stage 1 — paying the toll (recovering the secret selector)
gen() commits to qL = sorted(sel) for 16 random nonzero scalars sel, and the
commitment is binding (you'd need a degree-15 polynomial vanishing at the unknown
tau to collide), so the true selector is mandatory.

The only thing linking the instance to sel is the toll:

python
b = [sum(a*x for a, x in zip(sel, row)) % R for row in X]   # X secret 32x16, entries in {0,1}
i.e. b = X·sel mod R with X a secret coin-toss matrix — a hidden subset sum.
The passable() check only guarantees GF(2)-rank < 16, which is irrelevant mod the
prime R; the system is full-rank over Z_R. Nguyen–Stern style recovery:

LLL the lattice L = {v ∈ Z^32 : v·b ≡ 0 (mod R)} (basis: R·e0 plus
e_i − (b_i/b_0 mod R)·e0). Its 16 short vectors (‖v‖² ≈ 16–18, vs ≈ 8·10^8 for
the rest) are exactly the integer left-kernel Λ_Z of X — for short v,
v·b ≡ 0 mod R forces v·X = 0 over Z.
Compute the saturated kernel lattice S = {w ∈ Z^32 : Λ_Z·w = 0} by unimodular
column elimination (ker(M) = trailing columns of U where M·U = [L|0]).
The columns of X are {0,1}-vectors of S. Every {0,1}-vector sits at
distance² exactly 32·(1/2)² = 8 from t = 0.5·(1,…,1), so a small-radius CVP
enumeration around t (radius² = 9) returns exactly the 16 columns of X.
Solve [cols]·s ≡ b (mod R) (full rank mod R ⇒ unique solution) → sel.
Verified locally: commit(sorted(sel)) == C_qL ✓.
Stage 2 — "both gates, or neither" (pairing forgery)
The transcript derives β, γ, α, ζ, ν and μ from commitments, evals and the
(sorted) selector — μ comes from tr, not from the opening fork, so it does
not depend on the submitted W points. With sel forced, every challenge is
determined and F_zeta, F_zomega are computable. The final check is

text
e(τ·G2, W_ζ + μ·W_ζω) == e(G2, F_ζ + ζ·W_ζ + μ·F_ζω + μ·ζω·W_ζω)
with ζ, ζω, μ known scalars — a linear equation in two G1 points we choose. Force
both sides to zero ("both gates, or neither"):

text
W_ζ   = −(F_ζ + μ·F_ζω)·(ζ − ζω)^{−1}
W_ζω  = −μ^{−1}·W_ζ
Then W_ζ + μ·W_ζω = 0 and F_ζ + ζ·W_ζ + μ·F_ζω + μ·ζω·W_ζω = 0, so both
pairings equal the identity and the equation holds without knowing τ. The random
evals/commitments are never checked for consistency, so no real opening proof is
needed.

Solve time per instance ≈ 0.3 s (fpylll LLL + exact-rational enumeration).
Exploit validated end-to-end against a local replica (challenge's own verify()
returns works=True, stage="opening"), then run live.

---
* [🔙 Back to Cryptography Directory](../)
* [🔙 Back to Cryptography Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
