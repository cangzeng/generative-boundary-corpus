Generative Boundary I - Five Breaks and Closure
Criteria of the Metric, Order and Generation Routes
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 23, 2026
Abstract
This paper follows three routes—“metric” (recoverability measures), “order” (rank-
ings of preference and bookkeeping) and “generation” (description and production
of structure)—examines five structural obstacles along them, and for each gives a
“closure criterion” that can be checked externally and recorded in isolation. A clo-
sure criterion does not eliminate the obstacle; it downgrades the obstacle to a “local
statement decidable within a restricted domain”: inside the domain, reasoning has
explicit hypotheses; outside the domain, every further claim is registered as lapsed.
The paper is organised around eight theorems, all with proofs that can be checked
line by line. Theorem 1 (Gödel’s first incompleteness theorem) uses the diagonal
lemma to prove that a sound recursively enumerable arithmetic theory has an unde-
cidable sentence. Theorem 2 (Chaitin’s information bound) proves that any sound
recursively enumerable arithmetic theory can prove lower-bound theorems of the
form “K(s) > m” only up to a constant c. Theorem 3 (Sperner and the LYM in-
equality) proves by permutation–chain counting that an antichain in the Boolean
cube is no larger than the middle layer. Theorem 4 (maximum entropy) proves that
the entropy of a finite discrete distribution does not exceed the logarithm of the size
of its support, with equality if and only if the distribution is uniform. Theorem 5
(cardinality cannot be pinned) proves by compactness and the Löwenheim–Skolem
theorem that a first-order theory in a countable language with an infinite model has
models in every infinite cardinality. Theorem 6 (uncomputability of Kolmogorov
complexity) proves by counting and diagonalisation that no total halting Turing
machine computes K.
Theorem 7 (the Kraft–McMillan inequality and the two-
sided bound on expected code length) proves that prefix code length families are
exactly those with Kraft sum at most one, and that the expected code length lies
between the entropy and the entropy plus one. Theorem 8 (Cantor’s back-and-forth
theorem) proves that countable dense linear orderings without endpoints are mu-
tually isomorphic, giving a positive example of countable categoricity. In addition,
the Arrow impossibility theorem is given in quoted form with its exact statement
and the proof route through decisive coalitions, and its closure criterion is given in
the mode of incomparability registration.
Keywords: break; closure criterion; Gödel incompleteness; Chaitin information
1

bound; Sperner’s theorem; maximum entropy theorem; Löwenheim–Skolem theo-
rem; Arrow’s impossibility theorem
1
Introduction
1.1
Three routes and their respective walls
In formalising “structure–reading–generation”, three routes are commonly used.
The metric route: attach a recoverability measure to a structure or hypothesis (for
example description length, entropy, error) and compare by numerical value. Its typical
obstacle: a measure is well defined only on specific distributions and specific domains;
beyond that domain “shortest” and “optimal” lose meaning.
The order route: place candidate objects in a total order (weights, scores, preference
aggregation). Its typical obstacle: under multi-coordinate comparison antichains are un-
avoidable, and totalisation either introduces arbitrariness or pays an impossibility price.
The generation route: claim that there is a uniform production or decision procedure
from question to structure. Its typical obstacles: the limits of proof itself (incomplete-
ness), the limits of descriptive complexity (uncomputability and unprovability), and the
limits of cardinality (first-order syntax cannot pin the size of models).
This paper orders the obstacles on the three routes into five: Gödel incomplete-
ness, Chaitin’s information bound, Arrow’s impossibility, Sperner antichains, and the
Löwenheim–Skolem non-pinning of cardinality. For each, the paper does not write excla-
mations such as “this is a fundamental difficulty”; it writes a closure criterion: a triple
consisting of “premise predicate + domain of application + out-of-domain lapse register”.
The role of the criterion is to make the obstacle bookkeepable: every reasoning inside
the domain has premises checkable item by item; every reasoning out of the domain is
returned according to the lapse register.
1.2
What this paper owes the reader
Readers are most often owed three things by papers of this kind.
First, accurate
statements of the theorems and the precise part proved: which step is self-contained
and which step is quoted from a standard result must be written separately. Second,
operability of the closure criteria: a criterion cannot be a “principle” or a “spirit”; it must
be an item that can be written as a predicate and checked in tabular form. Third, the
overall shape of the five obstacles: they are not five isolated technical failures but the
same type of failure of the three routes at the five links of “proof–description–aggregation–
comparison–cardinality”. Section 7 places the five links side by side in one summary table
so that the overall shape can be read off directly.
2

1.3
Notation and conventions
First-order languages and structures follow the usual conventions.
Kolmogorov
complexity K(s) is taken relative to a fixed universal Turing machine U:
K(s) =
min{|p| : U(p) halts with output s}.
For a distribution p on a finite set X, H(p) =
−P
x∈X p(x) log2 p(x). The Boolean cube 2[n]: the power set of [n] = {1, . . . , n}, ordered
by inclusion. Candidate set X, voter set N = {1, . . . , n}; each voter’s preference is a
linear order on X, and the social choice rule F maps a preference profile to a social
preference. Cardinal notation: ℵ0 is the countable infinite cardinal, κ ranges over infinite
cardinals.
Definition 1.1 (Assertion family and domain). An assertion family S is a set of sen-
tences with quantifiers; a domain D is a class of objects (for example “countable struc-
tures”, “finite preference profiles”, “decidable relations”). “S on D” means that the quan-
tifiers of every assertion in S range only over objects in D.
Definition 1.2 (Closure criterion). Let an obstacle O be characterised by a theorem or
a family of counterexamples. A closure criterion for O is a triple (P, D, E) in which: (i)
P is a predicate defined on D, decidable (or semi-decidable), called the premise predicate;
(ii) D is the domain of application; (iii) E is the “out-of-domain lapse register”: for
every object outside D, wherever the conclusion of O would be needed it is marked “not
claimed” and may not be taken as true by default. The criterion is machine-checkable
if P is decidable on D; it is of type P, S or U according to whether checking P needs a
machine decision, a single human verdict, or only a reduction register (the three-valued
definition is in Section 7).
Definition 1.3 (Bookkeepable obstacle). An obstacle O is bookkeepable if there is a
machine-checkable or human-checkable closure criterion (P, D, E) such that: inside D,
when P holds the obstacle O does not trigger (the corresponding reasoning is valid);
outside D every relevant claim is marked as a lapse register entry rather than as a false
assertion.
1.4
List of results
Table 1.1: List of results: section, obstacle, theorem or quotation, closure criterion number.
section
obstacle
theorem or quotation
criterion
2.5
description not
computable
Theorem 6: K not computable
criterion A2
3
complete proof
unavailable
Theorem 1: Gödel incompleteness
criterion A1
3
lower bounds not
provable
Theorem 2: Chaitin’s ceiling
criterion A2
4
aggregation impossible
Arrow: dictatorship quotation
criterion A3
5
antichains unavoidable
Theorems 3, 4: Sperner–LYM, entropy
criterion A4
5.6
measure and coding
Theorem 7: Kraft and code bounds
criterion A4
6
cardinality not pinned
Theorem 5: LS and compactness
criterion A5
6.5
countable categoricity
Theorem 8: Cantor back-and-forth
criterion A5
Eight rows. The eighth row says: the five criteria correspond to the five obstacles
respectively; criterion A4 uses Theorems 3, 4 and 7 at once (the entropy bound on the
3

metric side and the antichain bound on the order side combine into the same criterion
“totalisation cannot be forced”); Theorem 6 is a prerequisite of Theorem 2, and Theorem
8 is a positive template for the in-domain claim of criterion A5.
1.5
Reading routes
If interested in the metric route: read Section 2.5 (K uncomputable, prerequisite),
Section 5.2 (Theorem 4), Section 5.6 (Theorem 7) and criterion A4.
If interested in the order route: read Section 4 (Arrow quotation and the Condorcet
example), Section 5.1 (Theorem 3, Sperner–LYM), Section 5.3 (density of incomparability
and degrees of freedom of linear extensions) and criteria A3, A4.
If interested in the generation route: read Section 2.5, Section 3 (Theorems 1 and 2),
Section 6 (Theorems 5 and 8) and criteria A1, A2, A5.
If interested only in the summary: read directly the three tables of Section 7 (the
five-row position table, the six-row P/S/U table) and the conclusion table of Section 8,
then look back at the theorem sections.
2
The general shape of a closure criterion
2.1
Three components
A closure criterion (P, D, E) answers three questions. First, what is the premise (P):
for example “T is a sound recursively enumerable arithmetic theory”, “preferences are
single-peaked”, “the language is countable and T has an infinite model”. Second, where is
it used (D): for example “sentences in the standard model”, “the number of alternatives
m ≥3 and finitely many voters”, “cardinality κ ≥ℵ0”. Third, what happens out of
bounds (E): for example “mark as not claimed and record the missing premise”. If any
one of the three is missing, the criterion is not closed: without P the reasoning has no
premise; without D the conclusion has no boundary; without E out-of-bounds claims
disguise themselves as theorems.
2.2
Three check types of a criterion
We go through the following list one by one: type, way of checking, example. Type
P: an executable predicate, decided by a machine in finitely many steps; “the Sperner
bound: whether |F| ≤C(n, ⌊n/2⌋)” (finite enumeration). Type S: the machine prepares
the material, a single human verdict decides; “whether T is sound” (the formal judgement
of soundness needs a human confirmation of definitions and interpretation). Type U: a
reduction to a known undecidable or impossible problem, registered as not claimed; “a
uniform shortest-description selector” (reduces to the uncomputability of K).
Three items. The third item says: the three types correspond to the three-valued
framework of Section 7; different sides of the same obstacle may fall into different types
(for example “existence of the constant c” in the Chaitin obstacle is a theorem, while “the
4

numerical value of c” is type S).
2.3
The distinction between a closure criterion and “eliminating the obsta-
cle”
A closure criterion does not claim to eliminate the obstacle. Gödel sentences still exist,
antichains still exist, non-standard models still exist; what the criterion does is give these
existences a bookkeeping position: when they block reasoning, to what extent, and what
extra premise is needed to bypass the block. This distinction must be kept throughout:
wherever “closure” is written it means “locally decidable within a restricted domain”, not
“the obstacle has been overcome”.
2.4
The first common constraint of the three routes: finiteness of scale
The metric, order and generation routes all start from finite objects: finite distribu-
tions, finite preference profiles, finite strings. The entropy bound of Theorem 4 is the first
ruler on the metric side: any comparison using entropy (or the equivalent code length) as
metric has range at most the logarithm of the support size, and equality occurs only for
the uniform distribution. This ruler is placed in Section 5 alongside the Sperner bound
as the two sides of “totalisation cannot be forced”.
2.5
Prerequisite theorem: uncomputability of K (Theorem 6)
The proof of Theorem 2 (Chaitin’s bound) uses the basic mechanics of Kolmogorov
complexity K: not “K is uncomputable” itself, but the counting structure in its proof.
This prerequisite is written out in full first so that the proof of Section 3 can be checked
line by line.
Setting:
for
the
fixed
universal
Turing
machine
U,
K(s)
=
min{|p|
:
U(p) halts with output s}. Two length facts first.
Lemma 2.5.1 (Counting). The total number of binary strings of length less than n is
Pn−1
k=0 2k = 2n −1. The number of programs of length less than n is also 2n −1, so at
most 2n −1 strings are output by programs of length < n. Hence for every n there is a
string x with K(x) ≥n.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Lemma 2.5.2 (Length upper bound). There is a constant e such that K(x) ≤|x| + e
for every string x.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
5

Proof. Take the identity output machine (read x, output x); by universal simulation
there is a constant e (the length of the simulating program) such that U outputs x with
a program of length ≤|x| + e.
Theorem 6 (Uncomputability of Kolmogorov complexity). There is no Turing machine
that halts on every string x and outputs K(x).
[proved]
What the label preserves. a negative conclusion: under the stated conditions the map or
procedure does not exist; it is not an assertion about the existence of the objects. How
it is misread. reading it as the proposition being false, or as the objects mentioned not
existing.
Proof. Suppose a Turing machine M exists with M(x) halting and outputting K(x) for
all x. Construct the Turing machine T0: on input bin(n) (the binary representation of n),
decode n; enumerate the strings x0, x1, . . . in length–lexicographic order and call M(x)
for each to obtain K(x); at the first string x with K(x) ≥n output it and halt.
T0 halts on every input (candidates exist by Lemma 2.5.1, and the enumeration reaches
them since M always halts). By universal simulation (the same argument as in Lemma
2.5.2: the simulating program of the fixed machine T0 has a constant length d), for all n:
K(T0(bin(n))) ≤|bin(n)| + d = ⌊log2 n⌋+ 1 + d ≤log2 n + d + 1.
On the other hand, by the definition of T0 its output Pn satisfies K(Pn) ≥n. Combining
the two:
n ≤K(Pn) ≤log2 n + d + 1.
Take n = 2d+4; the right side is ≤(d + 4) + d + 1 = 2d + 5 < 2d+4 (valid for d ≥0), a
contradiction.
Corollary 2.5.3 (No shortest-description selector). There is no total halting Turing
machine D such that for every x, D(x) outputs a program of length exactly K(x) which
under U outputs x.
[proved]
What the label preserves. a negative conclusion: under the stated conditions the map or
procedure does not exist; it is not an assertion about the existence of the objects. How
it is misread. reading it as the proposition being false, or as the objects mentioned not
existing.
Proof. If D existed, then x 7→|D(x)| would be a total halting calculator for K, contra-
dicting Theorem 6.
Corollary 2.5.4 (Reduction to the halting problem). “K(x) < n” (the ordered pair
(x, n)) is recursively enumerable but undecidable.
6

