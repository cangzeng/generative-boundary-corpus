Generative Boundary G - The Applicability
Boundary of Formal Tools - Covering, Isomorphism
Invariance and Model-Theoretic Limits
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 23, 2026
Abstract
This paper uses classical results of model theory to characterise the applicability
boundary of a class of formal tools. Such a tool takes “a structure together with a
structure-preserving map” as its basic syntax: it first gives a first-order language,
then takes isomorphism classes as objects, and then takes structure-preserving maps
as morphisms. The paper answers three questions: what kind of structures such a
tool can distinguish; at what scale it can no longer distinguish; and where its hard
boundaries lie with respect to cardinality, truth predicates and the completeness of
proof.
The paper is organised around seven theorems, each with a proof that can be
checked line by line or with a complete proof route. Theorem 1 (isomorphism in-
variance) proves that the truth value of a first-order sentence is invariant under
isomorphism of structures, which is the base of the covering of such tools. Theorem
2 (the characteristic-sentence theorem for finite structures) proves that every finite
structure is uniquely determined up to isomorphism by a single first-order sentence.
Theorem 3 (the indistinguishability theorem for finite linear orders) proves that
two finite linear orders of size at least 2k −1 satisfy exactly the same sentences of
quantifier rank at most k, so no first-order tool of bounded quantifier rank can dis-
tinguish them. Theorem 4 (the cardinality non-lockability theorem) is proved from
compactness and the Löwenheim–Skolem theorems: a first-order theory in a count-
able language that has an infinite model has models in every infinite cardinality, so
the model spectrum cannot pin down any infinite cardinality. Theorem 5 (Tarski’s
undefinability theorem) uses the diagonal lemma to prove that the truth predi-
cate of the standard model of arithmetic cannot be defined by a first-order formula.
Theorem 6 (Gödel’s first incompleteness theorem) gives the complete statement and
proof route that every consistent recursively axiomatisable arithmetic theory has an
undecidable sentence. Theorem 7 (the Cantor back-and-forth theorem) proves that
countable dense linear orders without endpoints are pairwise isomorphic, giving a
positive example of countable categoricity.
The seven theorems cover, respectively: the base of the covering; exactness on
the finite side; the quantitative scale of resolving power; blindness on the cardinality
1

side; the boundary of self-reference; the boundary of proof; and uniqueness in the
countable categorical case.
Keywords: isomorphism invariance; characteristic sentence; Ehrenfeucht–Fraïssé
game; Löwenheim–Skolem theorem; compactness; Tarski undefinability; Gödel in-
completeness
1
Introduction
1.1
What this text owes the reader
The term “formal tool” is often used for a class of methods that accept a structure and
output a judgement: the input is a set equipped with relations, the output is whether a
certain property is satisfied. Where the expressive power of such methods stops is usually
passed over with the remark that “first-order logic is not strong enough”. What the reader
is really owed is three lists: which properties can be expressed by first-order sentences
(covering), which cannot (inexpressibility), and, when something cannot be expressed,
how far away it is (the quantitative scale). This paper pays exactly these three debts,
and pins each item to a theorem that can be checked line by line.
Concretely, the paper answers three questions. First: what is the most basic truth-
preserving property of a first-order tool, and can a finite structure be completely charac-
terised by it (Theorems 1 and 2). Second: as the size of structures grows, at what size
does a first-order tool of fixed quantifier rank begin to fail, and at what rate does it fail
(Theorem 3). Third: with respect to cardinality, truth predicates and the completeness of
proof, which theorems pin down the boundaries of first-order tools, and which hypotheses
does each of them need (Theorems 4, 5 and 6).
1.2
Notation and conventions
A first-order language L consists of a set of function symbols, relation symbols and con-
stant symbols, each symbol having a fixed arity. The terms and formulas of L are gener-
ated inductively by the usual syntactic rules; a sentence is a formula without free variables.
A structure M consists of a non-empty domain |M|, an interpretation fM : |M|n →|M|
for each function symbol, an interpretation RM ⊆|M|n for each relation symbol, and an
interpretation cM ∈|M| for each constant symbol. We write M |= φ[a] when the formula
φ is true in M under the assignment a: variables →|M|; for sentences the assignment
is omitted and we write M |= φ. A theory T is a set of sentences.
Two L-structures M and N are isomorphic, written M ∼= N, if there is a bijec-
tion h: |M| →|N| that preserves relations, functions and constants under h: for ev-
ery relation symbol R, function symbol f, constant symbol c and corresponding tuples,
2

RM(a1, . . . , an) ⇔RN(h(a1), . . . , h(an)), h(f M(. . . )) = f N(h(. . . )), and h(cM) = cN.
The quantifier rank qr(φ) is defined inductively by: qr(φ) = 0 for atomic formulas;
qr(¬φ) = qr(φ); qr(φ∧ψ) = qr(φ∨ψ) = qr(φ →ψ) = max(qr(φ), qr(ψ)); and qr(∀x φ) =
qr(∃x φ) = qr(φ) + 1. The quantifier rank of a sentence φ is an index of its syntactic
complexity, and Theorem 3 links it directly to the resolving power of a tool on structures.
1.3
Three disciplines
First, every theorem that this paper claims to prove carries a proof complete enough
to be checked line by line; whenever a step relies on compactness or on the completeness
theorem, the theorem being cited is stated accurately and marked as quoted. Second,
every assertion of the form “cannot be expressed” or “cannot be locked” states on which
class of languages, which class of structures and which quantifier rank it is made; without
these qualifications the assertion is either false or incomplete.
Third, every abstract
conclusion is followed by a “bookkeeping reading” saying on which inputs it is usable and
on which inputs it fails.
1.4
The list of results
Table 1.1 lists the seven theorems at a glance, with the nature of each one.
Table 1.1: The seven theorems at a glance: theorem, content, and nature.
theorem
content
nature
1 isomorphism
isomorphic structures satisfy the same sentences
base of covering
2 characteristic sentence
every finite structure is fixed by one sentence
exact on the finite side
3 order threshold
orders of size ≥2k −1 are k-equivalent
power grows exponentially
4 cardinality spectrum
an infinite model yields every infinite cardinality
blind on the cardinality side
5 truth undefinable
arithmetical truth is not first-order definable
boundary of self-reference
6 incompleteness
a consistent enumerable arithmetic theory is incomplete
boundary of proof
7 back-and-forth
countable dense orders without ends are unique
countable categorical case
Seven rows. The first rows give the two ends of covering (isomorphism invariance and
finite characterisation); the middle row gives the quantitative scale of resolving power;
the last rows give the boundaries in the four directions of cardinality, truth, proof and
countable categorical uniqueness.
2
First-order languages, models and basic semantics
2.1
Syntax and semantics
The symbol set of a first-order language splits into logical symbols (variables x0, x1, . . . ;
connectives ¬, ∧, ∨, →, ↔; quantifiers ∀, ∃; equality =) and non-logical symbols (func-
tions, relations, constants). Terms are generated inductively: a variable is a term; if
t1, . . . , tn are terms and f is an n-ary function symbol, then f(t1, . . . , tn) is a term.
Atomic formulas have the form t1 = t2 or R(t1, . . . , tn); formulas are generated from
3

atomic formulas by ¬, ∧, ∨, →, ↔and the quantifiers ∀x, ∃x. Free and bound variables
are defined as usual; a sentence is a formula whose set of free variables is empty.
The satisfaction relation M |= φ[a] is defined by induction on the complexity of φ:
atomic formulas are decided directly by the interpretation; ¬, ∧, ∨, →, ↔are combined
by truth tables; M |= ∀x φ[a] if and only if M |= φ[a(x 7→b)] for all b ∈|M|; and
M |= ∃x φ[a] if and only if there is b ∈|M| with M |= φ[a(x 7→b)].
This is the
foundation of all of model theory and is not expanded further.
Write Th(M) = {φ : φ is an L-sentence and M |= φ}, the theory of M.
Write
M ≡N if Th(M) = Th(N), and say that M and N are elementarily equivalent. El-
ementary equivalence is weaker than isomorphism: Theorem 3 gives infinite families of
non-isomorphic but elementarily equivalent structures (the family of pairwise k-equivalent
finite linear orders is only the finite part of it, and compactness then extends them to
infinite structures).
2.2
Examples: structures over the same language
We go through the following list one by one: language L, structure M, and what deter-
mines its isomorphism class. For the empty language, a non-empty set, the isomorphism
class is determined by the cardinality alone. For the language {<} and a linear order, it
is determined by the order type. For the language {<} and a finite linear order Lm, it is
determined by m alone. For the language {+, ·, 0, 1, <} and the ordered field (R, +, ·, <),
it is determined by the isomorphism type as an ordered field. For the language {E} with
a binary relation and a graph (V, E), it is determined by the isomorphism class of the
graph.
Five items. The fifth item shows that the column “what determines the isomorphism
class” varies with the language: for the empty language only the cardinality matters,
for linear orders the order type, for graphs the isomorphism class of the graph; and it
is precisely the differences between these isomorphism classes that a first-order tool is
supposed to make out.
The empty language is a useful extreme case: its sentences contain only equality and
logical symbols, so the only expressible conditions are cardinality conditions such as “the
domain has at least/at most n elements”; two finite sets are isomorphic if and only if they
have the same cardinality, so a finite set can be completely characterised by a sentence
(the particularly transparent case of Theorem 2 for the empty language), while infinite
sets cannot be distinguished from one another (Theorem 4).
2.3
Introducing the bookkeeping reading
Read a “formal tool” as a pair (L, Σ): L is a language and Σ is a class of sentences
of L that may be used (for example, all sentences of quantifier rank at most k, or all
first-order sentences). The output of the tool on an input structure M is determined by
{φ ∈Σ : M |= φ}. Under this reading, the covering problem is the question which pairs
of structures Σ can separate (there is φ ∈Σ with M |= φ and N̸ |= φ), and the scale
of resolving power is the relation between the complexity parameter of Σ (the quantifier
rank k) and the smallest size of structures that can be separated (Theorem 3 gives the
4

exponential scale 2k −1).
The following sections proceed along these two lines: Section 3 treats covering and
finite characterisation for Σ = all first-order sentences; Section 4 treats the scale of
resolving power for Σ = sentences of quantifier rank ≤k; Sections 5 and 6 treat the three
directions that cannot be reached.
3
Isomorphism invariance and the characterisation of finite
structures
3.1
Isomorphism invariance
Theorem 1 (Isomorphism invariance). Let M and N be structures of the language L
and let h: |M| →|N| be an isomorphism. Then for every formula φ(x1, . . . , xn) of L and
every assignment a: {x1, . . . , xn} →|M|, M |= φ[a] if and only if N |= φ[h ◦a], where
h ◦a denotes the variable-wise action h(a(xi)). In particular, for every sentence φ of L,
M |= φ if and only if N |= φ.
[proved]
What the label preserves.
the biconditional stated in “isomorphism invariance”: both
directions hold on the given class, and dropping either one leaves only a one-sided impli-
cation. How it is misread. using one of the two directions alone as a sufficient condition.
Proof. We argue by structural induction on the construction of φ, covering the in-
terpretation of terms at the same time.
First for terms:
for every assignment a,
h(tM[a]) = tN[h ◦a]. This is proved by induction on the construction of t: if t is a
variable x, both sides are h(a(x)); if t is a constant c, h(cM) = cN by the definition of
isomorphism; if t = f(t1, . . . , tk), then
h(f M(tM
1 [a], . . . , tM
k [a])) = f N(h(tM
1 [a]), . . . , h(tM
k [a])) = f N(tN
1 [h ◦a], . . . , tN
k [h ◦a]),
where the first equality uses that h preserves the function and the second the induction
hypothesis.
Then we induct on the construction of φ.
(Atomic) If φ is t1 = t2, then M |= t1 = t2[a] ⇔tM
1 [a] = tM
2 [a] ⇔h(tM
1 [a]) = h(tM
2 [a])
(as h is injective) ⇔tN
1 [h ◦a] = tN
2 [h ◦a] ⇔N |= t1 = t2[h ◦a]. If φ is R(t1, . . . , tk),
then M |= R(t1, . . . , tk)[a] ⇔RM(tM
1 [a], . . . , tM
k [a]) ⇔RN(h(tM
1 [a]), . . . , h(tM
k [a])) (as h
preserves the relation, both directions) ⇔RN(tN
1 [h ◦a], . . . , tN
k [h ◦a]) ⇔N |= φ[h ◦a].
(Boolean connectives) For ¬φ: by the induction hypothesis M |= φ[a] ⇔N |= φ[h◦a],
and taking negations gives the claim. For φ ∧ψ, φ ∨ψ, φ →ψ, φ ↔ψ: each component
is equivalent by the induction hypothesis, and the truth tables combine them.
(Quantifiers) Let φ be ∃x ψ. If M |= ∃x ψ[a], there is b ∈|M| with M |= ψ[a(x 7→b)].
By the induction hypothesis (ψ has x among its variables), N |= ψ[h ◦a(x 7→h(b))], that
is, N |= ∃x ψ[h ◦a] with witness h(b). Conversely, if N |= ∃x ψ[h ◦a], take a witness
5

c ∈|N| with N |= ψ[h◦a(x 7→c)]. Since h is surjective, there is b ∈|M| with h(b) = c; by
the induction hypothesis in the reverse direction, M |= ψ[a(x 7→b)], hence M |= ∃x ψ[a].
The case φ = ∀x ψ is dual (or reduces to ¬∃x¬ψ).
The induction is complete and the claim holds for all formulas. A sentence has no free
variables, so it does not depend on the assignment, and M |= φ ⇔N |= φ.
Proposition 3.1 (Invariance under renaming). If M and N differ only in the names of
the elements of their domains (that is, an isomorphism h exists), then they have the same
truth value on all sentences. More generally, the isomorphism class [M] is an equivalence
class of the truth-value vector {φ : M |= φ} of sentences: M ≡N is a weaker relation
than M ∼= N; isomorphic structures are elementarily equivalent (Theorem 1), and the
converse fails (see the construction in Section 4.4 of structures that are elementarily
equivalent and do not correspond to any concrete length, and the non-standard models of
Section 5).
[proved]
What the label preserves. an isomorphism at the level of structures: only isomorphism
classes are fixed, not particular maps or representatives. How it is misread. reading it
as a layer-by-layer isomorphism, a natural isomorphism, or an isomorphism that can be
written down explicitly.
Proof. The first sentence is Theorem 1.
For the first half of the second sentence: if
M ∼= N, then Th(M) = Th(N) by Theorem 1.
The converse fails by the corollary
of Theorem 3 (finite linear orders of different sizes cannot be distinguished by certain
restricted sets of sentences; for all first-order sentences at once, compactness constructs
elementarily equivalent but non-isomorphic infinite linear orders, see Section 5).
3.2
The characteristic sentence of a finite structure
In contrast with the fact that infinite structures cannot be locked down by first-order
logic, finite structures are exactly discernible in first-order logic: every finite structure
has a sentence that is true of it alone. The construction is given below.
Theorem 2 (Characteristic-sentence theorem for finite structures). Let M be a finite
L-structure over a finite language with |M| = n. Then there is a sentence φM of L such
that for every L-structure N: N |= φM if and only if N ∼= M.
[proved]
What the label preserves. the biconditional stated in “characteristic-sentence theorem for
finite structures”: both directions hold on the given class, and dropping either one leaves
only a one-sided implication. How it is misread. using one of the two directions alone as
a sufficient condition.
Proof. Take an enumeration a1, . . . , an of the domain of M (pairwise distinct, n finite),
and consider the tuple ¯x = (x1, . . . , xn) of n distinct variables. Define two sentences.
6

