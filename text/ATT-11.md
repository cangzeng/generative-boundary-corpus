Generative Boundary K - The 2-Boundary Defect of
Finite Partial Orders - Mod-2 Rank Inequalities, a
Decomposition Calculus and the Crown Threshold
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 23, 2026
Abstract
This paper writes the strict order relation of a finite partial order as a strict order
matrix over the two-element field, defines its rank r(P) and its nullity d(P) = n −
r(P), and calls d(P) the 2-boundary defect. Six main results are given around this
invariant. First, the boundary–width inequality d(P) ≥w(P) is proved: the rank of
the strict order matrix is at most n −w(P), where w(P) is the width of the partial
order, the proof running through a bipartite maximum matching, König’s theorem
and Dilworth’s chain decomposition. Second, an exact decomposition calculus is
established: rank and defect add under disjoint union; they add one and lose one
respectively under ordinal sum; adding a global maximum or minimum raises the
rank by one and leaves the defect unchanged; duality leaves the rank unchanged.
Third, low-rank rigidity is proved: defect one holds iff the partial order is a chain,
defect n holds iff it is an antichain, and rank one forces the partial order to be a
complete bipartite ordinal sum of antichains plus isolated points. Fourth, for series-
parallel partial orders a complete evaluation formula is proved: the rank equals
the number of series nodes of the series-parallel expression, the defect equals one
plus the number of parallel nodes, and the structural condition for defect equal
to width is that every series node has at least one subtree of width one. Fifth,
crown families Pm are constructed and their rank is proved to be m (m even) or
m −1 (m odd), giving infinitely many partial orders with no visible twins and
with defect strictly greater than width; the case m = 3 is the smallest example
on six elements. Sixth, all 4473 labelled partial orders with n ≤5 are completely
enumerated: 266 positive-defect examples are read off and all contain visible twins,
the double-twin-free positive-defect examples with n ≤5 number zero, which shows
that six elements is the exact boundary at which the double-twin-free threshold
holds. All finite readings are generated example by example by a single script, with
code and complete lists in Appendices A to F.
Keywords: finite partial order; strict order matrix; rank over F2; width; decom-
position calculus; crown family; series-parallel partial order
1

1
Introduction
1.1
What this paper owes the reader
Texts titled “generation and boundary” easily stay at the level of metaphor: extreme
structures are called boundaries and decompositions are called generation, yet no math-
ematical object can be checked line by line. This paper does one thing only: it fixes the
boundary as a finite linear-algebraic invariant, then answers what the invariant implies,
how it changes under generating operations, on which structures it attains extremes, and
where the boundary of its finite readings lies. The concrete object is the strict order ma-
trix ZP of a finite partial order P: rows and columns are both indexed by the elements of
P, ZP takes values in the two-element field F2, and the (x, y) entry equals one iff x <P y.
This matrix links “generation” and “boundary”: the transitive closure of the relation gives
the support shape of the matrix, while linear dependence of rows over F2 gives an invisible
parity boundary. Let r(P) be the rank of ZP over F2 and d(P) = n −r(P) its nullity;
d(P) is called the 2-boundary defect of P.
Mod 2 is chosen rather than the reals for two reasons. First, the mod-2 rank depends
only on the support shape of the partial order, not on numerical weights, and every
decision is integer XOR elimination, checkable example by example by a finite program.
Second, the mod-2 rank can drop where the real rank does not: for the complete bipartite
partial order A2 ⊕A2 on four elements the strict order matrix has rank one over both
the reals and F2, while its nullity is three, its width is two, and the excess of defect over
width is one; for the crown family P3 on six elements the three rows are pairwise different
on three columns, the real rank is three while the mod-2 rank drops to two, giving the
first family of examples with no repeated nonzero rows or columns and still defect strictly
greater than width. Such parity boundaries are the main thread of this paper.
This paper owes the reader three debts. The first is the proof debt: the boundary–
width inequality, the decomposition calculus, the low-rank rigidity, the series-parallel
evaluation and the crown rank formula all receive complete proofs; finite enumeration
is never used as a universal proof. The second is the reading debt: all 4473 labelled
partial orders with n ≤5 are enumerated by one script, and every group count, every
positive-defect example and every rank-one example can be traced back to the code of
Appendix A and the lists of Appendices B and C. The third is the boundary debt: which
conclusions are universal theorems, which are only finite readings for n ≤5, and which
phenomena first appear at six elements are marked separately in the text and appendices.
1.2
Main results and order of contributions
The paper unfolds as invariant, inequality, calculus, structure, finite boundary. Section
2 defines ZP, r(P), d(P) and the excess δ(P) = d(P) −w(P), and proves Theorem 2.3:
for every finite partial order on n elements, d(P) ≥w(P), equivalently r(P) ≤n −w(P).
The proof strings together the fact that the term rank of the strict order matrix equals the
maximum matching size of its bipartite graph and Dilworth’s theorem that the minimum
number of chains in a chain decomposition equals the width; both external anchors are
given exact sources, their proofs are not repeated here, but the matching-to-chain-cover
2

correspondence is written out.
Section 3 gives the decomposition calculus:
exact changes of r and d under six
operations—disjoint union, ordinal sum, adding a global maximum, adding a global min-
imum, adding an isolated point and taking the dual—from which the low-rank rigidity
Theorem 3.2 and the complete rank-one classification Theorem 3.3 follow.
Section 4
iterates the decomposition calculus to series-parallel partial orders: for any expression
built from a single point by disjoint union and ordinal sum, Theorem 4.2 gives r equal to
the number of ordinal-sum nodes and d equal to one plus the number of disjoint-union
nodes; Theorem 4.3 gives a recursive necessary and sufficient condition for defect equal
to width. Section 5 constructs the 2m-element crown family Pm and proves Theorem 5.2
by computing the kernel of the matrix Jm + Im over F2, giving an infinite double-twin-
free positive-defect family for odd m. Section 6 gives complete enumeration readings for
n ≤5 and the threshold Theorem 6.1: the 266 positive-defect examples with n ≤5 all
contain visible twins, and there is no double-twin-free positive-defect example at all; the
crown P3 on six elements exactly fills this gap.
Relations to the listed references must be stated. Dilworth [1] and König [2] are the two
classical supports of Theorem 2.3; Ryser [4] and Lovász–Plummer [3] treat term rank and
matching systematically; Stanley [5] treats partial orders, strict order matrices and chain
counting systematically; Brightwell–Winkler [6] show that counting linear extensions in
general is #P-complete, which does not conflict with this paper studying only one mod-2
linear invariant. For the decomposition background of series-parallel partial orders see
Möhring [8] and McConnell–Spinrad [9]; for the rank of incidence matrices mod p see
Wilson [10]. Within the literature available for checking, treating the mod-2 nullity of
the strict order matrix as a boundary defect, giving the decomposition calculus above,
the series-parallel equality criterion and the crown parity threshold, has not been seen
stated as a group; this paper does not turn a judgement within that search range into a
cross-domain closure, nor does it claim to cover unsearched literature.
1.3
Notation and conventions
Unless stated otherwise, P denotes a finite partial order on n elements, and the strict
relation is written x <P y; an antichain of a partial order is a subset whose elements are
pairwise incomparable, and the width w(P) is the maximum antichain size. Am denotes
the m-element antichain, Cm the m-element chain, C0 the empty partial order; disjoint
union is written ⊔, ordinal sum ⊕, and P ⊕Q means every element of P is less than every
element of Q with the original orders kept inside each. Global maximum and global min-
imum mean the greatest and least elements of the partial order, not to be confused with
maximal and minimal elements. The two-element field is written F2; dimensions, ranks
and nullities of matrices are computed over this field. For an n-element partial order, ZP
is an n×n matrix whose rows and columns are indexed by any linear extension; the same
index order is used for rows and columns, and re-indexing simultaneously permutes rows
and columns, leaving rank and nullity unchanged.
In this paper “visible twins” means two kinds of local repetition: two distinct non-
maximal elements have the same nonzero strict upper set, or two distinct non-minimal
elements have the same nonzero strict lower set. Zero rows or zero columns belong to
3

maximal and minimal elements respectively and are not counted as visible twins. This
definition is used only for the finite readings and comparisons of Sections 5 and 6 and
does not enter the hypotheses of the first four universal theorems.
2
The strict order matrix and the 2-boundary defect
2.1
Definitions and elementary properties
Definition 2.1 (Strict order matrix and 2-boundary defect). Let P be a finite partial
order on n elements. Define ZP as the n × n matrix over F2 whose (x, y) entry is 1 iff
x <P y and 0 otherwise. Write r(P) = rankF2(ZP), d(P) = n−r(P), δ(P) = d(P)−w(P).
r(P) is called the mod-2 strict order rank of P, d(P) the 2-boundary defect, and δ(P) the
excess.
Lemma 2.1 (Elementary invariances). For any finite partial order P on n elements the
following hold. (i) Each maximal element of P corresponds to a zero row of ZP and each
minimal element to a zero column; hence a non-chain partial order has at least one zero
row and one zero column. (ii) For the dual P op, ZP op equals the transpose of ZP, so
r(P op) = r(P), d(P op) = d(P) and w(P op) = w(P). (iii) Numbering P by any linear
extension makes ZP strictly upper triangular; hence r(P) ≤n −1 (n ≥1) and d(P) ≥1.
(iv) The rank of ZP is zero (that is, ZP is the zero matrix) iff P is an antichain; then
r(P) = 0, d(P) = n.
For n ≥1, ZP is strictly upper triangular under any linear
extension, hence never invertible.
[proved]
What the label preserves. the branch that holds under the hypotheses of this subsection
(2.1 definitions and elementary properties); dropping the hypotheses it is not an uncon-
ditional conclusion. How it is misread. reading it as an unconditional conclusion after
dropping the hypotheses.
Proof. (i) If x is maximal, no y satisfies x <P y, so row x is zero; if x is minimal, no y
satisfies y <P x, so column x is zero. The linear extension of a non-chain partial order
contains both a maximal and a minimal element, and a non-chain has more than one
element, so at least one of each exists.
(ii) x <P y is equivalent to y <P op x, and the (x, y) entry of the transpose equals
the (y, x) entry of ZP; transposition preserves rank, and width does not change under
reversing the direction.
(iii) A linear extension gives each element a position; if x <P y then the position of x
is less than that of y, so all nonzero entries lie strictly above the diagonal; the last row
of a strictly upper triangular matrix is zero, so the rank is at most n −1.
(iv) If P is an antichain, ZP is zero, rank zero, nullity n. Conversely if r(P) = 0 then
every row of ZP is zero; in particular no nonzero relation x <P y exists, so P has no
strict relation and is an antichain. Also ZP is strictly upper triangular under any linear
extension, so det ZP = 0 for n ≥1 and ZP is not invertible.
4

