# AGENT-FACING — read protocol

## Scope

This repository is an **intake corpus** of the Generative Boundary volumes A–K. It stores the PDFs and extracted text, names explicitly stated open problems, and links two finite half-products. It is not a proof archive and does not certify any statement as true, new, or settled.

## Read order

1. `AGENT-FACING.md` (this file) — claim ceiling and protocol.
2. `ANCHORING.md` — volume map and exact anchor syntax.
3. `QUESTIONS.md` — QGB-01 … QGB-13 with source quotes.
4. `text/ATT-NN.md` — search the quote; consult `attachments/ATT-NN.pdf` when the text track is ambiguous.
5. `MANIFEST.txt` — verify hashes before relying on a file byte.

## Required checks before citing

- `source_anchor` must carry the full 40-hex corpus commit SHA and a byte-exact quote.
- `pdf_anchor` must carry the PDF path; compare its SHA-256 with `MANIFEST.txt` and the row's `volume_pdf_sha256`.
- `manifest_check` passes only if every referenced file matches its `MANIFEST.txt` line.
- If either track is missing or the quote is not found on the cited line, mark the anchor unverified and do not cite it as a mined-open-item.

## Claim ceiling

- `mined-open-item` means only: **the volume explicitly says the question is left open** (or uses equivalent wording). It does not mean the question is important, novel, or still open in the literature.
- The corpus does not claim that the volume's theorems are correct; proofs are the volume author's, not this repository's.
- A registry row with `state=SUSPENDED` and `certificate_status` empty is not a solution.
- A finite census is a bounded computational check, not a general classification. QGB-02 and QGB-13 remain open problems after their n ≤ 6 census half-products.

## Routing

Every candidate is routed by evidence, not by directory name. All 13 candidates came from the `物理` source folder, yet none satisfies the physics or falsification admission tests; all 13 are routed to **mathematics**.

- **Mathematics**: a proposition with a mathematical settlement certificate class (here all `Pi`) and no frozen measurement window.
- **Physics**: needs a frozen observation window, a tolerance band, direction stipulations, and a cut registration (or an equivalent threshold/probe/data-unblinding structure). None of the 11 volumes provides these for a candidate.
- **Falsification**: needs a prophecy with a numeric threshold, a probe/observation channel, and an observation window whose data release is future-dated. None of the 11 volumes provides these.

Counts: mathematics **13**, physics **0**, falsification **0**.

## Maturity vocabulary

- `前置注册（artifact slot open）` — proposition registered, artifact acceptance predicate declared, no artifact or receipt yet.
- `半成品（n≤6 有限普查）` — attached script, two byte-identical runs, and receipt for a finite census; the general question stays open.
