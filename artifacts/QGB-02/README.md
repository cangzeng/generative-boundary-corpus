# QGB-02 half-product — finite census of attainer posets, n ≤ 6

## What this is

This directory is a **half-product** attached to `QGB-02` (Volume D, the open classification of attainers of the subextremal bound `e(P) = (w+1)(w−1)!` for `n > w+1`). It does **not** settle the general classification; it records a reproducible finite census for `n ≤ 6`.

Files:

- `poset_attainers_n6.py` — stdlib-only checker (also at `checker/poset_attainers_n6.py` in `cangzeng/agent-math-ledger`).
- `run1.txt`, `run2.txt` — two byte-identical runs; see `receipt.json` for hashes.
- `receipt.json` — command, hashes, exit code, and run metadata.

## What the checker does

1. Enumerates all labelled finite posets on `n ≤ 6` elements (extension by one element with down-set/up-set pairs); counts are `1, 3, 19, 219, 4231, 130023`.
2. Computes width `w(P)` and number of linear extensions `e(P)` by exact subset dynamic programming.
3. Verifies the subextremal gap `e(P) > w! ⇒ e(P) ≥ (w+1)(w−1)!` over all posets with `n ≤ 6`: **0 violations**.
4. Counts labelled attainers `e(P) = (w+1)(w−1)!` for `w ≥ 2`:
   - `n = 5`: 640 total — `w=2: 360`, `w=3: 240`, `w=4: 40`.
   - `n = 6`: 5580 total — `w=2: 2880`, `w=3: 2160`, `w=4: 480`, `w=5: 60`.
5. Checks the Volume D datum at `n = 5, w = 2`: 360 labelled attainers split into 3 isomorphism classes of size 120 each (the two chain-sum families plus the extra class reported in Volume D); **PASS**.
6. Canonically labels all `n = 6` attainers over all `6!` permutations and records isomorphism classes:
   - `w=2`: 4 classes (4 × 720);
   - `w=3`: 6 classes (6 × 360);
   - `w=4`: 4 classes (4 × 120);
   - `w=5`: 2 classes (2 × 30).
7. Classifies each `n = 6` class: remove a global max/min and check whether the residual `n = 5` poset is an attainer; if the width satisfies `n = w+1`, treat it as the base pair `Q_w, Q_w^d`. Every class is accounted for; `unaccounted = 0`.

## Result lines

```
LABELED_POSET_COUNTS=1,3,19,219,4231,130023
THEOREM_3_2_GAP_VIOLATIONS_N_LE_6=0
N5_ATTAINERS_LABELED_TOTAL=640
N5_ATTAINERS_BY_WIDTH=2:360,3:240,4:40
PAPER_N5_W2_CHECK labelled=360 classes=3 class_sizes=120,120,120
N6_ATTAINERS_LABELED_TOTAL=5580
N6_ATTAINERS_BY_WIDTH=2:2880,3:2160,4:480,5:60
N6_CLASSES w=2 labelled=2880 classes=4 sizes=720,720,720,720 chain_ext=4 base=0 unaccounted=0
N6_CLASSES w=3 labelled=2160 classes=6 sizes=360,360,360,360,360,360 chain_ext=6 base=0 unaccounted=0
N6_CLASSES w=4 labelled=480 classes=4 sizes=120,120,120,120 chain_ext=4 base=0 unaccounted=0
N6_CLASSES w=5 labelled=60 classes=2 sizes=30,30 chain_ext=0 base=2 unaccounted=0
SUMMARY_SHA256=b93e26749ec858f3ce084b0f78afa3dcadaf4a571b433e8004a053804ed624b1
RESULT: N6_ATTAINER_CENSUS_PASS
```

## Claim ceiling

This is a finite check up to `n = 6` on labelled posets. It confirms the `n = 5, w = 2` datum of Volume D and shows that no sporadic class appears at `n = 6` beyond chain ordinal sums of `n = 5` attainers and the `n = w+1` base pair. It does **not** prove a classification for arbitrary `n`, and `QGB-02` remains an open artifact slot in the math ledger (`ROW-2026-0336`, `A1-artifact` open). The attached recompute slot `T1-recompute` is a bounded receipt, not a solution.

## Rerun

From the math-ledger repository root:

```
python3 checker/poset_attainers_n6.py
```

Expected final line: `RESULT: N6_ATTAINER_CENSUS_PASS`. The script is stdlib-only and prints no time or random values; two runs are byte-identical.