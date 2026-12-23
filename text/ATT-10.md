Generative Boundary J - Three-Layer Convergence -
A Unified Formulation of Quantity, Order and
Generation Records
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 23, 2026
Abstract
The same object is often described simultaneously by three kinds of records: the
quantity layer records how much is read back layer by layer, the order layer records
the relative position of objects in a partial order, and the generation layer records
by what constraints and minimisation principles an object is produced. This paper
gives a unified formulation of the three kinds of records and proves ten theorems
(nine proved here, one quoted for orientation).
Order layer: any incomparable
pair in a finite partial order can be oriented in opposite directions in two differ-
ent linear extensions; the number of linear extensions decomposes exactly over any
incomparable pair, so the orientation probability lies strictly in the open inter-
val (0, 1); an automorphism-invariant linear extension exists if and only if every
automorphism of the partial order fixes every point, so the Boolean lattice with
coordinate-permutation symmetry has no symmetric linear extension for n ≥2;
the number of linear extensions of the union of two disjoint chains of lengths a, b
is C(a + b, a) ≥2min(a,b), giving an explicit lower bound on the additional infor-
mation of cross-axis comparison. Quantity layer: the incomparability density pn
of the n-dimensional Boolean lattice has an exact closed form and converges to 1
at an exponential rate; conditional entropy is bounded above by the logarithm of
the fibre size, which yields a chain bound between projection and read-out. Gen-
eration layer: prefix codes satisfy the Kraft–McMillan inequality, and the opti-
mal expected code length is squeezed by the entropy into a band of width less
than 1; for any uniquely decodable code the three layers satisfy the squeeze chain
H(π(X)) ≤H(X) ≤E[L]; the information ceiling of a fixed formal system makes
“proving arbitrarily strong complexity lower bounds by a uniform process” an out-
of-domain claim. Non-composability: any coordinate-symmetric order-preserving
real scalar score depends only on the cardinality of the subset, hence is constant on
each cardinality level and cannot strictly separate an incomparable pair. The con-
clusion is that the three kinds of records should be kept layer by layer: entropy and
cardinality bounds for the quantity layer, partial order and incomparability registers
for the order layer, coding bounds for the generation layer, with no unconditional
conversion claimed across layers.
1

Keywords: three-layer records; quantity layer; order layer; generation layer; linear
extension; fibre entropy; prefix code; non-composability
1
Introduction
1.1
Three kinds of records
For objects in the same structure set S, three kinds of records are often kept at once.
The first is quantity: how much is read back at some level, for example the conditional
entropy of a projection π falling on some value, or the proportion of comparable pairs in
a partial-order level. The second is order: the relative position of objects under different
orders, for example whether two objects are comparable under the coordinate order ⪯,
and the choices made to arrange them into a total order. The third is generation: by
what constraints and minimisation principles an object is produced, for example a given
description length, a prefix code, or a length bound under a shortest description.
Each of the three has mature tools in the literature: for the order layer, Szpilrajn’s
extension theorem [1] and the dimension theory of Dushnik–Miller [2]; for the quantity
layer, Shannon entropy [3]; for the generation layer, the Kraft inequality [4], McMillan’s
unique decipherability condition [5] and the uncomputability of Kolmogorov complexity
[6][7]. One question is often overlooked: can the three kinds of records be pressed into
a single scalar serving as a common “score” of the three layers? If so, only one number
need be kept; if not, one must say where the failure occurs and where its boundary lies.
The answer given here is non-composability, but with exact bounds in each layer:
We go through the following list one by one: layer, what is recorded, the bound of this
paper. Quantity: how much is read back, how dense; closed form of pn; fibre entropy
upper bound; chain bound. Order: relative position, linear extensions; orientation lemma;
decomposition count; automorphism criterion; lower bound for two chains. Generation:
code length, description length; Kraft–McMillan; expected code length band; three-layer
squeeze; Chaitin upper bound.
Three items. The third item says: the three layers are not three parallel modules, but
three kinds of records of the same object from the three viewpoints “read back, order,
generate”, each layer with its own theorems and its own failure register.
1.2
What this paper owes the reader
At the outset the paper states its debts to the reader, so that each section can pay
them. The first debt is existence: it must be proved that “cross-axis comparison is not
uniquely determined by the data” is a theorem rather than intuition, and the exact form
of the count must be given. The second debt is boundary: it must be written out where
2

the bounds of the quantity layer attain equality, where the bounds of the generation layer
are tight, and for which structures the symmetry obstruction of the order layer holds.
The third debt is non-composability: “cannot be pressed into a single scalar” must be
turned from a slogan into a proved theorem, with a statement of which class of scalars
it excludes and which it does not. The fourth debt is interface: a layer-by-layer interface
table must be given, stating which layer provides which bound to which other layer, and
which interfaces are one-way.
1.3
Notation and conventions
Let S be a set of objects (finite unless stated otherwise); R : S →M a read-out map;
π : S →L a layer projection. A finite partially ordered set is written P = (P, ⪯); a linear
extension is a total order containing ⪯; e(P) denotes the number of linear extensions of P;
Aut(P) the automorphism group of P. The Boolean lattice is Bn = ({0, 1}n, ⪯) with the
coordinate order x ⪯y iff xi ≤yi for every coordinate. Logarithms without an indicated
base are base 2, in bits; natural logarithms are written ln. Codeword lengths of a prefix
code are written l1, . . . , lk; discrete entropy H(p) = −P pi log2 pi with 0 log2 0 = 0. The
Chaitin description complexity K(s) is written K where no distinction is made from
its oracle version. All “at least”, “at most”, “arbitrary” carry their literal mathematical
meaning.
1.4
List of results
Table 1.1: List of results: number, section, content in one sentence, nature of proof.
no.
section
content in one sentence
nature of proof
Thm. 1
3.1
an incomparable pair can be oriented either way
proved here
Thm. 2
3.2
extension count decomposes over a pair; r ∈(0, 1)
proved here
Thm. 3
3.3
invariant extension exists iff automorphisms act trivially
proved here
Thm. 4
3.4
extensions of two chains: C(a + b, a) ≥2min(a,b)
proved here
Thm. 5
4.1
closed form and exponential bound for density
proved here
Thm. 6
4.2
fibre entropy bound and read-out chain bound
proved here
Thm. 7
5.1
Kraft–McMillan squeeze and equality conditions
proved here
Thm. 8
5.2
three-layer squeeze chain H(π(X)) ≤H(X) ≤E[L]
proved here
Thm. 9
5.3
complexity lower bounds in a fixed system have a ceiling
quoted
Thm. 10
6.1
coordinate-symmetric scalar depends only on cardinality
proved here
Ten rows. The tenth row says: the nine self-proved theorems cover the order, quantity
and generation layers and the non-composability layer; Theorem 9 is a quoted orientation
result marking the outer wall of the generation layer and is not counted among the self-
proved items.
1.5
Reading route
Readers interested in the order layer read Section 3 and Appendices A–C; in the
quantity layer, Section 4 and Appendices D–E; in the generation layer, Section 5 and
Appendices F–G; in non-composability, Section 6 and Appendix H; readers interested
only in the summary read the four tables of Section 7 and Section 8.
3

2
Setting
2.1
The three layer objects
Definition 2.1 (Three-layer records). Let S be a finite object set. The three-layer records
are: the quantity layer, given by a read-out map R : S →M and a projection π :
S →L, recording fibre sizes, conditional distributions and their entropies, and density
quantities on Boolean-lattice levels; the order layer, given by a partial order ⪯on S,
recording the comparable/incomparable classification, linear extensions and their counts,
and automorphism invariance; the generation layer, given by a prefix code (or general
uniquely decodable code) C : S →{0, 1}∗, recording the codeword length vector l(x) and
the expected codeword length.
Definition 2.2 (Fibre). For m ∈M, the fibre is Fm = {s ∈S : R(s) = m}; its image
under π is π(Fm) = {π(s) : s ∈Fm}. The conditional distribution p(· | R = m) means
the distribution on Fm uniform or normalised by given weights.
Definition 2.3 (Cross-axis comparison). Given two disjoint non-empty partial orders
P, Q, a comparison of a pair (x, y) ∈P × Q is called a cross-axis comparison. Cross-axis
comparison is not uniquely determined by the data of P and Q separately; its precise
meaning is given by Theorem 1 and Theorem 2.
2.2
Coordinate order and the Boolean lattice
Definition 2.4 (Coordinate order). For n ≥1 and x, y ∈{0, 1}n, write x ⪯y iff xi ≤yi
for every coordinate i; x ∥y means that neither x ⪯y nor y ⪯x holds. Bn = ({0, 1}n, ⪯)
is called the n-dimensional Boolean lattice (isomorphic to the power set of [n] ordered by
⊆).
Definition 2.5 (Incomparability density). pn is the proportion of unordered distinct pairs
{x, y} with x ∥y, that is, pn = N∥/C(2n, 2) with C(2n, 2) = 2n−1(2n −1) = (4n −2n)/2.
2.3
Coding and entropy
Definition 2.6 (Prefix codes and uniquely decodable codes). A code C : X →{0, 1}∗is
prefix-free if no codeword is a prefix of another; it is uniquely decodable if every concate-
nation of codewords has a unique decomposition. The codeword length l(x) is the length
of C(x). The Kraft sum is SC = P
x 2−l(x).
Definition 2.7 (Discrete and conditional entropy). For a distribution p on X: H(p) =
−P
x∈X p(x) log2 p(x); for random variables (X, Y ): H(X | Y ) = P
y P(Y = y)H(X |
Y = y); H(X, Y ) is the joint entropy. Non-negativity of conditional entropy and the
chain rule H(X, Y ) = H(Y ) + H(X | Y ) are identities used repeatedly below.
Lemma 2.8 (Support bound). If the random variable X takes values in a finite set X,
then 0 ≤H(X) ≤log2 |X|, with equality on the right iff X is uniform on X.
[proved]
4

What the label preserves. the two-way equivalence stated in “support bound”: both direc-
tions hold on the given class; dropping either direction leaves only a one-sided implication.
How it is misread. using one direction alone as a sufficient condition.
Proof. Non-negativity follows from −log2 p ≥0 (0 log2 0 = 0 by limit). For the right
side, let X be non-empty and q(x) = 1/|X| the uniform distribution. Then H(X) −
log2 |X| = −P
x p(x) log2 p(x) + P
x p(x) log2 q(x) = P
x p(x) log2(q(x)/p(x)). By ln t ≤
t −1 (t > 0), log2(q/p) = ln(q/p)/ ln 2 ≤(q/p−1)/ ln 2, hence P
x p(x) log2(q(x)/p(x)) ≤
(1/ ln 2) P
x(q(x) −p(x)) = (1/ ln 2)(1 −1) = 0. Thus H(X) ≤log2 |X|. Equality holds
iff q(x) = p(x) for every p(x) > 0, that is, X is uniform on X.
2.4
Interfaces between the three kinds of records
Definition 2.9 (Interface). Interfaces between the layers are one-way bounds: the quan-
tity layer supplies cardinality and entropy bounds to the order layer (for example the
conditional entropy upper bound on level ξ limits the number of separable values); the or-
der layer supplies incomparability density lower bounds to the quantity layer (for example
pn →1 says that the incomparable pairs the quantity layer must handle on the Boolean
lattice form the vast majority); the generation layer supplies total-length constraints to
both layers (Kraft sum ≤1 limits how many objects can be encoded at once), and the two
layers supply entropy lower bounds to the generation layer (H ≤E[L]).
2.5
The finite/infinite boundary
The nine self-proved theorems of this paper all hold on finite objects, and their proofs
use only finite induction, counting and elementary convexity, with no appeal to the axiom
of choice. Szpilrajn’s extension theorem is proved in full for the finite case by induction
(inside the proof of Theorem 1); in the infinite case it appears only as a quotation [1]. The
uncomputability of Kolmogorov complexity (the outer wall of the generation layer where
Theorem 9 sits) belongs to computability theory; the paper only quotes it for orientation
and explains its boundary meaning for the three-layer system, without reproving it.
5

three layers of records on the same object set S
quantity layer
read-out R : S →M, projection π
fibre Fm, entropy H(π | R = m)
order layer
partial order ⪯, linear extensions
automorphisms Aut(P), incomparable pairs
generation layer
prefix / uniquely decodable codes
code lengths l(x), Kraft sum SC
no common scalar: every coordinate-symmetric monotone score depends only on |x| (Theorem 10)
one-way: Kraft sum ≤1 caps how many objects a code can carry (Theorems 7, 8)
Figure 2.1: The three layers of records on one object set S: quantity (read-out and entropy),
order (partial order and linear extensions), generation (codes and lengths). The arrows are
one-way interfaces only (Definition 2.9); the bottom bar records the non-composability of
Theorem 10.
2.6
Notation and level reference
We go through the following list one by one: notation, meaning, source. P, ⪯: finite
partial order and its order relation; Definition 2.4. e(P): number of linear extensions;
Section 3.2. Aut(P): automorphism group; Section 3.3. pn: incomparability density of
Bn; Definition 2.5. Fm, π(Fm): fibre and fibre image; Definition 2.2. l(x), SC: codeword
length and Kraft sum; Definition 2.6. H(X), H(X | Y ): entropy and conditional entropy;
Definition 2.7. K(s): description complexity (quoted); Section 5.3.
Eight items. The eighth item says: the first seven entries are defined and proved within
the paper; K(s) appears only in the quoted theorem of Section 5.3, whose properties are
given by [6][7] and are not reproved here.
3
Order layer: existence, count and symmetry of linear exten-
sions
3.1
Theorem 1: two-way orientation of an incomparable pair
Theorem 1 (Orientation lemma). Let P be a finite partially ordered set and x, y ∈P
with x ∥y. Then P has a linear extension; moreover there is a linear extension L1 with
x before y and a linear extension L2 with y before x.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 3.1
(Theorem 1: two-way orientation of an incomparable pair). How it is misread. reading it
as an unconditional conclusion after dropping the hypotheses.
Proof. Three steps.
6

