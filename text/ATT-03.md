Generative Boundary C - Second-Order Recursive
Types of Finite Labelled Linear Orders - Finite
Automata, the Classification of Singleton Types and
the Threshold for Pure Order
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 22, 2026
Abstract
This paper studies first-order logic with the order relation and unary predicates
over finite labelled linear orders, together with its quantifier rank. Let the alphabet
A have size m. For a word w and an integer k ≥0 define the recursive type Tk(w):
T0 is a single symbol, and Tk(w) collects all triples (a, Tk−1(u), Tk−1(v)) given by a
decomposition w = uav. We prove that two finite words satisfy the same sentences
of quantifier rank at most k exactly when Tk(w) = Tk(w′), and hence that for fixed
k and m the classes are finite, each class has a representative of shortest length,
and a word is isolated by a sentence of rank k exactly when its class is a singleton.
For the pure linear order m = 1 we prove the classical threshold: two non-empty
finite orders are equivalent in the k-round game exactly when their lengths are
equal or both lengths are at least 2k −1; the isolating quantifier rank of an order
of length n is exactly ⌊log2(n + 1)⌋+ 1. For m ≥2 we prove that no uniform tail
threshold exists, and we exhibit an explicit pair of words that a sentence of rank
2 separates while the sets of scattered subwords of length two do not. The new
part of the paper implements the recursive type of order two as an explicit finite
deterministic automaton: a state is a set of triples, and an input letter updates
it; a complete breadth-first search proves that over the binary alphabet there are
exactly 97 states of second order type, that the largest shortest length is 8, and
that the distribution by shortest length is 1, 2, 4, 8, 14, 22, 26, 16, 4. Exactly 19 of
these types are singletons, listed explicitly as the empty word, all words of length
one and two, all six words of length three in which both letters occur, and all six
words of length four in which each of the two letters occurs twice. Over the ternary
alphabet we prove that there are exactly 24826 states of second order type, that
the largest shortest length is 15, and that there are exactly 271 singleton types
with distribution 1, 3, 9, 24, 54, 90, 90; we also prove that over an arbitrary alphabet
every word in which each letter occurs at most twice is a singleton type. All finite
readings are verified by the self-contained program of the appendix. The paper also
gives an O(kn3) algorithm computing the type for fixed k, and states the boundary
conditions.
1

Keywords: finite labelled linear order; second order recursive type; EF equiva-
lence; finite automaton; singleton type; threshold for pure order
1
Introduction
First-order logic over finite linear orders is a meeting point of model theory and finite
model theory. The game characterisation established by Ehrenfeucht [1] and Fra¨ıss´e [2]
identifies quantifier rank with a finite round game: two finite structures satisfy the same
sentences of quantifier rank at most k exactly when the Duplicator has a winning strategy
in the k-round game. The classical textbooks [3, 4, 5, 6] treat the general model theoretic
and finite model theoretic framework systematically; Immerman [7] and Straubing [8]
discuss the connection between logic, automata and circuit complexity; Simon [9] studies
the piecewise testable languages, which are tied to subsequence equivalence. For finite
words a natural question is the following: with the quantifier rank k and the size m of the
alphabet fixed, how many k-equivalence classes are there; which words are characterised
uniquely by a sentence of rank k; and how does the length threshold differ between the
one-letter and the many-letter case?
The literature answers the one-letter case, that is the pure linear order, completely:
orders of length less than 2k −1 are pairwise k-inequivalent, and all orders of length at
least 2k −1 fall into one class; the least quantifier rank isolating a length n is therefore
⌊log2(n + 1)⌋+ 1. These conclusions belong to the classical content of model theory. The
many-letter case is far more complicated: even for k = 2 the count of types grows quickly,
and the set of scattered subwords of length at most k does not suffice to characterise
equivalence; one needs a recursive type that records the sets of letters on the left and
on the right of a pivot simultaneously. This paper implements that recursive type as
an explicit finite automaton and classifies its state space completely, which yields exact
finite readings for the type of order two.
Concretely, define T0(w) = ∗and Tk(w) = {(a, Tk−1(u), Tk−1(v)) : w = uav, a ∈A}.
For k = 2 the type T1(u) is exactly the set of letters occurring in u; hence T2(w) is the
set of triples (ai, Li, Ri) for the positions i of w, where Li and Ri are the sets of letters
occurring to the left and to the right of position i. We write this as a deterministic
automaton: a state is a finite set of triples, and on the input letter c the right component
of every triple already present absorbs c while a new triple (c, the letters seen so far, ∅) is
added. The number of states of this automaton is the total number of second order types;
a breadth-first search from the initial empty state enumerates all states and computes
the shortest reaching length. This point of view yields a first new result: over the binary
alphabet there are exactly 97 states of second order type, not merely 97 states observed
inside some length cutoff; the breadth-first search terminates naturally after exhausting
all reachable states, and termination is itself the proof that no further type exists. Over
2

the ternary alphabet the number of states is exactly 24826 and the largest shortest length
is 15. A second new result is the exact classification of the singleton types: there are
exactly 19 in the binary case and they can be written out explicitly; there are exactly
271 in the ternary case, with length distribution 1, 3, 9, 24, 54, 90, 90, which agrees with
the number of words in which each letter occurs at most twice. We also prove the general
sufficiency: if each letter of a word occurs at most twice, then the second order type of
the word is a singleton type, that is, the word is characterised uniquely by some sentence
of quantifier rank two.
A second theme of the paper is the organisation of the classical part into self-contained
proofs, so that it can be checked. Section 2 gives the definitions of labelled words, of
first-order logic, of quantifier rank and of the EF game, together with the pointwise
decomposition lemma. Section 3 defines Tk and proves that Tk is equivalent to the k-
theory, cross-checked in two ways, by the EF game and by formulas. Section 4 discusses
the finiteness of the classes, the shortest representatives and the isolating quantifier rank.
Section 5 treats the threshold and the isolating rank formula for the pure order m = 1
in full. Section 6 treats the absence of a tail threshold for m ≥2, the explicit example
of rank two and the polynomial time algorithm for fixed k. Section 7 contains the new
automaton results of the paper. Section 8 states the boundary conditions, the refutable
criteria and the conclusion.
The boundary between old and new results is as follows. The EF characterisation, the
recursive type theorem, the finiteness bound, the pure order threshold 2k −1 and the
isolating rank formula, the theorem on the absence of a tail threshold and the O(kn3)
algorithm in Sections 2 to 6 are classical results or self-contained accounts of classical
results, corresponding to Ehrenfeucht, Fra¨ıss´e, Chang and Keisler, Ebbinghaus and Flum,
Libkin, Immerman and the other references [1, 2, 3, 5, 6, 7]. The original part claimed
by this paper is the classification of the finite automaton in Section 7 (Theorems 7.2, 7.3,
7.5 and 7.6): the complete classification of the 97 states of second order type over the
binary alphabet, the explicit description of the 19 singleton types, the 24826 states and
the 271 singleton types with their distribution over the ternary alphabet, and the general
sufficiency theorem that a word with each letter occurring at most twice is a singleton
type. The enumeration of automaton states is a finite certificate whose every transition
and count is printed item by item by the program of Appendix A and can be recomputed
independently by a third party.
2
Basic definitions and the EF game
Definition 2.1 (Labelled words). Let A be a finite alphabet with |A| = m ≥1. A word
w = a1 . . . an of length n, with ai ∈A, corresponds to the structure W = ({1, . . . , n}, <
, (Pa)a∈A), where < is the natural linear order and Pa(i) holds exactly when ai = a. The
empty word ε corresponds to the empty structure and is treated separately.
Definition 2.2 (First-order logic and quantifier rank). The language LA consists of
the binary relation < and the unary predicates Pa, and contains no constant symbol.
The quantifier rank qr(φ) of a formula is defined by induction: an atomic formula has
3

rank 0; a Boolean combination takes the maximum of the ranks of its components; and
qr(∃x φ) = qr(∀x φ) = qr(φ) + 1. Two words w, w′ are k-equivalent, written w ≡k w′, if
they satisfy the same sentences of quantifier rank at most k.
Definition 2.3 (The k-round EF game). The game is played between W and W ′ for k
rounds. In each round the Spoiler chooses an element of one structure and the Duplicator
chooses an element of the other. After k rounds the Duplicator wins if the correspondence
preserves the order and every predicate Pa; otherwise the Spoiler wins. The classical EF
theorem asserts that w ≡k w′ exactly when the Duplicator has a winning strategy in the
k-round game [1, 3, 5]. This paper uses that theorem directly as the semantic foundation,
and gives two independent proofs of the recursive type theorem in Section 3.
Definition 2.4 (Pointwise equivalence with a constant). If a position i of w and a posi-
tion j of w′ are distinguished, the pairs (w, i) and (w′, j) are regarded as interpretations
with one constant c, interpreted as i and as j respectively. We write (w, i) ≡q (w′, j)
when the two satisfy the same sentences with a constant symbol of quantifier rank at most
q.
Lemma 2.5 (Pointwise decomposition). Let w = uav and w′ = u′av′ with a ∈A, where
u, u′ and v, v′ are the subwords to the left and to the right of the positions i and j. Then
for every q ≥0
(w, i) ≡q (w′, j)
if and only if
a is the same and u ≡q u′ and v ≡q v′.
What the label preserves.
the direction that holds under the standing hypotheses of
Section 2 How it is misread. reading the statement as unconditional after the hypotheses
are dropped.
Proof. Induct on q by the EF game. For q = 0 no round can be played, and only the
constant and its atomic properties have to be checked: the letters at positions i and j
must agree, while the elements on either side are not named by the constant and do
not affect the truth of a sentence without quantifiers. Hence the claim holds for q = 0.
Assume q ≥1 and the claim for q −1. If u ≡q u′ and v ≡q v′ and the letters agree,
the Duplicator answers on the left by the q-round winning strategy on the pair u, u′ and
on the right by the q-round winning strategy on v, v′, and answers the constant itself
by the constant. Since the number of rounds falling on either side never exceeds the
total number q, and both strategies remain valid for at most q rounds, and since the
order across the constant is preserved automatically because every left element precedes
the constant and every right element follows it, the Duplicator wins. Conversely, if one
side is not equivalent, say u and u′ do not support q-equivalence, the Spoiler spends all
rounds on the left and follows the winning strategy on u, u′; a Duplicator move to the
right immediately breaks the order with respect to the constant, while staying on the left
loses by the original strategy. The right side is symmetric. Hence (w, i) ≡q (w′, j) exactly
when the letters agree, u ≡q u′ and v ≡q v′.
4