Part (iii) of Lemma 2.1 shows that the defect is at least one, consistent with “defect
one iff chain” of Theorem 3.2 in Section 3: the strict order matrix of a chain is the all-one
matrix above the main diagonal, with rank exactly n −1.
Definition 2.2 (Parity boundary vector). A vector x ∈FP
2 is called a parity boundary
vector of P if P
q>p x(q) = 0 (summation in F2) for every p ∈P. All parity boundary
vectors form the vector space K(P) = ker ZP, whose dimension equals d(P).
With the column-vector convention, the p-th component of ZPx is exactly the sum of
x(q) over strict upper elements q, so K(P) = ker ZP follows directly from the definition;
d(P) is the maximum number of independent parity boundary vectors. In the elimination
program of Appendix A this interpretation is immediate: each free variable produces one
independent parity boundary vector.
2.2
The boundary–width inequality
Theorem 2.3 (Boundary–width inequality). Let P be a finite partial order on n elements
with width w(P). Then
r(P) ≤n −w(P),
equivalently d(P) ≥w(P).
[proved]
What the label preserves.
the branch that holds under the hypotheses of Subsection
2.2 (boundary–width inequality); dropping the hypotheses it is not an unconditional
conclusion. How it is misread. reading it as an unconditional conclusion after dropping
the hypotheses.
Proof. First construct the bipartite graph GP: the left part L and the right part R
each take a copy of P, and xL is joined to yR iff x <P y. Let ν(GP) be the maximum
matching size of GP and τ(GP) the minimum vertex cover size. By König’s theorem [2]
(matching–cover theorem for bipartite graphs; see also [3], Chapter 1, and [4], Chapter
7), ν(GP) = τ(GP).
First, ν(GP) = n −w(P). On one hand, let M be any matching of GP of size m.
View each element x ∈P as a vertex of the directed acyclic graph DP and each matching
edge xLyR as a directed edge x →y; since each vertex appears in at most one edge
of the matching, the resulting subgraph has in-degree and out-degree at most one at
every vertex, and since x <P y contains no cycle, it is a union of vertex-disjoint paths
and isolated vertices (viewed as paths of length zero). The number of paths is n −m;
adjacent vertices on each path satisfy x <P y, so by transitivity each whole path is a
chain. Hence P is partitioned into n−m chains. By Dilworth’s theorem [1], the minimum
number of chains in a chain partition equals the width w(P), so n −m ≥w(P), that
is m ≤n −w(P), hence ν(GP) ≤n −w(P).
On the other hand, take a minimum
chain partition C1, . . . , Cw of P with w = w(P).
In each chain list the elements in
order c1 <P c2 < · · · <P cl and match consecutive ci with ci+1 by the matching edge
(ci)L(ci+1)R. Different chains are vertex-disjoint, each chain contributes l −1 edges, total
5

P(li −1) = n −w; these edges share no left or right endpoints, forming a matching of
size n −w. Hence ν(GP) ≥n −w. Combining both directions, ν(GP) = n −w(P).
Second, rankF2(ZP) ≤ν(GP). Let ZP have rank r; then there is an r×r nonzero minor.
Expanding the determinant over F2, a nonzero determinant contains at least one nonzero
product term, corresponding to r nonzero matrix entries in r different rows and r different
columns; a nonzero determinant also forces at least one permutation term to have product
one, so these r positions are pairwise in different rows and columns and are all nonzero
entries of ZP, that is a matching of size r in GP. Hence r ≤ν(GP). (Equivalently, the
term rank of a matrix equals the maximum matching size of its nonzero-support bipartite
graph, and the rank over any field does not exceed the term rank; see [4], Chapter 5, and
[3], Chapter 8.)
Combining the two steps: r(P) = rankF2(ZP) ≤ν(GP) = n −w(P), and rearranging
gives d(P) = n −r(P) ≥w(P).
The proof of Theorem 2.3 is carried out entirely at the universal level and does not
depend on the enumeration below. When the equality d(P) = w(P) holds is a structural
question for later: by Lemma 2.1(iv), antichains satisfy d = n = w; chains satisfy
d = 1 = w; the four-element K2,2 = A2 ⊕A2 satisfies n = 4, w = 2, r = 1, d = 3, excess
δ = 1, the first small example of strict inequality. The lower bound d ≥w of Theorem
2.3 is sharp: every n-element chain attains equality, and every n-element antichain also
attains equality.
2.3
Two direct corollaries and a warning
Corollary 2.4 (Strict upper bound and defect lower bounds). For a nonempty finite
partial order on n elements, 1 ≤d(P) ≤n and r(P) ≤n −1. If P is not an antichain
then d(P) ≤n −1; if P is not a chain then d(P) ≥2; if P is neither a chain nor an
antichain then 1 < w(P) < n, 2 ≤d(P) ≤n −1 and r(P) ≥1.
[proved]
What the label preserves. the branch that holds under the hypotheses of Subsection 2.3
(two direct corollaries and a warning); dropping the hypotheses it is not an unconditional
conclusion. How it is misread. reading it as an unconditional conclusion after dropping
the hypotheses.
Proof. d(P) ≥1 comes from Lemma 2.1(iii), and d(P) ≤n is clear. If P is not an
antichain then ZP is not the zero matrix and r(P) ≥1, so d(P) = n −r(P) ≤n −1. If
P is not a chain then w(P) ≥2, and Theorem 2.3 gives d(P) ≥w(P) ≥2. The last item
combines the previous items with 1 < w(P) < n directly.
Warning: Theorem 2.3 gives only a lower bound by width and does not claim that d(P)
is uniquely determined by w(P). In Table 6.1, the labelled partial orders with n = 5,
w = 2 split into two classes, r = 2 (d = 3) with 210 examples and r = 3 (d = 2) with
2040 examples, showing that under one width the mod-2 rank can be distributed over
two values. Reading d(P) as a function of width, or reading δ(P) = 0 as “holding for all
partial orders”, conflicts with these readings.
6

3
Decomposition calculus and low-rank classification
3.1
The exact decomposition calculus
Theorem 3.1 (Decomposition calculus for the 2-boundary defect). Let P be a nonempty
partial order on p elements and Q a nonempty partial order on q elements; r, d denote
the mod-2 rank and nullity of the corresponding strict order matrices. Then the following
hold. (a) Single point: if p = 1 then r(P) = 0, d(P) = 1. (b) Disjoint union: r(P ⊔Q) =
r(P) + r(Q), d(P ⊔Q) = d(P) + d(Q). (c) Ordinal sum: r(P ⊕Q) = r(P) + r(Q) + 1,
d(P ⊕Q) = d(P) + d(Q) −1. (d) Adding a global maximum: add a new element t above
every element of P, obtaining P +t; then r(P +t) = r(P) + 1, d(P +t) = d(P). Adding
a global minimum is the same: r(P−s) = r(P) + 1, d(P−s) = d(P). (e) Isolated point:
adding a new element incomparable with all elements gives P ⊔A1, with r unchanged and
d increased by one; this is a special case of (b). Duality leaves r and d unchanged, see
Lemma 2.1(ii).
[proved]
What the label preserves. the branch that holds under the hypotheses of Subsection 3.1
(the exact decomposition calculus); dropping the hypotheses it is not an unconditional
conclusion. How it is misread. reading it as an unconditional conclusion after dropping
the hypotheses.
Proof. (a) The one-point partial order has no strict relation; ZP is the 1 × 1 zero matrix,
rank zero, nullity one.
(b) Ordering elements of P first and of Q afterwards, strict relations occur only inside
the two blocks, so ZP⊔Q is the block diagonal matrix diag(ZP, ZQ). The rank of a block
diagonal matrix is the sum of the block ranks, so r = r(P) + r(Q); adding the element
counts gives d = (p + q) −r = d(P) + d(Q).
(c) Ordering P first and Q afterwards, ZP⊕Q is the block matrix
ZP⊕Q =
 
ZP
Jp×q
0
ZQ
!
,
where the upper-right block Jp×q is all ones because every element of P is less than every
element of Q, and the lower-left block is zero because no element of Q is less than an
element of P. Write A = ZP, B = ZQ. Consider the kernel equation
ZP⊕Q
 
x
y
!
=
 
Ax + s(y)1p
By
!
= 0,
where x ∈Fp
2, y ∈Fq
2, s(y) = Pq
j=1 yj and 1p is the all-one column vector of length p;
here Jp×qy = s(y)1p was used. The equation is equivalent to By = 0 and Ax = s(y)1p.
First, 1p does not lie in the column space of A. The row corresponding to any maximal
element m of P is zero in A; if 1p = Az then the m-th component gives 1 = 0, a
contradiction.
Similarly 1q does not lie in the row space of B, because the column
7

