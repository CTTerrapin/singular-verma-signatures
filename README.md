# A chamber sign in the signature character recurrence of Lariviere and Yee

A proposed correction to Theorem 8.1 of Lariviere and Yee, including a counterexample, chamber-dependent recurrence and signed cancellation identity.

**Preprint v1 · 16 December 2026 · Not peer reviewed**

[Read the four-page PDF](Chamber_Sign_v1.pdf) · [Preprint page](https://chamber-sign-tavolieri.deepcrates.chatgpt.site/) · [Cite this work](CITATION.md)

Chris Tavolieri initiated and directed this investigation of [Lariviere and Yee, Theorem 8.1](https://doi.org/10.4153/S0008439526101647). ChatGPT generated the counterexample, mathematical arguments, draft, code and formal checks. Page 4 of the note details the scope of verification.

## The example

In type A₂, let the singular weight be the fundamental weight fixed by the simple reflection *s*. Write *t* for the other simple reflection. The two reduced words *sts* and *tst* represent the same Weyl group element. For row *st*, the printed recurrence assigns them different values in the first column.

| Reduced word | Printed recurrence | Proposed correction |
| --- | --- | --- |
| *sts* | (2, 2, 1) | (2, 2, 1) |
| *tst* | (6, 2, 1) | (2, 2, 1) |

A separate one-step calculation gives a signature of −2 where the printed rule predicts +2. The note derives a chamber-dependent sign, characterizes the obstruction and evaluates an alternating sum at *q* = −1.

Lean checks the finite contradictions. The computation of the signed identity covered 254,424 rows in seven root systems. The general proofs await independent specialist review.

## Verify the PDF

The [timestamp bundle](Chamber_Sign_v1_Timestamp.zip) contains the FreeTSA receipt, certificates and verification instructions. FreeTSA timestamped the [original manifest](SHA256SUMS.txt) on 16 December 2026 at 19:44:44.356 UTC. The first entry identifies the PDF. The second identifies a separately retained source archive. Leave the manifest intact to verify the receipt.

From the repository directory, verify the public PDF with OpenSSL.

```sh
openssl dgst -sha256 Chamber_Sign_v1.pdf
```

Compare the digest with the first line of the manifest. For the signed verification, follow the README in the timestamp bundle. The timestamp supports the existence of the recorded files by that time. It does not certify authorship, first discovery or mathematical correctness.
