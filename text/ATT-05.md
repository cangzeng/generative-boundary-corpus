Generative Boundary E - Constraint Deficit and
Minimal Description - The Formal Limits of
Generative Order
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 22, 2026
Abstract
This paper examines the most common formalisation in the study of generative
order: the problem is written as a set of constraints, a structure as an assignment
that approximately satisfies them, and a good structure as the one whose descrip-
tion is shortest. The formalisation then offers two readable quantities, the deficit
(the number of violated constraints) and the description length. The paper asks
how far these two quantities reach and where they necessarily stop. It is built on
five theorems. The first (the deficit mean theorem) proves that every k-clause for-
mula admits an assignment whose deficit does not exceed m · 2−k, that the bound
is attained by an explicit block construction, and hence that there is a precisely
located gap between zero deficit and the average deficit. The second (the short
description theorem) joins description length to deficit through Kraft counting and
a first moment: whenever 2ℓB(m, k, t) < 1 there is a k-clause formula under which
every candidate named by a description of length at most ℓcarries a positive deficit,
and the paper gives the explicit numbers for one hundred variables and two thou-
sand clauses. The third (the no global selector theorem) moves the candidate space
to a countable infinity and proves that no everywhere halting programme outputs
a deficit-minimising point for every decidable constraint system; the existence of
a zero-deficit point is Σ1-complete. The fourth (the prefix prior and MDL–MAP
theorem) states the exact condition under which minimum description length and
maximum a posteriori estimation coincide, and identifies the deviation with the
Kraft sum of the prior code. The fifth (the two-sided coding theorem) gives the
Gibbs lower bound on the expected code length of any discrete source under any
prefix code and shows that the constructive bound one bit above the entropy is
tight. The appendices contain the recomputation script, the readings it produces,
self-contained proofs of the four quoted classical results, the numerical tables, ten
self-check questions and a status ledger of every assertion in the paper.
Keywords:
constraint deficit; k-clause formula; Kraft inequality; description
length; Kolmogorov complexity; formal limits
1

1
Introduction
1.1
What this text owes the reader
Writing a problem as a set of constraints, and a structure as the minimum description,
is the pair of moves that occurs most often in the study of generation. What the pair
usually delivers is a metaphor: the more constraints, the tighter the problem; the shorter
the description, the better the structure. What the reader is owed is a table of boundaries:
what the deficit and the description length can each define, what they can compute, and
where they meet a wall that is either undecidable or incompressible. This paper pays
that debt.
Three questions are put. First, how hard is the zero-deficit test, and what controls
the smallest and the average size of the failure. Second, can the whole task of “shortest
description among approximately satisfying candidates” be handed to one programme
that returns an optimal candidate for every constraint system. Third, what is the relation
between description length as a score, the probability reading of that score, and the coding
lower bound, and under what condition is the relation an identity. The three questions
correspond to the five theorems: Theorem 2.3 answers the gap side of the first, Theorem
3.1 the counting side of the first, Theorem 4.2 the second, and Theorems 5.4 and 5.3 the
third.
1.2
Three objects and two disciplines
Only three objects are used.
The candidate space X is a finite set {0, 1}n or the
countable set N. A constraint set C is a family of predicates from X to {0, 1}, with the
convention that c(x) = 0 exactly when x violates c. A description scheme is an injection
L: X →{0, 1}∗, with ℓ(x) = |L(x)|; if no string in L(X) is a proper prefix of another, L
is called a prefix code.
Two disciplines are kept throughout. First, every quoted classical theorem is stated
exactly, with its domain of application, and is marked as quoted rather than proved;
a quoted theorem is never counted as a new result.
Second, every theorem that the
paper claims to prove carries a proof complete enough to be checked line by line, and no
proof ends with “obviously” or “similarly”. The consequence is the shape of the paper:
Theorems 2.3 to 5.3 have complete proofs, while the Cook–Levin theorem, Chaitin’s
theorem and the source coding theorem appear as quoted background, stated but never
claimed as new. One classical lemma on minimally unsatisfiable formulas is mentioned
once as background and is used nowhere: a minimally unsatisfiable formula has at least
one more clause than the number of variables that occur in it [3].
1.3
The list of results
Table 1.1 is the list of results in the order in which they are proved, with the instrument
that carries each proof.
2

Table 1.1: The five proved theorems and the two quoted localisations. The third column names
the instrument of the proof, the fourth the section in which the statement is proved or quoted.
item
statement
instrument
place
Thm. 2.3
deficit at most m · 2−k, and the bound is attained
linearity of expectation,
block construction
2.3
Thm. 3.1
2ℓB(m, k, t) < 1 forces a formula under which all short descriptions
have positive deficit
Kraft counting, first
moment
3.3
Thm. 4.2
no everywhere halting deficit minimiser over a countable candidate
space
reduction from halting
4.3
Thm. 5.4
under a prefix prior MDL and MAP have the same solutions
logarithms, Kraft
5.3
Thm. 5.3
E[ℓ] ≥H and some code has E[ℓ] < H + 1
Gibbs, Huffman
5.2
Quotation
3.1
zero deficit is NP-complete on finite candidates
Cook–Levin
3.1
Quotation
4.1
a consistent enumerable system does not prove K(s) > cT
Chaitin
4.4
The first five rows are proved in this paper; the last two are localisations quoted from
the literature, and they play a different role in the argument, which is the reason for the
separate column.
1.4
Related work and the place of the five theorems
The literature that meets here falls into four groups, and it is worth saying which
statement belongs to which.
The complexity of constraint satisfaction is the first group. The Cook–Levin theorem
[1, 2] places the zero-deficit test at NP, and the textbook of Kleine B¨uning and Lettmann
[3] collects the structural theory of propositional formulas, including the deficiency lemma
for minimally unsatisfiable formulas that is mentioned once above. What that group does
not supply is a quantitative statement about the average deficit of a random formula at
fixed clause length: it gives the worst case, not the mean.
The second group is information theory. Shannon’s source coding theorem [5], the
Kraft inequality [4] and the treatment of Cover and Thomas [6] give the two-sided bound
of Theorem 5.3 and the rate–distortion form of Theorem 3.5. The proofs given here are
the standard interval and prefix-tree arguments, written out because the paper uses them
as instruments rather than as results.
The third group is the theory of description. Solomonoff [12], Kolmogorov [7], Chaitin
[8] and the monograph of Li and Vit´anyi [10] supply Kolmogorov complexity, its incom-
pleteness phenomenon and the invariance theorem that makes the notion canonical up to
an additive constant. Rissanen’s minimum description length principle [9] supplies the
score that Theorem 5.4 compares with the posterior.
The fourth group is the no free lunch literature. Wolpert and Macready [11] prove that
under a uniform prior over objectives the average performance of a non-revisiting search
is independent of the search rule; Appendix F gives the finite form as a self-contained
proposition, because the paper uses the statement only as a localisation and never as a
step in a proof.
Against these four groups the contribution here is again narrow: Theorems 2.3 to
5.3 are elementary and are proved for completeness, the combination of Kraft counting
with the binomial tail in Theorem 3.1 is the one place where the two instruments are
3

multiplied, and the boundary table of Section 6 is the part that the paper asks the reader
to use.
Section 2 fixes the definitions, proves the decomposition identity, the monotonicity, the
mean theorem with its tightness and the invariance of the deficit under homomorphisms.
Section 3 joins descriptions to deficits, gives the numerical table of the binomial tail, the
decidable island of Horn formulas and the rate–distortion bound. Section 4 locates the
zero-deficit existence problem in the arithmetic hierarchy and proves that no global selec-
tor exists. Section 5 proves the two-sided coding theorem and the MDL–MAP identity,
including its tempered family and the counterexample that shows where the identity fails.
Section 6 collects the five boundaries, classifies the assertions of the paper by who de-
cides their truth, answers three objections and turns the table into three operating rules.
Section 7 concludes. The ledger of numbered statements, the consistency check and the
record of discarded claims follow the conclusion; the appendices contain the prefix-tree
proof of Kraft, the small-parameter checks of the tightness construction, the numerical
details of the binomial tail, the Gibbs proof, the Huffman example, the finite no free lunch
proposition, the terminology table, two runs of unit propagation, the rate–distortion log-
arithms, ten self-check questions, the symbol table, the status ledger of assertions, the
index of techniques with the open problems, five exercises and the recomputation files
with their hashes.
2
Constraint systems and the deficit
2.1
Basic definitions
Let X be a candidate space. A constraint is a predicate c: X →{0, 1}, with c(x) = 0
meaning that x violates c and c(x) = 1 that x satisfies c. A constraint set C is a finite
set of constraints. For x ∈X the deficit is
δC(x) =
{c ∈C : c(x) = 0}
,
and the minimal deficit is δ∗(C) = minx∈X δC(x). If X is finite the minimum is attained; if
X is countably infinite and the infimum is not attained at any point, we write δ∗(C) = ∞.
Conjunctive normal form is the standard example. The variable set is V with |V | = n.
A literal is x or ¬x; a clause is a disjunction of finitely many literals; a formula F is a
conjunction of finitely many clauses, regarded as a finite set of clauses without repetitions.
If every clause contains exactly k distinct literals, F is a k-clause formula. For a truth
assignment a ∈{0, 1}n, the number δF(a) is the number of clauses violated by a, in
agreement with the definition above. We write c(F) for the number of clauses and v(F)
for the number of variables that occur in F.
Three notions must be kept apart. Satisfiable means δ∗(F) = 0. The approximate
satisfaction threshold is the least t for which an assignment with δF(a) ≤t exists. Mini-
mally unsatisfiable means that F is unsatisfiable and that deleting any single clause of F
leaves a satisfiable formula. The third notion describes the smallest incompressible kernel
of a zero-deficit failure, and the background lemma quoted in Section 1 says that such a
4

kernel has at least one more clause than the number of variables that occur in it. The
lemma is recorded as background only and is used as a hypothesis nowhere.
2.2
The decomposition identity and monotonicity
Proposition 2.1 (Decomposition identity). For any constraint sets C1, C2 and any
x ∈X,
δC1∪C2(x) = δC1(x) + δC2(x) −δC1∩C2(x).
What the label preserves.
the identity as an inclusion–exclusion statement about the
sets of violated constraints. How it is misread. reading it as an identity for the minimal
deficits δ∗, which it is not.
Proof. For each constraint c consider the indicator 1[c(x) = 0].
If c ∈C1 ∪C2, the
indicator equals 1 exactly when c is violated and belongs to C1 or to C2, and inclusion–
exclusion over the two families gives the identity. If c /∈C1 ∪C2, both sides receive no
contribution from c.
Proposition 2.2 (Monotonicity). If C1 ⊆C2 then δC1(x) ≤δC2(x) for every x, and
hence δ∗(C1) ≤δ∗(C2).
What the label preserves. monotonicity in the constraint set alone. How it is misread.
reading it as subadditivity of the minimal deficit over unions, which fails.
Proof. The set of constraints of C2 violated by x contains the set of constraints of C1
violated by x, so the count does not decrease. Taking the infimum over x preserves the
inequality.
Proposition 2.2 cannot be strengthened to the claim that more constraints are harder
to satisfy by an amount that adds up.
The map C 7→δ∗(C) is monotone but not
modular, because the worst case of a conjunction is carried by different candidates in
different conjuncts. The smallest example: let c1 forbid x = 0 and c2 forbid x = 1 on
X = {0, 1}. Then δ∗({c1}) = 0 and δ∗({c2}) = 0, while δ∗({c1, c2}) = 1. Two constraints
each admit a zero-deficit point and their conjunction admits none. The lesson is that the
deficit is produced by the superposition of local constraints, and that the minimum after
superposition cannot be predicted by adding the local minima.
2.3
The deficit mean theorem and its tightness
Theorem 2.3 (Deficit mean theorem). Let F be a k-clause formula on n variables with
m clauses. Then there is an assignment a ∈{0, 1}n with
δF(a) ≤

m · 2−k
.
Moreover the constant 2−k cannot be lowered: for every k, every positive integer t and
every n ≥tk there is a k-clause formula Ft with m = t · 2k clauses, on n variables of
which tk take part in the block construction, such that δFt(a) = t for every assignment a,
that is, δ∗(Ft) = m · 2−k.
5

What the label preserves. the existence of one assignment whose deficit is at most the
mean, and the attainability of the mean by an explicit formula family. How it is misread.
reading the statement as the existence of a zero-deficit assignment, which requires m ·
2−k < 1.
Proof. Let A be uniformly distributed on {0, 1}n. For a k-clause C, with its literals read
as positive or negated variables, A violates C exactly when every literal of C is false
under A. This fixes the values of the k variables of C in a single way and leaves the other
n −k variables free, so Pr[A violates C] = 2−k. By linearity of expectation,
E

δF(A)