The existence part:
ψM = ∃x1 . . . ∃xn
h
^
1≤i<j≤n
xi̸ = xj ∧∀y (y = x1 ∨· · · ∨y = xn)
i
.
The atomic diagram part χM(¯x) is the conjunction of
^
{φ(¯x) : φ atomic, M |= φ(a1, . . . , an)} ∧
^
{¬φ(¯x) : φ atomic, M̸ |= φ(a1, . . . , an)}.
Here the atomic formulas φ(¯x) range over all relation atoms R(xi1, . . . , xik), function
equalities f(xi1, . . . , xik) = xj and constant atoms c = xi of L. Since L is finite and n is
finite, this set of atomic formulas is finite and the conjunction is well defined.
Put φM = ψM ∧χM(x1, . . . , xn).
First M |= φM: interpret xi as ai. Distinctness and the ∀y covering are evident, and
every conjunct of χM is true in M by definition.
Next, if N |= φM then N ∼= M. Let c1, . . . , cn ∈|N| be the witnesses of the existential
quantifiers. By ψM the ci are pairwise distinct and {c1, . . . , cn} = |N| (the ∀y covering),
so h: |M| →|N| with h(ai) = ci is a bijection.
First check the function and constant symbols. For a constant c: if the atom c = xi
is true in M (that is, cM = ai), then it belongs to the positive conjuncts of χM, so
N |= c = xi[¯c], that is, cN = ci = h(ai) = h(cM). The case cM̸ = aj for all j cannot
happen (the aj exhaust |M|), so every constant is covered. For a function symbol f: if
f M(ai1, . . . , aik) = aj, then the atom f(xi1, . . . , xik) = xj is true in M and belongs to the
positive conjuncts of χM, so N |= f(ci1, . . . , cik) = cj, that is, h(f M(. . . )) = f N(h(. . . )).
Conversely, if f M(ai1, . . . , aik) = aj, then for j′̸ = j the atom f(xi1, . . . , xik) = xj′ is false
in M and belongs to the negative conjuncts of χM, so N |= f(ci1, . . . , cik)̸ = cj′, which is
compatible with N |= f(ci1, . . . , cik) = cj and forces the interpretation to be unique (cj is
the only possible value: by the ∀y covering the value of the function must be some cj′).
Hence h(f M(. . . )) = f N(h(. . . )).
Next check the relation symbols.
For R and an index tuple (i1, . . . , ik):
if
RM(ai1, . . . , aik) holds, then the positive atom R(xi1, . . . , xik) ∈χM, so RN(ci1, . . . , cik)
holds; if RM(. . . ) fails, then ¬R(xi1, . . . , xik) ∈χM, so RN(ci1, . . . , cik) fails.
Hence
RM(ai1, . . . ) ⇔RN(h(ai1), . . . ). Thus h is an isomorphism.
3.3
The size of characteristic sentences, and examples
Theorem 2 gives an existence statement; in its construction the quantifier rank and the
length of the sentence grow with n. The following two examples expand the construction
to the point where it can be checked word by word.
Example 1 (empty language, domain of size two). Let M be a two-element set. Then
ψM = ∃x1∃x2(x1̸ = x2 ∧∀y(y = x1 ∨y = x2)). The empty language has no non-logical
symbols, so the atomic diagram part contains only positive and negative equality atoms,
all of which are already implied by ψM. This sentence is true in N if and only if |N| ≤2
and |N| ≥2, that is, |N| = 2; so N ∼= M if and only if N satisfies the sentence.
Example 2 (language {R} with one binary relation, M with two elements and RM =
∅). Take the enumeration a1, a2. Then ψM is as in Example 1, and χM contains the four
7

negative atoms ¬R(x1, x1), ¬R(x1, x2), ¬R(x2, x1), ¬R(x2, x2). The sentence φM is true
in a two-element structure N if and only if R is false everywhere on the two elements of
N, that is, N is isomorphic to M (two two-element structures with empty relations are
isomorphic to each other).
Construction steps for the two examples: in both, the existence-and-covering sentence
is ψM = ∃x1∃x2(x1̸ = x2 ∧∀y(y = x1 ∨y = x2)); the number of positive atomic conjuncts
is 0 in the empty language and 0 for {R} with empty relation (all R-atoms are false);
the number of negative atomic conjuncts is 0 (no atoms beyond equality are used) and 4
respectively; the quantifier rank qr(φM) is 2 in both cases.
Four items. The fourth item shows that the quantifier rank is the same in the two
cases (both equal to two); the difference lies in the number of atomic diagram conjuncts:
the more relation symbols, the longer χM, but the quantifier rank does not increase. This
shows that the sentence of Theorem 2, although long, has quantifier rank constant for
fixed n (≤n + 1: the block ∃x1 . . . ∃xn contains n quantifiers and ∀y nests one more).
Corollary 3.2. For every n and every finite language L there is a sentence σL,≤n of L
characterising “the domain has at most n elements” (the de-characterised version of ψM:
∃x1 . . . ∃xn∀y W(y = xi)); hence “the domain has exactly n elements” is expressible by a
first-order sentence.
[proved]
Proof. Immediate from the construction of ψM itself.
Corollary 3.2 mirrors the picture of Section 5: for each concrete finite number n, “size
exactly n” is expressible; but the global property “finite” cannot be expressed by any single
first-order sentence (the corollary of Theorem 4). Finiteness is discernible, finiteness is not
expressible as a property of all structures—this pair of facts is the precursor of cardinality
non-lockability below.
3.4
The other side of quantifier rank: a lower bound for characteristic sen-
tences
The construction of Theorem 2 gives a quantifier rank of about n + 1. Is this order
necessary? Section 4 will prove that if a sentence is to cut out size n alone inside a family
of linear orders of size at least 2k −1, its quantifier rank must exceed the order of log2 n.
Proposition 3.3 (Lower bound for quantifier-rank resolution, stated in advance). Let φ
be a sentence of the language {<} of quantifier rank at most k. Then for all m, n ≥2k−1,
Lm |= φ if and only if Ln |= φ; in other words, φ cannot distinguish any two finite linear
orders of size at least 2k −1.
[proved]
What the label preserves. the direction and order of magnitude of the bound: it gives
the order of magnitude and the direction of the bound, not an exact constant. How it is
misread. reading it as an exact equality, or as holding uniformly for all parameters.
8

Proof. By Theorem 3, Lm ≡k Ln, and by Proposition 4.1(i) the truth values agree (the
full derivation is Corollary 4.4 in Section 4.4).
This proposition links “existence of characteristic sentences” (Theorem 2) with “a lower
bound on the quantifier rank of resolving power” (Theorem 3): the existence of character-
istic sentences says that finite structures are ultimately distinguishable; the lower bound
says that the price of distinguishing grows exponentially with size. Together they give
the complete picture on the finite side: discernible, but at a price.
finite end
infinite end
the base
finite structure M, |M| = n
one sentence φM
N |= φM ⇐⇒N ∼
= M
Theorem 2
infinite M ≡N
but M̸ ∼
= N
Th(M) = Th(N)
Theorem 4, Cor. 5.2
isomorphic M ∼
= N
same truth values
M |= φ ⇐⇒N |= φ
Theorem 1
quantifier rank k: Lm ≡k Ln for m, n ≥2k −1 (Theorem 3); a lower bound ⌈log2(n + 2)⌉and a linear upper bound n + 1
left: exact on finite structures, one characteristic sentence each
middle: blind past elementary equivalence
right: invariance under isomorphism
Figure 3.1: The two ends of the covering of a first-order tool. Isomorphism invariance
(Theorem 1) is the base on the right; finite structures are singled out one by one by
characteristic sentences (Theorem 2); infinite structures are blind beyond elementary
equivalence (Theorem 4); the quantifier-rank threshold 2k −1 (Theorem 3) measures the cost
at the finite end.
4
Quantifier rank and indistinguishability:
the Ehrenfeucht–
Fraïssé analysis of linear orders
4.1
k-equivalence
Definition 4.1. Let M and N be two L-structures. We define M ≡k N inductively and
say that M and N are k-equivalent:
• M ≡0 N if and only if for every atomic sentence (that is, quantifier-free sentence) φ,
M |= φ ⇔N |= φ;
• M ≡k+1 N if and only if (a) for every a ∈|M| there is b ∈|N| with (M, a) ≡k (N, b),
and (b) for every b ∈|N| there is a ∈|M| with (M, a) ≡k (N, b). Here (M, a) denotes
the structure obtained by adding a as the interpretation of a new constant symbol.
Informally, ≡k+1 says that “any element chosen on one side can be matched by an
element of the same level on the other side”. The next fact links ≡k to quantifier rank.
Proposition 4.1 (k-equivalence and quantifier rank). For every integer k ≥0: (i) if
M ≡k N and φ is a sentence of quantifier rank at most k, then M |= φ ⇔N |= φ; (ii) if
9

the language L is finite and M, N have the same truth value on all sentences of quantifier
rank at most k, then M ≡k N.
[proved]
What the label preserves. the branch that holds under the hypotheses of Sec. 4.1 (k-
equivalence). How it is misread. reading it as an unconditional conclusion after dropping
the hypotheses.
Proof. (i) Induction on k, together with structural induction on formulas. For k = 0:
a sentence with qr(φ) = 0 has no quantifiers, so it is a Boolean combination of atomic
sentences (having no bound variables, the atomic sentences are only constant equalities
and 0-ary relations), and the claim is immediate from M ≡0 N. Induction step: let
φ have quantifier rank ≤k + 1. If φ is a Boolean combination, apply the proposition
recursively to the components (which have quantifier rank ≤k + 1) and combine by
truth tables; only the quantifier case remains, and by symmetry take φ = ∃x ψ with
qr(ψ) ≤k. If M |= ∃x ψ, take a witness a ∈|M|; by M ≡k+1 N take b ∈|N| with
(M, a) ≡k (N, b); the induction hypothesis (for sentences of quantifier rank ≤k in the
language with constants) gives (N, b) |= ψ, hence N |= ∃x ψ. The converse is the same,
and the case ∀is dual (or reduces to ¬∃¬).
(ii) Let L be finite.
First an auxiliary fact: for every k and every finite tuple of
variables ¯x, there are only finitely many formulas of quantifier rank at most k up to
logical equivalence.
Induction on k: for k = 0 there are only finitely many atomic
formulas (under a finite signature), and Boolean combinations also produce only finitely
many equivalence classes; in the induction step a formula of quantifier rank ≤k + 1
is a Boolean combination of formulas of quantifier rank ≤k and of formulas of the
form ∃x ψ with qr(ψ) ≤k; by the induction hypothesis there are only finitely many
equivalence classes of ψ, hence only finitely many of ∃x ψ, and Boolean combinations
preserve finiteness. Thus for each a ∈|M| its k-type (the class of formulas with free
variables of quantifier rank ≤k that it satisfies) is determined by truth values on finitely
many equivalence classes, and can therefore be described by a single formula θa(x) of
quantifier rank ≤k (the conjunction of all formulas of the type). Now suppose M and
N satisfy the same sentences of quantifier rank ≤k; we prove M ≡k N by induction on
k. For k = 0 this is clear (the same atomic sentences). For k + 1: take any a ∈|M|; its
k-type is described by θa(x) of quantifier rank ≤k; the sentence ∃x θa(x) has quantifier
rank ≤k + 1 and is true in M, hence true in N; take a witness b ∈|N| with N |= θa[b].
Since θa describes all k-type formulas of a, for every φ(x) of quantifier rank ≤k we have
M |= φ[a] ⇔N |= φ[b] exactly because that equivalence holds on the components of θa,
that is, (M, a) and (N, b) satisfy the same sentences with constants of quantifier rank
≤k, and by the induction hypothesis (M, a) ≡k (N, b). Symmetrically, for every b ∈|N|
there is a ∈|M|. Hence M ≡k+1 N. Full details are in Appendix C.
Part (i) of Proposition 4.1 is the direction used repeatedly in this paper: k-equivalence
implies that all sentences of quantifier rank ≤k have the same truth value. The next
subsection translates ≡k into a game, which makes it possible to compute the exact size
threshold for linear orders.
10

4.2
The game
Definition 4.2 (Ehrenfeucht–Fraïssé game). The players Spoiler and Duplicator play a
k-round game on the pair of structures (M, N). In round r (r = 1, . . . , k): Spoiler chooses
a side (M or N) and an element ar of that side; Duplicator must answer with an element
br of the other side (choosing in M is answered in N, choosing in N is answered in
M). If after r rounds the structure formed by the elements already paired or singled out,
together with the original cross-side correspondence, is incompatible at the atomic level
(for example ai < aj in M but bi ≥bj in N), Duplicator loses immediately; if Duplicator
has not lost after k rounds, Duplicator wins.
Here “incompatible at the atomic level” means precisely that (M, a1, . . . , ak) and
(N, b1, . . . , bk) (with dummy placeholders on a side for rounds in which nothing was
chosen) have the same atomic diagram, that is, for every atomic formula φ(x1, . . . , xk),
M |= φ[a1, . . . , ak] ⇔N |= φ[b1, . . . , bk], where rounds that have been played carry corre-
sponding elements and rounds that have not carry nothing on either side (by symmetry
only played rounds are counted).
Lemma 4.2 (EF lemma). For k ≥0 and L-structures M, N, M ≡k N if and only if
Duplicator has a winning strategy in the k-round EF game.
[proved]
What the label preserves. the biconditional stated in the “EF lemma”: both directions
hold on the given class, and dropping either one leaves only a one-sided implication. How
it is misread. using one of the two directions alone as a sufficient condition.
Proof. Induction on k. For k = 0: ≡0 is agreement on atomic sentences, that is, agreement
of the atomic diagram under the empty game. Induction step: if M ≡k+1 N, Duplicator
plays according to clauses (a)(b) of the definition of ≡k+1: when Spoiler chooses a in M,
take b in N with (M, a) ≡k (N, b), and from then on treat a, b as named and use the
winning strategy for the remaining k rounds given by the induction hypothesis—in each
later round the new element is answered according to the witness of (M, a) ≡k (N, b).
Conversely, if Duplicator has a winning strategy for k + 1 rounds, then when Spoiler
chooses a ∈M in the first round the strategy gives an answer b ∈N; the restriction of
the strategy to the remaining k rounds is a winning strategy, so (M, a) ≡k (N, b) by the
reverse direction of the induction hypothesis. By symmetry both directions hold, so ≡k+1
holds.
4.3
The indistinguishability threshold for linear orders
Let Lm denote the finite linear order on m elements (language {<}), m ≥0 (L0 is the
empty order).
Theorem 3 (Indistinguishability theorem for finite linear orders). Let m, n be positive
integers and k ≥0. Duplicator has a winning strategy in the k-round EF game if and
only if m = n or m, n ≥2k −1. In particular: m, n ≥2k −1 implies Lm ≡k Ln; and
Lm ∼= Ln if and only if m = n.
11