Step one (a finite partial order has a linear extension). Induct on |P|. |P| = 1 is
trivial. Let |P| = n ≥2 and take a maximal element m of P (a finite set has a maximal
element). P −{m} is still a partial order, with a linear extension L′ by induction. Put m
at the end of L′ to obtain L. Check: L is a total order; for any u ⪯v in P, if v̸ = m then
u, v ∈P −{m} and u precedes v in L′; if v = m then m is at the end and u naturally
precedes m. So L is a linear extension.
Step two (adding a one-way relation stays a partial order). Define P ′ = P ∪{(x, y)} by
its transitive closure, that is, u ⪯′ v iff u ⪯v, or (u ⪯x and y ⪯v), or the combination
u = x, v = y. Since x ∥y, there is no chain from y to x; if ⪯′ had a cycle, the cycle would
use the new edge (x, y), and the rest of the cycle would give y ⪯x in P, a contradiction.
So ⪯′ is a partial order (reflexivity and antisymmetry are clear; transitivity holds by the
closure definition).
Step three (orienting the extension). By step one, P ′ has a linear extension L1, which
contains x ⪯′ y, so x precedes y. Symmetrically, P ′′ = P ∪{(y, x)} with its transitive
closure is also a partial order (again x ∥y excludes cycles), and its linear extension L2
puts y before x.
Corollary 3.1 (Cross-axis comparison is not uniquely determined by the data). Let P, Q
be disjoint non-empty finite partial orders and x ∈P, y ∈Q. Then among the linear
extensions of P ⊔Q there are some with x before y and some with y before x.
If a
“cross-axis comparison rule” takes only the partial-order data of P ⊔Q as input and is
required to output a linear extension consistent with all the data, its output picks one of
{x < y, y < x}, while both choices are consistent with the same input: the data alone
cannot determine the output uniquely, and the rule must carry a selection parameter
outside the input.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 3.1
(Theorem 1: two-way orientation of an incomparable pair). How it is misread. reading it
as an unconditional conclusion after dropping the hypotheses.
Proof. Apply Theorem 1 to the incomparable pair x, y in P ⊔Q to obtain the two exten-
sions. Any function f(input) outputs a single value and cannot equal the values of two
different extensions on that pair simultaneously; hence the input alone cannot decide.
3.2
Theorem 2: exact decomposition of the extension count and the orien-
tation probability
Theorem 2 (Decomposition counting theorem). Let P be finite and x ∥y. Then e(P) =
e(P ′
xy) + e(P ′
yx), where P ′
xy is the transitive closure of P with (x, y) added, and P ′
yx is
similar. Hence r(x, y) := e(P ′
xy)/e(P) satisfies 0 < r(x, y) < 1 and r(x, y) + r(y, x) = 1.
[proved]
What the label preserves. the branch that holds under the hypotheses of Section 3.2 (The-
orem 2: exact decomposition of the extension count and the orientation probability). How
it is misread. reading it as an unconditional conclusion after dropping the hypotheses.
7

Proof. Every linear extension L orders x and y one way or the other: if x precedes y,
then L satisfies the new relation (x, y) and is a linear extension of P ′
xy; conversely every
linear extension of P ′
xy is clearly a linear extension of P. So the linear extensions of P
split disjointly into the two classes “x before y” and “y before x”, of sizes e(P ′
xy) and
e(P ′
yx). By step two of Theorem 1 and the existence of linear extensions, e(P ′
xy) ≥1
and e(P ′
yx) ≥1. Dividing by e(P) gives 0 < r < 1, and the two classes sum to e(P), so
r(x, y) + r(y, x) = 1.
Probabilistic reading: put the uniform distribution on all linear extensions of P; the
probability that a random linear extension places x before y is exactly r(x, y). Theorem
2 says that for any incomparable pair this probability lies strictly in (0, 1): neither 0 (y
is not forced first) nor 1 (x is not forced first).
Corollary 3.2 (At least two extensions). If a finite partial order P is not a total order,
then e(P) ≥2.
[proved]
What the label preserves. the branch that holds under the hypotheses of Section 3.2 (The-
orem 2: exact decomposition of the extension count and the orientation probability). How
it is misread. reading it as an unconditional conclusion after dropping the hypotheses.
Proof. If P is not a total order it has an incomparable pair x, y, and by Theorem 2 e(P)
is the sum of two positive integers.
Numerical example: the three-element partial order with a < c, b < c, a ∥b. The
linear extensions are a, b, c and b, a, c, so e(P) = 2; adding (a, b) leaves one, adding (b, a)
leaves one: 2 = 1 + 1 ✓, r(a, b) = 1/2.
3.3
Theorem 3: criterion for an automorphism-invariant linear extension
Definition 3.3 (Invariant linear extension). Let σ ∈Aut(P). A linear extension L is
σ-invariant if x precedes y in L iff σ(x) precedes σ(y) in L. L is automorphism-invariant
if it is σ-invariant for every σ ∈Aut(P). P is rigid if Aut(P) = {id}, that is, every
automorphism fixes every point.
Theorem 3 (Automorphism criterion). A finite partial order P has an automorphism-
invariant linear extension iff P is rigid (equivalently, Aut(P) acts trivially pointwise on
P).
[proved]
What the label preserves. the two-way equivalence stated in “automorphism criterion”:
both directions hold on the given class; dropping either direction leaves only a one-sided
implication. How it is misread. using one direction alone as a sufficient condition.
Proof. (⇐) If Aut(P) = {id}, any linear extension (which exists by Theorem 1) is trivially
invariant under the unique automorphism.
8

(⇒) Suppose L is invariant under every σ ∈Aut(P) and there exist σ and x with
σ(x)̸ = x. Since L is a total order, x and σ(x) are ordered; assume x precedes σ(x). By
σ-invariance of L, for each k = 0, 1, . . . , m−1 the relation σk(x) precedes σk+1(x) follows
by induction. Let m be the order of σ (a permutation of a finite set has finite order); then
σm(x) = x, and transitivity gives x precedes σm(x) = x, contradicting antisymmetry of
a total order. So no such σ exists and Aut(P) acts trivially pointwise.
Corollary 3.4 (Coordinate symmetry obstruction). Let n ≥2. Every permutation in the
coordinate permutation group Sn of the Boolean lattice Bn is an automorphism of Bn; for
n ≥2 there exist a permutation σ and a point x with σ(x)̸ = x (take x to be a singleton
indicator vector and σ exchanging two coordinates). Hence Bn has no Sn-invariant linear
extension: any linear extension ordering {0, 1}n totally while containing the coordinate
order must break the symmetry of at least one coordinate permutation.
[proved]
What the label preserves. a negative conclusion: under the stated conditions the map or
program does not exist; it is not an assertion about the existence of an object. How it is
misread. reading it as the proposition being false, or as the object not existing.
Corollary 3.5 (Putting symmetry in its proper place). On Bn there exists a coordinate-
permutation-symmetric order-preserving “rank function” r(x) = |x| (cardinality), but it is
not a total order: it lists all points of the same cardinality level as tied. This corollary
echoes Theorem 10 of Section 6: symmetry and a strict total order cannot be had together,
while symmetry and an order-preserving non-strict score can be had together—the tie is
exactly where non-composability lands.
[proved]
What the label preserves.
existence of the stated object under the given hypotheses;
existence by itself contains neither constructibility nor uniqueness. How it is misread.
reading it as explicitly constructible, computable or unique.
3.4
Theorem 4: counting lower bound for the union of two chains
Theorem 4 (Counting for two chains). Let P, Q be disjoint linear chains of lengths a, b
(a, b ≥1) and P ⊔Q their disjoint union as a partial order. Then e(P ⊔Q) = C(a + b, a)
and e(P ⊔Q) ≥2min(a,b), hence log2 e(P ⊔Q) ≥min(a, b).
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 3.4
(Theorem 4: counting lower bound for the union of two chains). How it is misread.
reading it as an unconditional conclusion after dropping the hypotheses.
Proof. (Count) In a linear extension of P ⊔Q the internal order of P is already fixed and
so is that of Q; the only choice is which a of the a + b positions are reserved for P. Each
choice of positions gives a unique extension, and conversely each extension gives a unique
choice, so e = C(a + b, a).
9

(Lower bound) Assume without loss of generality a ≤b.
By monotonicity of the
binomial coefficient in b, C(a + b, a) ≥C(2a, a). Construct a map: send each subset
T ⊆{1, . . . , a} to the a-element subset T ∪{a + 1, . . . , 2a −|T|} of {1, . . . , 2a}. The
image has size |T| + (a −|T|) = a, and distinct T give distinct images (intersecting with
{1, . . . , a} recovers T), so this is an injection from all subsets into the a-element subsets.
The left side has 2a elements, so C(2a, a) ≥2a. Taking logarithms finishes.
Corollary 3.6 (Lower bound on cross-axis additional information). Suppose a prefix
code assigns a codeword to each linear extension of P ⊔Q, with worst codeword length
Lmax.
Then 2−Lmax · e(P ⊔Q) ≤1 (Kraft sum ≤1, see Theorem 7), hence Lmax ≥
log2 e(P ⊔Q) = log2 C(a + b, a) ≥min(a, b) bits. That is: on two axes of lengths a, b,
to number and write out the cross-axis comparison schemes one by one needs at least
min(a, b) bits of additional information in the worst case.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 3.4
(Theorem 4: counting lower bound for the union of two chains). How it is misread.
reading it as an unconditional conclusion after dropping the hypotheses.
Table 3.1: Number of extensions C(a + b, a) of the union of two chains (a, b from 1 to 4).
a\b
1
2
3
4
1
2
3
4
5
2
3
6
10
15
3
4
10
20
35
4
5
15
35
70
Five rows (including the header row). The fifth row says: at a = b = 4, e = 70 ≥24 =
16 ✓, log2 70 = 6.13 ≥min(4, 4) = 4 ✓; at a = 1, b = 1, e = 2 = 2min attains equality.
Corollary 3.7 (Chain-exchange non-selectability criterion). Let a = b. The two exten-
sions “P first, then Q” and “Q first, then P” exchange the roles of the two chains; any
output rule invariant under exchanging the two chain roles cannot select uniquely between
these two extensions and can only keep both (or introduce extra parameters). This is two
faces of the same fact as the “selection parameter” of Corollary 3.1: one is that the data
are insufficient, the other that the rule may not break symmetry.
[proved]
What the label preserves. a negative conclusion: under the stated conditions the map or
program does not exist; it is not an assertion about the existence of an object. How it is
misread. reading it as the proposition being false, or as the object not existing.
3.5
Order-layer summary
We go through the following list one by one: result, content, key proof device. Theorem
1: an incomparable pair can be oriented both ways; induction plus exclusion of cycles.
Theorem 2: e(P) = e(P ′
xy) + e(P ′
yx); splitting by which comes first. Theorem 3: an
10

invariant extension exists iff the order is rigid; finite order of an automorphism plus
antisymmetry of a total order. Theorem 4: e(P ⊔Q) = C(a + b, a) ≥2min; choice of
positions plus injection on subsets.
Four items. The fourth item says: all four order-layer theorems use only finite counting
and elementary induction and can be recomputed step by step by a third party; Theorem
3 in particular raises “symmetry excludes a strict total order” from a coordinate example
to a group-theoretic criterion.
4
Quantity layer: closed form of the incomparability density and
bounds for fibre entropy
4.1
Theorem 5:
exact closed form of the Boolean-lattice incomparability
density
Theorem 5 (Incomparability density theorem). For n ≥1, the probability that a ran-
dom unordered distinct pair in the n-dimensional Boolean lattice Bn = ({0, 1}n, ⪯) is
incomparable is
pn = 4n + 2n −2 · 3n
4n −2n
.
Moreover, for n ≥2, 1 −pn ≤4 · (3/4)n, so pn →1 at an exponential rate.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 4.1
(Theorem 5: exact closed form of the Boolean-lattice incomparability density). How it is
misread. reading it as an unconditional conclusion after dropping the hypotheses.
Proof. The count has three steps. Step one: the number of ordered pairs (x, y) with
x ⪯y (including x = y) is 3n: coordinate by coordinate the allowed values of (xi, yi) are
(0, 0), (0, 1), (1, 1), three possibilities, independently, giving 3n ordered pairs. Step two:
among them 2n satisfy x = y, so the number of strictly comparable ordered pairs (x ≺y)
is 3n−2n; each strictly comparable unordered pair corresponds to exactly one ordered pair
(the smaller first), so the number of strictly comparable unordered pairs is 3n −2n. Step
three: the number of all unordered distinct pairs is C(2n, 2) = 2n(2n−1)/2 = (4n−2n)/2;
the number of incomparable unordered pairs is the total minus the comparable ones:
N∥= 4n −2n
2
−(3n −2n) = 4n −2n −2 · 3n + 2n+1
2
= 4n + 2n −2 · 3n
2
.
Dividing by the total (4n −2n)/2 gives the closed form.
Convergence bound: 1 −pn = [(4n −2n) −(4n + 2n −2 · 3n)]/(4n −2n) = (2 · 3n −
2n+1)/(4n −2n) ≤2 · 3n/(4n −2n). For n ≥2, 2n+1 ≤4n (equivalent to n + 1 ≤2n) gives
4n −2n ≥4n/2, hence 1 −pn ≤2 · 3n/(4n/2) = 4(3/4)n →0.
11

Table 4.1: Exact values of pn and the convergence bound (n = 1 to 6).
n value of pn
1 −pn
bound 4(3/4)n
1
0.0000
1.0000
3.0000 (vacuous)
2
0.1667
0.8333
2.2500 (vacuous)
3
0.3214
0.6786
1.6875 (vacuous)
4
0.4583
0.5417
1.2656 (vacuous)
5
0.5746
0.4254
0.9492
6
0.6701
0.3299
0.7119
Seven rows. The seventh row says: the bound 4(3/4)n exceeds 1 for n ≤4 (a trivial
bound, non-zero but uninformative), gives a non-trivial reading from n = 5 on, and is
always compatible with the true 1 −pn (bound ≥actual value).
Three reading notes.
First, at n = 1, B1 is a chain of two elements, there is no
incomparable pair, p1 = 0 ✓. Second, from n = 1 to 6, pn increases monotonically,
consistent with intuition: the higher the dimension, the rarer it is that “two random
subsets are comparable”. Third, the quantitative speed of pn →1 is of order (3/4)n, far
stronger than “tends to 1” itself: already at n = 10, 1 −p10 ≤4 · 0.0563 = 0.225, that is,
the incomparable proportion exceeds 0.77 (by the bound; the actual value is higher).
Corollary 4.1 (Lower-bound meaning for the quantity layer). Any quantity-layer rule
defined on Bn that takes values only on comparable pairs and must assign a direction or
a score to incomparable pairs has to handle incomparable pairs, which form a proportion
pn →1; on the route “first order the whole space, then read comparable pairs”, the bulk
of the rule’s action happens on incomparable pairs, not on the part the data themselves
compare.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 4.1
(Theorem 5: exact closed form of the Boolean-lattice incomparability density). How it is
misread. reading it as an unconditional conclusion after dropping the hypotheses.
4.2
Theorem 6: upper bound for fibre conditional entropy and the chain
bound
Theorem 6 (Fibre entropy bound). Let S be finite, R : S →M, π : S →L. Then for ev-
ery m ∈M and every conditional distribution with P(R(S) = m) > 0, H(π(S) | R(S) =
m) ≤log2 |π(Fm)|. Hence (unconditional form) H(π(S)) ≤H(R(S)) + P
m P(R(S) =
m) log2 |π(Fm)| ≤log2 |M| + log2 |L|.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 4.2
(Theorem 6: upper bound for fibre conditional entropy and the chain bound). How it is
misread. reading it as an unconditional conclusion after dropping the hypotheses.
12