=
X
C∈F
Pr[A violates C] = m · 2−k.
Since δF(A) takes values in the non-negative integers, some assignment a satisfies δF(a) ≤
E[δF(A)] = m · 2−k, and the left side is an integer, so it is at most ⌊m · 2−k⌋.
For the tightness, split the variable set into t disjoint k-element blocks B1, . . . , Bt. On
each block Bj take all 2k clauses that can be formed from its variables, one for each choice
of sign pattern. Let Ft be the conjunction of these t · 2k clauses. Fix any assignment
a. On the block Bj the assignment gives each variable a definite value; taking for each
variable the literal that is false under a produces one clause Cj all of whose literals are
false under a. Conversely, any clause different from Cj has at least one literal that agrees
with the value given by a and is therefore true. Hence exactly one of the 2k clauses of
block Bj is violated by a, namely Cj. The blocks use disjoint variables, so the violations
add up and δFt(a) = t for every a. This gives δ∗(Ft) = t = m · 2−k with ⌊m · 2−k⌋= t, so
the bound is attained.
The proof uses two facts only: every k-clause is violated by a uniformly random assign-
ment with probability 2−k, and linearity of expectation does not require independence
between clauses. The tightness construction runs the two facts backwards: inside a block
all sign patterns are present, which makes the number of violations independent of the
assignment, and the blocks are disjoint, which makes the total additive. The bound of
Theorem 2.3 is therefore not a loose estimate but the best uniform bound available for
the class.
On the decidability side one classical localisation should be recorded. Deciding whether
an assignment with δF(a) = 0 exists is the satisfiability problem, and it is NP-complete;
this is the content of the Cook–Levin theorem, quoted here and not proved.
Quotation 3.1 (Cook 1971; Levin 1973). Boolean satisfiability is NP-
complete [1, 2].
The quotation does not contradict Theorem 2.3. The theorem gives a computable
guarantee that some not-too-bad assignment exists; the Cook–Levin theorem says that
deciding whether a zero-deficit assignment exists is hard in polynomial time.
Taken
together they describe the picture: it is easy to find an assignment whose number of
violations does not exceed the average, and hard to decide whether the number can be
pushed to zero.
For a fixed clause length k there are sharper threshold phenomena,
6

random k-clause formulas becoming unsatisfiable with high probability once the ratio of
clauses to variables passes a critical value; the paper does not use the location of that
threshold and uses only the first moment bound of Section 3.3, which is elementary and
can be checked line by line but lies at a distance from the threshold.
2.4
A small enumeration
The four small constraint systems listed below in prose mode are used to check the
definitions. Each gives the number of variables, the clause set, the minimal deficit ob-
tained by enumerating all 2n assignments in lexicographic order, and an assignment that
attains it. The readings were produced by the script of Appendix A.
Four small constraint systems (prose mode). Row 1: F = {(x)} with n = 1, m =
1, δ∗= 0, attained by x = 1. Row 2: F = {(x), (¬x)} with n = 1, m = 2, δ∗= 1,
attained by both x = 0 and x = 1. Row 3: F = {(x), (¬x ∨y), (¬y)} with n = 2, m =
3, δ∗= 1, with no zero-deficit assignment.
Row 4: all four 2-clauses on (x, y) with
n = 2, m = 4, δ∗= 1, every assignment violating exactly one. The fourth row is the
tightness construction of Theorem 2.3 at k = 2, t = 1; the readings were produced by the
script of Appendix A.
The last row is exactly the tightness construction at k = 2, t = 1: the four clauses
are violated one each by the four assignments, so the minimal deficit is one, equal to
m · 2−k = 4 · 2−2 = 1. The second row shows that the minimum can be attained twice;
the third row shows a formula whose minimal deficit is positive although no single clause
is contradicted by another.
2.5
Homomorphisms and the invariance of the deficit
Does the deficit depend on how the symbols are written?
Renaming a constraint
system, or changing its base set, should leave the deficit unchanged, and mapping the
candidate space while keeping only part of the constraint information should not increase
it. Both intuitions are made into a definition and a proposition, and they are the minimal
structural requirement for bookkeeping across layers.
Definition 2.4 (Homomorphism of constraint systems). Let (X, C) and (Y, D) be con-
straint systems.
A pair of maps (φ, σ) is a homomorphism from (X, C) to (Y, D) if
φ: X →Y is a map, σ: D →C is injective, and for all d ∈D and x ∈X
σ(d)(x) ≤d
 φ(x)

.
The reading of the inequality is: if the source constraint σ(d) takes the value one at
x, that is, is satisfied there, then the target constraint d takes the value one at the image
point. The contrapositive is more intuitive: if d is violated at the image point, then σ(d)
is violated at the preimage point.
Proposition 2.5 (Homomorphisms do not increase the deficit). If (φ, σ) is a homo-
morphism from (X, C) to (Y, D), then δD(φ(x)) ≤δC(x) for every x ∈X, and hence
δ∗(D) ≤δ∗(C).
7

What the label preserves. the one-sided inequality, together with the counting argument
that produces it. How it is misread. reading it as an equality, which fails for collapsing
maps.
Proof. For x ∈X let VD = {d ∈D :
d(φ(x)) = 0} be the set of target constraints
violated at the image point. If d ∈VD then by the contrapositive of the defining inequality
σ(d)(x) = 0. Since σ is injective, the map d 7→σ(d) injects VD into {c ∈C : c(x) = 0},
so |VD| ≤δC(x). The left side is δD(φ(x)). Taking the infimum over x gives δ∗(D) =
miny δD(y) ≤minx δD(φ(x)) ≤minx δC(x) = δ∗(C).
Definition 2.6 (Isomorphism). If (φ, σ) and (ψ, τ) are homomorphisms from (X, C) to
(Y, D) and from (Y, D) to (X, C), with φ and ψ mutually inverse bijections and σ and
τ mutually inverse bijections, the two systems are called isomorphic, written (X, C) ∼=
(Y, D).
Corollary 2.7 (Invariance). If (X, C) ∼= (Y, D) then δ∗(C) = δ∗(D), and x 7→φ(x) is a
bijection between the sets of minimal-deficit points of the two systems.
What the label preserves. invariance of the numerical value at the level of isomorphism
classes, not at the level of particular maps. How it is misread. reading it as an invariance
under arbitrary re-encodings, which Proposition 2.5 does not give.
Proof. Apply Proposition 2.5 in both directions: δ∗(D) ≤δ∗(C) and δ∗(C) ≤δ∗(D),
hence equality. If x is a minimal-deficit point of C then δD(φ(x)) ≤δC(x) = δ∗(C) =
δ∗(D), so φ(x) is a minimal-deficit point of D; the same argument with ψ returns minimal
points of D to minimal points of C, and the two maps are inverse.
The corollary says that the numerical value of the deficit is an isomorphism invariant of
the constraint system and does not depend on the naming of the variables or on the choice
of the base. Proposition 2.5 gives only a one-sided inequality, and the reverse direction
fails in general: mapping two incomparable candidates to the same image point lowers
the deficit of the target system artificially. The smallest example of the failure: take
X = {0, 1} and let C consist of the two constraints c1 forbidding 0 and c2 forbidding 1;
take Y = {∗} and let D consist of the single always-satisfied constraint. Let φ send both 0
and 1 to ∗and let σ(d) = c1. The defining inequality holds, since c1(x) ≤d(φ(x)) = 1 for
all x. Then δ∗(D) = 0 < 1 = δ∗(C). The deficit drops strictly under the collapsing map,
and the amount by which it drops is exactly the information that the collapse destroys.
Reading the proof of Proposition 2.5 word by word shows that it uses two properties
only: the violation relation is preserved by the homomorphism, and the constraint map
is injective, so that no violation is counted twice. These are minimal requirements, and
any later discussion of a map from one layer of bookkeeping to another should satisfy at
least them, since otherwise the books cannot be reconciled.
8

3
Zero deficit and short descriptions
3.1
The finite case: zero deficit is NP-complete
On a finite candidate space the zero-deficit test has a definite complexity. Encode an n-
variable CNF formula and an assignment as binary strings; deciding whether x ∈{0, 1}n
with δF(x) = 0 exists is deciding whether F is satisfiable.
The quoted theorem plays one role here, namely that of a localisation:
in any
polynomial-time verifier, checking the constraints one by one is polynomial, so the zero-
deficit test lies in NP, and its completeness says that unless P=NP no polynomial-time
algorithm decides zero deficit for all formulas. It must be stressed that on a finite can-
didate space the zero-deficit test is computable: enumerating the 2n assignments always
halts. NP-completeness speaks about time, not about computability. The computability
boundary appears only in Section 4, after the candidate space is allowed to be countably
infinite.
3.2
Description schemes, prefixes and Kraft counting
Let L: {0, 1}n →{0, 1}∗be injective with values in binary strings. Call L a prefix
code if for x̸ = y the string L(x) is not a proper prefix of L(y), and write ℓ(x) = |L(x)|.
For an integer ℓ≥0 the short-description ball is
Aℓ= {x ∈{0, 1}n : ℓ(x) ≤ℓ}.
Quotation 3.2 (Kraft 1949). For any prefix code L with a finite domain,
P
x 2−ℓ(x) ≤1 [4].
The proof is given in Section 5.1 and again, by a different argument, in Appendix A;
it uses only the fact that prefix freedom makes the associated binary intervals pairwise
disjoint. From the quotation the counting bound used repeatedly below follows at once:
|Aℓ| ≤2ℓ.
Indeed P
x∈Aℓ2−ℓ≤P
x 2−ℓ(x) ≤1, and multiplying by 2ℓgives the bound. Its meaning
is that descriptions of length at most ℓcan name at most 2ℓcandidates, whatever the
design of the scheme; the bound depends on prefix freedom alone and on nothing else
about the code.
3.3
The short description theorem
The description is now joined to the constraints. Fix n ≥k ≥1 and m ≥1. Let
R(n, k) be the set of all k-clauses on n variables: each clause is formed from k distinct
variables, each carrying a positive or a negated literal, so |R(n, k)| =
 n
k

2k. Put the
uniform distribution on R(n, k) and let C = (C1, . . . , Cm) be a random formula whose
clauses are drawn independently and uniformly from R(n, k).
For a fixed assignment x ∈{0, 1}n the events Ex = “x violates Cj”, j = 1, . . . , m,
are independent, and the computation in the proof of Theorem 2.3 gives Pr[Ex] = 2−k.
9

Hence δC(x) has the binomial law Bin(m, 2−k). Write
B(m, k, t) =
t
X
j=0
m
j

2−kj 1 −2−km−j
for the probability that Bin(m, 2−k) does not exceed t, with the convention B(m, k, t) = 0
for t < 0.
Theorem 3.1 (Short description and positive deficit). Let L be any prefix code on {0, 1}n
and Aℓ= {x : ℓ(x) ≤ℓ}. If
2ℓ· B(m, k, t) < 1,
then there is a formula C consisting of m clauses of length k such that δC(x) ≥t + 1 for
every x ∈Aℓ.
What the label preserves. the existence of a formula that keeps every short description
away from the low-deficit region, under a numerical hypothesis that can be checked. How
it is misread. reading the hypothesis as necessary, so that failure of the inequality is read
as the absence of such a formula.
Proof. The random variable N = |{x ∈Aℓ: δC(x) ≤t}| has expectation
E[N] =
X
x∈Aℓ
Pr[δC(x) ≤t] = |Aℓ| · B(m, k, t) ≤2ℓ· B(m, k, t) < 1,
where the middle equality uses that for each fixed x the number of violations has the
law Bin(m, 2−k), and the inequality uses the counting bound. Since N is a non-negative
integer random variable, the alternative N ≥1 for every formula would force E[N] ≥1,
contradicting E[N] < 1; hence some formula C in the support satisfies N = 0, that is,
δC(x) > t for every x ∈Aℓ, and since the deficit is an integer, δC(x) ≥t + 1.
The theorem twists two elementary facts together: Kraft counting bounds the number
of candidates that short descriptions can name, and a random clause set makes each fixed
candidate fall into the region of deficit at most t with probability B(m, k, t). When the
product is below one, some formula keeps all short-description candidates out of the low-
deficit region. The structure is that of a counting proof of existence, so no constructive
algorithm is produced; what is produced is a numerical inequality, every line of which a
reader can check on a calculator.
Taking t = 0 turns the hypothesis into 2ℓ(1 −2−k)m < 1. If in addition Aℓis taken to
be the whole cube, for instance by using a fixed-length n-bit code so that ℓ= n and An =
{0, 1}n, one obtains the standard first moment unsatisfiability bound: if 2n(1−2−k)m < 1
then an unsatisfiable k-clause formula exists. That is the special case of Theorem 3.1 in
which the short-description ball covers the whole space, and its numerical content is that a
random formula is unsatisfiable with high probability once m exceeds n/ log2
 1/(1−2−k)

.
What Theorem 3.1 adds is that it does not require the ball to be the whole space: it
speaks about an arbitrary prefix code, so that for a description scheme close to optimal
compression the inequality describes a formula under which every assignment nameable
by a programme of length at most ℓcarries a positive deficit.
10

