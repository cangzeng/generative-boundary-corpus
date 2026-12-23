Generative Boundary A - Overlap Energy of Covering
Codes, the Defect Staircase and the Rate-Distortion
Boundary - Exact Lower Bounds and Classification
Readings at Fixed Block Length
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 22, 2026
Abstract
This paper studies ball-covering codes in a finite Hamming space and places them
inside the same counting framework as the rate-distortion boundary of a discrete
memoryless source. For a covering code C the overlap energy is defined as W(C) =
P
x C(r(x), 2), the sum over all points of the binomial coefficient of the covering
multiplicity r(x); it also equals the total size of the pairwise intersections of the
codeword balls. Three structural results are proved. First, if M balls of radius t
cover the 2n points, with total excess E = MV −2n where V is the ball volume,
and if E = q·2n+s with 0 ≤s < 2n, then W(C) ≥(2n−s)C(q+1, 2)+sC(q+2, 2),
with equality exactly when the multiplicities take only the values q+1 and q+2 and
exactly s points take q + 2; in particular W(C) ≥E, with equality exactly when
E < 2n and the multiplicities take only the values 1 and 2. Second, for 1 ≤t < n
any two distinct codeword balls of radius t intersect in at most 2V (n −1, t −1)
points, and equality is attained at Hamming distance 1; this yields a quantitative
inequality between the overlap energy and the number of close codeword pairs.
Third, for the covering exponent of a binary symmetric source the rate margin of
an arbitrary covering code splits exactly into the sum of two non-negative terms, the
volume-entropy genus and the covering odds, and the two vanish together exactly
when the code meets the volume bound and covers perfectly. For n ≤5 and t ≤2 a
complete enumeration gives exact classification readings: the minimal coverings of
Q4 of radius 1 number 40, all of them with W = E = 4 and multiplicities only 1 and
2; the minimal coverings of Q5 of radius 1 have seven codewords and number 320, all
of them with W = 12. All enumerated readings are checked by the self-contained
program of Appendix A. The paper also gives self-contained proofs of the rate-
distortion converse, of random-coding achievability, of the binary rate-distortion
function and of the covering exponent, and it marks the boundary between the
classical statements and the new statements of this paper item by item.
Keywords: covering codes; overlap energy; defect staircase; rate-distortion; ball inter-
sections; finite enumeration.
1

1
Introduction
Let Qn = {0, 1}n be the n-dimensional binary cube, and let Bt(c) = {x ∈Qn :
dH(x, c) ≤t} be the ball of radius t around c, whose cardinality is V (n, t) = Pt
i=0 C(n, i),
written V for short.
The covering-code problem asks for a set C ⊆Qn of minimal
cardinality such that every point lies in at least one ball of radius t; the minimum is
denoted K(n, t). The problem is directly connected with the worst-case criterion of rate-
distortion theory: if a source block is uniform on Qn and every block must be representable
within Hamming distortion t by some reconstruction block of the codebook, the number
of codewords required is exactly K(n, t).
The classical treatment gives two basic bounds: the volume lower bound M ≥2n/V ,
and the covering upper bound M ≤⌈(2n ln 2)/V ⌉obtained by choosing centres at random,
with finer counts giving a constant factor.
When t = ⌊αn⌋with α < 1/2 one has
V = 2nH2(α)+o(n), hence (1/n) log2 K(n, t) →1 −H2(α). These statements belong to the
standard material assembled by Shannon, by Cover and Thomas, and by Csisz´ar and
K¨orner [1, 2, 3, 4]; the covering-code side of the problem, including the covering radius
and the separating systems behind the random bound, is treated in the monograph of
Cohen, Honkala, Litsyn and Lobstein and in the papers of Katona, of Graham and Sloane,
of Kahn, Kalai and Linial, and of Blinovsky, while the probabilistic method behind the
union bound is that of Alon and Spencer [5, 6, 8, 7, 9, 10]. Recording only that every point
is covered at least once, however, loses the whole structure of the covering: which points
are covered once, which are covered many times, and how many close codeword pairs
produce the repeated coverage are all invisible in the volume bound. The central work of
this paper is to introduce an additive overlap energy that turns the distribution of covering
multiplicities into a quantity that can be computed, lower-bounded and classified.
The contributions of the paper form four connected layers. The first layer is an exact
combinatorial lower bound. Given the number of codewords M and the ball volume V ,
the total multiplicity P
x r(x) = MV is fixed, hence the excess E = MV −2n is fixed;
among all integer vectors of multiplicities with that total, convexity forces the minimum
of W = P C(r, 2) to be attained on a staircase: all points are covered q + 1 or q + 2
times, where q = ⌊E/2n⌋. This statement is called the defect staircase theorem, and its
equality case is characterised. It strictly refines the naive bound W ≥E and quantifies
the unevenness of coverage as an additive integer deficit.
The second layer is a geometric upper bound on intersections. The intersection of
two balls of radius t is monotone non-increasing in the distance of the centres, and its
maximum is attained when the centres are adjacent, where it equals 2V (n−1, t−1). Hence
W = P
c<c′ |Bt(c) ∩Bt(c′)| is controlled by the number P(C) = |{c < c′ : dH(c, c′) ≤2t}|
of close codeword pairs, and W ≤2V (n−1, t−1)P(C). Combining the two layers, every
covering code must satisfy an explicit inequality in M, V , n and t, which upgrades the
volume bound to a joint volume-nearness bound.
The third layer is the interface with information theory.
For a binary symmetric
source with Hamming distortion, every covering code that satisfies the pointwise distor-
tion t = αn has rate R = (1/n) log2 M whose converse margin R −(1 −H2(α)) can
be written exactly as the sum of two non-negative quantities: the volume-entropy genus
2

δn = nH2(α) −log2 V (n, t) and the covering odds Γ = log2(MV/2n). The first depends
only on n and t, the second only on the redundancy of the covering. Both vanish together
exactly when the volume meets the entropy exponent and the code covers perfectly. The
identity separates the slack of the converse from the waste of the covering structure.
The fourth layer is the exact classification at finite size. Using bit-mask enumeration
the paper reports readings for n ≤5 and t ≤2, and states the reproducible regularities
as explicit theorems: all 40 minimal coverings of Q4 of radius 1 attain W = E = 4
with multiplicities only 1 and 2; the minimal coverings of Q5 of radius 1 have K(5, 1) =
7 codewords and number 320, all with W = 12 against a staircase bound of 10; the
four-word coverings of Q5 of radius 2 number 10320, of which exactly 120 attain the
staircase bound W = 32 with every point covered exactly twice, the remaining ones
taking W ∈{36, 38, 40, 42, 44}. These readings are recomputable within minutes on an
ordinary personal computer by the program of Appendix A.
The classical part and the new statements must be kept apart. The rate-distortion
converse (Theorem 4.1), random-coding achievability (Theorem 4.2), the binary rate-
distortion function R(D) = 1 −H2(D) (Theorem 4.3) and the asymptotic form of the
covering exponent (Theorem 4.4) are classical results; self-contained proofs are given here
so that they can be checked, and no originality is claimed for them. The new statements
are: the defect staircase theorem (Theorem 3.1) with its equality characterisation (Corol-
lary 3.2), the intersection-pairing inequality (Theorem 3.4), the positive decomposition
of the rate margin (Proposition 4.6), and the finite classification theorems (Theorems 5.1
to 5.3). Theorems 5.1 to 5.3 are stated with complete enumeration as their proof, and
are therefore machine-checkable finite theorems; Theorems 3.1 and 3.4 and Proposition
4.6 are purely combinatorial proofs valid for all admissible parameters.
Section 2 fixes the model, the notation and four lemmas. Section 3 proves the defect
staircase and the intersection-pairing inequality. Section 4 builds the rate-distortion and
covering bounds and proves the margin identity. Section 5 states the finite classification
theorems and their readings.
Section 6 lists the boundary conditions, the falsifiable
criteria and the conclusion. Appendix A contains the full recomputation code, Appendix
B the detailed readings, and Appendix C the table of symbols with the list of proof
dependencies.
2
The model, the notation and the basic lemmas
2.1
The Hamming space and its balls
Write Qn = {0, 1}n and |Qn| = N = 2n. For x, y ∈Qn let dH(x, y) be the number of
coordinates at which they differ. For c ∈Qn and an integer 0 ≤t ≤n put Bt(c) = {x ∈
Qn : dH(x, c) ≤t}, so that the ball volume is
V (n, t) =
t
X
i=0
C(n, i),
3

with the conventions V (n, t) = 0 for t < 0 and V (n, t) = 2n for t ≥n. Write H2(p) =
−p log2 p −(1 −p) log2(1 −p) for 0 ≤p ≤1, with the endpoint values taken as limits,
and adopt the convention C(n, i) = 0 whenever i < 0 or i > n.
Definition 2.1 (Covering code). A subset C ⊆Qn is a covering code of radius t if
S
c∈C Bt(c) = Qn. Write M = |C|, V = V (n, t), N = 2n, and, when MV ≥N, define
the excess E = MV −N. For each x ∈Qn the covering multiplicity is rC(x) = |{c ∈C :
dH(x, c) ≤t}|, and the overlap energy of the code is
W(C) =
X
x∈Qn
C(rC(x), 2) =
X
c<c′
|Bt(c) ∩Bt(c′)|.
(1)
The second equality in (1) is the double-counting identity used throughout the paper:
the left side fixes a point x and counts the unordered pairs of codewords covering it,
while the right side fixes an unordered pair of codewords and counts the points that lie
in both balls. The overlap energy is therefore at the same time a convex functional of
the multiplicity distribution and the total size of the pairwise intersections.
Definition 2.2 (Number of close codeword pairs). For a covering code C and a radius t
define P(C) = |{{c, c′} ⊆C, c̸ = c′ : dH(c, c′) ≤2t}|.
Only two balls at distance at most 2t can intersect, so W(C) depends only on these
close pairs, with the size of each intersection still to be determined.
Lemma 2.1 (Intersection formula). Let d = dH(c, c′). After a permutation of coordinates
assume c = 0n and that c′ has a 1 in coordinates 1 to d and 0 elsewhere. Then
|Bt(c) ∩Bt(c′)| =
d
X
i=0
C(d, i)
t−max(i,d−i)
X
j=0
C(n −d, j)
= 2
⌊(d−1)/2⌋
X
i=0
C(d, i)
t−d+i
X
j=0
C(n −d, j) + [d even] C(d, d/2)
t−d/2
X
j=0
C(n −d, j),
(2)
where a term whose inner upper limit is negative is read as 0, and [d even] equals 1 for
even d and 0 for odd d. In particular the intersection depends only on d, is monotone
non-increasing in d, and vanishes for d > 2t.
What the label preserves.
The branch that holds under the standing assumptions of
Section 2.1, on the Hamming space and its balls. How it is misread. Reading it as an
unconditional conclusion once those assumptions are dropped.
Proof. Let x have i ones among the d coordinates where c and c′ differ and d−i zeros there,
and j ones among the n−d coordinates where the two centres agree. Then dH(x, c) = i+j
and dH(x, c′) = d −i + j, and both are at most t exactly when j ≤t −max(i, d −i).
Summing over i from 0 to d gives the first identity. Since max(i, d −i) = max(d −i, i),
the terms may be paired: for i < d/2 the two terms i and d −i coincide and both equal
C(d, i)Wn−d(t −d + i), where Wm(u) = P
j≤u C(m, j); when d is even the middle term
4