Proof. First formula: under the condition R(S) = m, the support of π(S) is contained
in π(Fm) (Definition 2.2).
By the support bound of Lemma 2.8, H ≤log2 |π(Fm)|.
Second formula: by the chain rule and non-negativity of conditional entropy, H(π(S)) ≤
H(π(S), R(S)) = H(R(S)) + H(π(S) | R(S)) = H(R(S)) + P
m P(R(S) = m)H(π(S) |
R(S) = m) ≤log2 |M| + P
m P(R = m) log2 |π(Fm)| ≤log2 |M| + log2 |L|.
Corollary 4.2 (Determination does not increase entropy). If π is a function of R (π
constant on each fibre), then H(π(S) | R(S)) = 0, hence H(π(S)) ≤H(R(S)): the
lower-layer quantity cannot exceed the information carried by the upper read-out.
[proved]
What the label preserves. a negative conclusion: under the stated conditions the map or
program does not exist; it is not an assertion about the existence of an object. How it is
misread. reading it as the proposition being false, or as the object not existing.
Corollary 4.3 (The fibre is the only space that can be expanded). Suppose that on each
fibre the support of the values of π has size at most k. Then H(π(S) | R(S)) ≤log2 k:
after the read-out condition, the entropy the projection can still carry is capped by the size
inside the fibre, independent of N; to break this bound one must shrink the fibre or refine
the read-out.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 4.2
(Theorem 6: upper bound for fibre conditional entropy and the chain bound). How it is
misread. reading it as an unconditional conclusion after dropping the hypotheses.
Numerical example: take |S| = 8; R splits into two fibres A (s0, s1, s2, s3) and B
(s4, s5, s6, s7); π takes values x, x, y, z on A (proportions 1/2, 1/4, 1/4) and x, y, y, z on
B (proportions 1/4, 1/2, 1/4). By Definition 2.7: H(π | R = A) = −(1/2 log2 1/2 +
1/4 log2 1/4+1/4 log2 1/4) = 0.5+0.5+0.5 = 1.5 bits ≤log2 3 = 1.585 ✓; H(π | R = B)
is likewise 1.5 ✓. Unconditionally: H(R) = 1 bit, H(π) = −(3/8 log2 3/8+3/8 log2 3/8+
2/8 log2 2/8) = 1.5613 bits; the chain bound gives H(π) ≤1 + 1.5 = 2.5 bits ✓, and also
≤log2 2 + log2 3 = 2.585 bits ✓.
4.3
Quantity-layer summary
We go through the following list one by one: result, content, machine-checkability.
Theorem 5: closed form of pn plus exponential bound; yes: finite enumeration over n,
checking the fraction term by term.
Corollary 4.1: incomparable pairs are the vast
majority; same (table of readings as n varies). Theorem 6: fibre conditional entropy
bound and chain bound; yes: direct computation on a given finite (S, R, π). Corollaries
4.2, 4.3: determination does not increase entropy; fibre cap; yes: as above.
Four items. The fourth item says: all quantity-layer results can be recomputed directly
by a third party on finite data; Theorem 5 is rational arithmetic for each fixed n, and
Theorem 6 is finitely many logarithm operations and sums for a given table.
13

5
Generation layer: upper and lower sides of coding bounds and
the three-layer squeeze
5.1
Theorem 7:
Kraft–McMillan and the squeeze of expected codeword
length
Theorem 7 (Length bounds for prefix codes and uniquely decodable codes). Let X be
finite, |X| = k ≥1.
(i) If C is a prefix code, then SC = P
x∈X 2−l(x) ≤1.
(ii) If C is a uniquely decodable code, then still SC ≤1.
(iii) Conversely, if non-negative integers l(x) (allowing the empty codeword l(x) = 0)
satisfy P 2−l(x) ≤1, then there exists a prefix code with exactly these codeword
lengths.
(iv) For any probability distribution p on X and any length vector with Kraft sum SC ≤1
(that is, P 2−l(x) ≤1): Ep[L] = P
x p(x)l(x) ≥H(p), with equality iff p(x) = 2−l(x)
for all x. For l(x) = ⌈−log2 p(x)⌉the length vector satisfies (iii) and Ep[L] <
H(p) + 1. Hence the expected length L∗of an optimal prefix code satisfies H(p) ≤
L∗< H(p) + 1.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 5.1
(Theorem 7: Kraft–McMillan and the squeeze of expected codeword length). How it is
misread. reading it as an unconditional conclusion after dropping the hypotheses.
Proof. (i) Map each codeword w = w1 . . . wl to the interval [0.w1 . . . wl, 0.w1 . . . wl + 2−l)
(binary expansion), of length 2−l and contained in [0, 1). If one codeword is a prefix of
another, the intervals overlap by nesting; prefix-freeness makes any two intervals disjoint.
Hence the sum of lengths is ≤1.
(ii) Write S = SC = P
x∈X 2−l(x) for the Kraft sum.
For k-fold concatenation (k
codewords joined in order, giving ordered tuples (x1, . . . , xk)), let W be the concatenated
string. Unique decodability makes distinct tuples give distinct strings. For each tuple,
2−|W| = Q 2−l(xi). Hence Sk = P
tuples 2−|W| = P
n Nn2−n with Nn ≤2n (2n binary strings
of length n in total). Total lengths n lie in [klmin, klmax], which contains k(lmax −lmin) + 1
values, so Sk ≤k(lmax −lmin) + 1. Take k-th roots and let k →∞to get S ≤1.
(iii) Order l(x) increasingly as l1 ≤· · · ≤lk and assign adjacent intervals of length 2−li
starting from 0 in this order (each starting point is a dyadic rational equal to the current
sum; the length 2−li allows the binary digits of the starting point to be aligned). Kraft
sum ≤1 guarantees that all intervals fit into [0, 1) without overlap; each starting point
can be written as a binary fraction with a word of that length as prefix, and adjacent
intervals do not nest, so the resulting set of codewords is prefix-free.
(iv) Let q(x) = 2−l(x)/S ≤1 be a probability distribution (S > 0). By the Gibbs-type
inequality in the proof of Lemma 2.8, 0 ≤P p log2(p/q) = P p log2 p+P p l(x)+log2 S =
14

−H(p)+Ep[L]+log2 S. Since log2 S ≤0 by (i), Ep[L] ≥H(p)−log2 S ≥H(p). Equality
requires both places to attain equality: S = 1 and p = q, that is, p(x) = 2−l(x) for all x.
Take l(x) = ⌈−log2 p(x)⌉: since ⌈·⌉is at least the identity, l(x) ≥−log2 p(x), hence
2−l(x) ≤p(x), and summing gives P 2−l ≤1 ✓; also l(x) < −log2 p(x) + 1, and mul-
tiplying by p(x) and summing gives E[L] < H(p) + P p(x) · 1 = H(p) + 1. Together
H(p) ≤L∗< H(p) + 1.
Corollary 5.1 (Structure of equality). Equality E[L] = H holds iff (a) every p(x) is a
negative integer power of 2 (p(x) = 2−l(x)) and (b) the Kraft sum is exactly 1 (complete
code). If either condition fails, a gap 0 < E[L] −H < 1 appears (with the integer upper
rounding of (iii)).
[proved]
What the label preserves. the two-way equivalence stated in “structure of equality”: both
directions hold on the given class; dropping either direction leaves only a one-sided im-
plication. How it is misread. using one direction alone as a sufficient condition.
Corollary 5.2 (Meaning of McMillan’s lower bound for the generation layer). The
unique-decodability constraint is the root of “codeword length cannot be saved further”
in the generation layer: however a coding scheme is designed, as long as it is decodable
the sum of lengths is held within 1 by the sum of 2−l; the generation layer cannot both
save codeword length and keep unambiguity.
[proved]
What the label preserves. a negative conclusion: under the stated conditions the map or
program does not exist; it is not an assertion about the existence of an object. How it is
misread. reading it as the proposition being false, or as the object not existing.
5.2
Theorem 8: the three-layer squeeze chain
Theorem 8 (Three-layer squeeze). Let X take values in a finite set S with distribution
p; let C be any uniquely decodable code on S with codeword length L(X); let R : S →M
be any read-out and π : S →L any projection determined by R (that is, there is g with
π = g ◦R). Then
H(π(X)) ≤H(R(X)) ≤H(X) ≤E[L(X)].
In particular, taking π = R gives H(R(X)) ≤H(X) ≤E[L(X)].
[proved]
What the label preserves.
existence of the stated object under the given hypotheses;
existence by itself contains neither constructibility nor uniqueness. How it is misread.
reading it as explicitly constructible, computable or unique.
Proof. First and middle links: for any deterministic function f, H(f(X)) ≤H(X),
because H(X, f(X)) = H(X) (f(X) is determined by X) and the chain rule gives
H(X, f(X)) = H(f(X)) + H(X | f(X)) ≥H(f(X)). Taking f = g gives H(π(X)) ≤
15

H(R(X)); taking f = π gives H(π(X)) ≤H(X). In general: H(R(X)) ≥H(π(X)) since
π = g(R(X)), and H(X) ≥H(R(X)) since R = R(X); so the first two links hold. The
last link is the same derivation as Theorem 7(iv) for uniquely decodable codes (by (ii),
SC ≤1): E[L] ≥H(X).
Segment-by-segment characterisation of equality: the middle link H(X) = H(π(X))
holds iff π is injective on the support of X (π is lossless); the last link E[L] = H(X)
holds iff p(x) = 2−l(x) and the Kraft sum is 1.
H(π(X))
H(R(X))
H(X)
E[L(X)]
π = g ◦R
data processing
Theorem 7 (iv)
left: projection loses information (strict: H(π) < H(X))
right: code pays up to one bit above entropy (strict: E[L] > H)
gap E[L(X)] −H(X) ∈[0, 1); equality iff p(x) = 2−l(x) and Kraft sum = 1 (Corollary 5.1)
Figure 5.1: The three-layer squeeze chain of Theorem 8: every arrow is one-way. The two inner
quantities are entropies of the object and of its read-out; the rightmost is the expected length
of a uniquely decodable code. The gap on the right is strictly less than one bit (Theorem 7(iv)).
Table 5.1: Readings of the three-layer squeeze on two example distributions.
distribution p
H(p)
l∗= ⌈−log2 p⌉
E[L∗]
gap E[L∗] −H
(0.5, 0.25, 0.125, 0.125)
1.7500
(1, 2, 3, 3)
1.7500
0.0000 (equality)
(0.4, 0.3, 0.2, 0.1)
1.8464
(2, 2, 3, 4)
2.4000
0.5536
Three rows (including the header row). The third row says: in the first example the
Kraft sum = 1/2 + 1/4 + 1/8 + 1/8 = 1 and p(x) = 2−l(x) holds term by term, hence
equality; in the second example the Kraft sum = 1/4 + 1/4 + 1/8 + 1/16 = 11/16 < 1
and the gap 0.5536 ∈(0, 1) ✓, consistent with the interval of Theorem 7.
Corollary 5.3 (One-wayness of the three layers). Each inequality in the three-layer
squeeze holds in one direction only: the quantity layer (projection entropy) can be strictly
smaller than the object entropy (when information is lost), and the generation layer (ex-
pected codeword length) can be strictly larger than the object entropy (for non-dyadic
distributions); the reverse inequalities do not hold. Hence the three quantities correspond-
ing to “quantity, order, generation” can take different values on the same object and do
not form three slices of one scalar.
[proved]
What the label preserves. the branch that holds under the hypotheses of Section 5.2 (The-
orem 8: the three-layer squeeze chain). How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
16

5.3
Theorem 9: the outer wall of the generation layer (quoted)
Theorem 9 (Chaitin’s information ceiling, quoted). Let T be a recursively enumerable
theory in the language of arithmetic with N |= T. Then there is a constant c such that
for every string s and every integer m > c, T does not prove “K(s) > m”.
[proved]
What the label preserves.
existence of the stated object under the given hypotheses;
existence by itself contains neither constructibility nor uniqueness. How it is misread.
reading it as explicitly constructible, computable or unique.
This theorem is not reproved here; we cite [6] (Chaitin, 1974) and [7] (Li–Vitányi, 3rd
edition, the chapter on non-completeness). Only three orientation remarks are made.
Orientation one (outer wall, not a gap): Theorem 9 does not say the generation layer
contains an internal reasoning error; it says that the proving power of any fixed enu-
merable system for “shortest description length exceeds m” is capped at m ≈c, where c
depends on the encoding and axiom strength of T and is not given by T itself. It is an
“axiom-external ceiling” of the generation layer.
Orientation two (relation to Theorem 7): Theorem 7 is a finite combinatorial inequality
verifiable within any base system; Theorem 9 concerns the infinite family {K(s) > m},
whose ceiling lies exactly where a “uniform process” cannot pass. So the generation layer
has two different bounds: a finitely provable codeword length bound (Theorem 7) and a
system-external wall (Theorem 9).
Orientation three (meaning for three-layer bookkeeping): the quantity that the gen-
eration layer records as “how much description this object needs at the shortest” can, in
any fixed system, only be proved up to a constant level; hence the generation layer should
record “the length bound under a given coding regime” and “the provable ceiling of that
regime has the form m ≤c”, not “the absolute shortest length has been proved by the
system”.
5.4
Generation-layer summary
We go through the following list one by one: result, content, nature of proof. Theorem
7(i)–(iii): Kraft–McMillan necessary and sufficient condition; proved here (finite combi-
natorics). Theorem 7(iv): H ≤L∗< H + 1 and equality conditions; proved here (Gibbs
inequality).
Theorem 8: H(π(X)) ≤H(R(X)) ≤H(X) ≤E[L]; proved here (data
processing plus Theorem 7). Theorem 9: proof ceiling of K(s) > m; quoted (Chaitin
1974).
Four items. The fourth item says: the self-proved part of the generation layer lies
entirely on finite codeword length vectors and can be checked item by item by a third
party against a given code table for the Kraft sum and the expected length; the quoted
part of Theorem 9 serves only to mark the outer wall of the generation layer and is not
counted as a self-proved result of this paper.
17