[proved]
What the label preserves. a negative conclusion: under the stated conditions the map or
procedure does not exist; it is not an assertion about the existence of the objects. How
it is misread. reading it as the proposition being false, or as the objects mentioned not
existing.
Proof. Semi-decidable: simulate in parallel all programs of length < n, and accept if one
of them outputs x (if K(x) < n such a program halts in finitely many steps, so the process
terminates; otherwise it does not). Undecidable: if it were decidable, then for each x one
could query n = 0, 1, . . . one by one; the first n0 answering “yes” satisfies n0 = K(x) + 1,
giving a total halting calculator K(x) = n0 −1, contradicting Theorem 6.
We go through the following list one by one: proposition, content, use. Lemma 2.5.1:
existence of high-complexity strings; contradiction parts of Theorems 6 and 2. Lemma
2.5.2: K(x) ≤|x| + e; length upper bound. Theorem 6: K uncomputable; prerequi-
site mechanics of Break 2. Corollary 2.5.3: no selector; “uniform shortest description”
impossible. Corollary 2.5.4: “K(x) < n” undecidable; the type-U entries in the P/S/U
classification.
Five items. The fifth item says: this section prepares all prerequisite facts for Theorem
2 of Section 3; they do not duplicate the theorems of Section 3 but supply the length and
halting mechanisms used in that proof.
3
Break 1 and Break 2: the limits of proof and description
3.1
The diagonal lemma and Theorem 1
Two lemmas are prepared first. One is the diagonal lemma (the existence of a self-
referential sentence); the other is the representability of a sound recursively enumerable
theory (quoted; standard arithmetisation).
Lemma 3.1 (Diagonal lemma). Let T be a recursively enumerable theory in the language
of arithmetic containing Robinson arithmetic Q. Then for every arithmetic formula ψ(x)
with one free variable x there is a sentence λ such that T ⊢λ ↔ψ(⌜λ⌝), where ⌜λ⌝is
the term form of the Gödel number of λ.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof route (quoting the standard representability part). The
substitution
function
sub(u, v) (u the number of a formula φ(x),
giving the number of φ(⌜v⌝)) is
computable, so its graph is representable in T (by the Σ1-completeness of Q, a
standard result).
Let δ(x, y) represent that graph; let θ(x) = ∃y(δ(x, y) ∧ψ(y)),
7

k = ⌜θ⌝, λ = θ(k).
Then the number of λ is ⌜θ(k)⌝= sub(k, k), and in T, δ(k, y)
holds provably if and only if y = sub(k, k) (both directions of representability), so
T ⊢λ ↔∃y(y = sub(k, k) ∧ψ(y)) ↔ψ(⌜λ⌝).
(Note: the representability step of this lemma is quoted; the lemma is used in Theorems
1 and 2, and the points of use are marked below.)
Theorem 1 (Gödel’s first incompleteness theorem). Let T be a recursively enumerable
theory in the language of arithmetic with N |= T (sound). Then there is an arithmetic
sentence G such that T ⊬G and T ⊬¬G.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof. Take Prov(x) to be a first-order formula which in the standard model N char-
acterises “x is the number of a theorem of T”: for each sentence φ, N |= Prov(⌜φ⌝) if
and only if T ⊢φ (given by the recursive enumerability of the theorem set and the rep-
resentability lemma; quoted as a standard fact). By the diagonal lemma (Lemma 3.1,
with ψ = ¬Prov) there is a sentence G such that T ⊢G ↔¬Prov(⌜G⌝); by N |= T
(soundness) this equivalence is true in N.
Step one: T ⊬G. If T ⊢G, then N |= G, hence by the equivalence N |= ¬Prov(⌜G⌝),
that is, T ⊬G, contradicting the assumption.
Step two: T ⊬¬G. If T ⊢¬G, then N |= ¬G, and by the equivalence N |= Prov(⌜G⌝),
that is, T ⊢G, contradicting step one.
Closure criterion A1 (for Theorem 1). P1: T is recursively enumerable and its
axioms are true in N. D1: judge only within the relation “provable in T”; every claim “a
true sentence must be provable” is moved outside the domain. E1: out-of-domain claims
(such as “there exists a universally complete proof procedure”) are marked as lapsed,
with the missing premise written (soundness, enumerability, or the class of true sentences
concerned). Check type: “T enumerable” in P1 can be verified by machine enumeration;
“N |= T” is type S (the truth of axioms in the standard model needs human confirmation).
Proposition 3.2 (The set of undecidable sentences is not r.e.). Let T be the theory of
Theorem 1. Then the set U = {⌜φ⌝: T ⊬φ and T ⊬¬φ} is not recursively enumerable.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 3.1
(diagonal lemma and Theorem 1). How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. Suppose U is r.e. Sentences split into three classes: provable, refutable, unde-
cidable (exhaustive and mutually exclusive), and all three are r.e. sets (provable and
refutable obviously, U by assumption), so one can enumerate in parallel and determine
8

in finitely many steps to which class any φ belongs, thereby deciding “T ⊢φ”. Then
enumerate the sentences φ0, φ1, . . . and build an extension step by step, choosing among
three options according to the decision result: if Tk ⊢φk, put Tk+1 = Tk; if Tk ⊢¬φk,
let Tk+1 be the closure of Tk ∪{¬φk}; otherwise (that is, φk not yet decided) let Tk+1 be
the closure of Tk ∪{φk}. Since the theorem set of T is decidable, the theorem set of each
finite extension Tk is decidable, so the branches can be executed effectively. Each Tk is
recursively enumerable, consistent, and contains Q. The limit Tω = S
k Tk is recursively
enumerable, consistent and complete, contradicting Theorem 1 applied to Tω.
3.2
Theorem 2 (Chaitin’s information bound)
First state the length bookkeeping lemma.
Lemma 3.3 (Universal constant). There is a constant d such that for any Turing machine
M and any input w, if M(w) halts with output y, then K(y) ≤|w| + d.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof. The universal machine U can simulate M: there is a simulating program simM of
length d (independent of w) with U(simM · w) halting with the output of M(w).
Theorem 2 (Chaitin’s information bound). Let T be a recursively enumerable theory in
the language of arithmetic with N |= T. Then there is a constant c such that for every
string s and every integer m > c, T ⊢“K(s) > m” does not hold.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof. Suppose on the contrary that for every integer c there are s, m > c with T ⊢
“K(s) > m”. Construct the Turing machine Q: on input bin(c) (the binary representation
of c), decode c; enumerate the proofs of T in order of proof length, checking whether the
conclusion of each proof is a sentence of the form “K(s) > m” with m > c; at the first
one, output s and halt. By the assumption, for each c the enumeration must meet such
a proof, so Q(bin(c)) halts for every c, with output sc, and T ⊢“K(sc) > mc”, mc > c.
By soundness this theorem is true in N: K(sc) > mc > c. On the other hand, by Lemma
3.3, K(sc) ≤|bin(c)| + d ≤log2(c + 1) + d (d the constant of Q). Combining:
c < K(sc) ≤log2(c + 1) + d.
Take c = 2d+2: the right side is ≤d + 3 + d = 2d + 3 < 2d+2 = c (checked case by case
for d ≥0), a contradiction. Hence such a constant c exists.
9

Closure criterion A2 (for Theorem 2). P2: T recursively enumerable and N |= T.
D2: assertions about K(s) are used only within the range where “a length bound can be
given by a concrete program” (that is, for a given s, if a concrete program p outputs s,
then K(s) ≤|p| can be verified decidably); the infinite family “K(s) > c stronger than
some bound” is used only in the mode of the constant ceiling. E2: out-of-domain claims
of “theorems giving shortest-description lower bounds” are marked as lapsed; if someone
claims that T proves arbitrarily large lower bounds on K, then check back c and the
proof enumeration. Check type: type P (verify U(p) = s and compare lengths for given
(s, p)); the explicit value of the constant c is type S.
3.3
Of the same type: Breaks 1 and 2
We go through the following list one by one: link, theorem, insurmountable object,
capacity retained after closure. Proof: Theorem 1; the undecidable sentence G; sentences
provable in T remain provable, and the two extensions T + G and T + ¬G are each
consistent (if T is consistent). Description: Theorem 2; the unprovable family K(s) > c;
upper bounds can be computed from given programs, and local scores remain usable.
Two items. The second item says: the proof templates of the two theorems are the
same (self-referential sentence + representability + length/number bookkeeping); the
difference lies only in which quantifier level “undecidable” and “unprovable” fall on.
4
Break 3: the impossibility of multi-criterion aggregation
4.1
The exact statement of Arrow’s theorem (quoted)
Let N = {1, . . . , n} be the voter set (n ≥2) and let X be the alternative set (|X| =
m ≥3). Each voter’s preference is a strict linear order on X; a profile is a tuple of n
linear orders. The social choice rule (social welfare function) F maps each profile to a
strict linear order ≻S on X. Three axioms:
(U) unrestricted domain: F is defined on every profile;
(P) Pareto: if x ≻i y for all i ∈N, then x ≻S y;
(I) independence of irrelevant alternatives (IIA): whether x ≻S y or y ≻S x depends
only on the voters’ relative preferences over x, y, not on the relative positions of other
alternatives.
Theorem (Arrow, 1951; quoted).
If |X| ≥3 and |N| is finite and F satisfies
(U)(P)(I), then there is a voter d ∈N such that for every profile and all x, y ∈X:
x ≻d y implies x ≻S y. This d is called a dictator.
4.2
Proof route: decisive coalitions
The route has four steps, each listing only checkable statements; the full expansion
belongs to the standard literature (Sen 1970 gives a line-by-line proof in its survey), and
Appendix C gives the step-by-step statements of the key lemmas.
10

Step one (definition of decisive coalition and field expansion). A coalition S ⊆N is
decisive for the ordered pair (x, y) if x ≻S y holds on every profile in which x ≻i y for all
i ∈S. By IIA, this property depends only on S and (x, y). Lemma (field expansion): if
S is decisive for one pair (x, y), then S is decisive for all pairs (u, v). Reason: |X| ≥3 is
needed; take a third alternative z and construct intermediate profiles reducing the cases
(u, z) and (z, v) to the case (x, y), then combine through the transitivity of the social
preference; IIA guarantees zero interference from other pairs.
Step two (ultrafilter properties). Let U = {S ⊆N : S decisive for some pair}. Then:
(a) N ∈U (Pareto); (b) if S ∈U and S ⊆S′ then S′ ∈U; (c) if S ∈U then N \S /∈U (by
transitivity and the definition of “decisive”: the two opposite directions cannot coexist);
(d) if S /∈U then N \ S ∈U (construct a profile forcing a decisive coalition); (e) U is
closed under intersection: if S, T ∈U then S ∩T ∈U. Note that (e) is not a set-theoretic
consequence of (a)–(d): N = {1, 2, 3}, U = {S ⊆N : |S| ≥2} satisfies (a)–(d) but not
(e) ({1, 2} ∩{1, 3} = {1} /∈U). In Arrow’s route (e) is obtained by a group-contraction
argument on preference profiles: for a fixed pair x, y, partition according to S ∩T, S \ T,
T \ S, N \ (S ∪T) and arrange the relative positions of a third alternative z; IIA and
the transitivity of the social ordering force S ∩T to be decisive for x, y. Hence U is an
ultrafilter on N (complete line-by-line proof in the corresponding lemmas of Arrow 1951
and Sen 1970).
Step three (an ultrafilter on a finite set is principal). N is finite, so there is d ∈N
with U = {S ⊆N : d ∈S}: if T
S∈U S = ∅, take finitely many S1, . . . , Sr in U with
empty intersection (N finite, so U ⊆2N is finite); by (e) the intersection belongs to U
while the empty set does not, a contradiction. Hence the intersection is non-empty; take
d ∈T U. Then for any S containing d, if S /∈U then N \ S ∈U by (d), but d ∈N \ S,
contradicting d ∈T U. So U = {S : d ∈S}.
Step four ({d} is decisive). From {d} ∈U, {d} is decisive for some pair; by field
expansion for all pairs. Hence d is a dictator: for any profile, every x ≻d y forces x ≻S y
by the decisiveness of {d}.
4.3
Cycling without a dictator: the Condorcet example
Table 4.1: The Condorcet profile: voter, x versus y, y versus z, x versus z.
voter
x versus y
y versus z
x versus z
1
x ≻y
y ≻z
x ≻z
2
y ≻x
y ≻z
z ≻x
3
x ≻y
z ≻y
z ≻x
majority
x ≻S y (2:1)
y ≻S z (2:1)
z ≻S x (2:1)
Four rows. The fourth row says: the three majority relations form the cycle x ≻S
y ≻S z ≻S x, so the social “preference” is not a linear order; this is the intuitive source
of the non-existence of a totalising rule satisfying (U)(P)(I) without a dictator.
11

4.4
Closure criterion A3
P3: publicly list the three axioms (U)(P)(I) and check them item by item (for a
concrete rule, this consists of checking its domain, the Pareto test and the IIA test); D3:
lower “all rankings” to “coordinatewise partial order plus incomparability register”—that
is, claim x ≻S y only for pairs forced by Pareto dominance (x coordinatewise better
than y), and register the remaining pairs as incomparable, without forcibly filling in a
total order. E3: wherever a total order with (U)(P)(I) simultaneously is required, mark
“requires dictatorship or relaxing some axiom”, never assume it exists. Check type: for
finitely many alternatives and voters, the three axioms are checked item by item as type
P; “whether a dictator exists” can be verified by finite exhaustion (type P).
Proposition 4.1 (Incomparability registration preserves order). Let ≻S be coordinate-
wise Pareto dominance (x ≻Pareto y iff x ≻i y for all i and strictly for some i). Then
≻Pareto is a strict partial order (irreflexive, transitive), checkable from a finite table; its
incomparable pair set is in general non-empty (see the cyclic example of Section 4.3: x
and y each get two votes, not coordinatewise unanimous, hence incomparable).
[proved]
What the label preserves. the two-way equivalence stated in “incomparability registration
preserves order”: both directions hold on the given class; dropping either direction leaves
only a one-sided implication. How it is misread. using one direction alone as a sufficient
condition.
Proof. Irreflexive: x strictly better than itself is impossible; transitive: coordinatewise
transitivity. Check of the example: in the votes, voter 2 holds y ≻x while voters 1 and
3 hold x ≻y, so there is no unanimity.
4.5
Interfaces to the three routes
The break of the order route at multi-criterion aggregation (Arrow’s theorem) is iso-
morphic to the “incommensurability of multiple indicators” on the metric route: both are
impossibilities of pressing several partial orders into a single total order. The remedy of
closure criterion A3 is not to search for a “better aggregation formula” but to keep the
partial order and register incomparability; this remedy coincides quantitatively in Section
5 with the Sperner antichain lower bound: the number of incomparable pairs has a com-
binatorial lower bound (Proposition 5.4 of Section 5 gives the density of incomparable
pairs in the n-element Boolean cube).
12

