# Question triage record — 2026-12-23

## Routing rule

Candidates were routed by evidence, not by the source directory name. Although the source folder is under `物理`, **no candidate satisfied the physics or falsification admission fields**:

- **Mathematics**: a mathematical proposition with a settlement certificate class (all `Pi`) and no frozen observation window.
- **Physics**: requires a frozen window, tolerance band, direction stipulations, and cut registration (or an equivalent threshold/probe/data-unblinding structure). None of the 11 volumes supplies these for any candidate.
- **Falsification**: requires a prophecy with numeric threshold, a probe/observation channel, and a future observation window. None of the 11 volumes supplies these.

**Result: mathematics 13 / physics 0 / falsification 0.**

## Triage table

| ID | Vol | Source locator | Quote-prefix | Maturity | Ledger row / slot |
|----|-----|----------------|--------------|----------|-------------------|
| QGB-01 | C | Note 7.4, p. 13, line 582 | `the case of larger alphabets is left open` | 前置注册（artifact open） | ROW-2026-0335 / A1-artifact open |
| QGB-02 | D | §7 end matter / Appendix record, p. 21–22, lines 1125, 1278 | `classification of the attainer remains open there` | 半成品（n≤6 有限普查） | ROW-2026-0336 / A1-artifact open; T1-recompute receipt |
| QGB-03 | E | Index of techniques and open problems, item one, p. 39–40, line 2350 | `first moment bound and the true threshold` | 前置注册（artifact open） | ROW-2026-0337 / A1-artifact open |
| QGB-04 | E | Index of techniques and open problems, item two, p. 40, line 2356 | `the maximal extent of the decidable island` | 前置注册（artifact open） | ROW-2026-0338 / A1-artifact open |
| QGB-05 | E | Index of techniques and open problems, item three, p. 40, line 2360 | `the attainability of the rate–distortion bound` | 前置注册（artifact open） | ROW-2026-0339 / A1-artifact open |
| QGB-06 | F | Interfaces with later papers and open problems, first, p. 39, line 2140 | `First, automatic naturality in non-thin categories.` | 前置注册（artifact open） | ROW-2026-0340 / A1-artifact open |
| QGB-07 | F | Interfaces with later papers and open problems, second, p. 39–40, line 2146 | `Second, two-dimensionalisation.` | 前置注册（artifact open） | ROW-2026-0341 / A1-artifact open |
| QGB-08 | F | Interfaces with later papers and open problems, third, p. 40, line 2153 | `Third, reverse recovery of conditional stratification.` | 前置注册（artifact open） | ROW-2026-0342 / A1-artifact open |
| QGB-09 | J | §N Limitations, open problems and boundary of use, N.6, p. 38, line 2121 | `N.6 Open problem one (tight lower bound of Theorem 4)` | 前置注册（artifact open） | ROW-2026-0343 / A1-artifact open |
| QGB-10 | J | §N Limitations, open problems and boundary of use, N.7, p. 38, line 2126 | `N.7 Open problem two (algorithmising Theorem 3)` | 前置注册（artifact open） | ROW-2026-0344 / A1-artifact open |
| QGB-11 | J | §N Limitations, open problems and boundary of use, N.8, p. 38, line 2131 | `N.8 Open problem three (joint coding of the three layers)` | 前置注册（artifact open） | ROW-2026-0345 / A1-artifact open |
| QGB-12 | J | §N Limitations, open problems and boundary of use, N.9, p. 38, line 2136 | `N.9 Open problem four (locating Chaitin’s constant)` | 前置注册（artifact open） | ROW-2026-0346 / A1-artifact open |
| QGB-13 | K | §2.2, p. 6, line 236 | `When the equality d(P) = w(P) holds is a structural` | 半成品（n≤6 有限普查） | ROW-2026-0347 / A1-artifact open; T1-recompute receipt |

## Half-products

- **QGB-02 / ROW-2026-0336.** `artifacts/QGB-02/` — checker `poset_attainers_n6.py`. Enumerates all labelled posets `n ≤ 6`; 0 violations of the subextremal gap; n=5 labelled attainers 640, n=6 5580 (w=2:2880, w=3:2160, w=4:480, w=5:60); 16 isomorphism classes at n=6 (4/6/4/2 by width), all chain ordinal sums of n=5 attainers or the n=w+1 base pair; no unaccounted sporadic class. General classification remains open (`A1-artifact` open).
- **QGB-13 / ROW-2026-0347.** `artifacts/QGB-13/` — checker `twoboundary_census_n6.py`. Reproduces Volume K's n≤5 count exactly: 4473 labelled posets, 266 with d>w; extends to n=6: 130023 labelled posets, 11690 with d>w and 118333 with d=w; 0 violations of d≥w. Structural characterization remains open (`A1-artifact` open).

Both recompute receipts live in `data/run-proof.json` in `cangzeng/agent-math-ledger` under keys `ROW-2026-0336/T1-recompute` and `ROW-2026-0347/T1-recompute`; identical stdout copies and receipts are in the two artifact directories.

## Claim ceilings

- `mined-open-item` does not assert truth, importance, novelty, or current literature status.
- The two finite censuses are bounded to `n ≤ 6`; they do not settle the general open problems and no row state is upgraded to `VERIFIED`.
- All 13 rows remain `SUSPENDED` with empty `certificate_status.certificates`.