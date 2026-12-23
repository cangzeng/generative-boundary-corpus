# QUESTIONS — open problems mined from Generative Boundary A–K

13 explicitly stated open problems. Routing: **mathematics 13 / physics 0 / falsification 0**. All quotes are byte-exact in both the text track and the PDF track at the pinned corpus commit.

Maturity: `QGB-02` and `QGB-13` have attached finite-census half-products; the other eleven are pre-registered with an open artifact slot. No entry is a claimed solution.

| ID | Vol | Title | Maturity |
|----|-----|-------|----------|
| QGB-01 | C | 更大字母表上的 singleton 逆命题 | 前置注册（artifact slot open） |
| QGB-02 | D | 子极值界等号者的分类（n > w+1） | 半成品（n≤6 有限普查；一般分类未决） |
| QGB-03 | E | 一阶矩界与随机 k-SAT 真实阈值之间的差距 | 前置注册（artifact slot open） |
| QGB-04 | E | Horn 类与全 CNF 之间可判定岛的边界 | 前置注册（artifact slot open） |
| QGB-05 | E | 率失真界（rate–distortion bound）的可达性 | 前置注册（artifact slot open） |
| QGB-06 | F | 非 thin 范畴中的自动自然性 | 前置注册（artifact slot open） |
| QGB-07 | F | 二维化（two-dimensionalisation）与可检查判据 | 前置注册（artifact slot open） |
| QGB-08 | F | conditional stratification 的反向恢复 | 前置注册（artifact slot open） |
| QGB-09 | J | Theorem 4 的紧下界与混合链＋反链精确计数 | 前置注册（artifact slot open） |
| QGB-10 | J | Theorem 3 的算法化与计数刻画 | 前置注册（artifact slot open） |
| QGB-11 | J | 三层的联合编码 | 前置注册（artifact slot open） |
| QGB-12 | J | 定位 Chaitin 常数 c | 前置注册（artifact slot open） |
| QGB-13 | K | d(P) = w(P) 等号的结构刻画 | 半成品（n≤6 有限普查；结构刻画未决） |

<a id="qgb-01"></a>
## QGB-01 — 更大字母表上的 singleton 逆命题 (Volume C)

- **Source track**: `text/ATT-03.md`
- **PDF track**: `attachments/ATT-03.pdf`
- **Locator**: Note 7.4 (p. 13; extracted line 582)
- **Quote-prefix**: `the case of larger alphabets is left open`
- **Maturity**: 前置注册（artifact slot open）
- **Routing**: mathematics

**Question (zh)**

对字母表大小 m≥4，二阶类型为单点 [w]_2={w} 是否蕴含每个字母出现至多两次？Theorem 7.5 已对任意字母表证明充分方向（每个字母至多两次 ⇒ singleton），Theorem 7.6 的完全枚举对 m=2,3 给出肯定回答；m≥4 的反向蕴含在 C 卷明确留开。

**Question (en)**

For alphabet size m ≥ 4, does [w]_2 = {w} imply that every letter of w occurs at most twice? Theorem 7.5 proves the implication from at most twice to singleton for every alphabet, and Theorem 7.6 settles m = 2,3 by complete enumeration; larger alphabets are left open.

**Anchor form**: `generative-boundary-corpus/text/ATT-03.md@<full-commit-sha>:"the case of larger alphabets is left open"`

<a id="qgb-02"></a>
## QGB-02 — 子极值界等号者的分类（n > w+1） (Volume D)

- **Source track**: `text/ATT-04.md`
- **PDF track**: `attachments/ATT-04.pdf`
- **Locator**: §7 end matter / Appendix record (p. 21, 22; extracted line 1125, 1278)
- **Quote-prefix**: `classification of the attainer remains open there`
- **Maturity**: 半成品（n≤6 有限普查；一般分类未决）
- **Routing**: mathematics

**Question (zh)**