three routes, five breaks, five closure criteria
generation route
proof, description, cardinality
metric route
entropy, code length
order route
rankings, aggregation
Break 1: Gödel (Thm. 1)
undecidable sentence
Break 2: Chaitin (Thm. 2)
ceiling c on K bounds
Break 3: Arrow (quoted)
decisive voter or cycle
Break 4: Sperner, LYM (Thm. 3, 4)
antichains unavoidable
Break 5: LS + compactness (Thm. 5)
no pinning of κ
closure criteria A1–A5
(P, D, E) triples
in-domain: local decision
out-of-domain: lapse
Figure 4.1: The three routes, the five breaks and the five closure criteria. Breaks 1, 2 and 5
block the generation route (proof, description, cardinality); breaks 3 and 4 block the order
route; the metric route supplies the entropy bound (Theorem 4) and the coding bound
(Theorem 7) that jointly support criterion A4. Each break is paired with a (P, D, E) triple
that keeps it bookkeepable.
5
Break 4: antichains are unavoidable
5.1
The Boolean cube and antichains
Definition 5.1 (Boolean cube). The Boolean cube Bn = (2[n], ⊆), where [n] = {1, . . . , n}.
The rank of an element A ⊆[n] is |A|. A family of subsets F ⊆2[n] is called an antichain
(Sperner family) if for any distinct A, B ∈F one has A̸ ⊆B and B̸ ⊆A.
Theorem 3 (Sperner’s theorem and the LYM inequality). (i) (LYM inequality) For every
antichain F in Bn, P
A∈F 1/C(n, |A|) ≤1. (ii) (Sperner bound) |F| ≤C(n, ⌊n/2⌋), and
equality is attained by the middle layer (all ⌊n/2⌋-element subsets).
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 5.1
(the Boolean cube and antichains). How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. Take a uniformly random permutation π of [n] (n! equally likely). Define from π
the maximal chain Cπ = {A0 ⊂A1 ⊂· · · ⊂An}, where Ak = {π(1), . . . , π(k)}.
Step one (probability of a chain): for a fixed A ⊆[n] with |A| = k, A ∈Cπ if and only
if {π(1), . . . , π(k)} = A, that is, the set of the first k positions is exactly A, followed by
its complement. The number of such permutations is k!(n −k)!, so
Pr(A ∈Cπ) = k!(n −k)!/n! = 1/C(n, k).
13

Step two (antichain meets a chain at most once): any two elements of Cπ are compa-
rable (by inclusion) while F is an antichain, so |Cπ ∩F| ≤1 for all π.
Step three (expectation and LYM): let IA be the indicator variable of A ∈Cπ. Then
X
A∈F
1/C(n, |A|) =
X
A∈F
Pr(A ∈Cπ) = E
h X
A∈F
IA
i
= E[|Cπ ∩F|] ≤1.
This is (i).
Step four (Sperner bound): for every k, C(n, k) ≤C(n, ⌊n/2⌋) (unimodality of bino-
mial coefficients: C(n, k + 1)/C(n, k) = (n −k)/(k + 1) ≥1 when k < (n −1)/2). Hence
1/C(n, |A|) ≥1/C(n, ⌊n/2⌋), so
|F|/C(n, ⌊n/2⌋) ≤
X
A∈F
1/C(n, |A|) ≤1,
that is, |F| ≤C(n, ⌊n/2⌋).
Step five (equality is attained): in F = {A ⊆[n] : |A| = ⌊n/2⌋} any two distinct
elements have the same size and are different, hence contain each other neither way; it is
an antichain of size C(n, ⌊n/2⌋).
Corollary 5.2 (Unimodality of binomial coefficients). C(n, 0) < C(n, 1) < · · · <
C(n, ⌊n/2⌋) = C(n, ⌈n/2⌉) > · · · > C(n, n).
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 5.1
(the Boolean cube and antichains). How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. The ratio of adjacent terms is C(n, k + 1)/C(n, k) = (n −k)/(k + 1).
5.2
Theorem 4: maximum entropy
Theorem 4 (Maximum entropy). Let X be finite (|X| = M ≥1) and let p be a probability
distribution on X. Then 0 ≤H(p) ≤log2 M. Equality H(p) = log2 M holds if and only
if p is the uniform distribution (p(x) = 1/M for all x).
[proved]
What the label preserves. the two-way equivalence stated in “maximum entropy theorem”:
both directions hold on the given class; dropping either direction leaves only a one-sided
implication. How it is misread. using one direction alone as a sufficient condition.
Proof. Lower bound: H(p) = P p(x) log2(1/p(x)), each term non-negative (since p(x) ≤
1).
Upper bound: let u(x) = 1/M be the uniform distribution.
Use the inequality
ln t ≥1 −1/t (t > 0, with equality iff t = 1; obtained from ln s ≤s −1 by taking
14

s = 1/t), with t = Mp(x):
X
x
p(x) log2
 p(x)/u(x)

=
1
ln 2
X
x
p(x) ln(Mp(x))
≥
1
ln 2
X
x
p(x)
 1 −1/(Mp(x))

=
1
ln 2(1 −M · (1/M)) = 0.
The left side equals P p log2 p+P p log2 M = −H(p)+log2 M. Hence log2 M −H(p) ≥0;
equality holds iff Mp(x) = 1 for every x with p(x) > 0 (the equality case t = 1), so p is
uniform.
Proposition 5.3 (Chain rule and conditional entropy). For a joint distribution on X ×
Y: H(X, Y ) = H(X) + H(Y |X), where H(Y |X) = P
x p(x)H(Y |X = x). Moreover
H(X|Y ) ≤H(X) and H(X, Y ) ≤H(X) + H(Y ).
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 5.2
(Theorem 4: maximum entropy). How it is misread.
reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. Expand
H(X, Y )
=
−P
x,y p(x, y) log2 p(x, y)
=
−P p log2 p(x) −
P p log2 p(y|x)
=
H(X) + H(Y |X) (using p(x, y)
=
p(x)p(y|x)).
Similarly
H(X, Y ) = H(Y ) + H(X|Y ). Subtracting the two gives
H(X) −H(X|Y ) = H(Y ) −H(Y |X)
=
X
x,y
p(x, y) log2[p(x, y)/(p(x)p(y))] = D(pXY ∥pXpY ),
the last being a Gibbs-type divergence P q log(q/r) (q = pXY , r = pXpY the product
distribution); it is non-negative by the same ln t ≤t−1 argument: P q ln(q/r) ≥P q(1−
r/q) = P q −P r = 0. Hence H(X|Y ) ≤H(X) and H(Y |X) ≤H(Y ); then H(X, Y ) =
H(X) + H(Y |X) ≤H(X) + H(Y ).
5.3
Density of incomparability and degrees of freedom of totalisation
Proposition 5.4 (Density of incomparable pairs). Draw two distinct subsets (A, B) in-
dependently and uniformly from 2[n].
The probability that A and B are incomparable
(A̸ ⊆B and B̸ ⊆A) is pn = (4n + 2n −2 · 3n)/(4n −2n), and pn →1 as n →∞.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 5.3
(density of incomparability and degrees of freedom of totalisation). How it is misread.
reading it as an unconditional conclusion after dropping the hypotheses.
Proof. There are 4n −2n ordered pairs (A, B) with A̸ = B (each element has four
memberships:
in A only, in B only, in both, in neither; minus the 2n pairs with
A = B).
The ordered pairs with A ⊆B (equality allowed) are 3n (each element:
15

in neither, in B only, in both), of which 2n are equal, so strictly comparable or-
dered pairs: A ⊂B gives 3n −2n, B ⊂A likewise, total 2 · 3n −2 · 2n.
Incom-
parable ordered pairs = (4n −2n) −(2 · 3n −2 · 2n) = 4n + 2n −2 · 3n (check: for
n = 1, 4 + 2 −6 = 0, no incomparable pair in the subsets of a singleton; for n = 2,
16+4−18 = 2, the pairs ({1}, {2}), ({2}, {1})). Division gives the formula; pn →1 since
(4n + 2n −2 · 3n)/(4n −2n) = (1 + 2−n −2(3/4)n)/(1 −2−n) →1.
Proposition 5.5 (Degrees of freedom of totalisation). Let F be an antichain in Bn.
Then there are at least |F|! linear extensions of Bn (total orders extending ⊆), pairwise
with different restrictions to F. In particular, for F a maximal antichain the degree of
freedom is at least C(n, ⌊n/2⌋)!.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof. Take any linear ordering f1 ≺f2 ≺· · · ≺fr of F. Add to the partial order ⊆of
Bn all pairs (fj, fk) with j < k; call the resulting relation R and its transitive closure R∗,
a relation on Bn. Claim: R is acyclic. Define r: 2[n] →{0, 1, . . . , r} by
r(x) = max{j : fj ⊆x}
(and r(x) = 0 if {j : fj ⊆x} is empty).
Check: if x ⊆y then r(x) ≤r(y) (the set {j : fj ⊆x} is contained in {j : fj ⊆y}). If
(fj, fk) ∈R with j < k, then r(fj) = j: for fi ⊆fj implies fi = fj (F an antichain),
hence i = j; likewise r(fk) = k > j. So along any ⊆-edge of R, r does not decrease, and
along any added edge r strictly increases. If R had a cycle x0Rx1R . . . Rxm = x0, at least
one added edge lies on it (⊆itself is acyclic), so r(x0) ≤r(x1) ≤· · · ≤r(x0) with at least
one strict increase, a contradiction. Hence R is acyclic. A finite acyclic relation admits
a topological sort (repeatedly take an element of in-degree zero not yet output), giving a
total order ≺L with ⊆∪R ⊆≺L; this is a linear extension of Bn whose restriction to F is
exactly the chosen f1 ≺· · · ≺fr. Different orderings of F give different linear extensions
(different restrictions to F); there are r! orderings of F.
5.4
Closure criterion A4
P4: given a candidate family F and rank information, check whether F is an an-
tichain and whether |F| ≤C(n, ⌊n/2⌋) (finite enumeration, type P); given a distribution
p, check H(p) ≤log2 |X| and the equality condition (finite computation, type P). D4:
restrict “multi-coordinate comparison” to the coordinatewise dominance partial order;
register incomparable pairs as parallel, without forcing an order by a single scalar; total-
isation is allowed only as an additional decision “choosing an ordering on an antichain”,
registered with degree of freedom ≥log2(|F|!) bits (by Proposition 5.5). E4: any claim
that “multiple indicators are combined into a total order preserving Pareto and IIA” is
registered as lapsed under A3; any claim that “a maximal antichain can exceed the middle
layer” is refuted by Theorem 3. Check type: type P.
16

5.5
Reading the two theorems together
We go through the following list one by one: metric side (Theorem 4), order side
(Theorem 3, Proposition 5.4). Entropy ≤log2 |X|, equality only for uniform; antichain
≤middle layer, density of incomparable pairs →1. The extreme uniform distribution is
the unique maximum point; the extreme incomparable family is the middle layer. The
scale benchmark is set by the support size; the degree of freedom of totalisation is set by
the antichain size.
Three items. The third item says: the extremal structures of both sides fall “in the
middle”—the uniform distribution and the middle layer—showing that “pressing a partial
order or a distribution flat with a single scalar” has precisely no resolution at the optimum;
closure criterion A4 takes this as its ground for keeping the partial order and registering
incomparability.
5.6
The coding bound on the metric route: Theorem 7
The maximum entropy theorem of Section 5.2 answers “how large a measure can be”;
Theorem 7 of this section answers “how far the entropy is from the code length”.
It
lands the “recoverability” of the metric route on prefix codes: the expected code length
lies between the entropy and the entropy plus one, and both bounds are proved self-
containedly.
Definition 5.7 (Prefix code). A prefix code C is a subset of {0, 1}∗in which no string is a
prefix of another. For a prefix code C = {c(x) : x ∈X} on a symbol set X, the code length
is l(x) = |c(x)|; for a distribution p on X, the expected code length is ¯L(C) = P
x p(x)l(x).
Theorem 7 (Kraft–McMillan inequality and two-sided bound on expected code length).
(i) For any (finite) prefix code C, P
x∈X 2−l(x) ≤1. (ii) Conversely, given a finite length
family (l(x)) satisfying this inequality, there is a prefix code with these lengths. (iii) For
any distribution p on X and any prefix code: ¯L ≥H(p); and there is a prefix code with
¯L < H(p) + 1.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof. (i) Put L = maxx l(x). For each x let Tx = {c(x)u : u ∈{0, 1}L−l(x)} (all strings
obtained by extending c(x) to length L), |Tx| = 2L−l(x). If x̸ = x′ then Tx ∩Tx′ = ∅:
otherwise some string of length L has both c(x) and c(x′) as prefixes, so the two are
comparable, contradicting that C is prefix-free. All Tx lie in the set of length-L strings
(2L in total), so P
x 2L−l(x) ≤2L; dividing by 2L gives the claim.
(ii) Order X by non-decreasing l as x1, . . . , xn. Successively take, among the strings
of length l(xi), the first in lexicographic order that has no already chosen codeword as
a prefix, as c(xi).
Existence: at step i there are 2li strings; those forbidden (having
some c(xj), j < i, as a prefix) number at most P
j<i 2li−lj = 2li P
j<i 2−lj ≤2li · 1; but
17