corresponding to any minimal element of Q is zero in B. Since the orthogonal complement
of the row space is the kernel, 1q not in the row space of B holds iff there is y0 ∈ker B
with 1q ·y0 = s(y0) = 1; hence the linear functional s is not identically zero on ker B, and
dim(ker B ∩ker s) = d(Q) −1.
Return to the kernel equation. If s(y) = 1 then Ax = 1p is required, contradicting
1p /∈Col(A); so there is no solution. Hence the kernel consists of all pairs (x, y) with
y ∈ker B ∩ker s and x ∈ker A: for each such y we have s(y) = 0, the equation reduces
to Ax = 0, x has d(P) free components, y has d(Q) −1 free components, and the two
parts do not couple. Therefore
dim ker ZP⊕Q = d(P) + (d(Q) −1) = d(P) + d(Q) −1,
and r(P ⊕Q) = p + q −dim ker = (p −d(P)) + (q −d(Q)) + 1 = r(P) + r(Q) + 1.
(d) After adding a global maximum t, ordering elements of P first and t last, ZP +t is
the (p + 1) × (p + 1) block matrix
ZP +t =
 
ZP
1p
0
0
!
.
The kernel equation gives Ax + t1p = 0 and 0 = 0. If t = 0 then x ∈ker A with d(P)
free components; if t = 1 then Ax = 1p is required, which has no solution by 1p /∈Col(A)
proved above. Hence the kernel dimension is d(P); the element count is one larger and
the nullity unchanged, so r(P +t) = (p + 1) −d(P) = r(P) + 1. The global minimum case
follows from duality (e) and Lemma 2.1(ii), or by repeating the same argument on the
transposed matrix. (e) An isolated point adds an all-zero row and column to the matrix;
the rank is unchanged, the element count increases by one, so the nullity increases by
one.
The kernel-dimension computation in Theorem 3.1 also gives an operational structural
explanation: the ordinal sum lowers the defect by one because the new all-one upper-
right block forces the kernel spaces of both sides to meet on the hyperplane “parity sum
zero”; the disjoint union makes the two kernel spaces a direct sum. This minus-one and
plus-one accumulate along the whole tree of a series-parallel partial order, giving the
node-counting formula of Section 4.
8

disjoint union P ⊔Q
ZP
0
0
ZQ
r = rP + rQ
d = dP + dQ
ordinal sum P ⊕Q
ZP
Jp×q
0
ZQ
r = rP + rQ + 1
d = dP + dQ −1
add global maximum t
ZP
1p
0
0
r = rP + 1
d = dP
Figure 3.1: The decomposition calculus of Theorem 3.1 in block form. Left: disjoint union
gives a block diagonal matrix. Middle: ordinal sum adds the all-one block Jp×q, which forces
the kernel vectors of the two sides to satisfy the parity constraint s(y) = 0, so the defect drops
by one. Right: a global maximum adds the all-one column 1p, which is not in the column
space of ZP (a maximal element gives a zero row), so the rank rises by one while the defect is
unchanged.
3.2
Rigidity at defect one and defect n
Theorem 3.2 (Low-rank and full-defect rigidity). Let P be a nonempty finite partial
order on n elements. Then: (i) d(P) = 1 iff P is a chain; (ii) d(P) = n iff P is an
antichain; (iii) r(P) = n −1 iff P is a chain, and r(P) = 0 iff P is an antichain.
[proved]
What the label preserves. the two-way equivalence stated in “low-rank and full-defect
rigidity”: both directions hold on the given class; dropping either direction leaves only
a one-sided implication. How it is misread.
using one direction alone as a sufficient
condition.
Proof. (i) If P is a chain, numbering along the chain makes ZP the n×n matrix that is all
one above the main diagonal and zero elsewhere; column-by-column elimination shows its
rank is n−1 (the pivot of column i lies in row i−1, i = 2, . . . , n), so d = n−(n−1) = 1.
Conversely let d(P) = 1. By Theorem 2.3, w(P) ≤d(P) = 1, and the width is at least
one for n ≥1, so w(P) = 1. In a finite partial order of width one any two elements are
comparable (otherwise a two-element antichain would give width at least two); a total
order is a chain, so P is a chain.
(ii) If P is an antichain, ZP is zero, r = 0, d = n. Conversely let d(P) = n; then
r(P) = 0 and ZP is zero; if some x <P y existed, the (x, y) entry would be one and the
rank at least one, a contradiction. So there is no strict relation and P is an antichain.
(iii) r = n −1 is equivalent to d = 1, which follows from (i); r = 0 is equivalent to
d = n, which follows from (ii).
The value of Theorem 3.2 is that it pins down both extreme defects completely: defect
one is not merely “small”, it can only be attained by chains; defect n is not merely “large”,
it can only be attained by antichains. Defects strictly between the two correspond to
partial orders that are neither chains nor antichains; the enumeration tables of Section 6
give all ways these intermediate values occur for n ≤5.
9

3.3
The complete rank-one classification
Theorem 3.3 (Rank-one classification). Let P be a finite partial order on n elements.
Then r(P) = 1 iff there are integers a ≥1, b ≥1, c ≥0 and an isomorphism
P ∼= (Aa ⊕Ab) ⊔Ac,
where Aa and Ab are antichains, Aa ⊕Ab is the complete bipartite partial order in which
a minimal elements all lie below b maximal elements, and Ac is a set of c isolated points
(c may be zero). In that case n = a + b + c, w(P) = c + max(a, b), d(P) = n −1.
[proved]
What the label preserves.
the two-way equivalence stated in “rank-one classification”:
both directions hold on the given class; dropping either direction leaves only a one-sided
implication. How it is misread. using one direction alone as a sufficient condition.
Proof. Sufficiency: for a partial order of the form above, ordering in the blocks Aa, Ab, Ac,
the nonzero part of the strict order matrix is only the all-one a × b block in the lower-
left (or upper-right, depending on the numbering direction); the rows of this block are
pairwise equal and the columns pairwise equal, so the rank of the whole matrix is one,
because the block is nonzero and all rows lie in a one-dimensional row space. The nullity
is n −1.
Necessity: let r(P) = 1. The row space of ZP is one-dimensional, so all nonzero rows
are equal to each other; call this unique nonzero row v ∈Fn
2, let S = {y : vy = 1}, and
let U = {x ∈P : row x is nonzero}. Then U is nonempty (else the rank is zero) and S is
nonempty (v is nonzero), and for x ∈U and any y ∈P, x <P y iff y ∈S.
First, U ∩S = ∅. If x ∈U ∩S then row x equals v and the x-th component of v is
one (since x ∈S), which says the (x, x) entry of ZP is one, that is x <P x, contradicting
irreflexivity of the strict order. So U ∩S = ∅; in particular any two elements of U are
incomparable: if x, x′ ∈U and x <P x′ then x′ ∈S, contradicting U ∩S = ∅. Hence U
is an antichain.
Next, S contains no strict relation and the rows corresponding to elements of S are
zero. Take any y ∈S; if some z ∈P satisfies y <P z, then the (y, z) entry of row y is
one, row y is nonzero, so row y equals v. But y ∈S gives that the y-th component of v
is one, so the (y, y) entry of row y is one, that is y <P y, a contradiction. Hence y has
no strict upper element, row y is zero, and S contains no strict relation (if y <P y′ then
y would have a strict upper element). So S is also an antichain.
Next, every element of U is less than every element of S. Let x ∈U, y ∈S. Since row
x equals v and the y-th component of v is one, x <P y. So all of U lies below all of S.
Finally, all remaining elements are isolated points. Let z /∈U ∪S. Row z is zero (else
z ∈U). If some w ∈P satisfies w <P z, then row w has a one in column z, so w ∈U;
row w equals v whose support is S, so z ∈S, contradicting z /∈U ∪S. If some w satisfies
z <P w, then z has a strict upper element, row z is nonzero, contradicting z /∈U. Hence
z has no strict relation with any element and is isolated. Combining: let a = |U| ≥1,
b = |S| ≥1, c = |P \ (U ∪S)| ≥0; the relations are exactly that all of U is less than all
of S, with no further relations, so P is isomorphic to (Aa ⊕Ab) ⊔Ac.
10

Width and defect: in (Aa ⊕Ab) ⊔Ac, the isolated points of Ac are incomparable with
all elements of U ∪S, so a maximum antichain can take all c isolated points plus the
wider side among U and S, giving c + max(a, b); U and S are fully comparable, so an
antichain cannot take nonempty parts of both sides, and on the isolated side no larger
combination with elements of U ∪S is possible. Hence w(P) = c+max(a, b). The nullity
is n −r = n −1.
The rank-one classification gives a useful check table: for n = 4, a = b = 1, c = 2 gives
12 labelled partial orders (first choose two positions for the two-point chain, C(4, 2) = 6
ways; then choose which is below, 2 ways; so 6×2 = 12). a = b = 2, c = 0 gives 6 labelled
partial orders (K2,2 type, choose the two lower points, C(4, 2) = 6). The exact counts
come from the enumeration: for n = 4 there are 50 rank-one labelled partial orders in
total, for n = 5 there are 180, all isomorphic to the form above; the program verified the
shape test and the rank-two decision example by example with zero mismatch.
4
Complete evaluation of series-parallel partial orders
4.1
Expressions and nodes
Definition 4.1 (Series-parallel expression). A series-parallel expression is a finite rooted
binary tree satisfying the following rules: a leaf is labelled by the one-point partial order;
an internal node is labelled by one of ⊔or ⊕, its two subexpressions represent partial
orders P and Q respectively, and the node represents P ⊔Q or P ⊕Q. A partial order
represented by an expression is called series-parallel. A ⊔node is called a parallel node,
an ⊕node a series node. The number of leaves equals the number n of elements; the tree
has n −1 internal nodes.
The same series-parallel partial order can have several expressions, differing by asso-
ciativity (and by commutativity, but this paper fixes the expression form and does not
count commutativity as a separate node). Theorem 4.2 below gives the node count of
r and d for any fixed expression; since r, d are intrinsic invariants of the partial order
itself, two expressions representing the same partial order must give equal counts, which
automatically yields representation independence of the node counts, with no separate
proof of uniqueness of the decomposition tree needed.
4.2
Node formulas for rank and defect
Theorem 4.2 (Complete series-parallel evaluation). Let the expression E represent a
series-parallel partial order P on n elements, with s series nodes and p parallel nodes
(s + p = n −1). Then
r(P) = s,
d(P) = p + 1,
δ(P) = p + 1 −w(P).
[proved]
11