对宽 w≥2、n>w+1 的有限偏序 P，满足 e(P)=(w+1)(w−1)! 的 attainer 的一般分类。D 卷已证 n=w+1 时只有 Q_w 与 Q_w^d，并在 n=5,w=2 的 360 个 labelled attainer 中发现额外同构类（120 个）；n>w+1 的完全分类留开。本语料附 n≤6 有限普查：n=5 全宽 labelled attainers 640（w=2:360, w=3:240, w=4:40），n=6 为 5580（w=2:2880, w=3:2160, w=4:480, w=5:60）；n=6 的 16 个同构类全部为 n=5 等号类与链的序和，或 n=w+1 的 Q_w/Q_w^d 基例，未见新 sporadic 类。

**Question (en)**

Classify all finite posets P of width w ≥ 2 with n > w + 1 and e(P) = (w+1)(w−1)!. Volume D proves the n=w+1 case (Q_w and its dual) and finds one extra isomorphism class among the 360 labelled attainers at n=5,w=2; the general classification is left open. A finite census for n ≤ 6 is attached as a half-product: 640 labelled attainers at n=5 and 5580 at n=6 across all widths; the 16 isomorphism classes at n=6 are all chain ordinal sums of n=5 attainers or the base pair Q_w, Q_w^d, with no new sporadic class.

**Half-product**: `artifacts/QGB-02/` — checker `poset_attainers_n6.py`, double-run stdout, receipt. Result: n=6 labelled attainers 5580 (w=2:2880, w=3:2160, w=4:480, w=5:60), 16 isomorphism classes (w=2:4, w=3:6, w=4:4, w=5:2); no new sporadic class beyond chain ordinal sums of n=5 attainers and the base Q_w/Q_w^d pair.

**Anchor form**: `generative-boundary-corpus/text/ATT-04.md@<full-commit-sha>:"classification of the attainer remains open there"`

<a id="qgb-03"></a>
## QGB-03 — 一阶矩界与随机 k-SAT 真实阈值之间的差距 (Volume E)

- **Source track**: `text/ATT-05.md`
- **PDF track**: `attachments/ATT-05.pdf`
- **Locator**: Index of techniques and open problems, item one (p. 39–40; extracted line 2350)
- **Quote-prefix**: `first moment bound and the true threshold`
- **Maturity**: 前置注册（artifact slot open）
- **Routing**: mathematics

**Question (zh)**

一阶矩给出的不可满足充分条件约为 m > n·2^k ln 2，而随机 k-公式的经验阈值远低于此；如何用二阶矩或更锐利的局部引理缩小差距，E 卷声明其计数框架不提供。

**Question (en)**

The first-moment sufficient condition for unsatisfiability is about m > n·2^k ln 2, while empirical thresholds for random k-clause formulas are far lower; closing the gap needs a second moment or a sharper local lemma, which the counting framework does not provide.

**Anchor form**: `generative-boundary-corpus/text/ATT-05.md@<full-commit-sha>:"first moment bound and the true threshold"`

<a id="qgb-04"></a>
## QGB-04 — Horn 类与全 CNF 之间可判定岛的边界 (Volume E)

- **Source track**: `text/ATT-05.md`
- **PDF track**: `attachments/ATT-05.pdf`
- **Locator**: Index of techniques and open problems, item two (p. 40; extracted line 2356)
- **Quote-prefix**: `the maximal extent of the decidable island`
- **Maturity**: 前置注册（artifact slot open）
- **Routing**: mathematics

**Question (zh)**

E 卷 §3.5 证明 Horn 类上 zero deficit 属于 P；Horn 与全 CNF 之间还有 2-CNF、可重命名 Horn、q-Horn 等可判定类，但各类的边界在哪里、判定复杂度如何，E 卷明确未处理。

**Question (en)**

Section 3.5 proves that zero deficit is in P on the Horn class; between Horn and all CNF there are further decidable classes such as 2-CNF, renamable Horn and q-Horn formulas, and where the boundary of each lies and what its decision complexity is are not treated.