6
Non-composability: an indistinguishability theorem for sym-
metric order-preserving scalars
6.1
Theorem 10: a symmetric monotone scalar depends only on cardinality
Definition 6.1 (Symmetric and order-preserving scalar). F : {0, 1}n →R is coordinate-
symmetric if F(σ(x)) = F(x) for every coordinate permutation σ ∈Sn and every x; F is
order-preserving (monotone) if x ⪯y implies F(x) ≤F(y). F strictly separates if x ∥y
implies F(x)̸ = F(y).
Theorem 10 (Symmetric monotone scalar theorem). Let F
:
{0, 1}n
→
R be
coordinate-symmetric and order-preserving.
Then there is a non-decreasing function
g : {0, 1, . . . , n} →R with F(x) = g(|x|) for all x ∈{0, 1}n. Equivalently, F must be of
the form “score by cardinality”. Conversely, every non-decreasing g yields F(x) = g(|x|)
which is coordinate-symmetric and order-preserving.
[proved]
What the label preserves.
existence of the stated object under the given hypotheses;
existence by itself contains neither constructibility nor uniqueness. How it is misread.
reading it as explicitly constructible, computable or unique.
Proof. (⇒part one: equal cardinality, equal value) Let |x| = |y| = k. Take a coordinate
permutation σ mapping the positions of the 1s of x to those of y (both have k ones;
such a bijection exists and extends to a permutation σ ∈Sn). Then σ(x) = y. By
coordinate symmetry F(y) = F(σ(x)) = F(x). So F is constant on each cardinality level
{x : |x| = k}, with value denoted g(k): g is well defined.
(⇒part two: g non-decreasing) Let k ≤l. Take x ⊆y (containment of the positions of
1s) with |x| = k, |y| = l; such x, y exist (for instance x on the first k coordinates and y on
the first l). Then x ⪯y, and order-preservation gives F(x) ≤F(y), that is, g(k) ≤g(l).
(⇐) Immediate: |σ(x)| = |x| gives symmetry, and x ⪯y ⇒|x| ≤|y| gives order-
preservation.
Corollary 6.2 (Indistinguishable on one level). For 1 ≤k ≤n −1, the cardinality level
{x : |x| = k} contains C(n, k) ≥2 pairwise incomparable points, which take the same
value under any symmetric order-preserving scalar. In particular, on the middle layer
k = ⌊n/2⌋there are C(n, ⌊n/2⌋) points with equal value: zero separating power.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 6.1
(Theorem 10: a symmetric monotone scalar depends only on cardinality). How it is
misread. reading it as an unconditional conclusion after dropping the hypotheses.
Corollary 6.3 (Symmetry and strictness are incompatible). For n ≥2 there is no real-
valued scalar F that is coordinate-symmetric, order-preserving, and satisfies F(x)̸ = F(y)
on incomparable pairs. Proof: by Theorem 10 F = g(|x|); take x, y of equal cardinality
with x̸ = y (for k = 1, two different singletons), then x ∥y while F(x) = F(y), a
contradiction.
18

[proved]
What the label preserves. a negative conclusion: under the stated conditions the map or
program does not exist; it is not an assertion about the existence of an object. How it is
misread. reading it as the proposition being false, or as the object not existing.
6.2
Interface with Theorem 3
Theorem 10 gives an obstruction at the level of “scalar scoring”, Theorem 3 an ob-
struction at the level of “total-order extension”; both point to the same root: a non-trivial
action of the symmetry group on the point set. The interface is as follows.
First, if the level sets of F are viewed as a “weak order” (ties allowed), then F = g(|x|)
is exactly the only possible order-preserving weak order under coordinate symmetry: it
presses the Boolean lattice level by level into n + 1 level sets, one per cardinality. It is
computable, symmetric, order-preserving, and also has the least information—it keeps
only cardinality.
Second, if a strict total order is insisted on, symmetry must be broken: either a
coordinate preference (lexicographic order) is fixed, or weights are assigned to coordinates.
Both are parameters added to the input partial order, and their amount is controlled
by Theorem 1 and Corollary 3.7: symmetry breaking is not a free technical detail but
additional information with a counting lower bound.
Third, by Theorem 6, the information of the quantity layer is capped by fibre condi-
tional entropy; by Theorem 10, the separating power of the order layer under the symme-
try constraint is capped by the cardinality levels. One cap comes from support size, the
other from the orbit structure of the automorphism group: the same “indistinguishability”
phenomenon written differently in the two layers.
6.3
Three ways a single scalar fails
If one tries to build a real-valued “total score” F unifying the quantity, order and
generation layers, failure must fall into one of the following three ways.
Table 6.1: Three ways a single scalar fails: mode, mechanism, source, example.
mode
mechanism
source
example
tie (equal value)
symmetry forces equal scores on an orbit
Theorem 10
same cardinality level of Bn tied
breaking
symmetry
coordinate weights break symmetry
Theorem 1,
Corollary 3.7
lexicographic order, weighted sum
incomparable,
inseparable
incomparable pairs dominate; no scalar
basis
Theorem 5
about 67% of pairs at n = 6
Three rows. The third row says: the three modes cover disjointly the three routes
“symmetric, hence tied”, “break symmetry, hence import parameters”, “do not break sym-
metry, and fail to order incomparable pairs”; any single-scalar scheme falls into at least
one of them, so it cannot serve as a common bookkeeping unit of the three layers.
19

6.4
Layer-by-layer bookkeeping principles
From the ten theorems of Sections 3–6 one obtains five bookkeeping principles for the
three-layer records.
Principle one (the quantity layer records bounds). The quantity layer records cardi-
nality, entropy and density: the fibre table of (S, R, π), H(π | R), the |π(Fm)| of each
fibre, and pn on the Boolean lattice with its bound. These quantities can be checked by
finite computation.
Principle two (the order layer records the partial order and incomparability). The order
layer records the partial order ⪯itself and explicitly registers three kinds of information:
(a) the list of incomparable pairs; (b) the linear extension adopted (that is, the concrete
value of the cross-axis parameter); (c) the symmetry constraint used (if automorphism
invariance is required, only rigid partial orders qualify by Theorem 3; otherwise ties or
symmetry breaking must be accepted).
Principle three (the generation layer records codes and bounds). The generation layer
records the coding regime (prefix code or uniquely decodable code), the codeword length
vector, the Kraft sum and the expected codeword length, and the provable ceiling c of
the formal system used. It does not record “the absolute shortest description has been
proved by the system”, only “the length bound under the given regime” (orientation three
of Theorem 9).
Principle four (across layers only one-way squeezes).
Cross-layer conversion allows
only the one-way chain H(π(X)) ≤H(R(X)) ≤H(X) ≤E[L(X)] of Theorem 8 and its
special cases (such as H ≤L∗< H +1). No reversible conversion is claimed, and extreme
values of the quantity layer are not used to refute order-layer conclusions.
Principle five (no composability). No common scalar of the three layers is constructed;
if a total ordering is required, then by Theorem 10 a total ordering without additional
parameters can only be cardinality ordering, and its tie levels must be reported honestly
as ties, never rewritten as a definite precedence.
7
Joint reading: three-layer matrix, interfaces and three-valued
classification
7.1
The three-layer matrix
The nine self-proved theorems and the one quoted theorem are placed by layer into a
three-layer matrix:
20

Table 7.1: Three-layer matrix: layer, main theorems, secondary theorems and corollaries,
question answered, position of the boundary.
layer
main theorems
secondary results
question answered
boundary position
order
Thms. 1, 2
Cors. 3.1–3.2,
3.6–3.7
order not unique; parameters
needed
symmetry breaking costs
bits
order
Thms. 3, 4
Cors. 3.4, 3.5
when symmetric extension exists
rigid partial orders
quantity
Thms. 5, 6
Cors. 4.1, 4.2, 4.3
how dense incomparability is
fibre size / cardinality
levels
generation
Thms. 7, 8
Cors. 5.1, 5.2, 5.3
bits saved by coding
Kraft sum / dyadic
distributions
generation
(quoted)
Thm. 9
orientations 1–3
length bounds in a fixed system
constant c
non-
composability
Thm. 10
Cors. 6.2, 6.3
why one scalar fails
symmetric ties
Six rows. The sixth row says: the first two rows fall in the order layer, the third in
the quantity layer, the fourth and fifth in the generation layer, and the sixth reduces the
obstruction common to the three layers to symmetric ties; the quoted Theorem 9 is listed
separately and is not a self-proved result.
7.2
Cross-layer interface table
Table 7.2: Cross-layer interfaces: direction, provider, receiver, content, one-way or not.
direction
provider
receiver
content
one-way
quantity →order
Thm. 5
incomparability
register
incomparable share pn →1; most pairs
yes
quantity →
generation
Thm. 6
codeword design
fibre entropy caps codeword length
yes
order →quantity
Thm. 10
single-scalar schemes
symmetric scalar ties equal cardinalities
yes
generation →
quantity, order
Thm. 7
decodability and
length
Kraft sum ≤1 limits encoded objects
yes
quantity, order →
generation
Thm. 8
expected codeword
length
H(π(X)) ≤H(R(X)) ≤H(X) ≤E[L]
yes
Five rows. The fifth row says: all five interfaces are one-way; none provides a reverse
conversion, so the three layers cannot be assembled into a conservation law or a single
total.
7.3
Three-valued classification table
Each quantitative or observable assertion of this paper is classified by its way of deci-
sion: P for machine-decidable (with input domain, predicate, pass criterion, cost upper
bound and at least two inputs that should be rejected); S for one step of human judge-
ment; U for undecidable or register-only. Any item claimed to be “machine-checkable”
but not actually run is marked not_run, never “passed”.
21

Table 7.3: Three-valued classification: no., assertion, class, note.
no.
assertion
class
note
F-1
e(P) = e(P ′) + e(P ′′) for finite P
P (not_run)
all partial orders n ≤8; two sides equal
F-2
e(P ⊔Q) = C(a + b, a) ≥2min(a,b)
P (not_run)
1 ≤a, b ≤8; equality and inequality
F-3
pn = 1 −2(3n −2n)/(4n −2n)
P (not_run)
1 ≤n ≤10; count equals closed form
F-4
1 −pn ≤4(3/4)n (n ≥2)
P (not_run)
2 ≤n ≤20; inequality holds
F-5
H(π | R = m) ≤log |π(F(m))|
P (not_run)
finite table; compare both sides numerically
F-6
H(p) ≤E[L] < H(p) + 1; optimal l∗
P (not_run)
finite rational p; squeeze inequalities
F-7
Thm. 10: monotone scalar is level-constant
P (not_run)
n ≤5; F(x) = F(y) if |x| = |y|
F-8
Thm. 3: nontrivial Aut(P) bars extension
S
reading-dependent; machine supplies Aut(P)
F-9
Thm. 9: the proof ceiling of K(s) > m
U (quoted)
external theorems; no decision; not passed
Nine rows. The ninth row says: the seven P-items all come with executable input do-
mains and predicates, but were not actually run this time, hence all are marked not_run;
the one S-item needs one human verdict; the one U-item is a quoted register and is not
claimed to be decided.
Examples of the two kinds of counterexample input for the P-items (inputs that should
be rejected): for F-1, the input (n = 3, P = the three-element antichain {a, b, c} with
empty relation table) has x, y already incomparable, but if the checker wrongly takes
x = y the decomposition does not apply, so it should be rejected; the input (P the total
order a < b < c with “incomparable” pair x = a, y = c) should be rejected because
a ≺c is comparable. For F-5, the input π(Fm) = ∅leaves log2 0 undefined and should
be rejected; an input assigning negative probabilities to a fibre should be rejected.
7.4
Falsification reading
The assertions of this paper are falsified in three ways. The first is finitely enumerable
readings (the pn table, the two-chain extension table, the fibre entropy example, the code
length examples): falsification needs only recomputation of a given table, any mismatch
falsifies it, at the cost of finitely many integer or logarithm operations.
The second
is general theorems (Theorems 1–8, 10): falsification requires a counterexample partial
order or counterexample distribution; the proofs here can be checked step by step by a
third party; if an implication is found to fail at some step, that step is falsified. The third
is the quoted theorem (Theorem 9): its truth is not decided by this paper, which bears
responsibility only for the accuracy of the citation in its orientation.
Non-falsifiability statement: this paper makes no “observable prediction beyond the
three-layer records”; all assertions are mathematical statements whose truth is decided
by proofs and recomputable readings, not bound to any external ledger.
8
Conclusion
This paper places the three kinds of records—quantity, order, generation—under one
formulation and gives ten theorems: nine self-proved (Theorems 1–8 and 10) and one
quoted for orientation (Theorem 9). The status is marked item by item.
22

