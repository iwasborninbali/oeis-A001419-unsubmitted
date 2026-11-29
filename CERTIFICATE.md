# Verification certificate

## Claim

Madras's pattern theorem supplies a reference for the limiting assertion in A001419.

## Evidence

| What | Path | Author and date | Coverage | Result |
|---|---|---|---|---|
| Producer | Lab answer, provenance in README | ChatGPT, 2026-11-12; review by Claude Code | Pattern theorem and holey limit | Reference identified |
| Independent source check | [Madras preprint](https://arxiv.org/pdf/math/9902161), abstract and introduction p. 5 | OpenAI Codex, 2026-11-13 | Source statement and ring mechanism | Matches the proposed application |

The independent check shares no code; it reads the same paper and uses the same mathematical ring construction.

## Replayed for this repository

2026-11-13, macOS local workstation: opened the arXiv abstract and PDF, checked the theorem's pattern and exceptional-fraction description and matched it to the vacant-centre ring. No calculation or log is needed for this source check.

## Not covered

The paper's own proof was not reverified, nor were the OEIS terms independently enumerated. The theorem's application is summarized rather than re-proved here.

## Guide's independent check

29 November 2026, the lab's guide (Claude), on the lab's server. Source read: arXiv:math/9902161 (PDF of 33 pages,
SHA-256 c1823284...), dated July 6, 1999.

- Section 2.3 defines a pattern P = (P1, P2) (a cluster contains P when it contains all of P1 and none of P2) and
  calls it proper when clusters of infinitely many sizes contain it. Theorem 2.1 (the Pattern Theorem): under the
  cluster axioms (CA1), (CA2), (CA4), for a proper pattern P there is an epsilon > 0 such that the weighted sum of the
  clusters of size n with at most epsilon*n translates of P has a strictly smaller exponential growth rate than the
  sum over all clusters of size n. Section 3.4: "the assumptions of the Pattern Theorem hold for bond animals, site
  animals, and bond trees on any of the lattices of Section 3.1, with any weights satisfying (CA2)". The introduction
  says the same in words: "almost all" means "except for an exponentially small fraction".
- The application, checked by the guide: site animals of Z^2 counted by sites, up to translation, are the fixed
  polyominoes. Take P1 = the eight cells around a cell c and P2 = {c}. P is proper (attach a tail of any length to
  the ring). A polyomino that contains a translate of P has the vacant cell c enclosed, so it has a hole. With all
  weights 1 the theorem says that the fixed polyominoes with no occurrence of P, hence those without holes, are an
  exponentially small fraction of all fixed n-cell polyominoes. A free polyomino corresponds to between 1 and 8
  fixed ones and having a hole does not depend on the position, so the fraction of free polyominoes without holes is
  at most 8 times that: it tends to 0, and a(n)/A000105(n) tends to 1.
- The live entry A001419 (revision #81 of 17 Nov 2026) still has John Mason's conjecture of 6 Sep 2022 and no
  reference to Madras; A000105 has the same conjecture with Johann Peters's note of 6 Jan 2024 ("This is true, a
  consequence of Madras's 1999 pattern theorem") and the reference line. So A001419 lacks only the reference.
- Not checked by the guide: the proof of the Pattern Theorem itself.


## Verdict

complete — the source was read and matches the claimed reference.