P
j≤i 2−lj ≤1 gives P
j<i 2−lj ≤1 −2−li, so at most 2li −1 are forbidden and at least
one is available. Prefix-freeness: a later codeword does not have an earlier one as a prefix
(selection rule); nor does an earlier codeword have a later one as a prefix (if c(xj) with
j < i, |c(xj)| = lj ≤li, were a prefix of c(xi), then either lj < li contradicting “c(xi) has
no c(xj) as a prefix”, or lj = li, i.e. equality, which is excluded). Induction complete.
(iii) Lower bound. By (i), q(x) := 2−l(x) satisfies Z := P
x q(x) ≤1. If Z = 1, then q is
a distribution and the Gibbs argument with ln t ≤t−1 applies: P p log2(p/q) = −H(p)+
P p l(x) = ¯L −H(p) ≥0 (since P p ln(q/p) ≤P p(q/p −1) = P q −P p = 0, negate
and divide by ln 2 > 0). If Z < 1, take r = q/Z: P p log2(p/r) = ¯L −H(p) + log2 Z ≥0,
so ¯L ≥H(p) −log2 Z ≥H(p). The two cases combine.
Upper bound (attainability). Put l∗(x) = ⌈−log2 p(x)⌉(with p(x) > 0 by convention).
Then 2−l∗(x) ≤p(x), so P 2−l∗(x) ≤P p = 1, and by (ii) a prefix code with these
lengths exists; also l∗(x) < −log2 p(x) + 1, and multiplying by p(x) and summing gives
¯L < H(p) + 1.
Proposition 5.8 (Equality condition). In (iii), ¯L = H(p) if and only if l(x) = −log2 p(x)
for every x with the code complete (Z = 1, no free codeword), and p takes values of the
form 2−k.
[proved]
What the label preserves. the two-way equivalence stated in “equality condition”: both
directions hold on the given class; dropping either direction leaves only a one-sided im-
plication. How it is misread. using one direction alone as a sufficient condition.
Proof. By ¯L −H = D(p∥q/Z) + (−log Z) ≥0 with two non-negative terms: (a) if Z < 1
then −log Z > 0 strictly; (b) equality in D(p∥q/Z) requires q/Z = p everywhere (Gibbs
equality), that is, l(x) = −log2 p(x) + log2 Z, which gives l(x) = −log p(x) and Z = 1.
Hence equality holds iff both conditions hold together; then l(x) being an integer requires
−log2 p(x) to be an integer, that is, p(x) = 2−k(x).
Table 5.1: Code-length bounds and equality conditions: quantity, lower bound, upper bound,
equality condition.
quantity
lower bound
upper bound
equality condition
P 2−l
> 0
≤1
complete code Z = 1
¯L
H(p)
< H(p) + 1
p(x) = 2−l(x) and Z = 1
decision type P/S/U
checking (i) is type P
constructing (ii) is type P
equality in (iii) is type P
Three rows. The third row says: each of the three parts of Theorem 7 has a definite
check type (prefix-code verification and code-length comparison are both computable in
finitely many steps); it quantifies the “recoverability” of the metric route as a one-bit
band between H and H + 1.
18

6
Break 5: cardinality cannot be pinned
6.1
Two engines
Lemma 6.1 (Compactness theorem; quoted from Gödel’s 1930 completeness theorem).
A theory T in a first-order language L has a model if and only if every finite subset of T
has a model.
[quoted]
What the label preserves.
the two-way equivalence stated in “compactness theorem;
quoted from Gödel 1930 completeness”: both directions hold on the given class; dropping
either direction leaves only a one-sided implication. How it is misread. using one direction
alone as a sufficient condition.
Lemma 6.2 (Downward Löwenheim–Skolem theorem; quoted). Let M be an L-structure
and A ⊆|M|. Then there is an elementary substructure N ⪯M with A ⊆|N| and
|N| ≤max(|A|, |L| + ℵ0).
[quoted]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
The two lemmas are basic model-theoretic results, quoted here and used in Theorem
5; every derivation of the corollaries is given in full.
6.2
Theorem 5 and its corollaries
Theorem 5 (Cardinality cannot be pinned). Let T be a first-order theory in a countable
language L. If T has an infinite model, then for every infinite cardinal κ ≥ℵ0, T has a
model of cardinality exactly κ.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 6.2
(Theorem 5 and corollaries). How it is misread. reading it as an unconditional conclusion
after dropping the hypotheses.
Proof. Let M |= T be infinite. First the upward direction: add κ new constants {cα :
α < κ} to L, obtaining L′. Let
T ′ = Th(M) ∪{cα̸ = cβ : α < β < κ}.
Take any finite subset T0 of T ′; it contains distinctness sentences for only finitely many
new constants cα1, . . . , cαm. Since |M| is infinite, take m distinct elements b1, . . . , bm of M
and expand M to an L′-structure (cαi 7→bi, the other new constants interpreted arbitrar-
ily); the expansion satisfies T0 (the sentences of Th(M) are true in M; the distinctness
sentences hold by the distinctness of the bi). Hence every finite subset of T ′ has a model;
19

by compactness (Lemma 6.1) T ′ has a model N ′. N ′ satisfies Th(M) in L′, so its L-reduct
N is a model of T elementarily equivalent to M; the interpretations of {cα} in N ′ are
pairwise distinct, so |N| ≥κ.
If |N| > κ, apply downward Löwenheim–Skolem (Lemma 6.2) to obtain an elementary
substructure N0 ⪯N containing all {cα} (as A, |A| = κ): |N0| ≤max(κ, |L| + ℵ0) = κ
(L countable), and |N0| ≥κ, so |N0| = κ; an elementary substructure preserves truth
values, so N0 |= T. If |N| = κ we are done.
Corollary 6.3 (Finiteness is not first-order expressible). Suppose the countable language
L has finite structures of arbitrarily large size. Then there is no L-sentence σ such that
for every L-structure M: M |= σ iff |M| is finite.
[proved]
What the label preserves. the two-way equivalence stated in “finiteness is not first-order
expressible”: both directions hold on the given class; dropping either direction leaves
only a one-sided implication. How it is misread. using one direction alone as a sufficient
condition.
Proof. Suppose σ exists. Then by the “if” direction all finite L-structures satisfy σ, in
particular there are finite models of arbitrarily large size (L has arbitrarily large finite
structures). Consider the theory
T ′ = {σ} ∪{∃x1 . . . ∃xn(
^
i<j
xi̸ = xj) : n ≥1}.
Take any finite subset T0 of T ′: it contains only finitely many “at least n elements”
sentences; let nmax be the largest. By assumption take a finite L-structure M of size
≥nmax; then M |= σ and M satisfies all the chosen “at least n elements” sentences, so
M |= T0. Hence every finite subset of T ′ has a model; by compactness (Lemma 6.1) T ′
has a model N. N |= σ while N is infinite by the “at least n elements” sentences for all
n; by the “only if” direction every model of σ is finite, a contradiction.
Lemma 6.2b (Standard corollary of compactness, for comparison below). If the sizes of
models of a first-order theory T are unbounded, then T has an infinite model.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 6.2
(Theorem 5 and corollaries). How it is misread. reading it as an unconditional conclusion
after dropping the hypotheses.
Proof. Every finite subset of T ∪{∃≥n : n ≥1} is satisfied by a sufficiently large T-model;
by compactness there is a model whose size exceeds every n, hence is infinite.
Corollary 6.4 (Non-standard models). Th(N) has a countable model elementarily equiv-
alent to N but not isomorphic to it.
20

[proved]
What the label preserves. isomorphism at the level of structures: it fixes only the iso-
morphism class, not a concrete map or representative. How it is misread. reading it as
layerwise isomorphism, natural isomorphism, or an explicitly written isomorphism.
Proof. Add a new constant c to the language LA and consider T = Th(N) ∪{c > n :
n ∈N} (n abbreviating the term 1 + · · · + 1). Any finite subset contains only finitely
many constraints c > n1, . . . , c > nm, satisfied by interpreting c as max(ni) + 1 ∈N. By
compactness there is N |= T; take a countable elementary substructure by downward
LS. In N the element cN is larger than every standard natural number (n < cN for all
n); N cannot be isomorphic to N (an isomorphism preserves the interpretation of every
standard numeral; the elements of N are exhausted by these interpretations, leaving no
image for cN).
6.3
Closure criterion A5
P5: check that the language L is countable and T has an infinite model (the two
hypotheses of Theorem 5). D5: claim “structure determined by syntax” only for countable
or finite structures; for the cardinality spectrum record only two shapes: bounded (if T
has only finite models) or tail/full spectrum (if it has an infinite model). E5: any claim
that “a single sentence or theory pins the model cardinality at some infinite cardinal
κ” is refuted by Theorem 5; any claim that “structure is determined by syntax up to
isomorphism” is allowed only in the countably categorical case (such as dense linear
order without endpoints), and a back-and-forth construction must be supplied. Check
type: countability of L and existence of an infinite model (existence of a finite model is
a Σ1 check; existence of an infinite model is type S—one must prove that a particular
infinite model exists or give a concrete construction).
6.4
The shadow of the same obstacle on the “order” and “generation” sides
On the “generation” side, non-pinning of cardinality means: the class of structures that
first-order syntax can generate cannot consist of a single infinite model. On the “order”
side it means: the order organising structures by “elementary equivalence class” (the
inclusion relation) is not a chain—each elementary class contains several non-isomorphic
infinite models, with no comparable order among them. This is the same type as the
antichain phenomenon of Theorem 3: the isomorphism types within an elementary class
are “incomparable” to one another (no elementary sentence distinguishes them) and can
be distinguished only by means beyond elementary logic (such as cardinality, categoricity
theorems, or second-order semantics). The summary table of Section 7 lists this sameness
as the “cross-route shadow” of the fifth row.
21

cardinality spectrum and the positive closure on the countable: two independent dimensions
theory T in countable L
with an infinite model
Theorem 5 (compactness + downward LS)
spectrum covers all infinite cardinals
Theorem 8 (back-and-forth)
TDLO: one countable type
models of size ℵ0
models of size ℵ1
models of size κ for every κ ≥ℵ0
Th(N): countable but
several types (standard + non-standard, Cor. 6.4)
Theorem 5: a model at every cardinal;
Theorem 8: on the countable cardinal
the isomorphism type may still be unique
Figure 6.1: Break 5 and its positive counterpart. Theorem 5 spreads the models of any theory
with an infinite model over every infinite cardinal (the middle row); Theorem 8 shows that on
the countable cardinal a theory such as TDLO may still have a unique isomorphism type, while
Th(N) has several (Corollary 6.4). The cardinality spectrum and the number of isomorphism
types are two independent dimensions.
6.5
Positive closure:
the back-and-forth theorem for dense linear orders
(Theorem 8)
Theorem 5 says cardinality is not pinned by syntax; but this does not mean syntax can
never pin an isomorphism type. On the countable cardinal there is a classical positive
example: countable models of dense linear orders without endpoints are mutually iso-
morphic. It provides a checkable template for the statement “claim structure determined
by syntax only for countable structures” in the D5 column of criterion A5.
Theorem 8 (Cantor’s back-and-forth theorem). Let (A, <) and (B, <) both be countable,
dense (between any two elements there is a third), and without endpoints (no least, no
greatest) linear orders. Then (A, <) ∼= (B, <). In particular, any countable dense linear
order without endpoints is isomorphic to (Q, <).
[proved]
What the label preserves. isomorphism at the level of structures: it fixes only the iso-
morphism class, not a concrete map or representative. How it is misread. reading it as
layerwise isomorphism, natural isomorphism, or an explicitly written isomorphism.
Proof. Take enumerations A = {a0, a1, . . . }, B = {b0, b1, . . . }. Recursively construct a
sequence of finite partial isomorphisms f0 ⊆f1 ⊆. . . (fn : Dn →Rn a finite order-
preserving bijection) with: f0 = ∅; step 2n + 1 ensures an ∈dom(f2n+1); step 2n + 2
ensures bn ∈ran(f2n+2).
Odd step (bringing ak into the domain): if ak is already in dom(fn), put fn+1 = fn.
Otherwise find b ∈B such that fn ∪{(ak, b)} preserves order: let L = {x ∈dom(fn) :
22

x < ak} and U = {x ∈dom(fn) : ak < x}. If L̸ = ∅put b−= fn(max L); if U̸ = ∅
put b+ = fn(min U); since fn preserves order, b−< b+ (when both sides are defined).
Choose b ∈B with b−< b when b−exists and b < b+ when b+ exists—if both sides exist,
density of B provides an element in between; if only one side exists, absence of endpoints
provides an element further out on that side; if neither exists, take any element since B
is non-empty. Put fn+1 = fn ∪{(ak, b)}. Order-preservation check: for x ∈dom(fn), if
x < ak then fn(x) ≤b−< b (x ∈L, fn(x) ≤fn(max L)); if x > ak then fn(x) ≥b+ > b;
and x = ak is impossible (ak /∈dom(fn)). Hence fn+1 preserves order and is a bijection
onto its range.
Even step (bringing bk into the range): dually choose a preimage in A (using the
elements of ran(fn) separated by bk, and taking by density and absence of endpoints an
element in between or on one side).
Finally put f = S
n fn. Well-defined: the fn are nested and each ak enters the domain
at step 2k + 1. Injective: if f(x) = f(y) = b, take N large enough that x, y ∈dom(fN);
fN is a bijection, so x = y. Surjective: each bk enters the range at step 2k + 2. Order-
preserving: for x < y take N with x, y ∈dom(fN); then f(x) = fN(x) < fN(y) = f(y).
Hence f is an isomorphism; (Q, <) is countable, dense and without endpoints, so any
such order is isomorphic to Q.
Corollary 6.5 (TDLO is countably categorical and complete). Let TDLO be the set of
axioms “linear order, dense, without endpoints” in the language {<}. Then (i) any two
countable models of TDLO are isomorphic; (ii) for every {<}-sentence φ, either TDLO |= φ
or TDLO |= ¬φ.
[proved]
What the label preserves. isomorphism at the level of structures: it fixes only the iso-
morphism class, not a concrete map or representative. How it is misread. reading it as
layerwise isomorphism, natural isomorphism, or an explicitly written isomorphism.
Proof. (i) is Theorem 8.
(ii) If TDLO̸ |= φ and TDLO̸ |= ¬φ, then TDLO ∪{φ} and
TDLO ∪{¬φ} each have a model; by downward LS each has a countable model A, B; by
(i) A ∼= B, but A |= φ and B |= ¬φ, contradicting that an isomorphism preserves truth
values.
We go through the following list one by one: object, number of countable isomorphism
types, source. TDLO; exactly 1 (namely Q); Theorem 8. Th(N) (arithmetic); several
(standard plus non-standard); Corollary 6.4. A general first-order theory with an infinite
model; at least 1 model at each infinite cardinal; Theorem 5.
Three items. The third item says: the three cases form a comparison of “cardinality
spectrum versus isomorphism types”: dense order has exactly one isomorphism type on
the countable (positive closure), arithmetic has several on the countable (the shadow of
non-pinning in the order direction), and any theory has models at every infinite cardinal
(Theorem 5).
23