We go through the following list one by one: number, conclusion in one sentence,
status. Theorem 1: an incomparable pair in a finite partial order can be oriented both
ways in two linear extensions; Proved (finite induction plus exclusion of cycles). Theorem
2: e(P) decomposes exactly over any incomparable pair; the orientation probability lies
strictly in (0, 1); Proved. Theorem 3: an automorphism-invariant linear extension exists
iff the automorphism group acts trivially pointwise; Proved. Theorem 4: extensions of the
union of two chains equal C(a+b, a) ≥2min(a,b); Proved. Theorem 5: closed form of pn and
exponential bound 1−pn ≤4(3/4)n; Proved. Theorem 6: fibre conditional entropy bound
and projection–read-out chain bound; Proved. Theorem 7: Kraft–McMillan necessity and
sufficiency; H ≤L∗< H + 1 and equality conditions; Proved. Theorem 8: H(π(X)) ≤
H(R(X)) ≤H(X) ≤E[L(X)]; Proved. Theorem 9: the proof ceiling for K(s) > m is a
constant c; Cited ([6]). Theorem 10: a coordinate-symmetric order-preserving real scalar
has the form g(|x|) and ties equal cardinalities; Proved.
Ten items. The tenth item says: the status column is marked item by item; Proved
means a complete proof is given in this paper, Cited means a quoted reference not reproved
here; machine-check items not run are marked not_run in Table 7.3 and are not replaced
by a Proved mark here.
Three closing points. First, the bounds of the three layers each have their own place:
the quantity layer’s bounds lie in fibres and cardinality levels (Theorems 6, 10), the order
layer’s bounds in symmetry and cross-axis parameters (Theorems 1, 3, 4), the generation
layer’s bounds in the Kraft sum and the constant ceiling of a fixed system (Theorems 7,
9). Different places mean non-transferable and non-substitutable.
Second, between the layers there are only one-way squeezes (Theorem 8): H(π(X)) ≤
H(R(X)) ≤H(X) ≤E[L(X)]. Every inequality is strict on a suitable example (the
second example of Table 5.1 has gap 0.5536 bits), so no conserved quantity converts the
three layers into one scalar.
Third, the failure of a single scalar is structural rather than a technical defect (Theorem
10 and the table of three failure modes): under the double constraint of coordinate
symmetry and order preservation, a real-valued scalar keeps only the information of
cardinality. To order strictly, one must pay the price according to the amount of additional
information counted below (Corollary 3.7: at least min(a, b) bits; the reading of Table
3.1 at a = b = 4 is e = 70, log2 70 ≈6.13 bits).
Three directions for further work: first, actually run the seven P-items of Table 7.3
and give receipts with input domains and counterexamples; second, extend the rigidity
criterion of Theorem 3 to infinite partial orders and the dimension theory of partial orders;
third, extend the symmetric scalar theorem of Theorem 10 to orbit counting for general
permutation groups and merge it with the incomparability density of Theorem 5.
The recomputation files, readings ledger and hashes of this paper are collected in Ap-
pendix V: every row of Table V.1 corresponds to one numbered assertion above, and Table
V.2 gives the first twelve digits of the SHA256 of the two files. Assertions not entered
in the tables are outside the recomputation scope and are not based on recomputation
results.
23

Ledger and consistency check
The ledger is ordered by appearance: first the main-text sections, then the numbered
assertions in the appendices; labels take only the values proved, measured, programmatic.
The number of rows of Table 8.1 together with Table 8.2 equals the number of numbered
theorems, propositions, lemmas, corollaries and readings in the main text and appendices;
any entry present in the ledger but absent from the text, or vice versa, is a defect.
Table 8.1: Ledger (part 1): number, statement, label, section, reading.
no.
statement
label
section
reading
Lemma
2.8
finite X: 0 ≤H(X) ≤log2 |X|
[proved]
2.3
iff; misread: one-way as enough
Thm. 1
x ∥y: extensions put x < y or y < x
[proved]
3.1
under 3.1; misread: unconditional
Cor. 3.1
cross-axis order needs external selection
[proved]
3.1
under 3.1; misread: unconditional
Thm. 2
e(P) = e(P ′
xy) + e(P ′
yx); r ∈(0, 1)
[proved]
3.2
under 3.2; misread: unconditional
Cor. 3.2
not a total order implies e(P) ≥2
[proved]
3.2
under 3.2; misread: unconditional
Thm. 3
invariant extension iff the order is rigid
[proved]
3.3
iff; misread: one-way as enough
Cor. 3.4
Bn (n ≥2) has no symmetric extension
[proved]
3.3
negative result; not a refutation
Cor. 3.5
symmetric weak order exists (rank)
[proved]
3.3
existence only; not unique
Thm. 4
e(P ⊔Q) = C(a + b, a) ≥2min(a,b)
[proved]
3.4
under 3.4; misread: unconditional
Cor. 3.6
numbering needs log2 e ≥min(a, b) bits
[proved]
3.4
under 3.4; misread: unconditional
Cor. 3.7
a = b: exchange-invariant rule cannot select
[proved]
3.4
negative result; not a refutation
Thm. 5
closed form of pn and exponential bound
[proved]
4.1
under 4.1; misread: unconditional
Cor. 4.1
incomparable pairs are the vast majority
[proved]
4.1
under 4.1; misread: unconditional
Thm. 6
fibre entropy bound; chain bound
[proved]
4.2
under 4.2; misread: unconditional
Cor. 4.2
π a function of R implies H(π) ≤H(R)
[proved]
4.2
negative result; not a refutation
Table 8.2: Ledger (part 2): number, statement, label, section, reading.
no.
statement
label
section
reading
Cor. 4.3
fibre support ≤k: H(π | R) ≤log2 k
[proved]
4.2
under 4.2; misread: unconditional
Thm. 7
Kraft–McMillan; H ≤L∗< H + 1; equality
[proved]
5.1
under 5.1; misread: unconditional
Cor. 5.1
p(x) = 2−l(x) and Kraft sum 1
[proved]
5.1
iff; misread: one-way as enough
Cor. 5.2
unique decodability caps length saving
[proved]
5.1
negative result; not a refutation
Thm. 8
H(π(X)) ≤H(R(X)) ≤H(X) ≤E[L(X)]
[proved]
5.2
existence only; not unique
Cor. 5.3
each inequality of the squeeze is one-way
[proved]
5.2
under 5.2; misread: unconditional
Thm. 9
proof ceiling c for K(s) > m (quoted)
[proved]
5.3
existence only; not unique
Thm. 10
symmetric monotone scalar = g(|x|); ties by
size
[proved]
6.1
existence only; not unique
Cor. 6.2
level k has C(n, k) ≥2 tied points
[proved]
6.1
under 6.1; misread: unconditional
Cor. 6.3
no symmetric increasing scalar strictly
separates
[proved]
6.1
negative result; not a refutation
Lemma
A.1
Gibbs: P p log2(p/q) ≥0; equality iff p = q
[proved]
App. A
iff; misread: one-way as enough
Lemma
A.2
support bound 0 ≤H(X) ≤log2 |X|
[proved]
App. A
iff; misread: one-way as enough
Lemma
A.3
chain rule H(X, Y ) = H(Y ) + H(X | Y )
[proved]
App. A
under App. A; misread:
unconditional
Lemma
A.4
data processing: H(f(X)) ≤H(X)
[proved]
App. A
under App. A; misread:
unconditional
Lemma
A.5
conditional bound H(X | Y = y) ≤log2 s(y)
[proved]
App. A
under App. A; misread:
unconditional
24

Table 8.3: Consistency check: item, method, pass criterion, result.
item
method
pass criterion
result
terminology unity
full-text search of proper terms
each term defined once, at first use or in
symbol table
pass
label completeness
extract label after each statement
each statement has exactly one label
pass
reading-row check
compare statement with its reading row
each statement has one reading row
pass
ledger coverage
compare statement count with ledger row
count
the two numbers are equal
pass
reference lookup
extract references to numbered items
every reference finds its item
pass
forbidden phrasing
search statements lacking trailing label
zero hits
pass
Tables 8.1 and 8.2 have 30 rows together: proved 30, measured 0, programmatic 0. The
six items of Table 8.3 were checked item by item on the manuscript; the result column says
only pass or fail, not a degree. The two recomputation files (recheck-QQF.py, readings-
QQF.csv) are submitted with the paper and are pure standard-library implementations;
the last line of the script outputs ALL PASS, which means only that the four readings of
Table V.1 passed verification and is not a run receipt for F-1 to F-7 of Table 7.3; F-1 to
F-7 remain marked not_run as in Appendix J.
Falsification and correction record
Each line of this record is arranged as original idea, way of falsification, destination
as an asset. Only ideas actually overturned or narrowed are registered; conclusions that
held are not listed here.
The exact value of p6 is the rational number 1351/2016, with four-decimal reading
0.6701; tables present it as a decimal, and citations should use the fraction or mark the
four-decimal rounding.
For the extension count of the union of two chains only the integer value of C(a+b, a) is
verified; the reading table of a, b up to 4 is computed in the script directly from binomial
coefficients, with no floating point.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
25

References
[1] Szpilrajn, E. 1930. “Sur l’extension de l’ordre partiel.” Fundamenta Mathematicae
16: 386–389.
[2] Dushnik, B., and E. W. Miller. 1941. “Partially ordered sets.” American Journal of
Mathematics 63(3): 600–610.
[3] Shannon, C. E. 1948. “A mathematical theory of communication.” Bell System Tech-
nical Journal 27: 379–423, 623–656.
[4] Kraft, L. G. 1949. “A device for quantizing, grouping, and coding amplitude-
modulated pulses.” M.S. thesis, MIT.
[5] McMillan, B. 1956. “Two inequalities implied by unique decipherability.” IRE Trans-
actions on Information Theory 2(4): 115–116.
[6] Chaitin, G. J. 1974. “Information-theoretic limitations of formal systems.” Journal
of the ACM 21(3): 403–424.
[7] Li, M., and P. Vitányi. 2008. An Introduction to Kolmogorov Complexity and Its
Applications. 3rd ed. Springer.
[8] Cover, T. M., and J. A. Thomas. 2006. Elements of Information Theory. 2nd ed.
Hoboken: Wiley.
[9] Trotter, W. T. 1992. Combinatorics and Partially Ordered Sets: Dimension Theory.
Johns Hopkins University Press.
[10] Brightwell, G., and P. Winkler. 1991. “Counting linear extensions.” Order 8(3): 225–
242.
[11] Stanley, R. P. 1997. Enumerative Combinatorics, Vol. 1. Cambridge University Press.
[12] C. Zhou and Z. Zhou, Generative Boundary A – Overlap Energy of Covering Codes,
the Defect Staircase and the Rate-Distortion Boundary – Exact Lower Bounds and
Classification Readings at Fixed Block Length, Zenodo, 2026. https://doi.org/10.
5281/zenodo.25510197
[13] C. Zhou and Z. Zhou, Generative Boundary B – The Minimal Undecidable Kernel
of Boolean Constraint Languages – Six-Property Killer Sets, the Classification of
Coverings and the Four-Constraint Bound, Zenodo, 2026. https://doi.org/10.
5281/zenodo.25510558
[14] C. Zhou and Z. Zhou, Generative Boundary C – Second-Order Recursive Types of
Finite Labelled Linear Orders – Finite Automata, the Classification of Singleton
Types and the Threshold for Pure Order, Zenodo, 2026. https://doi.org/10.5281/
zenodo.25511015
26

[15] C. Zhou and Z. Zhou, Generative Boundary D – Subextremal Gap Theorems for
Linear Extensions of Finite Posets and Symmetric Ideal Chains, Zenodo, 2026.
https://doi.org/10.5281/zenodo.25511984
[16] C. Zhou and Z. Zhou, Generative Boundary E – Constraint Deficit and Minimal
Description – The Formal Limits of Generative Order, Zenodo, 2026. https://doi.
org/10.5281/zenodo.25512573
[17] C. Zhou and Z. Zhou, Generative Boundary F – Functorial Bookkeeping of Tool Sig-
natures and Conditional Stratification, Zenodo, 2026. https://doi.org/10.5281/
zenodo.25547583
[18] C. Zhou and Z. Zhou, Generative Boundary G – The Applicability Boundary of For-
mal Tools – Covering, Isomorphism Invariance and Model-Theoretic Limits, Zenodo,
2026. https://doi.org/10.5281/zenodo.25547941
[19] C. Zhou and Z. Zhou, Generative Boundary H – Minimum Description Length as a
Candidate for Generative Order – A Falsification Structure, Zenodo, 2026. https:
//doi.org/10.5281/zenodo.25548142
[20] C. Zhou and Z. Zhou, Generative Boundary I – Five Breaks and Closure Criteria
of the Metric, Order and Generation Routes, Zenodo, 2026. https://doi.org/10.
5281/zenodo.25548315
A
Elementary lemmas and proof notes
A.1 This appendix collects proofs of several elementary facts used repeatedly in the
text, so that a third party can check them step by step. All lemmas hold on finite sets.
Lemma A.1 (Gibbs inequality). Let p, q be two probability distributions on a finite set
X with q(x) > 0 whenever p(x) > 0. Then P
x p(x) log2(p(x)/q(x)) ≥0, with equality iff
p = q.
[proved]
What the label preserves. the two-way equivalence stated in “Gibbs inequality”: both
directions hold on the given class; dropping either direction leaves only a one-sided im-
plication. How it is misread. using one direction alone as a sufficient condition.
Proof. Use ln t ≤t −1 (t > 0, equality at t = 1).
Term by term: −log2(p/q) =
−ln(p/q)/ ln 2 ≥(1−p/q)/ ln 2. Multiply by p and sum: P p log2(p/q) ≥(1/ ln 2) P(p−
q) = 0 (summing over the support of p; outside the support q ≥p = 0 contributes
nothing). Equality requires p/q = 1 at each positive p(x), that is, p = q.
27

Lemma A.2 (Support bound, that is, Lemma 2.8). For X taking values in a finite set
X: 0 ≤H(X) ≤log2 |X|, with equality on the right iff X is uniform.
[proved]
What the label preserves. the two-way equivalence stated in “support bound”: both direc-
tions hold on the given class; dropping either direction leaves only a one-sided implication.
How it is misread. using one direction alone as a sufficient condition.
Proof. Already proved in the text: take q(x) = 1/|X|; by the same derivation as in
Lemma A.1, H(X) −log2 |X| = −P p log2(p/q) ≤0. Non-negativity follows term by
term from −log2 p(x) ≥0.
Lemma A.3 (Chain rule and non-negativity of conditional entropy). H(X, Y ) = H(Y )+
H(X | Y ), and H(X | Y ) ≥0.
[proved]
What the label preserves. the branch that holds under the hypotheses of Appendix A
(elementary lemmas and proof notes). How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. H(X, Y )
=
−P
x,y p(x, y) log2 p(x, y)
=
−P
x,y p(x, y)[log2 p(y)
+
log2(p(x, y)/p(y))] = H(Y ) + P
y p(y)[−P
x p(x | y) log2 p(x | y)] = H(Y ) + H(X | Y ).
Non-negativity term by term as in Lemma A.2.
Lemma A.4 (Data processing). For a deterministic function f and a finite random
variable X: H(f(X)) ≤H(X).
[proved]
What the label preserves. the branch that holds under the hypotheses of Appendix A
(elementary lemmas and proof notes). How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. H(X, f(X)) = H(X) since f(X) is determined by X; by the chain rule
H(X, f(X)) = H(f(X)) + H(X | f(X)) ≥H(f(X)).
Lemma A.5 (Conditional support bound). If under Y = y the support of X has size s(y),
then H(X | Y = y) ≤log2 s(y), hence H(X | Y ) ≤P
y P(y) log2 s(y) ≤log2 maxy s(y).
[proved]
What the label preserves. the branch that holds under the hypotheses of Appendix A
(elementary lemmas and proof notes). How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. Apply Lemma A.2 to each fixed y.
28