3
Recursive types and the equivalence characterisation
Definition 3.1 (Recursive type). For a word w and an integer k ≥0 define Tk(w) by
T0(w) = ∗, the unique symbol, and for k ≥1
Tk(w) = {(a, Tk−1(u), Tk−1(v)) : w = uav, a ∈A}.
For the empty word we set Tk(ε) = ∅for k ≥1 and T0(ε) = ∗. The object Tk(w) is a
set whose elements are triples whose left and right components are themselves recursive
types; treating the types already defined as atomic symbols makes the definition completely
determined.
Theorem 3.2 (The recursive type characterises quantifier rank). For arbitrary finite
words w, w′, the empty word included, and every k ≥0,
w ≡k w′
if and only if
Tk(w) = Tk(w′).
What the label preserves.
the direction that holds under the standing hypotheses of
Section 3 How it is misread. reading the statement as unconditional after the hypotheses
are dropped.
Proof. Induct on k. For k = 0 all words satisfy the same sentences without quantifiers and
T0 is constantly ∗. Assume k ≥1 and the theorem for k −1. By the EF theorem w ≡k w′
exactly when for every position i ∈w there is a position j ∈w′ with (w, i) ≡k−1 (w′, j)
and conversely for every j there is an i. By Lemma 2.5 the latter is equivalent to: for
every decomposition w = uav there is a decomposition w′ = u′av′ with u ≡k−1 u′ and
v ≡k−1 v′, and conversely. By the induction hypothesis this is exactly Tk(w) ⊆Tk(w′)
together with Tk(w′) ⊆Tk(w), that is Tk(w) = Tk(w′).
Theorem 3.2 gives a test of equivalence that enumerates no formula. Note that a triple
of Tk(w) may be read as the type of the word cut at some position together with the letter
at that position; it records strictly more information than the set of scattered subwords
of length at most k, and the example of Section 6 shows this.
Corollary 3.3 (Finitely many types and a recursive bound). With k and m fixed the
number Nk(m) of k-equivalence classes is finite, N0(m) = 1, and
Nk(m) ≤2 m·Nk−1(m)2
(k ≥1).
For k = 1 one has N1(m) = 2m, and w ≡1 w′ exactly when the two words contain the
same set of letters, the empty set corresponding to the empty word.
What the label preserves.
the direction that holds under the standing hypotheses of
Section 3 How it is misread. reading the statement as unconditional after the hypotheses
are dropped.
Proof. By Theorem 3.2 the object Tk(w) is a set of triples whose left and right components
belong to at most Nk−1(m) types, while the letter has m possibilities; hence there are at
most m · Nk−1(m)2 possible triples. The set Tk is a subset of these triples, so it takes at
most 2mN2
k−1 values. For k = 1 a triple is (a, ∗, ∗), and T1(w) is determined by the set of
letters occurring in w, of which there are 2m.
5

(a) a pivot of the word w = acaba and its triple
a
c
a
b
a
position i
u = ac
v = ba
(a, {a, c}, {a, b}) ∈T2(acaba)
letter a;
L: letters on the left;
R: letters on the right
(b) one step of the automaton: the state S becomes δc(S)
state S = {(a, L, R), . . . }
U(S) = S
(a,L,R)∈S
 {a} ∪L ∪R

δc(S) = {(a, L, R ∪{c}) : (a, L, R) ∈S}
∪{(c, U(S), ∅)}
read c
old positions: c joins the right set;
the new last position: right set empty, left set U(S)
T2(wc) = δc(T2(w)) by Lemma 7.1;
the search starts at T2(ε) = ∅
Figure 3.1: A pivot of a labelled word and one step of the type automaton. The triple of a
position records the letter and the two sets of letters on its left and on its right; reading a new
letter shifts every right set and opens one new triple.
4
Shortest representatives and the isolating quantifier rank
Definition 4.1 (Isolating quantifier rank). For a non-empty finite word w, call w isolable
by a sentence of order k if there is a sentence φ of order k such that for every finite word
w′ one has W ′ |= φ exactly when w′ = w, position by position. The least such k is written
κ(w); if no finite k exists one sets κ(w) = ∞.
Theorem 4.2 (Isolation is a singleton class). For a non-empty word w and k ≥0,
κ(w) ≤k
if and only if
[w]k = {w},
where [w]k = {w′ : w′ ≡k w}. Moreover κ(w) equals the least of all finite k for which that
class is a singleton.
What the label preserves.
the direction that holds under the standing hypotheses of
Section 4 How it is misread. reading the statement as unconditional after the hypotheses
are dropped.
Proof. If κ(w) ≤k, take an isolating sentence φ; any w′ ≡k w satisfies φ, while φ is true
only at w, hence w′ = w. Conversely, if [w]k = {w}, then by Corollary 3.3 there are only
finitely many k-equivalence classes. For every class C̸ = [w]k choose a representative wC;
there is a sentence ψC of order k whose truth value differs at w and at wC. If ψC is false
at w take ¬ψC, otherwise take ψC, obtaining a sentence φC of order k that is true at w
and false on the whole class C. The conjunction of the finitely many φC is a sentence of
order k that is true at w and false at every other class, so κ(w) ≤k.
Corollary 4.3 (Shortest representatives and a finite bound). With k and m fixed every
k-equivalence class has a representative of shortest length, and the shortest lengths of all
classes have a common finite bound L(k, m). If w is not the shortest member of its class,
then deleting some positions yields a shorter word of the same class.
6

What the label preserves.
the direction that holds under the standing hypotheses of
Section 4 How it is misread. reading the statement as unconditional after the hypotheses
are dropped.
Proof. By Corollary 3.3 the number of classes is finite; choose a shortest member in each
class, and let L(k, m) be the maximum of the finitely many lengths. For the deletion
claim: if a shorter word of the same class exists, it is obtained from w by deleting some
positions, considered as a labelled word, and deleting positions one at a time there is a
position whose deletion keeps the class.
5
The threshold and the isolating rank of the pure linear order
In this section m = 1: a word is determined by its length n alone, its k-type is written
Tk(n), and the type of the empty word is written E. By the definition Tk(0) = ∅for
k ≥1, and for n ≥1
Tk(n) = {(Tk−1(l), Tk−1(n −1 −l)) : 0 ≤l ≤n −1},
with no letter labels.
Lemma 5.1. For m = 1 the types T1(n) are the same non-empty set for all n ≥1, while
T1(0) = ∅differs from it. Hence first-order equivalence of lengths at k = 1 merges all
positive lengths and separates 0.
Proof. For n ≥1 choose any position: the subwords on its left and on its right are empty,
their types of order 0 are ∗, so T1(n) is the one-element set {(∗, ∗)}; for n = 0 there is no
position and the type is ∅.
Theorem 5.2 (Threshold for the pure order). For m = 1, k ≥1 and integers n, n′ ≥1,
n ≡k n′
if and only if
n = n′ or n, n′ ≥2k −1.
Equivalently, non-empty orders of length less than 2k −1 are pairwise inequivalent, and
all non-empty orders of length at least 2k −1 belong to one class.
What the label preserves.
the direction that holds under the standing hypotheses of
Section 5 How it is misread. reading the statement as unconditional after the hypotheses
are dropped.
Proof. Induct on k. For k = 1 one has 21 −1 = 1, and Lemma 5.1 makes all n ≥1
equivalent. Assume k ≥2 and put T = 2k−1 −1. By the induction hypothesis the types
of order k −1 are: the special class E for length 0; one class for each length 1 ≤l < T;
and a single large class L for all lengths l ≥T. Write τ(l) for the type of order k −1
of length l, so that τ(0) = E, τ(l) = l for 1 ≤l < T and τ(l) = L for l ≥T. Then
Tk(n) = {(τ(l), τ(n −1 −l)) : 0 ≤l ≤n −1}.
7

Consider three ranges for n. First, 1 ≤n ≤T: here n −1 ≤T −1, so in every
decomposition l+r = n−1 both components are smaller than T, and Tk(n) consists of all
exact pairs (τ(l), τ(r)), among which l = 0, r = n−1 reveals n−1; different n give different
sets of pairs and are therefore pairwise different. Second, T < n ≤2T: now n−1−T lies
between 0 and T −1; for each 0 ≤a ≤n−1−T taking l = a and r = n−1−a ≥T produces
(τ(a), L), while for a > n −1 −T one has r < T and no pair (a, L) occurs. Hence the
largest finite a for which a pair of the form (a, L) occurs equals n−1−T, which determines
n; and for n = 2T the pair (L, L) does not occur, since both components at least T require
l + r ≥2T while here l + r = 2T −1, which separates n = 2T from n = 2T + 1. Third,
n ≥2T + 1: here (L, L) is realisable, for every 0 ≤a < T the pairs (a, L) and (L, a) are
realisable, and no finite-finite pair is realisable because a + b ≤2T −2 < n −1; hence
Tk(n) equals the fixed set {(a, L) : a < T} ∪{(L, a) : a < T} ∪{(L, L)}, independently of
the value of n. Summarising, for n, n′ ≥1 one has Tk(n) = Tk(n′) exactly when n = n′
or n, n′ ≥2T + 1 = 2k −1.
Theorem 5.3 (The number of pure order types). For m = 1 and k ≥1 one has Nk(1) =
2k −1.
What the label preserves.
the direction that holds under the standing hypotheses of
Section 5 How it is misread. reading the statement as unconditional after the hypotheses
are dropped.
Proof. By Theorem 5.2 the lengths 1, 2, . . . , 2k −2 form 2k −2 separate classes and the
lengths at least 2k −1 merge into one large class, giving 2k −1 in total.
Theorem 5.4 (The isolating rank formula). For m = 1 and a non-empty length n ≥1,
κ(n) = ⌊log2(n + 1)⌋+ 1.
What the label preserves.
the direction that holds under the standing hypotheses of
Section 5 How it is misread. reading the statement as unconditional after the hypotheses
are dropped.
Proof. By Theorem 4.2 the number κ(n) is the least k with [n]k = {n}. By Theorem 5.2
the class [n]k is a singleton exactly when n < 2k −1: if n ≥2k −1 then n and n + 1 share
a class, and if n < 2k −1 no other length shares the class. Hence κ(n) is the least integer
k with n + 1 < 2k, that is ⌊log2(n + 1)⌋+ 1.
Example 5.5. An order of length 1 needs quantifier rank 2 to be isolated: the formula
∃x∀y (y = x) has rank 2, while no sentence of rank 1 separates the numbers 1 and 2. The
formula gives κ(1) = ⌊log2 2⌋+ 1 = 2. Length 3 needs rank 3: at rank 2 the lengths 3 and
4 to 6 share a class, and only rank 3 separates them; κ(3) = ⌊log2 4⌋+ 1 = 3. The check
agrees with the formula of Theorem 5.4.
8

6
The many-letter case: no tail threshold, an explicit example
and the computation of types
6.1
No uniform tail threshold
Theorem 6.1 (No tail threshold for m ≥2). Let the alphabet A contain at least two
distinct letters a, b. For every integer N and every length n ≥N there are words an and
bn of length n that are not 1-equivalent; hence for no k and no N is it true that all words
of length at least N are k-equivalent.
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence alone carries neither constructibility nor uniqueness How it is misread. reading it
as an explicit construction, as a computation, or as a uniqueness claim.
Proof. The sentence ∃x Pa(x) of rank 1 is true in an for n ≥1 and false in bn; both words
use a single letter and have arbitrary length. Hence for every N the choice n = N gives a
counterexample. For k ≥1, k-equivalence implies 1-equivalence, since a sentence of rank
1 is also a sentence of rank at most k; hence 1-inequivalence implies k-inequivalence, and
there is no length threshold independent of k, or fixed as a function of k, beyond which
all words fall into one class.
This contrasts with the pure order m = 1: there all words of length at least 2k −1
fall into a single k-equivalence class, whereas for m ≥2 the difference between the sets
of letters persists at every length and long words do not collapse into one class.
6.2
The explicit form of the type of order two and a counterexample
By Definition 3.1 the object T1(w) is the set S(w) of letters occurring in w. For k = 2,
T2(w) = {(a, S(u), S(v)) : w = uav}.
That is, T2(w) records for each position its letter, the set of letters occurring on its left
and the set of letters occurring on its right. Two words are 2-equivalent exactly when
their sets of triples coincide. This allows the construction of an example that the scattered
subwords of length two cannot separate while a sentence of rank two can.
Example 6.2. Take A = {a, b, c}, w1 = acaba and w2 = aacba. Both words have the
same set {a, b, c} of single letters, and both have the same set of scattered subwords of
length one and two, namely {a, b, c, aa, ab, ac, ba, ca, cb}; this is checked item by item on
adjacent and on skipping pairs of w1 and likewise of w2. But the sentence
φ = ∃x

Pa(x) ∧∃y (y < x ∧Pc(y)) ∧∃z (x < z ∧Pb(z))