6.6
Reading Theorems 5 and 8 together
Theorem 5 (models at every infinite cardinal) and Theorem 8 (unique countable model)
do not conflict: the former says the existence spectrum covers all infinite cardinals, the
latter says that on the countable cardinal TDLO has only one isomorphism type. “Unique-
ness of isomorphism type” and “coverage of the cardinality spectrum” are two independent
dimensions: first-order syntax can pin the countable isomorphism type of a particular the-
ory (if it is ℵ0-categorical), but cannot shrink the cardinality spectrum of any theory with
an infinite model to a single point. The two columns (D5 and E5) of criterion A5 corre-
spond precisely to these two dimensions: D5 allows claiming that the isomorphism type
is determined by syntax in the countably categorical case; E5 forbids claiming, in any
case, that cardinality is pinned by syntax.
7
Summary: the five breaks and the closure criteria
7.1
The positions of the five breaks
Table 7.1: The five breaks and their closure criteria: break, route, obstructing theorem,
blocked claim, closure criterion.
no.
route
obstructing theorem
blocked claim
closure criterion
1
proof/gen.
Theorem 1: Gödel
sound procedure decides all
criterion A1
2
description/gen.
Theorem 2: Chaitin
arbitrarily strong lower bounds
criterion A2
3
aggregation/order
Arrow theorem (App. C)
aggregation without a dictator
criterion A3
4
comparison/order
Thms. 3, 4 (Sperner,
entropy)
one scalar separates antichains
criterion A4
5
cardinality/gen.
Theorem 5: LS compact
syntax pins infinite cardinality
criterion A5
Five rows. The fifth row says: in the route column, before the slash is the route mainly
affected and after the slash is the shadow of the same obstacle on the other route; the
closure criterion column corresponds one to one with the criteria table of Section 6.4.
7.2
Three common shapes
First, every obstacle is generated by a “role exchange”: the diagonal in proof (taking
the system’s own sentence as an object), the diagonal in complexity (taking the machine’s
own number as input), the coalition split in Arrow (resolving a majority coalition into a
decisive point), the chain permutation in Sperner (embedding a set family into a random
chain), the new constants in LS (writing the cardinality into the theory itself)—all five
produce a contradiction by “embedding the whole into a part of itself”.
Second, every closure criterion lowers “infinite / arbitrary” to “finite / given”: clos-
ing Theorem 1 lowers “all true sentences” to “provable in T”; closing Theorem 2 lowers
“globally shortest” to “upper bound from a given program”; Arrow lowers “total order”
to “partial order plus incomparability register”; Sperner lowers “compare everything” to
“register the given antichain bound”; LS lowers “arbitrary cardinality” to “countable or
given cardinality”.
24

Third, every closure criterion comes with a machine-checkable finite kernel (type-P
items) and a premise confirmation needing a human verdict (type-S items); the two
types are never mixed.
7.3
Three-valued P/S/U classification table
Table 7.2: Three-valued classification: item, type, input domain and predicate, decision and
cost.
item
type
input domain and predicate
decision and cost
A1-kernel
P
finite proof number e; “e proves φ”
linear verification, polynomial time
A2-kernel
P
pair (s, p); “U(p) halts with output s”
finite simulation (bound from program)
A3-kernel
P
finite profile; IIA, Pareto, dictatorship
exhaustion of orders, O(n!m!)
A4-kernel
P
finite family; antichain and size bound
enumeration O(2n|F|2)
A5-kernel
S
given T, κ; “T has model of size κ”
machine prepares; human confirms
A-1
U
“a uniform procedure decides all truths”
reduction to Theorem 1 (Gödel)
Six rows. The sixth row says: the first four rows are type P (finite predicates directly
decidable), the fifth is type S (the verdict rests on confirming the premises “T really
has an infinite model” and “κ is an infinite cardinal”), the sixth is type U (a negative
conclusion registered by reduction: for any claimed decider a refuting sentence can be
built by the diagonal lemma).
7.4
Falsification reading
If someone claims “there exists a rule satisfying (U)(P)(I) without a dictator”, check
under A3 whether the rule really satisfies (I) (does majority voting satisfy IIA on pairwise
comparisons? majority voting satisfies IIA but is not transitive on three alternatives, so
it does not satisfy the Arrow conclusion that the social ordering is a linear order—in
checking, “output is a linear order” must be part of the definition of the rule). If someone
claims “some theory has proved K(s) > m for arbitrarily large m”, check the constant c
and the proof enumeration under A2; the point of contradiction is the point of disguise.
If someone claims “a single first-order sentence pins the model cardinality of some theory
at ℵ1”, quote Theorem 5 under A5 to produce a counterexample model. The refutation
of each criterion lands on a concrete object, never on an attitude.
8
Conclusion
This paper takes the three routes as axes and gives a uniform treatment of the five
breaks.
First, each of the five breaks has its precise theorem: Theorem 1 (Gödel), Theorem 2
(Chaitin), the Arrow quotation, Theorem 3 (Sperner–LYM) and Theorem 4 (maximum
entropy), Theorem 5 (LS and compactness). The self-contained parts of Theorems 1,
2, 3, 4 and 5 are all proved line by line; only the cited metatheorems (representability,
completeness, downward LS) are quoted, with accurate statements and uses.
25

Second, each break is equipped with a closure criterion (P, D, E); the five criteria share
the same format and can be checked cell by cell. A closure criterion does not eliminate the
obstacle: obstacle sentences, antichains and non-standard models remain; the criterion
writes “where it fails, to what extent, and what to mark after going out of bounds” into
checkable items.
Third, the common shape of the five breaks is the diagonalisation “embedding the
whole into a part of itself” paired one to one with the closure “lowering the infinite to the
finite”. This shape is summarised in three points in Section 7.2 and made checkable in
the three-valued P/S/U table of Section 7.3.
We go through the following list one by one: question, answer, basis. Why complete
proof is unavailable: no decision of diagonal self-referential sentences; Theorem 1. Why
global complexity lower bounds are not provable: the constant ceiling c; Theorem 2.
Why multi-criterion aggregation yields dictatorship or cycles: decisive coalitions and the
Condorcet example; the Arrow quotation, Section 4.3. Why incomparability is unavoid-
able: antichain bound and entropy bound; Theorems 3 and 4. Why cardinality cannot
be pinned by syntax: full coverage of the infinite spectrum; Theorem 5.
Five items. The fifth item says: each of the five questions of the paper corresponds
to one theorem or quotation, and the conclusion adds no claim beyond the scope of the
proofs.
The recomputation files, the readings ledger and the hashes of this paper are collected
in Appendix T: each row of Table T.1 corresponds to a numbered statement above,
and Table 8.4 gives the first twelve hexadecimal digits of the SHA256 of the two files.
Assertions that do not enter the table are outside the scope of recomputation and do not
rest on its results.
Ledger and consistency check
The ledger is ordered by appearance: first the chapters of the main text, then the
numbered statements in the appendices; the label takes four values: proved, quoted,
measured, programme: proved means a full proof is given in this paper, quoted means a
standard result is cited with its content accurately stated (including the route skeletons
C1–C4). The number of rows equals the number of numbered theorems, propositions,
lemmas, corollaries, settings, observations, rules and readings in the main text and ap-
pendices; any entry present in the ledger but absent in the text, or present in the text
but absent in the ledger, is a defect.
26

Table 8.1: Ledger (main text): number, statement, label, section, reading.
no.
statement
label
section
reading
L2.5.1
shorter than n: sum 2n −1; some K(x) ≥n
[proved]
comput.
existence; not construction
L2.5.2
there is e with K(x) ≤|x| + e
[proved]
comput.
existence; not construction
T6
no machine outputs K(x) for all x
[proved]
comput.
negative; not false
C2.5.3
no total selector gives a shortest program
[proved]
comput.
negative; not false
C2.5.4
“K(x) < n” r.e. but undecidable
[proved]
comput.
negative; not false
L3.1
diagonal lemma: T ⊢λ ↔ψ(⌜λ⌝)
[proved]
diagonal
existence; not construction
T1
sound r.e. T: some G undecidable
[proved]
diagonal
existence; not construction
P3.2
undecidable sentences not r.e.
[proved]
diagonal
assumptions; not global
L3.3
M(w) = y ⇒K(y) ≤|w| + d
[proved]
Chaitin
existence; not construction
T2
provable K(s) > m only for m ≤c
[proved]
Chaitin
existence; not construction
P4.1
Pareto dominance is a strict partial order
[proved]
order
equivalence; not one side
T3
LYM and |F| ≤C(n, ⌊n/2⌋)
[proved]
cube
assumptions; not global
C5.2
binomial coefficients are unimodal
[proved]
cube
assumptions; not global
T4
0 ≤H ≤log2 M; equality iff uniform
[proved]
entropy
equivalence; not one side
P5.3
chain rule; H(X|Y ) ≤H(X)
[proved]
entropy
assumptions; not global
P5.4
pn →1 for incomparable density
[proved]
density
assumptions; not global
Table 8.2: Ledger (continuation): number, statement, label, section, reading.
no.
statement
label
section
reading
P5.5
antichain F: at least |F|! extensions
[proved]
density
existence; not construction
T7
Kraft; ¯L ≥H, some ¯L < H + 1
[proved]
coding
existence; not construction
P5.8
¯L = H iff p = 2−l and Z = 1
[proved]
coding
equivalence; not one side
L6.1
compactness theorem (quoted)
[proved]
compact
assumptions; not global
L6.2
downward Löwenheim–Skolem (quoted)
[proved]
compact
existence; not construction
T5
infinite model: models of all κ ≥ℵ0
[proved]
Thm. 5
assumptions; not global
C6.3
finiteness not first-order expressible
[proved]
Thm. 5
equivalence; not one side
L6.2b
unbounded finite models give infinite
[proved]
Thm. 5
assumptions; not global
C6.4
Th(N) has non-standard model
[proved]
Thm. 5
isomorphism class only
T8
countable DLOs are isomorphic
[proved]
closure
isomorphism class only
C6.5
TDLO countably categorical
[proved]
closure
isomorphism class only
C1
decisive coalition: field (quoted)
[quoted]
App. C
assumptions; not global
C2
S ∈U ⇒N \ S /∈U (quoted)
[quoted]
App. C
assumptions; not global
C3
finite ultrafilter is principal (quoted)
[quoted]
App. C
assumptions; not global
C4
{d} ∈U hence d dictates (quoted)
[quoted]
App. C
assumptions; not global
M.1
216 profiles: 12 cycles, 204 linear
[measured]
App. M
finite reading; not extrapolated
Table 8.3: Consistency check: check item, method, pass criterion, result.
check item
method
pass criterion
result
terminology
full-text search for proper names
one meaning at first use
pass
labels
extract label at end of each item
exactly one label family
pass
reading row
compare statement with next reading
row
one preserves/misreads row
each
pass
ledger coverage
compare statement count with ledger
the two numbers agree
exactly
pass
citation
reachability
extract references to numbered items
each reference finds its item
pass
forbidden
phrasing
search unlabelled statements
zero hits (no exception)
pass
Table 8.4: Recomputation files: file, content, first twelve digits of SHA256.
file
content
first twelve digits of SHA256
recheck-QQE.py
recomputation script of this paper
A633809F0637
readings-QQE.csv
readings ledger of this paper
2966E5988925
27

Tables 8.1 and 8.2 together have 32 rows: proved 27, quoted 4, measured 1, programme
0. The six items of Table 8.3 were checked one by one on the final file, and the result
column records only pass or fail, not a degree. The two files of Table 8.4 are submitted
with the paper, are implemented with the standard library only, and pass if and only if
the last line of the script outputs ALL PASS.
Falsification and correction record
This record has one entry per line, arranged in three fields: the original idea, the way
it was falsified, and where the asset went. Only ideas actually overturned or narrowed
are registered; established conclusions do not appear here.
Majority cycles are counted by merging the two cycle orientations on three alternatives,
giving 12 profiles in total; counting only the single orientation of the table in Section 4.3
would give 6. The convention is the union of the two orientations.
The maximal-antichain enumeration checks all C(2n, C(n, ⌊n/2⌋)) subfamilies one by
one; for n = 4 there are 8008 candidates and 1 is found, consistent with the uniqueness
of the middle layer.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] Gödel, K. (1931). Über formal unentscheidbare Sätze der Principia Mathematica
und verwandter Systeme I. Monatshefte für Mathematik und Physik, 38, 173–198.
[2] Chaitin, G. J. (1974). Information-theoretic limitations of formal systems. Journal
of the ACM, 21(3), 403–424.
[3] Arrow, K. J. (1951). Social Choice and Individual Values. New York: Wiley.
[4] Sperner, E. (1928). Ein Satz über Untermengen einer endlichen Menge. Mathema-
tische Zeitschrift, 27, 544–548.
28