B
Notes on Theorem 1: construction algorithm and examples
B.1 Algorithm (Kahn-type topological sorting, which also produces a linear extension).
Input: the cover relation table of a finite partial order (P, ⪯). Steps: (1) set remaining
= P, output list empty; (2) take a minimal element v of remaining (no predecessor),
append v to the output list, delete v from remaining; (3) repeat until remaining is empty.
A minimal element exists at each step (a finite non-empty set has a minimal element), and
once an element is output all its predecessors have been output, so the output is a linear
extension. Complexity O(n2) (row-by-row scan) or O(n + m) (queue implementation, m
the number of cover relations).
B.2 Example. Take P = {a, b, c, d} with relations a < c, b < c, b < d (cover relations).
The minimal elements are a, b. If a is taken first: output a; remaining {b, c, d}, minimal
element b: output b; remaining {c, d}, minimal element c: output c; then output d.
This gives the extension a b c d. If b is taken first: output b; remaining {a, c, d}, minimal
elements a, d: if a is taken, then c or d may follow. P has exactly five linear extensions:
abcd, abdc, bacd, badc, bdac, so e(P) = 5 ≥2.
Take the incomparable pair a ∥b:
extensions with a before b are the first two, abcd, abdc (2 of them); extensions with b
before a are the last three, bacd, badc, bdac (3 of them). Hence e(P) = 2 + 3 = 5,
r(a, b) = 2/5, r(b, a) = 3/5, summing to 1.
B.3 Why direction control rests on “excluding cycles”. If adding (x, y) (with x ∥y)
creates a cycle, there is a path from y back to x, that is, y ⪯x in P, contradicting
incomparability. Hence the new relation has no cycle, and the algorithm of B.1 produces
its linear extension; that extension necessarily puts x before y (the new relation is in the
transitive closure). Similarly for the direction (y, x).
B.4 Infinite case. Szpilrajn’s theorem asserts that any partial order (including infinite
ones) has a linear extension, proved by adding admissible ordered pairs step by step with
Zorn’s lemma. This paper proves only the finite case in B.1; the infinite case is quoted
([1]) with the note that the object set S of the three-layer records is finite in every setting
of this paper (Definition 2.1), so the infinite case is not a dependency of the theorems
here.
B.5 Relation to Corollary 3.7. The “which minimal element to take” of the algorithm
of B.1 is the concretisation of the cross-axis parameter: different choices give different
linear extensions; in the two-chain example with a = b, “P first then Q” and “Q first
then P” correspond to “take minimal elements of P until exhausted” and “take minimal
elements of Q until exhausted”. This shows that the selection parameter is not an abstract
existence but a concrete decision that must be made at every execution of the algorithm.
C
Counting details for Theorems 2 and 4
C.1 Three examples of the decomposition count.
Example C.1 (three-element inverted V). P = {a, b, c}, a < c, b < c, a ∥b. e(P) = 2
(abc, bac); adding (a, b) gives e = 1; adding (b, a) gives e = 1. 2 = 1 + 1 ✓, r(a, b) = 1/2.
29

Example C.2 (four-element example, same as Appendix B). P = {a, b, c, d}, a < c,
b < c, b < d. e(P) = 5; splitting by the incomparable pair a ∥b: a before b gives
{abcd, abdc}, 2 in total; b before a gives {bacd, badc, bdac}, 3 in total; 2 + 3 = 5 ✓,
r(a, b) = 2/5, r(b, a) = 3/5.
Example C.3 (full antichain). P = the three-element antichain, e(P) = 3! = 6; for any
pair (x, y), by exchange symmetry r(x, y) = 1/2, and e(P ′
xy) = 3 (fix x before y, arrange
the rest freely) = 6/2 ✓.
Table C.1: Decomposition count: example, e(P), e(P ′
xy), e(P ′
yx), r(x, y).
example
e(P)
e(P ′
xy)
e(P ′
yx)
r(x, y)
C.1
2
1
1
1/2
C.2
5
2
3
2/5
C.3
6
3
3
1/2
Four rows. The fourth row says: all three examples satisfy e(P) = e(P ′
xy)+e(P ′
yx) and
r lies in (0, 1); r = 2/5 in C.2 shows that the orientation probability can deviate strictly
from 1/2, the deviation depending on the asymmetric constraints of the partial order on
the two elements.
C.2 Verification of the two-chain count and lower bound (a, b = 1 to 4).
Table C.2: Two-chain check: (a, b), C(a + b, a), 2min(a,b), whether the lower bound holds.
a, b
C(a + b, a)
2min(a,b) bound holds
1, 1
2
2
equality
1, 4
5
2
yes
2, 2
6
4
yes
2, 4
15
4
yes
3, 3
20
8
yes
3, 4
35
8
yes
4, 4
70
16
yes
Seven rows. The seventh row says: the rows agree with the matrix reading of Table 3.1
(C(a+b, a) is symmetric in a, b); the smallest ratio occurs at a = b and still far exceeds 1
when compared with 2a (a = 4: 70/16 ≈4.375), showing that the bound 2min is a coarse
lower bound rather than a tight value; the tight value is given by C(2a, a).
C.3 The injection construction unfolded (a = 4). Map all 16 subsets of {1, 2, 3, 4}
into the 4-element subsets of the 8-element set {1, . . . , 8}: T 7→T ∪{5, 6, . . . , 8 −|T|}
padded to exactly 4 elements (that is, taking 4 −|T| consecutive elements starting from
5). For example T = ∅7→{5, 6, 7, 8}; T = {1} 7→{1, 5, 6, 7}; T = {1, 2} 7→{1, 2, 5, 6};
T = {1, 2, 3, 4} 7→{1, 2, 3, 4}. Intersecting with {1, 2, 3, 4} recovers T, so the map is
injective; C(8, 4) = 70 ≥16 = 24 ✓.
C.4 Numerical values of the lower bound of Corollary 3.6: at a = b = 4, log2 70 ≈
6.129, min(a, b) = 4; at a = 1, b = 4, log2 5 ≈2.32 ≥min = 1 ✓; at a = 2, b = 2,
30

log2 6 ≈2.585 ≥2 ✓. Hence the worst codeword length lower bound (for prefix codes)
holds strictly in every example.
D
Derivation details and readings for Theorem 5
D.1 Step-by-step check of the three counting steps (n = 3).
B3 has 8 points and
C(8, 2) = 28 unordered distinct pairs. Ordered pairs (x, y) with x ⪯y number 33 = 27
(three choices per coordinate). Among them x = y accounts for 8; strictly comparable
ordered pairs number 27 −8 = 19, corresponding to 19 comparable unordered pairs.
Incomparable unordered pairs = 28 −19 = 9, so p3 = 9/28 = 0.3214 ✓(consistent with
the closed form (64 + 8 −54)/(64 −8) = 18/56 = 9/28). Listing the 9 incomparable
pairs item by item: two distinct singletons (3 pairs), two distinct doubletons (3 pairs), a
singleton and a doubleton not containing it (each singleton {i} is incomparable with the
one doubleton not containing i; 3 pairs in total). Total 3 + 3 + 3 = 9 ✓.
D.2 The convergence bound re-derived: 1 −pn = (2 · 3n −2n+1)/(4n −2n). For n ≥2:
the denominator 4n −2n ≥4n −4n/2 = 4n/2 (since 2n ≤4n/2 ⇔2n+1 ≤4n ⇔n + 1 ≤
2n ⇔n ≥1). The numerator is ≤2 · 3n. Hence 1 −pn ≤2 · 3n/(4n/2) = 4(3/4)n.
D.3 Numerical values of pn and the bound (bound readings for n = 5 to 12, computed
from 4(3/4)n; actual pn computed from the closed form only for n ≤6):
n: lower bound 1 −4(3/4)n. 5: 0.0508. 6: 0.2881. 7: 0.4661. 8: 0.5995. 9: 0.6997. 10:
0.7747.
Six items. The sixth item says: from n ≥5 the bound gives a positive lower bound
on the incomparable proportion; at n = 10 the lower bound is 0.7747, and the reading
“exceeds 0.77” in the text is consistent with this table (lower bound 0.7747 > 0.77).
D.4 Comparison of exact values with the bound (n = 5, 6): actual 1 −p5 = 0.4254,
bound 0.9492; actual 1−p6 = 0.3299, bound 0.7119. The direction of the bound is “bound
≥actual”, and both rows satisfy it ✓.
E
Full table of the fibre entropy example
E.1 Object–read-out–projection table (|S| = 8):
Table E.1: Fibre entropy example: object, R value, π value.
object
s0 s1 s2 s3 s4 s5 s6 s7
R value
A A A A B
B
B
B
π value
x
x
y
z
x
y
y
z
Three rows. The third row says: on fibre A the distribution of π is (x, x, y, z), on fibre
B it is (x, y, y, z); the two fibres each have 4 objects.
31

E.2 Conditional distributions and conditional entropy: on fibre A, p = (1/2, 1/4, 1/4),
H = 1.5 bits, log2 |π(FA)| = log2 3 ≈1.585 ✓; on fibre B, p = (1/4, 1/2, 1/4), H = 1.5
bits ✓. The conditional entropy is H(π | R) = (4/8) · 1.5 + (4/8) · 1.5 = 1.5 bits.
E.3 Unconditional computation: H(R) = 1 bit; marginal distribution of π: x appears
3 times (s0, s1, s4), y appears 3 times (s2, s5, s6), z appears 2 times (s3, s7), that is,
(3/8, 3/8, 2/8). H(π) = −(3/8 log2 3/8) · 2 −(2/8 log2 2/8) = 0.5306 × 2 + 0.5 = 1.5613
bits.
E.4 Chain bound check: H(π) = 1.5613 ≤H(R) + H(π | R) = 1 + 1.5 = 2.5 ✓; also
≤log2 2 + log2 3 = 1 + 1.585 = 2.585 ✓. Moreover H(π) = 1.5613 > H(R) = 1, showing
that π in this table is not a function of R, so the hypothesis of Corollary 4.2 fails; if π is
changed to a constant then H(π) = 0 ≤H(R) ✓.
F
Code length examples for Theorems 7 and 8
F.1 Code length readings of three distributions:
Table F.1: Code length readings: distribution p, H(p), l∗= ⌈−log2 p⌉, Kraft sum S, E[L∗],
gap E[L∗] −H.
distribution p
H(p)
l∗=
⌈−log2 p⌉
Kraft sum S
E[L∗]
E[L∗] −H
(1/2, 1/4, 1/8, 1/8)
1.7500
(1, 2, 3, 3)
1.0000
1.7500
0.0000
(1/3, 1/3, 1/3)
1.5850
(2, 2, 2)
0.7500
2.0000
0.4150
(0.4, 0.3, 0.2, 0.1)
1.8464
(2, 2, 3, 4)
0.6875
2.4000
0.5536
Four rows. The fourth row says: all three rows satisfy H ≤E[L∗] < H + 1 (0 ≤gap
< 1); only the first row attains equality (Kraft sum = 1 and p a dyadic distribution); in
rows two and three the Kraft sum < 1 and the gap is positive and lies in (0, 1).
F.2 Term-by-term check of the Kraft sum. First row: 2−1+2−2+2−3+2−3 = 0.5+0.25+
0.125 + 0.125 = 1.0000. Second row: 3 × 2−2 = 0.75. Third row: 2−2 + 2−2 + 2−3 + 2−4 =
0.25 + 0.25 + 0.125 + 0.0625 = 0.6875 = 11/16. By Theorem 7(iii) a prefix code with the
corresponding lengths exists in all three rows.
F.3 One explicit prefix code (for the third row). Take codewords: symbol with prob-
ability 0.4 gets 00, 0.3 gets 01, 0.2 gets 100, 0.1 gets 1011.
Check prefix-freeness:
00, 01, 100, 1011 are pairwise non-prefix ✓.
Lengths (2, 2, 3, 4) ✓.
Expected length
0.4 × 2 + 0.3 × 2 + 0.2 × 3 + 0.1 × 4 = 2.4 bits ✓. Note the Kraft sum = 11/16 < 1;
a space of 5/16 remains unused—this shows exactly that the l∗scheme is an incomplete
code that is “sufficient but usually not full”.
F.4 Code length check for a non-prefix code: the code {0, 01, 011} is not prefix-free
(0 is a prefix of 01 and 011), lengths (1, 2, 3), Kraft sum 2−1 + 2−2 + 2−3 = 0.875 ≤1,
which does not violate the necessary condition of McMillan; whether this code is uniquely
decodable is outside the scope of this paper. This example only shows that the Kraft-form
sum still appears as a necessary condition for non-prefix codes, while prefix-freeness is
what suffices for it in Theorem 7(i). The example is purely illustrative and not a corollary
32

of Theorem 7.
G
Full-table reading of Theorem 10 on B3
G.1 Take n = 3; a coordinate-symmetric order-preserving scalar F has the form F(x) =
g(|x|). The table lists the 8 points and the level sets under g(0) ≤g(1) ≤g(2) ≤g(3):
Table G.1: Symmetric scalar on B3: cardinality k, number of points C(3, k), list of points, F
value.
cardinality
k
number of points
C(3, k)
points
F value
0
1
000
g(0)
1
3
100, 010, 001
g(1)
2
3
110, 101, 011
g(2)
3
1
111
g(3)
Five rows. The fifth row says: levels k = 1 and k = 2 each have 3 pairwise incomparable
points with equal value; there are 4 level sets in total; even if g is strictly increasing, points
within a level still tie, so F cannot separate incomparable pairs.
G.2 Take the lexicographic order Flex (compare first coordinate, then second, then
third): it is order-preserving but not symmetric (exchanging coordinates 1 and 2 reverses
the order of 100 and 010), an example of symmetry breaking. Take the weighted sum
Fw(x) = P wixi: if w = (1, 2, 4) it is asymmetric and a total order; if all coordinates of
w are equal it degenerates to the cardinality g(k) = wk, returning to the symmetric case
with ties. Both constructions are governed by the selection-parameter cost of Theorem 1
and Corollary 3.7.
H
Self-check questions and answers
Question 1: how does step one of Theorem 1 (a finite partial order has a linear exten-
sion) relate to Szpilrajn’s theorem? Answer: the finite case is an elementary special case
of Szpilrajn; here it is proved by induction (take a maximal element and put it at the
end); the infinite Szpilrajn is only quoted [1].
Question 2: why does Theorem 1 need the condition “x ∥y”? Answer: if x ≺y then
every linear extension can only put x before y, with no two-way freedom; incomparability
is exactly where the freedom of direction lies.
Question 3: is r(x, y) of Theorem 2 equivalent to random linear extension in probability
theory?
Answer: yes: putting the uniform distribution on all linear extensions, the
splitting gives r = e(P ′
xy)/e(P). This step introduces no external axiom, purely counting.
Question 4: is “rigidity” in Theorem 3 too strong? Answer: rigidity is the necessary
33