3.4
The numerical table
Table 3.1 gives, for nine parameter sets, the largest integer ℓsatisfying the inequality,
together with the logarithm that verifies it. The computation is done in natural loga-
rithms: with s = B(m, k, t) the inequality is equivalent to ℓ< log2(1/s); the column ℓ
is the largest integer below that logarithm and the last column is ln(2ℓs) at that integer,
which must be negative. The readings are those of the script of Appendix A, computed
with the log-sum-exp arrangement described in Appendix C.
Table 3.1: The largest admissible description length for nine parameter sets. The fifth column
is log2(1/s) with s = B(m, k, t), the sixth the largest integer below it, the seventh the
verification ln(2ℓs), which is negative in every row.
n
k
m
t
log2(1/s)
largest ℓ
ln(2ℓs)
100
3
2000
0
385.29
385
−0.20
100
3
2000
5
351.39
351
−0.27
100
3
2000
10
325.48
325
−0.33
100
3
1000
0
192.65
192
−0.45
100
2
500
0
207.52
207
−0.36
100
2
500
5
177.51
177
−0.35
100
4
5000
0
465.55
465
−0.38
60
3
300
0
57.79
57
−0.55
60
3
300
3
44.03
44
−0.02
Every row is a direct arithmetic check of the inequality: the last column is negative, so
a formula exists at that length, and increasing ℓby one makes the column positive, after
which the inequality guarantees nothing. The first row, for example, has s = (7/8)2000, so
ln s = 2000 ln(7/8) = −267.063, while 385 ln 2 = 266.862, giving ln(2385s) = −0.201 < 0.
Theorem 3.1 then produces a formula of two thousand ternary clauses under which every
assignment named by a description of length at most 385 violates at least one clause; and
if the description uses a fixed-length 100-bit code, taking ℓ= 100 gives 100 ln 2−267.063 =
−197.75 < 0, so such a formula is unsatisfiable.
11

100
200
300
1
2
3
4
5
6
7
8
9
row of Table 3.1
log2(1/s)
Figure 3.1: The logarithm log2(1/s) of the nine rows of Table 3.1, drawn to a common vertical
scale of one centimetre per hundred units. The seventh bar is the largest of the nine, at
465.55, and the last two bars are the two rows with n = 60, where the admissible length is
only a few dozen bits. The bars are read together with the last column of the table: a bar of
height h admits every integer length up to ⌊h⌋and no larger.
3.5
Horn formulas: a decidable island inside the boundary
NP-completeness is a worst-case statement. Restricting the clause class to Horn clauses
brings the zero-deficit test back into polynomial time, with a complete correctness proof.
The passage shows where the boundary recedes: it is not a single wall, it has a decidable
inner layer.
Definition 3.2 (Horn clause and Horn formula). A clause is a Horn clause if it contains
at most one positive literal. A formula is a Horn formula if every clause is Horn. A
Horn clause has one of two shapes: it contains one positive literal y and several negated
literals, (¬x1 ∨· · · ∨¬xk ∨y), or it contains no positive literal, (¬x1 ∨· · · ∨¬xk). A
positive unit clause (y) is the first shape with k = 0.
Definition 3.3 (Unit propagation). Input: a Horn formula F. Set the forced set S = ∅
and repeat the following two steps until neither applies.
12

(a) If there is a clause (¬x1 ∨· · · ∨¬xk) with x1, . . . , xk all in S, report unsatisfiable
and halt.
(b) If there is a clause (¬x1 ∨· · · ∨¬xk ∨y) with x1, . . . , xk all in S and y /∈S, add y
to S.
If neither step applies, output the assignment a with a(x) = 1 exactly for x ∈S.
Theorem 3.4 (Horn decision). For every finite Horn formula F, when unit propagation
halts: (i) if it reports unsatisfiable then F is unsatisfiable; (ii) if it outputs an assignment
a then a satisfies F, and for every satisfying assignment b of F and every variable x
one has a(x) ≤b(x). Hence unit propagation decides satisfiability of Horn formulas in
polynomial time, and the assignment it outputs is the unique minimal model of F.
What the label preserves. the two conclusions, one about refutation and one about a
canonical model that is minimal coordinatewise. How it is misread. reading the output
as an arbitrary model, or as minimal in the number of true variables only.
Proof. (i) First an invariant: throughout the run, S is contained in the set of variables
that every satisfying assignment b of F sets to one. Initially S = ∅and the claim is
void. Inductive step: if (b) adds y because of the clause C = (¬x1 ∨· · · ∨¬xk ∨y)
with x1, . . . , xk ∈S, then by the inductive hypothesis every model b has b(xi) = 1 for
all i; since b satisfies C and the first k literals are false under b, necessarily b(y) = 1.
So S only ever collects variables that all models set to one. If (a) fires, there is a clause
D = (¬x1 ∨· · · ∨¬xk) with x1, . . . , xk ∈S; any model b has b(xi) = 1 for all i, so all
literals of D are false under b and b does not satisfy D, a contradiction. Hence no model
exists.
(ii) Let the algorithm halt at a fixed point and output a. First check that a satisfies
F. For a clause without positive literal, D = (¬x1 ∨· · · ∨¬xk): if all its variables were
in S, step (a) would still fire at the fixed point, contradicting that neither step applies;
so some xi /∈S, whence a(xi) = 0 and D is satisfied. For a clause with positive literal,
C = (¬x1 ∨· · · ∨¬xk ∨y): if all xi ∈S then y ∈S at the fixed point, since otherwise
step (b) would fire, so a(y) = 1 and C is satisfied; if some xi /∈S then a(xi) = 0 and C
is satisfied as well. The positive unit (y) is the case k = 0: then y ∈S and the clause is
satisfied. Hence a is a model.
For minimality, let b be any model. By the invariant of (i), S ⊆{x : b(x) = 1}, and a
is by definition the characteristic function of S, so a(x) ≤b(x) for all x. In particular a
minimal model, if it exists, is unique, being determined as the coordinatewise minimum
over all models.
The theorem carries three layers of information. First, satisfiability of Horn formulas
lies in P: each variable enters S at most once and the tests can be arranged in linear time.
Second, the minimal model is a canonical representative: when a zero-deficit assignment
exists, unit propagation returns the coordinatewise least one, which is the natural solution
of the deficit problem inside the decidable island. Third, the set of models is closed under
coordinatewise intersection, so the models of a Horn formula form a meet-closed lattice,
and that structural property is the reason the propagation converges.
13

3.6
Descriptions with tolerated error: the rate–distortion bound
Theorem 5.3 pins the lower bound of the description length to the entropy. If recon-
struction is allowed to err, the bound relaxes by an amount controlled by the volume of
the error ball. The following form is the companion of Theorem 5.3 and is the interface
to the entropy and cardinality bookkeeping of the quantitative layer.
The setting: X is finite, p is a probability on X, d: X × X →[0, ∞) is a distortion
function and δ ≥0. A description scheme with tolerated error consists of a prefix code
L: X →{0, 1}∗and a decoder D: {0, 1}∗→X with d(x, D(L(x))) ≤δ for every x. Write
ˆx(x) = D(L(x)) and B(ˆx) = {x ∈X : d(x, ˆx) ≤δ} for the δ-ball.
Theorem
3.5
(Rate–distortion bound). For any prefix description scheme with
d(x, ˆx(x)) ≤δ,
H(X) ≤Ep[ℓ(X)] +
X
x
p(x) log2
B(ˆx(x))
.
What the label preserves. the necessary condition on the expected length, with the error
volume as an explicit slack. How it is misread. reading the bound as sufficient for the
existence of a code attaining it.
Proof. Since ˆx = D ◦L is a deterministic function of X, one has H(X, ˆx(X)) = H(X),
and the chain rule gives
H(X) = H(ˆx(X)) + H(X | ˆx(X)).
For the first term: ˆx(X) is a function of X, so H(ˆx(X)) ≤H(X), and by Theorem 5.3
H(X) ≤Ep[ℓ(X)]; hence H(ˆx(X)) ≤Ep[ℓ(X)]. For the second term: for each value
v of ˆx(X), conditioned on ˆx(X) = v the support of X is contained in B(v), because
d(X, v) ≤δ holds identically. A discrete entropy does not exceed the logarithm of the
size of its support, so H(X | ˆx(X) = v) ≤log2 |B(v)|, and taking expectations gives
H(X | ˆx(X)) ≤P
x p(x) log2 |B(ˆx(x))|. Adding the two estimates gives the claim.
Corollary 3.6. If an integer M satisfies |B(v)| ≤M for every v, then Ep[ℓ(X)] ≥
H(X) −log2 M.
What the label preserves. the specialised bound under a uniform volume cap. How it is
misread. reading the cap as a property that holds automatically, which it does only for
the discrete distortion with small δ.
Proof. Insert |B(v)| ≤M into Theorem 3.5: H(X) ≤E[ℓ] + log2 M.
The reading of the corollary is that tolerating error amounts to granting every recon-
struction point an admissible ball of volume at most M, and the code must still spend
the entropy minus the logarithm of that volume. When δ = 0 each ball degenerates to
a single point under the usual convention d(x, x) = 0, M = 1, and the corollary returns
the lower bound E[ℓ] ≥H(X) of Theorem 5.3. Table 3.2 gives the numerical values on
the Hamming cube.
14

Table 3.2: The rate–distortion bound on the Hamming cube of dimension ten. The third
column is the ball volume V (10, t) = P
i≤t
 10
i

, the fourth the resulting lower bound
10 −log2 V (10, t) in bits.
radius t
V (10, t)
log2 V
bound 10 −log2 V
0
1
0.0000
10.000
1
11
3.4594
6.541
2
56
5.8074
4.193
3
176
7.4594
2.541
4
386
8.5925
1.408
5
638
9.3174
0.683
Each step in the radius inflates the ball at the rate of binomial coefficients, and the
bound falls quickly; at radius five it is below one bit, so that when half of the coordinates
may be wrong the compression bound hardly constrains the code length any more.
One misreading must be blocked: the bound of Theorem 3.5 is a necessary condition,
not a sufficient one. Attaining the rate–distortion function requires a separate random
coding argument, which lies outside this paper. What is claimed here is the direction of
the lower bound, with its hypotheses written in full: finite X, prefix code, deterministic
decoder, uniform error bound δ. Relaxing any one of them, for instance by allowing
a randomised decoder or an average rather than a pointwise error, requires a separate
derivation.
4
The computability boundary of deficit minimisation
4.1
Finite and infinite candidate spaces
Section 3 has already shown that on a finite candidate space the minimal deficit can
be computed by enumeration: computability is not an obstacle there, only time is. Be-
cause on a finite candidate space the task of outputting a minimal-deficit candidate is
always completed by a finite enumeration, any incomputability statement has to move
the candidate space to infinity. The standard setting of this section is the following. The
candidate space is X = N. A constraint system is a finite table (p1, . . . , pr) in which
each pi is the index of a Turing machine computing a predicate pi : N →{0, 1} that halts
everywhere; such a table is called a computable constraint system. The deficit is defined
as before, δC(x) = |{i : pi(x) = 0}| and δ∗(C) = minx∈N δC(x), with δ∗(C) = ∞when the
infimum is not attained.
4.2
The arithmetic position of zero-deficit existence
Proposition 4.1. Let K = {C : ∃x ∈N δC(x) = 0} be the set of computable constraint
systems with a zero-deficit point. Then K is Σ1-complete.
What the label preserves. the exact position of the existence problem in the arithmetic
hierarchy, obtained by a reduction from halting. How it is misread. reading the statement
as a claim about particular instances, for which the question is decidable.
15

Proof. First K ∈Σ1. Given C = (p1, . . . , pr), the condition δC(x) = 0 is equivalent to
pi(x) = 1 for all i, which is decidable by running the machines pi(x) to termination one
after the other. So K is defined by an existential quantifier over x applied to a decidable
predicate, which is the definition of Σ1.
Second, Σ1-hardness. Let M be a Turing machine and build a system CM with a
single predicate p, where p(x) = 1 exactly when x encodes a legal halting computation
history of M on the empty input: the history has some length T, its 0-th configuration is
the initial one, its T-th configuration is a halting one, and consecutive configurations are
joined according to the transition table of M. Whether a given x is such an encoding is
an elementary decidable condition, so p halts everywhere and CM is a legal computable
constraint system. Now δCM(x) = 0 for some x holds exactly when M halts on the empty
input. Since the halting problem is Σ1-complete, so is K.
The intuitive content is that the existence of a zero-deficit point is as hard as halting:
it can neither be decided, nor be captured uniformly at any level below Σ1.
4.3
The no global selector theorem
Theorem 4.2 (No global selector). There is no everywhere halting Turing machine S
such that for every computable constraint system C with δ∗(C) < ∞the output S(C) is
an x ∈N with δC(x) = δ∗(C).
What the label preserves. a negative statement about the existence of a programme under
the three hypotheses of countably infinite candidates, a single programme, and halting
everywhere. How it is misread. reading it as a statement that no minimisation is possible,
or that finite instances are affected.
Proof. Suppose such an S exists. Then S decides the set K of Proposition 4.1: given C,
first compute x∗= S(C), then run the machines pi(x∗) one by one and check whether
all outputs equal one. If δ∗(C) = 0 then δC(x∗) = 0 and the check passes; if δ∗(C) < ∞
with δ∗(C) > 0 the check fails; and if δ∗(C) = ∞the value is ∞by convention and the
check also fails, the run of S and the check being interleaved so that a non-terminating
S(C) is detected. So in every case the procedure halts and decides K, contradicting the
Σ1-completeness of Proposition 4.1, since a Σ1-complete set cannot be decidable.
Only the correctness of S under the promise δ∗(C) < ∞is used. If the promise is
weakened to “return a zero-deficit point whenever one exists”, the conclusion still holds,
because the deciding procedure above passes exactly in the case δ∗(C) = 0.
Placing the theorem next to the finite case of Section 3: on a finite candidate space
minimisation is computable by enumeration, while on an infinite candidate space even
the existence of a zero-deficit point is undecidable, let alone the output of a minimal
point. The first wall met by the programme of using deficit plus minimal description as
a global criterion of generative order is therefore not time but computability. The wall
appears only when the candidate space is infinite, which is why it never shows up on any
finite instance, and that is the source of the impression, common among formalisation
schemes, that everything is already computable.
16