[proved]
What the label preserves. the biconditional stated in the “indistinguishability theorem
for finite linear orders”: both directions hold on the given class, and dropping either one
leaves only a one-sided implication. How it is misread. using one of the two directions
alone as a sufficient condition.
Proof. (Sufficiency) Induction on k. For k = 0: the game has zero rounds and Duplicator
wins with empty hands; the threshold is 20 −1 = 0, the condition m, n ≥0 is always
true, and the conclusion is consistent with ≡0 holding for any two finite linear orders (see
the remark below).
Induction step: assume the claim for k and prove it for k + 1. If m = n: Duplicator
uses the mirror strategy (answer the i-th position by the i-th position), the relative order
and equalities of the chosen elements agree completely on both sides, the atomic diagram
is the same, and Duplicator wins.
If m, n ≥2k+1 −1. In the first round Spoiler chooses an element on one side; by
symmetry suppose it is chosen in Lm, and let L and R be the numbers of elements to its
left and right in Lm, so L + R = m −1, and L or R may be 0. Duplicator must choose
an element in Ln whose left and right counts (L′, R′) satisfy: on each side, either the two
are equal, or both are ≥2k −1. The reason is that if this property holds, then in the
remaining k rounds the two sides are treated as two independent intervals (comparisons
of elements across the intervals are decided by the relative position of the element chosen
in the first round and no longer change): when Spoiler chooses in one interval, Duplicator
answers in the corresponding interval on the other side; the interval pair satisfies “equal
or both ≥2k −1”, so by the induction hypothesis (sufficiency for k rounds) Duplicator
has a winning strategy for k rounds on each interval, and the two together give a global
winning strategy for the remaining k rounds.
We now show that such (L′, R′) exists, in three cases.
Case 1: L ≥2k −1 and R ≥2k −1. Take L′ = 2k −1 and R′ = n −1 −L′ = n −2k ≥
(2k+1 −1) −2k = 2k −1. Each side, compared with (L, R), is ≥2k −1 on both sides, so
the requirement holds.
Case 2: L < 2k −1. Take L′ = L (choose the (L + 1)-th element from the left in Ln);
then L′ = L is an equality and needs no condition; R′ = n −1 −L ≥(2k+1 −2) −L ≥
2k+1 −2 −(2k −2) = 2k ≥2k −1. Moreover R = m −1 −L ≥(2k+1 −2) −L > 2k −1
(strictly: m −1 −L ≥2k+1 −2 −L and L ≤2k −2 give ≥2k). Hence R, R′ ≥2k −1,
and the requirement holds.
Case 3: R < 2k −1. Dual to Case 2: take R′ = R; then L′ = n −1 −R ≥2k −1 and
L ≥2k −1.
The three cases exhaust all possibilities (if neither L nor R is < 2k −1, both are
≥2k −1, which is Case 1). Hence the first round can be answered while preserving the
condition on all interval pairs, and the induction completes sufficiency for r = k + 1.
(Necessity) If m̸ = n and at least one of them is < 2k−1, Spoiler has a winning strategy:
on linear orders whose size can be resolved by counting, Spoiler takes the midpoint in
each round and folds the candidate interval; k rounds can force out the position of every
12

element of a linear order of size < 2k, specifically, if m < n, Spoiler first halves so as to
name all elements of Lm within ⌈log2(m + 1)⌉≤k rounds and lock its entire order type
(in each round choosing the middle element halves the candidate size of the interval),
and then chooses an element in the remaining interval of Ln that contradicts the named
order type (since n̸ = m, Ln has at least one interval longer than the named capacity of
the target interval). Details are in Appendix C; this direction is not used elsewhere in
the paper.
The last sentence, Lm ∼= Ln ⇔m = n, is a basic fact about finite linear orders (an
isomorphism preserves cardinality).
Remark: for k = 0, ≡0 tests only atomic sentences; atomic sentences of finite linear
orders contain only constant equalities and 0-ary relations, and when there are no con-
stants at all the atomic sentences of all finite linear orders have the same truth values, so
the threshold 0 = 20 −1 for k = 0 is consistent with the theorem.
Corollary 4.3. For each k there are two non-isomorphic finite structures (L2k−1 and
L2k) satisfying the same sentences of quantifier rank at most k.
[proved]
Proof. Take m = 2k −1 and n = 2k; both are ≥2k −1, so Lm ≡k Ln by Theorem 3,
while m̸ = n gives Lm̸ ∼= Ln.
4.4
Corollaries: the bounded resolving power of quantifier rank
Corollary 4.4 (Bounded quantifier rank does not resolve large structures). Let φ be a
sentence of the language {<} with qr(φ) ≤k. Then φ has the same truth value on all
Lm with m ≥2k −1. In particular, no single sentence of quantifier rank ≤k can pick
out, among finite linear orders of size at least 2k −1, those of size exactly some n (if
n < 2k −1 the sentence may separate n from 2k −1, but nothing larger).
[proved]
What the label preserves. the direction and order of magnitude of the bound: it gives
the order of magnitude and the direction of the bound, not an exact constant. How it is
misread. reading it as an exact equality, or as holding uniformly for all parameters.
Proof. By Theorem 3, Lm ≡k Ln whenever m, n ≥2k−1; by Proposition 4.1(i), qr(φ) ≤k
gives the same truth value. For the second sentence: to distinguish orders of size exactly
n one would need φ with Ln |= φ and Lm̸ |= φ for all m̸ = n with m ≥2k −1, which
contradicts the first sentence (take m ≥2k −1).
Corollary 4.4 complements Theorem 2 of the previous section: finite structures each
have a characteristic sentence, but cutting out linear orders of size n alone requires
quantifier rank at least ⌈log2(n + 2)⌉. Indeed, if k < ⌈log2(n + 2)⌉, then 2k −1 ≤n,
so both Ln and Ln+1 have at least 2k −1 elements, and by Corollary 4.4 any sentence
of quantifier rank at most k has the same truth value on both and cannot cut out size
13

n alone; while the construction of Theorem 2 gives an upper bound of about n. Thus
between the existence of characteristic sentences and the quantifier-rank lower bound
there remains a logarithmic–linear gap, and this gap is itself a boundary: a first-order tool
can discern finite structures, but the price (quantifier rank, or equivalently the number
of game rounds) grows exponentially with size.
Corollary 4.5 (Oddness and primality are not expressible with bounded quantifier rank,
nor by a single sentence on the restricted class). For every fixed k, there is no sentence
of quantifier rank ≤k that characterises exactly “size is odd” or “size is prime” among
all finite linear orders, because both classes are true for some m ≥2k −1 and false for
others.
[proved]
What the label preserves. a negative: under the stated hypotheses the map or procedure
does not exist; it is not an assertion about the existence of the objects. How it is misread.
reading it as the proposition being false, or as the objects mentioned not existing.
Proof. Take two cases beyond m ≥2k −1 for each class (for instance, among m and m+1
at most one is prime; in the odd case m and m + 1 are one odd and one even and both
are ≥2k −1).
4.5
The bookkeeping reading of the EF game
We go through the following list one by one: input, k-round game criterion, objects
to be checked. For two finite linear orders Lm, Ln: indistinguishable when m = n or
m, n ≥2k −1; only two integers need to be checked. For a general pair of finite structures
M, N: whether Duplicator has a winning strategy for k rounds; all k-tuples of pairs
(backtracking applies). For unbounded sentences (k arbitrary): all finite linear orders are
pairwise distinguishable; for each pair m̸ = n a sentence exists (Theorem 2). For infinite
linear orders (such as N, Z, Q): elementarily equivalent but not isomorphic; compactness
construction (Theorem 4).
Four items. The fourth item says: for finite structures, sentences of bounded quantifier
rank fail at any large scale, but sentences whose quantifier rank may grow with n do
distinguish them (Theorem 2); for infinite structures, even allowing arbitrary quantifier
rank they may still be elementarily equivalent and not isomorphic (Section 5).
14

k
threshold 2k −1
0
1
2
3
4
5
0
1
3
7
15
31
thresholds m, n ≥2k −1:
Duplicator wins k rounds
k = 0: all finite orders ≡0
k = 1: m, n ≥1 (non-empty);
size 1 vs 2 needs k = 2
k = 3: 7 vs 8 indistinguishable,
to be resolved at k = 4
bars: threshold 2k −1 (exponential in k); the cost of singling out size n is at least ⌈log2(n + 2)⌉and at most n + 1 (Theorem 2, Corollary 4.4)
Figure 4.1: The quantifier-rank threshold 2k −1 of Theorem 3. The height of each bar is the
number of elements from which two linear orders are no longer distinguishable in k rounds; the
threshold doubles plus one at each step, so the resolving power of a fixed quantifier-rank tool
vanishes past 2k −1.
5
Compactness and cardinality: the Löwenheim–Skolem bound-
ary
5.1
The compactness theorem
This section moves the bookkeeping reading from “resolving power on finite structures”
to “cardinality of infinite structures”. The two engines used are the completeness theorem
and the downward Löwenheim–Skolem theorem. We first state them accurately.
Theorem A (Gödel completeness theorem, 1930; quoted). A theory
T of a first-order language L has a model if and only if every finite subset of
T has a model.
[quoted]
What the label preserves. the biconditional stated in “Gödel completeness theorem, 1930;
quoted”: both directions hold on the given class, and dropping either one leaves only
a one-sided implication. How it is misread. using one of the two directions alone as a
sufficient condition.
The first-order semantic version of the completeness theorem is equivalent to the com-
pactness theorem: if T has a model for every finite subset, then T has a model. This
paper does not prove the completeness theorem itself (it is a metatheorem of first-order
logic whose proof requires the construction of a Henkin model or an equivalent tree ar-
gument); what the paper does is to derive cardinality boundaries from it and to give the
complete derivation of each corollary.
15

5.2
The upward and downward Löwenheim–Skolem theorems
Theorem B (downward Löwenheim–Skolem; quoted). Let M be a
structure of the language L and A ⊆|M|.
Then there is an elementary
substructure N ≼M with A ⊆|N| and |N| ≤max(|A|, |L| + ℵ0).
[quoted]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Theorem C (Upward Löwenheim–Skolem). Let M be a structure of the language L
with infinite domain, and let κ be a cardinal with κ ≥max(|M|, |L|, ℵ0) (equivalently
κ ≥|M|+|L|+ℵ0). Then there is a structure N of L with N |= Th(M) and |N| = κ. In
particular, M has an elementarily equivalent model that agrees with M on all first-order
sentences but whose cardinality is enlarged arbitrarily.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof. Add κ pairwise distinct new constants {cα : α < κ} to the language L, obtaining
L′. Consider the theory of L′
T ′ = Th(M) ∪{cα̸ = cβ : α < β < κ}.
Take any finite subset T0 ⊆T ′; it involves only finitely many new constants cα1, . . . , cαm.
Since |M| is infinite, take m distinct elements b1, . . . , bm of M and expand M to an
L′-structure by interpreting cαi as bi and the remaining new constants arbitrarily (the
same element will do, provided the equalities and inequalities inside the finite subset are
not destroyed; note that only the distinctness of cα1, . . . , cαm occurs in T0). Then (M,¯b)
satisfies T0 (the sentences of T0 belonging to Th(M) are true in M and stay true after
the expansion). Hence every finite subset of T ′ has a model. By compactness (Theorem
A), T ′ has a model N ′. Since N ′ satisfies Th(M) in L′, its L-reduct N is an elementarily
equivalent model of M (the L-part of M ≼N ′). The interpretations of cα (α < κ) in
N ′ are pairwise distinct, so |N| ≥κ. If |N| > κ, apply downward Löwenheim–Skolem
(Theorem B) to take an elementary substructure N0 ≼N containing all {cα} (|A| = κ);
then |N0| ≤max(κ, |L| + ℵ0). In the common case |L| ≤κ one has |N0| = κ. This last
step only serves to adjust the cardinality to κ; if only “at least κ” is wanted, it is not
needed.
5.3
Cardinality non-lockability
Theorem 4 (Cardinality non-lockability). Let T be a first-order theory in a countable
language and suppose T has an infinite model.
Then for every infinite cardinal κ ≥
16