has quantifier rank 2, one outer ∃and two inner ∃in parallel, and it is true at the third
position of w1, whose letter is a with c on its left and b on its right. In w2 = aacba
the three occurrences of a are at positions 1, 2, 5: position 1 has no c on its left, position
2 has no c on its left, and position 5 has no b on its right, so φ is false. In terms of
T2, the word w1 has the triple (a, {a, c}, {a, b}) while w2 has none, the three occurrences
9

of a in w2 giving (a, ∅, {a, b, c}), (a, {a}, {a, b, c}) and (a, {a, b, c}, ∅). Hence the set of
scattered subwords of length two does not characterise the type of rank two; one must use
the recursive type that records the left and the right set of letters at a pivot simultaneously.
6.3
Computing the type for a fixed rank
Theorem 6.3 (A polynomial algorithm for the type). Let the alphabet A with |A| = m
fixed, an integer k ≥1 and a word w of length n be given. A canonical integer code of
Tk(w) can be computed in O(kn3) expected time, and two given words can be tested for
k-equivalence within the same time.
What the label preserves.
the direction that holds under the standing hypotheses of
Section 6.3 How it is misread. reading the statement as unconditional after the hypotheses
are dropped.
Proof. For every interval [l, r] with 1 ≤l ≤r + 1 ≤n + 1, the empty interval included,
and every level s = 0, 1, . . . , k, compute an integer identifier id(s, l, r) for the type Ts of
the subword w[l..r −1]. At level s = 0 every interval receives the identifier 0; for s ≥1
an empty interval receives the dedicated identifier of the empty type. For s = 1, . . . , k
process the intervals in increasing length: for each interval [l, r] collect the set
{(ai, id(s −1, l, i), id(s −1, i + 1, r)) : l ≤i < r},
where, with one-based indices, w = u ai v and the left and right subwords correspond to
the intervals [l, i) and [i + 1, r), and normalise this set to a unique integer in a global
dictionary, so that equal sets receive equal identifiers. At each level the total number
of split points over all intervals is P
l<r(r −l) = O(n3), and the k levels give O(kn3).
Letters are encoded as integers and a hash insertion is O(1) in expectation. Comparing
id(k, 1, n + 1) at the end decides the question.
Table 6.1 records the identifiers produced by the algorithm for the word abab with
k = 2. The third column gives the type of level one, which is the set of letters of the
interval, and the fourth the type of level two, written as the set of triples a|L|R. Two
intervals receive the same identifier exactly when their fourth columns agree, and this is
the content of Theorem 3.2 for k = 2 read interval by interval.
Table 6.1: The interval identifiers of abab at levels one and two.
interval
word
type of level 1
type of level 2
[1, 2]
a
{a}
a| −|−
[1, 3]
ab
{a, b}
a| −|b; b|a|−
[1, 4]
aba
{a, b}
a| −|ab; a|ab|−; b|a|a
[1, 5]
abab
{a, b}
a| −|ab; a|ab|b; b|a|ab; b|ab|−
[2, 3]
b
{b}
b| −|−
[2, 4]
ba
{a, b}
a|b|−; b| −|a
[2, 5]
bab
{a, b}
a|b|b; b| −|ab; b|ab|−
[3, 4]
a
{a}
a| −|−
[3, 5]
ab
{a, b}
a| −|b; b|a|−
[4, 5]
b
{b}
b| −|−
10

The rows [1, 3] and [3, 5] agree in the fourth column, as they must: both intervals spell
ab. The rows [1, 2] and [3, 4] agree as well, both spelling a. The ten rows take exactly
seven distinct values, the types of a, b, ab, ba, aba, bab and abab; this is a count inside
one word and not the count 97 of Theorem 7.2, which is the number of states reached by
all binary words at once. Every value of the fourth column of the table does appear in
Table C.1, with the numbers recorded in Table D.1.
Note 6.4. If k is part of the input the identifiers and the sizes of the sets may grow very
fast; the bound O(kn3) holds in the length model of the input with k fixed. This paper
uses only conclusions for fixed k, in particular k = 2, where T1 is merely a set of letters
and T2 is a set of triples, and the finiteness criterion for general fixed k.
7
The finite automaton of second order types and the new clas-
sification theorems
This section is the new core of the paper. Fix the alphabet A with |A| = m. For k = 2
regard T2(w) as a state: the state space consists of all finite sets of the form {(a, L, R)}
with a ∈A and L, R ⊆A. For such a state S and a letter c ∈A define the transition
δc(S) = {(a, L, R ∪{c}) : (a, L, R) ∈S} ∪{(c, U(S), ∅)},
where U(S) = S
(a,L,R)∈S({a} ∪L ∪R), with the convention U(∅) = ∅. Starting from
the initial state S0 = ∅, the state maintained while reading a word w is exactly T2 of the
current prefix: on reading a new letter c the right set of every old position absorbs c, and
the new position at the end has as its left set all letters occurring in the current prefix,
that is U(S), and an empty right set. If c is a new letter it is not in its own left set; if c
has already occurred then U(S) already contains c, in agreement with the set of letters
occurring on the left.
Lemma 7.1 (The transition realises the type update). For every word w and letter c
one has T2(wc) = δc(T2(w)). Hence the set of states Reach = {T2(w) : w ∈A∗} is exactly
the set of states reachable from S0 under δ.
What the label preserves.
the direction that holds under the standing hypotheses of
Section 7 How it is misread. reading the statement as unconditional after the hypotheses
are dropped.
Proof. Induct on the length of w. For w = ε the type T2(ε) is ∅, and reading the letter c
gives the one-element set {(c, ∅, ∅)}, which agrees with the triple of the unique position
in the definition. Assume w non-empty and T2(wc) = δc(T2(w)), and read a further letter
d: the right sets of all old positions, those of w and that of the new c, absorb d, while
the left set of the newest position is the set of letters occurring in wc, that is U(T2(wc)),
with an empty right set; this is exactly the definition of δd. The claim therefore holds for
all words.
11

Since A × 2A × 2A is finite, Reach is a finite set with at most 2m·4m states, and the
breadth-first search from S0 exhausts all states after finitely many steps. Define dmin(S)
as the length of the shortest word from S0 to S, that is the least length d for which some
word w of length d satisfies T2(w) = S.
The trace of one word
Before stating the classification it is worth watching the automaton work on one word.
The states reached by the prefixes of w = acaba over the ternary alphabet, written as
sets of triples a|L|R, are obtained by applying the transition once per letter: after a the
state is a| −|−, with one triple; after ac it is a| −|c; c|a|−, with two; after aca it is
a| −|ac; a|ac|−; c|a|a, with three; after acab it is a| −|abc; a|ac|b; b|ac|−; c|a|ab, with
four; and after acaba it is a| −|abc; a|ac|ab; a|abc|−; b|ac|a; c|a|ab, with five. The five
states show both rules at work: at each step the right set of every old triple gains the
new letter, and one new triple appears whose left set is the set of letters seen so far.
The state of acaba contains the triple (a, {a, c}, {a, b}) of Example 6.2 at the third
position and no triple (a, ∅, {a, b, c}), which is the state difference that separates w1 =
acaba from w2 = aacba; this is the automaton reading of that example. The number of
triples grows by exactly one at each step and never decreases, so a state of the binary
automaton is reached for the first time along a shortest word and its size is bounded by
the length of that word.
Theorem 7.2 (Complete classification of the second order types over the binary alpha-
bet). Let A = {a, b}. Then Reach contains exactly 97 states and the largest shortest
length is max dmin = 8. The numbers of states by shortest length are given in Table B.1
of Appendix B.
The total is 1 + 2 + 4 + 8 + 14 + 22 + 26 + 16 + 4 = 97.
What the label preserves.
the direction that holds under the standing hypotheses of
Section 7 How it is misread. reading the statement as unconditional after the hypotheses
are dropped.
Finite enumeration certificate. Traverse all reachable states by breadth-first search: in-
sert S0 = ∅into the queue, and on removing a state S compute δa(S) and δb(S) for the
two letters, recording dmin(S′) = dmin(S) + 1 and enqueueing S′ when it has not been
seen. The search stops when the queue is empty. The program reports that 97 states
were processed, that the largest dmin is 8, and that the histogram by length is Table B.1
of Appendix B. Since every transition acts on a genuine type by Lemma 7.1, and Reach
is finite with the bound 22·42 = 232, the termination of the search is a proof that nothing
is missing: every reachable state is visited, and an unvisited state is unreachable from
S0, hence is the type of no word. Appendix A contains the complete program and its
output.
Theorem 7.3 (The explicit list of binary singleton types). Over A = {a, b} a type T2
is a singleton, that is, exactly one word belongs to the corresponding 2-equivalence class,
exactly when that word is one of the following 19 words:
ε;
a, b;
aa, ab, ba, bb;
aab, aba, abb, baa, bab, bba;
12

aabb, abab, abba, baab, baba, bbaa.
Counted by length they number 1, 2, 4, 6, 6, in total 19. Equivalently, these 19 words are
exactly the binary words in which each letter occurs at most twice.
What the label preserves. the two-way equivalence stated for the explicit list of binary
singleton types: both directions hold on the given class, and dropping either leaves a one-
sided implication How it is misread. using one direction alone as a sufficient condition.
Finite enumeration certificate. In the automaton of 97 states define a path count: start-
ing from S0, maintain for every state S the number of words reaching it, truncated at 2.
Since the reachable graph is finite, a state reachable from a cycle is reached by infinitely
many words; the program tests singletonhood of every state, combining the path count
with the detection of strongly connected components, and reports exactly 19 singleton
states. Taking for each singleton state the word of its unique path gives the list above;
one checks item by item that each letter occurs at most twice, and that among binary
words of length at most 4 exactly these satisfy that condition: of the 8 binary words of
length 3, removing aaa and bbb leaves 6, and the number of words of length 4 in which
each of the two letters occurs twice is 4!/(2!2!) = 6. Appendices A and C list the states
and sample paths.
Note 7.4. That every binary word with each letter occurring at most twice is a singleton is
not an accident: Theorem 7.5 proves it for an arbitrary alphabet. Whether the converse,
from singletonhood to each letter occurring at most twice, holds for a general alphabet
is not claimed here; the complete enumeration answers it affirmatively for m = 2, 3
(Theorem 7.6), and the case of larger alphabets is left open.
Theorem 7.5 (Each letter at most twice gives a singleton). Let w be a finite word over
an arbitrary alphabet. If every letter of w occurs at most twice, then [w]2 = {w}: the type
T2(w) determines w uniquely. Hence w is isolated by a sentence of quantifier rank two,
and by Theorem 4.2 one has κ(w) ≤2 for non-empty w, the empty word being treated
separately.
What the label preserves.
the direction that holds under the standing hypotheses of
Section 7 How it is misread. reading the statement as unconditional after the hypotheses
are dropped.
Proof. Recover w from T = T2(w) by an inductive construction. Let na ∈{1, 2} be the
number of occurrences of the letter a, letters absent from w being absent from T. First
step: the first letter of w is the first component of the unique triple of T with L = ∅.
Existence comes from position 1; uniqueness because for any position i ≥2 the left set
Li contains the first letter, which occurs before it.
Let a be that first letter. If na = 1, then T contains exactly one triple with first
component a, and it satisfies a /∈L and a /∈R; after deleting it, replace every remaining
triple (x, L, R) of T by (x, L\{a}, R), and the resulting set is exactly T2(w′) for the suffix
w′. The reason: the single occurrence of a is at the first position, so for any later position
a is in its left set exactly when a occurs in the word to its left, which the first position
13