**Anchor form**: `generative-boundary-corpus/text/ATT-05.md@<full-commit-sha>:"the maximal extent of the decidable island"`

<a id="qgb-05"></a>
## QGB-05 — 率失真界（rate–distortion bound）的可达性 (Volume E)

- **Source track**: `text/ATT-05.md`
- **PDF track**: `attachments/ATT-05.pdf`
- **Locator**: Index of techniques and open problems, item three (p. 40; extracted line 2360)
- **Quote-prefix**: `the attainability of the rate–distortion bound`
- **Maturity**: 前置注册（artifact slot open）
- **Routing**: mathematics

**Question (zh)**

E 卷 §3.6 只证明下界；在哪些码率下存在达到该界的码需要典型集与随机编码工具，属于 E 卷未发展的另一组仪器。

**Question (en)**

Section 3.6 proves only the lower bound; at which rates a code attains it requires typical sets and random coding, which is another set of instruments not developed in the volume.

**Anchor form**: `generative-boundary-corpus/text/ATT-05.md@<full-commit-sha>:"the attainability of the rate–distortion bound"`

<a id="qgb-06"></a>
## QGB-06 — 非 thin 范畴中的自动自然性 (Volume F)

- **Source track**: `text/ATT-06.md`
- **PDF track**: `attachments/ATT-06.pdf`
- **Locator**: Interfaces with later papers and open problems, first (p. 39; extracted line 2140)
- **Quote-prefix**: `First, automatic naturality in non-thin categories.`
- **Maturity**: 前置注册（artifact slot open）
- **Routing**: mathematics

**Question (zh)**

F 卷 Theorem 3.8 的 automatic naturality 完全依赖源范畴是偏序集（每 Hom 集至多一个元素）。对 Hom 集更大的范畴，自然性方块需逐一验证；是否存在介于其间的“半 thin”范畴（如每个 Hom 集是预序或等价关系）使自然性仍可逐点判定，F 卷未讨论。

**Question (en)**

The automatic naturality of Theorem 3.8 relies entirely on the source being a poset (at most one element per Hom set). For categories with larger Hom sets the naturality squares must be checked one by one; whether a class of half-thin categories (for instance each Hom set a preorder or an equivalence relation) still admits pointwise naturality is not discussed.

**Anchor form**: `generative-boundary-corpus/text/ATT-06.md@<full-commit-sha>:"First, automatic naturality in non-thin categories."`

<a id="qgb-07"></a>
## QGB-07 — 二维化（two-dimensionalisation）与可检查判据 (Volume F)

- **Source track**: `text/ATT-06.md`
- **PDF track**: `attachments/ATT-06.pdf`
- **Locator**: Interfaces with later papers and open problems, second (p. 39–40; extracted line 2146)
- **Quote-prefix**: `Second, two-dimensionalisation.`
- **Maturity**: 前置注册（artifact slot open）
- **Routing**: mathematics

**Question (zh)**

F 卷所有定理都在普通（一维）范畴层；引入 2-态射（自然变换之间的变换）后，伴随与 Yoneda 引理的二维版本需要 pseudo-functor、bicategory 等软化；这一层是否提供新的可检查“逐层记账”判据，F 卷留开。

**Question (en)**

All theorems are at the level of ordinary (one-dimensional) categories; once 2-morphisms are admitted, two-dimensional versions of adjunctions and of the Yoneda lemma require softification (pseudo-functors, bicategories). Whether that layer offers new checkable criteria for bookkeeping layer by layer is open.

**Anchor form**: `generative-boundary-corpus/text/ATT-06.md@<full-commit-sha>:"Second, two-dimensionalisation."`

<a id="qgb-08"></a>
## QGB-08 — conditional stratification 的反向恢复 (Volume F)

- **Source track**: `text/ATT-06.md`
- **PDF track**: `attachments/ATT-06.pdf`
- **Locator**: Interfaces with later papers and open problems, third (p. 40; extracted line 2153)
- **Quote-prefix**: `Third, reverse recovery of conditional stratification.`
- **Maturity**: 前置注册（artifact slot open）
- **Routing**: mathematics