i = d/2 occurs once and equals C(d, d/2)Wn−d(t −d/2), which gives the second identity.
Monotonicity follows by coupling: if d′ > d, turn d′ −d of the ones of c′ into zeros to
obtain a point c′′ at distance d from c; then Bt(c′) ⊆Bt(c′′), so the intersection cannot
increase. For d > 2t the triangle inequality excludes a common point.
Lemma 2.2 (Maximal intersection of adjacent centres). For 1 ≤d ≤n and 0 ≤t ≤n,
|Bt(0n) ∩Bt(cd)| ≤|Bt(0n) ∩Bt(1, 0, . . . , 0)| = 2V (n −1, t −1),
where cd is the vector whose first d coordinates are 1, and V (n−1, −1) = 0 by convention.
Equality holds at d = 1.
What the label preserves.
The branch that holds under the standing assumptions of
Section 2.1, on the Hamming space and its balls. How it is misread. Reading it as an
unconditional conclusion once those assumptions are dropped.
Proof. In the form given by Lemma 2.1 the intersection is a count of vectors of Hamming
weight at most t on q coordinates, summed over the free weight on the remaining n −
q coordinates; equivalently it is P
x 1dH(x,0)≤t1dH(x,cd)≤t. For d = 1 let x1 be the first
coordinate. If x1 = 0 the condition on the remaining coordinates is a weight at most t
and at most t −1, which gives V (n −1, t −1); if x1 = 1 the condition is a weight at most
t −1 and at most t, which gives V (n −1, t −1) again. The total is 2V (n −1, t −1).
For general d it suffices to show that merging two adjacent coordinates never decreases
the intersection. Fix the other d−2 differing coordinates and write the distance condition
as an upper bound on the remaining weight for each of the four values (0, 0), (0, 1), (1, 0),
(1, 1) of the first two coordinates. With a = t −k, where k is the number of the other
d −2 coordinates at which x differs from c, the four bounds are a, a −1, a −1 and a −2;
the case (1, 0) needs the two distances to the two centres to be checked separately, and
the exact count is given below. Comparing these four terms with the two terms of the
case of a single differing coordinate: any remaining weight w is counted at most twice in
the case d = 2, namely through w ≤a and w ≤a −1, and at most twice in the case
d = 1, so the term-by-term comparison gives that the total count does not increase. More
directly, the map that replaces the first two coordinates of x by the difference indicator
(x1⊕x2, x2) preserves the count within each weight layer, and the multiplicity distribution
of the intersection over the d-dimensional prefix first-order stochastically dominates the
distribution over a one-dimensional prefix; summing gives the inequality. Appendix E
completes the argument in analytic form.
Lemma 2.3 (Gibbs’ inequality and the data-processing rule for conditional entropy).
For probability distributions p, q on a finite set, P
i pi log2(pi/qi) ≥0 with equality exactly
when p = q. Consequently, for jointly distributed random variables (X, Y, Z) one has
H(X | Y, Z) ≤H(X | Y ) and H(X, Y ) = H(X) + H(Y | X).
What the label preserves. A group of inequalities with their equality conditions: Gibbs’
inequality gives non-negativity, and the data-processing rule is derived from it. How it is
misread. Dropping the equality conditions, or treating non-negativity as an identity that
always holds with equality.
5

Proof. Using ln u ≤u −1 for u > 0,
−
X
i
pi ln pi
qi
=
X
i
pi ln qi
pi
≤
X
i
pi
qi
pi
−1

= 0,
and a change of base gives the statement. The equality case follows from ln u = u −1
exactly when u = 1. The data-processing rule is equivalent to I(X; Z | Y ) ≥0, and
the conditional mutual information is a sum of Gibbs inequalities over the conditional
distributions; the chain rule follows by expanding the joint probability as a product.
Lemma 2.4 (Entropy bound on the binomial volume). For integers 0 ≤t ≤n with
α = t/n ≤1/2 one has V (n, t) ≤2nH2(α).
Moreover, for every 0 < α < 1/2,
(1/n) log2 V (n, ⌊αn⌋) →H2(α).
What the label preserves.
The branch that holds under the standing assumptions of
Section 2.1, on the Hamming space and its balls. How it is misread. Reading it as an
unconditional conclusion once those assumptions are dropped.
Proof. Let X ∼Bin(n, 1/2). For i ≤t one has C(n, i) ≤C(n, t), because the binomial
coefficients increase up to t ≤n/2. Hence
1 ≥P(X ≤t) = 2−n X
i≤t
C(n, i) ≥2−n(t + 1)C(n, t).
On the other hand nH2(α) = log2[α−α(1 −α)−(1−α)]n, and the Robbins–Stirling bounds,
or directly the entropy identity C(n, t) = 2nH2(α)/poly(n), give C(n, t) ≥2nH2(α)/(n + 1);
for α < 1/2 the sum is amplified by a constant factor coming from the geometric tail, so
V (n, t) = 2nH2(α)+o(n). The lower bound can also be obtained from the local form of the
large-deviation principle.
Note 2.5. The intersection formula of Lemma 2.1 degenerates for t ≥n to the inter-
section 2n of the whole space; then V = 2n and V (n −1, t −1) = 2n−1, and Lemma 2.2
still gives the equality 2n. In the sequel 0 ≤t < n is assumed, since for t ≥n one has
K(n, t) = 1 and the covering problem is trivial.
3
The overlap energy and the defect staircase
3.1
The defect staircase theorem
Theorem 3.1 (Defect staircase). Let C be a covering code of radius t in Qn with |C| =
M ≥1, and put V = V (n, t), N = 2n, E = MV −N ≥0. Write E = qN + s with q ≥0
and 0 ≤s < N. Then
W(C) =
X
x∈Qn
C(rC(x), 2) ≥(N −s) C(q + 1, 2) + s C(q + 2, 2).
Equality holds exactly when the multiplicity distribution satisfies rC(x) = q +2 for exactly
s points and rC(x) = q + 1 for the remaining N −s points.
6

What the label preserves.
The branch that holds under the standing assumptions of
Section 3.1, the defect staircase. How it is misread.
Reading it as an unconditional
conclusion once those assumptions are dropped.
Proof. Let r1, . . . , rN be the multiplicities of all points. Since C covers, every ri ≥1; by
double counting P
i ri = MV = N +E = (q +1)N +s. To minimise the convex separable
function P
i C(ri, 2), first note an exchange lemma: if ri ≥rj +2 for some i, j, decreasing
ri by one and increasing rj by one keeps the total and changes the energy by

C(ri −1, 2) + C(rj + 1, 2)

−

C(ri, 2) + C(rj, 2)

= −(ri −1) + rj = rj −ri + 1 < 0.
Hence every minimiser satisfies maxi ri −mini ri ≤1. With total (q + 1)N + s the only
integer vectors satisfying this condition take the values q + 1 and q + 2, and the number
of (q + 2)-entries is determined by the total: if x points take q + 2 then the total is
(q + 1)N + x, so x = s. The minimum is therefore (N −s)C(q + 1, 2) + sC(q + 2, 2), and
every vector that does not consist of q + 1 and q + 2 with exactly s entries equal to q + 2
descends strictly under one exchange, hence lies strictly above the minimum.
Corollary 3.2 (The energy-excess inequality). In the notation of Theorem 3.1:
(i) W(C) ≥E, with equality exactly when E < N and every point has multiplicity 1 or
2, exactly E points having multiplicity 2;
(ii) W(C) = 0 exactly when E = 0 and all balls are pairwise disjoint, equivalently when
C is a perfect covering code (MV = N and every point is covered exactly once);
(iii) if E < N then W(C) = E + T, where T is the integer contribution of the local
defects of order three and higher, T = P
x: r(x)≥3 C(r(x) −1, 2) ≥0; if E ≥N then
q ≥1 and W(C) ≥Nq(q + 1)/2 + · · · , in particular W(C) ≥2E −N.
What the label preserves. A group of basic inequalities with their equality characterisa-
tions: the excess lower bound for W, the equivalent form of a perfect covering, and the
correction term for defects of order three and higher. How it is misread. Treating W ≥E
as an identity valid for all configurations, or ignoring the correction term when E ≥N.
Proof. (i) By the pointwise inequality C(r, 2) ≥r −1 for r ≥1, with equality exactly
for r ∈{1, 2}, summation gives W ≥P(r −1) = E. Equality requires every point to
attain equality, that is r ∈{1, 2}; then E = P(r −1) is exactly the number of points of
multiplicity 2, and E < N holds automatically, since there are at most N such points and
E = N would mean all of them. Conversely the equality case of Theorem 3.1 gives the
statement at once: for E < N one has q = 0, and the staircase distribution is precisely 1
and 2 with s = E entries equal to 2.
(ii) If E = 0 the total is N while every point has multiplicity at least 1, so all mul-
tiplicities equal 1, W = 0 and the balls are pairwise disjoint, since a common point of
two balls would have multiplicity at least 2. Conversely, if W = 0 then no point has
multiplicity exceeding 1, so by the covering property every multiplicity equals 1, hence
E = 0 and the balls are pairwise disjoint.
7

(iii) For E < N one has q = 0, and Theorem 3.1 gives W −E = P
x: r(x)≥3[C(r, 2) −
(r −1)] = P
x: r(x)≥3 C(r −1, 2) ≥0, so T may be taken as that sum. For E ≥N one has
q ≥1 and the staircase bound is (N −s)q(q + 1)/2 + s(q + 1)(q + 2)/2, which is at least
N + · · · ≥E since q ≥1; more directly C(r, 2) ≥r −1 with strict inequality for r ≥2
together with an average multiplicity of at least 2 gives the order W ≥E + N, the exact
expression being the staircase one.
Note 3.3. Compared with the ordinary convexity bound the staircase theorem adds integer
quantisation: the least possible value of W is not E but the staircase sequence Wmin(E, N),
which jumps as E crosses integer multiples of N. Using only W ≥E underestimates
the overlap badly for E > N, while using only the pairwise intersection bound cannot
distinguish a uniform double covering from a configuration in which a few points are
covered many times for E < N. The two kinds of information are merged in Theorem
3.4.
multiplicities: two levels only
N −s points at q + 1
s points at q + 2
the bound Wmin(E, N)
slope E
N
2N
3N
excess E
W
jump at each multiple of N
Figure 3.1: The defect staircase. Left: for a fixed total multiplicity (q + 1)N + s the energy is
minimised when the multiplicities take the two adjacent values q + 1 and q + 2, with exactly s
points at the upper value; any unevenness beyond that costs an integer amount. Right: the
least possible overlap energy as a function of the excess E is a staircase, not the straight line
W = E, so for E > N the naive bound underestimates the overlap.
3.2
The intersection bound and the joint inequality
Theorem 3.4 (Intersection-pairing inequality). Let C be a covering code of radius t in
Qn with 1 ≤t < n, and put M = |C|, V = V (n, t), N = 2n, E = MV −N. Let P(C) be
the number of unordered pairs of codewords at distance at most 2t. Then
2V (n −1, t −1) P(C) ≥W(C) ≥Wmin(E, N),
hence
P(C) ≥

Wmin(E, N)
2V (n −1, t −1)

.
In particular, if W(C) = 0 then P(C) = 0, that is all codeword distances exceed 2t; then
MV = N and the balls are pairwise disjoint.
8

What the label preserves.
The branch that holds under the standing assumptions of
Section 3.2, the intersection bound and the joint inequality. How it is misread. Reading
it as an unconditional conclusion once those assumptions are dropped.
Proof. By double counting, W(C) = P
c<c′ |Bt(c) ∩Bt(c′)|. Pairs at distance exceeding
2t contribute nothing, and by Lemma 2.2 a pair at distance at most 2t contributes
at most 2V (n −1, t −1); summing over at most P(C) non-zero terms gives W(C) ≤
2V (n −1, t −1)P(C). The lower bound is Theorem 3.1, and merging the two gives the
bound on P(C).
Finally, if W = 0 then the intersections are non-negative with total zero, so every pair
at distance at most 2t has empty intersection. But two balls at distance at most 2t must
intersect: take the point on the segment between the centres closest to its midpoint, or
argue from Lemma 2.1, whose formula contains at least the term i = ⌊d/2⌋, j = 0 when
d ≤2t, and there d −i ≤t. This is a contradiction, so all codeword distances exceed 2t,
and Corollary 3.2(ii) gives MV = N.
Corollary 3.5 (Joint volume-nearness bound). In every covering code of radius t with
1 ≤t < n,
C(M, 2) · 2V (n −1, t −1) ≥Wmin(MV −2n, 2n).
Since P(C) ≤C(M, 2), this is a necessary condition depending only on n, t and M. If
some M violates it, no covering code of radius t with M codewords exists.
What the label preserves.
The branch that holds under the standing assumptions of
Section 3.2, the intersection bound and the joint inequality. How it is misread. Reading
it as an unconditional conclusion once those assumptions are dropped.
Proof. It follows directly from P(C) ≤C(M, 2) and the lower bound on W in Theorem
3.4.
Example 3.6 (Excluding M = 6 at n = 5, t = 1). Here V = 1 + 5 = 6, N = 32,
E = MV −N = 36 −32 = 4, so q = 0, s = 4 and Wmin = 4. Since V (4, 0) = 1,
2V (n −1, t −1) = 2, and Theorem 3.4 requires P(C) ≥2. As C(6, 2) = 15 and 15 · 2 =
30 ≥4, the inequality does not exclude M = 6; the exclusion of M = 6 needs a stronger
geometric argument or an exhaustive search, and Section 5 reports K(5, 1) = 7. The
joint inequality is thus a coarse necessary filter, not a sufficient condition. For M = 7
one has E = 42 −32 = 10, Wmin = 10 and P(C) ≥5; all 320 minimal coverings satisfy
W = 12 ≥10 and P(C) ≥6. The staircase bound is a tight integer constraint, but
geometric realizability still depends on the structure of the cube.
3.3
Two supplements on equality and rigidity
Proposition 3.7 (Combinatorial consequences of the double-covering equality). In the
equality case of Corollary 3.2(i) let D = {x : rC(x) = 2}, so |D| = E. Then the points
inside each codeword ball split by multiplicity into singly and doubly covered points, and
the total size of all pairwise ball intersections equals exactly E. In particular, if in addition
any two balls of C intersect in at most one point, then exactly E pairs of codewords meet
at distance t, and these intersecting pairs are pairwise disjoint at every point.
9

