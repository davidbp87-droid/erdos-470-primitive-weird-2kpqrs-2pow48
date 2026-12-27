# Submission — Erdős #470 finite partial (not complete, not prize-eligible)

Claim: complete census of primitive weird numbers of the form
n = 2^k·p·q·r·s (k ≥ 1, p < q < r < s odd primes; OEIS A258884 form)
for n ≤ 2^48 = 281,474,976,710,656: 96 terms, listed with
factorisations and Δ(n) = σ(n) − 2n in data/terms_2pow48.txt,
34 of them above 1,590,817,681,408 (largest A002975 b-file term)
and 14 above 2^46 (extending our 82-term census to 2^46 of
2026-12-27; largest term 251,335,756,526,368).
Erdős #470 (odd weird number, $10; infinitude of primitive weird
numbers) remains open; nothing here is prize-eligible.

Prior work declared: OEIS A258884 b-file 24 terms to 9,843,119,884;
A002975 b-file 1161 terms to 1,590,817,681,408; sen-ltd/weird-numbers
complete census below 2^36 (52 terms of this form, reproduced
exactly by our code); Amato–Hasler–Melfi–Parton arXiv:1803.00324
individual 5-distinct-prime examples, some > 2^46 (one of the
14 new-range terms is their 83,701,780,710,848) — completeness
to 2^48 is claimed, not novelty of every term. Dec-2026 #470 work
(Yu Zenodo 2026-12-01; excess-five Zenodo 2026-12-10; EPAD
2026-12-11; Parton et al. RH-conditional infinitude, Palomar
2026-12-24) does not contain this census. Novelty checked
2026-12-27 (OEIS incl. b-files, Zenodo/DataCite, EPAD, literature):
negative search, no priority proof.

Verification: exact enumeration/classification in code/census470.c
(greedy certificates + exact subset-sum residue test); independent
Python verifier code/verify_terms.py with negative controls;
independent Python re-enumeration code/reenumerate.py at 2^36
agreeing with the C census and with sen-ltd's 52 terms; ./run.sh
PASS from a clean copy; SHA256SUMS included.

Signed: David Balsa <davidbp87@gmail.com>
Consent to submit: yes.
AI disclosure: Muse (Meta) Spark 1.3 produced this work; David
authorised it and did not personally check it. No peer review.
