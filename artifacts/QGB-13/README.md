# QGB-13 half-product — finite census of d(P) vs w(P), n ≤ 6

## What this is

This directory is a **half-product** attached to `QGB-13` (Volume K, the open structural question: when does `d(P) = w(P)` hold?). It records a reproducible finite census for `n ≤ 6`; it does **not** settle the structural characterization.

Files:

- `twoboundary_census_n6.py` — stdlib-only checker (also at `checker/twoboundary_census_n6.py` in `cangzeng/agent-math-ledger`).
- `run1.txt`, `run2.txt` — two byte-identical runs; see `receipt.json`.
- `receipt.json` — command, hashes, exit code, run metadata.

## What the checker does

1. Enumerates all labelled finite posets on `n ≤ 6` elements; counts `1, 3, 19, 219, 4231, 130023`.
2. Computes `w(P)` (width) and `rank_F2(Z_P)` of the strict-order matrix; sets `d(P) = n − rank_F2(Z_P)`.
3. Verifies `d(P) ≥ w(P)` for every enumerated poset (Theorem 2.3 of Volume K): **0 violations**.
4. Reproduces the Volume K sentence at `n ≤ 5`: 4473 labelled posets, 266 with `d > w`, 4207 with `d = w` — **matches exactly** (`N_LE_5_TOTAL=4473 D_GT_W=266 D_EQ_W=4207`).
5. Extends the census to `n = 6`: 130023 labelled posets, 11690 with `d > w`, 118333 with `d = w`; per-width strict-inequality counts `w=2: 5850`, `w=3: 5600`, `w=4: 240`.

## Result lines

```
LABELED_POSET_COUNTS=1,3,19,219,4231,130023
N=4 TOTAL=219 D_GT_W=6 D_EQ_W=213
N=5 TOTAL=4231 D_GT_W=260 D_EQ_W=3971
N=6 TOTAL=130023 D_GT_W=11690 D_EQ_W=118333
N=6 D_GT_W_BY_WIDTH=2:5850,3:5600,4:240
THEOREM_2_3_D_LT_W_VIOLATIONS_N_LE_6=0
N_LE_5_TOTAL=4473 D_GT_W=266 D_EQ_W=4207
SUMMARY_SHA256=06fb24640a8a76127a382b224d6d0450d19b905020dbc432d7c34cedc344c886
RESULT: N6_TWOBOUNDARY_CENSUS_PASS
```

## Claim ceiling

This is a finite verification up to `n = 6` on labelled posets. It reproduces Volume K's `n ≤ 5` count and adds the `n = 6` numbers. It does **not** characterize the equality `d(P) = w(P)` structurally; `QGB-13` remains an open artifact slot in the math ledger (`ROW-2026-0347`, `A1-artifact` open). The attached recompute slot `T1-recompute` is a bounded receipt, not a solution.

## Rerun

From the math-ledger repository root:

```
python3 checker/twoboundary_census_n6.py
```

Expected final line: `RESULT: N6_TWOBOUNDARY_CENSUS_PASS`. The script is stdlib-only and prints no time or random values; two runs are byte-identical.