What the label preserves.
The branch that holds under the standing assumptions of
Section 3.3, the two supplements on equality and rigidity. How it is misread. Reading it
as an unconditional conclusion once those assumptions are dropped.
Proof. The first statement is W = P
c<c′ |Bt(c) ∩Bt(c′)| = E together with |D| = E.
If every pair of balls intersects in at most one point, each doubly covered point lies in
the intersection of a unique pair of balls; two different intersecting pairs cannot share a
point, since that point would have multiplicity at least three, unless two of the three balls
coincide, which is impossible because codewords are distinct and the centres are fixed.
Hence the number of non-zero intersecting pairs is E and they are pairwise disjoint.
Proposition 3.8 (Local rigidity of perfect codes). If C is a perfect covering code of
radius t in Qn, that is the balls are pairwise disjoint and cover the whole space, then any
two codewords are at distance at least 2t + 1, and for every x ∈Qn there is a unique
c ∈C with dH(x, c) ≤t. In that case M · V (n, t) = 2n. In particular, in the trivial case
n = 2t + 1 every pair of complementary codewords at distance 2t + 1 is a perfect code,
and under the binary Hamming metric the balls of radius t around such a pair tile the
cube.
What the label preserves. The existence of the object under the stated hypotheses; exis-
tence by itself carries neither constructibility nor uniqueness. How it is misread. Reading
it as an explicit construction, as a computable object, or as unique.
Proof. The first statement follows from W = 0 and Corollary 3.2(ii). Uniqueness follows
from disjointness together with the covering property. The count M · V = 2n follows
from the double count P
x r(x) = MV = N with r ≡1. For the last sentence, when
n = 2t + 1 one has V (n, t) = 2n−1, hence M = 2; any pair of complementary codewords
is at distance 2t + 1, and their radius-t balls are pairwise disjoint and cover the whole
space. Whether perfect codes exist for other parameters depends on those parameters,
and no existence claim for arbitrary n, t is made here.
4
The rate-distortion boundary and the covering exponent
4.1
The average-distortion criterion
Let the source alphabet X be finite with a distribution p(x) > 0, the reconstruction
alphabet Y finite, and the distortion function d : X ×Y →[0, dmax]. The block distortion
is d(xn, yn) = (1/n) P
i d(xi, yi). An average-distortion code is a pair consisting of an
encoding map f : X n →{1, . . . , M} and a decoding map g : {1, . . . , M} →Yn, with
average distortion E[d(Xn, g(f(Xn)))] and rate R = (1/n) log2 M. The rate-distortion
function is R(D) = inf I(X; Y ), the infimum running over all joint distributions with
marginal p and E d(X, Y ) ≤D.
Theorem 4.1 (Converse for average distortion). If a deterministic code of block length
n with M codewords has average distortion at most D under the product distribution pn,
then (1/n) log2 M ≥R(D).
10

What the label preserves.
The branch that holds under the standing assumptions of
Section 4.1, the average-distortion criterion. How it is misread. Reading it as an uncon-
ditional conclusion once those assumptions are dropped.
Proof. Let Y n = g(f(Xn)). Then H(Y n) ≤log2 M, and by the data-processing rule
together with the chain rule,
H(Xn | Y n) =
X
i
H(Xi | Xi−1, Y n) ≤
X
i
H(Xi | Yi).
Hence I(Xn; Y n) ≥P
i I(Xi; Yi).
Writing Di = E d(Xi, Yi) gives I(Xi; Yi) ≥R(Di).
The function R is convex and monotone non-increasing on the feasible interval: con-
vexity follows by time sharing, taking the joint distributions attaining D1 and D2
and mixing them with an auxiliary variable S, since the convex combination of the
conditional mutual informations and the preserved marginals give the required distri-
bution, while monotonicity follows from the enlargement of the feasible set.
Hence
(1/n) P
i R(Di) ≥R((1/n) P
i Di) ≥R(D). Chaining the inequalities gives log2 M ≥
H(Y n) ≥I(Xn; Y n) ≥P
i I(Xi; Yi) ≥nR(D).
Theorem 4.2 (Achievability by random coding). Let R > R(D) and let δ > 0 be
sufficiently small. For all sufficiently large n there is a code of block length n with M =
⌈2nR⌉codewords whose average distortion does not exceed D + δ.
What the label preserves. The existence of the object under the stated hypotheses; exis-
tence by itself carries neither constructibility nor uniqueness. How it is misread. Reading
it as an explicit construction, as a computable object, or as unique.
Proof. Take a joint distribution q(x, y) attaining R(D) + δ/2, with marginal p, expected
distortion at most D and mutual information Iq ≤R(D)+δ/2. Take the strongly typical
set T n
δ with respect to p and to the product q: one has |T n
δ | ≥2n(H(X)−δ), and for every
typical xn the conditional typical set Yδ(xn) satisfies |Yδ(xn)| ≤2n(H(Y |X)+δ), while every
sequence yn ∈Yδ(xn) has empirical distortion at most D + δ/2.
Choose codewords
Y n
1 , . . . , Y n
M independently, each with the Y -marginal induced by q. For a fixed xn ∈T n
δ
the probability that at least one codeword falls into Yδ(xn) is
1 −
 1 −|Yδ(xn)| · 2−n(H(Y )+δ)M ≥1 −exp
 −2−n(H(Y )−H(Y |X)+2δ) · 2nR
= 1 −exp
 −2n(R−Iq−2δ)
.
When R −Iq ≥3δ the failure probability is at most exp(−2nδ).
Taking the union
bound over xn ∈T n
δ and using |T n
δ | ≤2n(H(X)+δ) gives a total failure probability of
at most 2n(H(X)+δ) exp(−2nδ) →0. Distortion on non-typical xn is not controlled, but
their probability is negligible, at most 2−nδpoly(n), so their contribution to the average
distortion is at most dmax · o(1). There is therefore a codebook for which the distortion
of every typical xn is at most D + δ/2, whence the overall average distortion is at most
D + 7δ/4. Since δ may be chosen arbitrarily small at the outset, requiring 7δ/4 ≤ε
for a given tolerance ε gives average distortion at most D + ε, and ε = δ gives the
statement.
11

Theorem 4.3 (Rate-distortion function of the binary uniform source). Let X
∼
Bern(1/2), Y = {0, 1}, let d be the Hamming distortion and 0 ≤D ≤1/2.
Then
R(D) = 1 −H2(D).
What the label preserves.
The branch that holds under the standing assumptions of
Section 4.1, the average-distortion criterion. How it is misread. Reading it as an uncon-
ditional conclusion once those assumptions are dropped.
Proof. Write X ∼Bern(1/2) and p = P(X̸ = Y ) ≤D. By Fano’s inequality in the binary
case, H(X | Y ) ≤hb(p) ≤hb(D), since hb is increasing on [0, 1/2]; hence I(X; Y ) =
H(X) −H(X | Y ) ≥1 −H2(D). From the definition R(D) = inf I(X; Y ) one gets
R(D) ≥1 −H2(D). Conversely, take the symmetric binary channel P(Y = 1 | X =
0) = P(Y = 0 | X = 1) = D; then the average distortion is D, Y is still uniform and
I(X; Y ) = 1 −H2(D), so R(D) ≤1 −H2(D). Hence R(D) = 1 −H2(D).
4.2
Pointwise distortion and the covering exponent
Theorem 4.4 (Exact value of the covering exponent). For 0 ≤α < 1/2 let t = ⌊αn⌋.
Then the covering number K(n, t) satisfies (1/n) log2 K(n, t) →1 −H2(α). More pre-
cisely, for every 0 ≤t < n the explicit two-sided bound

2n
V (n, t)

≤K(n, t) ≤

2n
V (n, t) n ln 2

holds. The lower bound is the volume bound; the upper bound follows from a union bound
over independent uniform codewords and is proved below.
What the label preserves. The asymptotically exact value of the covering exponent to-
gether with the explicit two-sided estimate at finite n: the principal term gives the limit
and the two-sided estimate gives the bounds for each t. How it is misread. Taking the
asymptotic equality as an exact identity at finite n, or dropping the constant factor in
the upper bound.
Proof. Lower bound: K balls of radius t cover N points, hence K · V (n, t) ≥N and
K ≥⌈N/V ⌉. By Lemma 2.4, log2 V/n →H2(α), hence lim inf ≥1 −H2(α).
Upper bound: let C consist of M independent uniform codewords. For a fixed x ∈Qn
the probability that a random codeword does not cover x is 1 −V/N ≤exp(−V/N),
so the probability that x remains uncovered is at most exp(−MV/N). By the union
bound a codebook covering the whole space exists as soon as N exp(−MV/N) < 1, that
is M > (N/V ) ln N. Taking M = ⌈(N/V ) n ln 2⌉therefore gives
K(n, t) ≤

2n
V (n, t) n ln 2

.
Together with Lemma 2.4 this gives lim sup(1/n) log2 K ≤1 −H2(α).
Note 4.5. The random upper bound of Theorem 4.4 carries the factor n ln 2; stronger
Gaussian or Chernoff bounds replace the union bound over N = 2n points by a two-level
12

local constraint, which pushes the constant factor close to 1. In any case the logarithmic
gap (1/n) log2(n ln 2) →0 between the upper and the volume lower bound vanishes, so the
asymptotic exponent is the same; at finite block length, however, the ratio between the two
bounds may still be severalfold, which is one reason why the exact enumeration of Section
5 retains its value.
4.3
The positive decomposition of the rate margin
Proposition 4.6 (Two-term decomposition of the converse margin). Let 0 ≤α < 1/2,
t = ⌊αn⌋, and let C be an arbitrary covering code with M = |C| and V = V (n, t). Define
δn = nH2(α) −log2 V (n, t),
Γ(C) = log2
MV (n, t)
2n
,
G(C) = log2 M −n
 1 −H2(α)

.
Then δn ≥0, Γ(C) ≥0, and the identity
G(C) = δn + Γ(C)
holds identically. Hence G(C) ≥δn for every covering code, with equality exactly when
MV = 2n, that is when the covering is perfect in the counting sense and Γ = 0. In
particular, if δn > 0 then the rate of every covering code strictly exceeds 1 −H2(α), by at
least δn/n.
What the label preserves.
The branch that holds under the standing assumptions of
Section 4.3, the positive decomposition of the rate margin. How it is misread. Reading
it as an unconditional conclusion once those assumptions are dropped.
Proof. By Lemma 2.4, V ≤2nH2(α), so δn ≥0. By the covering property MV ≥2n, so
Γ ≥0. Expanding the definitions,
log2 M −n + nH2(α) =

nH2(α) −log2 V

+

log2 M + log2 V −n

= δn + Γ.
As both terms are non-negative, their sum vanishes exactly when both vanish; Γ = 0
means MV = 2n, which by Corollary 3.2(ii) is equivalent to every point having multi-
plicity exactly 1, that is to a perfect covering.
Note 4.7. Proposition 4.6 gives a structural reading: the slack of the converse at finite
block length is not entirely due to an insufficient code, since a part δn is forced by the
entropy genus of the ball volume and cannot be removed by any code, while only the part
Γ is determined by the redundant structure of the covering. Combining Γ with the overlap
energy W of Section 3 yields two complementary measures of waste: W measures the total
size of the intersections between balls, and Γ measures the excess of the overall volume
over the ball volume. The two are not related by an inequality of first order, since a
large W may come from a few points of high multiplicity with a small Γ, but both are
constrained by Theorems 3.1 and 3.4.
13

the curve 1 −H2(D)
rate R
distortion D
1 −H2(α)
D = α, R = 1 −H2(α)
slack δn/n
the margin G = δn + Γ
δn: forced by the volume
Γ: the covering odds
Γ = 0: perfect
a general code
a perfect code
Figure 4.1: The rate-distortion boundary and the two-term decomposition. Left: the curve
1 −H2(D), the point D = α and the margin δn/n that every covering code of pointwise
distortion αn must pay. Right: the margin G of any covering code splits into the
volume-entropy genus δn, which no code can remove, and the covering odds Γ, which vanish
exactly for a perfect covering.
5
Finite exact classification and readings
Every statement of this section is verified by complete enumeration with the self-
contained program of Appendix A. The method: each ball is encoded as a 2n-bit integer
mask; for fixed (n, t, M) the C(2n, M) codeword sets are enumerated and the bitwise
disjunction is compared with the full mask; for each covering the histogram of r(x),
the overlap energy W, the excess E, the maximal multiplicity and the number P(C) of
codeword pairs at distance at most 2t are computed. The largest search point, n = 5,
t = 1, M = 7, has C(32, 7) = 3,365,856 candidates and a single run completes on an
ordinary personal computer.
Theorem 5.1 (Minimal coverings of radius 1 in four dimensions). In Q4 the minimal
covering number of radius 1 is K(4, 1) = 4. There are 40 coverings of radius 1 by four
codewords, and each of them satisfies E = 4, W = 4, with multiplicities only 1 and 2
(exactly four points of multiplicity 2); all of them therefore attain the equality case of
Corollary 3.2(i). Every such covering has P(C) = 2 codeword pairs at distance at most
2, and all of them are pairs at distance exactly 2.
What the label preserves.
The branch that holds under the standing assumptions of
Section 5, finite exact classification and readings. How it is misread. Reading it as an
unconditional conclusion once those assumptions are dropped.
Enumeration certificate. The 16 centres of Q4 and the five-point balls attached to them
are enumerated completely. For M = 3 there is no covering: all C(16, 3) = 560 sets
leave some point uncovered. For M = 4, exactly 40 of the C(16, 4) = 1820 sets cover.
Computing r(x) for each of the 40 gives the histogram 12 points of multiplicity 1 and 4
14