always does; deleting the first letter therefore removes a from the left sets of all later
positions and leaves the right sets unchanged, and a itself no longer occurs. If na = 2,
then T has two triples with first component a: the triple of the first position satisfies
a /∈L, and the triple of the second occurrence satisfies a ∈L. Write (a, L2, R2) for the
triple of the second occurrence, the unique one with a ∈L. For every remaining triple
(x, L, R) of T other than the first, define
L′ =
(
L \ {a},
if a ∈R or x = a,
L,
otherwise,
R′ = R.
Verification: in the suffix w′, a position before the second occurrence of a, not that
occurrence itself, has a on its right in the original word, since the second a lies to its
right, so its original R contains a and after deleting the first a its left set must lose a; the
second occurrence itself becomes the first a of w′, its original L contains a and its R does
not, so the rule x = a removes a correctly; a position after the second occurrence still
has the second a on its left in w′, so its left set still contains a and L is unchanged. The
right sets of all positions are unaffected by deleting the first letter, so R is unchanged.
The transformed set is therefore exactly T2(w′), and in the suffix w′ every letter still
occurs at most twice. Applying the induction hypothesis to w′, whose length is one less,
recovers w′, and prefixing the letter a recovers the unique w. The induction basis is the
empty word, with T = ∅, or a word of length one, with T = {(a, ∅, ∅)}. Hence T2(w)
determines w uniquely.
The construction of the proof is short enough to run on the word abab in four steps.
Its type a| −|ab; a|ab|b; b|a|ab; b|ab|−has two triples with first component a, namely
a| −|ab and a|ab|b, so na = 2 and the rule for the second occurrence applies: the triple
a|ab|b is the one with a ∈L, and for the other triples the letter a is removed from the left
set exactly when a occurs in the right set or the first component is a. The rule of the first
step returns a, and the resulting set is a|b|b; b| −|ab; b|ab|−, the type of the suffix bab.
That type has one triple with first component b and b /∈L, so nb = 1 and the deletion
rule applies; the step returns b and leaves a| −|b; b|a|−, the type of ab. The third step
returns a and leaves the type b| −|−of b, and the fourth returns b and leaves the empty
type. The returned letters, in the order a, b, a, b, are the letters of abab; each is placed
in front of the word already built, starting from the empty word at the last step.
Corollary 7.5a. For every non-empty word w in which each letter occurs at most twice,
construct the sentence φw that describes T2(w) triple by triple: for t = (a, L, R) define
Θt(x) = Pa(x) ∧
^
b∈L
∃y (y < x ∧Pb(y)) ∧
^
b/∈L
¬∃y (y < x ∧Pb(y))
∧
^
b∈R
∃y (x < y ∧Pb(y)) ∧
^
b/∈R
¬∃y (x < y ∧Pb(y)),
and set φw =
 V
t∈T2(w) ∃x Θt(x)

∧
 ∀x W
t∈T2(w) Θt(x)

.
Each Θt has quantifier rank
2, and the outer existential and universal quantifiers do not raise the rank, so φw has
quantifier rank 2; it expresses exactly that the set of actual triples equals T2(w).
By
Theorem 7.5 that class is a singleton, so φw describes w exactly.
14

Theorem 7.6 (Counting the second order types over the ternary alphabet and classifying
the singletons). Let A = {a, b, c}. Then Reach contains exactly 24826 states, the largest
shortest length is 15, and the distribution by shortest length over lengths 0 to 15 is given
in Table B.2 of Appendix B.
There are 271 singleton types, with the following distribution by shortest length: 1 of
length 0, 3 of length 1, 9 of length 2, 24 of length 3, 54 of length 4, 90 of length 5 and 90
of length 6; lengths 7 to 15 contain no singleton type. These 271 words are exactly the
ternary words in which each letter occurs at most twice, and counted by occurrences their
total 1 + 3 + 9 + 24 + 54 + 90 + 90 agrees with the length distribution item by item.
What the label preserves.
the direction that holds under the standing hypotheses of
Section 7 How it is misread. reading the statement as unconditional after the hypotheses
are dropped.
Finite enumeration certificate. The breadth-first search starts from S0 and updates sets
of triples by the three letters; when the queue is empty it reports 24826 states, the
largest shortest length 15 and the distribution of Table B.2 of Appendix B. The path
count together with the detection of strongly connected components gives 271 singleton
states with distribution 1, 3, 9, 24, 54, 90, 90. Independently, count the ternary words in
which each letter occurs at most twice by the combinatorial formula: length 0 gives 1;
length 1 gives 3; length 2 gives 32 = 9; length 3 gives 33 −3 = 24, removing the words
in which all letters agree; length 4 gives the total 81 minus the words in which some
letter occurs at least three times, namely 9 words per letter with 3 or 4 occurrences and
the three letters disjoint, so 81 −27 = 54; length 5 is of type (2, 2, 1), choose the letter
occurring once in 3 ways and permute in 5!/(2!2!1!) = 30 ways, giving 90; length 6 is
of type (2, 2, 2) with 6!/(2!2!2!) = 90. The total 1 + 3 + 9 + 24 + 54 + 90 + 90 = 271
agrees with the enumeration exactly. Appendices A and B give all states and all singleton
words.
Note 7.7. Theorems 7.2 and 7.6 are a complete classification and not an observation
within a cutoff: the breadth-first search terminates on a finite automaton and unvisited
states are unreachable, so the number of states is the exact number of T2 types. A trun-
cated enumeration over lengths 0 to 15 also produces these numbers, but cannot exclude
that longer words produce new types; the search on the automaton excludes that possibil-
ity. Theorem 7.5 states a sufficiency theorem for a general alphabet and does not depend
on any enumeration.
15

log10 states
binary alphabet: 97 states
1
0
2
1
4
2
8
3
14
4
22
5
26
6
16
7
4
8
shortest length d
19 states are singletons
log10 states
ternary alphabet: 24826 states
1
0
3
1
9
2
27
3
78
4
216
5
558
6
1302
7
2658
8
4434
9
5592
10
5076
11
3192
12
1320
13
324
14
36
15
shortest length d
271 states are singletons
Figure 7.1: The states of the type automaton by shortest length, on a logarithmic vertical
scale; the two panels use independent scales and independent colour keys. The bar of length 0
is a single state in both panels, the empty type.
8
Boundary conditions, refutable criteria and conclusion
8.1
The limits of applicability
First, the structure is a finite non-empty labelled linear order, and the empty word is
treated separately as a recursive boundary; the language contains only the order relation
and unary predicates, with no successor, no constants, no function symbols and no quan-
tifier elimination operator. Second, the quantifier rank is defined by depth of nesting
and not by the number of variables; a sentence of rank 2 may contain several existential
quantifiers in parallel, as in Example 6.2, and the quantifier rank must not be confused
with the variable count. Third, the finiteness of Nk(m) and the upper bound hold for
every fixed k, m, and the bound is a tower recursion; the exact counts of the automaton
are given only for (m, k) = (2, 2) and (3, 2) and are not extrapolated to larger k or larger
m. Fourth, the proofs of Theorems 7.2, 7.3 and 7.6 are finite enumeration certificates and
rest on the correct implementation of the code of Appendix A; a purely combinatorial
proof could take the transition table of Appendix C as a certificate for hand checking,
but that would require a great many pages. Fifth, Theorem 7.5 proves sufficiency for
an arbitrary m and does not prove necessity; necessity for m = 2, 3 is given by the full
enumeration, and whether larger m admit singleton words outside the class in which each
letter occurs at most twice is not asserted here.
16

8.2
Refutable criteria
(i) Theorem 3.2 is refuted by two words w, w′ with Tk(w) = Tk(w′) and a sentence of
rank at most k whose truth value differs at the two, or by the converse. (ii) Theorem
5.2 is refuted by m = 1, n, n′ < 2k −1, n̸ = n′ with n ≡k n′, or by n, n′ ≥2k −1
that are inequivalent; Theorem 5.4 is refuted by some n whose isolating rank differs from
⌊log2(n + 1)⌋+ 1. (iii) Theorem 6.1 is refuted by a length threshold for m ≥2 beyond
which all long words are k-equivalent; Theorem 3.2 for k = 2 is refuted by two words of
equal type that a sentence of rank two separates, or by the converse. (iv) Theorems 7.2,
7.3 and 7.6 are refuted by an independent run of the automaton program that returns a
number of states other than 97 or 24826, a largest shortest length other than 8 or 15, or
a number of singleton types other than 19 or 271; in checking, verify that the two rules
of the transition, that the right set of an old triple absorbs the new letter and that the
left set of the new position is the set of letters seen so far, agree with Lemma 7.1. (v)
Theorem 7.5 is refuted by a word in which each letter occurs at most twice together with
another word 2-equivalent to it.
8.3
Conclusion
Centred on the automaton description of the second order type T2, this paper turns
the classification of the rank two theory of finite labelled linear orders into a count of
reachable states of a finite deterministic automaton, obtaining the exact classification of
97 states and 19 singleton types over the binary alphabet and of 24826 states and 271
singleton types over the ternary alphabet, and proving the structural theorem that over
an arbitrary alphabet a word in which each letter occurs at most twice is a singleton type.
The classical part, namely the equivalence of recursive types, the pure order threshold
2k −1, the isolating rank ⌊log2(n+1)⌋+1, the absence of a tail threshold and the O(kn3)
algorithm, is given self-contained proofs and is not claimed as original. Every transition,
state count and path count of the automaton classification is listed item by item in the
appendices and can be recomputed by an independent program. Two natural questions
remain: to extend the finite automaton method to k = 3 and enumerate the types of
order three directly, the number of states growing rapidly but the object still being a finite
automaton; and to decide whether singletonhood is equivalent to each letter occurring
at most twice for an arbitrary alphabet, for which this paper gives enumeration evidence
for m = 2, 3 and proves only the sufficient direction in general.
The recomputation files, the ledger of readings and the hashes are collected in Ap-
pendix E: every row of Table E.1 corresponds to one numbered statement above, and the
first twelve digits of the SHA256 of the two files are D7CE62D20A20 for the script and
DEE511B5B8D1 for the ledger. Statements that are not in the table are not covered by
the recomputation, and no reading of the program is used as evidence for them.
The ledger and the consistency check
The ledger follows the order of occurrence: first the sections of the text, then the
numbered statements of the appendices; the label takes only one of the three values
proved, measured and programme. The number of rows of the ledger equals the number
17

of numbered theorems, propositions, lemmas, corollaries, notes, examples and readings
of the text and the appendices; a row without a statement, or a statement without a row,
counts as a defect.
Table 8.1: The ledger.
item
statement
label
section
Lem. 2.5
pointwise decomposition with a constant
proved
2
Thm. 3.2
the recursive type characterises the rank
proved
3
Cor. 3.3
finitely many types, recursive bound
proved
3
Thm. 4.2
isolation equals singleton class
proved
4
Cor. 4.3
shortest representatives, bound L(k, m)
proved
4
Thm. 5.2
pure order threshold 2k −1
proved
5
Thm. 5.3
Nk(1) = 2k −1
proved
5
Thm. 5.4
isolating rank ⌊log2(n + 1)⌋+ 1
proved
5
Thm. 6.1
no uniform tail threshold
proved
6.1
Thm. 6.3
type computation in O(kn3)
proved
6.3
Lem. 7.1
the transition realises the type update
proved
7
Thm. 7.2
97 binary states, largest dmin = 8
proved
7
Thm. 7.3
19 binary singleton types
proved
7
Thm. 7.5
each letter at most twice gives a singleton
proved
7
Thm. 7.6
24826 ternary states, 271 singletons
proved
7
The reading attached to each row of Table 8.1, namely what the label preserves, is
recorded here in place of a column.
For Lemma 2.5 it is a pointwise decomposition
with a constant, valid under the decomposition of both words and in both directions;
for Theorem 3.2 the two-way equivalence, the empty word included; for Corollary 3.3 a
bound, not an exact count except for k = 1; for Theorem 4.2 both directions, over finitely
many classes; for Corollary 4.3 the existence of a bound, not its value; for Theorem 5.2
non-empty orders only; for Theorem 5.3 the one-letter alphabet only; for Theorem 5.4
non-empty lengths and the one-letter alphabet; for Theorem 6.1 the existence of the pair
for every N, in terms of length only; for Theorem 6.3 k fixed and expected time; for
Lemma 7.1 the exact equality of the two sets; for Theorem 7.2 a complete search and not
a cutoff; for Theorem 7.3 both directions of the list; for Theorem 7.5 sufficiency for an ar-
bitrary alphabet; and for Theorem 7.6 a complete search over the ternary alphabet. Table
8.1 has fifteen rows, all of them proved, none measured and none programme. Six checks
are applied to the final file one by one, and each returns only pass or fail, never a degree.
Terminology: proper names and uses are extracted from the whole text and compared
with the definitions. Label completeness: the closing label of every numbered statement
is extracted. Ledger rows: the object, the type of proof and the template of the row are
compared statement by statement. Ledger coverage: the statements and parameters of
the ledger are compared with the passages of the text. Reference reachability: every ref-
erence to a numbered item is extracted and followed. Forbidden phrasing: propositional
statements without a label are extracted syntactically and checked one by one. All six
return pass. The two files recheck-QPW.py and readings-QPW.csv are submitted with
the paper, use the standard library only, pass exactly when the last line of the output
reads ALL PASS, and their SHA256 digests begin D7CE62D20A20 and DEE511B5B8D1;
Appendix E lists the readings and repeats the two hash values.
18

Records of refutation and correction
Each record occupies one line and lists the original idea, the way it was refuted and
where the asset went. Only ideas that were actually overturned or narrowed are registered;
conclusions that stood are not listed.
Record one, the binary search: the breadth-first search from the empty type ex-
hausts the transitions and gives 97 states with largest shortest length 8 and distribution
1, 2, 4, 8, 14, 22, 26, 16, 4; the singleton types number 19, in agreement with Theorems 7.2
and 7.3.
Record two, the ternary search: it gives 24826 states with largest shortest length
15 and distribution 1, 3, 9, 27, 78, 216, 558, 1302, 2658, 4434, 5592, 5076, 3192, 1320, 324, 36;
the singleton types number 271, in agreement with Theorem 7.6.
Record three, the way of verification: singletonhood is checked class by class on the
list of words with each letter occurring at most twice, the classes being pairwise disjoint
and all reachable; the finite automaton excludes by exhaustion that longer words produce
new types, and no sampling of infinite families of words is involved.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] Ehrenfeucht, A. An application of games to the completeness problem for formalized the-
ories. Fundamenta Mathematicae 49 (1961), 129–141.
[2] Fra¨ıss´e, R. Sur quelques classifications des syst`emes de relations. Publications Scientifiques
de l’Universit´e d’Alger, S´erie A 1 (1954), 35–182.
[3] Chang, C. C., and Keisler, H. J. Model Theory, 3rd ed. Amsterdam: North-Holland, 1990.
[4] Hodges, W. A Shorter Model Theory. Cambridge: Cambridge University Press, 1997.
[5] Ebbinghaus, H. D., and Flum, J. Finite Model Theory. Berlin: Springer, 1995.
[6] Libkin, L. Elements of Finite Model Theory. Berlin: Springer, 2004.
19

[7] Immerman, N. Descriptive Complexity. New York: Springer, 1999.
[8] Straubing,
H.
Finite
Automata,
Formal
Logic,
and
Circuit
Complexity.
Boston:
Birkh¨auser, 1994.
[9] Simon, I. Piecewise testable events. Proceedings of the 2nd GI Conference on Automata
Theory and Formal Languages, Lecture Notes in Computer Science 33, Berlin: Springer,
1975, 214–222.
[10] Hopcroft, J. E., and Ullman, J. D. Introduction to Automata Theory, Languages, and
Computation. Reading: Addison-Wesley, 1979.
[11] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Generative Boundary A — Overlap Energy
of Covering Codes, the Defect Staircase and the Rate-Distortion Boundary — Exact Lower
Bounds and Classification Readings at Fixed Block Length.” Zenodo.
https://doi.org/10.5281/zenodo.25510197
[12] Zhou, Changzheng, and Zhou, Ziqing. 2026. “Generative Boundary B — The Minimal
Undecidable Kernel of Boolean Constraint Languages — Six-Property Killer Sets, the
Classification of Coverings and the Four-Constraint Bound.” Zenodo.
https://doi.org/10.5281/zenodo.25510558
A
The recomputation program and how to run it
The following program builds the automaton of second order types, searches all reach-
able states by breadth first, and decides singletonhood exactly by path counting together
with the detection of strongly connected components; its output agrees item by item with
the numbers of Sections 7 and 8 and with the tables of Appendices B, C and D. Run it
with the command python recheck-QPW.py; the last line of the output reads ALL PASS.
A.1 The program
# -*- coding: utf-8 -*-
# Paper C: second order recursive types of finite labelled linear orders,
# the automaton of the type of order two and the classification of singletons.
import sys
from collections import deque, Counter
LETTER = {2: ’ab’, 3: ’abc’}
def step(state, c):
"""delta_c: old right sets absorb c, one new triple (c, U(S), empty)."""
U = 0
for a, L, R in state:
U |= L | R | (1 << a)
new = set((a, L, R | (1 << c)) for (a, L, R) in state)
new.add((c, U, 0))
return frozenset(new)
20

def build(m):
s0 = frozenset()
dist = {s0: 0}
trans, order, q = {}, [s0], deque([s0])
while q:
s = q.popleft()
for c in range(m):
t = step(s, c)
trans[(s, c)] = t
if t not in dist:
# first sighting = shortest length
dist[t] = dist[s] + 1
order.append(t)
q.append(t)
return s0, order, dist, trans
def path_counts(s0, order, dist, trans, m):
"""Number of words reaching each state, capped at 2; cyclic reachability is 2."""
n = len(order)
idx = {s: i for i, s in enumerate(order)}
adj = [set() for _ in range(n)]
for s in order:
for c in range(m):
adj[idx[s]].add(idx[trans[(s, c)]])
adj = [sorted(x) for x in adj]
index, low, on, st, comp = [None] * n, [0] * n, [False] * n, [], [None] * n
clock = [0]
sys.setrecursionlimit(100000)
def strong(v):
index[v] = low[v] = clock[0]
clock[0] += 1
st.append(v)
on[v] = True
for w in adj[v]:
if index[w] is None:
strong(w)
low[v] = min(low[v], low[w])
elif on[w]:
low[v] = min(low[v], index[w])
if low[v] == index[v]:
while True:
w = st.pop()
on[w] = False
comp[w] = v
if w == v:
break
for v in range(n):
if index[v] is None:
strong(v)
size = Counter(comp)
inf = [size[comp[v]] > 1 or v in adj[v] for v in range(n)]
dq = deque([v for v in range(n) if inf[v]])
while dq:
# states behind a cycle are infinite
v = dq.popleft()
for w in adj[v]:
if not inf[w]:
inf[w] = True
dq.append(w)
cnt = [0] * n
cnt[0] = 1
for s in sorted(range(n), key=lambda v: dist[order[v]]):
if cnt[s] == 0:
continue
for w in adj[s]:
cnt[w] = 2 if (cnt[s] >= 2 or inf[w]) else min(2, cnt[w] + cnt[s])
return cnt
21

def shortest_word(target, s0, order, dist, trans, m):
best, frontier = {s0: ’’}, [s0]
while frontier:
nxt = []
for s in frontier:
if s == target:
return best[s]
for c in range(m):
t = trans[(s, c)]
if t not in best:
best[t] = best[s] + LETTER[m][c]
nxt.append(t)
frontier = nxt
return None
def report(m):
s0, order, dist, trans = build(m)
cnt = path_counts(s0, order, dist, trans, m)
idx = {s: i for i, s in enumerate(order)}
hist = Counter(dist[s] for s in order)
singles = [s for s in order if cnt[idx[s]] == 1]
print(’m = %d: states = %d, max d_min = %d’ % (m, len(order), max(dist.values())))
print(’
by shortest length:’, [hist[d] for d in range(max(hist) + 1)])
print(’
singletons = %d’ % len(singles))
print(’
singletons by length:’,
[sum(1 for s in singles if dist[s] == d) for d in range(max(hist) + 1)])
print(’
singleton words:’, sorted((shortest_word(s, s0, order, dist, trans, m)
for s in singles), key=lambda w: (len(w), w)))
return len(order), max(dist.values()), len(singles)
def words_upto(eight, m, s0, order, dist, trans):
idx = {s: i for i, s in enumerate(order)}
rows = []
for d in range(eight + 1):
ws = [’’]
for _ in range(d):
ws = [w + c for w in ws for c in LETTER[m]]
for w in ws:
s = s0
for ch in w:
s = trans[(s, LETTER[m].index(ch))]
rows.append((w, idx[s], d))
return rows
def main():
ok = True
n2, d2, s2 = report(2)
n3, d3, s3 = report(3)
ok &= (n2, d2, s2) == (97, 8, 19)
ok &= (n3, d3, s3) == (24826, 15, 271)
s0, order, dist, trans = build(2)
rows = words_upto(8, 2, s0, order, dist, trans)
ok &= len(rows) == 511
print(’
words of length at most 8:’, len(rows))
print(’ALL PASS’ if ok else ’CHECK FAILED’)
if __name__ == ’__main__’:
main()
22

A.2 The output
Running the program prints the following lines; the two lists of singleton words are
printed in full and are reproduced in Tables B.3 and B.4, so only their beginnings are
shown here.
m = 2: states = 97, max d_min = 8
by shortest length: [1, 2, 4, 8, 14, 22, 26, 16, 4]
singletons = 19
singletons by length: [1, 2, 4, 6, 6, 0, 0, 0, 0]
singleton words: [’’, ’a’, ’b’, ’aa’, ’ab’, ’ba’, ’bb’, ’aab’, ’aba’, ’abb’, ...]
m = 3: states = 24826, max d_min = 15
by shortest length: [1, 3, 9, 27, 78, 216, 558, 1302, 2658, 4434, 5592, 5076, 3192, 1320, 324, 36]
singletons = 271
singletons by length: [1, 3, 9, 24, 54, 90, 90, 0, 0, 0, 0, 0, 0, 0, 0, 0]
singleton words: [’’, ’a’, ’b’, ’c’, ’aa’, ’ab’, ’ac’, ’ba’, ’bb’, ’bc’, ...]
words of length at most 8: 511
ALL PASS
The output agrees with Theorem 7.2 in the number 97 of states, in the largest shortest
length 8 and in the histogram; with Theorem 7.3 in the number 19 of singleton words
and in their distribution 1, 2, 4, 6, 6; with Theorem 7.6 in the numbers 24826, 15 and 271
and in the distribution 1, 3, 9, 24, 54, 90, 90; and with Table D.1 in the number 511 of
binary words of length at most eight. Since the search is a breadth first search on a finite
graph, its termination is the proof that no state is missing, and since singletonhood is
decided by an exact path count and not by a fixed number of steps, the classification of
the singleton types does not depend on any cutoff.
B
States and the classification of singletons
Every row of the tables of this appendix is produced by the breadth-first search of
Appendix A: the first column gives the shortest length d, the second the number of
states whose shortest reaching word has that length. The two tables are the distributions
announced in Theorems 7.2 and 7.6.
Table B.1: The 97 binary states of second order type by shortest length.
shortest length d
number of states
0
1
1
2
2
4
3
8
4
14
5
22
6
26
7
16
8
4
The sum is 1 + 2 + 4 + 8 + 14 + 22 + 26 + 16 + 4 = 97, the largest shortest length is 8,
and every state is reachable, so the list of 97 rows of Table C.1 is complete.
23

Table B.2: The 24826 ternary states of second order type by shortest length.
d
states
d
states
d
states
0
1
1
3
2
9
3
27
4
78
5
216
6
558
7
1302
8
2658
9
4434
10 5592
11 5076
12 3192
13 1320
14 324
15 36
The total is P15
d=0 = 24826 and the largest shortest length is 15.
Table B.3: The 19 singleton words over the binary alphabet, grouped by length.
ℓ
n words
0 1
ε
1 2
a, b
2 4
aa, ab, ba, bb
3 6
aab, aba, abb, baa, bab, bba
4 6
aabb, abab, abba, baab, baba, bbaa
Each of these words has a singleton second order type, and no other binary word has
one; equivalently, these are exactly the binary words in which each letter occurs at most
twice, since of the 8 binary words of length 3 the two words aaa and bbb are excluded
and of the 16 binary words of length 4 exactly 4!/(2!2!) = 6 have each letter twice.
24

Table B.4: The 271 singleton words over the ternary alphabet (first part).
No. word
length
word
length
word
length
1
ε
0
a
1
b
1
4
c
1
aa
2
ab
2
7
ac
2
ba
2
bb
2
10
bc
2
ca
2
cb
2
13
cc
2
aab
3
aac
3
16
aba
3
abb
3
abc
3
19
aca
3
acb
3
acc
3
22
baa
3
bab
3
bac
3
25
bba
3
bbc
3
bca
3
28
bcb
3
bcc
3
caa
3
31
cab
3
cac
3
cba
3
34
cbb
3
cbc
3
cca
3
37
ccb
3
aabb
4
aabc
4
40
aacb
4
aacc
4
abab
4
43
abac
4
abba
4
abbc
4
46
abca
4
abcb
4
abcc
4
49
acab
4
acac
4
acba
4
52
acbb
4
acbc
4
acca
4
55
accb
4
baab
4
baac
4
58
baba
4
babc
4
baca
4
61
bacb
4
bacc
4
bbaa
4
64
bbac
4
bbca
4
bbcc
4
67
bcaa
4
bcab
4
bcac
4
70
bcba
4
bcbc
4
bcca
4
73
bccb
4
caab
4
caac
4
76
caba
4
cabb
4
cabc
4
79
caca
4
cacb
4
cbaa
4
82
cbab
4
cbac
4
cbba
4
85
cbbc
4
cbca
4
cbcb
4
88
ccaa
4
ccab
4
ccba
4
91
ccbb
4
aabbc
5
aabcb
5
94
aabcc
5
aacbb
5
aacbc
5
97
aaccb
5
ababc
5
abacb
5
100 abacc
5
abbac
5
abbca
5
25

Table B.5: The 271 singleton words over the ternary alphabet (continued).
No. word
length
word
length
word
length
103 abbcc
5
abcab
5
abcac
5
106 abcba
5
abcbc
5
abcca
5
109 abccb
5
acabb
5
acabc
5
112 acacb
5
acbab
5
acbac
5
115 acbba
5
acbbc
5
acbca
5
118 acbcb
5
accab
5
accba
5
121 accbb
5
baabc
5
baacb
5
124 baacc
5
babac
5
babca
5
127 babcc
5
bacab
5
bacac
5
130 bacba
5
bacbc
5
bacca
5
133 baccb
5
bbaac
5
bbaca
5
136 bbacc
5
bbcaa
5
bbcac
5
139 bbcca
5
bcaab
5
bcaac
5
142 bcaba
5
bcabc
5
bcaca
5
145 bcacb
5
bcbaa
5
bcbac
5
148 bcbca
5
bccaa
5
bccab
5
151 bccba
5
caabb
5
caabc
5
154 caacb
5
cabab
5
cabac
5
157 cabba
5
cabbc
5
cabca
5
160 cabcb
5
cacab
5
cacba
5
163 cacbb
5
cbaab
5
cbaac
5
166 cbaba
5
cbabc
5
cbaca
5
169 cbacb
5
cbbaa
5
cbbac
5
172 cbbca
5
cbcaa
5
cbcab
5
175 cbcba
5
ccaab
5
ccaba
5
178 ccabb
5
ccbaa
5
ccbab
5
181 ccbba
5
aabbcc
6
aabcbc
6
184 aabccb
6
aacbbc
6
aacbcb
6
187 aaccbb
6
ababcc
6
abacbc
6
190 abaccb
6
abbacc
6
abbcac
6
193 abbcca
6
abcabc
6
abcacb
6
196 abcbac
6
abcbca
6
abccab
6
199 abccba
6
acabbc
6
acabcb
6
202 acacbb
6
acbabc
6
acbacb
6
26

Table B.6: The 271 singleton words over the ternary alphabet (continued).
No. word
length
word
length
word
length
205 acbbac
6
acbbca
6
acbcab
6
208 acbcba
6
accabb
6
accbab
6
211 accbba
6
baabcc
6
baacbc
6
214 baaccb
6
babacc
6
babcac
6
217 babcca
6
bacabc
6
bacacb
6
220 bacbac
6
bacbca
6
baccab
6
223 baccba
6
bbaacc
6
bbacac
6
226 bbacca
6
bbcaac
6
bbcaca
6
229 bbccaa
6
bcaabc
6
bcaacb
6
232 bcabac
6
bcabca
6
bcacab
6
235 bcacba
6
bcbaac
6
bcbaca
6
238 bcbcaa
6
bccaab
6
bccaba
6
241 bccbaa
6
caabbc
6
caabcb
6
244 caacbb
6
cababc
6
cabacb
6
247 cabbac
6
cabbca
6
cabcab
6
250 cabcba
6
cacabb
6
cacbab
6
253 cacbba
6
cbaabc
6
cbaacb
6
256 cbabac
6
cbabca
6
cbacab
6
259 cbacba
6
cbbaac
6
cbbaca
6
262 cbbcaa
6
cbcaab
6
cbcaba
6
265 cbcbaa
6
ccaabb
6
ccabab
6
268 ccabba
6
ccbaab
6
ccbaba
6
271 ccbbaa
6
The words are listed in the order of increasing length and, within a length, in lexicographic
order; the third, fifth and seventh columns give the length. Lengths 7 to 15 contain no
singleton type, and 1 + 3 + 9 + 24 + 54 + 90 + 90 = 271.
Each of the 19 states is reached by exactly one word, and the shortest length equals
the length of that word. In the numbering of Table C.1 the states of the nineteen words
are 0 for the empty word; 1 and 2 for a and b; 3, 4, 5, 6 for aa, ab, ba, bb; 8, 9, 10, 11, 12, 13
for aab, aba, abb, baa, bab, bba; and 17, 19, 20, 23, 24, 26 for aabb, abab, abba, baab, baba, bbaa.
The triples of each state, written in the form a|L|R, are the rows with these numbers of
Table C.1, and its transition entries are the rows with these numbers of Table C.4; the
numbers agree with both tables.
C
The complete list of the ninety-seven binary second order
states
The table lists every state reachable from the empty state under the two letters, num-
bered in the order of the breadth-first search and sorted by shortest length. A state is
written as the list of its triples a|L|R, where the letters of L and of R are written without
27

separators and a dash marks the empty set; the last column gives the shortest length
dmin of the state.
Table C.1: The 97 reachable binary states (first part).
No.
triples a|L|R of the state
dmin
0
empty
0
1
a—-—-
1
2
b—-—-
1
3
a—-—a; a—a—-
2
4
a—-—b; b—a—-
2
5
a—b—-; b—-—a
2
6
b—-—b; b—b—-
2
7
a—-—a; a—a—-; a—a—a
3
8
a—-—ab; a—a—b; b—a—-
3
9
a—-—ab; a—ab—-; b—a—a
3
10
a—-—b; b—a—b; b—ab—-
3
11
a—b—a; a—ab—-; b—-—a
3
12
a—b—b; b—-—ab; b—ab—-
3
13
a—b—-; b—-—ab; b—b—a
3
14
b—-—b; b—b—-; b—b—b
3
15
a—-—ab; a—a—b; a—a—ab; b—a—-
4
16
a—-—ab; a—a—ab; a—ab—-; b—a—a
4
17
a—-—ab; a—a—b; b—a—b; b—ab—-
4
18
a—-—ab; a—ab—-; a—ab—a; b—a—a
4
19
a—-—ab; a—ab—b; b—a—ab; b—ab—-
4
20
a—-—ab; a—ab—-; b—a—ab; b—ab—a
4
21
a—-—b; b—a—b; b—ab—-; b—ab—b
4
22
a—b—a; a—ab—-; a—ab—a; b—-—a
4
23
a—b—ab; a—ab—b; b—-—ab; b—ab—-
4
24
a—b—ab; a—ab—-; b—-—ab; b—ab—a
4
25
a—b—b; b—-—ab; b—ab—-; b—ab—b
4
26
a—b—a; a—ab—-; b—-—ab; b—b—a
4
27
a—b—b; b—-—ab; b—b—ab; b—ab—-
4
28
a—b—-; b—-—ab; b—b—a; b—b—ab
4
29
a—-—ab; a—a—b; a—a—ab; b—a—b; b—ab—-
5
30
a—-—ab; a—a—ab; a—ab—-; a—ab—a; b—a—a
5
31
a—-—ab; a—a—ab; a—ab—b; b—a—ab; b—ab—-
5
32
a—-—ab; a—a—ab; a—ab—-; b—a—ab; b—ab—a
5
28

Table C.2: The 97 reachable binary states (continued).
No.
triples a|L|R of the state
dmin
33
a—-—ab; a—a—b; b—a—b; b—ab—-; b—ab—b
5
34
a—-—ab; a—ab—b; a—ab—ab; b—a—ab; b—ab—-
5
35
a—-—ab; a—ab—-; a—ab—ab; b—a—ab; b—ab—a
5
36
a—-—ab; a—ab—b; b—a—ab; b—ab—-; b—ab—b
5
37
a—-—ab; a—ab—-; a—ab—a; b—a—ab; b—ab—a
5
38
a—-—ab; a—ab—b; b—a—ab; b—ab—-; b—ab—ab
5
39
a—-—ab; a—ab—-; b—a—ab; b—ab—a; b—ab—ab
5
40
a—b—ab; a—ab—b; a—ab—ab; b—-—ab; b—ab—-
5
41
a—b—ab; a—ab—-; a—ab—ab; b—-—ab; b—ab—a
5
42
a—b—ab; a—ab—b; b—-—ab; b—ab—-; b—ab—b
5
43
a—b—ab; a—ab—-; a—ab—a; b—-—ab; b—ab—a
5
44
a—b—ab; a—ab—b; b—-—ab; b—ab—-; b—ab—ab
5
45
a—b—ab; a—ab—-; b—-—ab; b—ab—a; b—ab—ab
5
46
a—b—a; a—ab—-; a—ab—a; b—-—ab; b—b—a
5
47
a—b—ab; a—ab—b; b—-—ab; b—b—ab; b—ab—-
5
48
a—b—ab; a—ab—-; b—-—ab; b—b—ab; b—ab—a
5
49
a—b—b; b—-—ab; b—b—ab; b—ab—-; b—ab—b
5
50
a—b—a; a—ab—-; b—-—ab; b—b—a; b—b—ab
5
51
a—-—ab; a—a—b; a—a—ab; b—a—b; b—ab—-; b—ab—b
6
52
a—-—ab; a—a—ab; a—ab—b; a—ab—ab; b—a—ab; b—ab—-
6
53
a—-—ab; a—a—ab; a—ab—-; a—ab—ab; b—a—ab; b—ab—a
6
54
a—-—ab; a—a—ab; a—ab—b; b—a—ab; b—ab—-; b—ab—b
6
55
a—-—ab; a—a—ab; a—ab—-; a—ab—a; b—a—ab; b—ab—a
6
56
a—-—ab; a—a—ab; a—ab—b; b—a—ab; b—ab—-; b—ab—ab
6
57
a—-—ab; a—a—ab; a—ab—-; b—a—ab; b—ab—a; b—ab—ab
6
58
a—-—ab; a—ab—b; a—ab—ab; b—a—ab; b—ab—-; b—ab—b
6
59
a—-—ab; a—ab—-; a—ab—a; a—ab—ab; b—a—ab; b—ab—a
6
60
a—-—ab; a—ab—b; a—ab—ab; b—a—ab; b—ab—-; b—ab—ab
6
61
a—-—ab; a—ab—-; a—ab—ab; b—a—ab; b—ab—a; b—ab—ab
6
62
a—-—ab; a—ab—b; b—a—ab; b—ab—-; b—ab—b; b—ab—ab
6
63
a—-—ab; a—ab—-; a—ab—a; b—a—ab; b—ab—a; b—ab—ab
6
64
a—b—ab; a—ab—b; a—ab—ab; b—-—ab; b—ab—-; b—ab—b
6
65
a—b—ab; a—ab—-; a—ab—a; a—ab—ab; b—-—ab; b—ab—a
6
29

Table C.3: The 97 reachable binary states (continued).
No.
triples a|L|R of the state
dmin
66
a—b—ab; a—ab—b; a—ab—ab; b—-—ab; b—ab—-; b—ab—ab
6
67
a—b—ab; a—ab—-; a—ab—ab; b—-—ab; b—ab—a; b—ab—ab
6
68
a—b—ab; a—ab—b; b—-—ab; b—ab—-; b—ab—b; b—ab—ab
6
69
a—b—ab; a—ab—-; a—ab—a; b—-—ab; b—ab—a; b—ab—ab
6
70
a—b—ab; a—ab—b; a—ab—ab; b—-—ab; b—b—ab; b—ab—-
6
71
a—b—ab; a—ab—-; a—ab—ab; b—-—ab; b—b—ab; b—ab—a
6
72
a—b—ab; a—ab—b; b—-—ab; b—b—ab; b—ab—-; b—ab—b
6
73
a—b—ab; a—ab—-; a—ab—a; b—-—ab; b—b—ab; b—ab—a
6
74
a—b—ab; a—ab—b; b—-—ab; b—b—ab; b—ab—-; b—ab—ab
6
75
a—b—ab; a—ab—-; b—-—ab; b—b—ab; b—ab—a; b—ab—ab
6
76
a—b—a; a—ab—-; a—ab—a; b—-—ab; b—b—a; b—b—ab
6
77
a—-—ab; a—a—ab; a—ab—b; a—ab—ab; b—a—ab; b—ab—-; b—ab—b
7
78
a—-—ab; a—a—ab; a—ab—-; a—ab—a; a—ab—ab; b—a—ab; b—ab—a
7
79
a—-—ab; a—a—ab; a—ab—b; a—ab—ab; b—a—ab; b—ab—-; b—ab—ab
7
80
a—-—ab; a—a—ab; a—ab—-; a—ab—ab; b—a—ab; b—ab—a; b—ab—ab
7
81
a—-—ab; a—a—ab; a—ab—b; b—a—ab; b—ab—-; b—ab—b; b—ab—ab
7
82
a—-—ab; a—a—ab; a—ab—-; a—ab—a; b—a—ab; b—ab—a; b—ab—ab
7
83
a—-—ab; a—ab—b; a—ab—ab; b—a—ab; b—ab—-; b—ab—b; b—ab—ab
7
84
a—-—ab; a—ab—-; a—ab—a; a—ab—ab; b—a—ab; b—ab—a; b—ab—ab
7
85
a—b—ab; a—ab—b; a—ab—ab; b—-—ab; b—ab—-; b—ab—b; b—ab—ab
7
86
a—b—ab; a—ab—-; a—ab—a; a—ab—ab; b—-—ab; b—ab—a; b—ab—ab
7
87
a—b—ab; a—ab—b; a—ab—ab; b—-—ab; b—b—ab; b—ab—-; b—ab—b
7
88
a—b—ab; a—ab—-; a—ab—a; a—ab—ab; b—-—ab; b—b—ab; b—ab—a
7
89
a—b—ab; a—ab—b; a—ab—ab; b—-—ab; b—b—ab; b—ab—-; b—ab—ab
7
90
a—b—ab; a—ab—-; a—ab—ab; b—-—ab; b—b—ab; b—ab—a; b—ab—ab
7
91
a—b—ab; a—ab—b; b—-—ab; b—b—ab; b—ab—-; b—ab—b; b—ab—ab
7
92
a—b—ab; a—ab—-; a—ab—a; b—-—ab; b—b—ab; b—ab—a; b—ab—ab
7
93
a—-—ab; a—a—ab; a—ab—b; a—ab—ab; b—a—ab; b—ab—-; b—ab—b; b—ab—ab
8
94
a—-—ab; a—a—ab; a—ab—-; a—ab—a; a—ab—ab; b—a—ab; b—ab—a; b—ab—ab
8
95
a—b—ab; a—ab—b; a—ab—ab; b—-—ab; b—b—ab; b—ab—-; b—ab—b; b—ab—ab
8
96
a—b—ab; a—ab—-; a—ab—a; a—ab—ab; b—-—ab; b—b—ab; b—ab—a; b—ab—ab
8
C.2 The transition table
The table gives, for every state, the numbers of the two successor states reached by
reading a and by reading b. It is the complete certificate for Lemma 7.1 and for Theorems
7.2 and 7.3: a reader may start at state 0, follow the entries and check every claim of this
paper about reachability by hand.
30

Table C.4: The transition table of the 97 binary states (first part).
No.
δa
δb
dmin
No.
δa
δb
dmin
0
1
2
0
17
32 33 4
1
3
4
1
18
18 34 4
2
5
6
1
19
35 36 4
3
7
8
2
20
37 38 4
4
9
10 2
21
39 21 4
5
11 12 2
22
22 40 4
6
13 14 2
23
41 42 4
7
7
15 3
24
43 44 4
8
16 17 3
25
45 25 4
9
18 19 3
26
46 47 4
10
20 21 3
27
48 49 4
11
22 23 3
28
50 27 4
12
24 25 3
29
32 51 5
13
26 27 3
30
30 52 5
14
28 14 3
31
53 54 5
15
16 29 4
32
55 56 5
16
30 31 4
33
57 33 5
Table C.5: The transition table of the 97 binary states (continued).
No.
δa
δb
dmin
No.
δa
δb
dmin
34
35 58 5
51
57 51 6
35
59 60 5
52
53 77 6
36
61 36 5
53
78 79 6
37
37 60 5
54
80 54 6
38
61 62 5
55
55 79 6
39
63 38 5
56
80 81 6
40
41 64 5
57
82 56 6
41
65 66 5
58
61 58 6
42
67 42 5
59
59 60 6
43
43 66 5
60
61 83 6
44
67 68 5
61
84 60 6
45
69 44 5
62
61 62 6
46
46 70 5
63
63 60 6
47
71 72 5
64
67 64 6
48
73 74 5
65
65 66 6
49
75 49 5
66
67 85 6
50
76 47 5
67
86 66 6
31

Table C.6: The transition table of the 97 binary states (continued).
No.
δa
δb
dmin
No.
δa
δb
dmin
68
67 68 6
83
61 83 7
69
69 66 6
84
84 60 7
70
71 87 6
85
67 85 7
71
88 89 6
86
86 66 7
72
90 72 6
87
90 87 7
73
73 89 6
88
88 89 7
74
90 91 6
89
90 95 7
75
92 74 6
90
96 89 7
76
76 70 6
91
90 91 7
77
80 77 7
92
92 89 7
78
78 79 7
93
80 93 8
79
80 93 7
94
94 79 8
80
94 79 7
95
90 95 8
81
80 81 7
96
96 89 8
82
82 79 7
State 0 is the empty state, the type of the empty word, and it is the only state of shortest
length 0; the entries of a state of shortest length d have shortest length at most d + 1,
and the search of Appendix A visits the states in the order of the table.
D
The state of every binary word of length at most eight
The table lists the 511 binary words of length 0 to 8, in layers of increasing length and
in lexicographic order within a layer, together with the number of the state reached from
the empty state and the length of the word; the numbers agree with Table C.1.
32

Table D.1: The 511 binary words of length at most eight and their states (first part).
word
No.
d word
No.
d word
No.
d word
No.
d
ε
0
0 a
1
1 b
2
1 aa
3
2
ab
4
2 ba
5
2 bb
6
2 aaa
7
3
aab
8
3 aba
9
3 abb
10
3 baa
11
3
bab
12
3 bba
13
3 bbb
14
3 aaaa
7
4
aaab
15
4 aaba
16
4 aabb
17
4 abaa
18
4
abab
19
4 abba
20
4 abbb
21
4 baaa
22
4
baab
23
4 baba
24
4 babb
25
4 bbaa
26
4
bbab
27
4 bbba
28
4 bbbb
14
4 aaaaa
7
5
aaaab
15
5 aaaba
16
5 aaabb
29
5 aabaa
30
5
aabab
31
5 aabba
32
5 aabbb
33
5 abaaa
18
5
abaab
34
5 ababa
35
5 ababb
36
5 abbaa
37
5
abbab
38
5 abbba
39
5 abbbb
21
5 baaaa
22
5
baaab
40
5 baaba
41
5 baabb
42
5 babaa
43
5
babab
44
5 babba
45
5 babbb
25
5 bbaaa
46
5
bbaab
47
5 bbaba
48
5 bbabb
49
5 bbbaa
50
5
bbbab
27
5 bbbba
28
5 bbbbb
14
5 aaaaaa
7
6
aaaaab
15
6 aaaaba
16
6 aaaabb
29
6 aaabaa
30
6
aaabab
31
6 aaabba
32
6 aaabbb
51
6 aabaaa
30
6
aabaab
52
6 aababa
53
6 aababb
54
6 aabbaa
55
6
aabbab
56
6 aabbba
57
6 aabbbb
33
6 abaaaa
18
6
abaaab
34
6 abaaba
35
6 abaabb
58
6 ababaa
59
6
ababab
60
6 ababba
61
6 ababbb
36
6 abbaaa
37
6
abbaab
60
6 abbaba
61
6 abbabb
62
6 abbbaa
63
6
abbbab
38
6 abbbba
39
6 abbbbb
21
6 baaaaa
22
6
baaaab
40
6 baaaba
41
6 baaabb
64
6 baabaa
65
6
baabab
66
6 baabba
67
6 baabbb
42
6 babaaa
43
6
babaab
66
6 bababa
67
6 bababb
68
6 babbaa
69
6
babbab
44
6 babbba
45
6 babbbb
25
6 bbaaaa
46
6
bbaaab
70
6 bbaaba
71
6 bbaabb
72
6 bbabaa
73
6
bbabab
74
6 bbabba
75
6 bbabbb
49
6 bbbaaa
76
6
bbbaab
47
6 bbbaba
48
6 bbbabb
49
6 bbbbaa
50
6
bbbbab
27
6 bbbbba
28
6 bbbbbb
14
6 aaaaaaa
7
7
33

Table D.2: The 511 binary words of length at most eight and their states (continued).
word
No.
d word
No.
d word
No.
d word
No.
d
aaaaaab
15
7 aaaaaba
16
7 aaaaabb
29
7 aaaabaa
30
7
aaaabab
31
7 aaaabba
32
7 aaaabbb
51
7 aaabaaa
30
7
aaabaab
52
7 aaababa
53
7 aaababb
54
7 aaabbaa
55
7
aaabbab
56
7 aaabbba
57
7 aaabbbb
51
7 aabaaaa
30
7
aabaaab
52
7 aabaaba
53
7 aabaabb
77
7 aababaa
78
7
aababab
79
7 aababba
80
7 aababbb
54
7 aabbaaa
55
7
aabbaab
79
7 aabbaba
80
7 aabbabb
81
7 aabbbaa
82
7
aabbbab
56
7 aabbbba
57
7 aabbbbb
33
7 abaaaaa
18
7
abaaaab
34
7 abaaaba
35
7 abaaabb
58
7 abaabaa
59
7
abaabab
60
7 abaabba
61
7 abaabbb
58
7 ababaaa
59
7
ababaab
60
7 abababa
61
7 abababb
83
7 ababbaa
84
7
ababbab
60
7 ababbba
61
7 ababbbb
36
7 abbaaaa
37
7
abbaaab
60
7 abbaaba
61
7 abbaabb
83
7 abbabaa
84
7
abbabab
60
7 abbabba
61
7 abbabbb
62
7 abbbaaa
63
7
abbbaab
60
7 abbbaba
61
7 abbbabb
62
7 abbbbaa
63
7
abbbbab
38
7 abbbbba
39
7 abbbbbb
21
7 baaaaaa
22
7
baaaaab
40
7 baaaaba
41
7 baaaabb
64
7 baaabaa
65
7
baaabab
66
7 baaabba
67
7 baaabbb
64
7 baabaaa
65
7
baabaab
66
7 baababa
67
7 baababb
85
7 baabbaa
86
7
baabbab
66
7 baabbba
67
7 baabbbb
42
7 babaaaa
43
7
babaaab
66
7 babaaba
67
7 babaabb
85
7 bababaa
86
7
bababab
66
7 bababba
67
7 bababbb
68
7 babbaaa
69
7
babbaab
66
7 babbaba
67
7 babbabb
68
7 babbbaa
69
7
babbbab
44
7 babbbba
45
7 babbbbb
25
7 bbaaaaa
46
7
bbaaaab
70
7 bbaaaba
71
7 bbaaabb
87
7 bbaabaa
88
7
bbaabab
89
7 bbaabba
90
7 bbaabbb
72
7 bbabaaa
73
7
bbabaab
89
7 bbababa
90
7 bbababb
91
7 bbabbaa
92
7
bbabbab
74
7 bbabbba
75
7 bbabbbb
49
7 bbbaaaa
76
7
bbbaaab
70
7 bbbaaba
71
7 bbbaabb
72
7 bbbabaa
73
7
bbbabab
74
7 bbbabba
75
7 bbbabbb
49
7 bbbbaaa
76
7
bbbbaab
47
7 bbbbaba
48
7 bbbbabb
49
7 bbbbbaa
50
7
bbbbbab
27
7 bbbbbba
28
7 bbbbbbb
14
7 aaaaaaaa
7
8
34

Table D.3: The 511 binary words of length at most eight and their states (continued).
word
No.
d word
No.
d word
No.
d word
No.
d
aaaaaaab
15
8 aaaaaaba
16
8 aaaaaabb
29
8 aaaaabaa
30
8
aaaaabab
31
8 aaaaabba
32
8 aaaaabbb
51
8 aaaabaaa
30
8
aaaabaab
52
8 aaaababa
53
8 aaaababb
54
8 aaaabbaa
55
8
aaaabbab
56
8 aaaabbba
57
8 aaaabbbb
51
8 aaabaaaa
30
8
aaabaaab
52
8 aaabaaba
53
8 aaabaabb
77
8 aaababaa
78
8
aaababab
79
8 aaababba
80
8 aaababbb
54
8 aaabbaaa
55
8
aaabbaab
79
8 aaabbaba
80
8 aaabbabb
81
8 aaabbbaa
82
8
aaabbbab
56
8 aaabbbba
57
8 aaabbbbb
51
8 aabaaaaa
30
8
aabaaaab
52
8 aabaaaba
53
8 aabaaabb
77
8 aabaabaa
78
8
aabaabab
79
8 aabaabba
80
8 aabaabbb
77
8 aababaaa
78
8
aababaab
79
8 aabababa
80
8 aabababb
93
8 aababbaa
94
8
aababbab
79
8 aababbba
80
8 aababbbb
54
8 aabbaaaa
55
8
aabbaaab
79
8 aabbaaba
80
8 aabbaabb
93
8 aabbabaa
94
8
aabbabab
79
8 aabbabba
80
8 aabbabbb
81
8 aabbbaaa
82
8
aabbbaab
79
8 aabbbaba
80
8 aabbbabb
81
8 aabbbbaa
82
8
aabbbbab
56
8 aabbbbba
57
8 aabbbbbb
33
8 abaaaaaa
18
8
abaaaaab
34
8 abaaaaba
35
8 abaaaabb
58
8 abaaabaa
59
8
abaaabab
60
8 abaaabba
61
8 abaaabbb
58
8 abaabaaa
59
8
abaabaab
60
8 abaababa
61
8 abaababb
83
8 abaabbaa
84
8
abaabbab
60
8 abaabbba
61
8 abaabbbb
58
8 ababaaaa
59
8
ababaaab
60
8 ababaaba
61
8 ababaabb
83
8 abababaa
84
8
abababab
60
8 abababba
61
8 abababbb
83
8 ababbaaa
84
8
ababbaab
60
8 ababbaba
61
8 ababbabb
83
8 ababbbaa
84
8
ababbbab
60
8 ababbbba
61
8 ababbbbb
36
8 abbaaaaa
37
8
abbaaaab
60
8 abbaaaba
61
8 abbaaabb
83
8 abbaabaa
84
8
abbaabab
60
8 abbaabba
61
8 abbaabbb
83
8 abbabaaa
84
8
abbabaab
60
8 abbababa
61
8 abbababb
83
8 abbabbaa
84
8
abbabbab
60
8 abbabbba
61
8 abbabbbb
62
8 abbbaaaa
63
8
abbbaaab
60
8 abbbaaba
61
8 abbbaabb
83
8 abbbabaa
84
8
abbbabab
60
8 abbbabba
61
8 abbbabbb
62
8 abbbbaaa
63
8
abbbbaab
60
8 abbbbaba
61
8 abbbbabb
62
8 abbbbbaa
63
8
abbbbbab
38
8 abbbbbba
39
8 abbbbbbb
21
8 baaaaaaa
22
8
35

Table D.4: The 511 binary words of length at most eight and their states (continued).
word
No.
d word
No.
d word
No.
d word
No.
d
baaaaaab
40
8 baaaaaba
41
8 baaaaabb
64
8 baaaabaa
65
8
baaaabab
66
8 baaaabba
67
8 baaaabbb
64
8 baaabaaa
65
8
baaabaab
66
8 baaababa
67
8 baaababb
85
8 baaabbaa
86
8
baaabbab
66
8 baaabbba
67
8 baaabbbb
64
8 baabaaaa
65
8
baabaaab
66
8 baabaaba
67
8 baabaabb
85
8 baababaa
86
8
baababab
66
8 baababba
67
8 baababbb
85
8 baabbaaa
86
8
baabbaab
66
8 baabbaba
67
8 baabbabb
85
8 baabbbaa
86
8
baabbbab
66
8 baabbbba
67
8 baabbbbb
42
8 babaaaaa
43
8
babaaaab
66
8 babaaaba
67
8 babaaabb
85
8 babaabaa
86
8
babaabab
66
8 babaabba
67
8 babaabbb
85
8 bababaaa
86
8
bababaab
66
8 babababa
67
8 babababb
85
8 bababbaa
86
8
bababbab
66
8 bababbba
67
8 bababbbb
68
8 babbaaaa
69
8
babbaaab
66
8 babbaaba
67
8 babbaabb
85
8 babbabaa
86
8
babbabab
66
8 babbabba
67
8 babbabbb
68
8 babbbaaa
69
8
babbbaab
66
8 babbbaba
67
8 babbbabb
68
8 babbbbaa
69
8
babbbbab
44
8 babbbbba
45
8 babbbbbb
25
8 bbaaaaaa
46
8
bbaaaaab
70
8 bbaaaaba
71
8 bbaaaabb
87
8 bbaaabaa
88
8
bbaaabab
89
8 bbaaabba
90
8 bbaaabbb
87
8 bbaabaaa
88
8
bbaabaab
89
8 bbaababa
90
8 bbaababb
95
8 bbaabbaa
96
8
bbaabbab
89
8 bbaabbba
90
8 bbaabbbb
72
8 bbabaaaa
73
8
bbabaaab
89
8 bbabaaba
90
8 bbabaabb
95
8 bbababaa
96
8
bbababab
89
8 bbababba
90
8 bbababbb
91
8 bbabbaaa
92
8
bbabbaab
89
8 bbabbaba
90
8 bbabbabb
91
8 bbabbbaa
92
8
bbabbbab
74
8 bbabbbba
75
8 bbabbbbb
49
8 bbbaaaaa
76
8
bbbaaaab
70
8 bbbaaaba
71
8 bbbaaabb
87
8 bbbaabaa
88
8
bbbaabab
89
8 bbbaabba
90
8 bbbaabbb
72
8 bbbabaaa
73
8
bbbabaab
89
8 bbbababa
90
8 bbbababb
91
8 bbbabbaa
92
8
bbbabbab
74
8 bbbabbba
75
8 bbbabbbb
49
8 bbbbaaaa
76
8
bbbbaaab
70
8 bbbbaaba
71
8 bbbbaabb
72
8 bbbbabaa
73
8
bbbbabab
74
8 bbbbabba
75
8 bbbbabbb
49
8 bbbbbaaa
76
8
bbbbbaab
47
8 bbbbbaba
48
8 bbbbbabb
49
8 bbbbbbaa
50
8
bbbbbbab
27
8 bbbbbbba
28
8 bbbbbbbb
14
8
Words of length above eight are not listed; their states are computed by the transition
of Lemma 7.1 and belong to the 97 states of Table C.1, which is the reason the search
terminates.
E
Recomputation files, readings and hashes
Three recomputable objects are submitted with the paper: the script recheck-QPW.py,
the ledger of readings readings-QPW.csv, and the correspondence between readings and
theorems in Table E.1. All three use the standard library only, and the script passes
exactly when its last line reads ALL PASS; every line of the ledger names the theorem it
belongs to, and a reading without a theorem is not entered.
36

Table E.1: The readings and the theorems they belong to.
reading
value
theorem
how it is read
states of T2 for m = 2
97
Thm. 7.2
breadth first search exhausts all transitions
largest shortest length, m = 2
8
Thm. 7.2
the distribution ends at length 8
singleton types, m = 2
19
Thm. 7.3
each letter at most twice, 1 + 2 + 4 + 6 + 6 = 19
states of T2 for m = 3
24826
Thm. 7.6
the search exhausts all three-letter transitions
largest shortest length, m = 3
15
Thm. 7.6
the distribution over 0 to 15 sums to 24826
singleton types, m = 3
271
Thm. 7.6
each letter at most twice, 1 + 3 + 9 + 24 + 54 + 90 + 90
The two files are recheck-QPW.py, the recomputation script of this paper, whose
SHA256 digest begins D7CE62D20A20, and readings-QPW.csv, the ledger of readings
of this paper, whose digest begins DEE511B5B8D1. The hash is the first twelve digits
of the SHA256, which changes with a single altered character and therefore serves to
check that the delivered file and the recomputation file are the same version. The values
of Table E.1 are produced by an actual run of the script and are not filled in by hand;
an assertion that the script does not cover does not appear in the table. Three further
counts are worth recording because they are independent of the automaton: the number
of binary words of length at most eight is 511 = 20 + · · · + 28, in agreement with the
511 rows of Table D.1; the number of ternary words in which each letter occurs at most
twice is 1 + 3 + 9 + 24 + 54 + 90 + 90 = 271, computed by the combinatorial formula of
Theorem 7.6 without any search; and the number of binary words of length at most four
in which each letter occurs at most twice is 1 + 2 + 4 + 6 = 13, of which the enumeration
finds all 13 to be singletons.
37