4.4
Two background upper bounds
Quotation 4.1 (Chaitin 1974). Let T be a consistent enumerable formal
system containing enough arithmetic, with a fixed encoding. Then there is
a constant cT such that for no binary string s does T prove the statement
K(s) > cT, where K is the prefix Kolmogorov complexity, the length of the
shortest self-delimiting programme that outputs s [8].
Chaitin’s theorem and Theorem 4.2 divide the labour. The theorem of this paper
says that no algorithm minimises the deficit uniformly over an infinite candidate space;
Chaitin’s theorem says that no formal system proves infinitely many statements of the
form “this string has complexity above a bound”. Both point at the absence of a uniform
minimal-description criterion, one at the algorithmic level and one at the level of proof.
The quotation is background: it is not counted among the five proved theorems, and no
conclusion about the deficit is derived from it.
Quotation 4.2 (Wolpert–Macready 1997; the finite form is proved in
Appendix F). Let X and Y be finite, let f : X →Y be uniformly distributed
over all functions, and let A be a deterministic search that never revisits a
point. Then the sequence of objective values (f(x1), . . . , f(xT)) observed in
the first T steps is uniform on Y T regardless of the rule that selects the points,
so the expectation of any statistic that depends on that sequence alone is
independent of A [11].
The strict statement and its domain matter: finite space, uniform prior, no revisiting,
averages taken over the statistics of the objective-value sequence. The body of the paper
quotes the conclusion only in the boundary table of Section 6 and never uses it as a step
towards a theorem of this section.
4.5
Oracles and the position in the arithmetic hierarchy
Theorem 4.2 says that no global selector exists and Proposition 4.1 that zero-deficit
existence is Σ1-complete. Two localisations give a finer scale of how hard the boundary
is.
Proposition 4.3 (Oracle solvability). Let K be the zero-deficit existence set of Proposi-
tion 4.1 and 0′ the halting oracle. Then: (i) K is decidable relative to 0′; (ii) there is a
function S computable relative to 0′ such that for every computable constraint system C
the value S(C) is a natural number with δC(S(C)) = δ∗(C).
What the label preserves. solvability one jump up, which is exactly one oracle query per
instance. How it is misread. reading it as contradicting Theorem 4.2, which forbids only
oracle-free programmes.
Proof. (i) By Proposition 4.1 the set K is Σ1, and the Σ1 sets are exactly those decidable
relative to 0′: to decide ∃x R(x) with R decidable, ask 0′ whether the machine that
17

searches for an x with R(x) halts. Formally, hand the enumeration programme to 0′ and
ask whether it halts.
(ii) Let C = (p1, . . . , pr), so that δ∗(C) ∈{0, 1, . . . , r}. For t = 0, 1, . . . , r use (i) to
decide ∃x δC(x) ≤t; the first t for which the answer is yes is δ∗(C), which costs at most
r oracle queries. Then find the least x with δC(x) = δ∗(C) by examining x = 0, 1, 2, . . .
in order and asking 0′ about the finite conjunction δC(x) = t; the first x that passes is
the answer. The enumeration halts, since a witness exists.
Together with Theorem 4.2 this says that the selection problem needs exactly one
halting oracle, no more and no less: solvable inside 0′ and unsolvable without it. The
statement turns incomputability from a negative remark into an exact location of a jump.
Table 4.1 classifies the decision problems that occur here. Throughout X = N, the
system C contains r computable predicates, and δC and δ∗(C) are as in Section 4.1.
Table 4.1: The decision problems of the section by quantifier form and level. The first row is
decidable outright, the fourth is complete at its level, and the last is the conjunction of a Σ1
and a Π1 statement.
problem
quantifier form
level
remark
δC(x) = t, given x
decidable
∆0
run the pi(x) to termination
δ∗(C) ≤t
∃x : δC(x) ≤t
Σ1
existential over a decidable predicate
δ∗(C) ≥t
∀x : δC(x) ≥t
Π1
negation of the row above
δ∗(C) = 0
∃x : δC(x) = 0
Σ1-complete
Proposition 4.1
δ∗(C) = t
both of the above
∆2
lower and upper bound at once
In the table the Σ1 form of δ∗(C) ≤t and the Π1 form of δ∗(C) ≥t cannot be
exchanged. Whoever claims that δ∗(C) ≥t can be certified in finitely many steps is
claiming an algorithm that decides a Π1 statement universally, which contradicts Σ1-
completeness: the negation δ∗(C) ≤t −1 would become a decidable Σ1 set. Hence any
lower-bound certificate for the minimal deficit, apart from special cases such as t = 0,
can only be a global mathematical proof and never a finite computation list.
5
Description length: both sides of the coding boundary
5.1
The Kraft inequality and its converse
Quotation 3.2 is used repeatedly below, so its proof is written out in full.
The
proof uses the binary interval model: for a binary string w = w1 . . . wℓlet I(w) =
[0.w1 . . . wℓ, 0.w1 . . . wℓ+ 2−ℓ) be the half-open interval obtained by reading w as the
binary expansion of a number in [0, 1).
Proposition 5.1 (Kraft inequality). Let w1, . . . , wM be pairwise prefix-free binary strings
of lengths ℓ1, . . . , ℓM. Then PM
i=1 2−ℓi ≤1.
What the label preserves. the inequality for a prefix-free family of lengths, together with
the interval geometry that produces it. How it is misread. reading it as a property of
arbitrary codes, which fails, as the family {0, 1, 00} shows.
18

Proof. If w is a prefix of w′ then I(w′) ⊆I(w).
Prefix freedom means that no two
intervals meet: if I(w) and I(w′) intersect, the shorter of the two strings is a prefix of
the longer, because binary intervals correspond to the nodes of the binary prefix tree and
two nodes have intersecting intervals exactly when one is an ancestor of the other. So
{I(wi)} is a family of pairwise disjoint half-open intervals of [0, 1) with lengths 2−ℓi, and
the sum of the lengths is at most one.
Proposition 5.2 (Kraft converse). Let ℓ1, . . . , ℓM be positive integers with P
i 2−ℓi ≤1.
Then there is a prefix code whose word lengths are exactly ℓ1, . . . , ℓM.
What the label preserves. the existence of a prefix code with prescribed lengths under
the Kraft condition. How it is misread. reading the construction as canonical, which it
is not: any admissible family of intervals will do.
Proof. Assume ℓ1 ≤ℓ2 ≤· · · ≤ℓM and argue by induction on i. Before step i the total
used length is P
j<i 2−ℓj, so the remaining room in the unit interval is 1−P
j<i 2−ℓj ≥2−ℓi.
Take the leftmost dyadic interval of length 2−ℓi in the uncovered part, that is, the interval
whose left endpoint is an integer multiple of 2−ℓi. Since all previously chosen intervals
have left endpoints that are multiples of 2−ℓj with ℓj ≤ℓi, those endpoints are also
multiples of 2−ℓi, and therefore the chosen interval is disjoint from all of them. Reading
each interval back as a binary string of the corresponding length produces a prefix-free
family.
The two propositions together describe the whole set of admissible length sequences
for prefix codes: a sequence is admissible exactly when its Kraft sum is at most one.
5.2
The two-sided theorem for description length
Let X be finite, p a probability on X with p(x) > 0 everywhere, and H(p) =
−P
x p(x) log2 p(x) the binary entropy.
Quotation 5.1 (Gibbs inequality; proved in Appendix D). For any
two probabilities p, q on X, P
x p(x) log2
p(x)
q(x) ≥0, with equality exactly when
p = q.
Theorem 5.3 (Two-sided coding bound). For any prefix code L: X →{0, 1}∗the ex-
pected length satisfies
Ep[ℓ] =
X
x
p(x)ℓ(x) ≥H(p).
Conversely, there is a prefix code with
Ep[ℓ] < H(p) + 1.
What the label preserves. the pair of bounds, lower for every code and upper for some
code, together with the exact equality condition. How it is misread. reading the pair as
an exact formula for the optimal length, which holds only for dyadic-rational p.
19

Proof. Lower bound.
Let K = P
x 2−ℓ(x), so that 0 < K ≤1 by Proposition 5.1.
Define q(x) = 2−ℓ(x)/K, a probability on X. Then log2 q(x) = −ℓ(x) −log2 K, that is,
ℓ(x) = −log2 q(x) −log2 K. Taking expectations under p,
Ep[ℓ] = −
X
x
p(x) log2 q(x) −log2 K.
By
the
Gibbs
inequality,
P
x p(x) log2
p(x)
q(x)
≥
0,
which
says
−P
x p log2 q
≥
−P
x p log2 p = H(p).
Also K ≤1 gives −log2 K ≥0.
Adding the two estimates,
Ep[ℓ] ≥H(p) + (−log2 K) ≥H(p). The same computation exhibits the exact equality
condition: K = 1 and p = q, that is, p(x) = 2−ℓ(x) for every x.
Upper bound. Take the length family ℓ′(x) = ⌈log2(1/p(x))⌉. The Kraft sum satisfies
X
x
2−⌈log2(1/p(x))⌉≤
X
x
2log2 p(x) =
X
x
p(x) = 1,
so by the Kraft converse there is a prefix code with ℓ(x) = ℓ′(x) for every x. On the
other hand ⌈log2(1/p(x))⌉< log2(1/p(x)) + 1, and taking expectations under p gives
Ep[ℓ] < H(p) + 1.
The theorem gives sharp bounds in both directions: whatever the design of the prefix
code, each symbol costs at least H(p) bits on average, and the ceiling of the negative
log-likelihood is enough to stay below H(p) + 1.
The gap between the bounds is at
most one bit, so the lower bound for description length is not a loose estimate but a
characterisation up to a single bit. This answers the compression side of the first question
of the introduction: the minimal description length cannot be pushed down indefinitely,
and the floor is the entropy.
5.3
Prefix priors and the MDL–MAP identity
The relation between description length and its probability reading is now stated. Let
the hypothesis class H be finite, with hypotheses that may be finitely many models,
programmes or parameter values, and fix a code L: H →{0, 1}∗. If L is a prefix code,
the normalised prior
p(h) = 2−L(h)
Z
,
Z =
X
g∈H
2−L(g)
is defined, and by Proposition 5.1 Z ≤1, so p is a probability.
Theorem 5.4 (Prefix prior and MDL–MAP). Let H be finite, L: H →{0, 1}∗a prefix
code, p as above, P(D | h) a given quantised likelihood and D fixed data. Then: (i)
for every h, −log2 p(h) = L(h) + log2 Z ≤L(h), with equality for all h exactly when
P
h 2−L(h) = 1; (ii) for every h, −log2[p(h)P(D | h)] = [L(h) −log2 P(D | h)] + log2 Z;
(iii) hence minimising the MDL score L(h) −log2 P(D | h) and maximising the posterior
p(h)P(D | h) have exactly the same solution set, the two scores order any two hypotheses
h1, h2 in the same way, and the log posterior ratio is
log2
p(h1)P(D | h1)
p(h2)P(D | h2) =

L(h2) −L(h1)

+

log2 P(D | h1) −log2 P(D | h2)

.
20

What the label preserves. the two-sided identity between the criteria at fixed prior and
code. How it is misread. reading it as an equivalence between the criteria without a prior,
which is false.
Proof. (i) Taking negative logarithms of p(h) = 2−L(h)/Z gives −log2 p(h) = L(h) +
log2 Z; since Z ≤1 we have log2 Z ≤0, hence −log2 p(h) ≤L(h), with equality for all h
exactly when Z = 1.
(ii) −log2[p(h)P(D | h)] = −log2 p(h)−log2 P(D | h) = L(h)+log2 Z −log2 P(D | h),
which rearranges to the claim.
(iii) By (ii) the two scores differ by the constant log2 Z, independent of h; passing
to negative logarithms exchanges the maximum problem with the minimum problem
without changing the solution set. The formula for the log posterior ratio is (ii) written
for h1 and h2 and subtracted.
The identity is neither asymptotic nor approximate but exact: as soon as the prior
is the prefix prior, the two criteria give the same ordering and the same solution set
on the same hypothesis class.
Two things make it work: the code is a prefix code,
which guarantees Z ≤1 so that the length really is the prior information, and the
prior is the negative exponential of the length.
If the code is not a prefix code the
Kraft sum can exceed one, Z > 1, and by (i) −log2 p(h) = L(h) + log2 Z > L(h), so
the length is no longer the prior information. The words {0, 1, 00}, for instance, have
Kraft sum 1/2 + 1/2 + 1/4 = 5/4, so Z = 5/4 and p(00) = (1/4)/(5/4) = 1/5, while
−log2 p(00) = log2 5 ≈2.322 > L(00) = 2: the shortest word does not carry the largest
prior mass. Parts (ii) and (iii) still hold formally, but the interpretation “minimising the
length maximises the posterior” loses the reading “the length is the information”.
5.4
Equality conditions and uniqueness
The equality condition of Theorem 5.3, namely K = 1 together with p = q, deserves
a separate word. If p(x) = 2−ℓ(x) and the Kraft sum equals one, the lengths are optimal,
and in that case the distribution p is dyadic rational. For a distribution that is not dyadic
rational, Ep[ℓ] > H(p) holds strictly, and the excess is controlled by the sum of −log2 K
and the relative entropy. Optimal compression therefore attains the entropy bound only
in a very special situation, and in all other situations a positive excess remains. The
same holds for the equality condition of Theorem 5.4: when Z = 1 the prior equals 2−L(h)
exactly, and when Z < 1 there is a uniform negative shift that leaves the relative order
of the hypotheses untouched.
5.5
Tempered priors: the edge of the identity
Theorem 5.4 uses the prior p(h) = 2−L(h)/Z. Replacing the base two by an arbitrary
exponential family with parameter β > 0 produces a family of tempered priors, and
inspecting that family shows exactly where the equality condition is pinned.
Definition 5.5. Let H be finite and L: H →N. For β > 0 define pβ(h) = e−βL(h)/Z(β)
with Z(β) = P
g∈H e−βL(g).
21

