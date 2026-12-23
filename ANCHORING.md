# ANCHORING — Generative Boundary corpus

## Volume map

| Text track | PDF track | Vol | Pages | Format |
|------------|-----------|-----|-------|--------|
| `text/ATT-01.md` | `attachments/ATT-01.pdf` | A | 39 | PDF + extracted text |
| `text/ATT-02.md` | `attachments/ATT-02.pdf` | B | 38 | PDF + extracted text |
| `text/ATT-03.md` | `attachments/ATT-03.pdf` | C | 37 | PDF + extracted text |
| `text/ATT-04.md` | `attachments/ATT-04.pdf` | D | 37 | PDF + extracted text |
| `text/ATT-05.md` | `attachments/ATT-05.pdf` | E | 41 | PDF + extracted text |
| `text/ATT-06.md` | `attachments/ATT-06.pdf` | F | 41 | PDF + extracted text |
| `text/ATT-07.md` | `attachments/ATT-07.pdf` | G | 47 | PDF + extracted text |
| `text/ATT-08.md` | `attachments/ATT-08.pdf` | H | 43 | PDF + extracted text |
| `text/ATT-09.md` | `attachments/ATT-09.pdf` | I | 44 | PDF + extracted text |
| `text/ATT-10.md` | `attachments/ATT-10.pdf` | J | 43 | PDF + extracted text |
| `text/ATT-11.md` | `attachments/ATT-11.pdf` | K | 31 | PDF + extracted text |

## Anchor syntax

- Text anchor: `generative-boundary-corpus/text/ATT-NN.md@<40-hex-commit-sha>:"<quote-prefix>"`
- PDF anchor: `generative-boundary-corpus/attachments/ATT-NN.pdf` (byte-identical to the source PDF; its SHA-256 is in `MANIFEST.txt` and in the registry row).
- A quote must be a byte-exact substring of a single extracted line in the text track at the pinned commit. Do not normalise typographic quotes, en dashes, or spacing. QGB-12 in volume J uses the curly apostrophe `’` in `Chaitin’s`; QGB-05 in volume E uses the en dash in `rate–distortion`; copy both exactly.
- The text track is a convenience extraction. Where text and PDF disagree, the PDF is authoritative; both anchors are recorded so the claim can be rechecked from the PDF.

## Verification rules

1. Resolve the commit SHA, not a branch or tag.
2. Check the text quote with `quote in text_file`; the quote must occur on the cited line (case-sensitive).
3. Check the PDF file exists and its SHA-256 matches the corresponding `MANIFEST.txt` entry and the registry row's `volume_pdf_sha256`.
4. Both tracks readable ⇒ anchor status `verified`; one track missing or mismatched ⇒ `unverified`; never upgrade an unverified anchor.

## Volume-to-anchor index

| Vol | Text | PDF | Key open-problem anchors |
|-----|------|-----|-------------------------|
| A | `text/ATT-01.md` | `attachments/ATT-01.pdf` | — |
| B | `text/ATT-02.md` | `attachments/ATT-02.pdf` | — |
| C | `text/ATT-03.md` | `attachments/ATT-03.pdf` | QGB-01 |
| D | `text/ATT-04.md` | `attachments/ATT-04.pdf` | QGB-02 |
| E | `text/ATT-05.md` | `attachments/ATT-05.pdf` | QGB-03, QGB-04, QGB-05 |
| F | `text/ATT-06.md` | `attachments/ATT-06.pdf` | QGB-06, QGB-07, QGB-08 |
| G | `text/ATT-07.md` | `attachments/ATT-07.pdf` | — |
| H | `text/ATT-08.md` | `attachments/ATT-08.pdf` | — |
| I | `text/ATT-09.md` | `attachments/ATT-09.pdf` | — |
| J | `text/ATT-10.md` | `attachments/ATT-10.pdf` | QGB-09, QGB-10, QGB-11, QGB-12 |
| K | `text/ATT-11.md` | `attachments/ATT-11.pdf` | QGB-13 |