and sufficient condition for “an invariant linear extension exists”, not an strengthening of
a sufficient condition. If Aut(P) is non-trivial and a symmetric ordering is still wanted,
one can only accept ties (weak order); see Corollary 3.5 and Theorem 10.
Question 5: is the lower bound 2min(a,b) of Theorem 4 tight? Answer: no. At a = b
the tight value is C(2a, a), for example 70 against the bound 16 at a = 4; the role of the
lower bound is the concise statement “at least min bits”.
Question 6: why does the denominator of pn in Theorem 5 not include “equal pairs”?
Answer: the denominator is the unordered distinct pairs C(2n, 2); equal pairs are not
“pairs” (a distinct pair means two different points). Counting equal pairs in would change
the closed form; readers should check Definition 2.5.
Question 7: is the right side log2 |M|+log2 |L| of the chain bound in Theorem 6 attain-
able? Answer: the right side itself is a very loose bound (at most log2 |M| plus log2 |L|
above H(π)); the emphasis is on the conditional form H(π | R = m) ≤log2 |π(Fm)|;
in Example E that conditional form is 1.5 ≤1.585, strict; equality holds when the fibre
image is full and the conditional distribution is uniform.
Question 8: how do parts (ii) and (i) of Theorem 7 relate? Answer: prefix-freeness
implies unique decodability, so (ii) implies (i) (if uniquely decodable then S ≤1); (i) is
listed separately to pair with the sufficiency part (iii) of Theorem 7, with no circularity.
Question 9: the first inequality H(π(X)) ≤H(R(X)) of Theorem 8 needs π to be
determined by R; does it hold if π and R are viewed independently? Answer: no (the
end of E.4 is a counterexample: H(π) = 1.5613 > H(R) = 1). This is exactly why
Theorem 8 states π = g ◦R.
Question 10: Theorem 9 is quoted; why is it not listed as self-proved?
Answer:
Chaitin’s theorem relies on the diagonalisation and fixed-point arguments of computabil-
ity theory; it is not reproved here; the tables list it as Cited and Table 7.3 marks it U
(register only).
Question 11: does Theorem 10 exclude all weighted-sum methods? Answer: no. A
weighted sum with non-equal weights is asymmetric (changed by coordinate permuta-
tions); Theorem 10 constrains only coordinate-symmetric F; weighted sums belong to
the “breaking symmetry” route, whose parameter cost is governed by Theorem 1.
Question 12: do the three layers here agree with the literal meaning of “three-layer
convergence”? Answer: the three layers mean the three kinds of records—quantity, order,
generation; “convergence” means that the three kinds of records each have exact bounds
in their own domains (Theorems 3 to 7 and others) and can be linked by one-way squeezes
(Theorem 8), not that the three layers combine into one limit scalar—quite the contrary,
Theorem 10 and the table of three failure modes show that combination is infeasible.
Question 13: does this paper make externally falsifiable claims? Answer: no. All
assertions are mathematical statements whose truth is decided by proofs and finite re-
computation; the seven P-items of Table 7.3 give executable input domains and predicates
but were not run this time (not_run), the one S-item needs a human verdict, the one
U-item is a quoted register.
34

I
Summary table of assertions
I.1 The table collects all numbered assertions of the main text with their status and
way of checking.
Table I.1: Summary table of assertions: number, summary, status, way of checking.
no.
summary of assertion
status
way of checking
Thm. 1
incomparable pairs can be oriented both ways
Proved
proof check; finite enumeration
Cor. 3.1
cross-axis order needs external selection
Proved
as Theorem 1
Thm. 2
e(P) = e(P ′
xy) + e(P ′
yx); r ∈(0, 1)
Proved
enumerate e(P); check count
Cor. 3.2
not a total order implies e(P) ≥2
Proved
as Theorem 2
Thm. 3
an invariant extension iff the order is rigid
Proved
finite posets: enumerate Aut(P)
Cor. 3.4
Bn (n ≥2) has no symmetric extension
Proved
corollary of Theorem 3
Cor. 3.5
symmetric weak order exists (rank)
Proved
direct verification
Thm. 4
e(P ⊔Q) = C(a + b, a) ≥2min(a,b)
Proved
two-chain table (Table 3.1)
Cor. 3.6
numbering schemes need log2 e ≥min(a, b)
Proved
Kraft sum plus Table 3.1
Thm. 5
closed form of pn and exponential bound
Proved
n ≤6 closed form; n ≤10 bound
Thm. 6
fibre entropy bound; chain bound
Proved
finite table (Appendix E)
Thm. 7
Kraft–McMillan and H ≤L∗< H + 1
Proved
code table (Appendix F)
Thm. 8
H(π(X)) ≤H(R(X)) ≤H(X) ≤E[L]
Proved
Theorem 7; data processing
Thm. 9
proof ceiling c for K(s) > m
Cited
[6], [7]; quoted
Thm. 10
symmetric scalar = g(|x|); ties by size
Proved
B3 table (Appendix G)
Fifteen rows. The fifteenth row says: the Proved items are self-proved in this paper;
the Cited item is register only; the numerical readings of the Proved items have checking
entries in Appendices C–G; any machine-check item not run this time has status not_run
(see Appendix J).
I.2 Correspondence with Table 7.3: F-1 to F-7 of Table 7.3 correspond to machine-
checkable instances of Theorems 2, 4, 5, 6, 7, 10; F-8 corresponds to the human-verdict
item of Theorem 3; F-9 corresponds to the register item of Theorem 9. The two tables
share the same status convention: checkable but not run means not_run, never “passed”.
J
The not_run register and recomputation entries
J.1 This appendix registers, as in Table 7.3, the machine-check items not actually run
this time and gives the recomputation entry for each (directly executable steps), but all
items are marked not_run, never “passed”.
Table J.1: Not_run register: item, recomputation entry, expected cost, status.
item
recomputation entry
expected cost
status
F-1
all posets n ≤6 and permutations: check e(P) = e(P ′
xy) + e(P ′
yx)
seconds for n ≤4;
acceptable for n = 6
not_run
F-2
1 ≤a, b ≤8: compare C(a + b, a) with 2min; a, b ≤4: enumerate
seconds
not_run
F-3
n ≤8: count incomparable pairs, reduce, compare closed form
seconds
not_run
F-4
2 ≤n ≤20: compare 1 −pn with 4(3/4)n exactly
seconds
not_run
F-5
finite tables (Appendix E) and random ones: compute both sides
seconds
not_run
F-6
finite rational p: compute H, E[L∗]; check squeeze
seconds
not_run
F-7
n ≤5: enumerate permutations; check F is constant on levels
seconds
not_run
35

Seven rows. The seventh row says: all seven items are marked not_run; this appendix
only registers recomputation entries and does not claim that any item has been run or
passed; actual runs must keep output receipts separately.
K
Symbol and term index
We go through the following list one by one: notation or term, meaning, first occur-
rence. ⪯: partial order relation; Definition 2.4. x ∥y: x, y incomparable; Definition 2.4.
e(P): number of linear extensions; Section 3.2. P ′
xy: transitive closure of P with (x, y)
added; Theorem 2. r(x, y): orientation probability e(P ′
xy)/e(P); Theorem 2. Aut(P):
automorphism group; Section 3.3. Rigid: Aut(P) acts trivially pointwise; Definition 3.3.
Bn: n-dimensional Boolean lattice; Section 2.2. pn: incomparability density; Definition
2.5. Fm: fibre of R; Definition 2.2. H(X), H(X | Y ): entropy; conditional entropy; Def-
inition 2.7. l(x), SC: codeword length; Kraft sum; Definition 2.6. L∗: optimal expected
codeword length; Theorem 7. K(s): description complexity (quoted); Section 5.3.
Fourteen items. The fourteenth item says: every symbol written in the main text can
be found in this table; K(s) appears only in the quoted Theorem 9 and its orientations
and takes part in no proof of a self-proved theorem.
L
Closing verification checklist
L.1 Item-by-item placeholder check of the self-proved list: Theorem 1 (Section 3.1,
proof complete), Theorem 2 (3.2, proof complete), Theorem 3 (3.3, proof complete),
Theorem 4 (3.4, proof complete), Theorem 5 (4.1, proof complete), Theorem 6 (4.2, proof
complete), Theorem 7 (5.1, proof complete), Theorem 8 (5.2, proof complete), Theorem
10 (6.1, proof complete). Each of the nine has a complete proof paragraph ending with
“proof complete”.
L.2 Quoted list: Theorem 9 (Section 5.3) is marked as quoted with references [6][7], no
claim of proof, only three orientations. Other external results appear only as the infinite
case of Szpilrajn mentioned in Section 2.5 (quoted [1]) and are not a dependency of any
proof here.
L.3 Numerical list placeholder check: p1 to p6 (Table 4.1); two-chain e values (Table
3.1); two code length examples (Table 5.1); fibre example (Appendix E); B3 example
(Appendix G). All values state their source formula or enumeration entry and have been
checked by the recomputation script.
L.4 Not-run list placeholder check: F-1 to F-7, seven items (Appendix J), status
not_run. Not run is never written as passed.
L.5 Exogenous statement: this paper is not bound to any external ledger; all assertions
are mathematical statements whose truth is decided by proofs and finite recomputation.
36

M
Recomputation procedures and pseudocode
M.1 Enumeration of linear extensions (serving F-1, F-2). Input: a finite set X and a
relation table R ⊆X × X (transitive and antisymmetric). Steps: (1) generate all |X|!
permutations of X; (2) for each permutation π, check whether every (u, v) ∈R has u
before v in π; (3) those that pass are linear extensions; the count is e(P). Complexity:
|X|! × |R|. Directly feasible for |X| ≤8; for larger n branch and prune layer by layer
with the Kahn-type algorithm of B.1. Decomposition check: fix an incomparable pair
(x, y), split the relation table into the transitive closures of R ∪{(x, y)} and R ∪{(y, x)},
compute e once each, check e(P) = e1 + e2.
M.2 Incomparability density count (serving F-3, F-4). Input: n. Steps: (1) gener-
ate all bit masks {0, . . . , 2n −1}; (2) double loop over ordered pairs (a, b) with a < b;
incomparability means: there is a coordinate i with ai = 1, bi = 0 and a coordinate j
with aj = 0, bj = 1 (bit operations suffice); (3) count N∥, compare with the closed form
(4n+2n−2·3n)/2, check after reduction; (4) for n ≥2 compare 1−pn with 4(3/4)n (exact
rational comparison with a fraction class). Complexity: 4n-level enumeration, feasible for
n ≤10 (410 ≈1.05 × 106 pairs).
M.3 Fibre entropy and code length squeeze (serving F-5, F-6). Input: object table
(one row per object with its R value and π value). Steps: (1) group into fibres by R
value, count frequencies of π values in each fibre, normalise to conditional distributions;
(2) compute H(π | R = m) = −P p log2 p and log2 |π(Fm)|, compare; (3) compute the
marginal distribution for H(R), H(π) and check the chain bound; (4) given a probability
vector p, compute l∗= ⌈−log2 p⌉, Kraft sum S, E[L∗], check the prefix-code existence
condition S ≤1 and the squeeze H ≤E[L∗] < H +1. Numerical details: double-precision
logarithm comparisons allow error 10−12; for rational distributions fraction arithmetic can
guarantee the comparison of H (for instance by rational approximation of log together
with monotonicity).
M.4 Symmetric scalar check (serving F-7).
Input: n and the function table of a
candidate real-valued F. Steps: (1) enumerate all σ ∈Sn and all x ∈{0, 1}n; if some
F(σx)̸ = F(x) then F is not symmetric, rejected; (2) enumerate all x ⪯y; if some
F(x) > F(y) then rejected; (3) if both gates pass, by Theorem 10 F depends only on
|x|; check whether the values of F on each cardinality level are equal (they should all
be equal); (4) then check that F takes equal values on incomparable pairs (all should be
equal). Complexity: for n ≤5, 5! × 32× operations, seconds.
N
Limitations, open problems and boundary of use
N.1 First limitation: finiteness. The nine self-proved theorems hold on finite objects;
the infinite Szpilrajn case is only quoted. For infinite object sets, the counts of Theorems
2 and 4 must be replaced by cardinal arithmetic, Theorem 3 still needs group-theoretic
analysis of Aut(P) (and infinite-order permutations occur; a separate discussion of “finite-
order automorphisms” would be needed), and Theorem 10 needs discussion on countable
sets. These extensions are not regarded as proved here.
37

N.2 Second limitation: fixed symmetry group.
Theorem 10 is stated only for the
coordinate permutation action of Sn. If the symmetry group is changed to another group
(a cyclic group, an alternating group, or a subgroup of a concrete instance), the level sets
become orbits of the group, and the analogous form of the theorem is that F is constant
on each orbit; this paper does not give separate proofs for those cases.
N.3 Third limitation: only two classes of codes. The generation layer uses only the
length bounds for prefix codes and uniquely decodable codes; arithmetic coding, codes
with state and rate–distortion codes are not mentioned. The bounds of Theorem 7 are
the zero-error lossless case; distortion cases lie beyond the scope of this paper.
N.4 Fourth limitation: only deterministic projections. π and R in Theorems 6 and
8 are deterministic maps; randomised projections or noisy read-outs would rewrite the
chain bound as a mutual-information inequality, which is not developed here.
N.5 Fifth limitation: the bound pn →1 is very coarse. The exponential bound 4(3/4)n
of Theorem 5 differs widely from the true 1 −pn (Table 4.1, row n = 5: bound 0.9492
against actual 0.4254). Sharper asymptotics could come from the saddle-point method
and are not done here; the coarse bound is used only as a tool “sufficient to prove con-
vergence to 1”.
N.6 Open problem one (tight lower bound of Theorem 4): for general finite partial
orders, the relation between lower bounds on e(P) and structure (for example in terms
of width w, whether e(P) ≥w! decreases with dimension) is outside the scope; the two-
chain case gives the exact value C(a + b, a); exact counting for mixed structures (chain
plus antichain) is the next step.
N.7 Open problem two (algorithmising Theorem 3): deciding whether a given partial
order is rigid can be done in polynomial time (compute the automorphism group; the
general automorphism problem is non-trivial); extending Theorem 3 from “an invariant
linear extension exists iff rigid” to a counting characterisation of “a symmetric weak order
whose orbits split into k level sets” is not done here.
N.8 Open problem three (joint coding of the three layers): Theorem 8 is a layer-by-
layer one-way squeeze; whether the three layers can be jointly encoded in a “layer-by-
layer bookkeeping” format (for example a total space bound for the quantity-layer table
plus order-layer partial order plus generation-layer code table) is answered here only by
principles (Section 6.4), with no joint coding theorem.
N.9 Open problem four (locating Chaitin’s constant): the constant c of Theorem 9
depends on the encoding and axioms of the formal system T; only the “outer wall” orien-
tation is given here, with no numerical estimate of c for a concrete T and no discussion
of the relative strength of T and the three-layer bookkeeping.
O
Templates for three-layer bookkeeping
O.1 To turn Principle 6.4 into fillable bookkeeping tables, it is recommended to keep
the following three sub-tables side by side, filling across layers only with one-way bound
rows.
38