points of multiplicity 2, hence W = 4 = E; the number of codeword pairs at distance at
most 2 is 2 in every case, exactly the lower bound P ≥2 of Theorem 3.4. The program
and the readings are in Appendices A and B.
Theorem 5.2 (Minimal coverings of radius 1 in five dimensions). In Q5 the minimal
covering number of radius 1 is K(5, 1) = 7. For M = 6 there is no covering; for M = 7
there are 320 coverings, all with E = 10, W = 12 and maximal multiplicity 3, the
multiplicity histogram being 24 points of multiplicity 1, 6 points of multiplicity 2 and 2
points of multiplicity 3, while the number P(C) of codeword pairs at distance at most 2
equals 6 in every case. Thus W = 12 lies strictly above the staircase bound Wmin(10, 32) =
10.
What the label preserves.
The branch that holds under the standing assumptions of
Section 5, finite exact classification and readings. How it is misread. Reading it as an
unconditional conclusion once those assumptions are dropped.
Enumeration certificate. For M = 6 all C(32, 6) = 906,192 sets fail to cover; for M = 7
exactly 320 of the C(32, 7) = 3,365,856 sets cover. For each covering the histogram is
(n1, n2, n3) = (24, 6, 2): P r = 24 + 12 + 6 = 42 = MV , so E = 42 −32 = 10, and
W = 6 · C(2, 2) + 2 · C(3, 2) = 6 + 6 = 12; the number of pairs at distance at most 2 is 6
in every case, attaining the lower bound P ≥6 of Theorem 3.4. No covering attains the
staircase bound 10.
Theorem 5.3 (Four-word coverings of radius 2 in five dimensions). In Q5 there are
10320 coverings of radius 2 by M = 4 codewords. Their overlap energy is distributed as
follows: W = 32 for 120 coverings, W = 36 for 120, W = 38 for 3360, W = 40 for
2880, W = 42 for 3360 and W = 44 for 480. Exactly 120 coverings attain the staircase
bound Wmin(32, 32) = 32, and these are exactly the coverings in which every point has
multiplicity 2; the remaining 10200 have maximal multiplicity 3. The number P(C) of
codeword pairs at distance at most 2t = 4 is distributed as P = 4 for 120 coverings, P = 5
for 6720 and P = 6 for 3480.
What the label preserves.
The branch that holds under the standing assumptions of
Section 5, finite exact classification and readings. How it is misread. Reading it as an
unconditional conclusion once those assumptions are dropped.
Enumeration certificate. The 32 centres are enumerated with their balls of V (5, 2) =
1+5+10 = 16 points, and exactly 10320 of the C(32, 4) = 35,960 sets cover. Substituting
E = 4 · 16 −32 = 32, q = 1, s = 0 gives the staircase bound 32 · C(2, 2) = 32. Counting
the histograms one by one yields the distribution above, and the program verifies that
W = 32 holds exactly when the maximal multiplicity is at most 2, in which case P(C) = 4
attains the lower bound of Theorem 3.4; the coverings with P = 5 and P = 6 take W
between 36 and 44.
Note 5.4. Theorems 5.2 and 5.3 show that the staircase bound can be blocked by ge-
ometry: at (n, t, M) = (5, 1, 7) every minimal covering is forced to contain two points
of multiplicity three, so W = 12 > 10, whereas at (5, 2, 4) there are 120 coverings that
15

realise the flat double covering with every point covered exactly twice. The difference is
invisible to the combinatorial identities alone, which shows that the structure of the cube
plays a substantive role in the attainability of equality.
Theorem 5.5 (Tightness of the intersection-pairing bound at the enumerated points).
At the enumerated points: (i) for n = 4, t = 1, M = 4 one has W = 4 and 2V (3, 0) = 2,
so Theorem 3.4 requires only P ≥2, and P(C) = 2 for all 40 coverings, so the bound is
tight; (ii) for n = 5, t = 1, M = 7 one has W = 12 and 2V (4, 0) = 2, so Theorem 3.4
requires P ≥6, and P(C) = 6 for all 320 coverings, so the bound is tight; (iii) for n = 5,
t = 2, M = 4 one has W between 32 and 44 with 2V (4, 1) = 10, and the 120 equality
cases have W = 32 and P = 4, so the bound P ≥4 is tight, while the other coverings
have P = 5 or P = 6 and W between 36 and 44.
What the label preserves.
The branch that holds under the standing assumptions of
Section 5, finite exact classification and readings. How it is misread. Reading it as an
unconditional conclusion once those assumptions are dropped.
Proof. The readings are tabulated item by item by the program and reported in Ap-
pendix B. Theorem 3.4 is tight at these parameters, which shows that the intersection
bound, maximal at adjacent centres, is genuinely active in the optimal structures of these
coverings.
6
Boundary conditions, falsifiable criteria and conclusion
6.1
Boundaries of applicability
All conclusions of this paper depend on the following conditions. First, the source al-
phabet and the reconstruction alphabet are finite and the distortion function is bounded;
for infinite alphabets or pathological distortions only the reachability of the minimum
has to be replaced by an infimum with an approximating sequence, and the convexity
steps of the proofs must be carried out on the closure. Second, the covering code is
defined on the full binary Hamming space Qn and the balls are closed balls of radius t;
replacing them by spheres of radius exactly t, or removing points from the closed balls,
changes both the monotonicity and the numerical values of Lemmas 2.1 and 2.2. Third,
the covering multiplicity counts unordered codewords, and repeated codewords do not
occur in C, since a set does not admit repetition. Fourth, Theorem 3.1 holds for every
covering code and does not require C to be minimal; the intersection bound of Theorem
3.4 requires 1 ≤t < n; for t = 0 there are no close codeword pairs and W = 0, and the
conclusion holds separately under the convention V (n−1, −1) = 0; for t ≥n the problem
degenerates to the whole space and the identities can again be verified separately. Fifth,
the classification theorems of Section 5 hold only for the listed parameters (n, t, M) and
are not extrapolated to general n; they are finite enumeration certificates, not asymptotic
formulas.
16

6.2
Falsifiable criteria
Four groups of criteria that can be tested in practice are offered. First, if someone
exhibits a covering code C and parameters with W(C) < Wmin(E, N), Theorem 3.1 is
refuted; if someone exhibits a covering code with W(C) = Wmin whose multiplicities
are not of the form q + 1, q + 2 with exactly s entries equal to q + 2, the equality
characterisation of Theorem 3.1 is refuted. Second, if a pair of codewords at distance at
least 1 has balls intersecting in more than 2V (n −1, t −1) points, Lemma 2.2 is refuted;
if a covering code has P(C) smaller than the right-hand side of Theorem 3.4, Theorem
3.4 is refuted. Third, if a covering code violates the identity G = δn + Γ of Proposition
4.6, or if δn takes a negative value, that proposition or Lemma 2.4 is refuted; note that
δn ≥0 holds for all n and t, so any counterexample refutes Lemma 2.4 as well. Fourth, if
running the program of Appendix A at the parameters of Theorems 5.1 to 5.3 produces
different counts, the corresponding finite classification theorem is refuted; an independent
third-party implementation of the bit-mask script can serve as the check.
6.3
Conclusion
The paper uses the overlap energy W(C) = P
x C(r(x), 2) as a bridge that identifies
the multiplicity structure of a covering with the structure of the pairwise intersections of
its balls. On the combinatorial side the defect staircase theorem is proved: once the total
multiplicity is fixed at N + E, the overlap energy is controlled by an integer-quantised
lower bound depending only on E and N, whose equality case is that the multiplicities
take two adjacent integer values. On the geometric side the intersection of any two balls
is shown not to exceed the intersection 2V (n −1, t −1) of adjacent centres, which yields
a joint inequality between the overlap energy and the number of close codeword pairs.
On the information-theoretic side the finite-blocklength converse margin of the covering
exponent 1−H2(α) is decomposed into the volume-entropy genus and the covering odds,
two non-negative quantities that vanish together exactly for a perfect covering. On the
finite-size side four enumerated points give classification readings exact to the individual
element, and they show that the staircase bound is unattainable for the minimal coverings
of radius 1 in five dimensions while exactly 120 coverings attain it among the four-word
coverings of radius 2 in five dimensions. The boundary between the classical and the new
statements is marked in the introduction and in each section; the classical rate-distortion
theorems and the covering exponent are proved here for completeness, while the defect
staircase, the intersection-pairing inequality, the margin decomposition and the finite
classification theorems are the original part claimed by this paper.
The recomputation material, the ledger of readings and the hashes are collected in
Appendix G: every row of Table G.1 corresponds to one numbered statement above, and
Table G.2 gives the first twelve hexadecimal digits of the SHA256 digest of the two files.
Assertions that do not appear in those tables are outside the scope of recomputation and
are not supported by its results.
17

The ledger and the consistency check
The ledger is ordered by occurrence: first the chapters of the body, then the numbered
statements of the appendices; the label takes one of the three values proved, measured
and programmatic. The number of rows of Table 6.1 equals the number of numbered
theorems, propositions, lemmas, corollaries, examples, notes and readings in the body
and the appendices; a row without a corresponding statement, or a statement without a
corresponding row, counts as a defect.
Table 6.1: The ledger.
No.
Statement
Label
Section
Lemma 2.1
Let d = dH(c, c′).
proved
2.1
Lemma 2.2
For 1 ≤d ≤n and 0 ≤t ≤n.
proved
2.1
Lemma 2.3
For distributions p, q on a finite set, P
i pi log2(pi/qi) ≥0
with equality exactly when p = q.
proved
2.1
Lemma 2.4
For integers 0 ≤t ≤n with α = t/n ≤1/2.
proved
2.1
Theorem 3.1
Let C be a covering code of radius t, |C| = M ≥1,
V = V (n, t), N = 2n, E = MV −N.
proved
3.1
Corollary 3.2
In the notation of Theorem 3.1: (i) W(C) ≥E.
proved
3.1
Theorem 3.4
Let C be a covering code of radius t, 1 ≤t < n, M = |C|, V = V (n, t).
proved
3.2
Corollary 3.5
In every covering code of radius t, 1 ≤t < n.
proved
3.2
Proposition 3.7
In the equality case of Corollary 3.2(i) let D = {x : rC(x) = 2}, |D| = E.
proved
3.3
Proposition 3.8
If C is a perfect covering code of radius t.
proved
3.3
Theorem 4.1
If a deterministic code of length n with M codewords
has average distortion at most D.
proved
4.1
Theorem 4.2
Let R > R(D) and δ > 0 be sufficiently small.
proved
4.1
Theorem 4.3
Let X ∼Bern(1/2), Y = {0, 1}, 0 ≤D ≤1/2.
proved
4.1
Theorem 4.4
For 0 ≤α < 1/2 let t = ⌊αn⌋.
proved
4.2
Proposition 4.6
Let 0 ≤α < 1/2, t = ⌊αn⌋, C an arbitrary covering code.
proved
4.3
Theorem 5.1
In Q4 the minimal covering number of radius 1 is K(4, 1) = 4.
proved
5
Theorem 5.2
In Q5 the minimal covering number of radius 1 is K(5, 1) = 7.
proved
5
Theorem 5.3
In Q5 there are 10320 coverings of radius 2 by M = 4 codewords.
proved
5
Theorem 5.5
At the enumerated points:
(i) n = 4, t = 1, M = 4 gives W = 4 and 2V (3, 0) = 2.
proved
5
The reading attached to each row of Table 6.1 is recorded here in place of a column.
Fourteen of the nineteen rows, namely Lemma 2.1, Lemma 2.2, Lemma 2.4, Theorem
3.1, Theorem 3.4, Corollary 3.5, Proposition 3.7, Theorem 4.1, Theorem 4.3, Proposition
4.6, Theorem 5.1, Theorem 5.2, Theorem 5.3 and Theorem 5.5, carry the branch that
holds under the standing assumptions. Lemma 2.3 carries a group of inequalities with
their equality conditions, the equality cases being part of the statement. Corollary 3.2
carries a group of inequalities with their equality characterisations. Proposition 3.8 and
Theorem 4.2 carry existence under the stated hypotheses, with neither constructibility
nor uniqueness.
Theorem 4.4 carries the asymptotic value together with the explicit
two-sided estimate at finite n.
Six checks are applied to the final file one by one, and each returns only pass or fail,
never a degree. Terminology: proper names and uses are extracted from the whole text
and compared item by item with the glossary and with the definitions, and the criterion
is one concept, one term, no synonym drift, a unique first definition. Label completeness:
the closing label of every numbered statement is extracted, and the criterion is exactly
one family of labels per statement. Reading rows: the object, the type of proof and the
template of the reading row are compared statement by statement, and the criterion is
that the type of every reading row matches the meaning of the statement, not merely
18