**Question (zh)**

F 卷 Proposition 5.4 只给单向构造：从一致的 transition maps 到总偏序。反向地，给定总偏序 E 与保序投影 p:E→B，何时存在相容 transition maps 使 (3) 恰好恢复 E 的序（作为 fibration 的 cleavage）？偏序情形若每个纤维有最小元可取作 section，一般情形需要选择原则；精确陈述与证明超出 F 卷范围而留开。

**Question (en)**

Proposition 5.4 gives only the one-way construction from consistent transition maps to the total poset. Conversely, given a total poset E and an order-preserving projection p: E → B, when do compatible transition maps exist such that (3) recovers exactly the order of E (as a cleavage of a fibration)? In the poset case a least element in each fibre gives a section; the general case needs a choice principle. A precise statement and proof are left open.

**Anchor form**: `generative-boundary-corpus/text/ATT-06.md@<full-commit-sha>:"Third, reverse recovery of conditional stratification."`

<a id="qgb-09"></a>
## QGB-09 — Theorem 4 的紧下界与混合链＋反链精确计数 (Volume J)

- **Source track**: `text/ATT-10.md`
- **PDF track**: `attachments/ATT-10.pdf`
- **Locator**: §N Limitations, open problems and boundary of use, N.6 (p. 38; extracted line 2121)
- **Quote-prefix**: `N.6 Open problem one (tight lower bound of Theorem 4)`
- **Maturity**: 前置注册（artifact slot open）
- **Routing**: mathematics

**Question (zh)**

对一般有限偏序，e(P) 的下界与结构（例如按宽度 w）之间关系仍不清楚；J 卷已给两条链的精确值 C(a+b,a)，但混合链＋反链结构的精确计数是下一步，一般紧下界留开。

**Question (en)**

For general finite partial orders, the relation between lower bounds on e(P) and structure (for example in terms of width w) is outside the scope; the two-chain case gives the exact value C(a+b,a), and exact counting for mixed structures (chain plus antichain) is the next step.

**Anchor form**: `generative-boundary-corpus/text/ATT-10.md@<full-commit-sha>:"N.6 Open problem one (tight lower bound of Theorem 4)"`

<a id="qgb-10"></a>
## QGB-10 — Theorem 3 的算法化与计数刻画 (Volume J)

- **Source track**: `text/ATT-10.md`
- **PDF track**: `attachments/ATT-10.pdf`
- **Locator**: §N Limitations, open problems and boundary of use, N.7 (p. 38; extracted line 2126)
- **Quote-prefix**: `N.7 Open problem two (algorithmising Theorem 3)`
- **Maturity**: 前置注册（artifact slot open）
- **Routing**: mathematics

**Question (zh)**

判定给定偏序是否 rigid 可在多项式时间内完成（计算自同构群）；但把 Theorem 3 从“存在不变线性扩张 iff rigid”推进到“对称弱序的轨道分裂为 k 个层集”的计数刻画，J 卷未做。

**Question (en)**

Deciding whether a given partial order is rigid can be done in polynomial time (compute the automorphism group; the general automorphism problem is non-trivial); extending Theorem 3 from “an invariant linear extension exists iff rigid” to a counting characterisation of “a symmetric weak order whose orbits split into k level sets” is not done.

**Anchor form**: `generative-boundary-corpus/text/ATT-10.md@<full-commit-sha>:"N.7 Open problem two (algorithmising Theorem 3)"`

<a id="qgb-11"></a>
## QGB-11 — 三层的联合编码 (Volume J)

- **Source track**: `text/ATT-10.md`
- **PDF track**: `attachments/ATT-10.pdf`
- **Locator**: §N Limitations, open problems and boundary of use, N.8 (p. 38; extracted line 2131)
- **Quote-prefix**: `N.8 Open problem three (joint coding of the three layers)`
- **Maturity**: 前置注册（artifact slot open）
- **Routing**: mathematics