Proposition 5.6. For every β > 0 and every data set D,
arg max
h∈H

log P(D | h) −βL(h)

= arg max
h∈H

P(D | h) pβ(h)

= arg min
h∈H

βL(h) −log P(D | h)

.
What the label preserves. the equality of the three solution sets at a fixed temperature
and a fixed code. How it is misread. reading it as an identity that survives changes of β
or of the code.
Proof. From pβ(h) = e−βL(h)/Z(β) one gets log pβ(h) = −βL(h) −log Z(β), hence
log

P(D | h)pβ(h)

= log P(D | h) −βL(h) −log Z(β).
The last term does not depend on h, so maximising the left side is the same as maximising
log P(D | h)−βL(h), and changing the sign is the same as minimising βL(h)−log P(D |
h).
When β = ln 2 and L(h) is measured in bits with logarithms to base two, the term
βL(h)/ ln 2 equals L(h), matching the code length of Theorem 5.4; indeed expanding
−log2[p(h)P(D | h)] there produces L(h) −log2 P(D | h), which is the linear score at
β = ln 2. Theorem 5.4 is therefore not an isolated identity but the case β = ln 2 of
Proposition 5.6.
Two limiting cases are worth recording.
As β →0+ the tempered prior tends to
the uniform one and the score degenerates to the maximum likelihood log P(D | h):
the description length no longer takes part in the ordering and the role of the shortest
description disappears. As β →∞the score is dominated by βL(h), so that as soon
as some hypothesis of minimal length has positive likelihood the solution lies among the
shortest hypotheses: the likelihood no longer takes part and the criterion degenerates
to choosing the shortest description. Each intermediate β corresponds to an exchange
rate between length and fit. The exchange rate β = ln 2 singled out by the MDL–MAP
identity has an information-theoretic meaning: it makes the negative logarithm of the
prior equal to the code length in bits, so that the word “length” is at the same time a
probabilistic information content. For other values of β the formal argmax equivalence
survives, but the length term in the score is no longer a code length and the reading
becomes that of a tempered length.
One frequent misuse should be named: presenting Proposition 5.6 as showing that
MDL needs no prior. Every line of the proposition presupposes that pβ is given; without
the prior the expression arg max P(D | h)pβ(h) cannot even be written. What Theorem
5.4 and Proposition 5.6 prove is that, given a class of prefix priors, the two criteria order
the hypotheses in the same way, not that the prior can be eliminated. The choice of the
prior, that is, of β and of the code L, remains an input of the modeller, and different
choices can give different solutions.
22

6
The collected boundaries and their domain
6.1
The five boundaries
Table 6.1 collects the results of the preceding sections by their nature: five proved
theorems, and two quoted localisations that fix the position of the finite case and of the
provability limit.
Table 6.1: The five boundaries of the paper with their exact statements and their place. The
last two rows are quotations, not theorems of this paper.
boundary
exact statement
place
proved
here
deficit gap
some assignment has δ ≤m · 2−k, and the bound is attained
2.3
yes
short description
2ℓB(m, k, t) < 1 forces a formula under which all short descriptions carry
positive deficit
3.1
yes
computability
no global deficit minimiser over a countable candidate space
4.2
yes
probability
a prefix prior makes MDL and MAP share their solutions, the offset being
log2 Z
5.4
yes
compression
Ep[ℓ] ≥H(p), and some code has Ep[ℓ] < H(p) + 1
5.3
yes
complexity
zero deficit is NP-complete on finite candidates
Quotation
3.1
quoted
provability
a consistent enumerable system does not prove K(s) > cT
Quotation
4.1
quoted
The first five rows are the theorems proved here, the last two rows are localisations
quoted from the literature, and the two groups play different roles: the theorems carry
the boundaries of the paper, the quotations say where inside the classical landscape those
boundaries sit.
6.2
Which assertions are decidable and which need a verdict
Table 6.2 classifies the assertions of the paper by who decides their truth. Class P
means decidable by machine; class S means that a single human verdict is needed; class
U means undecidable, or recordable only.
Table 6.2: The assertions of the paper by the kind of decision they require. The third column
names the ground of the classification, the fourth the instrument that carries it out.
assertion
class
ground
instrument
δ∗(F) = t for a given finite formula
P
enumerating 2n assignments costs
O(m2n)
direct enumeration
inequality 2ℓB(m, k, t) < 1 at given parameters
P
finite-precision logarithms can be
checked
Appendix C
a computable system has a zero-deficit point
U
Σ1-complete, Proposition 4.1
reduction from
halting
“this is the shortest description” as a global claim
U
depends on Kolmogorov complexity
not computable
“this formula is a typical product of generative
order”
S
the machine can only list counting
evidence
one human verdict
The scope of the word undecidable must be stated. Proposition 4.1 and Theorem 4.2
concern candidate space N, constraints given by computable predicates, and a single pro-
gramme that must halt and answer on every input. Minimisation over a finite candidate
space is completed by enumeration; asking for the minimal deficit of one fixed formula on
23

one fixed candidate set is not an undecidable question either. Removing any one of the
three hypotheses, infinite candidates, a single programme, halting everywhere, changes
the conclusion accordingly: on finite candidates only a time bound remains; if partial
programmes are allowed the selector may answer on the inputs where it halts without
halting everywhere; and if every instance may have its own dedicated algorithm, incom-
putability does not block the solution of that instance. Wherever Theorem 4.2 is quoted
elsewhere, the three hypotheses should be quoted with it.
6.3
Interfaces to neighbouring problems
The three boundaries of the paper, the computability boundary over infinite candidate
spaces, the complexity boundary between Horn classes and general constraint systems,
and the correspondence boundary between description length and prior probability, bear
directly on three neighbouring problems: under which maps a structure preserves con-
straint relations, which finite model properties a formal language can express, and how
the entropy bound of the quantitative layer interfaces with the description length of the
generative layer. The first needs maps that preserve the violation relation, which is Def-
inition 2.4; the second concerns model-theoretic distinguishability, which is orthogonal
to the computability boundary; the third is supplied by the conditional entropy bound
of Theorem 3.5. These interfaces only say where the conclusions of the paper may be
used; they introduce no extra hypothesis and derive nothing about the paper from the
neighbours.
6.4
The dependency table and the refutation inputs
Table 6.3 lists, for each proved theorem, its hypotheses, its dependencies and the
smallest input on which a refutation could be attempted. A refutation input is a check
object of minimal size such that if the conclusion failed on it the theorem would be false.
Table 6.3: The proved statements with their hypotheses, their dependencies and a refutation
input that can be checked by hand.
statement
hypotheses
depends on
smallest refutation input
2.3
finitely many variables, k-clauses, m
clauses
linearity of
expectation
k = 2, one block of four clauses, four
assignments
3.1
prefix code, random k-clauses, the
inequality
Kraft counting,
binomial law
small n, enumerate random formulas for N
4.2
candidates N, computable predicates,
halting everywhere
halting problem
given M, build CM and check the reduction
5.4
finite class, prefix code, prior of the
theorem
logarithms
words {0, 1, 00}, compute the offset
5.3
finite X, positive probabilities, prefix
code
Gibbs, Kraft
converse
p = (1/3, 1/3, 1/3), compute the lengths
3.4
Horn formula
the propagation
invariant
(¬x ∨¬y) with (x) and (y)
3.5
prefix code, deterministic decoder,
uniform error bound
chain rule, entropy
bound
a single-point ball, which returns 5.3
Every refutation input in the table can be checked by hand, and no row delegates the
check to a machine process that has not been run. Take the input for Theorem 2.3: who-
ever asserts that some k-clause formula has δ∗strictly above m·2−k need only enumerate
the four assignments of the one-block two-clause example, see that each assignment has
24

deficit one, and observe that the assertion fails on that instance. Take the input for
Theorem 5.4: the words {0, 1, 00} have Kraft sum 5/4, so Z = 5/4; whoever asserts
that under a non-prefix code the length is still the prior information need only compute
−log2 p(00) = log2 5 ≈2.322 against L(00) = 2 and see that they differ. Each refutation
input is a finite check on a finite object, and this is a common feature of the theorems:
their statements concern arbitrary sizes, but their falsifications all land on finite instances
that can be settled by hand.
6.5
Three objections and their answers
The first objection: is the Kraft counting bound too loose, so that Theorem 3.1 is
only a trivial existence statement? The answer has two layers. First, the counting bound
|Aℓ| ≤2ℓis sharp: it is attained by taking all strings of length exactly ℓas codewords, so
the counting side cannot be tightened. Second, the binomial tail is an exact probability
and not an upper bound: for a fixed assignment the clauses are independent and uniform,
so the number of violations follows Bin(m, 2−k) precisely. The product inequality at t = 0
reproduces the standard first moment bound, and within the range where the first moment
works there is no room for a first-moment improvement. What Theorem 3.1 adds beyond
the standard bound is exactly that it does not require Aℓto cover the whole space, which
is what allows it to speak about an arbitrary prefix code.
The second objection: Theorem 5.4 chooses the prior as the negative exponential of
the length; is the identity therefore circular? The prior is defined by the code length and
is not estimated from the data, and the theorem proves that under this definition the two
criteria order the hypotheses identically. Both sides of the identity use the same numbers
L(h) and P(D | h). Without a prefix prior the identity fails, and the equality condition
of part (i) together with the example {0, 1, 00} are the concrete witnesses of the failure.
The identity therefore has exact conditions and is not a tautology of definitions.
The third objection: does Theorem 4.2 make the formalisation “deficit plus minimal
description” meaningless? The three hypotheses of the theorem, countably infinite can-
didates, a single programme, and halting everywhere, pin the range of the conclusion.
Over finite candidates minimisation is computable by enumeration; over Horn classes the
zero-deficit test is linear time by Theorem 3.4; and given a prior and a class of hypotheses
MDL and MAP agree by Theorem 5.4. The formalisation has definite content inside these
local ranges, and it is precisely in order to keep that content that the boundary must be
written out: assertions that cross the boundary are no longer claimed.
6.6
The relative positions of the boundaries
Placing the five theorems and the two localisations on an axis that runs from finite to
infinite and from a given prior to no prior shows how they sit relative to one another;
Figure 6.1 draws the axis, and Table 6.4 lists the areas with their typical objects.
25

candidates: finite →infinite
prior: given →absent
decidable
NP-complete
Σ1-complete
no selector
Horn island
prefix prior
uniform prior
Figure 6.1: The two axes of the domain: the horizontal axis runs from finite candidate spaces,
where enumeration decides, to countably infinite ones, where the existence problem is
Σ1-complete and no selector exists; the vertical axis runs from a given prior code to the
absence of a prior, where only average performance can be discussed. The five boxes in the
lower row and the three in the upper row are the areas of Table 6.4; the arrows show where a
theorem of one area is quoted in the other.
Table 6.4: The areas of the domain, with a typical object, the kind of decision available there,
and the statements of the paper that belong to it.
area
typical object
decidability
statements here
finite candidates, fixed
constraints
2n assignments
decidable by enumeration
2.1, 2.2, 2.3
finite formulas,
satisfiability
CNF on n variables
NP-complete
Quotation 3.1
Horn subclass
unit propagation
linear time
3.4
finite formulas, short
descriptions
random k-clauses
probabilistic existence
3.1
finite class, given prior
prefix code
identity of criteria
5.4, 5.3
countably infinite
candidates
computable predicate
table
Σ1-complete
4.2, Quotation 4.1
no prior, average
performance
all functions uniform
algorithm independent
Quotation 4.2,
Appendix F
The reading of the figure and the table together is this. The paper does not claim that
the idea of generative order is wrong; it claims that the range in which the idea holds has
definite coordinates, and that the coordinates are set by two facts: whether the candidate
space is finite or infinite, and whether the prior is given or absent. Inside the small block
that is finite and carries a given prior, the deficit and the description length cooperate,
producing optimal bounds and identities; as soon as the candidates are pushed to infinity
or the prior is withdrawn, computability and the average-performance bound take over.
Writing the coordinate table down is more useful than a general philosophical assertion,
because each entry can be checked line by line.
6.7
The boundary table read as three operating rules
A boundary table used only for quotation has limited value; read as operating rules
it can be executed in later writing. The three rules below correspond to three rows of
Table 6.4 and name the theorem that fails first when the rule is broken.
26