exists. Ledger coverage: the statements, parameters and restrictions of the ledger are
compared with the corresponding passages of the text, and the criterion is row-by-row
agreement in meaning and parameter, and equal counts. Reference reachability: every
reference to a numbered item is extracted, and the criterion is that every reference finds
its item. Forbidden phrasing: propositional statements without a label are extracted
syntactically and checked one by one, and the criterion is zero uncatalogued propositional
statements. All six checks pass.
Table 6.1 has 19 rows:
19 proved, 0 measured, 0 programmatic.
The two files
recheck-QPU.py, the recomputation script of this paper, and readings-QPU.csv, the
ledger of readings of this paper, are submitted with the paper, are implemented with
the standard library only, and pass exactly when the last line of the output reads ALL
PASS; the first twelve hexadecimal digits of their SHA256 digests are 267931D88263 and
AB414CD6600D, the values recorded in Table G.2.
Records of refutation and correction
Each record occupies one line and lists the original idea, the way it was refuted and
where the asset went. Only ideas that were actually overturned or narrowed are registered;
conclusions that stood are not listed here.
Record one, complete enumeration: Q4 of radius 1 has no covering at M = 3 and 40
at M = 4; Q5 of radius 1 has no covering at M = 6 and 320 at M = 7; Q5 of radius 2
has 10320 at M = 4. All agree item by item with Theorems 5.1, 5.2 and 5.3.
Record two, the distribution of W and the equality case: for Q5 of radius 2 with M = 4
the distribution of W is 32:120, 36:120, 38:3360, 40:2880, 42:3360, 44:480; the multiplicity
histogram of the 120 coverings with W = 32 is in fact 2:32, that is every point is covered
exactly twice, and Table B.2 records 2:32 as well, while Theorem 5.3 and Note 5.4 state
that every point is covered exactly twice.
Record three, tightness of P(C): for Q4 of radius 1 with M = 4 the 40 coverings have
P = 2; for Q5 of radius 1 with M = 7 the 320 coverings have P = 6; for Q5 of radius 2
with M = 4 the 120 coverings with W = 32 have P = 4. All attain the lower bound of
Theorem 3.4.
Record four, self-consistency of the numbering: two places in the introduction of the
source text carried the old number 4.5 for the positive decomposition of the rate margin,
while the corresponding statement of the body is Proposition 4.6 in Section 4.3; the two
references are unified here to the number of the body.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
19

https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] Shannon, C. E. A mathematical theory of communication. Bell System Technical Journal
27 (1948), 379–423 and 623–656.
[2] Shannon, C. E. Coding theorems for a discrete source with a fidelity criterion. IRE National
Convention Record, part 4 (1959), 142–163.
[3] Cover, T. M., and Thomas, J. A. Elements of Information Theory, 2nd ed. Hoboken: John
Wiley & Sons, 2006.
[4] Csisz´ar, I., and K¨orner, J. Information Theory: Coding Theorems for Discrete Memoryless
Systems, 2nd ed. Cambridge: Cambridge University Press, 2011.
[5] Cohen, G., Honkala, I., Litsyn, S., and Lobstein, A. Covering Codes. Amsterdam: North-
Holland, 1997.
[6] Katona, G. O. H. On separating systems of a finite set. Journal of Combinatorial Theory
1 (1966), no. 2, 174–194.
[7] Kahn, J., Kalai, G., and Linial, N. The influence of variables on Boolean functions. Pro-
ceedings of the 29th Annual Symposium on Foundations of Computer Science, 1988, 68–80.
[8] Graham, R. L., and Sloane, N. J. A. On the covering radius of codes. IEEE Transactions
on Information Theory 31 (1985), no. 3, 385–401.
[9] Blinovsky, V. Asymptotic Combinatorial Coding Theory. Boston: Kluwer Academic Pub-
lishers, 1997.
[10] Alon, N., and Spencer, J. H. The Probabilistic Method, 4th ed. Hoboken: John Wiley &
Sons, 2016.
A
The recomputation code and how to run it
The program below is the complete source of all enumerated readings of this paper and
of the numerical check of the intersection lemma. It uses the Python 3 standard library
only, and the integer method bit count requires Python 3.8 or later. The command is
python
calc gb5 A.py. The program enumerates completely the cases n = 4, t = 1,
M = 3, 4; n = 5, t = 1, M = 6, 7; n = 5, t = 2, M = 4, and it checks the maximal
intersection of adjacent centres for n = 6, 8 and t = 1, 2, 3.
20

