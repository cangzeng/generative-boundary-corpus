# generative-boundary-corpus

Public intake corpus for the eleven-volume **Generative Boundary** series (volumes A–K, 2026-12-22/23). The repository preserves each volume as a byte-identical PDF and exposes a searchable text track for extraction, anchoring, and open-problem mining.

## What is here

- `attachments/ATT-01.pdf` … `attachments/ATT-11.pdf` — authoritative PDF track (11 files, 441 pages total).
- `text/ATT-01.md` … `text/ATT-11.md` — extraction track generated with PyMuPDF; **the PDF remains authoritative** whenever the two tracks disagree.
- `MANIFEST.txt` — SHA-256 for all 22 corpus files, one `<sha256>  <relative-path>` record per line.
- `ANCHORING.md` — volume map, anchor syntax, and quote verification rules.
- `AGENT-FACING.md` — read protocol, claim ceiling, and routing criteria.
- `QUESTIONS.md` — 13 explicitly stated open problems `QGB-01` … `QGB-13`; all routed to mathematics (physics 0, falsification 0).
- `docs/CORPUS-INTAKE-2026-12-23.md` — intake and verification record.
- `docs/QUESTION-TRIAGE-2026-12-23.md` — triage, routing, and maturity record.
- `artifacts/QGB-02/` — half-product: finite census of poset attainers for n ≤ 6, with script, two runs, and receipt.
- `artifacts/QGB-13/` — half-product: finite census of d(P) vs w(P) for n ≤ 6, with script, two runs, and receipt.

## Volumes

| # | Vol | Pages | Title | PDF SHA-256 (prefix) | Text SHA-256 (prefix) |
|---|-----|-------|-------|----------------------|-----------------------|
| 01 | A | 39 | Overlap Energy of Covering Codes, the Defect Staircase and the Rate-Distortion Boundary - Exact Lower Bounds and Classification Readings at Fixed Block Length | `ecc8335b171e` | `1c9c88a00f1c` |
| 02 | B | 38 | The Minimal Undecidable Kernel of Boolean Constraint Languages - Six-Property Killer Sets, the Classification of Coverings and the Four-Constraint Bound | `7c104d80a9c7` | `4be672bf58f3` |
| 03 | C | 37 | Second-Order Recursive Types of Finite Labelled Linear Orders - Finite Automata, the Classification of Singleton Types and the Threshold for Pure Order | `1ec43dca735a` | `e2cfd7331435` |
| 04 | D | 37 | Subextremal Gap Theorems for Linear Extensions of Finite Posets and Symmetric Ideal Chains | `a5096f6c5627` | `584ecec001f7` |
| 05 | E | 41 | Constraint Deficit and Minimal Description - The Formal Limits of Generative Order | `5b1aac5771c9` | `e876e6f0ce29` |
| 06 | F | 41 | Functorial Bookkeeping of Tool Signatures and Conditional Stratification | `d96c35b97a6b` | `634bec099af0` |
| 07 | G | 47 | The Applicability Boundary of Formal Tools - Covering, Isomorphism Invariance and Model-Theoretic Limits | `318b5a157dc8` | `71680735dbdf` |
| 08 | H | 43 | Minimum Description Length as a Candidate for Generative Order - A Falsification Structure | `78fc29c47f61` | `9f2744b76875` |
| 09 | I | 44 | Five Breaks and Closure Criteria of the Metric, Order and Generation Routes | `587086a3a7af` | `65c4144aeb44` |
| 10 | J | 43 | Three-Layer Convergence - A Unified Formulation of Quantity, Order and Generation Records | `d4b65265a534` | `8e87e48724ce` |
| 11 | K | 31 | The 2-Boundary Defect of Finite Partial Orders - Mod-2 Rank Inequalities, a Decomposition Calculus and the Crown Threshold | `0bb874e1498e` | `5578f9fb1518` |

Full hashes are in `MANIFEST.txt`. The extracted text is not hand-edited; regenerate from the PDF if in doubt.

## Open problems at a glance

`QUESTIONS.md` lists 13 open problems. Two have attached half-products (`QGB-02`, `QGB-13`); the other eleven are pre-registered with an open artifact slot. No entry is a claimed solution and no entry attains the claim ceiling of the source volume.

| ID | Vol | Title | Maturity |
|----|-----|-------|----------|
| [QGB-01](QUESTIONS.md#qgb-01) | C | 更大字母表上的 singleton 逆命题 | 前置注册（artifact slot open） |
| [QGB-02](QUESTIONS.md#qgb-02) | D | 子极值界等号者的分类（n > w+1） | 半成品（n≤6 有限普查；一般分类未决） |
| [QGB-03](QUESTIONS.md#qgb-03) | E | 一阶矩界与随机 k-SAT 真实阈值之间的差距 | 前置注册（artifact slot open） |
| [QGB-04](QUESTIONS.md#qgb-04) | E | Horn 类与全 CNF 之间可判定岛的边界 | 前置注册（artifact slot open） |
| [QGB-05](QUESTIONS.md#qgb-05) | E | 率失真界（rate–distortion bound）的可达性 | 前置注册（artifact slot open） |
| [QGB-06](QUESTIONS.md#qgb-06) | F | 非 thin 范畴中的自动自然性 | 前置注册（artifact slot open） |
| [QGB-07](QUESTIONS.md#qgb-07) | F | 二维化（two-dimensionalisation）与可检查判据 | 前置注册（artifact slot open） |
| [QGB-08](QUESTIONS.md#qgb-08) | F | conditional stratification 的反向恢复 | 前置注册（artifact slot open） |
| [QGB-09](QUESTIONS.md#qgb-09) | J | Theorem 4 的紧下界与混合链＋反链精确计数 | 前置注册（artifact slot open） |
| [QGB-10](QUESTIONS.md#qgb-10) | J | Theorem 3 的算法化与计数刻画 | 前置注册（artifact slot open） |
| [QGB-11](QUESTIONS.md#qgb-11) | J | 三层的联合编码 | 前置注册（artifact slot open） |
| [QGB-12](QUESTIONS.md#qgb-12) | J | 定位 Chaitin 常数 c | 前置注册（artifact slot open） |
| [QGB-13](QUESTIONS.md#qgb-13) | K | d(P) = w(P) 等号的结构刻画 | 半成品（n≤6 有限普查；结构刻画未决） |

## Citation and anchoring

Cite an anchor as `generative-boundary-corpus/text/ATT-NN.md@<full-commit-sha>:"<exact quote>"` and give the matching PDF path `attachments/ATT-NN.pdf`. Quote matching is byte-exact on the pinned commit; see `ANCHORING.md` for the volume map and checks.

## Reading order

1. `AGENT-FACING.md` for the claim ceiling and read protocol.
2. `ANCHORING.md` for the volume map and anchor syntax.
3. `QUESTIONS.md` for the 13 mined open problems.
4. `docs/QUESTION-TRIAGE-2026-12-23.md` for routing and maturity.
5. `MANIFEST.txt` to verify file bytes.