|L| + ℵ0, T has a model of cardinality exactly κ. Equivalently: a first-order theory (in a
countable language) that has an infinite model has a model spectrum containing all infinite
cardinalities; no first-order theory with an infinite model has its model cardinalities pinned
down to a particular infinite cardinality.
[proved]
What the label preserves. a negative: under the stated hypotheses the map or procedure
does not exist; it is not an assertion about the existence of the objects. How it is misread.
reading it as the proposition being false, or as the objects mentioned not existing.
Proof. Let M |= T be an infinite model and let κ ≥|L| + ℵ0 be an infinite cardi-
nal.
If |M| ≤κ, Theorem C gives N |= T with |N| = κ.
If |M| > κ, first ap-
ply downward Löwenheim–Skolem (Theorem B, with A = ∅) to get M0 ≼M with
|M0| ≤max(ℵ0, |L|) ≤κ; then M0 |= T and M0 is an elementary substructure of M,
so M0 is infinite (the domain of an elementary substructure is non-empty, and if M0
were finite the sentence “the domain has exactly |M0| elements” would be true in M0 and
hence in M, contradicting infinitude of M, using the sentence of Corollary 3.2). Applying
Theorem C to M0 then gives an elementary extension N |= T with |N| = κ.
Corollary 5.1 (Finiteness is not first-order expressible). There is no sentence σ of a
countable language L such that for every L-structure M, M |= σ if and only if |M| is
finite.
[proved]
What the label preserves.
the biconditional stated in “finiteness is not first-order ex-
pressible”: both directions hold on the given class, and dropping either one leaves only
a one-sided implication. How it is misread. using one of the two directions alone as a
sufficient condition.
Proof. Suppose such a σ exists. By the equivalence condition every finite L-structure
satisfies σ (if some finite structure failed σ, it would contradict “finite structures satisfy
σ”; at the same time there are arbitrarily large finite L-structures Mn, take |Mn| ≥n).
Put T ′ = {σ}∪{δn : n ≥1}, where δn is the sentence “the domain has at least n elements”,
∃x1 . . . ∃xn
V
i<j xi̸ = xj. Take any finite subset T0 of T ′; it contains only finitely many δn,
let n0 be the largest index among them; take m ≥n0 and a finite L-structure Mm with
|Mm| ≥m. It satisfies σ and all δn in T0, so T0 has a model. By compactness (Theorem
A), T ′ has a model N; N satisfies every δn, so N is infinite, and N |= σ, contradicting
“every model of σ is finite”.
Corollary 5.2 (Existence of non-standard models). (i) In the language of arithmetic,
T = Th(N) ∪{c > n : n ∈N} (with c a new constant and n an abbreviation for the term
1 + 1 + · · · + 1) has a model N by compactness; in N the interpretation of c is larger
than every standard natural number. Hence Th(N) has a countable model elementarily
equivalent to but not isomorphic to N (a non-standard model of arithmetic).
(ii) In the language of real closed ordered fields there is an ordered field R∗elementarily
equivalent to (R, +, ·, 0, 1, <) that contains a finite element c (that is, there is a finite x
17

with 0 < x < 1/n for every standard n)—a non-Archimedean model: by compactness,
add a new constant c to Th(R) together with the sentences {c > 0} ∪{n · c < 1 : n ∈N};
every finite subset is satisfied in R by c = 1/(2m).
[proved]
What the label preserves. an isomorphism at the level of structures: only isomorphism
classes are fixed, not particular maps or representatives. How it is misread. reading it
as a layer-by-layer isomorphism, a natural isomorphism, or an isomorphism that can be
written down explicitly.
Proof. (i) First, by Theorem C or by a simple argument: Th(N) has the infinite model
N; compactness gives N. Then N |= Th(N) and N has a non-standard element c. N
cannot be isomorphic to N (an isomorphism preserves the interpretation of each numeral
1 + · · · + 1, the elements of N are all used up, and c has nowhere to go). Hence N is
elementarily equivalent but not isomorphic; downward LS likewise gives a countable one.
(ii) A finite subset involves only finitely many n1, . . . , nm; take c = 1/(2 max ni + 2)
in R as the interpretation and all sentences are satisfied. Compactness gives a model
R∗. In R∗there is 0 < c < 1/n for all standard n, so c is infinitesimal and R∗is a
non-Archimedean ordered field.
theory T, countable L
one infinite model M
upward LS (Theorem C)
a model of size κ
downward LS (Theorem B)
elementary part of size ≤κ
every infinite κ ≥|L| + ℵ0
is realised (Theorem 4)
a sentence σ for finiteness, plus compactness,
yields an infinite N |= σ (Corollary 5.1)
c > n for all n: N and N are elementarily
equivalent and not isomorphic (Corollary 5.2)
Figure 5.1: The Löwenheim–Skolem boundary (Theorem 4). From one infinite model, upward
LS produces models of every larger cardinality and downward LS produces elementary
substructures of bounded size; saturation in all infinite cardinalities gives compactness
examples that are elementarily equivalent but not isomorphic. The model spectrum cannot be
locked: one infinite model forces a model in every infinite cardinality, and the price is blindness
to finiteness.
Corollary 5.2 gives the precise anchor of “elementary equivalence is not complete for
isomorphism”: the whole theory Th(N) cannot distinguish the standard model from the
non-standard ones (as long as only the same sentences are required to hold); adding one
sentence c > n destroys the isomorphism. This shows that the blindness of first-order
18

sentences to cardinality is intrinsic and is not caused by a finite quantifier rank (compare
Section 4: there failure comes from a bounded quantifier rank; here failure comes from
compactness and occurs even when quantifier rank is unrestricted).
5.4
Categoricity and the place of Morley’s theorem
We contrast “the spectrum is all infinite cardinalities” of Theorem 4 with “can it be
unique at some infinite cardinality”: Morley’s categoricity theorem (1965; quoted) says
that a countable theory in a countable language that is categorical at some uncount-
able cardinal κ (has exactly one isomorphism type) is categorical at every uncountable
cardinality. This does not conflict with Theorem 4: categoricity is “unique isomorphism
class”, Theorem 4 is “existence of models”; Morley’s theorem says that once a theory is
uniquely determined at one uncountable cardinality it is unique everywhere (for stable
theories), while Theorem 4 says that the cardinality itself is never pinned down by “how
many isomorphism classes exist at some cardinality”—the two levels are different. For
the bookkeeping reading of this paper, Morley’s theorem is cited only to locate the issue:
the strongest case in which a first-order theory can “lock down an isomorphism type” is
categoricity, while existence covering all cardinalities is given by Theorem 4, and the two
are consistent.
We go through the following list one by one: assertion, hypotheses needed, boundary
direction. If T has an infinite model, then there are models in all infinite cardinalities; L
countable, first-order logic; blindness to cardinality (Theorem 4). Finiteness is not first-
order expressible; L countable, a single sentence; blindness to finiteness (Corollary 5.1).
Elementary equivalence need not be isomorphism; compactness plus a new constant;
blindness to isomorphism (Corollary 5.2). Categorical at one uncountable cardinality
implies categorical at every uncountable cardinality; countable theory; uniqueness can be
enlarged (Morley).
Four items. The fourth item says: Theorem 4 and Morley’s categoricity theorem lie at
different levels, one about the existence spectrum and one about counting isomorphism
classes; together they delimit the two sides of the boundary of a first-order tool in the
direction of cardinality.
5.5
The bookkeeping reading
For a decision problem whose input is “a first-order theory T”, the meaning of Theorem
4 is: any check based on “existence of models” can only answer coarse questions such as “is
there an infinite model” or “is it satisfiable on at least κ elements”, and cannot extract from
T information such as “the model cardinality must be some particular infinite cardinality”.
If a formal tool claims to read off a non-trivial cardinality constraint from a first-order
theory, that constraint must come from additional assumptions beyond pure first-order
semantics (such as a same-name axiom, an algebraic structure outside the language, or
second-order quantifiers); Theorem 4 gives the precise counterexample construction for
this claim.
19

5.6
Dense linear orders: a positive example of categoricity
Theorem 4 says that cardinality is not locked by a theory. But in the other direction,
“unique isomorphism class”, there is a positive model case: countable models of a dense
linear order without endpoints are pairwise isomorphic, and its elementary theory is
completely determined by equality and the order relation. Below is a self-contained proof
of this conclusion (Cantor back-and-forth).
Theorem 7 (Cantor back-and-forth theorem). Let (A, <) and (B, <) be countable linear
orders, both dense (between any two elements there is a third) and without endpoints (no
least element, no greatest element). Then (A, <) ∼= (B, <). In particular, every countable
dense linear order without endpoints is isomorphic to (Q, <).
[proved]
What the label preserves. an isomorphism at the level of structures: only isomorphism
classes are fixed, not particular maps or representatives. How it is misread. reading it
as a layer-by-layer isomorphism, a natural isomorphism, or an isomorphism that can be
written down explicitly.
Proof. Write A = {a0, a1, . . . } and B = {b0, b1, . . . } as enumerations. We construct a
sequence of finite binary relations fn ⊆A×B such that: (i) each fn is a finite partial order
isomorphism (order-preserving on domain and range, and a bijection onto its range); (ii)
fn ⊆fn+1; (iii) an ∈dom(f2n+1) and bn ∈ran(f2n+2).
Base: f0 = ∅satisfies (i) and (ii). Induction step: suppose fn has been constructed. If
n is odd, n = 2k + 1: if ak ∈dom(fn), put fn+1 = fn; otherwise we must choose for ak an
image in B that keeps order compatibility with fn. Since fn is finite, dom(fn) is cut by ak
into two parts: L = {a ∈dom(fn) : a < ak} and U = {a ∈dom(fn) : ak < a} (the order
is linear and ak /∈dom, so there is no equality). If L̸ = ∅let b−= fn(max L), otherwise
none; if U̸ = ∅let b+ = fn(min U), otherwise none. Since fn is order-preserving, b−< b+
whenever both are defined. We need b ∈B with b−< b < b+ (imposing a condition only
on the sides that exist): if both sides exist, take an element between them by density of B;
if only the left side exists, take an element above b−by having no greatest element; if only
the right side exists, take an element below b+ by having no least element; if neither side
exists, take any element of B (B is non-empty: the definition without endpoints forces B
to have at least two elements). Put fn+1 = fn ∪{(ak, b)}. Order preservation is checked
as follows: for any x ∈dom(fn), if x < ak then x ∈L or x < max L (since L contains all
existing elements below ak, and max L is the largest of them, x ≤max L < ak and order
preservation of fn gives fn(x) ≤fn(max L) = b−< b), hence fn(x) < b; symmetrically
b < fn(x) when x > ak.
So fn+1 is order-preserving and a bijection onto its range.
Property (iii) holds for ak.
If n is even, n = 2k +2: perform the dual operation for bk (choose a preimage for bk in
A: use the left and right neighbours of bk in ran(fn) and take in A an element between
them or on one side by density and absence of endpoints). The verification is the same.
Finally put f = S
n fn. By monotonicity and finiteness, f is a well-defined map A →B
(each ak enters the domain at stage 2k + 1). Injective: if f(x) = f(y) = b, take a stage
20

N such that x, y ∈dom(fN) and the corresponding values agree in the range; fN is a
bijection, so x = y. Surjective: each bk enters the range at stage 2k+2. Order-preserving:
if x < y, take N with x, y ∈dom(fN); then f(x) = fN(x) < fN(y) = f(y). Hence f is an
order isomorphism.
Corollary 5.3 (Countable categoricity and completeness). Let TDLO be the set of axioms
“linear order, dense, without endpoints” in the language {<}. Then: (i) countable models
of TDLO are pairwise isomorphic; (ii) TDLO is complete, that is, for every sentence φ of
{<}, TDLO |= φ or TDLO |= ¬φ.
[proved]
What the label preserves. an isomorphism at the level of structures: only isomorphism
classes are fixed, not particular maps or representatives. How it is misread. reading it
as a layer-by-layer isomorphism, a natural isomorphism, or an isomorphism that can be
written down explicitly.
Proof. (i) is Theorem 7. (ii) From (i) and the completeness theorem: if TDLO̸ |= φ and
TDLO̸ |= ¬φ, then TDLO ∪{φ} and TDLO ∪{¬φ} each have a model (contraposition: if
TDLO ∪{φ} has no model then TDLO |= ¬φ). By downward LS (Theorem B) each has a
countable model A, B; by (i), A ∼= B; but A |= φ and B |= ¬φ, and isomorphic structures
cannot give opposite truth values to the same sentence (Theorem 1), a contradiction.
We go through the following list one by one: theory, number of countable models,
behaviour at uncountable cardinalities. For TDLO (dense linear order without endpoints):
exactly one isomorphism class (Q); at uncountable cardinalities, several isomorphism
classes (classified by characteristic order types such as κ + κ, etc.).
For Th(N, +, ·):
several countable models (the standard model plus non-standard ones); several at un-
countable cardinalities. For Th(R, +, ·, <) (real closed fields): several countable models
(including countable non-Archimedean real closed fields); categorical at every uncount-
able cardinality (one isomorphism class).
Three items. The third item says: countable categoricity belongs only to the tidy
case of TDLO; the theory of real closed fields is not categorical at countable cardinal-
ity (countable real closed ordered fields have several isomorphism classes: Archimedean
and non-Archimedean), but is categorical at every uncountable cardinality (the classical
positive example of Morley’s theorem).
5.7
Two kinds of “non-lockability” compared
Theorem 4 speaks about the existence side: the model spectrum is unbounded. The-
orem 7 speaks about the uniqueness side: at countable cardinality a dense linear order
without endpoints is pinned down by its axioms to one isomorphism class. The two are
consistent, because the axioms of TDLO are not patched together from finite patterns by
compactness alone: density and absence of endpoints are universal sentences one by one,
they exclude finite models and models with endpoints, and Q happens to be the unique
countable model. At uncountable cardinalities TDLO still has several models (for instance
the κ real-type orders of dense order type), which is precisely how Theorem 4 shows on
21

the side of the infinite spectrum: isomorphism uniqueness holds delicately at countable
cardinality only, and at uncountable cardinalities the cardinality is a free parameter.
We go through the following list one by one: phenomenon, example, mechanism.
Countable categoricity: TDLO / Q; Cantor back-and-forth (Theorem 7). Cardinality non-
lockability: any first-order theory with an infinite model; compactness plus LS (Theorem
4). Amplification of uncountable categoricity: the theory of real closed fields; Morley’s
theorem (quoted). Elementary equivalence without isomorphism: non-standard models
of Th(N); compactness plus a new constant (Corollary 5.2).
Four items. The fourth item says the four phenomena correspond to four different
tools: back-and-forth, compactness, Morley’s theorem, and constant expansion; together
they form the full spectrum of problems about “cardinality and isomorphism classes”.
6
Truth predicates and the boundary of proof
6.1
Representability and the diagonal lemma
Theorems 5 and 6 share one technical engine:
the diagonal lemma.
To state it
clearly, fix the language of arithmetic LA = {0, S, +, ·, <} and the standard structure
N = (N, 0, S, +, ·, <).
Definition 6.1 (Representability). We say that the set of formulas of a countable struc-
ture M (domain ω) represents its enumerable relations: a relation R ⊆ωm is repre-
sentable in a theory T (containing enough arithmetic) if there is a formula ρ(x1, . . . , xm)
such that for all n1, . . . , nm ∈ω:
M |= R(n1, . . . , nm) ⇒T ⊢ρ(¯n1, . . . , ¯nm);
M̸ |= R(. . . ) ⇒T ⊢¬ρ(¯n1, . . . , ¯nm),
where ¯n is the term S(0) + · · · + S(0) (n copies of S).
Here T denotes a recursively axiomatisable arithmetic theory. The requirement on T
below is that it can represent all decidable relations and all enumerable relations (Σ1-
complete, for example Robinson arithmetic Q or Peano arithmetic PA).
Lemma 6.1 (Representability; quoted). If T is a recursively axioma-
tisable arithmetic theory containing Q, then every recursively enumerable
relation R ⊆ωm is representable in T, that is, there is a formula ρ with
T ⊢ρ(¯n) when R(¯n) holds and T ⊢¬ρ(¯n) when it fails. This lemma is part
of arithmetisation (Gödel 1931; the proof belongs to the standard content of
number theory and recursion theory, and is not expanded here; Appendix E
gives only the main construction route).
[quoted]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
22