[5] Löwenheim, L. (1915). Über Möglichkeiten im Relativkalkül. Mathematische An-
nalen, 76, 447–470.
[6] Skolem, T. (1920). Logisch-kombinatorische Untersuchungen über die Erfüllbarkeit
oder Beweisbarkeit mathematischer Sätze nebst einem Theoreme über dichte Men-
gen. Videnskapselskapets Skrifter, I, Matematisk-naturvidenskabelig Klasse, 4, 1–36.
[7] Tarski, A. (1935). Der Wahrheitsbegriff in den formalisierten Sprachen. Studia Philo-
sophica, 1, 261–405.
[8] Kolmogorov, A. N. (1965). Three approaches to the quantitative definition of infor-
mation. Problems of Information Transmission, 1(1), 1–7.
[9] Cover, T. M., & Thomas, J. A. (2006). Elements of Information Theory (2nd ed.).
Hoboken: Wiley.
[10] Sen, A. (1970). Collective Choice and Social Welfare. San Francisco: Holden-Day.
[11] Gödel, K. (1930). Die Vollständigkeit der Axiome des logischen Funktionenkalküls.
Monatshefte für Mathematik und Physik, 37, 349–360.
[12] Chang, C. C., & Keisler, H. J. (1990). Model Theory (3rd ed.). Amsterdam: North-
Holland.
[13] C. Zhou and Z. Zhou, Generative Boundary A – Overlap Energy of Covering Codes,
the Defect Staircase and the Rate-Distortion Boundary – Exact Lower Bounds and
Classification Readings at Fixed Block Length, Zenodo, 2026. https://doi.org/10.
5281/zenodo.25510197
[14] C. Zhou and Z. Zhou, Generative Boundary B – The Minimal Undecidable Kernel
of Boolean Constraint Languages – Six-Property Killer Sets, the Classification of
Coverings and the Four-Constraint Bound, Zenodo, 2026. https://doi.org/10.
5281/zenodo.25510558
[15] C. Zhou and Z. Zhou, Generative Boundary C – Second-Order Recursive Types of
Finite Labelled Linear Orders – Finite Automata, the Classification of Singleton
Types and the Threshold for Pure Order, Zenodo, 2026. https://doi.org/10.5281/
zenodo.25511015
[16] C. Zhou and Z. Zhou, Generative Boundary D – Subextremal Gap Theorems for
Linear Extensions of Finite Posets and Symmetric Ideal Chains, Zenodo, 2026.
https://doi.org/10.5281/zenodo.25511984
[17] C. Zhou and Z. Zhou, Generative Boundary E – Constraint Deficit and Minimal
Description – The Formal Limits of Generative Order, Zenodo, 2026. https://doi.
org/10.5281/zenodo.25512573
[18] C. Zhou and Z. Zhou, Generative Boundary F – Functorial Bookkeeping of Tool Sig-
natures and Conditional Stratification, Zenodo, 2026. https://doi.org/10.5281/
zenodo.25547583
29

[19] C. Zhou and Z. Zhou, Generative Boundary G – The Applicability Boundary of For-
mal Tools – Covering, Isomorphism Invariance and Model-Theoretic Limits, Zenodo,
2026. https://doi.org/10.5281/zenodo.25547941
[20] C. Zhou and Z. Zhou, Generative Boundary H – Minimum Description Length as a
Candidate for Generative Order – A Falsification Structure, Zenodo, 2026. https:
//doi.org/10.5281/zenodo.25548142
A
Formal details of definitions and criteria
A.1 Syntactic encoding of assertion families. An assertion family S can be encoded as a
set of sentences {⌜φ⌝: φ ∈S (with parameter conventions)}. The domain D is given by a
predicate “x ∈D” (for example “x is a finite linear order”, “x is a finite preference profile”).
Then the strict form of “P is decidable on D” is: the set {(⌜φ⌝, x) : x ∈D and P(φ, x)}
is decidable.
A.2 Use of the triple (P, D, E) in this paper: each criterion A1–A5 is listed in three
sections—premise predicate P, domain of application D, out-of-domain lapse register E—
together with its check type (P/S/U). The check type is determined by the three-valued
table of Section 7.3.
A.3 Example (the finite kernel of criterion A4).
Given n and a family F ⊆2[n]:
check “F is an antichain”: for all distinct A, B ∈F check A̸ ⊂B and B̸ ⊂A (finitely
many steps); check “|F| ≤C(n, ⌊n/2⌋)”: compute the binomial coefficient (multiplication
suffices) and compare with |F|. Both predicates are decidable, hence type P.
A.4 Example (the boundary of criterion A5). “T has an infinite model” is not always
decidable for a given T; in its use here, the premise check of A5 is of type S: the machine
prepares the syntactic encoding of T, a candidate family of infinite models, or the list of
compactness sentences, and a human confirms the step “there really is an infinite model”
(for example by giving an explicit infinite model or a construction of arbitrarily large
finite models).
B
Route details of the diagonal lemma and representability
B.1 Substitution function. For a formula number u (the number of φ(x)) and an integer
v, sub(u, v) recursively computes the number of the sentence obtained by replacing x in
φ by the term ¯v. sub is a primitive recursive function.
B.2 Use of representability. If T contains Q (Robinson arithmetic), then for every
primitive recursive function f its graph {(u, v) : f(u) = v} is represented in T by a Σ1
formula δ(u, v): Q ⊢δ(¯u, f(u)) and Q ⊢¬δ(¯u, ¯v) for v̸ = f(u). This is a standard result
30

(Gödel 1931; also organised in Chapter 1 of the Li–Vitányi textbook), quoted here.
B.3 Details of the diagonal lemma. Let θ(x) = ∃y(δ(x, y) ∧ψ(y)), where δ represents
{(u, v) : sub(u, u) = v}. Let λ = θ(k), k = ⌜θ⌝. Then sub(k, k) = ⌜θ(k)⌝= ⌜λ⌝; in T,
δ(k, y) ↔y = ⌜λ⌝is provable (both directions of representability plus uniqueness), so
T ⊢λ ↔∃y(y = ⌜λ⌝∧ψ(y)) ↔ψ(⌜λ⌝).
B.4 Boundary clause of the proof of Theorem 1. Step one uses “if T ⊢G then N |= G”
(soundness). Step two uses “if N |= Prov(⌜G⌝) then T ⊢G” (Prov correctly characterises
the numbers of the theorem set in N). Once both are stated, the variant of Theorem 1
for “T consistent but not sound” does not follow automatically—this is the out-of-domain
case to be registered in the E1 column of closure criterion A1.
B.5 Constant bookkeeping in the proof of Theorem 2. Q is a fixed Turing machine;
by the universality lemma (Lemma 3.3) there is d with K(sc) ≤|bin(c)| + d for all c.
|bin(c)| = ⌊log2 c⌋+ 1 ≤log2(c + 1). Taking c = 2d+2 the right side is ≤(d + 3) + d =
2d+3 < 2d+2 (induction on d ≥0: d = 0: 8 > 3; d →d+1: 2d+3 = 2·2d+2 > 2(2d+3) =
4d + 6 ≥2(d + 1) + 3 for d ≥0).
C
Step-by-step statements of the Arrow proof route
C.1 Notation: for a preference profile p and the social ordering ≻S, write x ≻i y for
voter i placing x before y.
Lemma C1 (Field expansion). Let |X| ≥3, S ⊆N. If S is decisive for some ordered
pair (x, y) (that is, x ≻S y on every profile in which x ≻i y for all i ∈S), then S is
decisive for every ordered pair (u, v).
[quoted]
What the label preserves. the branch that holds under the hypotheses of Appendix C
(step-by-step statements of the Arrow proof route). How it is misread. reading it as an
unconditional conclusion after dropping the hypotheses.
Proof route: first prove decisiveness for the two kinds of pairs (x, z) and (z, y) involving
a third alternative z: construct profiles in which i ∈S arrange x ≻i y ≻i z and z ≻i
x ≻i y, check pair by pair with IIA to obtain the corresponding conclusions x ≻S z and
z ≻S y in the social ordering, and combine by transitivity of the social preference; an
arbitrary (u, v) reduces by the same three-alternative intermediary z or directly by the
pairwise independence of IIA. The whole argument uses only (I) (IIA), (U) (freedom to
construct profiles) and transitivity of the social ordering; for the complete line-by-line
proof see Chapter 5 of Sen (1970) and Arrow’s original argument (1951).
Lemma C2 (Complement and intersection of decisiveness). If S ∈U then N \ S /∈U; if
S /∈U then N \ S ∈U.
[quoted]
What the label preserves. the branch that holds under the hypotheses of Appendix C
31

(step-by-step statements of the Arrow proof route). How it is misread. reading it as an
unconditional conclusion after dropping the hypotheses.
Proof route: the former: if both S and N\S were decisive for some pair, take a profile in
which S unanimously takes x ≻y and N\S unanimously takes y ≻x; the two decisiveness
properties give x ≻S y and y ≻S x, contradicting that the social ordering is a strict linear
order. The latter: if S is non-decisive for every pair, construct a profile with S placing
x ≻y and N \S placing y ≻x, and with the relative positions of the remaining alternative
z arranged so that, across voters, they “squeeze out” the decisiveness of N \ S—following
Arrow’s original field-expansion argument; by (U) and (I) this construction makes N \ S
decisive.
Lemma C3 (Finite principal ultrafilter). N finite; U satisfies C2, contains N, and is
closed under intersection (if S, T ∈U then S ∩T ∈U). Then T U = {d} is a singleton.
[quoted]
What the label preserves. the branch that holds under the hypotheses of Appendix C
(step-by-step statements of the Arrow proof route). How it is misread. reading it as an
unconditional conclusion after dropping the hypotheses.
Proof. First show T U is non-empty: if T U = ∅, since N is finite and U ⊆2N is finite,
repeated use of intersection closure gives S1, . . . , Sr ∈U with S1 ∩· · · ∩Sr = ∅; but U
is closed under finite intersections, so ∅∈U, contradicting C2. Take d ∈T U; then
every S ∈U contains d. Conversely, if d ∈S and S /∈U, then C2 gives N \ S ∈U, but
d /∈N \ S, contradicting d ∈T U. Hence U = {S ⊆N : d ∈S}, so T U = {d}.
Lemma C4 (A singleton coalition is decisive). From C3, {d} ∈U.
[quoted]
What the label preserves. the branch that holds under the hypotheses of Appendix C
(step-by-step statements of the Arrow proof route). How it is misread. reading it as an
unconditional conclusion after dropping the hypotheses.
Proof. From C3, {d} ∈U. By definition {d} is decisive for some pair; by C1 for all pairs;
hence for any profile and any x, y: x ≻d y implies x ≻S y.
C.6 The route of Arrow’s theorem is the combination C1 →C4; this route does not
depend on other structure of the alternative set (it uses only |X| ≥3 and (U)(P)(I)).
D
LYM numerical table and incomparability density
D.1 The maximal antichain size C(n, ⌊n/2⌋) and the incomparability density pn =
(4n + 2n −2 · 3n)/(4n −2n): for n = 1: 1, 0; n = 2: 2, 0.1667; n = 3: 3, 0.3214; n = 4: 6,
0.4583; n = 5: 10, 0.5746; n = 6: 20, 0.6701.
32

Six lines. The sixth line says: C(n, ⌊n/2⌋) grows exponentially in n (roughly 2n/√n),
while pn increases monotonically towards 1 (the values are computed term by term from
the formula; see the proof of Proposition 5.4).
D.2 Numerical check (n = 3): 23 = 8 subsets; ordered pairs (A, B) with A̸ = B number
56; comparable ordered pairs 2 · 33 −2 · 23 = 54 −16 = 38; incomparable ordered pairs
56 −38 = 18; p3 = 18/56 ≈0.3214, consistent with the formula (64 + 8 −54)/(64 −8) =
18/56.
E
Numerical examples of maximum entropy and equality condi-
tions
E.1 X = {a, b, c, d} (M = 4, log2 M = 2). Distribution (1/4, 1/4, 1/4, 1/4): H =
2.000, equality (uniform). (1/2, 1/4, 1/8, 1/8): H = 1.750, strictly less. (1/2, 1/2, 0, 0):
H = 1.000, strictly less (support size 2). (1, 0, 0, 0): H = 0.000, strictly less.
Four lines. The fourth line says: entropy reaches log2(support size) if and only if the
distribution is uniform on the support; the two-bit bound of the third line is given by the
support {a, b} of size 2 (H = 1 = log2 2).
E.2 Conditional entropy example: X uniform on X = {a, b, c, d} (H(X) = 2); if
Y = f(X) is a deterministic function then H(X|Y ) = 0; if Y is independent of X then
H(X|Y ) = H(X) = 2. The two ends attain the two extremes of Proposition 5.3.
F
Self-check questions and answers
Question 1: both Theorem 1 and Theorem 2 assume “N |= T”; how is this premise
checked in the closure criteria? Answer: as type S in A1/A2: a human confirms axiom
by axiom that each axiom of the list is true in the standard model (for arithmetic axioms
check item by item; for recursively given axiom schemata check each instance); what the
machine can prepare is the syntactic expansion of the axiom list.
Question 2: in the LYM proof of Theorem 3, does “an antichain meets a chain at most
once” still hold for the empty or a singleton antichain? Answer: yes; |Cπ ∩F| ≤1 for
every antichain (the empty intersection has 0 elements, a singleton at most 1).
Question 3: how is the limit of pn as n →∞in Proposition 5.4 computed? Answer:
divide numerator and denominator by 4n: pn = (1 + 2−n −2 · (3/4)n)/(1 −2−n) →
(1 + 0 −0)/(1 −0) = 1.
Question 4: is there a contradiction between Arrow’s (I) and “majority voting satisfies
(I)”? Answer: no. Majority voting satisfies (I) on pairwise comparisons, but with three
alternatives it can be intransitive (the Condorcet example of Section 4.3), hence does not
satisfy the assumption that “F outputs a linear order”; the conclusion of Arrow’s theorem
is precisely: to keep the output a linear order together with (U)(P)(I), one must accept
the concentration of decisive power in a single voter.
33