What the label preserves. the branch that holds under the hypotheses of Subsection 4.2
(node formulas for rank and defect); dropping the hypotheses it is not an unconditional
conclusion. How it is misread. reading it as an unconditional conclusion after dropping
the hypotheses.
Proof. Structural induction on the node count of E. Leaf: n = 1, s = p = 0, r(P) = 0 =
s, d(P) = 1 = p + 1, valid.
Let E = E1⊕E2 be a series node, Ei representing a partial order Pi on ni elements with
si series nodes and pi parallel nodes, n1 +n2 = n. By induction r(Pi) = si, d(Pi) = pi +1.
By Theorem 3.1(c),
r(P) = r(P1) + r(P2) + 1 = (s1 + s2) + 1,
d(P) = d(P1) + d(P2) −1 = (p1 + 1) + (p2 + 1) −1 = p1 + p2 + 1.
Since E has s = s1 + s2 + 1 series nodes and p = p1 + p2 parallel nodes, r = s and
d = p + 1.
Let E = E1 ⊔E2 be a parallel node, the induction hypothesis as above. By Theorem
3.1(b),
r(P) = r(P1) + r(P2) = s1 + s2 = s,
d(P) = d(P1) + d(P2) = (p1 + 1) + (p2 + 1) = p1 + p2 + 2 = p + 1,
because here E has p = p1 + p2 + 1 parallel nodes and s = s1 + s2 series nodes. Joining
the two cases proves the formula.
The third formula follows directly from δ = d −w. The theorem turns the mod-2
rank, a quantity that seems to need Gaussian elimination, completely into a node count
of the series-parallel expression; conversely it shows that the defect of a series-parallel
partial order is at least one and is determined by the number of parallel nodes alone. In
particular, the expression of a chain has only series nodes, p = 0, d = 1; the expression
of an antichain has only parallel nodes, s = 0, d = n.
4.3
A recursive criterion for defect equal to width
Theorem 4.3 (Series-parallel equality structure). Let E be an expression representing
a series-parallel partial order P. Define recursively the property (G) as follows: (G0) a
leaf satisfies (G); (G⊔) a parallel node satisfies (G) iff both subtrees satisfy (G); (G⊕) a
series node satisfies (G) iff both subtrees satisfy (G) and at least one of the two subtrees
has width one. Then P satisfies δ(P) = 0 iff the root of E satisfies (G). In other words,
δ(P) = 0 iff for every series node of the expression at least one of its two subtrees is a
chain, and this condition is transmitted recursively to all subtrees.
[proved]
What the label preserves. the branch that holds under the hypotheses of Subsection 4.3
(the recursive criterion for defect equal to width); dropping the hypotheses it is not an
unconditional conclusion. How it is misread. reading it as an unconditional conclusion
after dropping the hypotheses.
12

Proof. Structural induction on E, using at the same time the width formulas under the
two operations: w(P ⊔Q) = w(P) + w(Q), w(P ⊕Q) = max(w(P), w(Q)). The former
holds because an antichain of a disjoint union can take the union of antichains from both
sides; the latter because in an ordinal sum any element from one side is comparable with
any element from the other, so an antichain lies wholly on one side.
Parallel node: by Theorem 3.1(b) and the definition of δ,
δ(P ⊔Q) = d(P ⊔Q) −w(P ⊔Q) = d(P) + d(Q) −w(P) −w(Q) = δ(P) + δ(Q).
By Theorem 2.3, δ(P), δ(Q) are both nonnegative, so δ(P ⊔Q) = 0 iff δ(P) = δ(Q) = 0,
which by induction holds iff both subtrees satisfy (G).
Series node: by Theorem 3.1(c),
δ(P ⊕Q) = d(P) + d(Q) −1 −max(w(P), w(Q)).
Assume w.l.o.g. w(P) ≥w(Q); then
δ(P ⊕Q) = d(P)+d(Q)−1−w(P) = δ(P)+[w(Q)+δ(Q)]−1 = δ(P)+δ(Q)+w(Q)−1.
(If w(Q) ≥w(P) then symmetrically δ = δ(P) + δ(Q) + w(P) −1.) Since δ(P), δ(Q) ≥0
and w(P), w(Q) ≥1, this equals zero iff δ(P) = 0, δ(Q) = 0 and w(Q) = 1. By induction
this is equivalent to both subtrees satisfying (G) and the narrower side having width one;
and “min(w(P), w(Q)) = 1” is equivalent to “at least one subtree has width one”.
Corollary 4.4 (Gap between defect and width for series-parallel orders). For any series-
parallel partial order P, δ(P) = p + 1 −w(P) ≥0. If every series node of the expression
E has a chain on one side, then δ(P) = 0; if there is a series node both of whose sides
have width at least two, then δ(P) ≥1, and δ(P) is at least the result of accumulating
min(w1, w2) −1 over these nodes along the expression.
[proved]
What the label preserves.
existence of the stated object under the given hypotheses;
existence by itself contains neither constructibility nor uniqueness. How it is misread.
reading it as explicitly constructible, computable or unique.
Proof. The first formula merges Theorem 4.2 and Theorem 2.3; the second is Theorem
4.3. The third follows by expanding the formulas for the two operations node by node:
every series node with both sides of width at least two contributes min(w1, w2) −1 ≥1,
and the δ of parallel nodes add without cancellation.
Example 4.4 (Readings of several basic series-parallel partial orders). Chain Cn: the
expression has only series nodes, p = 0, d = 1, w = 1, δ = 0. Antichain An: only parallel
nodes, p = n −1, d = n, w = n, δ = 0. V-shaped partial order A2 ⊕A1: the expression
has one series node, left subtree width two, right subtree width one, d = 2 + 1 −1 = 2,
w = 2, δ = 0. Complete bipartite K2,2 = A2⊕A2: both sides of the series node have width
two, d = 2 + 2 −1 = 3, w = 2, δ = 1, the smallest series-parallel example of positive
excess. More generally Aa ⊕Ab has r = 1, d = a+b−1, w = max(a, b), δ = min(a, b)−1,
consistent with the rank-one classification of Theorem 3.3.
13

5
The crown family Pm and double-twin-free positive defect
5.1
Definition and width of the crown family
Definition 5.1 (Crown family Pm). For an integer m ≥2, define the 2m-element partial
order Pm as follows: the underlying set is U ∪V with U = {u1, . . . , um} and V =
{v1, . . . , vm}, and there are no relations other than: for i, j ∈{1, . . . , m}, ui <P vj iff
i̸ = j. All relations go one level from U to V ; U and V are internally antichains. Since
no relation goes upward from V , transitivity holds automatically and Pm is a legitimate
finite partial order.
crown family P3: ui < vj iff i̸ = j
u1
u2
u3
v1
v2
v3
w = 3, r = 2, d = 4, δ = 1
Figure 5.1: The crown family P3 on six elements; the lower row is the antichain U, the upper
row the antichain V . Every ui is below the two vj with j̸ = i; the strict order matrix has the
block form
 
0
M3
0
0
!
with M3 = J3 + I3, which has rank two over F2 (odd m), so the defect is
four while the width is three. No nonzero rows or columns repeat, hence no visible twins.
Lemma 5.1 (Width of the crown family). For m ≥2, w(Pm) = m.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Subsection
5.1 (definition and width of the crown family); dropping the hypotheses it is not an
unconditional conclusion. How it is misread. reading it as an unconditional conclusion
after dropping the hypotheses.
Proof. We show the maximum antichain size is m. First, U and V are each m-element
antichains, so w ≥m. Next we show any antichain has size at most m.
Take an antichain A ⊆U ∪V , let p = |A ∩U|, q = |A ∩V |. If p = 0 or q = 0 then
A lies wholly on one side and has size at most m. If p ≥1 and q ≥1, take ui ∈A ∩U.
Every vj with j̸ = i is comparable with ui (ui <P vj), so A ∩V ⊆{vi} and q ≤1. If
moreover p ≥2, take another uk ∈A ∩U (k̸ = i). Then vi is comparable with uk (i̸ = k),
14