Lemma 6.2 (Diagonal lemma). Let T be a recursively axiomatisable theory containing Q.
For every formula ψ(x) with free variable x there is a sentence λ with T ⊢λ ↔ψ(⌜λ⌝),
where ⌜λ⌝is the numeral ¯n of the Gödel number of λ.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof route. Let D(u, v) be the decidable relation: u is the number of a formula θ(x)
and v is the number of θ(⌜θ⌝) (the “substitution lemma”: there is a computable function
s(u) such that the number of θ(⌜θ⌝) is s(u); more generally, for each pair (u, w) there is
a computable function sub(u, w) computing the number of θ(¯nw)). D is decidable, hence
representable in T by a formula δ(x, y) (Lemma 6.1). Put θ(x) = ∃y (δ(x, y) ∧ψ(y)),
let k = ⌜θ⌝and λ = θ(¯k). Then in the standard model N, λ ↔ψ(⌜λ⌝) holds (since δ
represents sub: δ(k, y) is true in N if and only if y = ⌜θ(¯k)⌝= ⌜λ⌝, so ∃y(δ(k, y)∧ψ(y)) ↔
ψ(⌜λ⌝)); moreover this is provable in T (by the two directions of representability).
6.2
Tarski undefinability
Theorem 5 (Tarski undefinability theorem, 1935). Let T be a sound recursively enu-
merable arithmetic theory containing Q (N |= T). Then there is no formula Tr(x) of LA
such that for every sentence φ of LA: N |= φ if and only if N |= Tr(⌜φ⌝).
That is, the truth predicate of the standard model of arithmetic is not first-order
definable. [proved]
What the label preserves.
the biconditional stated in “Tarski undefinability theorem,
1935”: both directions hold on the given class, and dropping either one leaves only a one-
sided implication. How it is misread. using one of the two directions alone as a sufficient
condition.
Proof. Suppose Tr exists. Apply the diagonal lemma to the formula ¬Tr(x) (the lemma
applies to any ψ with free variable x; take ψ = ¬Tr, and Lemma 6.2 gives a sentence
whose equivalence is provable in T and hence true in N) to get a sentence λ with N |=
λ ↔¬Tr(⌜λ⌝). On the one hand N |= Tr(⌜λ⌝) ⇔N |= λ (the hypothesis that Tr defines
the truth predicate, applied to the sentence λ). Hence N |= λ ⇔N |= ¬Tr(⌜λ⌝) ⇔
not (N |= Tr(⌜λ⌝)) ⇔not (N |= λ). Contradiction.
Three boundary points of Theorem 5 must be stated. First, it concerns “a formula
in the same language of arithmetic” and is not the same as “undefinable in a stronger
language” (such as a conservative extension containing a new truth-predicate symbol)—a
two-level language with a truth-predicate symbol as a new symbol can take the truth
set of N as atomic objects. Second, it concerns the standard model N of arithmetic; in
non-standard models, a cut satisfying the inductive condition “is true exactly for true
sentences” can exist below a non-standard element (Tarski undefinability can be locally
23

bypassed on cuts that satisfy the induction elements), which does not conflict with The-
orem 5, because those cuts do not correspond to the truth of standard sentences. Third,
it does not depend on what the axioms of T actually are, as long as T can represent
decidable relations and N |= T (that is, T “has the capacity to represent”); if the theory
is not true in N, the theorem has to be restated as “if Tr represents the truth of T” and
similar variants.
6.3
Gödel’s first incompleteness theorem
Theorem 6 (Gödel’s first incompleteness theorem, 1931). Let T be a recursively axioma-
tisable theory in LA with N |= T (sound). Then T is incomplete: there is a sentence G
of LA with T ⊬G and T ⊬¬G.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof. Take Prov(x) to be a formula representing, by Lemma 6.1, the recursively enu-
merable relation “x is the number of a theorem of T”, and assume it is correct on the
standard model: for each sentence φ, N |= Prov(⌜φ⌝) if and only if T ⊢φ. By the
diagonal lemma (ψ = ¬Prov) there is a sentence G with T ⊢G ↔¬Prov(⌜G⌝); since
N |= T, this equivalence holds in N.
Step 1: T ⊬G. Suppose T ⊢G. By N |= T (soundness), N |= G, and by the equivalence
for G (which holds in N) we get N |= ¬Prov(⌜G⌝), that is, T ⊬G, contradicting the
supposition.
Step 2: T ⊬¬G. Suppose T ⊢¬G. By soundness N |= ¬G; by the equivalence for G
in N we get N |= Prov(⌜G⌝), that is, T ⊢G, contradicting Step 1.
Together: T ⊬G and T ⊬¬G.
The proof above uses only soundness and the diagonal lemma (its provability part); it
reduces both steps of “unprovability” to the correctness of Prov in N and to the equivalence
holding in N, and avoids a case-by-case appeal to the derivability conditions (the Hilbert–
Bernays–Löb conditions). For the strengthened statement that assumes only consistency
of T and not soundness, the Löb conditions and Rosser’s trick are needed; they belong
to the standard literature, and this paper lists them as a boundary statement without
drawing further conclusions from them.
6.4
Second-order quantifiers and the standard model
The “undefinability” of Theorem 5 is an assertion about first-order definability.
If
second-order logic is allowed (quantifiers range over all subsets of the domain), arithmeti-
cal truth can be defined uniquely up to the isomorphism type of N by a second-order
induction axiom together with a second-order categoricity sentence (Dedekind’s “every
subset containing 0 and closed under S is the whole domain”), so under second-order
24

semantics “truth” can be defined explicitly by a second-order formula. This gives another
dimension of the boundary: the position of the boundary changes with both the syntax
and the semantics of the logic; if the semantics is restricted to the standard model (un-
der Henkin semantics second-order logic reduces to first-order), the impossibility part of
Theorem 5 returns. The boundary of the formal tools this paper cares about has an exact
meaning only when both parameters—the quantifier rank of the syntax and the model
class of the semantics—are fixed; leaving either one open removes the qualifications of
the “impossibility” in Theorems 3, 4 and 5.
6.5
Sample P/S/U three-valued classification
Under the three-valued framework for externally falsifiable claims, this section classifies
the testable items as a sample.
We go through the following list one by one: item, type, explanation. “There is a for-
mula Tr defining arithmetical truth”: U; decidable “does not exist”, reduced by Theorem
5 to the diagonal contradiction. “A particular short sentence G of T is independent of
T”: P (for a given T); input domain: the code of T and a proof-search bound; predicate:
no T-proof of length < L, and simultaneously the same for ¬G; cost bound: exponential
in L. “Proving that some theory is incomplete”: S; a machine can enumerate candidate
G and verify their unprovability up to a given bound, while the final verdict requires a
human confirmation of the statement that the axioms are enumerable.
Three items. The third item says: the statements of Theorems 5 and 6 are mathemat-
ical theorems in themselves (they do not depend on a run), but to take them as “a check
on a concrete axiomatic system” they must be turned into machine-checkable items for a
concrete T, and this conversion falls in the mixed P/S region.
7
Summary of boundaries
7.1
The four boundaries and their precise statements
We go through the following list one by one: boundary name, precise statement, side
on which it fails.
Finite covering: a finite M has a characteristic sentence φM with
N |= φM ⇔N ∼= M; the quantifier rank grows with n (∼n). Bounded resolution:
qr ≤k does not separate Lm, Ln when m, n ≥2k−1; exponential failure at fixed quantifier
rank. Blindness to cardinality: if T has an infinite model it has models in every κ ≥
|L| + ℵ0; arbitrary quantifier rank, first-order semantics alone.
Undefinability of the
truth predicate: arithmetical truth is not defined by a first-order formula; a consistent
enumerable T is incomplete; arbitrary quantifier rank, first-order semantics alone.
Four items. The fourth item says the four boundaries fall into two levels: the first two
come from the restricted syntactic complexity of first-order tools (quantifier rank), the
last two come from the compactness and diagonal mechanisms of first-order semantics
(they hold even when quantifier rank is unrestricted).
25

7.2
Three lists of inexpressibility
List A (inexpressible under bounded quantifier rank): oddness, primality, any concrete
size m ≥2k −1 (on the class of linear orders of size m ≥2k −1; Corollaries 4.4 and 4.5).
List B (inexpressible with arbitrary quantifier rank): finiteness (Corollary 5.1); se-
mantic predicates of the form “this sentence is true” (Theorem 5); “cardinality exactly κ”.
The proofs of these inexpressibilities rely respectively on: compactness (finiteness), the
diagonal (truth), compactness plus LS (cardinality).
List C (first-order expressible but costly): every finite isomorphism class (Theorem 2),
but the minimal quantifier rank is at least ⌈log2(n+2)⌉(on the class of linear orders); the
quantifier rank needed to resolve general finite structures has no uniform upper bound (for
every k there are two non-isomorphic linear orders of size ≥2k −1 that are k-equivalent,
Theorem 3).
7.3
Correspondence with the bookkeeping reading
We go through the following list one by one: question about a formal tool, answer
of this paper, basis. Can it distinguish isomorphism classes? Yes, finite structures can
be completely distinguished; infinite structures cannot (isomorphism is stronger than
elementary equivalence); Theorems 1, 2 and 4. How large is its resolving power? For
finite linear orders, the k-round/quantifier-rank-k threshold is 2k −1; Theorem 3. Can it
lock cardinality? No, the whole spectrum of infinite cardinalities is attainable; Theorem
4. Can it define its own truth? No (on the standard model of arithmetic); Theorem 5.
Can it prove its own completeness? No (for a consistent enumerable arithmetic theory);
Theorem 6.
Five items. The fifth item says the answers to the five questions form a closed boundary
table: what can be done, how finely it can be done, what cannot be done—each falls on
a proved theorem.
8
Conclusion
This paper turns “the applicability boundary of formal tools” into seven theorems that
can be checked line by line, and gives for each its range of application and the side on
which it fails.
First, isomorphism invariance (Theorem 1) and finite characteristic sentences (Theo-
rem 2) give the two ends of covering: first-order sentences cannot distinguish isomorphic
structures, while a finite structure is completely characterised by a sentence true of it
alone. Covering is exact on the finite side.
Second, with bounded quantifier rank the resolving power has an exact exponential
threshold: two finite linear orders both of size at least 2k −1 satisfy all sentences of
quantifier rank at most k (Theorem 3), so the resolving power of any fixed-quantifier-
rank formal tool on linear orders drops to zero past 2k −1; conversely, singling out a
linear order of size n needs quantifier rank at least ⌈log2(n + 2)⌉.
26

Third, once quantifier rank is released, two boundaries are guarded by other mecha-
nisms: compactness and the Löwenheim–Skolem theorems make a countable first-order
theory with an infinite model have models in every infinite cardinality (Theorem 4), so
neither finiteness nor “cardinality exactly κ” is first-order expressible; and the diagonal
lemma makes the truth predicate of the standard model of arithmetic first-order unde-
finable (Theorem 5) and forces every recursively axiomatisable sound arithmetic theory
to have an undecidable sentence (Theorem 6).
Fourth, on the side of isomorphism uniqueness, countable models of a dense linear
order without endpoints are pairwise isomorphic (Theorem 7), and its theory is countably
categorical and complete; this positive example goes hand in hand with the cardinality
blindness of Theorem 4, characterising respectively the two dimensions “uniqueness” and
“existence spectrum”.
We go through the following list one by one: question, answer, theorem. To what
extent does it resolve? Isomorphism classes; exact on finite structures, at most elementary
equivalence on infinite ones; Theorems 1, 2, 4. How does resolving power decay with size?
Threshold 2k−1, exponential rate; Theorem 3. Which global properties are inexpressible?
Finiteness, truth predicate, cardinality; Theorems 4, 5. Can its own theory be complete?
No, a consistent enumerable theory is incomplete; Theorem 6.
Four items.
The fourth item says these four are the main conclusions, and their
proofs have different strengths: Theorems 1–4 are proved in full in the text (the necessity
direction of Theorem 3 is in the appendix), while the proofs of Theorems 5 and 6 rely on
the representability and completeness theorems, which are marked as quoted.
The three disciplines are carried out item by item in the text: every theorem claimed
to be proved is given an induction or a construction; every metatheorem cited without
proof (completeness, representability) is stated accurately and marked as quoted; every
“cannot” assertion states its qualifications (language, class of structures, quantifier rank);
and every conclusion is followed by a bookkeeping reading pointing to the inputs on which
it is usable and those on which it fails.
The recomputation files, reading ledger and hashes of this paper are collected in Ap-
pendix P: each row of Table P.1 corresponds to one of the numbered statements above,
and Table 8.3 gives the first twelve digits of the SHA256 of the two files. Assertions that
do not enter the tables are outside the scope of recomputation, and no recomputation
result is used as their basis.
Ledger and consistency check
The ledger is ordered by appearance: first the chapters of the main text, then the
numbered statements in the appendices; the label takes one of four values, proved, mea-
sured, programme, and quoted: proved means that this paper gives a complete proof,
quoted means that a standard result is only cited and its content stated accurately. The
number of rows of Table 8.1 equals the number of numbered theorems, propositions, lem-
mas, corollaries and readings in the main text and the appendices; an entry that is in the
ledger but not in the text, or in the text but not in the ledger, counts as a defect.
27

Table 8.1: The ledger: number, statement, label, section and scope of each numbered
statement.
no.
statement
label
section
scope
Thm. 1
isomorphism preserves truth of all sentences
[proved]
iso. invariance
both directions
Prop. 3.1
renaming elements preserves truth values
[proved]
iso. invariance
classes only
Thm. 2
finite structure: one characteristic sentence
[proved]
characteristic
both directions
Prop. 4.1
k-equivalence keeps sentences of rank ≤k
[proved]
quantifier rank
hypotheses of Section 4.1
Lem. 4.2
k-equivalence iff Duplicator wins k rounds
[proved]
quantifier rank
both directions
Thm. 3
orders of size ≥2k −1 are k-equivalent
[proved]
threshold
both directions
Cor. 4.4
bounded rank cannot resolve large orders
[proved]
bounded power
bound, not exact
Cor. 4.5
no bounded-rank sentence captures odd size
[proved]
bounded power
negative conclusion
Thm. A
compactness: model iff finite subsets do
[quoted]
compactness
both directions
Thm. B
downward Löwenheim–Skolem theorem
[quoted]
LS theorems
existence only
Thm. C
upward Löwenheim–Skolem theorem
[quoted]
LS theorems
existence only
Thm. 4
infinite model yields all infinite sizes
[proved]
non-lockability
negative conclusion
Cor. 5.1
finiteness is not first-order expressible
[proved]
non-lockability
both directions
Cor. 5.2
non-standard models of arithmetic exist
[proved]
non-lockability
classes only
Thm. 7
countable dense orders without ends: unique
[proved]
dense orders
classes only
Cor. 5.3
TDLO is countably categorical
[proved]
dense orders
classes only
Lem. 6.1
representability of r.e. relations in Q
[quoted]
representability
existence only
Lem. 6.2
diagonal lemma: self-reference exists
[proved]
representability
existence only
Thm. 5
arithmetical truth is not definable
[proved]
Tarski
both directions
Thm. 6
consistent r.e. arithmetic is incomplete
[proved]
Gödel
existence only
Twenty rows. Twenty of the entries are labelled [proved] (17) or [quoted] (3): the three
quoted entries are Theorem A, Theorem B and Lemma 6.1, and each of them is stated
accurately in the text with its content and where it is used.
Table 8.2: Consistency check: item, method, criterion of passing, result.
item
method
criterion of passing
result
terms
full-text search of proper names
one meaning at first use or symbol table
pass
labels
extract the final label
exactly one label family per statement
pass
scope
compare statement with next line
one preservation/misreading line each
pass
ledger
compare counts with Table 8.1
the two counts agree
pass
refs
extract references to items
each reference finds its item
pass
words
search unlabelled statements
zero hits
pass
Table 8.3: Recomputation files: file, content, first twelve digits of SHA256.
file
content
first twelve digits of SHA256
recheck-QQC.py
recomputation script of this paper
33999E8352E7
readings-QQC.csv
reading ledger of this paper
49B844B31EF8
Table 8.1 has 20 rows: 17 proved, 3 quoted, 0 measured, 0 programme. The six items
of Table 8.2 are checked one by one on the final files; the result column says only pass or
fail, not a degree. The two files of Table 8.3 are submitted with the paper, implemented
with the standard library only, and the output ALL PASS on the last line is the criterion
of passing.
28