Rule one: before speaking of decidability, state whether the candidate space is finite
or countably infinite. The rule corresponds to Proposition 4.1 and Theorem 4.2. The
typical violation is applying the incomputability of Theorem 4.2 to finite formulas, or
conversely presenting a finite enumeration as a general algorithm for arbitrary candidate
spaces. The point of failure: if the space is finite the hypotheses of Theorem 4.2 fail and
its conclusion does not apply; if the space is infinite the NP-completeness statement of
Section 3 does not apply either, NP being a class of decision problems on finite encodings,
and it must be replaced by Σ1-completeness.
Rule two: before writing an MDL score, write down the hypothesis code and the
prior. The rule corresponds to Theorem 5.4 and Proposition 5.6. The typical violation is
deriving “most probable” from the four words “shortest description” without giving the
code L and the form of the prior. The point of failure: for a non-prefix code the Kraft
sum exceeds one and a non-zero offset appears between −log2 p(h) and L(h); and for a
prior outside the exponential family the MDL order and the MAP order generally differ,
the example {0, 1, 00} and the tempered family at β̸ = ln 2 being the witnesses.
Rule three: before quoting any lower-bound certificate, check which side of the hier-
archy it belongs to. The rule corresponds to Section 4.5. The typical violation is the
claim that a finite check can certify a minimal deficit of at least t for t > 0. The point
of failure: δ∗(C) ≥t has the form Π1, and if it were decidable with a finite certificate,
its negation δ∗(C) ≤t −1 would be a decidable Σ1 set, contradicting the undecidability
of halting; a lower bound with t > 0 can therefore appear only as a global mathematical
proof and never as a finite computation list.
The three operating rules (prose mode).
Rule one asks whether the candidate
space is finite or countably infinite before speaking of decidability (Proposition 4.1, The-
orem 4.2); rule two asks for the code and the form of the prior before writing an MDL
score (Theorem 5.4, Proposition 5.6); rule three asks for the level at which the assertion
lives (Section 4.5). Each rule and its point of failure were set out in the three paragraphs
immediately above.
The three rules are at the same time the instructions for use of the paper: they promise
nothing beyond the hypotheses, but inside the hypotheses they guarantee that the five
theorems and the seven localisations can be used with line-by-line checks. For any later
argument that quotes this paper, writing the space, the code and the level in the order
of the rules keeps the conclusions in force as stated; skipping any one of the three puts
the quoted conclusion outside the guarantee.
7
Conclusion
The paper gives five proved theorems and two quoted localisations for the formalisation
“constraint deficit plus minimal description”.
First, the upper bound on the deficit side is exact: a k-clause formula always admits
an assignment whose deficit does not exceed the mean m · 2−k (Theorem 2.3), and the
integer part of the mean is attained by a block construction, so the bound is the best
27

uniform one. The accompanying decision-theoretic localisation is the NP-completeness
of the zero-deficit test (Quotation 3.1).
Second, a joint counting bound links descriptions and deficits: descriptions of length
at most ℓname at most 2ℓcandidates by Kraft counting, random clauses place each can-
didate in the low-deficit region with the binomial tail probability, and when the product
is below one there is a formula that keeps every short-description candidate out of that
region (Theorem 3.1). The bound depends on no unproved hypothesis and its numbers
can be checked row by row.
Third, moving the candidate space to a countable infinity destroys the global minimiser
(Theorem 4.2), and the existence of a zero-deficit point is Σ1-complete.
The wall of
computability appears only over infinite candidates and shows up over finite ones merely
as a time bound, a distinction that should always be stated together with the theorem.
Fourth, description length as a score has a strict probability reading: under a prefix
prior MDL and MAP are identical (Theorem 5.4), the offset being determined by the
Kraft sum; and the expected code length is bounded below by the entropy with a gap
of at most one bit (Theorem 5.3). Taken together, the route that formalises generative
order as deficit plus minimal description is exact in the local range that is finite, carries
a given prior and a given hypothesis class, and is limited over infinite candidates and
a single programme by the two boundaries of computability and incompleteness. Inside
that range the route holds; outside it nothing is claimed.
The recomputation files, the ledger of readings and the hashes are collected in Ap-
pendix O: every row of Table O.1 corresponds to a numbered statement above, and the
prose paragraph at the end of Appendix O gives the first twelve hexadecimal digits of
the SHA256 of the two files. Assertions that are not in the table are outside the scope of
recomputation and are not supported by its results.
8
Ledger and consistency check
The ledger lists the numbered statements in the order of appearance, first those of
the body and then those of the appendices. A label takes one of three values: proved,
measured, programme. The number of rows of Table 8.1 equals the number of numbered
theorems, propositions, lemmas, corollaries, notes, rules and readings in the body and
the appendices; quotations are not listed separately, their numbers being checked against
the literature and against Appendices F and G. A row of the ledger without a statement
in the text, or a numbered statement without a row, counts as a defect.
28

Table 8.1: The ledger of numbered statements. Each row is one numbered item, with the
exact statement abbreviated, its label and its section.
item
statement
label
section
Prop. 2.1
δC1∪C2 = δC1 + δC2 −δC1∩C2
proved
constraint systems and the deficit
Prop. 2.2
C1 ⊆C2 gives δ∗(C1) ≤δ∗(C2)
proved
constraint systems and the deficit
Thm. 2.3
some assignment has δ ≤m · 2−k, and the bound is attained
proved
constraint systems and the deficit
Def. 2.4
homomorphism of constraint systems
proved
constraint systems and the deficit
Prop. 2.5
a homomorphism does not increase the deficit
proved
constraint systems and the deficit
Def. 2.6
isomorphism of constraint systems
proved
constraint systems and the deficit
Cor. 2.7
isomorphic systems have equal minimal deficit
proved
constraint systems and the deficit
Thm. 3.1
2ℓB(m, k, t) < 1 forces positive deficit on all short descriptions
proved
zero deficit and short descriptions
Def. 3.2
Horn clause and Horn formula
proved
zero deficit and short descriptions
Def. 3.3
unit propagation
proved
zero deficit and short descriptions
Thm. 3.4
unit propagation decides Horn formulas and returns the least
model
proved
zero deficit and short descriptions
Thm. 3.5
H(X) ≤E[ℓ] + E log2 |B|
proved
zero deficit and short descriptions
Cor. 3.6
a uniform ball bound gives E[ℓ] ≥H −log2 M
proved
zero deficit and short descriptions
Prop. 4.1
zero-deficit existence is Σ1-complete
proved
the computability boundary
Thm. 4.2
no everywhere halting global deficit minimiser
proved
the computability boundary
Prop. 4.3
solvability relative to the halting oracle
proved
the computability boundary
Prop. 5.1
Kraft inequality for prefix-free families
proved
description length
Prop. 5.2
Kraft converse
proved
description length
Thm. 5.3
E[ℓ] ≥H and some code has E[ℓ] < H + 1
proved
description length
Thm. 5.4
prefix prior makes MDL and MAP identical
proved
description length
Def. 5.5
tempered prior
proved
description length
Prop. 5.6
tempered priors preserve the argmax identity
proved
description length
The ledger has twenty-two rows: twenty-two proved, none measured, none programme.
Table 8.2: The consistency check, run on the finished file. The result column takes only the
values pass or fail, without degrees.
check
method
criterion
result
terminology
extract every technical name and compare
with the glossary
one concept one word, first definition
unique
pass
labels
extract the last label of every numbered
statement
every statement carries exactly one family
pass
note lines
compare each object, proof type and note
line with the template
the type matches the statement, not mere
existence
pass
ledger coverage
compare the count of body statements with
the rows of the ledger
quotations excluded explicitly, row counts
equal
pass
references
extract every reference to a numbered item
every reference finds its item
pass
forbidden phrasing
extract propositional statements without a
label
none unlabelled
pass
The six checks were run on the final file and the result column records pass or fail
only.
The two accompanying files are submitted with the paper, are pure standard-
library implementations, and print ALL PASS on the last line when they pass.
Submitted files (prose mode). recheck-QPE.py is the recomputation script of this
paper, with SHA256 prefix BAEC220363AF; readings-QPE.csv is its ledger of readings,
with prefix 593E73DA423E.
Record of refutations and corrections
The record has one line per item, in the three columns of original design, mode of
refutation, and asset of destination. Only designs that were actually refuted or narrowed
down are registered; conclusions that held are not listed.
29

Record one, the small constraint systems: the minimal deficits of the four examples
are 0, 1, 1, 1; the fourth example has four 2-clauses such that each assignment violates
exactly one, attaining the tightness bound m · 2−k = 1.
Record two, the numerical table: for nine parameter sets the binomial tail B(m, k, t)
was recomputed, together with log2(1/s), the largest integer ℓand ln(2ℓs); all nine rows
agree with the table to the printed decimals, the first row giving 385.29, 385 and −0.20.
Record three, the scope of the reading: the numerical check verifies that the inequality
holds arithmetically at these parameters; it is not a general proof of Theorem 3.1 and
does not extend to parameters outside the table.
Record four, the rate–distortion table: the fourth column of the table was recomputed
from 10 −log2 V (10, t) and the value at radius four came out as 1.408 rather than the
truncated 1.407; the entry of the table follows the computed value, and the logarithm
log2 386 = 8.5925 is recorded so that the reader can see the rounding.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] S. A. Cook, The complexity of theorem-proving procedures, Proceedings of the Third
Annual ACM Symposium on Theory of Computing (1971), 151–158.
[2] L. A. Levin, Universal sequential search problems, Problems of Information Trans-
mission 9 (1973), no. 3, 265–266.
[3] H. Kleine B¨uning and T. Lettmann, Propositional Logic: Deduction and Algorithms,
Cambridge University Press, 1999.
[4] L. G. Kraft, A Device for Quantizing, Grouping, and Coding Amplitude-Modulated
Pulses, M.S. thesis, Massachusetts Institute of Technology, 1949.
[5] C. E. Shannon, A mathematical theory of communication, Bell System Technical
Journal 27 (1948), 379–423 and 623–656.
30

[6] T. M. Cover and J. A. Thomas, Elements of Information Theory, second edition,
Wiley, 2006.
[7] A. N. Kolmogorov, Three approaches to the quantitative definition of information,
Problems of Information Transmission 1 (1965), no. 1, 1–7.
[8] G. J. Chaitin, Information-theoretic limitations of formal systems, Journal of the
ACM 21 (1974), no. 3, 403–424.
[9] J. Rissanen, Modeling by shortest data description, Automatica 14 (1978), 465–471.
[10] M. Li and P. Vit´anyi, An Introduction to Kolmogorov Complexity and Its Applica-
tions, third edition, Springer, 2008.
[11] D. H. Wolpert and W. G. Macready, No free lunch theorems for optimization, IEEE
Transactions on Evolutionary Computation 1 (1997), no. 1, 67–82.
[12] R. J. Solomonoff, A formal theory of inductive inference, Information and Control
7 (1964), 1–22 and 224–254.
[13] zhou, . changzheng ., & zhou, . ziqing . (2026). Generative Boundary A- Overlap
Energy of Covering Codes, the Defect Staircase and the Rate-Distortion Boundary-
Exact Lower Bounds and Classification Readings at Fixed Block Length. Zenodo.
https://doi.org/10.5281/zenodo.25510197
[14] zhou, . changzheng ., & zhou, . ziqing . (2026). Generative Boundary B- The Minimal
Undecidable Kernel of Boolean Constraint Languages Six-Property Killer Sets, the
Classification of Coverings and the Four-Constraint Bound. Zenodo. https://doi.
org/10.5281/zenodo.25510558
[15] zhou, . changzheng ., & zhou, . ziqing . (2026). Generative Boundary C- Second-
Order Recursive Types of Finite Labelled Linear Orders- Finite Automata, the
Classification of Singleton Types and the Threshold for Pure Order. Zenodo. https:
//doi.org/10.5281/zenodo.25511015
[16] zhou, . changzheng ., & zhou, . ziqing . (2026). Generative Boundary D- Subextremal
Gap Theorems for Linear Extensions of Finite Posets and Symmetric Ideal Chains.
Zenodo. https://doi.org/10.5281/zenodo.25511984
A
A prefix tree proof of the Kraft inequality
Section 5.1 proves the Kraft inequality with dyadic intervals. A second proof by prefix
trees is given here for comparison.
31