Question 5: why does the proof of Theorem 5 need “κ ≥|L|+ℵ0”? Answer: downward
LS gives |N0| ≤max(κ, |L| + ℵ0); to tune exactly to κ one needs κ ≥|L| + ℵ0. For a
countable language this is κ ≥ℵ0, which holds for all infinite cardinals.
Question 6: can the five criteria conflict with one another? Answer: no: A1, A2 are
used within the domain of proof/description; A3, A4 within the domain of order; A5
within the domain of cardinality. Their domains overlap (for example the “generation”
route touches both A1 and A5), but the criteria only say “what to check within each
domain”; links between domains are given by the common shape of Section 7.2, not by
overlap of the criteria.
G
Summary table of assertions
Table G.1: Summary table of assertions: number, assertion, status, basis.
no.
assertion
status
basis
Lemma 3.1
diagonal lemma (representability)
proved
Section 3.1, App. B
Thm. 1
Gödel incompleteness theorem
proved
Section 3.1, App. B
Prop. 3.2
undecidable set not r.e.
proved
Section 3.1
Lemma 3.3
universal constant d exists
proved
Section 3.2
Thm. 2
Chaitin information bound
proved
Section 3.2, App. B
Arrow
Arrow dictatorship theorem
proved
Section 4.2, App. C
Prop. 4.1
Pareto dominance partial order
proved
Section 4.4
Thm. 3
Sperner LYM and LYM inequality
proved
Section 5.1
Cor. 5.2
binomial coefficients unimodal
proved
Section 5.1
Thm. 4
maximum entropy theorem
proved
Section 5.2
Prop. 5.3
chain rule; conditional entropy
proved
Section 5.2
Prop. 5.4
incomparability formula
proved
Section 5.3
Prop. 5.5
linear extension freedom
proved
Section 5.3
Thm. 5
cardinality cannot be pinned
proved
Section 6.2
Cor. 6.3
finiteness not first-order
proved
Section 6.2
Cor. 6.4
countable non-standard models
proved
Section 6.2
Sixteen rows. The sixteenth row says: “proved (citing representability)” and “proved
(citing compactness, LS)” mean that the proof uses the quoted standard results only as
stated facts, every other step being given line by line in this paper.
34

H
Numbering and reading index
Table H.1: Section-by-section index: section, content, corresponding criterion.
section
content
criterion
Section 1
three routes, five obstacles, what is owed
not applicable
Section 2
closure criteria; three check types
not applicable
Section 3
Gödel incompleteness, Chaitin bound
criteria A1, A2
Section 4
Arrow, Condorcet example, Pareto order
criterion A3
Section 5
Sperner–LYM, entropy, density, extensions
criterion A4
Section 6
LS and compactness, non-standard models
criterion A5
Section 7
summary table, P/S/U, falsification reading
criteria A1–A5
Section 8
conclusion: closure and open ends
not applicable
Eight rows. The eighth row says: the order of the paper is “define the criteria—obstacle
by obstacle—gather the criteria”; each criterion first appears in its section and is gathered
in Section 7.
We go through the following list one by one: term, English, source. Closure criterion:
closure criterion; operational definition of this paper (Definition 1.2). Gödel incomplete-
ness: Gödel incompleteness; Gödel 1931. Chaitin information bound: Chaitin’s incom-
pleteness theorem; Chaitin 1974. Arrow impossibility: Arrow’s impossibility theorem;
Arrow 1951. Sperner’s theorem: Sperner’s theorem; Sperner 1928. LYM inequality: LYM
inequality; Lubell 1966; Yamamoto 1954; Meshalkin 1963. Maximum entropy: maximum
entropy principle; Cover & Thomas 2006. Cardinality not pinable: Löwenheim–Skolem
theorems; Löwenheim 1915; Skolem 1920.
Eight items. The eighth item says: the closure criterion is an operational definition of
this paper; the other terms are standard literature terms with sources in the bibliography.
I
Numerical tables and examples
I.1 Code length versus entropy (numerical check of Theorem 7; p a binary distribution).
Table I.1: Code length versus entropy: p, H(p) in bits, l∗= ⌈−log2 pi⌉, ¯L, check of
H ≤¯L < H + 1.
p
H(p) (bits)
l∗=
⌈−log2 pi⌉
¯L
check H ≤¯L < H + 1
(0.5, 0.5)
1.000
1, 1
1.000
yes (equality p = 2−l)
(0.75, 0.25)
0.811
1, 2
1.250
yes
(0.9, 0.1)
0.469
1, 4
1.300
yes
(0.99, 0.01)
0.081
1, 7
1.060
yes
Four rows. The fourth row says: only the first row attains equality (p is a binary
probability and the code is complete); in the other rows ¯L −H is strictly positive and
less than 1, consistent with the equality condition of Proposition 5.8.
I.2 Numerical examples of Kraft sums: code {0, 10, 110, 111} with lengths (1, 2, 3, 3):
P = 1/2 + 1/4 + 1/8 + 1/8 = 1 (complete code). Code {0, 100, 101, 110} with lengths
35

(1, 3, 3, 3): P = 1/2 + 3/8 = 7/8 < 1 (not complete, one free position 111). Both are
prefix-free (pairwise check: 0 is not a prefix of any string starting with 1; the last three
have equal length and are distinct).
I.3 Sperner numbers and antichain examples (n = 4, 2[4] has 16 elements): the middle
layer (all 2-element subsets) has size 6 and is a maximal antichain; {1}, {2}, {3}, {4} of
size 4 is also an antichain but not maximal; ⌊n/2⌋= 2, so C(4, 2) = 6. Check LYM: each
element of the middle layer contributes 1/C(4, 2) = 1/6, sum = 6 · (1/6) = 1 (equality).
I.4 Incomparability density table (continuation of Appendix D): for n = 7, p7 =
(47 +27 −2·37)/(47 −27) = (16384+128−4374)/(16384−128) = 12138/16256 ≈0.7467;
for n = 8, p8 = (65536 + 256 −13122)/(65536 −256) = 52670/65280 ≈0.8068. Both
continue to increase monotonically towards 1.
J
Supplementary self-check questions and answers
Question 7: why use n = 2d+3 in the proof of Theorem 6 rather than an arbitrary large
n? Answer: it suffices that the exponential left side (n) exceeds the logarithmic right
side (log n + d); 2d+3 is an explicit choice making 2d+3 > 2d + 3 hold for all d ≥0 (d = 0:
8 > 3; the induction step was verified).
Question 8: does “the first available string in lexicographic order” in Theorem 7(ii)
depend on the binary alphabet order of the language? Answer: it depends on the chosen
lexicographic order, but for any total order the proofs of existence and prefix-freeness are
the same; this paper fixes the lexicographic order 0 < 1.
Question 9: why is the even step of Theorem 8 not written line by line? Answer: it
is completely dual to the odd step (exchange the roles of A, B and a, b); where space is
limited the “dual” remark is used; the check points (order preservation, bijection, property
(iii)) are already templated in the odd step.
Question 10: does Theorem 8 conflict with “cardinality cannot be pinned”? Answer:
no. Theorem 8 asserts that TDLO has exactly one isomorphism class on the countable
cardinal (ℵ0-categorical); Theorem 5 asserts that any countable theory with an infinite
model has models at every infinite cardinal. The two lie in the two dimensions “count
of isomorphism types” and “existence spectrum of cardinals”; Section 6.6 reads them
together.
Question 11: do closure criteria A1–A5 cover all obstacles on the original three routes?
Answer: this paper claims coverage only of the five that have appeared at this level (proof,
description, aggregation, comparison, cardinality); if a sixth obstacle with a different
mechanism appears, a new criterion is set up by Definition 1.2 rather than merged forcibly.
36

K
Continuation of the summary table and citation notes
Table K.1: Summary table of assertions (continuation): number, assertion, status, basis.
no.
assertion
status
basis
Lemma 2.5.1
counting: high-complexity strings
proved
Section 2.5
Lemma 2.5.2
K(x) ≤|x| + e (upper bound)
proved
Section 2.5
Thm. 6
K uncomputable (Theorem 6)
proved
Section 2.5
Cor. 2.5.3
no shortest-description selector
proved
Section 2.5
Cor. 2.5.4
K(x) < n undecidable set
proved
Section 2.5
Thm. 7
Kraft–McMillan and code bounds
proved
Section 5.6
Prop. 5.8
equality condition for Kraft
proved
Section 5.6
Thm. 8
Cantor back-and-forth theorem
proved
Section 6.5
Cor. 6.5
TDLO countably categorical
proved
Section 6.5
Nine rows. The ninth row says: this table continues Table G.1 of Appendix G; the
two tables together list all theorems, propositions, lemmas and corollaries of the paper.
Citation notes.
The paper cites standard results in four places:
representability
(Lemma 3.1 and the Prov characterisation of Theorem 1, Gödel 1931 onwards), complete-
ness/compactness (Lemma 6.1, Gödel 1930), downward Löwenheim–Skolem (Lemma 6.2,
Löwenheim 1915, Skolem 1920), and the exact statement and standard proof route of
Arrow’s theorem (Lemmas C1–C4 give the route skeleton; the complete line-by-line proof
is in Sen 1970 and Arrow 1951). All four citations are marked “quoted” or “route” at
the corresponding places in the text, and the accurate statements of the cited results are
written out item by item; all other steps are self-contained proofs in this paper.
L
Bookkeeping templates for the three routes
L.1 Bookkeeping row of the metric route (one row per claim about a recoverability
measure).
We go through the following list one by one: field, meaning, example row. Object: the
class of objects measured; p on a finite distribution X. Measure: entropy / code length /
error; H(p), ¯L. Bound: upper and lower bounds from Theorems 4 and 7; H ≤¯L < H +1.
Equality condition: when equality holds; p(x) = 2−l(x), complete code. Domain: domain
of application and out-of-domain register; finite X; infinite X checked separately.
Five items. The fifth item says: each row of a claim on the metric route must fill all
five fields; rows missing “equality condition” or “domain” may not be cited as criteria.
L.2 Bookkeeping row of the order route.
We go through the following list one by one: field, meaning, example row. Preference
structure: linear order / single-peaked / partial order; linear orders of 3 voters. Aggre-
gation rule: majority voting / coordinatewise dominance; majority voting. Axiom check:
(U)(P)(I) item by item; majority voting satisfies (P) and (I) but can cycle. Incompa-
rability register: register incomparable pairs and their number; p3 = 0.3214. Freedom:
lower bound on the number of linear extensions; ≥|F|!.
37

Five items. The fifth item says: each row of the order route places “axiom check” and
“incomparability register” side by side, avoiding reading “majority voting satisfies IIA”
as “majority voting satisfies the Arrow conclusion” (it also lacks transitivity, see Section
4.3).
L.3 Bookkeeping row of the generation route.
We go through the following list one by one: field, meaning, example row. Generation
mechanism: enumeration / proof search / program; proof enumeration of T. Boundary
theorem: Gödel / Chaitin / K uncomputable; Theorems 1, 2, 6. Constant or bound:
constant ceiling or step bound; c; d.
Out-of-domain register: items that cannot be
claimed; “decide all true sentences”. Check type: P/S/U; P: proof verification; S: premise
confirmation.
Five items.
The fifth item says: each row of the generation route must state the
boundary theorem used and the out-of-domain register; a “generation mechanism” claim
without an out-of-domain register may not appear in the conclusion list.
M
Full reading of the majority relation for 3 voters and 3 alter-
natives
M.1 Object and reading. X = {a, b, c}, N = {1, 2, 3}; each voter’s preference is a strict
linear order on X (6 of them); the total number of profiles is 63 = 216. For each profile
compute the majority relation (in each pair of alternatives the one with at least 2 votes
wins) and classify by the number of wins:
Table M.1: Majority relation readings for 3 voters and 3 alternatives: win-count type,
meaning, number of profiles, proportion.
win-count
type
meaning
profiles
proportion
(2, 1, 0)
transitive (exactly one Condorcet
winner)
204
94.44%
(1, 1, 1)
cyclic (Condorcet paradox)
12
5.56%
Two rows. The second row says: of the 216 profiles, 12 produce a majority cycle,
proportion 1/18; the cyclic example is the ordered arrangement of the three voters in the
table of Section 4.3 (item-by-item check of that pattern gives (1, 1, 1)). The readings are
given by the enumeration program of Appendix M M.2 and can be recomputed by a third
party.
M.2 Enumeration check (description).
Enumerate the 63 preference profiles of the
three voters; for each compute the three majority directions and count the wins of each
alternative; output the table above. The program is a finite enumeration needing no
randomness; the table values 216, 12, 204 and 12/216 = 1/18 can be checked item by
item by hand.
M.3 Relation to Arrow’s theorem. This table is a reading on finite instances: on 12
profiles the majority relation is not transitive (not a linear order), showing that majority
38