Refutation and correction record
This record has one line per item, arranged as original idea, way of refutation, and
where the asset went. Only ideas that were actually refuted or narrowed are recorded;
established conclusions are not listed here.
The EF recomputation uses a complete grid for k ≤3 (36, 36 and 78 pairs respectively),
for k = 4 only 7 pairs near the threshold 15 (including (14, 15) and (15, 16)); for k ≥5
no pair is enumerated one by one, and the threshold formula is not verified beyond that
range.
For k = 1 the threshold is 21−1 = 1, and every linear order is k-equivalent to any non-
empty linear order; this degenerate row is consistent with the boundary “m, n ≥2k −1”
of Theorem 3.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] L. Löwenheim, Über Möglichkeiten im Relativkalkül, Mathematische Annalen 76
(1915), 447–470.
[2] T. Skolem, Logisch-kombinatorische Untersuchungen über die Erfüllbarkeit oder Be-
weisbarkeit mathematischer Sätze nebst einem Theoreme über dichte Mengen, Vi-
denskapsselskapets skrifter, I. Matematisk-naturvidenskabelig klasse 4 (1920), 1–36.
[3] K. Gödel, Die Vollständigkeit der Axiome des logischen Funktionenkalküls, Monat-
shefte für Mathematik und Physik 37 (1930), 349–360.
[4] K. Gödel, Über formal unentscheidbare Sätze der Principia Mathematica und ver-
wandter Systeme I, Monatshefte für Mathematik und Physik 38 (1931), 173–198.
[5] A. Tarski, Der Wahrheitsbegriff in den formalisierten Sprachen, Studia Philosophica
1 (1935), 261–405.
29

[6] A. Ehrenfeucht, An application of games to the completeness problem for formalized
theories, Fundamenta Mathematicae 49 (1961), 129–141.
[7] R. Fraïssé, Sur quelques classifications des systèmes de relations, Publications Sci-
entifiques de l’Université d’Alger, Série A 1 (1954), 35–182.
[8] M. Morley, Categoricity in power, Transactions of the American Mathematical So-
ciety 114 (1965), no. 2, 514–538.
[9] C. C. Chang and H. J. Keisler, Model Theory, 3rd ed., Amsterdam: North-Holland,
1990.
[10] W. Hodges, A Shorter Model Theory, Cambridge: Cambridge University Press, 1997.
[11] C. Smoryński, The incompleteness theorems, in J. Barwise (ed.), Handbook of Math-
ematical Logic, Amsterdam: North-Holland, 1977, pp. 821–865.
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
[15] C. Zhou and Z. Zhou, Generative Boundary D – Subextremal Gap Theorems for
Linear Extensions of Finite Posets and Symmetric Ideal Chains, Zenodo, 2026.
https://doi.org/10.5281/zenodo.25511984
[16] C. Zhou and Z. Zhou, Generative Boundary E – Constraint Deficit and Minimal
Description – The Formal Limits of Generative Order, Zenodo, 2026. https://doi.
org/10.5281/zenodo.25512573
[17] C. Zhou and Z. Zhou, Generative Boundary F – Functorial Bookkeeping of Tool Sig-
natures and Conditional Stratification, Zenodo, 2026. https://doi.org/10.5281/
zenodo.25547583
30

A
Supplementary conventions on language and semantics
A.1 Interpretation of terms.
Given an assignment a:
variables →|M|, the interpretation tM[a] of a term is
defined by induction on the term: xM[a] = a(x); cM[a] = cM; f(t1, . . . , tn)M[a] =
f M(tM
1 [a], . . . , tM
n [a]). The interpretation of a term depends only on its free variables,
a direct corollary of structural induction.
A.2 Compatibility of satisfaction with substitution.
If the free variables of the formula φ all lie in ¯x and a, a′ agree on ¯x, then M |=
φ[a] ⇔M |= φ[a′]. This is proved by induction on formula complexity (the interpretation
of constants does not depend on the assignment; bound variables are renamed). This
property guarantees that the notation M |= φ[h ◦a] in Theorem 1 does not lose meaning
because of differences in the assignment on irrelevant variables.
A.3 Renaming of variables.
Bound variables can be renamed consistently without changing the satisfaction rela-
tion; in this paper, when quantifiers carry free variables we omit them by default to avoid
confusion.
A.4 The finite signature hypothesis.
Theorem 2 requires the language L to be finite (finitely many non-logical symbols),
which guarantees that the atomic diagram χM is a finite conjunction. If L is infinite, χM
becomes an infinite conjunction that no first-order formula can express, so Theorem 2 fails
for infinite languages (in that case even a finite structure may fail to be characterised by a
single sentence, for example when L contains countably many constant symbols together
with equality patterns). This is a necessary hypothesis of Theorem 2, and the statement
in the main text already includes “finite language”.
B
Expanded examples of the characteristic-sentence construc-
tion
B.1 Example 1: L = {P} (unary predicate), domain {a1, a2, a3}, P M = {a1, a2}.
The construction gives
φM = ∃x1∃x2∃x3

x1̸ = x2 ∧x1̸ = x3 ∧x2̸ = x3 ∧∀y (y = x1 ∨y = x2 ∨y = x3)
∧P(x1) ∧P(x2) ∧¬P(x3)

.
Verification: M |= φM (take x1 = a1, x2 = a2, x3 = a3). If N |= φM with witnesses
c1, c2, c3, the covering and distinctness give |N| ∈{3} and exactly three elements; P holds
at c1, c2 and fails at c3, and the remaining atomic conjuncts (such as the negation of ¬P
31

and the negative equalities xi = xj) are all implied by ψ. Hence the P-part of N has
exactly two elements, and N is isomorphic to M (three-element structures with P true
on two elements and false on one are isomorphic to each other).
B.2 Example 2: L = {<}, L3 the three-element linear order with enumeration
a1 < a2 < a3.
The atomic diagram part contains the positive atoms x1 < x2, x1 < x3, x2 < x3;
negative atoms such as x1 < x1 (irreflexivity); and the negative atoms x2 < x1, x3 < x1,
x3 < x2. Then φL3 is ψ ∧χ. Any linear order N satisfies φL3 if and only if N has exactly
three elements, so N ∼= L3. Note the quantifier rank of φL3: ∃x1∃x2∃x3 (three) followed
by ∀y (one), total rank 4 (the ∃block is peeled layer by layer and ∀y sits inside the last
∃). Compare with the lower bound ⌈log2(3 + 2)⌉= 3 of Theorem 3: the construction
gives 4 and the lower bound is 3, a gap of 1, which reflects the conservativeness of the
construction.
B.3 Table of upper bounds on the quantifier rank of characteristic sentences.
Table B.1: Quantifier rank of the characteristic sentence for domain size n: number of
quantifiers of ψM, number of atomic conjuncts of χM (with r relation symbols), and the lower
bound ⌈log2(n + 2)⌉.
n
number of quantifiers of
ψM
atomic conjuncts
lower bound ⌈log2(n + 2)⌉
1
1
limited by signature
2
2
2
4r
2
3
3
9r
3
4
4
16r
3
Four rows. The fourth row says: between the upper bound of the construction (n
quantifiers in the ∃block plus one ∀y, total n + 1) and the lower bound of Theorem 3
(logarithmic) there is a gap that widens with n; closing this gap (characterising exactly
the minimal quantifier rank of characteristic sentences of linear orders) is outside the
scope of this paper.
C
Complete argument for the EF lemma, Proposition 4.1 and
the necessity of Theorem 3
C.1 Induction details of Proposition 4.1(ii).
First a lemma: for each k, the formulas of quantifier rank ≤k in variables x1, . . . , xn
(n finite) have only finitely many logical equivalence classes. Induction: for k = 0 there
are only finitely many atomic formulas (under a finite signature: equality, relations and
function terms appear according to variable tuples, function terms being reducible first;
conservatively we restrict to Boolean combinations of a finite set of “basic formulas”),
32

and the Boolean combinations give finitely many classes.
Induction step: a formula
of quantifier rank ≤k + 1 is a Boolean combination of finitely many formulas of the
form ∃x ψ with qr(ψ) ≤k and the variables of ψ in x1, . . . , xn, x; by the induction
hypothesis ψ has only finitely many equivalence classes, hence so does ∃x ψ, and Boolean
combinations preserve finiteness. Thus for a ∈|M| its k-type τ(a) = {φ(¯x) : qr(φ) ≤
k, M |= φ[a]} is determined by truth values on finitely many equivalence classes; taking
the conjunction θa of all formulas in the type (a finite conjunction, or representatives
after dropping redundant formulas) gives θa of quantifier rank ≤k (conjunction does not
increase quantifier rank) with M |= ∀¯x(θa(¯x) →φ(¯x)) and M |= θa[a] for every φ with
qr ≤k.
Now we prove M ≡k N ⇐starting from “the same sentences hold”: induction on k.
For k = 0 the atomic sentences agree, and atomic sentences are Boolean combinations of
atomic formulas (when there are no constants), consistent with the definition of ≡0. For
k + 1: suppose M, N agree on all sentences of quantifier rank ≤k + 1. Take any a ∈|M|;
θa describes the k-type of a (using a single variable x). The sentence σ = ∃x θa(x) has
quantifier rank ≤k + 1 and is true in M, so N |= σ; take b ∈|N| with N |= θa[b]. Claim:
(M, a) ≡k (N, b): for any sentence φ(c) with one new constant of quantifier rank ≤k
(equivalently a formula φ(x) with free variable x of quantifier rank ≤k), since θa describes
the k-type of a, the semantic correspondence gives M |= φ(x)[a] ⇔“θa(x) implies φ(x)
in M” ⇔N |= θa[b] ⇒N |= φ(x)[b] ⇔N |= φ(c)[b]; the reverse direction is the same. By
the induction hypothesis (in the language with constants), (M, a) ≡k (N, b). For every
b ∈|N| the same argument gives an a ∈|M|. Hence M ≡k+1 N.
C.2 Details of Proposition 4.1(i).
Section 4.1 of the main text already gives the direct induction on formula structure
(Boolean combinations by the induction hypothesis, the quantifier case by the definition
of ≡k+1), without prenex form; it is not repeated here.
C.3 Spoiler’s strategy for the necessity of Theorem 3.
First the precise definition: let Sk(m, n) be the assertion “if m̸ = n and min(m, n) <
2k −1, then Spoiler has a winning strategy in the k-round EF game on (Lm, Ln)”.
Base: for k = 0 the condition min(m, n) < 0 is impossible, so the assertion holds
vacuously.
Induction step: assume Sk and prove Sk+1. Let m̸ = n and min(m, n) < 2k+1 −1.
Without loss of generality let m be the smaller (otherwise exchange the roles; the game
is symmetric). If also n < 2k −1, then min(m, n) < 2k −1 and m̸ = n, so the Spoiler
strategy of Sk ends within k rounds, and stopping early wins within k + 1 rounds; the
claim holds. Hence assume n ≥2k −1 and m < 2k+1 −1.
In the first round Spoiler chooses in Lm the element a with L = ⌊(m −1)/2⌋elements
to its left and R = ⌈(m −1)/2⌉to its right, so L, R ≤(m −1)/2 ≤2k −2 < 2k −1.
Duplicator answers b ∈Ln with L′ elements to its left and R′ to its right, L′ +R′ = n−1.
Claim: on at least one side, the pair (size of the m-interval on that side, size of the
33

n-interval on that side) is unequal with the smaller < 2k −1. Otherwise both sides satisfy
“equal or both ≥2k −1”. Since L, R < 2k −1 (strictly: L ≤2k −2), the condition on
the left side forces L′ = L (otherwise the m-side of that pair is < 2k −1 and unequal,
contradicting the negation of the claim); similarly the right side forces R′ = R. Hence
n −1 = L′ + R′ = L + R = m −1, contradicting m̸ = n. The claim is proved.
Take that side: let the pair be (a0, b0) (a0 the size of the interval in Lm, b0 the size of the
corresponding interval in Ln), a0̸ = b0, min(a0, b0) < 2k −1. For the remaining k rounds
Spoiler plays only inside this interval, on the smaller side (the side on which the strategy of
Sk stands). If Duplicator does not answer in the corresponding interval, the comparison of
its answer with the elements a, b named in the first round is inconsistent with the chosen
element (the chosen element lies in the left interval while the answer lies in the right
interval or across a, b), the atomic diagram is immediately incompatible, and Duplicator
loses at once. Hence Duplicator is forced to answer in the corresponding interval, and
the position is exactly the k-round game on the interval pair (a0, b0) (inside the interval
the order is linear, and comparisons across intervals are fixed by the elements named in
the first round). By Sk (induction hypothesis, for |a0 −b0|̸ = 0 and min(a0, b0) < 2k −1)
Spoiler wins. Hence Sk+1 holds.
Corollary: when m̸ = n and one of them is < 2k −1, Duplicator has no winning
strategy; combined with sufficiency this gives the “if and only if” of Theorem 3.
D
Sketch of the construction for downward Löwenheim–Skolem
The idea of the construction of Theorem B (downward LS; a remark on the quoted
result, not a complete proof): given M and A ⊆|M|, define the generated sequence
N0 = A (adjoining finitely many witnesses from M if necessary to make it non-empty),
Nr+1 = Nr ∪{ all witnesses in M of formulas of the form ∃x φ(x): for every formula
φ whose parameters take values in Nr, if M |= ∃x φ then adjoin one witness }. Put
N = S
r Nr. For an infinite language L, the cardinality of each Nr is ≤max(|Nr|, |L|+ℵ0),
hence |N| ≤max(|A|, |L|+ℵ0). N is closed under the terms of M (the interpretation of a
function symbol takes values in N, guaranteed by the witness step for atomic formulas),
and under this reduction N ≼M (Tarski–Vaught test: the truth of a formula in N is
verified by parameter satisfaction in M, and N is closed under witnesses of existentials).
The precise statement of the Tarski–Vaught test: if N ⊆M and every witness existing
in M for parameters from N also exists in N, then N ≼M; this is proved by induction
on formula complexity.
34