so vi cannot be in A either, giving q = 0, contradicting q ≥1. Hence for p ≥1, q ≥1
only p = 1, q = 1 is possible, A = {ui, vi}, of size 2 ≤m (m ≥2). Combining all cases,
|A| ≤m. Thus w(Pm) = m.
5.2
The mod-2 rank formula for the crown family
Theorem 5.2 (Crown rank formula). For m ≥2, the mod-2 strict order rank of the
crown family Pm is
r(Pm) =
(
m,
m even,
m −1,
m odd.
Equivalently, d(Pm) = m (m even), d(Pm) = m + 1 (m odd); the excess is δ(Pm) = 0 (m
even) and δ(Pm) = 1 (m odd).
[proved]
What the label preserves.
the branch that holds under the hypotheses of Subsection
5.2 (mod-2 rank formula for the crown family); dropping the hypotheses it is not an
unconditional conclusion. How it is misread. reading it as an unconditional conclusion
after dropping the hypotheses.
Proof. Number the elements of Pm with U first and V afterwards. The strict order matrix
has the block form
ZPm =
 
0
Mm
0
0
!
,
where Mm is the m × m matrix whose (i, j) entry is 1 iff i̸ = j, that is Mm = Jm + Im
(Jm the m × m all-one matrix, Im the identity matrix). Hence r(Pm) = rankF2(ZPm) =
rankF2(Mm).
Solve Mmx = 0 over F2. Write s = Pm
i=1 xi ∈F2; then Jmx = s1m, so
Mmx = (Jm + Im)x = s1m + x.
The equation Mmx = 0 is equivalent to x = s1m. Substituting x = s1m back into the
definition of s:
s =
m
X
i=1
xi =
m
X
i=1
s = m · s
in F2.
If m is even then m · s = 0 and the display gives s = 0, hence x = 0; the kernel is zero
and rank(Mm) = m. If m is odd then m · s = s and the display holds for both s = 0 and
s = 1; s = 0 gives x = 0, s = 1 gives x = 1m̸ = 0, so the kernel is one-dimensional and
rank(Mm) = m −1.
Hence r(Pm) is as claimed. From 2m elements, d(Pm) = 2m −r(Pm), that is m (m
even) or m + 1 (m odd). The width is m by Lemma 5.1, so δ = m −m = 0 (m even) or
m + 1 −m = 1 (m odd).
15

5.3
Corollaries: an infinite double-twin-free family and minimality
Corollary 5.3 (Infinite double-twin-free family). For every odd m ≥3, the crown family
Pm contains no visible twins and δ(Pm) = 1, that is d(Pm) = w(Pm)+1. For even m ≥2,
δ(Pm) = 0. In particular, the six-element crown P3 satisfies w = 3, r = 2, d = 4, δ = 1
and is the smallest positive-excess example with no repeated nonzero rows or columns in
either direction.
[proved]
What the label preserves. the branch that holds under the hypotheses of Subsection 5.3
(corollaries: infinite double-twin-free family and minimality); dropping the hypotheses
it is not an unconditional conclusion. How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. First, no visible twins. Among the rows of Pm, the row of ui has support V \{vi} of
length m−1; for m ≥3 and distinct i̸ = j, V \{vi} and V \{vj} differ (the former contains
vj and not vi, the latter the reverse), so the m nonzero rows are pairwise different. The
rows of elements of V are zero rows, which do not count as nonzero-row repetition in the
definition of visible twins. The column case is completely symmetric: the column of vj
has support U \ {uj}, pairwise different for m ≥3; the columns of ui are zero columns.
Hence Pm contains no visible twins. The value of δ follows directly from Theorem 5.2.
Minimality: P3 has 2m = 6 elements; among all 4473 labelled partial orders with n ≤5
the number of double-twin-free positive-defect examples is zero (Theorem 6.1), so six
elements is indeed the smallest possible size.
It must be emphasised that the parity split of Theorem 5.2 comes from the value of m·s
in F2 in the substitution above, not from an accidental reading of a finite enumeration;
it holds for all m ≥2 and gives an infinite family. This also shows that the equality
condition of Theorem 2.3 cannot be simplified into the two classes “no repeated rows
or columns” or “series-parallel”: in P3 take the four elements u1, u3, v1, v2; the induced
relations are exactly u1 < v2, u3 < v1, u3 < v2 with no others, forming the standard
N-shaped partial order, so P3 is not series-parallel; while K2,2 inside the series-parallel
class already gives δ = 1, P3 gives a new source: double-twin-free and not series-parallel.
6
Complete enumeration for n ≤5, the threshold, and falsifiable
boundaries
6.1
Enumeration method and conventions
All conclusions of this section are restricted to the class of labelled partial orders
with n ≤5 and belong to finite readings [measured]; they do not replace the universal
proofs of the first five sections. The enumeration program is in Appendix A: relations are
generated as subsets of the n(n−1) directed edges, the transitive closure is taken, reflexive
edges are deleted, and de-duplication by bit mask gives all labelled partial orders; the
16

totals for n = 1 to 5 are 1, 3, 19, 219, 4231, summing to 4473, consistent with the classical
sequence of labelled partial orders. Width is tested by exhaustive antichain check over
2n subsets; the mod-2 rank by integer XOR elimination; visible twins by the definition
of Subsection 1.3, example by example; the rank-one shape by the form above, example
by example. The program also verifies the ordinal-sum and disjoint-union formulas of
Theorem 3.1 on all labelled partial order pairs with 1 ≤p, q, p+q ≤4 (54 pairs in total),
with zero mismatch (Appendix E).
6.2
The complete enumeration reading table
Table 6.1 gives the overall check readings for n ≤5. The finer grouping by (w, r, d, δ) is
in Table B.1 of Appendix B, and the complete list of relation strings of the 266 positive-
defect labelled partial orders is in Appendix C.
Table 6.1: Overall readings for n ≤5: number of partial orders, defect equal to width, defect
greater than width, positive defect with visible twins, positive defect double-twin-free,
rank-one partial orders.
n
total
d = w
d > w
d > w, with twins
d > w, twin-free
rank one
1
1
1
0
0
0
0
2
3
3
0
0
0
2
3
19
19
0
0
0
12
4
219
213
6
6
0
50
5
4231
3971
260
260
0
180
Six rows. The first row is the header, rows two to six are the readings for n = 1 to 5;
column five plus column six equals column four; the positive-defect examples with n ≤5
total 266, all with visible twins; the rank-one partial orders total 244, and the program
decides that all of them are isomorphic to the shape above, with zero mismatch.
The first meaning of the readings is a test of Theorem 2.3: over all 4473 labelled
partial orders the number of examples with defect smaller than width is zero.
The
second meaning is a test of Theorem 3.2: the labelled partial orders with defect equal to
one are exactly all chains (the numbers of labelled chains for each n are 1, 2, 6, 24, 120,
consistent with n!), and the labelled partial orders with defect equal to n are exactly the
unique antichain of each n; the program reports zero mismatch for the chain test and
the antichain test. The third meaning is a test of Theorem 3.3: the numbers of rank-
one labelled partial orders are 0, 2, 12, 50, 180, with zero mismatch example by example
against the shape test; the list of all 244 rank-one labelled partial orders is in Appendix
F.
6.3
Finite threshold and the smallest double-twin-free example
Theorem 6.1 (Double-twin-free threshold reading for n ≤5, [measured]). Among all
4473 labelled partial orders with n ≤5, there are 266 partial orders with δ(P) > 0;
every one of these 266 contains visible twins, and no partial order is double-twin-free
with δ(P) > 0. On the other hand, the crown P3 on six elements is double-twin-free
and satisfies δ(P3) = 1. Hence the minimum number of elements of a double-twin-free
positive-defect example is exactly six.
17

[measured]
What the label preserves. a negative conclusion: under the stated conditions the map
or program does not exist; it is not an assertion about existence of an object. How it is
misread. reading it as the proposition being false, or as the object not existing.
Proof (finite enumeration certificate). The program of Appendix A enumerates all la-
belled partial orders for n = 1 to 5 and computes example by example with the visible-
twin test of Subsection 1.3 and the defect definition. There are 6 positive-defect examples
for n = 4 and 260 for n = 5, 266 in total; for each example the program checks whether
its nonzero row set or nonzero column set has repetitions, and all 266 hit visible twins,
while the double-twin-free positive-defect count is zero. The complete list is in Appendix
C, where every example can be checked by the reader from its relation string. The mini-
mality lower bound comes from this exhaustion (no example for n ≤5), the upper bound
from the explicit relations ui < vj iff i̸ = j of P3 and the direct computation of Theorem
5.2 (for m = 3, r = 2, d = 4, w = 3, δ = 1, and by Corollary 5.3 no visible twins).
Table 6.2 gives the grouping of the positive-defect examples for n = 4, 5 by defect and
width, for checking the internal structure of the threshold readings.
Table 6.2: Grouping of positive-defect examples for n = 4, 5: n, width w, rank r, defect d,
excess δ, count, count with visible twins.
n
w
r
d
δ
count
with twins
4
2
1
3
1
6
6
5
2
2
3
1
210
210
5
3
1
4
1
50
50
Four rows. The first row is the header, rows two to four give the three positive-defect
groups for n = 4, 5; the counts sum to 266 and the twin counts also sum to 266, so the
double-twin-free count is zero.
6.4
Falsifiable criteria and the boundary of conclusions
This paper gives three operational refutation routes, all executable independently of
the author’s judgement.
First, to refute Theorem 2.3: construct any finite partial order P and compute its
width and the rank of ZP over F2; if r(P) > n−w(P) occurs, Theorem 2.3 is overturned.
The two functions rank2 and width_of of Appendix A carry out the check.
Second, to refute the ordinal-sum formula of Theorem 3.1: take any nonempty finite
partial orders P, Q, construct P ⊕Q and block it as above; if rank(ZP⊕Q)̸ = rank(ZP) +
rank(ZQ) + 1, Theorem 3.1(c) is overturned. Note that one must also check the fact that
1p is not in the column space of ZP: if the partial order is made weighted or mod 2 is
replaced by the reals, the formula may fail. The zero-row argument for 1p /∈Col(ZP) via
a maximal element always holds for finite partial orders (over the reals the same zero-row
argument still holds too), but what changes is the rank relation between J and A; this
paper claims only the F2 case.
18

Third, to refute Theorem 5.2 or Theorem 6.1: compute the rank of ZP directly for P3
with m = 3; if the rank is not 2 then Theorem 5.2 is wrong; or find a partial order with
n ≤5 that has no visible twins and δ > 0, then Theorem 6.1 is wrong. The 266-row
list of Appendix C and the program of Appendix A allow the second check to be rerun
example by example.
The boundary of conclusions is as follows. The universal conclusions are Theorems
2.3, 3.1, 3.2, 3.3, 4.2, 4.3 and 5.2; the finite readings are Theorem 6.1 and its Tables 6.1
and 6.2, strictly limited to n ≤5. This paper does not prove that “all double-twin-free
partial orders satisfy δ = 0” or that “all δ > 0 come from crown families”; the vanishing
of double-twin-free positive-defect examples for n ≤5 is only a finite reading, and P3
shows that the reading fails from six elements on. Nor does it extend the structural
characterisation of δ = 0 to arbitrary partial orders: Theorem 4.3 holds only for series-
parallel partial orders, and the many non-series-parallel partial orders with δ = 0 for
n ≤5 (for example many width-two partial orders at n = 5) lie outside the assertion of
that theorem. Writing these two boundaries clearly is more useful than giving a beautiful
but uncheckable unified slogan.
The recomputation files, readings ledger and hashes of this paper are collected in Ap-
pendix G: each row of Table G.1 corresponds to one numbered statement above, and Table
G.2 gives the first twelve digits of the SHA256 of the two files. Assertions not entered
in the tables are outside the recomputation scope and are not based on recomputation
results.
Ledger and consistency check
The ledger is ordered by appearance: first the sections of the main text, then the
numbered statements in the appendices; labels take only the three values proved, mea-
sured, programmatic. The number of rows of Table 6.3 equals the number of numbered
theorems, propositions, lemmas, corollaries, examples, observations, rules and readings
in the main text and appendices; any entry present in the ledger but absent from the
text, or vice versa, is a defect.
Table 6.3: Ledger: number, statement, label, section, reading.
no.
statement
label
section
reading
Lemma 2.1
finite P on n elements: listed items
[proved]
2.1, definitions
under 2.1; not unconditional
Thm. 2.3
r(P) ≤n −w(P), d(P) ≥w(P)
[proved]
2.2, bound
under 2.2; not unconditional
Cor. 2.4
1 ≤d ≤n, r ≤n −1; non-chain d ≥2
[proved]
2.3, corollaries
under 2.3; not unconditional
Thm. 3.1
decomposition formulas for P, Q
[proved]
3.1, calculus
under 3.1; not unconditional
Thm. 3.2
rigidity equivalences for nonempty P
[proved]
3.2, rigidity
iff; one-way not enough
Thm. 3.3
rank one iff P ∼
= (Aa ⊕Ab) ⊔Ac
[proved]
3.3, rank-one
iff; one-way not enough
Thm. 4.2
s series, p parallel: r = s, d = p + 1
[proved]
4.2, nodes
under 4.2; not unconditional
Thm. 4.3
series-parallel: recursive condition (G)
[proved]
4.3, recursion
under 4.3; not unconditional
Cor. 4.4
series-parallel: δ = p + 1 −w ≥0
[proved]
4.3, recursion
existence only; not unique
Lemma 5.1
m ≥2: w(Pm) = m
[proved]
5.1, crown
under 5.1; not unconditional
Thm. 5.2
rank of Pm: m even, m −1 odd
[proved]
5.2, crown rank
under 5.2; not unconditional
Cor. 5.3
odd m ≥3: no twins, δ(Pm) = 1
[proved]
5.3, minimality
under 5.3; not unconditional
Thm. 6.1
n ≤5: 266 of 4473 have δ > 0
[measured]
6.3, threshold
negative only; not refutation
19

Table 6.4: Consistency check: item, method, pass criterion, result.
item
method
pass criterion
result
terminology unity
full-text search of proper terms
each term defined once, at first use or table
pass
label completeness
extract label after each statement
each statement has exactly one label family
pass
reading-row
completeness
compare statement with reading row
each statement has one reading row
pass
ledger coverage
compare statement count with ledger
rows
the two numbers are equal
pass
reference
reachability
extract references to numbered items
every reference finds its item
pass
forbidden phrasing
search statements lacking a label
zero hits
pass
Table 6.5: Recomputation files: file, content, first twelve digits of SHA256.
file
content
first twelve digits of SHA256
recheck-QQG.py
recomputation script of this paper
2A974BFAECB6
readings-QQG.csv
readings ledger of this paper
41188C19DE2B
Table 6.3 has 13 rows: proved 12, measured 1, programmatic 0. The six items of
Table 6.4 were checked item by item on the manuscript, and the result column says only
pass or fail, not a degree. The two files of Table 6.5 are submitted with the paper, pure
standard-library implementations; the last line of the script outputs ALL PASS, which
means pass.
Falsification and correction record
Each line of this record is arranged as original idea, way of falsification, destination
as an asset. Only ideas actually overturned or narrowed are registered; conclusions that
held are not listed here.
The labelled partial orders for n = 5 are obtained by enumerating 220 subsets of
directed edges, taking transitive closures and de-duplicating, giving 4231; the generation
method agrees with the code of Appendix A, and the total for n ≤5 is 4473.
The visible-twin statement is equality of strict upper sets among non-maximal elements
or equality of strict lower sets among non-minimal elements; zero rows and zero columns
are not counted, so maximal and minimal elements do not produce twin misjudgements.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
20

References
[1] Dilworth, R. P. 1950. “A decomposition theorem for partially ordered sets.” Annals
of Mathematics 51(1): 161–166.
[2] König, D. 1931. “Gráfok és mátrixok.” Matematikai és Fizikai Lapok 38: 116–119.
[3] Lovász, L., and M. D. Plummer. 1986. Matching Theory. Amsterdam:
North-
Holland. (Reprinted by AMS Chelsea, 2009.)
[4] Ryser, H. J. 1963. Combinatorial Mathematics. Carus Mathematical Monographs 14.
New York: Wiley.
[5] Stanley, R. P. 2011. Enumerative Combinatorics, Volume 1. 2nd ed. Cambridge:
Cambridge University Press.
[6] Brightwell, G., and P. Winkler. 1991. “Counting linear extensions.” Order 8(3): 225–
242.
[7] Trotter, W. T. 1992. Combinatorics and Partially Ordered Sets: Dimension Theory.
Baltimore: Johns Hopkins University Press.
[8] Möhring, R. H. 1989. “Computationally tractable classes of ordered sets.” In I. Rival
(ed.), Algorithms and Order, 105–194. Dordrecht: Kluwer Academic Publishers.
[9] McConnell, R. M., and J. P. Spinrad. 1999. “Modular decomposition and transitive
orientation.” Discrete Mathematics 201(1–3): 189–241.
[10] Wilson, R. M. 1990. “A diagonal form for the incidence matrices of t-subset vs.
k-subsets.” European Journal of Combinatorics 11(6): 609–615.
[11] C. Zhou and Z. Zhou, Generative Boundary A – Overlap Energy of Covering Codes,
the Defect Staircase and the Rate-Distortion Boundary – Exact Lower Bounds and
Classification Readings at Fixed Block Length, Zenodo, 2026. https://doi.org/10.
5281/zenodo.25510197
[12] C. Zhou and Z. Zhou, Generative Boundary B – The Minimal Undecidable Kernel
of Boolean Constraint Languages – Six-Property Killer Sets, the Classification of
Coverings and the Four-Constraint Bound, Zenodo, 2026. https://doi.org/10.
5281/zenodo.25510558
[13] C. Zhou and Z. Zhou, Generative Boundary C – Second-Order Recursive Types of
Finite Labelled Linear Orders – Finite Automata, the Classification of Singleton
Types and the Threshold for Pure Order, Zenodo, 2026. https://doi.org/10.5281/
zenodo.25511015
[14] C. Zhou and Z. Zhou, Generative Boundary D – Subextremal Gap Theorems for
Linear Extensions of Finite Posets and Symmetric Ideal Chains, Zenodo, 2026.
https://doi.org/10.5281/zenodo.25511984
21

[15] C. Zhou and Z. Zhou, Generative Boundary E – Constraint Deficit and Minimal
Description – The Formal Limits of Generative Order, Zenodo, 2026. https://doi.
org/10.5281/zenodo.25512573
[16] C. Zhou and Z. Zhou, Generative Boundary F – Functorial Bookkeeping of Tool Sig-
natures and Conditional Stratification, Zenodo, 2026. https://doi.org/10.5281/
zenodo.25547583
[17] C. Zhou and Z. Zhou, Generative Boundary G – The Applicability Boundary of For-
mal Tools – Covering, Isomorphism Invariance and Model-Theoretic Limits, Zenodo,
2026. https://doi.org/10.5281/zenodo.25547941
[18] C. Zhou and Z. Zhou, Generative Boundary H – Minimum Description Length as a
Candidate for Generative Order – A Falsification Structure, Zenodo, 2026. https:
//doi.org/10.5281/zenodo.25548142
[19] C. Zhou and Z. Zhou, Generative Boundary I – Five Breaks and Closure Criteria
of the Metric, Order and Generation Routes, Zenodo, 2026. https://doi.org/10.
5281/zenodo.25548315
[20] C. Zhou and Z. Zhou, Generative Boundary J – Three-Layer Convergence – A Unified
Formulation of Quantity, Order and Generation Records, Zenodo, 2026. https://
doi.org/10.5281/zenodo.25549333
A
Recomputation code and how to run it
The program below enumerates all labelled partial orders with n ≤5, computes width,
mod-2 rank, 2-boundary defect, the visible-twin test and the rank-one shape test, and
verifies the decomposition laws and the rank of the crown families Pm. Running com-
mand: python _calc_gb5_K.py. All decisions use only integer bit operations and XOR
elimination, with no floating point.
Code A.1 (Mod-2 rank, defect and decomposition recomputation for strict order matri-
ces)
# -*- coding: utf-8 -*-
# K-paper recomputation: mod-2 rank, 2-boundary defect, decomposition laws, crown families
import itertools
from collections import Counter
def all_posets(n):
pairs = [(i, j) for i in range(n) for j in range(n) if i != j]
seen = set()
for mask in range(1 << len(pairs)):
rows = [0] * n
for k, (i, j) in enumerate(pairs):
if (mask >> k) & 1:
rows[i] |= 1 << j
22

for k in range(n):
rk = rows[k]
if rk:
for i in range(n):
if (rows[i] >> k) & 1:
rows[i] |= rk
if all(((rows[i] >> i) & 1) == 0 for i in range(n)):
seen.add(tuple(rows))
return sorted(seen)
def width_of(rows, n):
best = 0
for s in range(1 << n):
k = bin(s).count("1")
if k <= best:
continue
els = [i for i in range(n) if (s >> i) & 1]
ok = True
for a in range(k):
for b in range(a + 1, k):
x, y = els[a], els[b]
if ((rows[x] >> y) & 1) or ((rows[y] >> x) & 1):
ok = False; break
if not ok: break
if ok: best = k
return best
def rank2(rows, n):
M = [rows[i] for i in range(n)]
r = 0
for col in range(n):
piv = None
for i in range(r, n):
if (M[i] >> col) & 1:
piv = i; break
if piv is None:
continue
M[r], M[piv] = M[piv], M[r]
for i in range(n):
if i != r and ((M[i] >> col) & 1):
M[i] ^= M[r]
r += 1
return r
def columns(rows, n):
return [sum(((rows[i] >> j) & 1) << i for i in range(n)) for j in range(n)]
def visible_twin(rows, n):
nz_rows = [rows[i] for i in range(n) if rows[i] != 0]
if len(set(nz_rows)) < len(nz_rows):
return True
cs = [x for x in columns(rows, n) if x != 0]
return len(set(cs)) < len(cs)
def is_chain(rows, n):
return width_of(rows, n) == 1
def is_rank1_shape(rows, n):
nz = [i for i in range(n) if rows[i] != 0]
if not nz:
return False
v = rows[nz[0]]
if any(rows[i] != v for i in nz):
return False
S = [j for j in range(n) if (v >> j) & 1]
if not S:
return False
if any(i in S for i in nz):
return False
if any(rows[j] != 0 for j in S):
return False
U = set(nz)
for z in range(n):
if z in U or z in S:
continue
23

if rows[z] != 0:
return False
if any((rows[i] >> z) & 1 for i in range(n)):
return False
return True
def ordinal_sum(rowsA, p, rowsB, q):
rows = [0] * (p + q)
for i in range(p):
rows[i] = rowsA[i] | (((1 << q) - 1) << p)
for j in range(q):
rows[p + j] = rowsB[j] << p
return tuple(rows)
def disjoint_union(rowsA, p, rowsB, q):
rows = [rowsA[i] for i in range(p)] + [rowsB[j] << p for j in range(q)]
return tuple(rows)
def crown_rows(m):
# u_i < v_j iff i != j; vertices 0..m-1 are U, m..2m-1 are V
rows = [0] * (2 * m)
for i in range(m):
for j in range(m):
if i != j:
rows[i] |= 1 << (m + j)
return tuple(rows)
def main():
print("part1 n<=5 distribution")
dist = {}
for n in range(1, 6):
ps = all_posets(n)
c = Counter(); bad_ineq = 0; twin_pos = 0; twinfree_pos = 0
rank1_ok = 0; rank1_bad = 0; chain_bad = 0; anti_bad = 0
for rows in ps:
w = width_of(rows, n)
r = rank2(rows, n)
d = n - r
c[(w, r, d, d - w)] += 1
if d < w: bad_ineq += 1
if d == 1 and not is_chain(rows, n): chain_bad += 1
if d == n and w != n: anti_bad += 1
if d > w:
if visible_twin(rows, n): twin_pos += 1
else:
twinfree_pos += 1
if r == 1:
if is_rank1_shape(rows, n): rank1_ok += 1
else: rank1_bad += 1
dist[n] = c
print("n", n, "total", len(ps), "bad_ineq", bad_ineq, "twin_pos", twin_pos, "twinfree_pos", twinfree_pos,
"rank1_ok", rank1_ok, "rank1_bad", rank1_bad, "chain_bad", chain_bad, "anti_bad", anti_bad)
for k in sorted(c): print("
", k, c[k])
print("part2 decomposition laws exhaustive p+q<=5")
count = 0; bad = 0
for p in range(1, 4):
for q in range(1, 5 - p):
for A in all_posets(p):
for B in all_posets(q):
S = ordinal_sum(A, p, B, q)
r = rank2(S, p + q); rA = rank2(A, p); rB = rank2(B, q)
if r != rA + rB + 1: bad += 1
count += 1
U = disjoint_union(A, p, B, q)
ru = rank2(U, p + q)
if ru != rA + rB: bad += 1
print("decomp checks", count, "bad", bad)
print("part3 crown m=2..8")
for m in range(2, 9):
rows = crown_rows(m); n = 2 * m
r = rank2(rows, n)
print("m", m, "n", n, "rank", r, "d", n - r, "expect", (m if m % 2 == 0 else m - 1))
print("part4 n=5 positive defect list count")
24

pos = []
for rows in all_posets(5):
w = width_of(rows, 5); r = rank2(rows, 5)
if 5 - r > w:
pos.append((w, r, 5 - r, rows))
print(len(pos))
if __name__ == "__main__":
main()
B
Complete enumeration readings for n ≤5
Table B.1 Number of labelled partial orders with n ≤5 grouped by width, rank and
defect.
Table B.1: Grouping by width, rank and defect: n, width w, rank r, defect d, excess δ = d −w,
number of labelled partial orders.
n
w
r
d
δ = d −w
labelled partial orders
1
1
0
1
0
1
2
1
1
1
0
2
2
2
0
2
0
1
3
1
2
1
0
6
3
2
1
2
0
12
3
3
0
3
0
1
4
1
3
1
0
24
4
2
1
3
1
6
4
2
2
2
0
144
4
3
1
3
0
44
4
4
0
4
0
1
5
1
4
1
0
120
5
2
2
3
1
210
5
2
3
2
0
2040
5
3
1
4
1
50
5
3
2
3
0
1680
5
4
1
4
0
130
5
5
0
5
0
1
Nineteen rows.
The first row is the header,
rows two to nineteen list all
(width, rank, defect) groups with n ≤5 and the number of labelled partial orders; the
group counts sum to 1 + 3 + 19 + 219 + 4231 = 4473.
Table B.2 Overall check readings for n ≤5.
Table B.2: Overall check readings for n ≤5: number of partial orders, defect equal to width,
defect greater than width, positive defect with visible twins, positive defect double-twin-free,
rank-one partial orders.
n
total
d = w
d > w
d > w, with twins
d > w, twin-free
rank one
1
1
1
0
0
0
0
2
3
3
0
0
0
2
3
19
19
0
0
0
12
4
219
213
6
6
0
50
5
4231
3971
260
260
0
180
25

Six rows. The first row is the header, rows two to six are the overall check readings
for n = 1 to 5; the five decision columns were executed example by example on all 4473
labelled partial orders in the program, and the number of examples with defect smaller
than width is 0.
C
Complete list of positive-defect labelled partial orders for n =
4, 5
This appendix lists all labelled partial orders with δ(P) > 0: 6 for n = 4 and 260 for
n = 5, 266 in total. Each partial order is given by width, rank, defect and relation string;
all 266 contain visible twins, and the double-twin-free count is 0.
Table C.1: The positive-defect labelled partial orders for n = 4, 5: number, n, (w, r, d),
relations.
no.
n
(w, r, d)
relations
1
4
(2,1,3)
3<1,3<2,4<1,4<2
2
4
(2,1,3)
2<1,2<3,4<1,4<3
3
4
(2,1,3)
2<1,2<4,3<1,3<4
4
4
(2,1,3)
1<2,1<3,4<2,4<3
5
4
(2,1,3)
1<2,1<4,3<2,3<4
6
4
(2,1,3)
1<3,1<4,2<3,2<4
7
5
(3,1,4)
4<1,4<2,5<1,5<2
8
5
(3,1,4)
4<1,4<3,5<1,5<3
9
5
(3,1,4)
4<2,4<3,5<2,5<3
10
5
(3,1,4)
4<1,4<2,4<3,5<1,5<2,5<3
11
5
(2,2,3)
3<1,4<1,4<2,4<3,5<1,5<2,5<3
12
5
(2,2,3)
3<2,4<1,4<2,4<3,5<1,5<2,5<3
13
5
(3,1,4)
3<1,3<2,5<1,5<2
14
5
(3,1,4)
3<1,3<2,4<1,4<2
15
5
(3,1,4)
3<1,3<2,4<1,4<2,5<1,5<2
16
5
(2,2,3)
3<1,3<2,4<1,4<2,5<1,5<2,5<3
17
5
(2,2,3)
3<1,3<2,4<1,4<2,5<1,5<2,5<4
18
5
(2,2,3)
3<1,3<2,4<1,4<2,5<1,5<2,5<3,5<4
19
5
(2,2,3)
3<1,3<2,4<1,4<2,4<3,5<1,5<2
20
5
(2,2,3)
3<1,3<2,4<1,4<2,4<3,5<1,5<2,5<3
21
5
(2,2,3)
3<1,3<2,4<1,4<2,4<5,5<1,5<2
22
5
(2,2,3)
3<1,3<2,4<1,4<2,4<3,4<5,5<1,5<2
23
5
(3,1,4)
3<1,3<4,5<1,5<4
24
5
(3,1,4)
3<2,3<4,5<2,5<4
25
5
(3,1,4)
3<1,3<2,3<4,5<1,5<2,5<4
26
5
(2,2,3)
3<1,3<2,3<4,4<1,5<1,5<2,5<4
27
5
(2,2,3)
3<1,3<2,3<4,4<2,5<1,5<2,5<4
28
5
(2,2,3)
3<1,3<2,3<4,4<1,4<2,5<1,5<2
26

Table C.1: continued, rows 29–55.
no.
n
(w, r, d)
relations
29
5
(2,2,3)
3<1,3<2,3<4,4<1,4<2,5<1,5<2,5<4
30
5
(3,1,4)
3<1,3<5,4<1,4<5
31
5
(3,1,4)
3<2,3<5,4<2,4<5
32
5
(2,2,3)
3<1,3<2,3<5,4<1,4<2,5<1,5<2
33
5
(3,1,4)
3<1,3<2,3<5,4<1,4<2,4<5
34
5
(2,2,3)
3<1,3<2,3<5,4<1,4<2,4<5,5<1
35
5
(2,2,3)
3<1,3<2,3<5,4<1,4<2,4<5,5<2
36
5
(2,2,3)
3<1,3<2,3<5,4<1,4<2,4<5,5<1,5<2
37
5
(2,2,3)
3<1,3<2,3<4,3<5,4<1,4<2,5<1,5<2
38
5
(2,2,3)
2<1,4<1,4<2,4<3,5<1,5<2,5<3
39
5
(2,2,3)
2<1,3<1,4<1,4<2,4<3,5<1,5<2,5<3
40
5
(2,2,3)
2<1,3<1,3<2,3<4,5<1,5<2,5<4
41
5
(2,2,3)
2<1,3<1,3<2,3<4,4<1,5<1,5<2,5<4
42
5
(2,2,3)
2<1,3<1,3<2,3<5,4<1,4<2,4<5
43
5
(2,2,3)
2<1,3<1,3<2,3<5,4<1,4<2,4<5,5<1
44
5
(2,2,3)
2<3,4<1,4<2,4<3,5<1,5<2,5<3
45
5
(3,1,4)
2<1,2<3,5<1,5<3
46
5
(3,1,4)
2<1,2<3,4<1,4<3
47
5
(3,1,4)
2<1,2<3,4<1,4<3,5<1,5<3
48
5
(2,2,3)
2<1,2<3,4<1,4<3,5<1,5<2,5<3
49
5
(2,2,3)
2<1,2<3,4<1,4<3,5<1,5<3,5<4
50
5
(2,2,3)
2<1,2<3,4<1,4<3,5<1,5<2,5<3,5<4
51
5
(2,2,3)
2<1,2<3,4<1,4<2,4<3,5<1,5<3
52
5
(2,2,3)
2<1,2<3,4<1,4<2,4<3,5<1,5<2,5<3
53
5
(2,2,3)
2<1,2<3,4<1,4<3,4<5,5<1,5<3
54
5
(2,2,3)
2<1,2<3,4<1,4<2,4<3,4<5,5<1,5<3
55
5
(2,2,3)
2<4,3<1,3<2,3<4,5<1,5<2,5<4
27

267 rows. The first row is the header, rows two to 267 list the 266 positive-defect
labelled partial orders in order; rows two to seven are the 6 for n = 4, rows eight to 267
are the 260 for n = 5.
D
Matrix and rank check of the crown family Pm
The crown family Pm has 2m elements: U = {u1, . . . , um} is the lower antichain,
V = {v1, . . . , vm} the upper antichain, and ui < vj iff i̸ = j. The table below lists,
for m = 2 to 8, the mod-2 rank, defect and the term-by-term check of the formula
m −(m mod 2).
Table D.1: Mod-2 rank readings of the crown family Pm: m, number of elements 2m, width,
rank r, defect d, parity, formula value.
m
elements 2m
width
rank r
defect d
parity
formula value
2
4
2
2
2
even
2
3
6
3
2
4
odd
2
4
8
4
4
4
even
4
5
10
5
4
6
odd
4
6
12
6
6
6
even
6
7
14
7
6
8
odd
6
8
16
8
8
8
even
8
Eight rows. The first row is the header, rows two to eight are the readings for m = 2
to 8; rank and formula value agree row by row, and the defect is m + 1 for odd m and m
for even m.
E
Finite check of the decomposition laws
For all labelled partial order pairs (P, Q) with 1 ≤p, q and p + q ≤4, the program
constructs the ordinal sum P ⊕Q and the disjoint union P ⊔Q one by one, checks
r(P ⊕Q) = r(P) + r(Q) + 1 and r(P ⊔Q) = r(P) + r(Q), and at the same time checks
the defect formula d(P ⊕Q) = d(P) + d(Q) −1. The table gives the number of pairs for
each size combination.
Table E.1: Size distribution of the decomposition law check: (p, q), number of partial order
pairs, ordinal-sum mismatches, disjoint-union mismatches.
(p, q)
number of pairs
ordinal-sum mismatches
disjoint-union mismatches
(1,1)
1
0
0
(1,2)
3
0
0
(1,3)
19
0
0
(2,1)
3
0
0
(2,2)
9
0
0
(3,1)
19
0
0
total
54
0
0
28

Eight rows. The first row is the header, rows two to seven give the pair counts for the
six size combinations, the eighth row is the total 54; both kinds of mismatch are 0.
F
Complete list of rank-one labelled partial orders for n ≤5
This appendix lists all labelled partial orders with r(P) = 1: 2 for n = 2, 12 for n = 3,
50 for n = 4, 180 for n = 5, 244 in total. Each partial order is given by width, rank,
defect and relation string; the program verified example by example that it is isomorphic
to the shape (Aa ⊕Ab) ⊔Ac of Theorem 3.3, with zero mismatch.
Table F.1: All rank-one labelled partial orders for n = 2 to 5: number, n, (w, r, d), relations.
no.
n (w, r, d)
relations
1
2
(1,1,1)
2<1
2
2
(1,1,1)
1<2
3
3
(2,1,2)
3<1
4
3
(2,1,2)
3<2
5
3
(2,1,2)
3<1,3<2
6
3
(2,1,2)
2<1
7
3
(2,1,2)
2<1,3<1
8
3
(2,1,2)
2<3
9
3
(2,1,2)
2<1,2<3
10
3
(2,1,2)
1<2
11
3
(2,1,2)
1<2,3<2
12
3
(2,1,2)
1<3
13
3
(2,1,2)
1<3,2<3
14
3
(2,1,2)
1<2,1<3
15
4
(3,1,3)
4<1
16
4
(3,1,3)
4<2
17
4
(3,1,3)
4<1,4<2
18
4
(3,1,3)
4<3
19
4
(3,1,3)
4<1,4<3
20
4
(3,1,3)
4<2,4<3
21
4
(3,1,3)
4<1,4<2,4<3
22
4
(3,1,3)
3<1
23
4
(3,1,3)
3<1,4<1
24
4
(3,1,3)
3<2
25
4
(3,1,3)
3<2,4<2
26
4
(3,1,3)
3<1,3<2
27
4
(2,1,3)
3<1,3<2,4<1,4<2
29

Table F.1: continued, rows 28–54.
no.
n (w, r, d)
relations
28
4
(3,1,3)
3<4
29
4
(3,1,3)
3<1,3<4
30
4
(3,1,3)
3<2,3<4
31
4
(3,1,3)
3<1,3<2,3<4
32
4
(3,1,3)
2<1
33
4
(3,1,3)
2<1,4<1
34
4
(3,1,3)
2<1,3<1
35
4
(3,1,3)
2<1,3<1,4<1
36
4
(3,1,3)
2<3
37
4
(3,1,3)
2<3,4<3
38
4
(3,1,3)
2<1,2<3
39
4
(2,1,3)
2<1,2<3,4<1,4<3
40
4
(3,1,3)
2<4
41
4
(3,1,3)
2<4,3<4
42
4
(3,1,3)
2<1,2<4
43
4
(2,1,3)
2<1,2<4,3<1,3<4
44
4
(3,1,3)
2<3,2<4
45
4
(3,1,3)
2<1,2<3,2<4
46
4
(3,1,3)
1<2
47
4
(3,1,3)
1<2,4<2
48
4
(3,1,3)
1<2,3<2
49
4
(3,1,3)
1<2,3<2,4<2
50
4
(3,1,3)
1<3
51
4
(3,1,3)
1<3,4<3
52
4
(3,1,3)
1<3,2<3
53
4
(3,1,3)
1<3,2<3,4<3
54
4
(3,1,3)
1<2,1<3
30

G
Recomputation files, readings and hashes
Three recomputable materials of this paper are submitted with it: the recomputation
script recheck-QQG.py, the readings ledger readings-QQG.csv, and the reading–theorem
correspondence of Table G.1. All three are pure standard-library implementations; the
last line of the script outputs ALL PASS, which means the readings of Table G.1 passed
verification. Each row of the readings ledger states the theorem number it corresponds
to; readings without a corresponding theorem are not entered.
Table G.1: Readings and their corresponding theorems: reading, value, corresponding theorem,
reading.
reading
value
theorem
reading
posets_n1_n5
1/3/19/219/4231
Thm. 6.1
labelled partial order counts for n = 1..5; total 4473
positive_defect
266
Thm. 6.1
orders with δ > 0 among n ≤5; all have twins
twin_free_positive
0
Thm. 6.1
double-twin-free orders with δ > 0 for n ≤5
rank_one
244
Thm. 3.3
rank-one orders for n ≤5; all have the stated shape
Table G.2: Hashes of the recomputation files: file, content, first twelve digits of SHA256.
file
content
first twelve digits of SHA256
recheck-QQG.py
recomputation script of this paper
2A974BFAECB6
readings-QQG.csv
readings ledger of this paper
41188C19DE2B
The hashes are the first twelve digits of SHA256; a single changed character changes
them, so they can be used to check whether the delivered files and the recomputation
files are the same version. The values of Table G.1 are actually run outputs of the script,
not filled in by hand; assertions not covered by the script do not appear in this table.
31