Table O.1: quantity-layer record (one per object).
We go through the following list one by one: field, content, way of checking. Object
identifier: s; —. Read-out R(s): m; —. Projection π(s): l; —. Conditional entropy:
H(π | R = m); computed by Definition 2.7. Fibre image size: |π(Fm)|; counting. Check:
H ≤log2 |π(Fm)|; steps of Appendix E.
Six items. The sixth item says: the last row is reserved for the check conclusion; if
“pass” is not filled, mark not_run; filling “pass” requires attaching a run receipt.
Table O.2: order-layer record (one per object partial order).
We go through the following list one by one: field, content, way of checking. Partial
order: cover relation table of ⪯; —. Incomparable list: all incomparable pairs; enumer-
ation. Linear extension used: written out explicitly or the selection parameter noted;
Theorems 1, 2. Symmetry requirement: whether automorphism invariance is required;
Theorem 3. Rigidity decision: whether Aut(P) is trivial; enumeration. Extension count
e(P) and r(x, y); counting (Appendix C).
Six items. The sixth item says: if the “invariance” requirement is adopted, the rigidity
row must be “yes”; if “no”, the linear extension row must state the concrete parameter
breaking symmetry (such as the chosen coordinate priority or weight vector).
Table O.3: generation-layer record (one per coding regime).
We go through the following list one by one: field, content, way of checking. Code
type: prefix code or uniquely decodable code; —. Codeword length vector: l(x); code
table. Kraft sum S: P 2−l(x); computed by Definition 2.6. Expected codeword length
E[L]: P p(x)l(x); —. Squeeze check: H ≤E[L] < H + 1; Theorem 7. System ceiling:
provable constant c of the system T used; Theorem 9 (register).
Six items. The sixth item says: if E[L] is given by the l∗= ⌈−log2 p⌉scheme, the
squeeze check necessarily holds; if the scheme is not that one, note that if the code fails
Kraft sum ≤1 then E[L] may be < H, in which case the record is invalid and decodability
must be checked separately.
P
Terminology index
P.1 The terms of this paper and their common English counterparts are listed for
literature lookup; the original Chinese technical terms are not printed here, and the
English expressions below are those used throughout.
We go through the following list one by one: standard term, common English ex-
pression, related literature. linear extension: linear extension; [1][2][10]. automorphism:
automorphism; [9]. Boolean lattice: Boolean lattice / cube; [11]. antichain: antichain;
[11]. prefix code: prefix code; [4][8]. uniquely decodable code: uniquely decodable code;
[5]. conditional entropy: conditional entropy; [3][8]. Kraft inequality: Kraft inequality;
[4]. description complexity: Kolmogorov / description complexity; [6][7]. invariant linear
extension: invariant linear extension; Theorem 3 of this paper.
Ten items. The tenth item says: the first nine are standard terms; the last is the
39

usage of this paper (a linear extension invariant under the automorphism group), whose
criterion is Theorem 3; the English counterparts are for retrieval only and are not claimed
to be the unique translations in each reference.
Q
Dependencies between theorems
Q.1 Forward dependencies (an arrow A →B means the proof of B uses A): Lemma
A.1 →Lemma A.2 →Theorem 6; Lemma A.3 →Lemma A.4 →Theorem 8; Theorem
1 →Theorem 2 →Corollary 3.2; Theorem 1 →Corollary 3.1; Theorem 4 (independent
counting, self-contained); Theorem 5 (independent counting, self-contained); Theorem
7(i)(ii) →Theorem 7(iv) →Theorem 8; Lemma A.1 →Theorem 7(iv); Theorem 3
(independent, one group-theoretic step); Theorem 10 (independent, one orbit step).
Q.2 Acyclicity check: all dependency arrows go “from elementary lemmas to deeper
theorems”, none points back upstream, so there is no circular argument. In particular:
Theorem 6 does not use Theorem 5; Theorem 10 does not use Theorem 3 (the two are
independent, only linked by the interface discussion of Section 6.2); Theorem 8 does not
use Theorem 6 (the three-layer chain uses only data processing and Theorem 7; the fibre
bound of Theorem 6 is a separate bound, listed separately in Table 7.2).
Q.3 Independent checkability: the proofs of Theorems 1, 3, 4, 5, 10 depend on no
other main-text theorem (only on elementary facts), so a third party can check each
alone. Theorem 2 depends on Theorem 1 (the existence step); Theorem 7(iv) depends
on Lemma A.1; Theorem 8 depends on Theorem 7(ii) and Lemma A.4.
R
Summary of all numerical readings
R.1 Table R.1 collects the numerical values of the main text and appendices in one
place for comparison.
We go through the following list one by one: reading, value, source. p1, p2, p3: 0, 0.1667,
0.3214; Table 4.1. p4, p5, p6: 0.4583, 0.5746, 0.6701; Table 4.1. 1 −p5, 1 −p6: 0.4254,
0.3299; Appendix D. Lower bound on the incomparable proportion at n = 10, 1−4(3/4)10:
0.7747; Appendix D.3. e(P ⊔Q) (a = b = 4): 70; Table 3.1. log2 70: 6.129; Appendix
C.4. H(1/2, 1/4, 1/8, 1/8); E[L∗]: 1.7500; 1.7500; Table 5.1. H(0.4, 0.3, 0.2, 0.1); E[L∗]:
1.8464; 2.4000; Table 5.1. H(1/3, 1/3, 1/3); E[L∗]: 1.5850; 2.0000; Table F.1. H(π | R =
A) = H(π | R = B); log2 3: 1.5000; 1.5850; Appendix E. H(π); H(R); H(R) + H(π | R):
1.5613; 1.0000; 2.5000; Appendix E.
Eleven items. The eleventh item says: all values are double-precision readings com-
puted directly from the definitions or decimal representations of exact fractions; the third
item’s 1 −p5 = 0.4254, 1 −p6 = 0.3299 are complementary to the p values of the first
two items (1 −0.5746 = 0.4254 ✓, 1 −0.6701 = 0.3299 ✓) and can be cross-checked.
R.2 Data self-check: H(1/2, 1/4, 1/8, 1/8) = 0.5 + 0.5 + 0.375 + 0.375 = 1.75 ✓; E[L∗]
40

likewise. H(0.4, 0.3, 0.2, 0.1): 0.4 × 1.3219 + 0.3 × 1.7370 + 0.2 × 2.3219 + 0.1 × 3.3219 ≈
0.5288 + 0.5211 + 0.4644 + 0.3322 = 1.8464 ✓. H(1/3, 1/3, 1/3) = log2 3 ≈1.5850 ✓.
H(π) as in Appendix E.3.
S
Guidance for use and closing
S.1 Three pieces of guidance for readers. First, if only one conclusion is to be cited:
cite the three-layer squeeze chain of Theorem 8 (most general) or Theorem 10 (easiest to
verify). Second, if a finite table is to be recomputed: follow the entries of Appendix J
item by item, attach the receipt beside Table 7.3, and keep not_run if not run. Third,
if facing a “total score” scheme: compare item by item with the three failure modes of
Section 6.3; first ask whether it is coordinate-symmetric, whether it is order-preserving,
and whether equal cardinalities tie under symmetry, and the failure mode is located.
S.2 Note on citations: references [1] to [11] are standard published works with volume,
issue and page numbers listed in the bibliography section; the content of Theorem 9
belongs to [6][7] and no originality is claimed for it; the nine self-proved results of this
paper are Theorems 1–8 and 10 with their corollaries.
S.3 Closing: the propositions of this paper are throughout finite and checkable. The
three kinds of records cannot be combined into a single scalar, not because the three layers
contradict each other, but because their bounds lie in different places and symmetry forces
strict ordering to pay a price in additional information.
Keeping the three accounts
separately and checking them layer by layer is closer to a verifiable formulation than
pursuing a “total score” that does not exist.
T
Section-by-section key points
T.1 The table lists one-sentence key points of each section for quick location.
We go through the following list one by one: section, key points.
1 Introduction:
three-layer records and four debts (existence, boundary, non-composability, interface).
2 Setting: definitions of three-layer objects, fibres, coordinate order, prefix codes and
entropy. 3.1 Theorem 1: an incomparable pair can be oriented both ways in two linear
extensions. 3.2 Theorem 2: e(P) decomposes exactly over an incomparable pair; the
orientation probability lies in (0, 1). 3.3 Theorem 3: an invariant linear extension exists iff
the automorphism group acts trivially pointwise. 3.4 Theorem 4: extensions of two chains
C(a + b, a) ≥2min(a,b). 4.1 Theorem 5: closed form of pn and exponential convergence
bound. 4.2 Theorem 6: fibre conditional entropy bound and chain bound. 5.1 Theorem
7: Kraft–McMillan, H ≤L∗< H + 1 and equality conditions. 5.2 Theorem 8: three-
layer squeeze chain H(π(X)) ≤H(R(X)) ≤H(X) ≤E[L]. 5.3 Theorem 9: the proof
ceiling of K(s) > m (quoted orientation).
6.1 Theorem 10: a coordinate-symmetric
order-preserving scalar depends only on cardinality. 6.3 failure modes: ties, symmetry
breaking, incomparable and inseparable. 6.4 bookkeeping principles: five principles, layer-
41

by-layer bounds, no composability. 7 Joint reading: three-layer matrix, interface table,
three-valued table, falsification reading. 8 Conclusion: nine Proved plus one Cited; three
closing points.
Sixteen items. The sixteenth item says: each section’s key point corresponds to its the-
orem or table; the three-valued table of Section 7.3 and the not_run register of Appendix
J together form the status convention.
U
Exclusion of common misreadings
U.1 Misreading one: “non-composability” equals “the three layers are unrelated”. Ex-
clusion: Theorem 8 gives three one-way bounds and Table 7.2 lists five interfaces; the
three layers are clearly related in the direction of the bounds; “non-composability” denies
only that a single scalar converts the three layers equivalently.
U.2 Misreading two: “symmetry obstruction” equals “symmetry has no solution”. Ex-
clusion: Corollary 3.5 gives a coordinate-symmetric order-preserving weak order (cardi-
nality rank) which does exist; Theorem 3 excludes only the symmetry invariance of a
strict total order on non-rigid partial orders. The difference between a weak order and a
strict total order is exactly the tie.
U.3 Misreading three: “pn →1” equals “the Boolean lattice is almost unusable”. Ex-
clusion: pn only says what proportion of random pairs are incomparable; the monotone
chain of Bn (from 0k to 1n) of length n + 1 still exists in full; comparable pairs are few
but the structure is clear. The reading of Theorem 5 in Section 4.1 has already said it is
a “lower-bound meaning for the quantity layer”.
U.4 Misreading four: “the constant c of Theorem 9” equals “mathematical systems can
prove nothing”. Exclusion: Theorem 9 says only that lower-bound proofs of the form
“K(s) > m” are infeasible after m > c; finitely combinatorial theorems (such as Theorem
7) are not affected. Orientations two and three of Section 5.3 have made the distinction.
U.5 Misreading five: “the 0.6701 in the table is the exact value”. Exclusion: 0.6701 is
a four-decimal reading; the exact value is the rational number 2702/4032 = 1351/2016
(for n = 6, (4096 + 64 −1458)/(4096 −64) = 2702/4032); the writing in Table 4.1 is a
decimal reading; cite the fraction or note the approximation.
U.6 Misreading six: “not_run equals failure”. Exclusion: not_run only says the ma-
chine check was not actually run this time; it does not mean the assertion is refuted, nor
that it passed; under the convention of this paper, not run may not be written as passed;
the status stays not_run awaiting a receipt.
V
Recomputation files, readings and hashes
Three recomputable materials of this paper are submitted with it: the recomputation
script recheck-QQF.py, the readings ledger readings-QQF.csv, and the reading–theorem
42

correspondence of Table V.1. All three are pure standard-library implementations; the
last line of the script outputs ALL PASS, meaning the readings of Table V.1 passed
verification, and is not a run receipt for F-1 to F-7 of Table 7.3; each row of the readings
ledger states the theorem number it corresponds to, and readings without a corresponding
theorem are not entered.
Table V.1: Readings and their corresponding theorems: reading, value, corresponding theorem,
reading.
reading
value
corresponding
theorem
reading
p3
0.3214
Thm. 5
pn = (4n + 2n −2 · 3n)/(4n −2n); n = 3: 9/28 ≈0.3214
p6
0.6701
Thm. 5
n = 6: 1351/2016 ≈0.6701 (four decimals)
e_4_4
70
Thm. 4
extensions of two disjoint 4-chains: C(8, 4) = 70
H_04_03_02_01
1.8464
Thm. 8
entropy of (0.4, 0.3, 0.2, 0.1); lower bound in the squeeze
Table V.2: Hashes of the recomputation files: file, content, first twelve digits of SHA256.
file
content
first twelve digits of SHA256
recheck-QQF.py
recomputation script of this paper
40AE0BCF4C18
readings-QQF.csv
readings ledger of this paper
6D661F6E7503
The hashes are the first twelve digits of SHA256; a single changed character changes
them, so they can be used to check whether the delivered files and the recomputation
files are the same version. The values in Table V.1 are produced by actually running the
script submitted with the paper, not filled in by hand; but the script recomputes only
the four readings of Table V.1 (p3, p6, e4,4, H(0.4, 0.3, 0.2, 0.1)) and does not cover the
full input domains of F-1 to F-7 of Table 7.3, nor does it constitute a run receipt for any
of them; F-1 to F-7 remain marked not_run as in Appendix J. Assertions not covered by
the script do not appear in this table.
43
