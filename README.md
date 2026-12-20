# A chamber sign in the signature character recurrence of Lariviere and Yee

A proposed correction to Theorem 8.1 of Lariviere and Yee, including a counterexample, chamber-dependent recurrence and signed cancellation identity.

**Preprint v1 · 16 December 2026 · Not peer reviewed**

[Read the four-page pseudonymous PDF](Chamber_Sign_v1.pdf) · [Cite this work](CITATION.md)

C. T. Terrapin initiated and directed this investigation of [Lariviere and Yee, Theorem 8.1](https://doi.org/10.4153/S0008439526101647). ChatGPT generated the counterexample, mathematical arguments, draft, code and formal checks. Page 4 of the note details the scope of verification.

## The example

In type A₂, let the singular weight be the fundamental weight fixed by the simple reflection *s*. Write *t* for the other simple reflection. The two reduced words *sts* and *tst* represent the same Weyl group element. For row *st*, the printed recurrence assigns them different values in the first column.

| Reduced word | Printed recurrence | Proposed correction |
| --- | --- | --- |
| *sts* | (2, 2, 1) | (2, 2, 1) |
| *tst* | (6, 2, 1) | (2, 2, 1) |

A separate one-step calculation gives a signature of −2 where the printed rule predicts +2. The note derives a chamber-dependent sign, characterizes the obstruction and evaluates an alternating sum at *q* = −1.

Lean checks the finite contradictions. The computation of the signed identity covered 254,424 rows in seven root systems. The general proofs await independent specialist review.

## Verify the PDF

The current PDF is a pseudonymous reading copy of version 1. Its identifying text and metadata were updated; the mathematical content and disclosures are unchanged. Verify this copy with:

```sh
sha256sum -c READING_COPY_SHA256SUMS.txt
```

The [timestamp bundle](Chamber_Sign_v1_Timestamp.zip) and [original signed manifest](SHA256SUMS.txt) are unchanged. FreeTSA timestamped that manifest on 16 December 2026 at 19:44:44.356 UTC, identifying the original PDF and separately retained source archive. The [original PDF at its historical commit](https://github.com/CTTerrapin/singular-verma-signatures/blob/e730c2862781c0733d78889bb73d92f49595c559/Chamber_Sign_v1.pdf) is the exact file to use for that verification, not the current reading copy. Follow the instructions in the timestamp bundle for the signed verification. The timestamp supports existence of the recorded files by that time; it does not certify authorship, first discovery or mathematical correctness.