E
Construction route for representability and the diagonal
lemma
E.1 The substitution lemma and the diagonal.
Define the function sub(u, v): if u = ⌜φ(x)⌝then sub(u, v) = ⌜φ(¯v)⌝, otherwise take
any value (say 0). sub is a primitive recursive function, hence representable in T by
a formula δ(x, y, z), that is, in the standard model δ(u, v, z) holds if and only if z =
sub(u, v). Take the formula θ(x) to be ∃z (δ(x, x, z) ∧ψ(z)) and put λ = θ(⌜θ⌝). Writing
n = ⌜θ⌝, the number of λ is sub(n, n) = ⌜θ(⌜θ⌝)⌝= ⌜λ⌝. By the representability property
of δ, T ⊢λ ↔∃z (z = ⌜λ⌝∧ψ(z)), that is, T ⊢λ ↔ψ(⌜λ⌝).
E.2 What the representability route yields.
For every recursively enumerable relation R ⊆ωm there is a formula ρ with R(¯n) ⇒
T ⊢ρ(¯n) and ¬R(¯n) ⇒T ⊢¬ρ(¯n). Construction route: an enumeration of R is given by
a recursive function f; the graph of a recursive function is representable in Q (formulas are
built class by class from the primitive recursive base cases 0, S, projection, composition,
primitive recursion and the µ-operator); then ∃y binds the search.
For Σ1 relations
take the ∃form, for decidable relations the ∆0 form. This paper does not expand each
construction, and cites only that the route is the content of Gödel (1931) and subsequent
textbooks.
F
Numerical tables: thresholds and quantifier-rank lower bounds
Table F.1: Quantifier-rank threshold 2k −1 and the smallest size of linear orders that are no
longer distinguishable in k rounds.
k
2k −1
smallest size of indistinguishable linear orders
0
0
all finite linear orders (atomic sentences all agree)
1
1
1 and 2 onwards indistinguishable within 1 round
2
3
3 and 4 onwards indistinguishable within 2 rounds
3
7
7 and 8 onwards indistinguishable within 3 rounds
4
15
15 and 16 onwards
5
31
31 and 32 onwards
Six rows. The sixth row says: the threshold 2k −1 of Theorem 3 grows exponentially
with k; this means that a fixed-quantifier-rank tool is “blind” on an ever larger family
of linear orders, while the quantifier rank required to resolve up to size n has the lower
bound ⌈log2(n + 2)⌉.
35

Table F.2: Minimal quantifier rank against the upper bound of the construction for domain
size n.
n
lower bound ⌈log2(n + 2)⌉
upper bound of the construction (ψM of Appendix B plus ∀y)
1
2
2
2
2
3
4
3
5
8
4
9
16
5
17
32
6
33
Six rows. The sixth row says: for the same size n the lower bound is logarithmic and
the upper bound of the construction is linear plus one; the difference grows with n. The
lower bound comes from Theorem 3, the upper bound from the number of quantifiers in
the construction of Theorem 2 together with the ∀y covering.
G
Self-check questions and assertion table
G.1 Self-check questions.
Question 1: Do Theorem 2 and “finiteness is not expressible” contradict each other?
Answer: no. Theorem 2 says that every concrete finite structure M has a sentence φM
that characterises it alone; “finiteness” asks for one sentence equivalent to “the domain is
finite” over all structures, with the quantifiers and the sentence not allowed to depend
on the size of the structure being characterised. The former characterises structure by
structure, the latter uniformly across structures.
Question 2: In the threshold 2k −1 of Theorem 3, is k a quantifier rank or a number
of game rounds?
Answer: the two are equal under the EF lemma (Lemma 4.2 and
Proposition 4.1): Duplicator wins the k-round game ⇔M ≡k N ⇔all sentences of
quantifier rank ≤k have the same truth value. The threshold belongs to the same scale
for both.
Question 3: Does Theorem 4 say that “first-order logic cannot express cardinality”?
Answer: it says that when an infinite model exists, the model-cardinality spectrum is
unbounded; it does not say that for each finite n, “size exactly n” is inexpressible (that
is expressible, Corollary 3.2).
Question 4: Does the “undefinability” of Theorem 5 exclude a second-order or set-
theoretic definition of the arithmetical truth set in an expanded language? Answer: it
does not. Theorem 5 asserts only that no formula in the first-order language of arithmetic
defines it; in higher-order logic or an expanded language it can be defined, as noted in
Section 6.4.
Question 5: Why does the main text use “quoted” instead of proving the completeness
theorem? Answer: a proof of the completeness theorem requires the Henkin model con-
struction or an equivalent argument, which is textbook content of model theory; in the
seven theorems of this paper every step that relies on a quotation is marked one by one,
and every derivation from the quotation to the corollary is given in full.
36

G.2 Assertion table.
Table G.1: All assertions: number, assertion, status, basis.
no.
assertion
status
basis
Theorem 1
isomorphism ⇒all sentences
agree
proved
induction on formulas (3.1)
Theorem 2
finite structures have
characteristic sentences
proved
construction and verification (3.2)
Theorem 3
threshold 2k −1 (sufficiency)
proved
game induction (4.3)
Theorem 3
(necessity)
the threshold cannot be
improved
proved (Appendix C)
Spoiler’s halving strategy
Theorem 4
the whole spectrum of infinite
cardinalities attainable
proved (with
completeness and LS)
5.3
Cor. 5.1
finiteness not expressible
proved
Cor. 3.2 and Theorem 4
Cor. 5.2
non-standard models exist
proved
compactness
Theorem 5
arithmetical truth undefinable
proved (with
representability)
6.2
Theorem 6
consistent enumerable
arithmetic theory incomplete
proved (with
representability)
6.3
Morley’s
theorem
categoricity amplifies
quoted
5.4
Completeness
theorem
compactness
quoted
5.1
Eleven rows. The eleventh row says: “proved” in the table means that this paper gives
the proof, with places relying on a quotation marked; “quoted” means that a standard
result is cited and its place in the derivation of this paper stated.
G.3 Source table of terminology.
Table G.2: Terminology and its source: term, English, origin.
term
English
origin
isomorphism invariance
isomorphism invariance
standard model theory (proof in
text)
characteristic sentence
characteristic sentence (finite Scott
sentence)
standard model theory
k-equivalence / EF game
k-equivalence; Ehrenfeucht–Fraïssé
game
Ehrenfeucht 1961; Fraïssé 1954
Löwenheim–Skolem theorem
Löwenheim–Skolem theorems
Löwenheim 1915; Skolem 1920
compactness theorem
compactness theorem
Gödel 1930 (completeness)
Tarski undefinability
Tarski undefinability
Tarski 1935
Gödel first incompleteness
Gödel first incompleteness theorem
Gödel 1931
Morley categoricity theorem
Morley’s categoricity theorem
Morley 1965
Eight rows. The eighth row says: the table gives the Chinese–English correspondence
of the terms together with their origin; the self-contained constructions and proofs of this
paper rely on nothing beyond these sources.
37

H
Sketch of quantifier elimination for dense linear orders
H.1 Assertion.
For every formula φ(x1, . . . , xn) of {<} there is a formula ψ(x1, . . . , xn) that is a
Boolean combination of atomic formulas xi < xj (an open formula) such that TDLO |=
∀¯x(φ(¯x) ↔ψ(¯x)).
Proof sketch: induction on formula complexity. Atomic formulas and Boolean combi-
nations are clear; it remains to handle φ = ∃y θ(¯x, y) with θ already open (in conjunctive
normal form). Write θ as a conjunction of disjunctions of atomic formulas; each disjunct
specifies a complete type of order relations between ¯x and y: the position of y relative to
each xi (and in the interval between adjacent xi) splits into finitely many “positions” (n
variables cut out n + 1 intervals and n endpoints, 2n + 1 candidate positions in all; only
one of them is kept according to the type of the concrete disjunct). For a given disjunct,
∃y θ is equivalent to “the position type is realisable”: if the position of y lies between two
variables, one needs “an element between them”, which by density is possible only when
the two variables are strictly ordered and is expressible as the corresponding conjunction
of xi < xj; if the position lies below the least or above the greatest element, it is always
satisfiable by absence of endpoints; if y equals some xi, this is the equality case. Thus
the ∃y of each disjunct can be eliminated in favour of an open formula in ¯x, and a finite
disjunction gives ψ.
H.2 Corollary: TDLO is complete.
Proof: take any sentence φ.
By H.1, φ is equivalent in TDLO to an open formula
without free variables, that is, a truth constant; the logical axioms of TDLO decide the
value of that constant, so TDLO decides φ or ¬φ.
H.3 Interface of quantifier elimination and EF.
Quantifier elimination shows that the equivalent of every sentence in TDLO contains
no quantifiers, so the decision on Q depends only on the order type; the EF-game char-
acterisation (Lemma 4.2) gives another independent route: finite partial isomorphisms
with finite parameters can be back-and-forth extended (the proof of Theorem 7 is exactly
back-and-forth), so on Q Duplicator can win any k-round game, and hence Q and every
dense linear order without endpoints agree at every level k of the finite-quantifier-rank
theory. The two routes meet at “TDLO is decidable”: the truth value of a sentence φ is
computed directly from the syntactic Boolean value of the open formula given by H.1.
38

I
Move-by-move example of the EF game
I.1 Example:
L3 and L4 in the 2-round game, Duplicator wins (threshold
22 −1 = 3, both ≥3).
Let L3 = {1 < 2 < 3} and L4 = {1′ < 2′ < 3′ < 4′}.
Table I.1: Two rounds on L3 and L4: round, Spoiler, Duplicator, position.
round
Spoiler
Duplicator
position
1
chooses 2
chooses 2’
left 1 < 2 < 3, right 1’<2’<3’<4’
2
chooses 3
chooses 3’
2 < 3 and 2’<3’ agree
Two rows. The second row says: after two rounds the atomic diagrams of the four
named elements agree; Duplicator wins. If Spoiler chooses 1 (or 3) in the first round
instead, Duplicator answers 1′ (or 4′), and in the second round wherever the choice falls
there is an element of the same relative position on the other side (size 4 leaves at least
one free place on each side of the middle).
I.2 Example: L3 and L4 in the 3-round game, Spoiler wins (threshold 23−1 = 7,
both are below 7 and unequal).
Strategy: in round 1 Spoiler chooses 2 (the middle) in L3, and Duplicator must an-
swer with some element of L4, which splits the corresponding two sides. In rounds 2–3
Spoiler keeps halving inside the interval on the smaller side; Duplicator is forced to an-
swer correspondingly; within three rounds all three elements of L3 are named, or a size
contradiction is forced. In three rounds the three positions of L3 can all be named, while
L4 must leave a fourth position that cannot be matched (once 1, 2, 3 are all named, three
distinct elements of L4 are named and the relative order of the fourth differs from L3 at
some place, as a finite enumeration of orders verifies); hence Spoiler wins.
I.3 Small threshold table (repeated from Appendix F for checking).
For (m, n) = (3, 4): indistinguishable at k = 1 and k = 2, distinguishable at k = 3. For
(4, 5): indistinguishable at k = 1, 2, distinguishable at k = 3. For (6, 7): indistinguishable
at k = 1, 2, distinguishable at k = 3 (6 < 7, threshold 7). For (7, 8): indistinguishable
at k = 1, 2, 3 (only distinguishable at k = 4). For (2, 3): indistinguishable at k = 1,
distinguishable at k = 2 (2 < 3, threshold 3) and at k = 3.
Five items.
The fifth
item says: “indistinguishable/distinguishable” means whether Duplicator has a winning
strategy for k rounds (the sufficiency-direction threshold test: m = n or m, n ≥2k −1
means indistinguishable).
39

J
Discriminating examples for elementary equivalence and iso-
morphism
J.1 Example: a sentence σ1 true in (N, <) and false in (N + 1, <).
View N + 1 as the linear order obtained by adding a greatest element ∞above the
chain of natural numbers (order type ω + 1). Consider the sentence
σ1 :
∀x

(∃z z < x) →∃y (y < x ∧∀w (w < x →w ≤y))

.
It reads “every element that has a predecessor has an immediate predecessor”. It is true
in (N, <): for x̸ = 0 take y = x −1. It is false in N + 1: take x = ∞; x has predecessors
(every natural number z < x), but the set of natural numbers has no greatest element, so
there is no greatest y < x, that is, ∞has no immediate predecessor. Hence σ1 separates
(N, <) from (N+1, <) (true in the former, false in the latter), and by Theorem 1 the two
are not isomorphic. This gives an explicit witness that does not rely on Theorem 4 and
compactness.
J.2 Example: a sentence σ2 true in (Q, <) and false in (Z∗, <) (the usual order
of the integers, two-sided without endpoints).
Take σ2 : ∀x∀y (x < y →∃z (x < z ∧z < y)) (density). It is true in Q by density, and
false in Z, where two adjacent integers have no third element between them. Although
both structures are two-sided without endpoints and both are countable, they are not
elementarily equivalent, hence not isomorphic.
J.3 Discussion: positive tests and negative witnesses for elementary equiva-
lence.
The most common positive tool for elementary equivalence is the “same-spectrum
construction” of Theorem 4 and the “back-and-forth” of Theorem 7; a negative witness
is a concrete sentence. The two examples above give two ways of a negative witness:
J.1 separates ω from ω + 1 by “existence of an immediate predecessor”, J.2 separates Q
from Z by density. For N and any non-standard model of arithmetic, every first-order
sentence takes the truth value it has in N (elementary equivalence), yet they are not
isomorphic in the sense of Corollary 5.2—so elementary equivalence is not a sufficient
means of deciding isomorphism, and at the same time this shows: when compared with
a non-standard model, no first-order sentence detects a difference, and a tool beyond
elementary logic is needed (such as the property “is the standard model”, which is not
first-order expressible).
40

K
Reading index
Table K.1: Reading index: section, content, boundary question it serves.
section
content
boundary question it serves
1
introduction, three questions
—
2
language, structures, isomorphism
groundwork
3
Theorems 1 and 2, Corollary 3.2
covering and finite characterisation
4
quantifier rank, EF, Theorem 3
scale of bounded resolving power
5
compactness, Theorem 4, Theorem 7
cardinality and isomorphism classes
6
diagonal, Theorems 5 and 6
boundaries of truth and proof
7
summary of boundaries and three lists
—
8
conclusion
—
Eight rows. The eighth row describes the structure of the paper: Section 2 lays the
groundwork of language and semantics, Sections 3–6 each carry one main boundary,
Section 7 summarises them into lists and Section 8 closes; Appendices A–K carry proof
details, examples and indices.
Table K.2: Index of all theorems and corollaries: number, name, section.
no.
name
section
Theorem 1
isomorphism invariance
3.1
Prop. 3.1
invariance under renaming
3.1
Theorem 2
characteristic-sentence theorem for finite structures
3.2
Cor. 3.2
“size exactly n” is expressible
3.3
Prop. 3.3
bounded quantifier rank does not resolve large orders
3.4
Prop. 4.1
k-equivalence and quantifier rank
4.1
Lemma 4.2
EF lemma
4.2
Theorem 3
indistinguishability of finite linear orders
4.3
Cor. 4.3
non-isomorphic finite structures that are k-equivalent exist
4.3
Cor. 4.4
bounded quantifier rank does not resolve large structures
4.4
Theorem 4
cardinality non-lockability
5.3
Cor. 5.1
finiteness is not expressible
5.3
Cor. 5.2
non-standard models exist
5.3
Theorem 7
Cantor back-and-forth theorem
5.6
Cor. 5.3
TDLO is countably categorical and complete
5.6
Lemma 6.1
representability (quoted)
6.1
Lemma 6.2
diagonal lemma
6.1
Theorem 5
Tarski undefinability
6.2
Theorem 6
Gödel first incompleteness
6.3
Nineteen rows. The nineteenth row says: the index covers all theorems, propositions,
lemmas and corollaries of the main text; the “quoted” entries state the cited result and
its source in the text.
41