Arrange all finite binary strings by the prefix relation into a binary tree whose root is
the empty string: the left child of w is w0 and the right child is w1. A node is called a
leaf for a given set if none of its proper ancestors belongs to the set. For a node v define
its weight as 2−|v|. The ℓ-th level of the tree has 2ℓnodes, each of weight 2−ℓ, so the total
weight of a level is one.
Proposition A.1. Let W be a set of pairwise prefix-free strings. Then P
w∈W 2−|w| ≤1.
What the label preserves.
the level-counting argument, which is the tree form of the
interval argument. How it is misread. reading the bound as depending on the depth at
which the tree is truncated.
Proof. Each w ∈W corresponds to the subtree rooted at w. Subtrees of distinct elements
are disjoint: if a string had both w and w′ as prefixes, then w and w′ would be comparable,
contradicting prefix freedom. Take a depth N ≥max{|w| : w ∈W}. The subtree of w
has 2N−|w| descendants at level N, each of weight 2−N in the uniform measure on that
level, so the total weight of the subtree is 2N−|w| · 2−N = 2−|w|. The subtrees are pairwise
disjoint and are contained in the 2N strings of level N, hence P
w 2−|w| ≤2N · 2−N = 1.
The bound does not depend on the choice of N, which gives the Kraft inequality.
The two proofs are equivalent: the dyadic interval I(w) is the projection of the subtree
of w onto the boundary of the binary tree.
B
Small-parameter checks of the tightness construction
In the block construction of Theorem 2.3 the formula Ft is the union of t disjoint k-
element blocks, each carrying all 2k clauses of length k. Table B.1 lists the explicit data
for k = 2 and t = 1, 2, 3; the number of variables in each row is n = 2t, that is, two, four
and six.
Table B.1: The tightness construction at k = 2 for one, two and three blocks. The third
column is the value δ∗(Ft), which equals m · 2−2, and the fourth the way it was checked.
t
m = t · 22
δ∗(Ft) = m · 2−2
how it is checked
1
4
1
the four assignments, each violating exactly one clause
2
8
2
two independent blocks, the violations add up
3
12
3
three independent blocks, the violations add up
For t = 1 and k = 2 the four clauses on the block (x, y) are (x∨y), (x∨¬y), (¬x∨y) and
(¬x ∨¬y). The assignment (0, 0) violates only the first, (0, 1) only the third, (1, 0) only
the second and (1, 1) only the fourth. Each clause is violated by exactly one assignment
and each assignment violates exactly one clause, so the minimal deficit is one. The four
readings produced by the script of Appendix O are listed below in prose mode.
The four assignments (prose mode). (0, 0) violates x∨y; (0, 1) violates ¬x∨y; (1, 0)
violates x ∨¬y; (1, 1) violates ¬x ∨¬y; each carries deficit 1. These are the four readings
produced by the script of Appendix O.
32

All four deficits equal one, so the mean and the minimum coincide and the bound of
Theorem 2.3 is attained on this instance.
C
Numerical details of the binomial tail
For t = 0 the tail has the closed form B(m, k, 0) = (1 −2−k)m, and the check is
ln

2ℓB(m, k, 0)

= ℓln 2 + m ln
 1 −2−k
.
For t > 0 the quantity B(m, k, t) is a finite sum and each term must be taken in logarithms
before summing. Concretely, with p = 2−k and for j = 0, . . . , t,
ln
hm
j

pj(1 −p)m−ji
= ln
m
j

+ j ln p + (m −j) ln(1 −p),
where ln
 m
j

= Pj
i=1 ln m−j+i
i
avoids overflow; the terms are then combined by extracting
the largest and applying the log-sum-exp arrangement. The last column of Table 3.1 was
produced in this way and is rounded to two decimals.
Take n = 100, k = 3, m = 2000, t = 5 as an example. Then p = 1/8 and m ln(1−p) =
−267.0628. The leading term at j = 5 is ln
 2000
5

= 5 ln 2000 −ln 120 ≈5 · 7.6009 −
4.7875 = 33.217, and j ln p = −10.397, so the term contributes about 33.217 −10.397 −
267.063 = −244.243; combining the terms with j ≤5 gives ln B ≈−243.49, and dividing
by ln 2 gives log2(1/B) ≈351.39, in agreement with the table.
D
The Gibbs inequality
Proposition D.1. For any two probabilities p, q with positive values on a finite set X,
X
x
p(x) log2
p(x)
q(x) ≥0,
with equality exactly when p = q.
What the label preserves. the non-negativity of the relative entropy and the exact equal-
ity case. How it is misread. reading the inequality as valid for measures that are not
normalised, where it fails.
Proof. Changing to natural logarithms does not change the sign. First, ln u ≤u −1 for
all u > 0: with g(u) = u −1 −ln u we have g′(u) = 1 −1/u, which vanishes at u = 1, is
negative for u < 1 and positive for u > 1, so g attains its minimum g(1) = 0 at u = 1.
Taking u = q(x)/p(x) gives ln q(x)
p(x) ≤q(x)
p(x) −1. Multiplying by p(x) and summing over x,
X
x
p(x) ln q(x)
p(x) ≤
X
x
p(x)
hq(x)
p(x) −1
i
=
X
x
q(x) −
X
x
p(x) = 1 −1 = 0.
Reversing the sign gives the claim. Equality holds exactly when q(x)/p(x) = 1 for every
x with p(x) > 0, that is, when p = q.
33

E
The Huffman construction and a numerical example
The upper bound of Theorem 5.3 was obtained with the lengths ⌈log2(1/p(x))⌉together
with the Kraft converse. A second route is Huffman’s algorithm: order the probabilities
increasingly, repeatedly merge the two smallest into a new node, and stop when one root
remains. The code lengths read off the resulting tree form a prefix code and, for a given
distribution, minimise the expected length among binary prefix codes. The optimality
proof is not used here; the algorithm serves as an example of an implementation.
Table E.1: Three distributions with the entropy, the Huffman lengths, the expected length
and a remark. The first row attains the entropy, the second exceeds it by less than one bit, the
third is the fixed-length case.
distribution
H
lengths
E[ℓ]
remark
(1/2, 1/4, 1/8, 1/8)
1.75
1, 2, 3, 3
1.75
words 0, 10, 110, 111, equality
(1/3, 1/3, 1/3)
1.585
1, 2, 2
1.667
strictly above H, by less than one
(1/4, 1/4, 1/4, 1/4)
2
2, 2, 2, 2
2
fixed-length code, equality
The uniform distribution attains the entropy with a fixed-length code, while a distri-
bution that is not dyadic rational yields a value strictly above the entropy, the excess
being at most one bit. These are the readings produced by the script of Appendix O.
F
The finite form of the no free lunch statement
The strict form of Quotation 4.2 needs a restriction on the revisiting behaviour of
the algorithm. The finite self-contained version below is stated only for deterministic
algorithms that never revisit a point.
Proposition F.1. Let X and Y be finite with |X| = N, and let the cost be the value of
f itself. Let A be deterministic: in step 1 it queries a fixed x1 ∈X; in step t it selects
an unqueried xt ∈X after observing the values of f at the previously queried points.
Let f be uniform over all functions Y X. Then for 1 ≤T ≤N the observed sequence
(f(x1), . . . , f(xT)) is uniform on Y T whatever the selection rule of A, and hence for every
statistic ψ that depends on that sequence alone the expectation Ef[ψ(f(x1), . . . , f(xT))]
does not depend on A.
What the label preserves. the uniformity of the observed sequence under a uniform prior
over objectives. How it is misread. reading the conclusion as applying to algorithms that
revisit points or to averages over a restricted class of functions.
Proof. Let gt be the deterministic rule by which the algorithm computes the t-th query
point from the earlier values, so that xt = gt(y1, . . . , yt−1).
Fix a value sequence
y = (y1, . . . , yT) ∈Y T and compute x1, x2 = g2(y1), . . . , xT = gT(y1, . . . , yT−1) in
turn. By the no-revisiting condition the points x1, . . . , xT are distinct. The event that
(f(x1), . . . , f(xT)) = (y1, . . . , yT) is exactly the event that the T distinct points carry
the prescribed values, the remaining N −T points being free. There are |Y |N−T such
34

functions among the |Y |N elements of Y X, so the probability of the event is |Y |−T. Since
y was an arbitrary element of Y T, the observed sequence is uniform on Y T.
The scope of the proposition is given by its hypotheses one by one: the algorithm is
deterministic, never revisits, f is uniform over all functions, T ≤|X|, and the quantity
averaged depends only on the observed sequence of objective values. Leaving out any one
of them requires a separate statement: counting revisits in the average, evaluating over a
subclass of functions, or letting the algorithm exploit prior information about the domain
to favour some points, all make the average performance depend on the algorithm.
G
Terminology and sources
Table G.1 lists the technical terms with their meaning and their source, distinguishing
terms introduced here from background concepts.
Table G.1: The terminology of the paper with the section of first definition or the source.
term
meaning
source
deficit δC(x)
number of constraints of C violated by x
defined in Section 2.1
k-clause formula
every clause contains exactly k distinct literals
defined in Section 2.1
minimally
unsatisfiable
unsatisfiable, and satisfiable after deleting any clause
[3]
prefix code
the set of words is prefix-free
[4, 6]
Kraft sum
P
w 2−ℓ(w)
[4]
entropy H(p)
−P
x p(x) log2 p(x)
[5, 6]
MDL score
L(h) −log2 P(D | h)
[9]
prefix prior
p(h) = 2−L(h)/Z
defined in Section 5.3
Kolmogorov
complexity K(s)
length of the shortest self-delimiting programme for s
[7, 10]
Σ1-complete
interreducible with the halting problem
[3]
no free lunch
average performance independent of the algorithm under a uniform prior
[11]
tempered prior
pβ(h) ∝e−βL(h)
defined in Section 5.5
H
Two runs of unit propagation
Example one, unsatisfiable. Take the Horn formula F = {(x), (¬x ∨y), (¬y ∨z), (¬z ∨
¬w), (w)}. The steps of unit propagation are those of Table H.1.
Table H.1: The run of unit propagation on the unsatisfiable Horn formula. The last step
triggers branch (a) of the algorithm.
step
clause triggered
forced set S
0
initial
∅
1
(x)
{x}
2
(¬x ∨y)
{x, y}
3
(¬y ∨z)
{x, y, z}
4
(w)
{x, y, z, w}
5
(¬z ∨¬w)
report unsatisfiable
Step five triggers branch (a) because z and w both lie in S and the clause (¬z ∨¬w)
35

has no positive literal; by Theorem 3.4(i) the formula is unsatisfiable.
Example two, satisfiable, with the least model. Take F ′ = {(¬x ∨y), (¬y ∨z)}. With
S = ∅neither clause has its premises satisfied, so the algorithm halts at once and outputs
a(x) = a(y) = a(z) = 0. The check: each clause has at least one false premise and is
therefore satisfied; and every model b of F ′ has b(x) ≥0 = a(x) and likewise for the
other variables, so a is the least model. Table H.2 lists the models of F ′ and shows the
coordinatewise domination.
Table H.2: The models of the satisfiable Horn formula and the comparison with the output of
unit propagation. The last row is the output of the algorithm.
assignment
x
y
z
satisfies F ′
a
0
0
0
yes, and it is coordinatewise least
b1
1
1
1
yes
b2
1
0
0
no, violates (¬x ∨y)
b3
0
1
1
yes
Every coordinate of a is at most the corresponding coordinate of every other model,
which is the uniqueness of the least model asserted in Theorem 3.4(ii).
I
Logarithmic bookkeeping for the rate–distortion table
The fourth column of Table 3.2 is computed as 10 −log2 V (10, t) with V (10, t) =
P
i≤t
 10
i

. The step-by-step check is Table I.1.
Table I.1: The logarithms behind the rate–distortion table, computed as log2 V = ln V/ ln 2.
t
V (10, t)
log2 V
10 −log2 V
0
1
0.0000
10.000
1
11
3.4594
6.541
2
56
5.8074
4.193
3
176
7.4594
2.541
4
386
8.5925
1.408
5
638
9.3174
0.683
Each logarithm is obtained from the natural one,
for instance ln 11/ ln 2
=
2.3979/0.6931 = 3.4594, in agreement with the table.
A non-uniform example tests
the adaptability of the bound.
Take X = {a, b, c} with p = (1/2, 1/4, 1/4), so that
H(X) = 1.5, take the discrete distortion d(x, v) = 0 for x = v and one otherwise, and
take δ = 0. Then B(v) = {v} and Theorem 3.5 gives H(X) ≤E[ℓ], the bound of Theorem
5.3, in agreement with the direct computation. If instead δ is enlarged so that any recon-
struction is admitted, B(v) = X for all v, and the theorem gives H(X) ≤E[ℓ] + log2 3,
whose right side is 1.5 + 1.585 = 3.085, a trivial bound: when the error balls are too
large the lower bound no longer constrains the length, in agreement with the reading of
Corollary 3.6.
36

