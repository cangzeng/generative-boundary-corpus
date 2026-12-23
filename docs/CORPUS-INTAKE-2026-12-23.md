# Corpus intake record — 2026-12-23

## Source

- Source directory: `F:\投稿\101\物理\555\0生成与边界RGO-D-R-F`
- Volumes ingested: 11 PDFs, volumes A–K (`Generative Boundary A` … `Generative Boundary K`), dated 2026-12-22/23.
- Page total: **441** (A 39, B 38, C 37, D 37, E 41, F 41, G 47, H 43, I 44, J 43, K 31).
- Authors on the title pages: Zhou Changzheng, Zhou Ziqing.

## What was done

1. **Byte-identical PDF track.** Each source PDF was copied to `attachments/ATT-01.pdf` … `attachments/ATT-11.pdf` in A→K order. SHA-256 is recorded in `MANIFEST.txt`.
2. **Text track.** Full text was extracted from each PDF with PyMuPDF and written to `text/ATT-01.md` … `text/ATT-11.md` (UTF-8, LF). The extracted text is not hand-edited. The PDF remains authoritative.
3. **Manifest.** `MANIFEST.txt` contains 22 lines in the form `<sha256>  <relative-path>` (11 PDFs + 11 text files). `.gitattributes` sets `* -text` to preserve bytes.
4. **Documentation.** `README.md`, `AGENT-FACING.md`, `ANCHORING.md`, `QUESTIONS.md`, and this record were written from the actual files and verified quotes.
5. **Open-problem mining.** 13 explicit open-problem passages were selected from volumes C, D, E, F, J, K; each quote was checked in both the text track and the PDF text layer on 2026-12-23. Each candidate has a quote-prefix, locator, and line/page reference in `QUESTIONS.md`.
6. **Half-products.** Two finite-census artifacts were attached: `artifacts/QGB-02/` (poset attainers, n ≤ 6) and `artifacts/QGB-13/` (d(P) vs w(P), n ≤ 6). Each contains a stdlib-only checker, two byte-identical runs, and a receipt. Both checkers also live in `cangzeng/agent-math-ledger` under `checker/`.

## Verification record

- PDF SHA-256 values (full) are in `MANIFEST.txt`; text SHA-256 values are in `MANIFEST.txt` as well.
- For all 13 QGB candidates, the quote occurs as an exact substring in the cited text line and in the PDF extracted text layer (`text_lines` and `pdf_pages` recorded during intake).
- QGB-05 quote contains an en dash (`rate–distortion`); QGB-12 quote contains a curly apostrophe (`Chaitin’s`). Both were copied byte-exactly from the extraction.
- Source PDFs remain untouched at the source directory; only copies were placed in this repository.

## Delivery

- Repository: `https://github.com/cangzeng/generative-boundary-corpus` (public; created via GitHub web UI over local Edge CDP on 2026-12-23).
- Commit anchors are pinned by full commit SHA after the repository is committed and pushed; see `ANCHORING.md` for the anchor syntax.

## Known limits

- Extraction order follows the PDF text layer; tables and formulas may require reading the PDF visually.
- This intake does not verify the mathematical correctness of the volumes or the novelty/current status of the listed open problems.
- Two finite censuses cover `n ≤ 6` only; neither settles its general open problem.