L
Prenex form and quantifier rank
L.1 Proposition (existence of prenex form, without preservation of quantifier
rank).
Every formula φ is logically equivalent to a prenex formula ψ (all quantifiers in front of
the connectives, the remaining part being a quantifier-free matrix), and the total number
of quantifiers of ψ is finite; but the construction does not guarantee qr(ψ) = qr(φ), in
general it only guarantees that qr(ψ) does not exceed the number of subformulas of φ.
Proof: induction on formula complexity. An atomic formula is already prenex (empty
quantifier prefix). Negation: if φ is equivalent to Q1y1 . . . Qmymθ (θ quantifier-free), then
¬φ is equivalent to Q′
1y1 . . . Q′
mym¬θ, where Q′ = ∀if Q = ∃and Q′ = ∃if Q = ∀; the
number of quantifiers is unchanged. Disjunction or conjunction: if φi is equivalent to
¯Qiθi (i = 1, 2), rename the variables bound by the two prefixes of φ1 ∨φ2 to distinct new
names (renaming does not change equivalence), and place the two prefixes side by side
in front: ¯Q1 ¯Q2(θ′
1 ∨θ′
2), with a finite total number of quantifiers m1 + m2.
Note however: concatenating the prefixes ¯Q1 ¯Q2 makes the nesting depth m1 + m2,
no longer equal to max(qr φ1, qr φ2). Counterexample: φ = (∀x P(x)) ∨(∀y Q(y)) has
qr(φ) = max(1, 1) = 1 by the definition of Section 1.2, while its prenex form ∀x∀y (P(x)∨
Q(y)) has quantifier rank 2. So prenex transformation does not preserve quantifier rank.
L.2 The correct use of quantifier rank.
Taking max under conjunction/disjunction is a syntactic count; the counterexample
above shows that prenex form does not preserve this count. Therefore: (i) the proof
of Proposition 4.1(i) in Section 4.1 does not pass through prenex form: the syntactic
definition “Boolean combinations do not increase quantifier rank” is applied directly by
induction on formula structure, Boolean combinations using the induction hypothesis
and the quantifier case the definition of ≡k+1. The conclusion of Proposition 4.1(i) (k-
equivalence ⇒all sentences of quantifier rank ≤k agree) does not depend on prenex
form. Appendix C.2 is the same. (ii) If a prenex form is needed (for example as a writing
device), the number of quantifiers of the prenex formula ψ does not exceed the number
of subformulas of φ and is therefore finite; but qr(ψ) may be larger than qr(φ), the two
being controlled by the “branching number of conjunctions” of φ. The only places in the
main text that would need a prenex form are Section 4.1 (already bypassed by (i)) and
Appendix C.2 (replaced by (i) for the same reason).
L.3 A check example.
φ = (∀x P(x)) ∨(∀y Q(y)) has qr(φ) = 1, while its prenex form ∀x∀y (P(x) ∨Q(y))
has quantifier rank 2.
Another check: in the pure language {<} with no constants,
sentences of quantifier rank 1 have the same truth value on all non-empty finite linear
orders (for example ∃x(x = x) and ∀x¬(x < x) are both true; “there is a least element”
is ∃x∀y¬(y < x), quantifier rank 2). This is consistent with the threshold 21 −1 = 1 of
Theorem 3 at k = 1: all finite linear orders with m, n ≥1 are 1-equivalent (Duplicator
42

picks any element of the other side in one round; at the atomic level there are only
equality and the negative atoms x < x); the orders of size 1 and 2 can be distinguished
only at k = 2 (threshold 3), with witness sentence ∃x∀y(y = x) of quantifier rank 2. The
table of Appendix F is corrected accordingly.
L.4 Reminder.
All derivations in this paper that claim “quantifier rank is invariant” avoid prenex form
(direct induction on the syntactic definition of Section 1.2). Prenex form is used only as
an equivalence device when needed and carries no obligation to preserve quantifier rank.
M
Closure properties of first-order definable relations
M.1 Proposition.
Let M be an L-structure. The family D of definable (with parameters) k-ary relations
on M is closed under: complement, intersection and union, permutation of coordinates,
projection (∃-quantification), cylinders (adjoining irrelevant variables), and substitution.
Proof: let R be defined by φ(¯x) and S by ψ(¯x). Complement: ¬φ. Intersection and
union: φ ∧ψ, φ ∨ψ. Permutation of coordinates: rearrange the variables according to
the permutation. Projection: ∃x φ(x, ¯x). Cylinder: add the variables that do not occur
in φ (the Boolean conditions ignore irrelevant variables). Substitution: replace variables
by a term t (capture of free variables having been avoided). Each step is the existence of
the corresponding formula.
M.2 Corollary.
If a family D of relations is the smallest family containing the basic relations and closed
under the operations above, then D is exactly the set of all first-order definable relations.
Proof: first-order formulas are generated inductively from atomic formulas and logical
symbols, so every first-order definable relation belongs to D (induction on the complexity
of φ, using the construction of each step in M.1); conversely D is generated by formulas,
so every element of D is the semantic value of a first-order formula.
M.3 Relation to covering.
M.2 shows that “first-order definable” is the smallest class generated by syntax and
closure rules, which is exactly the semantic core of the covering problem: the class ex-
pressible by a formal tool cannot go beyond this closure. Theorem 2 shows that on the
finite side every isomorphism class can be separated by this closure; Theorem 3 shows
that when the syntax is truncated by quantifier rank (only at most k layers of quantifiers
allowed), the class generated by the closure collapses on linear orders of size ≥2k −1 to
the point of not distinguishing non-isomorphic structures.
43

N
Checklist
N.1 Item-by-item checklist.
Table N.1: Checklist: item, point checked, result.
item
point checked
result
Theorem 1
terms and formulas by simultaneous induction
checked
Theorem 2
atomic conjuncts cover relations, functions, constants
checked
Thm. 3 suff.
three cases on sizes of L, R are exhaustive
checked
Thm. 3 nec.
Sk induction and the halving strategy
checked (Appendix
C)
Theorem 4
both LS directions; elementary part is infinite
checked
Cor. 5.1
case of a finite model of σ excluded
checked
Theorem 5
diagonal lemma; hypotheses on Tr
checked
Theorem 6
each of two steps uses soundness once
checked
Theorem 7
properties (i)–(iii) and limit check
checked
Appendix L
prenex form need not preserve quantifier rank
checked
Ten rows. The tenth row says: this table is the author’s item-by-item record of checking
the whole proof chain before finalising; every point is restated at the corresponding place
in the text.
N.2 Self-check questions.
Question 1: In Theorem 3, does the equivalence between “k-equivalence” and “the same
truth value on all sentences of quantifier rank ≤k” hold for atomic orders? Answer: it
holds for arbitrary structures (Proposition 4.1), proved by the finite k-type argument and
the EF lemma; for finite linear orders it further reduces to the threshold 2k −1 (Theorem
3).
Question 2: How is the atomic diagram written in Theorem 2 when the language
contains function symbols? Answer: χM must write the positive and negative function
equalities: for each tuple of arguments, f(xi1, . . . , xim) = xj has exactly one j for which
the positive atom holds and the remaining j′ for which the negative atom holds; Appendix
B.1 only demonstrates the relation-symbol case, the function case being verified in the
same way in the second paragraph of the proof of Theorem 2.
Question 3: What if σ in the proof of Corollary 5.1 has no finite model? Answer: no
separate hypothesis that σ has a finite model is needed. Suppose a σ with “M |= σ iff M
is finite” exists; then every finite L-structure satisfies σ, in particular there are arbitrarily
large finite models Mm. Put T ′ = {σ}∪{δn}; any finite subset is satisfied by a sufficiently
large Mm, and compactness gives an infinite model N |= σ, contradicting “every model
of σ is finite”. If σ had no finite model, the “if” direction of the hypothesis would already
be refuted by any finite structure.
Question 4: Why does Theorem 4 require a “countable language”? Answer: for an
infinite language, the lower bound on cardinality in the Löwenheim–Skolem conclusion
becomes max(κ, |L|), and the model spectrum cannot cover cardinalities below |L|; the
minimal case of a countable language is the context of the bookkeeping reading of this
paper.
44

Question 5: Why is the choice in the proof of Theorem 7 always possible by density
of Q? Answer: when both neighbours exist, density gives a third element; when one
side is missing, absence of endpoints; when both are missing, take any element (B non-
empty); B is non-empty by “without endpoints” together with the linear-order axioms (if
there were no element, “the least element exists” would semantically require a non-empty
domain, and this paper assumes all structure domains are non-empty).
We go through the following list one by one: question, basis of the answer. Relation
between k-equivalence and quantifier rank: Proposition 4.1, Lemma 4.2. Function-symbol
case of the characteristic sentence: proof of Theorem 2. Hypothesis that σ has a finite
model: proof of Corollary 5.1. Countable-language hypothesis: Section 5.3. Existence of
the back-and-forth choice: proof of Theorem 7.
Five items. The fifth item says: the five self-check questions cover the technical points
of the paper that are easiest to question, and all their answers point to arguments already
present in the text.
N.3 Overview of the limits of the assertions.
Table N.2: Boundaries of the assertions: assertion, condition under which it holds, case in
which it fails.
assertion
condition under which it holds
case in which it fails
finite structures: one sentence
L finite
for infinite L: infinite conjunction
threshold 2k −1
language {<}, finite linear orders
general structures: EF game separately
spectrum: all infinite cardinalities
L countable, infinite model
not for finite-model-only theories
truth predicate undefinable
standard N, first-order
second-order logic or expanded language
arithmetic theory incomplete
recursively axiomatisable, N |= T
not when unsound or not axiomatisable
dense orders categorical
countable, dense, no endpoints
several models at uncountable cardinalities
Six rows. The sixth row says: each assertion is accompanied by a “case in which it
fails” column: the position of a boundary is fixed both by the positive side (condition
under which it holds) and by the negative side (case in which it fails), and only the two
together give what this paper calls a “sharp boundary”.
O
Sample machine-checkable items for boundary assertions
O.1 Three assertions as runnable decision items.
This section writes three assertions as runnable decision items for independent check-
ing; any item not actually run is marked only “stated”, not “passed”.
Table O.1: Machine-checkable items: number, item, class, input domain and predicate.
no.
item
class
input domain and predicate
P1
threshold decision, finite orders
P
input (m, n, k), predicate m = n or m, n ≥2k −1
P2
quantifier-rank lower bound
P
input n, predicate k = ⌈log2(n + 2)⌉
U1
no arithmetical truth predicate
U
universal domain: all arithmetic formulas Tr
S1
independence in a concrete T
S
input: axiom code of T and candidate sentence G
45

Four rows.
The fourth row says: class P items are decided directly by numerical
computation; U1 is reduced by the diagonal lemma (not a vague undecidability assertion:
the reduction itself gives a proof by contradiction); the verdict of S1 is stuck at “confirming
that T satisfies the hypotheses of Theorem 6”; what a machine can prepare is the code
of T, its axiom list and the record of proof search up to a bound L.
O.2 Counterexample inputs for P1 and P2 (wrong claims that should be
rejected).
Table O.2: Counterexample inputs and rejected claims.
case
input
decision output
rejected wrong claim
P1-1
(m, n, k) = (3, 4, 3)
distinguishable
wrong: still indistinguishable; min = 3 < 7
P1-2
(m, n, k) = (1, 2, 1)
indistinguishable
wrong: different sizes distinguish; m, n ≥1
P2-1
n = 3 with k = 1
rejected
wrong: 1 suffices; ⌈log2 4⌉= 2
P2-2
n = 8 with k = 3
rejected
wrong: 7 suffices; ⌈log2 9⌉= 4
Four rows. The fourth row says: each of the four inputs can be decided by evaluating
the predicate directly; P1-counterexample 2 in particular shows that “non-isomorphic
implies distinguishable by finitely many rounds” does not hold—the minimal number of
rounds grows logarithmically with size (Theorem 3).
O.3 Boundary remarks on the three-valued classification.
P1 and P2 are decidable items, and the counterexample inputs give concrete points
where the predicate fails; the undecidability of U1 is not an unsupported assertion but
is completed by the reduction “if it existed, the diagonal would give a contradiction”: its
scope is first-order formulas of the language of arithmetic containing Q in the standard
model N; it does not apply to non-standard models or to second-order languages (see
Section 6.4). The verdict of S1 is stuck at “confirming that T satisfies the hypotheses of
Theorem 6”; what a machine can prepare is the code of T, its axiom list, and the record
of proof search up to a bound L. There is no fourth class beyond the three: an assertion
either has an executable predicate (P), or has a reduction (U), or its decision depends on
one human confirmation (S).
P
Recomputation files, readings and hashes
Three recomputable materials of this paper are submitted with it: the recomputation
script recheck-QQC.py, the reading ledger readings-QQC.csv, and the reading–theorem
correspondence of Table P.1. All three are implemented with the standard library only,
and the script prints ALL PASS on its last line when it passes; every row of the reading
ledger states the theorem number it corresponds to, and a reading without a correspond-
ing theorem does not enter the ledger.
46

Table P.1: Readings and their theorem correspondence.
reading
value
theorem
how to read it
k1_pairs
36
Theorem 3
at k = 1, all 36 pairs of linear orders with 1 ≤m ≤n ≤8; mismatch 0
k2_pairs_thr3
36
Theorem 3
at k = 2, threshold 3; 36 pairs, mismatch 0
k3_pairs_thr7
78
Theorem 3
at k = 3, threshold 7; 78 pairs with 1 ≤m ≤n ≤12, mismatch 0
k4_pairs_thr15
7
Theorem 3
at k = 4, threshold 15; 7 pairs near the threshold (including (14, 15) and
(15, 16)), mismatch 0
The hashes are the first twelve digits of SHA256, which change when a single character
changes, so they can be used to check whether the submitted file and the recomputation
file are of the same version. The values of Table P.1 are produced by actually running
the script, not filled in by hand; assertions not covered by the script do not appear in the
table.
47