J
Ten self-check questions
The ten questions below write the most easily misread boundaries of the paper as
questions, each with the theorem or formula where the answer lives.
Question one: does the mean bound m · 2−k of Theorem 2.3 imply the existence of a
zero-deficit assignment? Answer: no. Zero deficit asks for δ∗= 0, while for m · 2−k ≥1
the theorem only guarantees an assignment whose deficit does not exceed the mean. The
counterexample is the formula with one block of four 2-clauses: the mean deficit is one and
so is the minimum, and no zero-deficit assignment exists. See Section 2.3 and Appendix
B.
Question two: does the bound of Theorem 2.3 survive clauses of mixed length? Answer:
yes. The proof uses only the probability that a clause is violated by a random assignment.
If the j-th clause has length kj, the corresponding bound is δ∗(F) ≤P
j 2−kj with the
same proof by linearity of expectation. The body of the paper writes equal lengths only
to simplify the notation; the mixed case is a direct generalisation and is not stated as a
theorem.
Question three: must Aℓin Theorem 3.1 be the set of all descriptions of length at most
ℓ? Answer: no. The proof works for any set with |Aℓ| ≤2ℓ, and the counting bound
is the only place where prefix freedom is used. If the scheme is not a prefix code, |Aℓ|
can exceed 2ℓ: taking all 2ℓ+1 −1 strings of length at most ℓas codewords names seven
candidates at ℓ= 2, more than 22 = 4, and the proof fails.
Question four: Theorem 3.1 says that a formula exists, so why is no construction
given? Answer: the proof is probabilistic. It computes the expectation of the number
of short-description candidates with low deficit and concludes that when the expectation
is below one some formula has none. The method locates no particular formula; finding
one on a small scale is possible by enumeration, at exponential cost.
Question five: does Theorem 4.2 hold for finite candidate spaces? Answer: no. Over a
finite candidate space enumerating the 2n assignments computes δ∗and outputs a minimal
point, so a global selector is computable on the finite class. The three hypotheses of the
theorem, countably infinite candidates, a single programme, halting everywhere, are each
indispensable, and wherever the theorem is quoted they should be quoted with it.
Question six: does the oracle solvability of Proposition 4.3 contradict Theorem 4.2?
Answer: no.
The theorem forbids oracle-free programmes that halt everywhere; the
proposition allows the programme to query the halting oracle, so the model of compu-
tation changes and the conclusion changes with it. Together they say precisely that the
selection problem is solvable exactly at 0′.
Question seven: does the identity of Theorem 5.4 require a finite hypothesis class?
Answer: the statement takes H finite, in which case Z = P 2−L(h) is a finite sum with
Z ≤1. For a countably infinite H the constant Z is still defined with Z ≤1 as soon as
P
h 2−L(h) < ∞; when the sum diverges the prior cannot be normalised and the theorem
fails. Taking H finite avoids a discussion of convergence without hiding the condition.
Question eight: does the lower bound Ep[ℓ] ≥H(p) hold for uniquely decodable
codes that are not prefix codes? Answer: yes. The McMillan inequality extends the
37

Kraft inequality to uniquely decodable codes, so every uniquely decodable code satis-
fies P 2−ℓi ≤1. Its proof counts blocks of codewords asymptotically; the proof is not
reproduced here, and Theorem 5.3 is stated for prefix codes only. Replacing prefix by
uniquely decodable leaves the lower bound unchanged, while the upper bound is realised
by a prefix code anyway.
Question nine: does the rate–distortion bound imply the existence of a code attaining
it? Answer: no. Theorem 3.5 is a necessary condition, and both examples, the degenerate
δ = 0 returning Theorem 5.3 and the trivial bound for large δ, test the direction of the
lower bound only. Attaining the rate–distortion function needs random coding and typical
sets, which lie outside this paper.
Question ten: which of the five theorems is closest to an overclaim and needs its scope
stated most carefully? Answer: Theorem 3.1 and Theorem 4.2. The scope of the first
is the numerical condition 2ℓB(m, k, t) < 1, failing which the conclusion fails; the scope
of the second is its three hypotheses, none of which can be dropped. Generalisations
beyond these two points, for instance “random formulas are always unsatisfiable” or
“finite instances are undecidable too”, are not claimed in this paper. Sections 6.2 and
6.7 give the corresponding boundary statements and operating rules.
K
Table of symbols
Table K.1 lists the symbols in the order of their first appearance; later occurrences
follow the table.
Table K.1: The symbols of the paper with their meaning and the section of first appearance.
symbol
meaning
first appears
δC(x)
number of constraints of C violated by x
Section 2.1
δ∗(C)
minx δC(x)
Section 2.1
c(F), v(F)
number of clauses, number of occurring variables
Section 2.1
R(n, k)
all k-clauses on n variables
Section 3.3
Aℓ
candidates named by descriptions of length at most ℓ
Section 3.2
B(m, k, t)
probability that Bin(m, 2−k) does not exceed t
Section 3.3
K
the set of systems with a zero-deficit point
Section 4.2
0′
the halting oracle
Section 4.5
p(h), Z
prefix prior and its Kraft sum
Section 5.3
H(p)
binary entropy
Section 5.2
B(v)
ball of radius δ around v
Section 3.6
pβ(h)
tempered prior
Section 5.5
L
Status of every assertion
Table L.1 registers every main assertion of the paper with its status, proved, quoted or
not claimed, and its place. Assertions that are neither proved nor quoted are explanations
or motivations and carry no theorem.
38

Table L.1: The status of the assertions. The third column distinguishes proved statements,
quotations and one assertion that is explicitly not claimed.
no.
assertion
status
place
1
δC1∪C2 = δC1 + δC2 −δC1∩C2
proved proposition
2.2
2
C1 ⊆C2 implies δ∗(C1) ≤δ∗(C2)
proved proposition
2.2
3
homomorphisms do not increase, isomorphisms preserve the deficit
proved proposition
2.5
4
some assignment has δ ≤m · 2−k, and the bound is attained
proved theorem
2.3
5
zero deficit is NP-complete
quotation
3.1
6
prefix lengths satisfy the Kraft sum at most one, and conversely
proved proposition
5.1
7
at most 2ℓcandidates are named by descriptions of length ℓ
derived from Kraft
3.2
8
2ℓB(m, k, t) < 1 forces positive deficit on all short descriptions
proved theorem
3.3
9
unit propagation decides Horn formulas and returns the least model
proved theorem
3.5
10
with an error bound, H(X) ≤E[ℓ] + E log2 |B|
proved theorem
3.6
11
zero-deficit existence is Σ1-complete
proved proposition
4.2
12
no global deficit minimiser exists
proved theorem
4.3
13
relative to 0′ a selector exists
proved proposition
4.5
14
a consistent enumerable system does not prove K(s) > cT
quotation
4.4
15
under a uniform prior the observed sequence is uniform
proved proposition
Appendix F
16
Ep[ℓ] ≥H(p), and some code has Ep[ℓ] < H(p) + 1
proved theorem
5.2
17
under a prefix prior MDL and MAP share their solutions
proved theorem
5.3
18
a non-prefix code separates −log2 p(h) from L(h)
proved example
5.3
19
tempered priors preserve the argmax identity
proved proposition
5.5
20
a uniform minimal-description criterion exists for all infinite
candidates
not claimed; refuted by
4.2
6.1
The last row records the negation of what the paper claims: its negation is Theorem
4.2. Every other row can be checked line by line at the place indicated. Two conventions
govern the reading. First, “quotation” means that the assertion has a complete proof in
the listed literature, is stated here and marked, and is not counted among the five proved
theorems. Second, the difference between a proved proposition and a proved theorem
is only one of size: the theorems carry the skeleton announced in the abstract and the
propositions serve to connect and to check locally, while the proofs are equally complete.
M
Index of techniques and open problems
The techniques of the five proved theorems and the two proved propositions fall into
four classes, indexed in Table M.1.
Table M.1: The four classes of technique, where each is used, and the point it carries.
technique
used in
point
linearity of expectation
2.3, 3.1
independence is not needed, only per-term probabilities
counting and prefix constraints
5.1, 5.2, 3.1
a length constraint becomes a bound of 2ℓon the number of
candidates
reduction and hierarchy
4.1, 4.2, 4.3
halting reduces to zero deficit, an oracle lifts solvability
logarithms and the chain rule
5.4, 5.3, 3.5
negative logarithms turn products into sums, conditional entropy
bounds the fibres
The four classes are independent, and none of the five theorems rests at once on an
unproved lemma and on a quoted classical result: wherever a classical result is used it is
marked as a quotation in the body.
Three problems are left open and listed for later work. First, the distance between the
first moment bound and the true threshold. The sufficient condition for unsatisfiability
39

obtained from the first moment is about m > n · 2k ln 2, while the empirical thresholds
for random k-clause formulas are far lower. Closing the gap needs a second moment or
a sharper local lemma, which the counting framework here does not provide. Second,
the maximal extent of the decidable island. Section 3.5 proves that zero deficit is in P
on the Horn class; between the Horn class and all of CNF there are further decidable
classes, such as formulas with clauses of length two, renamable Horn formulas and q-Horn
formulas, and where the boundary of each lies and what its decision complexity is are not
treated here. Third, the attainability of the rate–distortion bound. Section 3.6 proves
the lower bound only; at which rates a code attains it requires typical sets and random
coding, which is another set of instruments.
These three problems are open directions. Listing them does not affect the correctness
of what is proved; it only marks that the boundary of this paper is not the boundary of
the subject.
N
Five exercises with solutions
The five exercises below use only the instruments of the body and can be completed
in a few lines each.
Exercise one: prove that δ∗is monotone in the constraint set, and give an example
showing that it is not additive in the number of constraints. Solution: monotonicity is
Proposition 2.2. The example of Section 2.2 has c1 forbidding 0 and c2 forbidding 1,
each with minimal deficit zero, the conjunction having minimal deficit one: δ∗({c1}) = 0,
δ∗({c2}) = 0 and δ∗({c1, c2}) = 1̸ = 0 + 0.
Exercise two: for k = 3 and t = 2, write the value of δ∗in the tightness construction,
the total number of clauses, and check that it equals m · 2−k.
Solution: each block
contains 23 = 8 ternary clauses and the two blocks use disjoint variables, so m = 16. Any
assignment violates exactly one clause in each block, hence two in total, while m · 2−k =
16/8 = 2. The example also shows that for any integer t the bound is attained by placing
t blocks side by side.
Exercise three: check that F = {(x ∨y), (¬x ∨z), (¬z)} is not a Horn formula, and
run unit propagation on the Horn formula obtained by deleting the non-Horn clause.
Solution: the first clause (x ∨y) has two positive literals, so F is not Horn. Deleting
it leaves F ′ = {(¬x ∨z), (¬z)}, which is Horn; unit propagation starts with S = ∅,
neither step applies, and the output a(x) = a(y) = a(z) = 0 satisfies both clauses, so
F ′ is satisfiable. The comparison shows that Hornness can be destroyed and restored by
deleting one clause, so the property must be checked clause by clause and not by counting
positive literals.
Exercise four: for X = {a, b, c} and p = (1/2, 1/4, 1/4), find a prefix code attaining
the lower bound of Theorem 5.3 and verify the equality condition. Solution: take a →0,
b →10, c →11, with lengths 1, 2, 2, which are the integers −log2 p. The Kraft sum is
1/2 + 1/4 + 1/4 = 1, and Ep[ℓ] = (1/2) · 1 + (1/4) · 2 + (1/4) · 2 = 1.5, while H(p) = 1.5:
equality holds, as it must since p(x) = 2−ℓ(x) and K = 1. Taking the lengths (2, 2, 2)
40

instead gives expectation 2 > 1.5 and the equality fails.
Exercise five: prove that if the prior is p(h) ∝2−L(h) with L a prefix code, then for any
two hypotheses log2
p(h1)
p(h2) = L(h2) −L(h1), and explain what the identity says. Solution:
dividing p(h) = 2−L(h)/Z for h1 and h2 cancels Z and gives p(h1)/p(h2) = 2−L(h1)+L(h2);
taking logarithms to base two gives the formula. The reading is that under a prefix prior
the ratio of prior probabilities is fixed by the difference of lengths, each extra bit halving
the prior probability, while Z affects only the absolute level and not the relative order.
O
Recomputation files, readings and hashes
Three recomputable objects accompany the paper: the script recheck-QPE.py, the
ledger of readings readings-QPE.csv, and the correspondence of Table O.1 between
readings and theorems. All three are pure standard-library implementations, the script
prints ALL PASS on its last line when it passes, and every row of the ledger names the
theorem it belongs to; readings without a theorem are not entered.
Table O.1: The readings and the theorems they belong to. The second column gives the value
printed by the script, the third the theorem, the fourth how the reading was taken.
reading
value
theorem
how taken
minimal deficits of the four examples
0/1/1/1
2.3
enumeration; the fourth is the block case at k = 2
first row of Table 3.1, log2(1/s)
385.29
3.1
m = 2000
first row of Table 3.1, largest ℓ
385
3.1
ln(2385s) = −0.20 < 0
nine rows of Table 3.1
9/9 agree
3.1
logarithms, lengths and last column agree
last row of Table 3.1, ln(244s)
−0.02
3.1
n = 60
eighth row of Table 3.2, radius four
1.408
3.5
10 −log2 386
Huffman row (1/3, 1/3, 1/3)
1.667
5.3
lengths 1, 2, 2 above H = 1.585
Kraft sum of {0, 10, 110, 111}
1.000
5.1
equality case of the inequality
Kraft sum of {0, 1, 00}
1.250
5.4
the counterexample to the identity
prior mass of 00 under that code
0.200
5.4
−log2 p(00) = 2.3219 > 2
The two hashes (prose mode). recheck-QPE.py has SHA256 prefix BAEC220363AF;
readings-QPE.csv has prefix 593E73DA423E. The hash is the first twelve hexadecimal
digits of the file as delivered; changing one character changes it.
The hash is the first twelve hexadecimal digits of the SHA256 of the file as delivered;
changing one character changes it, so the pair identifies whether the delivered file and
the file behind the readings are the same version. The values of Table O.1 come from an
actual run of the script and are not typed in by hand; assertions that the script does not
cover do not appear there.
41