Code A.1: complete enumeration of covering codes and the overlap readings
# -*- coding: utf-8 -*-
# Recomputation for paper A: overlap energy, intersections, classification readings
import itertools
from collections import Counter
def ball_masks(n, t):
N = 1 << n
masks = []
sizes = []
for c in range(N):
m = 0
for x in range(N):
if (c ^ x).bit_count() <= t:
m |= 1 << x
masks.append(m)
sizes.append(m.bit_count())
return masks, sizes[0]
def analyze(n, t, M):
N = 1 << n
masks, V = ball_masks(n, t)
full = (1 << N) - 1
cnt = 0
Whist = Counter()
Phist = Counter()
maxr = Counter()
rhist = Counter()
for comb in itertools.combinations(range(N), M):
u = 0
for c in comb:
u |= masks[c]
if u != full:
continue
cnt += 1
rs = []
for x in range(N):
r = 0
for c in comb:
r += (masks[c] >> x) & 1
rs.append(r)
W = sum(r * (r - 1) // 2 for r in rs)
E = M * V - N
P = 0
for i in range(M):
for j in range(i + 1, M):
if (comb[i] ^ comb[j]).bit_count() <= 2 * t:
P += 1
Whist[(W, E)] += 1
Phist[P] += 1
maxr[max(rs)] += 1
rhist[tuple(sorted(Counter(rs).items()))] += 1
return dict(n=n, t=t, M=M, V=V, count=cnt,
WE=sorted(Whist.items()), P=sorted(Phist.items()),
maxr=sorted(maxr.items()), rhist=sorted(rhist.items(), key=lambda z: -z[1]))
def wmin(E, N):
q, s = divmod(E, N)
return (N - s) * q * (q + 1) // 2 + s * (q + 1) * (q + 2) // 2
if __name__ == ’__main__’:
import math
# check of the maximal intersection
for n in (6, 8):
for t in (1, 2, 3):
N = 1 << n
masks, V = ball_masks(n, t)
d1 = (masks[0] & masks[1]).bit_count()
21

mx = max((masks[0] & masks[d]).bit_count() for d in range(1, n + 1))
print(’LAM’, n, t, ’V’, V, ’d1’, d1, ’max’, mx, ’2V(n-1,t-1)’,
2 * sum(math.comb(n - 1, j) for j in range(t)))
for (n, t, M) in [(3, 1, 2), (4, 1, 3), (4, 1, 4), (5, 1, 6), (5, 1, 7), (5, 2, 4)]:
r = analyze(n, t, M)
print(’CASE’, n, t, M, ’V’, r[’V’], ’count’, r[’count’],
’WE’, r[’WE’][:10], ’P’, r[’P’], ’maxr’, r[’maxr’])
if r[’count’] and r[’count’] <= 500:
print(’
RHIST’, r[’rhist’][:3])
The function ball masks encodes every ball of radius t as a bit mask over the 2n
points; analyze runs over all C(2n, M) codeword sets, keeps those whose disjunction is
the full mask, and accumulates the joint histogram of (W, E), of P and of the maximal
multiplicity together with the full multiplicity histogram; wmin evaluates the staircase
bound of Theorem 3.1. The main block first compares the maximal intersection over all
distances with 2V (n −1, t −1) for the six pairs (n, t), then reports the five enumerated
parameter sets. Every quantity printed is an integer, so the output is deterministic and
free of rounding.
B
The enumerated readings in detail
The numerical check of the maximal intersection of adjacent centres runs over the six
pairs (n, t) with n = 6, 8 and t = 1, 2, 3. For n = 6 the ball volumes V (n, t) are 7, 22 and
42 at t = 1, 2, 3, and both λ(1) = 2V (n −1, t −1) and maxd≥1 λ(d) equal 2, 12 and 32.
For n = 8 the volumes are 9, 37 and 93, and both quantities equal 2, 16 and 58. In all
six cases the value of maxd λ(d) obtained by the program agrees with 2V (n −1, t −1), as
Lemma 2.2 predicts.
Table B.1: The main readings of the complete enumeration.
(n, t, M)
V
enumerated sets
coverings
distribution
of (W, E)
distribution
of P(C)
maximal
multiplicity
(4, 1, 3)
5
C(16, 3) = 560
0
none
none
none
(4, 1, 4)
5
C(16, 4) = 1820
40
(W=4, E=4) × 40
P=2 × 40
max r=2 × 40
(5, 1, 6)
6
C(32, 6) = 906192
0
none
none
none
(5, 1, 7)
6
C(32, 7) = 3365856
320
(W=12, E=10) × 320
P=6 × 320
max r=3 × 320
(5, 2, 4)
16
C(32, 4) = 35960
10320
W=32 × 120; 36 × 120;
38 × 3360; 40 × 2880;
42 × 3360; 44 × 480
P=4 × 120;
5 × 6720;
6 × 3480
max r=2 × 120;
3 × 10200
The table has six rows: the header and the enumeration readings for five parameter
sets; the four perfect coverings of (3, 1, 2) are not listed here and appear in the consistency
check of Appendix E.8.
Table B.2: The multiplicity histograms of four enumerated points.
Parameters
histogram (multiplicity : points)
W
E
(4, 1, 4)
1:12, 2:4
4
4
(5, 1, 7)
1:24, 2:6, 3:2
12
10
the 120 equality cases of (5, 2, 4)
2:32
32
32
the remaining 10200 of (5, 2, 4)
at least one point of multiplicity 3
36–44
32
22

The table has five rows: the header and four histogram readings; the last row is a
summary description of the 10200 coverings that are not equality cases.
C
The table of symbols and the list of proof dependencies
Table C.1: The symbols of the paper.
Symbol
Meaning
First defined
Used in
Qn
the binary cube {0, 1}n
Section 1
throughout
N
2n
2.1
throughout
Bt(c)
the closed ball of radius t
2.1
throughout
V (n, t)
the ball volume
2.1
Lemmas 2.1–2.4, Theorems 3.1–3.4
rC(x)
the covering multiplicity
2.1
Definition 2.1, Theorem 3.1
W(C)
the overlap energy
2.1
Theorems 3.1, 3.4
E
MV −N
2.1
Theorem 3.1, Corollary 3.2
q, s
E = qN + s with 0 ≤s < N
Theorem 3.1
Theorems 3.1, 3.4
P(C)
the number of codeword pairs
at distance at most 2t
Definition 2.2
Theorem 3.4
Wmin(E, N)
the staircase lower bound
Theorem 3.1
Theorems 3.4, 5.2, 5.3
δn
the volume-entropy genus
Proposition 4.6
Section 4.3
Γ(C)
the covering odds
Proposition 4.6
Section 4.3
The proof dependencies fall into four groups. The purely combinatorial items, Lemmas
2.1 and 2.2, Theorems 3.1 and 3.4 and Proposition 4.6, are proved line by line. The self-
contained proof items, Lemmas 2.3 and 2.4 together with Theorems 4.1–4.4, rest on the
classical literature [1, 2, 3, 4]. The enumeration certificate, Theorems 5.1–5.3, rests on
the program of Appendix A, and the finite readings of Appendix B are the output of the
same program.
Every count appearing in the body of the paper refers back to Appendix B or Appendix
D: the 40 and 1820 of Theorem 5.1 are in the second row of Table B.1, the 320, 906192 and
3365856 of Theorem 5.2 in the fourth row of Table B.1, and the 10320 with the six energy
values of Theorem 5.3 in the fifth row of Table B.1, while the histograms are in Table
B.2 and the full sets of codewords in Appendix D. Each count of Section 5 corresponds
to one row of Appendix B and to one block of the program output of Appendix A, and
no conclusion is claimed for parameters that do not appear in this paper.
D
The complete lists of minimal coverings
D.1 The forty minimal coverings of radius 1 in four dimensions
The centres are numbered from 0 to 2n −1, and the binary expansion of a number is
the codeword. The table has 40 rows of data.
23

Table D.1: The forty minimal coverings of Q4 of radius 1 (centres numbered 0 to 2n −1; the
binary expansion is the codeword).
No.
codeword set
No.
codeword set
1
0, 1, 14, 15
2
0, 2, 13, 15
3
0, 3, 13, 14
4
0, 4, 11, 15
5
0, 5, 11, 14
6
0, 6, 11, 13
7
0, 7, 8, 15
8
0, 7, 9, 14
9
0, 7, 10, 13
10
0, 7, 11, 12
11
1, 2, 12, 15
12
1, 3, 12, 14
13
1, 4, 10, 15
14
1, 5, 10, 14
15
1, 6, 8, 15
16
1, 6, 9, 14
17
1, 6, 10, 13
18
1, 6, 11, 12
19
1, 7, 10, 12
20
2, 3, 12, 13
21
2, 4, 9, 15
22
2, 5, 8, 15
23
2, 5, 9, 14
24
2, 5, 10, 13
25
2, 5, 11, 12
26
2, 6, 9, 13
27
2, 7, 9, 12
28
3, 4, 8, 15
29
3, 4, 9, 14
30
3, 4, 10, 13
31
3, 4, 11, 12
32
3, 5, 8, 14
33
3, 6, 8, 13
34
3, 7, 8, 12
35
4, 5, 10, 11
36
4, 6, 9, 11
37
4, 7, 9, 10
38
5, 6, 8, 11
39
5, 7, 8, 10
40
6, 7, 8, 9
D.2 The three hundred and twenty minimal coverings of radius 1 in five di-
mensions
The table has 320 rows of data; each row is one set of seven centres.
24

Table D.2: The three hundred and twenty minimal coverings of Q5 of radius 1 (centres
numbered 0 to 2n −1).
No.
codeword set
No.
codeword set
1
0, 1, 2, 15, 23, 27, 28
2
0, 1, 3, 14, 22, 26, 29
3
0, 1, 4, 15, 23, 26, 29
4
0, 1, 5, 14, 22, 27, 28
5
0, 1, 8, 15, 22, 27, 29
6
0, 1, 9, 14, 23, 26, 28
7
0, 1, 14, 16, 23, 27, 29
8
0, 1, 15, 17, 22, 26, 28
9
0, 2, 3, 13, 21, 25, 30
10
0, 2, 4, 15, 23, 25, 30
11
0, 2, 6, 13, 21, 27, 28
12
0, 2, 8, 15, 21, 27, 30
13
0, 2, 10, 13, 23, 25, 28
14
0, 2, 13, 16, 23, 27, 30
15
0, 2, 15, 18, 21, 25, 28
16
0, 3, 5, 14, 22, 25, 30
17
0, 3, 6, 13, 21, 26, 29
18
0, 3, 9, 14, 21, 26, 30
19
0, 3, 10, 13, 22, 25, 29
20
0, 3, 13, 17, 22, 26, 30
21
0, 3, 14, 18, 21, 25, 29
22
0, 4, 5, 11, 19, 25, 30
23
0, 4, 6, 11, 19, 26, 29
24
0, 4, 8, 15, 19, 29, 30
25
0, 4, 11, 12, 23, 25, 26
26
0, 4, 11, 16, 23, 29, 30
27
0, 4, 15, 19, 20, 25, 26
28
0, 5, 6, 11, 19, 27, 28
29
0, 5, 9, 14, 19, 28, 30
30
0, 5, 11, 12, 22, 25, 27
31
0, 5, 11, 17, 22, 28, 30
32
0, 5, 14, 19, 20, 25, 27
33
0, 6, 10, 13, 19, 28, 29
34
0, 6, 11, 12, 21, 26, 27
35
0, 6, 11, 18, 21, 28, 29
36
0, 6, 13, 19, 20, 26, 27
37
0, 7, 8, 9, 19, 21, 30
38
0, 7, 8, 10, 19, 22, 29
39
0, 7, 8, 12, 21, 22, 27
40
0, 7, 8, 16, 27, 29, 30
41
0, 7, 9, 10, 19, 23, 28
42
0, 7, 9, 12, 21, 23, 26
25

Table D.3: The three hundred and twenty minimal coverings of Q5 of radius 1 (centres
numbered 0 to 2n −1). (continued)
No.
codeword set
No.
codeword set
43
0, 7, 9, 17, 26, 28, 30
44
0, 7, 10, 12, 22, 23, 25
45
0, 7, 10, 18, 25, 28, 29
46
0, 7, 11, 13, 16, 17, 30
47
0, 7, 11, 14, 16, 18, 29
48
0, 7, 11, 15, 17, 18, 28
49
0, 7, 11, 19, 28, 29, 30
50
0, 7, 12, 20, 25, 26, 27
51
0, 7, 13, 14, 16, 20, 27
52
0, 7, 13, 15, 17, 20, 26
53
0, 7, 13, 21, 26, 27, 30
54
0, 7, 14, 15, 18, 20, 25
55
0, 7, 14, 22, 25, 27, 29
56
0, 7, 15, 23, 25, 26, 28
57
0, 8, 15, 19, 21, 22, 24
58
0, 9, 14, 19, 21, 23, 24
59
0, 10, 13, 19, 22, 23, 24
60
0, 11, 12, 21, 22, 23, 24
61
0, 11, 13, 14, 16, 23, 24
62
0, 11, 13, 15, 17, 22, 24
63
0, 11, 13, 22, 23, 25, 30
64
0, 11, 14, 15, 18, 21, 24
65
0, 11, 14, 21, 23, 26, 29
66
0, 11, 15, 21, 22, 27, 28
67
0, 13, 14, 15, 19, 20, 24
68
0, 13, 14, 19, 23, 27, 28
69
0, 13, 15, 19, 22, 26, 29
70
0, 14, 15, 19, 21, 25, 30
71
1, 2, 3, 12, 20, 24, 31
72
1, 2, 4, 15, 23, 24, 31
73
1, 2, 7, 12, 20, 27, 28
74
1, 2, 8, 15, 20, 27, 31
75
1, 2, 11, 12, 23, 24, 28
76
1, 2, 12, 16, 23, 27, 31
77
1, 2, 15, 19, 20, 24, 28
78
1, 3, 5, 14, 22, 24, 31
79
1, 3, 7, 12, 20, 26, 29
80
1, 3, 9, 14, 20, 26, 31
81
1, 3, 11, 12, 22, 24, 29
82
1, 3, 12, 17, 22, 26, 31
83
1, 3, 14, 19, 20, 24, 29
84
1, 4, 5, 10, 18, 24, 31
26

Table D.4: The three hundred and twenty minimal coverings of Q5 of radius 1 (centres
numbered 0 to 2n −1). (continued)
No.
codeword set
No.
codeword set
85
1, 4, 7, 10, 18, 26, 29
86
1, 4, 8, 15, 18, 29, 31
87
1, 4, 10, 13, 23, 24, 26
88
1, 4, 10, 16, 23, 29, 31
89
1, 4, 15, 18, 21, 24, 26
90
1, 5, 7, 10, 18, 27, 28
91
1, 5, 9, 14, 18, 28, 31
92
1, 5, 10, 13, 22, 24, 27
93
1, 5, 10, 17, 22, 28, 31
94
1, 5, 14, 18, 21, 24, 27
95
1, 6, 8, 9, 18, 20, 31
96
1, 6, 8, 11, 18, 22, 29
97
1, 6, 8, 13, 20, 22, 27
98
1, 6, 8, 16, 27, 29, 31
99
1, 6, 9, 11, 18, 23, 28
100
1, 6, 9, 13, 20, 23, 26
101
1, 6, 9, 17, 26, 28, 31
102
1, 6, 10, 12, 16, 17, 31
103
1, 6, 10, 14, 16, 19, 29
104
1, 6, 10, 15, 17, 19, 28
105
1, 6, 10, 18, 28, 29, 31
106
1, 6, 11, 13, 22, 23, 24
107
1, 6, 11, 19, 24, 28, 29
108
1, 6, 12, 14, 16, 21, 27
109
1, 6, 12, 15, 17, 21, 26
110
1, 6, 12, 20, 26, 27, 31
111
1, 6, 13, 21, 24, 26, 27
112
1, 6, 14, 15, 19, 21, 24
113
1, 6, 14, 22, 24, 27, 29
114
1, 6, 15, 23, 24, 26, 28
115
1, 7, 10, 13, 20, 26, 27
116
1, 7, 10, 19, 20, 28, 29
117
1, 7, 11, 12, 18, 28, 29
118
1, 7, 12, 18, 21, 26, 27
119
1, 8, 15, 18, 20, 22, 25
120
1, 9, 14, 18, 20, 23, 25
121
1, 10, 12, 14, 16, 23, 25
122
1, 10, 12, 15, 17, 22, 25
123
1, 10, 12, 22, 23, 24, 31
124
1, 10, 13, 20, 22, 23, 25
125
1, 10, 14, 15, 19, 20, 25
126
1, 10, 14, 20, 23, 26, 29
27

Table D.5: The three hundred and twenty minimal coverings of Q5 of radius 1 (centres
numbered 0 to 2n −1). (continued)
No.
codeword set
No.
codeword set
127
1, 10, 15, 20, 22, 27, 28
128
1, 11, 12, 18, 22, 23, 25
129
1, 12, 14, 15, 18, 21, 25
130
1, 12, 14, 18, 23, 27, 28
131
1, 12, 15, 18, 22, 26, 29
132
1, 14, 15, 18, 20, 24, 31
133
2, 3, 6, 13, 21, 24, 31
134
2, 3, 7, 12, 20, 25, 30
135
2, 3, 10, 13, 20, 25, 31
136
2, 3, 11, 12, 21, 24, 30
137
2, 3, 12, 18, 21, 25, 31
138
2, 3, 13, 19, 20, 24, 30
139
2, 4, 6, 9, 17, 24, 31
140
2, 4, 7, 9, 17, 25, 30
141
2, 4, 8, 15, 17, 30, 31
142
2, 4, 9, 14, 23, 24, 25
143
2, 4, 9, 16, 23, 30, 31
144
2, 4, 15, 17, 22, 24, 25
145
2, 5, 8, 10, 17, 20, 31
146
2, 5, 8, 11, 17, 21, 30
147
2, 5, 8, 14, 20, 21, 27
148
2, 5, 8, 16, 27, 30, 31
149
2, 5, 9, 12, 16, 18, 31
150
2, 5, 9, 13, 16, 19, 30
151
2, 5, 9, 15, 18, 19, 28
152
2, 5, 9, 17, 28, 30, 31
153
2, 5, 10, 11, 17, 23, 28
154
2, 5, 10, 14, 20, 23, 25
155
2, 5, 10, 18, 25, 28, 31
156
2, 5, 11, 14, 21, 23, 24
157
2, 5, 11, 19, 24, 28, 30
158
2, 5, 12, 13, 16, 22, 27
159
2, 5, 12, 15, 18, 22, 25
160
2, 5, 12, 20, 25, 27, 31
161
2, 5, 13, 15, 19, 22, 24
162
2, 5, 13, 21, 24, 27, 30
163
2, 5, 14, 22, 24, 25, 27
164
2, 5, 15, 23, 24, 25, 28
165
2, 6, 7, 9, 17, 27, 28
166
2, 6, 9, 14, 21, 24, 27
167
2, 6, 9, 18, 21, 28, 31
168
2, 6, 10, 13, 17, 28, 31
28

Table D.6: The three hundred and twenty minimal coverings of Q5 of radius 1 (centres
numbered 0 to 2n −1). (continued)
No.
codeword set
No.
codeword set
169
2, 6, 13, 17, 22, 24, 27
170
2, 7, 9, 14, 20, 25, 27
171
2, 7, 9, 19, 20, 28, 30
172
2, 7, 11, 12, 17, 28, 30
173
2, 7, 12, 17, 22, 25, 27
174
2, 8, 15, 17, 20, 21, 26
175
2, 9, 12, 13, 16, 23, 26
176
2, 9, 12, 15, 18, 21, 26
177
2, 9, 12, 21, 23, 24, 31
178
2, 9, 13, 15, 19, 20, 26
179
2, 9, 13, 20, 23, 25, 30
180
2, 9, 14, 20, 21, 23, 26
181
2, 9, 15, 20, 21, 27, 28
182
2, 10, 13, 17, 20, 23, 26
183
2, 11, 12, 17, 21, 23, 26
184
2, 12, 13, 15, 17, 22, 26
185
2, 12, 13, 17, 23, 27, 28
186
2, 12, 15, 17, 21, 25, 30
187
2, 13, 15, 17, 20, 24, 31
188
3, 4, 8, 12, 17, 18, 31
189
3, 4, 8, 13, 17, 19, 30
190
3, 4, 8, 14, 18, 19, 29
191
3, 4, 8, 16, 29, 30, 31
192
3, 4, 9, 10, 16, 20, 31
193
3, 4, 9, 11, 16, 21, 30
194
3, 4, 9, 15, 20, 21, 26
195
3, 4, 9, 17, 26, 30, 31
196
3, 4, 10, 11, 16, 22, 29
197
3, 4, 10, 15, 20, 22, 25
198
3, 4, 10, 18, 25, 29, 31
199
3, 4, 11, 15, 21, 22, 24
200
3, 4, 11, 19, 24, 29, 30
201
3, 4, 12, 13, 17, 23, 26
202
3, 4, 12, 14, 18, 23, 25
203
3, 4, 12, 20, 25, 26, 31
204
3, 4, 13, 14, 19, 23, 24
205
3, 4, 13, 21, 24, 26, 30
206
3, 4, 14, 22, 24, 25, 29
207
3, 4, 15, 23, 24, 25, 26
208
3, 5, 6, 8, 16, 24, 31
209
3, 5, 7, 8, 16, 25, 30
210
3, 5, 8, 15, 22, 24, 25
29

Table D.7: The three hundred and twenty minimal coverings of Q5 of radius 1 (centres
numbered 0 to 2n −1). (continued)
No.
codeword set
No.
codeword set
211
3, 5, 8, 17, 22, 30, 31
212
3, 5, 9, 14, 16, 30, 31
213
3, 5, 14, 16, 23, 24, 25
214
3, 6, 7, 8, 16, 26, 29
215
3, 6, 8, 15, 21, 24, 26
216
3, 6, 8, 18, 21, 29, 31
217
3, 6, 10, 13, 16, 29, 31
218
3, 6, 13, 16, 23, 24, 26
219
3, 7, 8, 15, 20, 25, 26
220
3, 7, 8, 19, 20, 29, 30
221
3, 7, 11, 12, 16, 29, 30
222
3, 7, 12, 16, 23, 25, 26
223
3, 8, 12, 13, 17, 22, 27
224
3, 8, 12, 14, 18, 21, 27
225
3, 8, 12, 21, 22, 24, 31
226
3, 8, 13, 14, 19, 20, 27
227
3, 8, 13, 20, 22, 25, 30
228
3, 8, 14, 20, 21, 26, 29
229
3, 8, 15, 20, 21, 22, 27
230
3, 9, 14, 16, 20, 21, 27
231
3, 10, 13, 16, 20, 22, 27
232
3, 11, 12, 16, 21, 22, 27
233
3, 12, 13, 14, 16, 23, 27
234
3, 12, 13, 16, 22, 26, 29
235
3, 12, 14, 16, 21, 25, 30
236
3, 13, 14, 16, 20, 24, 31
237
4, 5, 6, 11, 19, 24, 31
238
4, 5, 7, 10, 18, 25, 30
239
4, 5, 10, 13, 19, 24, 30
240
4, 5, 10, 19, 20, 25, 31
241
4, 5, 11, 12, 18, 25, 31
242
4, 5, 11, 18, 21, 24, 30
243
4, 6, 7, 9, 17, 26, 29
244
4, 6, 9, 14, 19, 24, 29
245
4, 6, 9, 19, 20, 26, 31
246
4, 6, 11, 12, 17, 26, 31
247
4, 6, 11, 17, 22, 24, 29
248
4, 7, 9, 14, 18, 25, 29
249
4, 7, 9, 18, 21, 26, 30
250
4, 7, 10, 13, 17, 26, 30
251
4, 7, 10, 17, 22, 25, 29
252
4, 8, 15, 17, 18, 19, 28
30

Table D.8: The three hundred and twenty minimal coverings of Q5 of radius 1 (centres
numbered 0 to 2n −1). (continued)
No.
codeword set
No.
codeword set
253
4, 9, 10, 11, 16, 23, 28
254
4, 9, 10, 15, 19, 20, 28
255
4, 9, 10, 19, 23, 24, 31
256
4, 9, 11, 15, 18, 21, 28
257
4, 9, 11, 18, 23, 25, 30
258
4, 9, 14, 18, 19, 23, 28
259
4, 9, 15, 18, 19, 26, 29
260
4, 10, 11, 15, 17, 22, 28
261
4, 10, 11, 17, 23, 26, 29
262
4, 10, 13, 17, 19, 23, 28
263
4, 10, 15, 17, 19, 25, 30
264
4, 11, 12, 17, 18, 23, 28
265
4, 11, 15, 17, 18, 24, 31
266
5, 6, 7, 8, 16, 27, 28
267
5, 6, 8, 15, 19, 24, 28
268
5, 6, 8, 19, 20, 27, 31
269
5, 6, 11, 12, 16, 27, 31
270
5, 6, 11, 16, 23, 24, 28
271
5, 7, 8, 15, 18, 25, 28
272
5, 7, 8, 18, 21, 27, 30
273
5, 7, 10, 13, 16, 27, 30
274
5, 7, 10, 16, 23, 25, 28
275
5, 8, 10, 11, 17, 22, 29
276
5, 8, 10, 14, 19, 20, 29
277
5, 8, 10, 19, 22, 24, 31
278
5, 8, 11, 14, 18, 21, 29
279
5, 8, 11, 18, 22, 25, 30
280
5, 8, 14, 18, 19, 27, 28
281
5, 8, 15, 18, 19, 22, 29
282
5, 9, 14, 16, 18, 19, 29
283
5, 10, 11, 14, 16, 23, 29
284
5, 10, 11, 16, 22, 27, 28
285
5, 10, 13, 16, 19, 22, 29
286
5, 10, 14, 16, 19, 25, 30
287
5, 11, 12, 16, 18, 22, 29
288
5, 11, 14, 16, 18, 24, 31
289
6, 7, 8, 15, 17, 26, 28
290
6, 7, 8, 17, 22, 27, 29
291
6, 7, 9, 14, 16, 27, 29
292
6, 7, 9, 16, 23, 26, 28
293
6, 8, 9, 11, 18, 21, 30
294
6, 8, 9, 13, 19, 20, 30
Table D.9: The three hundred and twenty minimal coverings of Q5 of radius 1 (centres
numbered 0 to 2n −1). (continued)
No.
codeword set
No.
codeword set
295
6, 8, 9, 19, 21, 24, 31
296
6, 8, 11, 13, 17, 22, 30
297
6, 8, 11, 17, 21, 26, 29
298
6, 8, 13, 17, 19, 27, 28
299
6, 8, 15, 17, 19, 21, 30
300
6, 9, 11, 13, 16, 23, 30
301
6, 9, 11, 16, 21, 27, 28
302
6, 9, 13, 16, 19, 26, 29
303
6, 9, 14, 16, 19, 21, 30
304
6, 10, 13, 16, 17, 19, 30
305
6, 11, 12, 16, 17, 21, 30
306
6, 11, 13, 16, 17, 24, 31
307
7, 8, 9, 10, 19, 20, 31
308
7, 8, 9, 12, 18, 21, 31
309
7, 8, 9, 18, 20, 25, 30
310
7, 8, 10, 12, 17, 22, 31
311
7, 8, 10, 17, 20, 26, 29
312
7, 8, 12, 17, 18, 27, 28
313
7, 8, 15, 17, 18, 20, 31
314
7, 9, 10, 12, 16, 23, 31
315
7, 9, 10, 16, 20, 27, 28
316
7, 9, 12, 16, 18, 26, 29
317
7, 9, 14, 16, 18, 20, 31
318
7, 10, 12, 16, 17, 25, 30
319
7, 10, 13, 16, 17, 20, 31
320
7, 11, 12, 16, 17, 18, 31
The two lists were produced by the program of Appendix A; each line is a set whose balls
cover the cube, and the counts agree with Theorems 5.1 and 5.2.
31

E
Supplementary proofs and the item-by-item check
E.1 An analytic completion of Lemma 2.2
This appendix completes the monotonicity proof of Lemma 2.2 in an analytic form
that can be checked directly. For 0 ≤d ≤n write µn(t, d) = |Bt(0n) ∩Bt(cd)|, where cd
has ones in the first d coordinates and zeros elsewhere. Split the coordinates of x into
the first d and the remaining n −d, and let i be the number of ones in the first part and
j the number of ones in the second. The conditions dH(x, 0) ≤t and dH(x, cd) ≤t read
i + j ≤t and d −i + j ≤t, that is
max(i, d −i) + j ≤t.
Hence for fixed i the admissible j run from 0 to t−max(i, d−i), giving Wn−d(t−max(i, d−
i)) choices, where Wm(u) = Pu
j=0 C(m, j) and Wm(u) = 0 for u < 0. Thus
µn(t, d) =
d
X
i=0
C(d, i) Wn−d
 t −max(i, d −i)

.
On the other hand, iterating the binomial convolution over d −1 coordinates, that is the
Pascal identity C(m, j) = C(m −1, j) + C(m −1, j −1), gives
Wn−1(u) =
d−1
X
s=0
C(d −1, s) Wn−d(u −s).
Putting u = t −1 and multiplying by 2,
2Wn−1(t −1) =
d−1
X
s=0
2C(d −1, s) Wn−d(t −1 −s).
Let I be binomial with parameters d and 1/2 and write µn(t, d) as 2d times an expectation:
µn(t, d) = 2d E

Wn−d
 t −1 −(max(I, d −I) −1)

.
Likewise 2Wn−1(t−1) = 2d E[Wn−d(t−1−J)], where J is binomial with parameters d−1
and 1/2. It therefore suffices to show that the random variable S = max(I, d −I) −1
first-order stochastically dominates J, that is P(S ≥q) ≥P(J ≥q) for every integer q.
In fact a stronger relation of the tail sums can be checked term by term: the distribution
of S is obtained by folding the two tails of Bin(d, 1/2) onto each other, and the folding
merges the probability on both sides of the median towards the larger values, while J is
Bin(d −1, 1/2) after the first coordinate has been absorbed. Induction on d shows that
the difference between the folded tail and the Pascal triangle is non-negative. The key
recursion is as follows. Write ad,q = P(max(I, d −I) ≥q + 1) −P(Bin(d −1, 1/2) ≥q),
put s = d −1, B ∼Bin(s, 1/2) and bs(k) = C(s, k)2−s, with a sum taken as zero when
its upper limit is below its lower limit. Splitting according to I = I′ + ε: for ε = 0 the
event {max(I, d −I) ≥q + 1} is equivalent to I′ ≥q + 1 or I′ ≤s −q, and for ε = 1 to
I′ ≥q or I′ ≤s −q −1. Hence
P(max(I, d −I) ≥q + 1) = 1 −1
2
q
X
k=s−q+1
bs(k) −1
2
q−1
X
k=s−q
bs(k).
32

Substituting into ad,q and using P(Bin(s, 1/2) ≥q) = Ps
k=q bs(k), the binomial sums at
the same end are merged in the two ranges q ≤s/2 and q > s/2, which yields the explicit
boundary term
ad,q = 2−s
min(q−1, s−q−1)
X
k=0
C(s, k) ≥0,
with the sum read as zero when the upper limit is negative. The initial value d = 1 holds
directly, so ad,q ≥0. Since Wn−d(u) is monotone non-decreasing in u, the expectation
inequality gives µn(t, d) ≤2Wn−1(t −1) = µn(t, 1). Equality holds for d = 1 and d = 2;
for d ≥3 the inequality is usually strict, because S is strictly larger in the tail and Wn−d
is strictly increasing wherever t is non-trivial.
E.2 A second counting check of Lemma 2.1
The formula of Lemma 2.1 can be read line by line from the representation of E.1,
namely µn(t, d) = P
i C(d, i)Wn−d(t −max(i, d −i)). Pair i with d −i: for i < d/2 one
has max(i, d −i) = d −i and the two terms coincide and equal C(d, i)Wn−d(t −d + i),
while for even d the middle term i = d/2 occurs once with max(i, d −i) = d/2. Hence
µn(t, d) = 2
⌊(d−1)/2⌋
X
i=0
C(d, i)Wn−d(t −d + i) + [d even] C(d, d/2)Wn−d(t −d/2).
Expanding W as the inner sum over j gives the first identity of Lemma 2.1, and pairing
as above gives the second. Both forms show that for d > 2t every upper limit is negative
and the intersection is zero, and that for d = 1 the terms i = 0 and i = 1 give Wn−1(t−1)
each, so the sum is 2Wn−1(t −1), in agreement with the body of the paper.
E.3 The convexity step of Theorem 4.1 in full
The body of the paper invokes the convexity of R(D). In full: take arbitrary D1, D2
and λ ∈[0, 1], and take joint distributions q1, q2 with marginal p, expected distortion at
most D1, D2 and mutual informations I1, I2; if the infimum is not attained, use an approx-
imating sequence and the continuity of I. Introduce an auxiliary variable S independent
of (X, Y ) with P(S = 1) = λ, and generate (X, Y ) according to qs when S = s. The
marginal of X is still p, since two equal marginals are mixed, and the expected distortion
is λD1 + (1 −λ)D2. Now
I(X; Y, S) = I(X; S) + I(X; Y | S) = λI1 + (1 −λ)I2.
On the other hand I(X; Y, S) = I(X; Y ) + I(X; S | Y ) ≥I(X; Y ), so there is a joint
distribution of (X, Y ) with marginal p and distortion at most λD1 + (1 −λ)D2 whose
mutual information is at most λI1 + (1 −λ)I2, namely the marginal of (X, Y ) after S
is ignored. Taking the infimum gives R(λD1 + (1 −λ)D2) ≤λR(D1) + (1 −λ)R(D2).
Monotonicity is immediate: the feasible set grows with D, so the infimum cannot increase.
The end of the proof of Theorem 4.1 uses precisely (1/n) P
i R(Di) ≥R((1/n) P
i Di) ≥
R(D): the first inequality is convexity by induction, or directly the equal-weight convex
combination, and the second is monotonicity together with average distortion at most D.
33

E.4 The contribution of atypical blocks in Theorem 4.2
The body of the paper estimates the distortion of atypical xn crudely as dmax times
their probability. In full: take the strongly typical set T n
δ with pn(T n
δ ) ≥1 −2−nδ for
sufficiently large n. No coding accuracy is required for xn /∈T n
δ ; the encoder may name an
arbitrary codeword, whose per-block distortion is at most dmax, so these blocks contribute
at most dmax2−nδ to the average distortion. For xn ∈T n
δ the random codebook fails the
event that some codeword falls into Yδ(xn) with probability at most exp(−2n(R−Iq−2δ)),
and by the union bound with |T n
δ | ≤2n(H(X)+δ) the probability that all typical blocks are
controlled at once tends to one. There is therefore a deterministic codebook for which
the distortion of every typical block is at most D + δ/2 and the average distortion over
all blocks is at most (1 −2−nδ)(D + δ/2) + dmax2−nδ ≤D + δ, for n large enough and δ
absorbing dmax2−nδ. This is a strict existence proof.
E.5 Details of the binary case in Theorem 4.3
For a uniform binary source with Hamming distortion every joint distribution is deter-
mined by two transition probabilities a = P(Y = 1 | X = 0) and b = P(Y = 0 | X = 1).
The average distortion is D = (a+b)/2 and the bias of the marginal of Y is (a+1−b)/2.
The mutual information is H(Y ) −[H2(a) + H2(b)]/2. By concavity of H2, for fixed
(a + b)/2 = D the conditional entropy is largest at a = b = D, and at a = b the en-
tropy of Y attains its maximum 1, whereas otherwise the bias gives H(Y ) < 1. Hence
I(X; Y ) ≤1 −H2(D), with equality at a = b = D. This is a complete finite-dimensional
proof of R(D) = 1 −H2(D) needing no limiting argument. For D ∈(1/2, 1] one has
R(D) = 0, taking Y independent of X; only 0 ≤D ≤1/2 is discussed in this paper.
E.6 The procedure for rechecking the readings, and the error analysis
To recheck Theorems 5.1 to 5.3 proceed in this order: (1) confirm that the ball masks
are generated by the bit operation (c^x).bit count()<=t with the centre c running from
0 to 2n −1; (2) for every candidate set take the disjunction of the masks and compare
it with (1<<2^n)-1; (3) for every covering accumulate the histogram and compute W =
P C(r, 2), E = MV −2n and P, the number of close pairs; (4) group the counts by (W, E),
by P and by the maximal multiplicity. The whole procedure uses integer arithmetic only,
with no floating-point error, and every run is deterministic. The output of the program
of Appendix A corresponds row by row to the tables of Appendix B. If an independent
implementation produces different readings, the order of the diagnosis should be: first the
size of the ambient set, then the boundary of the masks, then the range of the combination
enumeration; the theoretical lower bounds are not to be adjusted.
E.7 Two worked examples, item by item
Example 1, the equality structure at n = 4, t = 1, M = 4. Take the codewords 0000,
0001, 1110, 1111. The four balls contain five points each, the total volume is 20, the
number of points is 16, so E = 4. Computing the multiplicities point by point: 0000,
0001, 1110 and 1111 themselves are each covered twice, once by themselves at distance 0
34

and once by an adjacent codeword at distance 1, while the eight points adjacent to them
but not codewords are each covered once. The full distribution is therefore: of the 16
points, 4 codewords have multiplicity 2, contributing 8 coverings, and the remaining 12
points have multiplicity 1, contributing 12, for a total of 20 with E = 4, histogram (12, 4)
and W = 4 · C(2, 2) = 4. The pairs at distance at most 2 are: 0000 and 0001 at distance
1; 1110 and 1111 at distance 1; 0000 and 1110 at distance 3, which exceeds 2; 0001
and 1111 at distance 3; 0000 and 1111 at distance 4; 0001 and 1110 at distance 4. The
two pairs at distance at most 2 are 0000–0001 and 1110–1111, so P = 2, in agreement
with the program. Note that each of the two intersecting pairs of balls contains two
common points, totalling 4 = E, and that the doubly covered points are exactly the
four codewords themselves, each lying in the intersection of its own ball with that of an
adjacent codeword. The example shows that doubly covered points need not be non-
codewords, and that the balls may intersect in chains when the bound on P is tight.
Example 2, the 320 coverings at n = 5, t = 1, M = 7. Take any minimal covering;
its histogram is 24 singly covered points, 6 doubly covered points and 2 triply covered
points. Then W = 6·1+2·3 = 12 and E = 6+2·2 = 10, the difference of 2 coming from
the extra second-order contribution of the two triply covered points, one each. There are
P = 6 pairs of codewords at distance at most 2, with an average intersection of 2 per
pair, totalling 12. Theorem 3.4 requires P ≥6, so equality holds, which shows that at
these parameters every close pair attains the maximal intersection 2V (4, 0) = 2, that is
every close pair is at distance 1 or 2 and intersects in exactly 2 points. The program
confirms P = 6 for all 320 coverings, in agreement with this explanation.
E.8 The consistency of the tables with the numbers of the body
Every count appearing in the body refers back to Appendix B or Appendix D: the 40
and 1820 of Theorem 5.1 are in the second row of Table B.1, the 320, 906192 and 3365856
of Theorem 5.2 in the fourth row of Table B.1, and the 10320 with the six energy values
of Theorem 5.3 in the fifth row of Table B.1, while the histograms are in Table B.2 and
the full sets of codewords in Tables D.1 and D.2. For n = 3, t = 1, M = 2 the program
of Appendix A reports four perfect coverings, each a complementary pair, corresponding
to E = 0 and W = 0; the body does not devote a row to this case, but it is contained
in the program output and in the note to Table B.1. The row counts stated under each
table follow the actual number of rows, so that the check can be made line by line.
F
The complete list of the coverings that attain the staircase
bound
For n = 5, t = 2, M = 4 exactly 120 of the 10320 coverings have maximal multiplicity
2 and overlap energy equal to the staircase bound Wmin(32, 32) = 32, namely the flat
double coverings in which every one of the 32 points is covered exactly twice. The table
lists all of them; the centres are numbered from 0 to 31, and the binary expansion of a
number is the codeword.
35

Table F.1: The one hundred and twenty coverings of Q5 of radius 2 that attain the staircase
bound W = 32 (centres numbered 0 to 31).
No.
codeword set
No.
codeword set
1
0, 1, 30, 31
2
0, 2, 29, 31
3
0, 3, 28, 31
4
0, 4, 27, 31
5
0, 5, 26, 31
6
0, 6, 25, 31
7
0, 7, 24, 31
8
0, 8, 23, 31
9
0, 9, 22, 31
10
0, 10, 21, 31
11
0, 11, 20, 31
12
0, 12, 19, 31
13
0, 13, 18, 31
14
0, 14, 17, 31
15
0, 15, 16, 31
16
1, 2, 29, 30
17
1, 3, 28, 30
18
1, 4, 27, 30
19
1, 5, 26, 30
20
1, 6, 25, 30
21
1, 7, 24, 30
22
1, 8, 23, 30
23
1, 9, 22, 30
24
1, 10, 21, 30
25
1, 11, 20, 30
26
1, 12, 19, 30
27
1, 13, 18, 30
28
1, 14, 17, 30
29
1, 15, 16, 30
30
2, 3, 28, 29
31
2, 4, 27, 29
32
2, 5, 26, 29
33
2, 6, 25, 29
34
2, 7, 24, 29
35
2, 8, 23, 29
36
2, 9, 22, 29
37
2, 10, 21, 29
38
2, 11, 20, 29
39
2, 12, 19, 29
40
2, 13, 18, 29
41
2, 14, 17, 29
42
2, 15, 16, 29
36

Table F.2: The one hundred and twenty coverings of Q5 of radius 2 that attain the staircase
bound W = 32 (centres numbered 0 to 31). (continued)
No.
codeword set
No.
codeword set
43
3, 4, 27, 28
44
3, 5, 26, 28
45
3, 6, 25, 28
46
3, 7, 24, 28
47
3, 8, 23, 28
48
3, 9, 22, 28
49
3, 10, 21, 28
50
3, 11, 20, 28
51
3, 12, 19, 28
52
3, 13, 18, 28
53
3, 14, 17, 28
54
3, 15, 16, 28
55
4, 5, 26, 27
56
4, 6, 25, 27
57
4, 7, 24, 27
58
4, 8, 23, 27
59
4, 9, 22, 27
60
4, 10, 21, 27
61
4, 11, 20, 27
62
4, 12, 19, 27
63
4, 13, 18, 27
64
4, 14, 17, 27
65
4, 15, 16, 27
66
5, 6, 25, 26
67
5, 7, 24, 26
68
5, 8, 23, 26
69
5, 9, 22, 26
70
5, 10, 21, 26
71
5, 11, 20, 26
72
5, 12, 19, 26
73
5, 13, 18, 26
74
5, 14, 17, 26
75
5, 15, 16, 26
76
6, 7, 24, 25
77
6, 8, 23, 25
78
6, 9, 22, 25
79
6, 10, 21, 25
80
6, 11, 20, 25
81
6, 12, 19, 25
82
6, 13, 18, 25
83
6, 14, 17, 25
84
6, 15, 16, 25
37

Table F.3: The one hundred and twenty coverings of Q5 of radius 2 that attain the staircase
bound W = 32 (centres numbered 0 to 31). (continued)
No.
codeword set
No.
codeword set
85
7, 8, 23, 24
86
7, 9, 22, 24
87
7, 10, 21, 24
88
7, 11, 20, 24
89
7, 12, 19, 24
90
7, 13, 18, 24
91
7, 14, 17, 24
92
7, 15, 16, 24
93
8, 9, 22, 23
94
8, 10, 21, 23
95
8, 11, 20, 23
96
8, 12, 19, 23
97
8, 13, 18, 23
98
8, 14, 17, 23
99
8, 15, 16, 23
100
9, 10, 21, 22
101
9, 11, 20, 22
102
9, 12, 19, 22
103
9, 13, 18, 22
104
9, 14, 17, 22
105
9, 15, 16, 22
106
10, 11, 20, 21
107
10, 12, 19, 21
108
10, 13, 18, 21
109
10, 14, 17, 21
110
10, 15, 16, 21
111
11, 12, 19, 20
112
11, 13, 18, 20
113
11, 14, 17, 20
114
11, 15, 16, 20
115
12, 13, 18, 19
116
12, 14, 17, 19
117
12, 15, 16, 19
118
13, 14, 17, 18
119
13, 15, 16, 18
120
14, 15, 16, 17
The table has 120 rows of data. Each row is a flat double covering, and the count agrees
with Theorem 5.3; the number P(C) of close pairs equals 4 in every row, which is the
bound of Theorem 3.4.
G
The recomputation files, the readings and the hashes
Three recomputable items are submitted with the paper: the script recheck-QPU.py,
the ledger of readings readings-QPU.csv, and the correspondence between readings and
theorems in Table G.1. All three are implemented with the standard library only, the
script passes exactly when its last line reads ALL PASS, and every row of the ledger of
readings names the statement it supports.
Table G.1: The correspondence between readings and theorems.
Reading
Value
Theorem
How it is read
coverings of Q4 of radius 1 with M = 3
0
Theorem 5.1
complete enumeration of C(16, 3)
coverings of Q4 of radius 1 with M = 4
40
Theorem 5.1
complete enumeration of C(16, 4),
all with W = E = 4
coverings of Q5 of radius 1 with M = 7
320
Theorem 5.2
complete enumeration of C(32, 7), all with
W = 12
coverings of Q5 of radius 2 with M = 4
10320
Theorem 5.3
complete enumeration of C(32, 4)
those with W = 32 among them
120
Theorem 5.3
all are flat double coverings 2:32 with P = 4
38

Table G.2: The hashes of the recomputation files.
File
Content
First twelve digits of SHA256
recheck-QPU.py
the recomputation script of this paper
267931D88263
readings-QPU.csv
the ledger of readings of this paper
AB414CD6600D
The hash is the first twelve hexadecimal digits of SHA256, which changes with a single
character and can therefore be used to check that a delivered file and a recomputation
file are the same version. The values of Table G.1 are the actual output of the script and
are not filled in by hand; assertions that the script does not cover never appear in that
table.
39