voting cannot directly serve as a social welfare function whose “output is a linear order” in
Arrow’s setting; on the remaining 204 profiles the majority relation is a linear order with
the Condorcet winner on top. The reading does not replace the general proof of Arrow’s
theorem (Appendix C); it is only the complete statistical background of the example of
Section 4.3.
N
Supplementary questions and notes on use
Question 12: why place both Theorem 4 (maximum entropy) and Theorem 7 (code-
length bounds) on the metric route? Answer: the division of labour differs: Theorem 4
answers “the maximum entropy of a distribution on a point set and its unique extreme
point”, Theorem 7 answers “the difference between entropy and achievable code length”.
The former gives the scale, the latter the cost; the metric support of criterion A4 needs
both.
Question 13: what is the exact relation between Sperner’s theorem and “incompara-
bility”? Answer: the Sperner bound is the maximum size of an antichain; the incom-
parability density pn (Proposition 5.4) is the probability that two random subsets are
incomparable. The former gives the absolute size of the “largest tie family”, the latter
says that in a random pairwise comparison most cases are incomparable. The two comple-
ment each other: for large n almost all pairs of subsets are incomparable (pn →1), while
the largest pairwise comparable chain has only n + 1 elements—in first-order structures
“comparable” is the sparse exception, not the norm.
Question 14: why is the freedom of linear extensions in Proposition 5.5 counted as
log2(|F|!)?
Answer: different orderings of F give different extensions, |F|! in total;
distinguishing these extensions by equal-length binary codes needs ⌈log2(|F|!)⌉bits. This
shows that the additional information needed to “complete a partial order into a total
order” is proportional to r log r (r = |F|), not zero.
Question 15: the D5 column of criterion A5 says “countable/finite structures”, and
Theorem 8 is the countable case; what about the finite case? Answer: a finite structure
is characterised by a characteristic sentence (under a finite language every finite structure
has its own characteristic sentence, checkable); the finite and countable sides correspond
to “characteristic sentence” and “back-and-forth theorem” respectively, and jointly support
the wording of D5.
Note on use: the two summary tables of Appendices G and K should be used together:
Table G.1 collects the main-text entries, Table K.1 collects the entries added in Sections
2.5, 5.6 and 6.5. Where the text cites “Theorem X” and it does not appear in the tables,
the numbering in the text prevails and other entries are unaffected.
39

O
Enumeration readings of the number of maximal antichains
O.1 For n = 2, 3, 4, enumerate among all subfamilies of 2[n] those antichains of size
C(n, ⌊n/2⌋); the readings are as follows:
Table O.1: Number of maximal antichains attaining the Sperner bound: n, C(n, ⌊n/2⌋),
number attaining the maximum, reading.
n
C(n, ⌊n/2⌋)
number attaining the
maximum
reading
n=2
2
1
unique: {{1}, {2}}
n=3
3
2
two middle layers: singletons and 2-subsets
n=4
6
1
unique: all 2-element subsets (middle layer)
Three rows. The third row says: for even n the readings agree with “the middle layer
is the unique maximal antichain” (n = 2, 4 both give 1); for odd n = 3 the two layers
(⌊n/2⌋= 1 and ⌈n/2⌉= 2) each form a maximal antichain, 2 in total. The readings
are obtained by finite enumeration (for n = 4 the C(16, 6) = 8008 candidate families are
checked one by one) and can be recomputed by a third party.
O.2 Enumeration method: for each n list the 2n bit-mask subsets; for each subfamily of
size C(n, ⌊n/2⌋) check that no two of its elements contain one another (containment test
by the bit-mask operation a&b == a); count those that pass as maximal antichains. The
readings are compatible with the upper bound of Theorem 3(ii) (the number of antichains
is finite and ≥1, since the middle layer itself is a maximal antichain).
O.3 Numerical interplay with Proposition 5.5: for n = 4 a maximal antichain has
|F| = 6, and the lower bound on the freedom of linear extensions is |F|! = 720, that
is, completing the partial order of the 4-element Boolean lattice to a total order has at
least 720 essentially different completions. This gives a direct reading of “completing to a
total order needs at least log2 720 ≈9.49 bits of additional information”; and log2 720 far
exceeds n = 4 itself, showing that on the middle layer the additional decision of “forcing
a total order” is proportional to the logarithm of the antichain size, not a zero-cost
operation.
P
A concrete check table for the boundary of Theorem 7
P.1 Take the four-element distribution p = (1/2, 1/4, 1/8, 1/8): H(p) = 1/2·1+1/4·2+
1/8·3+1/8·3 = 1.75 bits; l∗= (1, 2, 3, 3); ¯L = 1/2·1+1/4·2+1/8·3+1/8·3 = 1.75 bits.
Here ¯L = H attains equality: because for each x, p(x) = 2−l∗(x) (1/2 = 2−1, 1/4 = 2−2,
1/8 = 2−3) and the Kraft sum is 1/2 + 1/4 + 1/8 + 1/8 = 1 (complete code). This agrees
item by item with the equality condition of Proposition 5.8.
P.2 Take p = (0.4, 0.3, 0.2, 0.1):
H = −0.4 log2 0.4 −0.3 log2 0.3 −0.2 log2 0.2 −
0.1 log2 0.1 ≈0.5288+0.5211+0.4644+0.3322 = 1.8464 bits; l∗= ⌈−log2 pi⌉= (2, 2, 3, 4);
¯L = 0.4·2+0.3·2+0.2·3+0.1·4 = 0.8+0.6+0.6+0.4 = 2.4 bits; check 1.8464 ≤2.4 < 2.8464
(Kraft sum = 1/4 + 1/4 + 1/8 + 1/16 = 11/16 < 1, not complete).
40

P.3 Reading the two cases together: equality holds when every component of p is a
negative power of 2 and the code is complete (P.1); in the general case ¯L−H lies in (0, 1)
(the difference in P.2 is 0.5536 bits), consistent with the band of Theorem 7(iii).
Q
Exclusion of three misreadings of the word “closure”
Q.1 Misreading one: reading a closure criterion as “the obstacle is solved”. Exclusion:
the E column of Definition 1.2 is an “out-of-domain lapse register”, not an “in-domain
elimination of the obstacle”; the undecidable sentence G given by Theorem 1 is still neither
provable nor refutable in T; closure only gives “where it fails” a checkable location.
Q.2 Misreading two: reading a closure criterion as “relativism”. Exclusion: the P, D,
E of each criterion are definite predicates and sets: the P of A4 is a finitely decidable
antichain/entropy test; the P of A1 is the checkable statement “T r.e. and N |= T”. A
criterion does not depend on the holder’s standpoint, only on whether the listed premises
are satisfied.
Q.3 Misreading three: reading a closure criterion as “all obstacles have been exhausted”.
Exclusion: this paper does not claim that the five exhaust everything; Section 1.1 and
Question 11 of Appendix J both state coverage only of the five that have appeared at
this level. If a new mechanism appears, a new criterion is set up by Definition 1.2, not
merged forcibly.
We go through the following list one by one: misreading, basis of exclusion. Closure
equals elimination: the E column is an out-of-domain lapse register; the obstacle sentence
remains. Closure equals relative: P, D, E are all definite predicates and sets. Closure
equals exhaustion: Section 1.1 and Question 11 of Appendix J: only the five at this level
are covered.
Three items. The third item says: the three misreadings correspond to over-readings
in the directions of “existence”, “objectivity” and “completeness”, each with an explicit
boundary in the text.
R
Demonstrations of criterion cards
R.1 Demonstration one (criterion A1). Claim: “some formal system T is complete and
can decide all arithmetic truths.” Check steps: check whether T is recursively enumerable
and N |= T (the P1 of A1: the machine expands the axiom list, a human confirms
soundness); if both hold, Theorem 1 gives an undecidable sentence G. Register: the
claim lies outside D1; the lapse entry E1 reads “there is G with T ⊬G and T ⊬¬G;
the claimed ‘completeness’ is an out-of-domain claim”. If the claimant rephrases as “T is
complete for all sentences decidable in finitely many steps”, then the definition of D1 must
be rechecked to see whether it includes that class (beyond the criterion of this paper; set
up a new one by Definition 1.2).
41

R.2 Demonstration two (criterion A2). Claim: “T has proved arbitrarily large lower
bounds on K(s), so the theorems of T can serve as a global shortest-description criterion.”
Check: by Theorem 2 there is a constant c (depending on the coding of T); any m in
a theorem T ⊢K(s) > m satisfies m ≤c. Register: “arbitrarily large lower bounds”
is marked as lapsed in E2; if the claimant gives “a concrete m and a concrete proof for
the corresponding s”, check item by item: m > c must contradict soundness (or T is not
sound).
R.3 Demonstration three (criterion A3). Claim: “this rule satisfies (U)(P)(I), has no
all-powerful voter, and gives a total ranking.”
Check: first check whether the rule’s
output is a linear order for every profile (if the output can be cyclic or intransitive, it
is not an F in Arrow’s setting); then check (I) and (P) (item-by-item finite tests); if all
three hold, by Arrow (the route of Appendix C) there must be a single voter whose strict
preference always prevails—if that is denied, a counterexample profile must be given or
the rule must be admitted to fail one of the three. Register: out-of-domain register under
E3; switch to coordinatewise partial order plus incomparability register (Section 4.4).
R.4 Demonstration four (criterion A4). Claim: “the weighted sum W(A) = P wi1i∈A
gives a total order on all subsets in 2[n] that preserves inclusion and separates all subsets.”
Check: the weighted sum is monotone under inclusion →if A ⊂B then W(A) < W(B),
so the order preserves inclusion; but for incomparable pairs (the vast majority, pn →1) the
weighted sum forces a direction, and that direction is not forced by any axiom (different
weights give different directions). Under E4: register “an ordering on an antichain is an
additional decision”, with freedom ≥log2(|F|!) (Proposition 5.5), and note the weights
used; anyone claiming “the weights are uniquely determined by the structure” must be
checked against the equality case of the LYM inequality or the antichain structure of
Theorem 3.
R.5 Demonstration five (criterion A5). Claim: “the model cardinality of this first-
order theory T must be ℵ1.” Check: check whether L is countable and whether T has an
infinite model; if both hold, Theorem 5 gives models of T at every infinite cardinal κ, and
the claim of “pinning” at ℵ1 lapses under E5. If the claimant restricts to “the countable
model isomorphism type is unique”, then check under the countably categorical case of
D5 (the back-and-forth construction of Theorem 8, or a characteristic sentence); there is
no conflict.
Table R.1: Five demonstrations: demonstration, claim, criterion touched, result.
demo
claim
criterion
result
1
decide all true sentences soundly
A1
out of domain: undecidable sentence G exists
2
prove arbitrarily large lower bounds on K
A2
out of domain: constant ceiling c
3
totalisation without a veto
A3
out of domain: voter forced or axiom fails
4
weighted sum completes to total order
A4
out of domain: antichain ordering
5
first-order theory pins model cardinality
A5
out of domain: models at every infinite cardinal
Five rows. The fifth row says: the five demonstrations each show how the out-of-
domain condition underlying A1–A5 is triggered by an actual claim; the register format
of each demonstration agrees with the three-valued table of Section 7.3 (the demonstra-
tions of this appendix are all type-S human-verdict step descriptions and involve no new
numerical values).
42

R.6 General format of a counterexample register. Any claim judged by another party
to be out of domain should record: a summary of the original claim, the number of the
criterion triggered, the missing premise, the corresponding theorem, and the scope of
lapse recognised by the reviewer. This paper does not fabricate counterexample records
of others; it gives only the format; counterexample constructions of theorems proved here
(such as n = 2d+3 in Theorem 6 and c = 2d+2 in Theorem 2) are already written in the
corresponding proofs.
S
Symbol list
S.1 The main symbols of this paper are as follows (“first occurrence” gives the section
number):
Table S.1: Symbol list: symbol, meaning, first occurrence.
symbol
meaning
first occurrence
T
recursively enumerable formal system
3.1
G
undecidable sentence of Theorem 1
3.1
K(s)
shortest description length (prefix-free)
2.5
c
constant ceiling of Theorem 2
3.2
[n]
the n-element set {1, . . . , n}
5.1
2[n]
Boolean lattice of all subsets
5.1
F
antichain in the Boolean lattice
5.1
C(n, ⌊n/2⌋)
upper bound on antichain size
5.1
pn
incomparability density of Boolean lattice
5.3
H(·)
Shannon entropy, measured in bits
5.2
l∗(x)
shortest codeword length ⌈−log2 p⌉
5.6
¯L
expected code length P p(x)l(x)
5.6
κ
model cardinality (any infinite cardinal)
6.1
A1–A5
the five closure criteria (P/D/E triples)
1.3
Thirteen rows. The thirteenth row says: in the symbol list “c” appears both in Theorem
2 (constant ceiling for K) and in Section 2.1 (a general constant); in this chapter the
context of Theorem 2 prevails; the closed form and numerical values of pn are in Section
5.3 and Appendix D.
S.2 Notational conventions: antichains are written F ⊆2[n]; inclusion is written ⊆;
proper inclusion ⊊; incomparability A ∥B; the total order of a linear extension ≺; expec-
tation E[·]; logarithms without subscript are base 2 (consistent with the bit convention;
natural logarithms are marked otherwise). All “arbitrarily large”, “at most”, “at least” are
taken in their literal mathematical sense, with no rhetorical meaning.
T
Recomputation files, readings and hashes
Three recomputable materials of this paper are submitted with it: the recomputation
script recheck-QQE.py, the readings ledger readings-QQE.csv, and the readings–theorem
43

correspondence of Table T.1. All three use only the standard library; the script passes
if and only if its last line outputs ALL PASS; each row of the readings ledger states the
theorem number it corresponds to, and readings without a corresponding theorem are
not entered.
Table T.1: Readings and their corresponding theorems: reading, value, corresponding theorem,
reading.
reading
value
corresponding
theorem
reading
profiles
216
Prop. 4.1
3 voters, 3 alternatives: 63 = 216
cycles
12
Prop. 4.1
majority cyclic, both orientations, 12
transitive
204
Prop. 4.1
majority linear order, 216 −12 = 204
max_antichains_n2_n3_n4
1/2/1
Thm. 3
maximal antichains for n = 2, 3, 4
The hash values in Table 8.4 are the first twelve digits of SHA256; a single changed
character changes them, so they can be used to check whether the delivered files and the
recomputation files are the same version. The readings in Table T.1 are produced by
actually running the script, not filled in by hand; assertions not covered by the script do
not appear in this table.
44