**Question (zh)**

Theorem 8 是逐层单向 squeeze；三维层（quantity-layer 表、order-layer 偏序、generation-layer 码表）能否联合编码成“逐层记账”格式，J 卷仅在第 6.4 节给出原则，没有联合编码定理。

**Question (en)**

Theorem 8 is a layer-by-layer one-way squeeze; whether the three layers can be jointly encoded in a layer-by-layer bookkeeping format (for example a total space bound for the quantity-layer table plus order-layer partial order plus generation-layer code table) is answered only by principles in Section 6.4, with no joint coding theorem.

**Anchor form**: `generative-boundary-corpus/text/ATT-10.md@<full-commit-sha>:"N.8 Open problem three (joint coding of the three layers)"`

<a id="qgb-12"></a>
## QGB-12 — 定位 Chaitin 常数 c (Volume J)

- **Source track**: `text/ATT-10.md`
- **PDF track**: `attachments/ATT-10.pdf`
- **Locator**: §N Limitations, open problems and boundary of use, N.9 (p. 38; extracted line 2136)
- **Quote-prefix**: `N.9 Open problem four (locating Chaitin’s constant)`
- **Maturity**: 前置注册（artifact slot open）
- **Routing**: mathematics

**Question (zh)**

Theorem 9 的常数 c 依赖形式系统 T 的编码与公理；J 卷只给出“外壁”方向，没有对具体 T 的数值估计，也未讨论 T 与三层记账的相对强度。

**Question (en)**

The constant c of Theorem 9 depends on the encoding and axioms of the formal system T; only the outer-wall orientation is given, with no numerical estimate of c for a concrete T and no discussion of the relative strength of T and the three-layer bookkeeping.

**Anchor form**: `generative-boundary-corpus/text/ATT-10.md@<full-commit-sha>:"N.9 Open problem four (locating Chaitin’s constant)"`

<a id="qgb-13"></a>
## QGB-13 — d(P) = w(P) 等号的结构刻画 (Volume K)

- **Source track**: `text/ATT-11.md`
- **PDF track**: `attachments/ATT-11.pdf`
- **Locator**: §2.2 (p. 6; extracted line 236)
- **Quote-prefix**: `When the equality d(P) = w(P) holds is a structural`
- **Maturity**: 半成品（n≤6 有限普查；结构刻画未决）
- **Routing**: mathematics

**Question (zh)**

K 卷 Theorem 2.3 证明 d(P)≥w(P)（d(P)=n−rank_F2(Z_P)），并指出反链、链取等号、K_{2,2}=A_2⊕A_2 是首个严格不等式小例；何时取等号是结构问题，留待后续。本语料附 n≤6 有限普查：n≤5 的 4473 个 labelled posets 中 266 个 d>w（与 K 卷记述一致），n=6 的 130023 个中 11690 个 d>w、118333 个 d=w；结构刻画仍开。

**Question (en)**

Theorem 2.3 proves d(P) ≥ w(P) for d(P)=n−rank_F2(Z_P), with antichains and chains attaining equality and K_{2,2}=A_2⊕A_2 the first strict-inequality example; when equality holds is stated as a structural question for later. A finite census for n ≤ 6 is attached as a half-product: among the 4473 labelled posets with n ≤ 5 exactly 266 have d > w (matching Volume K), and among the 130023 with n=6, 11690 have d > w while 118333 have d = w; the structural characterisation remains open.

**Half-product**: `artifacts/QGB-13/` — checker `twoboundary_census_n6.py`, double-run stdout, receipt. Result: n≤5 has 4473 labelled posets and 266 with d>w (matches Volume K); n=6 has 130023 labelled posets, 11690 with d>w and 118333 with d=w.

**Anchor form**: `generative-boundary-corpus/text/ATT-11.md@<full-commit-sha>:"When the equality d(P) = w(P) holds is a structural"`
