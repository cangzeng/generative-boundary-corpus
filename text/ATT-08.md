Generative Boundary H - Minimum Description
Length as a Candidate for Generative Order - A
Falsification Structure
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 23, 2026
Abstract
This paper takes “minimum description length” (MDL) as one candidate for the no-
tation “generative order”, and examines which quantitative constraints it can bear
and at which points it can be refuted by external tests. The paper does not discuss
the epistemological reasonableness of the principle; it answers a harder question:
how far this route can be pushed in each of the three directions of coding, uncom-
putability and priors, and where its failure lies when it is pushed to the end.
The paper is organised around seven theorems, all with proofs that can be
checked line by line. Theorem 1 (Kraft–McMillan inequality) gives an exact charac-
terisation of the code-length families of prefix codes. Theorem 2 (two-sided bound
on expected code length) uses Gibbs’ inequality to prove that every prefix code sat-
isfies ¯L ≥H, and constructs a code with ¯L < H + 1. Theorem 3 (uncomputability
of Kolmogorov complexity) proves by a Berry-type counting contradiction that no
total halting Turing machine computes K. Theorem 4 (Chaitin incompleteness)
proves that for every sound recursively enumerable arithmetic theory there is a con-
stant c such that it proves no statement of the form “K(s) > m” with m > c.
Theorem 5 (MDL equals MAP) proves that under Kraft normalisation, minimising
L(h) −log P(D|h) is equivalent to maximising the posterior p(h)P(D|h). Theorem
6 (NML minimax regret) proves that on a finite model class the minimax regret of
the normalised maximum likelihood is exactly log CM. Theorem 7 (finite exact form
of no free lunch) states and proves that under non-repeating queries the observation
distribution does not depend on the algorithm.
Theorems 3, 4 and 7 give the falsification structure of the candidate: within a
local range determined by a given prior and hypothesis class it is a feasible book-
keeping method, but there is no uniform selection procedure covering the whole
space of structures; every statement claiming that such a procedure exists can be
refuted by a concrete counterexample.
Keywords: minimum description length; Kraft inequality; Kolmogorov complex-
ity; Chaitin incompleteness; normalized maximum likelihood; no free lunch theorem;
falsification structure
1

1
Introduction
1.1
Question and position
In formalising the settling of “from a question to a structure”, one common candidate
route is to view a structure as a compression of the data: among all descriptions that
explain the data, take the shortest one. The principle of minimum description length
(MDL) is the coding-theoretic version of this idea. This paper does not intend to write
a defence of this route, nor a verdict; it intends to write down its falsification structure:
first the quantitative constraints the route must obey, then where it can be overturned
by external facts, and where it cannot be overturned but also cannot be generalised
unconditionally.
Concretely, the paper answers four questions in turn. First: what conditions do the
code-length families of prefix codes satisfy, and between which quantities is the shortest
description length bracketed in coding theory (Section 3).
Second: can the shortest
description itself be computed by a total halting procedure, and can a sound formal
system prove much larger lower bounds (Section 4). Third: under what condition is
MDL equivalent to the Bayesian posterior, and what kind of optimality is the resulting
optimality (Section 5). Fourth: what happens when local optimality is pushed to all
problem classes (Section 6).
1.2
Notation
Write s for a binary string over {0, 1}∗and |s| for its length. For a binary string s,
let Ps = {sω : ω ∈{0, 1}ω} be the cylinder set of all infinite binary sequences with
prefix s; its measure is 2−|s|. A prefix code (prefix-free code) is a subset of {0, 1}∗in
which no codeword is a prefix of another. For a prefix code C = {c(x) : x ∈X} over a
finite or countable symbol set X, write l(x) = |c(x)| for the code length. For a discrete
probability distribution p, the entropy is H(p) = −P p(x) log2 p(x) (base 2, 0 log 0 = 0)
and the expected code length is ¯L(C) = P p(x)l(x).
For a fixed universal Turing machine U (inputs and outputs are binary strings), the
Kolmogorov complexity is K(x) = min{|p| : U(p) = x} (the shortest length of a program
p that halts with output x; ∞if there is no such program). The conditional complexity
is K(x|y) = min{|p| : U(p, y) = x}. For a finite data set D and a hypothesis h ∈H,
write P(D|h) for the likelihood and L(h) ∈N for the description length (which can
be given by a prefix code: L(h) = |c(h)| for some prefix code C). The MDL score is
S(h) = L(h) −log2 P(D|h).
1.3
Three disciplines
First, every item marked “theorem” and given a “proof” must be complete enough to
be checked line by line; standard results cited without proof (such as representability in
arithmetisation and the invariance theorem for universal machines) are marked as quoted,
with their use stated.
Second, every “cannot” assertion states with respect to which
resource and on which class it holds: uncomputable refers to total halting calculators in
2

the sense of Turing machines, incomplete refers to a fixed sound axiomatic system, and
no free lunch refers to the uniform average and the non-repeating query model. Third,
every theorem is followed by a “falsification reading”: what object, if someone produced
it, would overturn the theorem or the claim.
Table 1.1: The seven theorems at a glance: number, name, one-line conclusion, proof
instrument.
no.
theorem
one-line conclusion
proof instrument
1
Kraft–McMillan
prefix lengths: Kraft sum ≤1 (converse App. B)
counting, lexicographic
2
two-sided bound
mean length ≥H, and some code below H + 1
Gibbs, ceiling
3
K uncomputable
if K computable, n ≤log n + c eventually
diagonal counting
4
Chaitin
lower bounds by a sound r.e. theory have a ceiling
proof enumeration
5
MDL equals MAP
Kraft prior: both objectives share a solution
Kraft normalisation
6
NML regret
minimax regret equals log of the NML constant
sum contradiction
7
finite NFL
non-repeating queries: law is algorithm-free
counting induction
Seven rows. The seventh row says that the seven theorems fall into three groups: the
coding group (Theorems 1 and 2), the uncomputability group (Theorems 3 and 4), and
the prior-and-average group (Theorems 5, 6 and 7).
2
Basic facts on coding and measure
2.1
Cylinder sets and measure
Let Ps denote the set of infinite sequences with prefix s. For any two strings s, t: if
they are prefix-comparable (one is a prefix of the other), then Ps ⊆Pt or Pt ⊆Ps; if not,
Ps ∩Pt = ∅. The measure is µ(Ps) = 2−|s|, µ({0, 1}ω) = 1, and for a countable union of
pairwise disjoint cylinder sets the measure is countably additive (since cylinder sets are
clopen and their measure is the length weight).
Proposition
2.1
(Measure
of
disjointness). If
{s1, . . . , sn}
is
pairwise
prefix-
incomparable, then Pn
i=1 2−|si| ≤1.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 2.1
(cylinder sets and measure). How it is misread. reading it as an unconditional conclusion
after dropping the hypotheses.
Proof. The corresponding cylinder sets Psi are pairwise disjoint and all contained in
{0, 1}ω, so the measure of the union equals the sum of the measures and is at most 1.
2.2
Counting arguments
Lemma 2.2 (Length budget). The total number of binary strings of length less than n
is Pn−1
k=0 2k = 2n −1.
3

[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 2.2
(counting arguments). How it is misread. reading it as an unconditional conclusion after
dropping the hypotheses.
Proof. Summation of a geometric series.
Lemma 2.3 (Existence of high-complexity strings). For every n there is a string x with
K(x) ≥n.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof. There are at most 2n−1 programs of length less than n, and each program outputs
at most one string when it halts, so at most 2n −1 strings are output by programs of
length less than n. Take a string x that is not the output of any program of length less
than n (such a string exists because the set of all strings is countably infinite while the
set {U(p) : |p| < n, U(p) ↓} is finite). Then every program that outputs x has length at
least n, so K(x) ≥n.
2.3
Description length and one-to-one correspondence with coding
Let X be finite. A length function L: X →N is said to satisfy the Kraft condition if
P
x∈X 2−L(x) ≤1. If the Kraft condition holds, there is an injective code c: X →{0, 1}∗
that is prefix-free with |c(x)| = L(x) (Appendix B gives the complete construction).
Conversely, the code-length family of any prefix code satisfies the inequality (Theorem
1). Hence “description length” and “prefix code length” are two names of the same ob-
ject: every inequality proved below for code lengths is automatically a statement about
description lengths.
2.4
The computation model and the halting problem
The “uncomputable” assertion of Section 4 needs a fixed computation model. This
subsection collects the basic facts of that model so that the proofs of Theorems 3 and 4
can be checked line by line.
Definition 2.4 (Turing machine and computable functions). A Turing machine T con-
sists of a finite state set Q (containing an initial state q0 and halting states qacc, qrej),
a tape alphabet Γ (containing the blank □and the input letters {0, 1}) and a transition
function. An input string w ∈{0, 1}∗is written on a two-way infinite tape; the head starts
at the leftmost cell and at each step rewrites one cell, moves one cell and changes state
according to the transition rules. We say that T halts on w with output y (y ∈{0, 1}∗)
if after finitely many steps the machine enters qacc with tape content exactly y (all other
cells blank). A partial function f : {0, 1}∗→{0, 1}∗is computable if there is a Turing
4

machine T that on every w halts if and only if w ∈dom(f), and then outputs f(w). f is
total computable if dom(f) = {0, 1}∗. A set S ⊆{0, 1}∗is decidable if its characteristic
function is total computable; it is recursively enumerable (r.e.) if there is a total com-
putable enumeration procedure listing all elements of S (equivalently, a Turing machine
that halts on the elements of S, that is, recognises rather than decides).
Definition 2.5 (Universal Turing machine). A Turing machine U is universal if for
every Turing machine M and input w there is a string description dM (independent of
w) such that U halts on the code ⟨dM, w⟩with output M(w) (whenever M(w) is defined);
more concretely, U reads the self-delimiting concatenation of dM and w and simulates
M(w) step by step. The existence of universal machines is a standard fact (quoted; it can
be constructed from the encoding of a universal transition table).
Theorem
2.6
(Undecidability of the halting problem). The set H
=
{e
:
the Turing machine Te halts on its own code e} is undecidable. Here Te denotes the Tur-
ing machine with index e (an indexing enumerates all Turing machines).
[proved]
What the label preserves. a negative conclusion: under the stated hypotheses the map or
procedure does not exist; it is not an assertion about the existence of the objects. How
it is misread. reading it as the proposition being false, or as the objects mentioned not
existing.
Proof. Suppose H is decidable, that is, there is a Turing machine D that halts on e with
output 1 if e ∈H and output 0 if e /∈H. Construct the Turing machine T ∗: on input
string x, first simulate D(x); if D(x) outputs 1 then T ∗enters an infinite loop (never
moving the head); if D(x) outputs 0 then T ∗halts and accepts. Let e∗be the index of
T ∗. Then:
If e∗∈H, that is, T ∗halts on e∗—by the construction of T ∗this happens if and only
if D(e∗) outputs 0—then e∗/∈H: contradiction.
If e∗/∈H, that is, T ∗does not halt on e∗—by the construction of T ∗this happens if
and only if D(e∗) outputs 1—then e∗∈H: contradiction.
Neither case is possible, so D does not exist.
Proposition 2.7 (The diagonal function has no total computable extension). Define the
partial function h: {0, 1}∗⇀{0, 1}∗as follows: if U(e, e) halts and outputs a non-empty
string y, then h(e) is the string obtained by flipping the first bit of y (0 to 1, 1 to 0); if
U(e, e) halts and outputs the empty string, then h(e) = “0”; if U(e, e) does not halt then
h(e) is undefined. Then there is no total computable function g: {0, 1}∗→{0, 1}∗that
agrees with h on dom(h).
[proved]
What the label preserves. a negative conclusion: under the stated hypotheses the map or
procedure does not exist; it is not an assertion about the existence of the objects. How
it is misread. reading it as the proposition being false, or as the objects mentioned not
existing.
5

Proof. Suppose g is such a total computable function, and let G be a Turing machine
computing g (halting on all inputs). Let e be the index of G. The universal machine U
on input (e, e) simulates G(e), and G(e) halts with output g(e), so U(e, e) halts, that is,
e ∈dom(h). Hence g(e) = G(e) = the output of U(e, e). By the definition of h, h(e)
is the string obtained from g(e) by flipping the first bit (or “0” if g(e) is empty), which
differs from g(e). But consistency requires g(e) = h(e), a contradiction.
Proposition 2.8 (Two faces of semi-decidability). The set {e : Te halts on e} is r.e. but
undecidable; its complement is not r.e.
[proved]
What the label preserves. a negative conclusion: under the stated hypotheses the map or
procedure does not exist; it is not an assertion about the existence of the objects. How
it is misread. reading it as the proposition being false, or as the objects mentioned not
existing.
Proof. Semi-decidable: enumerate all computations of all (e, s) for s steps, and mark e
when it halts. Undecidable: Theorem 2.6. The complement is not r.e.: if both H and
Hc were r.e., then H would be decidable (enumerate both in parallel until one appears),
contradicting Theorem 2.6.
2.5
Summary of this section and where it is used above
We go through the following list one by one: fact, use. The existence of universal
machines (Definition 2.5): the basis of the machine-independent constant of Lemma 4.1
in Theorems 3 and 4. Undecidability of the halting problem (Theorem 2.6): background,
a decision task is not always feasible. The diagonal function has no total computable
extension (Proposition 2.7): the counter-element parallel for Theorem 3. H r.e. while Hc
is not r.e. (Proposition 2.8): the meaning of “reduction” for the U-class items of Section
7. Four items. The fourth item says: the four facts of this section each have a definite
place of use later, and no citation is kept “in reserve without use”.
3
The coding-side boundary: Kraft and expected code length
3.1
The Kraft–McMillan inequality
Theorem 1 (Kraft–McMillan). Let C be a prefix code. Then P
c∈C 2−|c| ≤1. Conversely,
if a length family (lx)x∈X (X finite) satisfies P
x 2−lx ≤1, then there is a prefix code C
with |c(x)| = lx for all x.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
6

Proof. (Forward direction) Let L = maxc∈C |c| (finite when C is finite; for the infinite
case see Corollary 3.2).
For each c ∈C let Tc = {cu : u ∈{0, 1}L−|c|} be the set
of all strings obtained by extending c to length L; then |Tc| = 2L−|c|. If c̸ = c′ then
Tc ∩Tc′ = ∅: otherwise some string of length L has both c and c′ as prefixes, so c, c′
are prefix-comparable, contradicting that C is prefix-free. All Tc are subsets of the set of
strings of length L, which has 2L elements, so
X
c∈C
2L−|c| ≤2L.
Dividing both sides by 2L gives P 2−|c| ≤1.
(Converse, X finite) Sort the symbols so that l1 ≤· · · ≤ln and P 2−li ≤1. Allocate
codewords ci one by one for i = 1, . . . , n (the ki-th string of length li in lexicographic
order), requiring ci to be prefix-incomparable with those already allocated. We maintain
the invariant: on the level of length li, the number of prefix positions occupied by earlier
codewords (of length ≤li) is at most 2li; concretely, the number of strings of length li
covered by the allocated codewords {c1, . . . , ci−1} is P
j<i 2li−lj ≤2li −1, so at least one
free position remains for ci. Formally, choose ci as the lexicographically least string of
length li that has no cj (j < i) as a prefix. Existence follows by counting: the number
of forbidden strings is at most P
j<i 2li−lj ≤2li · (P
j<i 2−lj) ≤2li. If equality held, all
strings of length li would be occupied; but P
j≤i 2−lj ≤1 implies P
j<i 2−lj ≤1 −2−li, so
the number of forbidden strings is at most 2li −1 and at least one is available. Thus ci
can be chosen; moreover, since the l’s are non-decreasing, any cj (j < i) has length ≤li
and is not a prefix of ci (as ci does not have cj as a prefix), and ci cannot be a prefix of
cj either (since |ci| ≥|cj| and ci does not have cj as a prefix; note that if ci were longer
than cj and had cj as a prefix it would be forbidden)—so {c1, . . . , ci} is still prefix-free.
The induction is complete.
Lemma 3.1 (Budget of free positions). In the construction above, the number of available
positions at step i is at least 2li −P
j<i 2li−lj ≥2li(1 −P
j<i 2−lj) ≥2li · 2−li = 1.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 3.1
(Kraft–McMillan inequality). How it is misread. reading it as an unconditional conclusion
after dropping the hypotheses.
Proof. The claim is the displayed inequality, obtained by multiplying both sides by 2li.
Corollary 3.2 (The countable case). If X is countable and the length family (lx) satisfies
P 2−lx ≤1, then there is a prefix code realising these lengths.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
7

Proof. First sort the countable symbol set by non-decreasing length (ties by the original
enumeration order): x1, x2, . . . , l1 ≤l2 ≤. . . . Perform for i = 1, 2, . . . the same greedy
step as in the converse of Theorem 1: at level li choose the lexicographically least string
that has no chosen cj (j < i) as a prefix. At step i, the number of strings of length li
forbidden by earlier codewords is P
j<i 2li−lj ≤2li P
j<i 2−lj ≤2li(1 −2−li) = 2li −1 (the
last step uses P
j≤i 2−lj ≤1), so at least one free string remains; and lj ≤li guarantees
that the chosen ci is prefix-incomparable with earlier codewords. Each xi receives a fixed
codeword at the finite step i, independently of symbols added later; taking the union
gives the whole code.
3.2
The two-sided bound on expected code length
Theorem 2 (Two-sided bound on expected code length). Let X be finite and let the prefix
code C correspond to a probability distribution p (p(x) > 0 for x ∈X, P p(x) = 1). Then:
(i) ¯L(C) ≥H(p); (ii) there is a prefix code C∗with ¯L(C∗) < H(p) + 1.
[proved]
What the label preserves. the branch that holds under the hypotheses of Section 3.2 (two-
sided bound on expected code length). How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. (i) Write q(x) = 2−l(x). By Theorem 1, its total Z = P
x q(x) ≤1. First prove
Gibbs’ inequality: for any two non-negative distributions p, r with total 1, D(p∥r) :=
P p(x) log2(p(x)/r(x)) ≥0. Indeed, using ln t ≤t −1 (t > 0, with equality if and only if
t = 1),
X
p(x) ln(r(x)/p(x)) ≤
X
p(x)(r(x)/p(x) −1) =
X
x
r(x) −
X
x
p(x) = 1 −1 = 0,
so P p ln(p/r) ≥0, and dividing by ln 2 > 0 gives D(p∥r) ≥0.
Now suppose Z = 1:
take r = q, then D(p∥q) = P p log2(p/q) = −H(p) +
P p(x)l(x) = ¯L −H ≥0.
If Z < 1: take r = q/Z (the normalised distribution),
then
D(p∥r) =
X
p log(p/q) + log Z = ¯L −H + log Z ≥0,
that is, ¯L ≥H −log Z ≥H (since Z ≤1 gives log Z ≤0). The two cases together give
(i).
(ii) Put l∗(x) = ⌈−log2 p(x)⌉. Then 2−l∗(x) ≤p(x), so P 2−l∗(x) ≤P p = 1, satis-
fying the Kraft condition; by the converse of Theorem 1 there is a code C∗with these
code lengths. Moreover l∗(x) < −log2 p(x) + 1; multiplying by p(x) and summing gives
¯L(C∗) < H(p) + 1.
8

3.3
The coding-side boundary table
Table 3.1: Boundary table on the coding side: quantity, lower bound, upper bound, remark.
quantity
lower bound
upper bound
remark
mean length ¯L
H(p)
H(p) + 1 (constructive)
prefix codes
longest length lmax
⌈log2(1/pmin)⌉
⌈log2(1/pmin)⌉+ 1
pmin = min p(x)
Kraft sum
0+
1−
equality iff the code is complete
Three rows. The third row says: coding theory brackets the “shortest description”
within one bit of the entropy, and the error budget of this two-sided bound does not
depend on the data length; every scheme aiming at code length close to the entropy
works within this band.
3.4
Falsification reading
If someone produced a prefix code with ¯L < H(p), then by Theorem 2(i) and its Gibbs
proof one of the hypotheses must be broken: either the code is not prefix-free (Kraft fails,
Z > 1), or the probability distribution is not normalised (P p̸ = 1). If someone produced
a length family satisfying Kraft for which no prefix code exists, that would contradict
the converse of Theorem 1 and Lemma 3.1—one checks whether the construction used a
countable limiting step (the hypothesis of Corollary 3.2). These two are all the seams on
the coding side that can be tested by external input.
the coding-side boundary: length families and the entropy band
code length l
Kraft budget 2−l
1
2
3
4
P 2−li ≤1
entropy band (Theorem 2)
H(p) ≤¯L(C) < H(p) + 1
the width is one bit, independent of |X|;
sharp at l∗(x) = ⌈−log2 p(x)⌉
apply to p
converse (Theorem 1): every family with
P 2−li ≤1 is realised by a prefix code
(Appendix B: greedy lexicographic construction)
Figure 3.1: The coding-side boundary. Prefix code lengths are exactly the families satisfying
the Kraft budget P 2−l ≤1 (Theorem 1, converse in Appendix B); against a distribution the
expected length is trapped in the one-bit entropy band H(p) ≤¯L < H(p) + 1 (Theorem 2).
The width of the band does not grow with the data length.
9

4
Boundaries on the uncomputable side: K uncomputable and
the Chaitin ceiling
4.1
Basic properties of Kolmogorov complexity
Fix a universal Turing machine U and agree that inputs and outputs of U are binary
strings. The following two are standard facts, cited with accurate statements for checking.
Lemma 4.1 (Machine-independent constant). For every Turing machine M there is a
constant d such that for every input w, if M(w) halts with output y then K(y) ≤|w| + d.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof. By the universality of U: there is a simulator program sim of length d such that
U(sim · w) simulates M(w) (with the code of M hard-wired into the program, its length
independent of w) and halts with the same output. Hence y has a description of length
|w| + d, and K(y) ≤|w| + d.
Lemma 4.2 (Length upper bound). There is a constant e such that K(x) ≤|x| + e for
every string x.
[proved]
What the label preserves. the direction and order of magnitude of the bound: it gives
the order of magnitude and the direction of the bound, not an exact constant. How it is
misread. reading it as an exact equality, or as holding uniformly for all parameters.
Proof. Take M to be the identity machine (read x, output x); Lemma 4.1 gives e =
d(identity machine).
Note that no lower bound on K is given by “length” (K(x) can be far smaller than
|x|, for highly compressible strings); but by Lemma 2.3, for every n there is a string with
K(x) ≥n. Together these show that K deviates from length by a bounded amount and
is unbounded over all strings.
4.2
Theorem 3: K is uncomputable
Theorem 3 (Uncomputability of Kolmogorov complexity). There is no Turing machine
that halts on every finite binary string x and outputs K(x).
[proved]
What the label preserves. a negative conclusion: under the stated hypotheses the map or
procedure does not exist; it is not an assertion about the existence of the objects. How
it is misread. reading it as the proposition being false, or as the objects mentioned not
existing.
10

Proof. Suppose such a Turing machine M exists: on input x it halts with output K(x)
(defined for all x since K(x) is finite). Construct the Turing machine T0 as follows; on
input bin(n) (the binary representation of n):
Step 1, decode n;
Step 2, enumerate binary strings x0, x1, x2, . . . in length–lexicographic order, and for
each x call M(x) to obtain K(x);
Step 3, at the first string x with K(x) ≥n, output x and halt.
T0 is a fixed Turing machine whose construction depends only on M. By Lemma 2.3,
for each n such an x exists, and M always halts, so T0 halts on every input n. Write
Pn = T0(bin(n)). By Lemma 4.1 (with M = T0 and constant d), for all n:
K(Pn) ≤|bin(n)| + d = ⌊log2 n⌋+ 1 + d ≤log2 n + d + 1.
On the other hand Pn is the first string with K(x) ≥n, so K(Pn) ≥n. Combining:
n ≤log2 n + d + 1.
This inequality fails for sufficiently large n (for example, at n = 2d+4 the right side is
≤(d + 4) + d + 1 = 2d + 5 < 2d+4), a contradiction. Hence M does not exist.
Corollary 4.3 (No shortest-description selector exists). There is no total halting Turing
machine D such that for every string x, D(x) halts and outputs a program c of length
exactly K(x) that outputs x under U.
[proved]
What the label preserves. a negative conclusion: under the stated hypotheses the map or
procedure does not exist; it is not an assertion about the existence of the objects. How
it is misread. reading it as the proposition being false, or as the objects mentioned not
existing.
Proof. If D existed, then M(x) := |D(x)| would halt on every x and output K(x),
contradicting Theorem 3.
4.3
Theorem 4: Chaitin incompleteness
Theorem 4 (Chaitin incompleteness). Let T be a recursively enumerable theory in the
language of arithmetic (its theorem set is enumerable), and suppose T is sound: every
theorem of T is true in the standard model. Then there is a constant c such that for every
string s and every integer m > c, T ⊢“K(s) > m” does not hold.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
11

Proof. Suppose no such c exists. Then for every integer c there are a string s and m > c
with T ⊢“K(s) > m”. Construct the Turing machine Q as follows; on input bin(c):
Step 1, decode c;
Step 2, enumerate all proofs of T in proof-length–lexicographic order, and check
whether the conclusion of each proof is a sentence of the form “K(s) > m” with m > c
(skip if the conclusion is not of this form; also skip if it is K(s) > m with m ≤c);
Step 3, at the first conclusion “K(s) > m” with m > c, output that s and halt.
By the supposition, for every c such a proof exists (that is, it can be enumerated in
T), so Q(bin(c)) halts for every c, outputting sc with T ⊢“K(sc) > mc”, where mc > c.
By the soundness of T, this theorem is true in the standard model, that is,
K(sc) > mc > c.
On the other hand, by Lemma 4.1 (with T0 = Q and constant d′), K(sc) ≤|bin(c)|+d′ =
⌊log2 c⌋+ 1 + d′ ≤log2 c + d′ + 1. Combining:
c < K(sc) ≤log2 c + d′ + 1.
This likewise fails for sufficiently large c (at c = 2d′+3 the right side is ≤(d′ +3)+d′ +1 =
2d′ + 4 < 2d′+3). Contradiction. Hence such a constant c exists.
4.4
Discussion: two boundary remarks
First, the soundness hypothesis in Theorem 4 cannot be dropped. If T could prove
false statements in the standard model, then “K(s) > m” could be proved by T while
being false when m exceeds the true K(s), and the step K(sc) > mc of the supposition
would not follow. For a T assumed only consistent, the statement has to be rewritten as
restricted Σ1-soundness or replaced by a Rosser-type argument, with a correspondingly
weaker conclusion; this paper uses only the sound version.
Second, the constant c of Theorem 4 depends on the coding of T and on the choice of
the universal machine U, but it is not “directly computable”: c varies with the axiomatic
complexity of T and the description length of U, and in general its value cannot be read
off from the statement of T. Any work claiming to give an explicit c must actually give
the enumeration of proofs and the length computation of the program construction—a
check that is itself an executable external check (see the P1-class items of Section 7).
4.5
The uncomputability-side boundary table
Table 4.1: Boundary table on the uncomputable side: assertion, resource hypothesis,
conclusion, counterexample construction.
assertion
resource hypothesis
conclusion
counterexample construction
K computable
a total halting machine for K
does not exist
T0(bin(n)): first string with
K ≥n
shortest program
computable
a total shortest-program machine
does not exist
Corollary 4.3
T proves all K lower
bounds
a sound r.e. arithmetic theory T
ceiling c exists
Q(bin(c)) enumerates proofs
12

Three rows. The third row says: the proofs of the three conclusions share one template:
assuming the task can be done everywhere, one constructs a searcher with “K(x) ≥n”
as its halting condition and presses the contradiction between n and its own description
length down to the order of log n.
4.6
Two supplementary propositions on undecidability
Theorem 3 says that “K has no total halting calculator”. A finer picture is: although
K is uncomputable, it has a representation as the upper limit of a computable sequence;
and the layer that decides “is K(x) below a given bound” is exactly the undecidable one.
The following two propositions make this picture concrete.
Proposition 4.4 (Upper semi-approximability of K). For each string x and integer
s ≥0, define Ks(x) = min{|p| : |p| ≤s, U(p) halts within s steps with output x} (and
Ks(x) = ∞if there is no such p). Then: (i) for each fixed s, the map x 7→Ks(x) is
computable (with values in N ∪{∞}); (ii) for each x, Ks(x) is non-increasing in s, and
for sufficiently large s it stabilises at K(x).
[proved]
What the label preserves. a one-way implication: it holds in one direction only, the reverse
being treated separately. How it is misread. using a one-way implication as if it were an
equivalence.
Proof. (i) There are only finitely many programs of length ≤s (P
k≤s 2k), so one simulates
each for s steps to see whether it halts and what it outputs, and takes the minimal length;
this takes finitely many steps and is computable. (ii) As s grows, the set of programs
taking part in the comparison only grows (the set of programs halting within s steps
is monotone in s), so Ks(x) is non-increasing.
By the definition of K(x), there is a
program p∗of length K(x) that halts within some finite number of steps s∗with output
x. For s ≥max(s∗, K(x)) we have |p∗| = K(x) ≤s and s ≥s∗, so p∗is a candidate for
Ks(x) and Ks(x) ≤K(x). On the other hand every program halting within s steps with
output x has length ≥K(x) (the definition of K ranges over all halting programs), so
Ks(x) ≥K(x). Hence Ks(x) = K(x) for s ≥max(s∗, K(x)).
Proposition 4.5 (“K(x) < n” is undecidable). The set A = {(x, n) : K(x) < n} is
recursively enumerable but undecidable; its complement {(x, n) : K(x) ≥n} is not r.e.
[proved]
What the label preserves. a negative conclusion: under the stated hypotheses the map or
procedure does not exist; it is not an assertion about the existence of the objects. How
it is misread. reading it as the proposition being false, or as the objects mentioned not
existing.
Proof. r.e.: to semi-decide (x, n) ∈A, simulate in a dovetail fashion all programs of
length < n in parallel; accept as soon as some program outputs x. If K(x) < n such a
program halts within finitely many steps and the process terminates; otherwise it does
not terminate. Hence A is semi-decidable.
13

Undecidable: if A were decidable, then K(x) could be computed for any x: ask (x, n) ∈
A one by one from n = 0; let n0 be the first n with answer “yes”; then n0 = K(x) + 1
(the first n for which “K(x) < n” holds is K(x) + 1: for n ≤K(x) it is false, and at
n = K(x) + 1 it is true). Hence K(x) = n0 −1 would be computable, contradicting
Theorem 3.
The complement is not r.e.: if the complement were also r.e., then A could be decided
by enumerating in parallel with A, contradicting the above.
We go through the following list one by one: object, computability status, conclusion.
K(x) (exact value): uncomputable (Theorem 3); no total halting calculator.
Ks(x)
(step-truncated): computable, non-increasing in s and tending to K(x); upper semi-
approximable. {K(x) < n}: r.e. but undecidable (Proposition 4.5); the complement is
not r.e.
Three items.
The third item says: the three together give the three-layer picture
“upper bound approximable, exact value uncomputable, comparison undecidable”; this
explains why below (Section 7) the item “exact value of K” is classified U while the item
“step truncation” can enter P.
4.7
Summary
We go through the following list one by one: theorem/proposition, one-line function.
Theorem 3: K has no total halting calculator. Corollary 4.3: no shortest-description
selector exists. Theorem 4: proofs of lower bounds on K in a sound r.e. theory have
a constant ceiling.
Proposition 4.4: K is upper semi-approximated by a computable
sequence. Proposition 4.5: {K(x) < n} is r.e. but undecidable.
Five items. The fifth item says: the five conclusions of this section form the complete
boundary table on the uncomputable side; each comes with an explicit hypothesis (the
universal machine U, the soundness and enumerability of T, the integrality of n), and no
conclusion is claimed outside these hypotheses.
14

the uncomputable side: three layers of K and the constant ceiling
s (steps)
Ks(x)
K(x)
Ks(x) ↓K(x)
provable ceiling m ≤c (Thm. 4)
computable at each s
K not computable (Thm. 3)
no total halting calculator
no shortest-description selector
(Cor. 4.3)
{K(x) < n} r.e., undecidable;
complement not r.e. (Prop. 4.5)
Berry counting
Figure 4.1: The uncomputable side. The step-truncated complexity Ks(x) is computable for
each s and decreases to K(x) (Proposition 4.4); the exact value is not computable (Theorem
3), no shortest-description selector exists (Corollary 4.3), and the comparison set {K(x) < n}
is r.e. but undecidable (Proposition 4.5). A sound r.e. theory proves K(s) > m only below a
constant ceiling c (Theorem 4).
5
Probabilistic interpretation and priors: from MDL to MAP
and NML
5.1
The two parts of MDL and Kraft normalisation
The MDL score S(h) = L(h)−log2 P(D|h) consists of two parts: the model description
length L(h) and the data-fit term −log2 P(D|h). Regard L(h) as the code length of
some prefix code C; by Theorem 1 it satisfies the Kraft sum P
h 2−L(h) ≤1 (for a finite
hypothesis class). Define the normalisation constant Z = P
h 2−L(h) ∈(0, 1] and the prior
p(h) = 2−L(h)/Z.
This is a probability distribution on the finite hypothesis class (non-negative, summing
to 1). Z = 1 if and only if C is a complete code (the Kraft sum takes equality), in which
case p(h) = 2−L(h) is exactly the form “length is the negative log prior”; when Z < 1 the
prior is normalised and the relation between the length and −log p differs by the constant
log2 Z.
5.2
Theorem 5: MDL equals MAP
Theorem 5 (MDL and maximum a posteriori). Let the hypothesis class H be finite,
let L: H →N satisfy the Kraft condition P
h 2−L(h) ≤1, let Z = P
h 2−L(h), and let
p(h) = 2−L(h)/Z. Then for every data set D (with P(D|h) > 0 for all h ∈H): (i) for
all h, −log2[p(h)P(D|h)] = S(h) + log2 Z; (ii) arg minh S(h) = arg maxh p(h)P(D|h),
and minh S(h) = −log2(maxh p(h)P(D|h)) + log2 Z; (iii) (the converse direction of the
equivalence) if a prior p and a length family L satisfy L(h) = −log2 p(h) + log2 Z for all
h, then (ii) holds for every data set D.
15

[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 5.2
(Theorem 5: MDL equals MAP). How it is misread.
reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. (i) Direct computation:
−log2[p(h)P(D|h)] = −log2 2−L(h) + log2 Z −log2 P(D|h)
= L(h) + log2 Z −log2 P(D|h) = S(h) + log2 Z.
(ii) By (i) the negative log posterior and S(h) differ by the constant log2 Z independent
of h, so the two attain their minimum and maximum at the same h; taking h∗that
simultaneously minimises S and maximises the posterior and substituting into (i) gives
−log2[p(h∗)P(D|h∗)] = S(h∗)+log2 Z, that is, min S = −log2 max[p(h)P(D|h)]+log2 Z.
(iii) If L(h) = −log2 p(h) + log2 Z, then substituting again into the derivation
of (i):
−log2[p(h)P(D|h)] = (−log2 p(h)) + (−log2 P(D|h)) = (L(h) −log2 Z) +
(−log2 P(D|h)) = S(h) −log2 Z, which still differs only by a constant, so (ii) holds.
What Theorem 5 says is the precise meaning of “MDL equals MAP”: the equality holds
when the length family satisfies Kraft and the prior is normalised as 2−L; then minimising
the MDL score and maximising the posterior are two writings of the same optimisation
problem. Away from Kraft normalisation there is no longer a uniform conversion between
“length” and “probability”.
Proposition 5.1 (Approximate lengths under an arbitrary prior). Let p be a probability
distribution on a finite H with p(h) > 0 for all h. Put L(h) = ⌈−log2 p(h)⌉. Then: (a)
L satisfies the Kraft condition, so some prefix code realises L; (b) for all h, −log2 p(h) ≤
L(h) < −log2 p(h)+1; (c) for every D, minh S(h) < minh[−log2 p(h)−log2 P(D|h)]+1.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof. (a) P 2−L(h) ≤P 2log2 p(h) = P p(h) = 1; a prefix code follows from the converse
of Theorem 1. (b) The definition of the ceiling. (c) Put T(h) = −log2 p(h)−log2 P(D|h).
By (b), T(h) ≤S(h) < T(h) + 1 for each h. Let hT minimise T; then min S ≤S(hT) <
T(hT) + 1 = min T + 1. On the other hand S(h) ≥T(h) ≥min T for all h, so min S ≥
min T. Combining gives (c).
5.3
Theorem 6: minimax regret of NML
The local optimality of MDL is “optimal for a single data set given a prior”. If one
asks “within the same model class, how small can the worst-case regret be”, the answer
is given by the normalised maximum likelihood (NML). Let X be a finite sample space
16

and let the model class M = {P1, . . . , PK} be a family of probability distributions on X
(with Pθ(x) > 0 for all θ, x). Write ˆP(x) = maxθ Pθ(x) and
CM =
X
x∈X
ˆP(x).
(Note CM ≥P
x Pθ(x) = 1 for any fixed θ, so CM ≥1.) Define the normalised maximum
likelihood distribution Q∗(x) = ˆP(x)/CM. For any distribution Q define its worst-case
logarithmic regret
R(Q) = max
x∈X log2[ ˆP(x)/Q(x)].
Theorem 6 (Minimax regret of NML). minQ R(Q) = log2 CM, and the minimum is
attained at Q = Q∗(uniquely: if Q̸ = Q∗and Q is a distribution, then some x satisfies
ˆP(x)/Q(x) > CM).
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof. (Lower bound) Let Q be any distribution. If R(Q) < log2 CM, then ˆP(x)/Q(x) <
CM, that is, ˆP(x) < CMQ(x), for all x; summing over x gives CM = P
x ˆP(x) <
CM
P
x Q(x) = CM, a contradiction. Hence R(Q) ≥log2 CM.
(Attainment) For Q∗: for every x, ˆP(x)/Q∗(x) = CM, so R(Q∗) = log2 CM.
(Uniqueness) If Q is a distribution with Q̸ = Q∗, then by normalisation Q(x)/Q∗(x)
is not identically 1 on X while its Q∗-weighted mean is 1 (P Q∗· (Q/Q∗) = P Q = 1),
so some x has Q(x)/Q∗(x) < 1, that is, ˆP(x)/Q(x) > ˆP(x)/Q∗(x) = CM, hence R(Q) >
log2 CM.
5.4
Examples and numerical table
Table 5.1: NML constants for the two-model class “fair coin / always positive”: sample space,
model class, values of ˆP, CM, log2 CM.
X
model class
values of ˆP
value
log2 CM
{H, T} (1 toss)
fair; positive
H: 1, T: 1/2
1.5
≈0.585
{HH, . . . , TT} (2 tosses)
fair; positive
HH: 1, others 1/4
1.75
≈0.807
same (n tosses)
fair; positive
positive: 1, others 2−n
see
text
see formula
Three rows. The third row says: as n grows CM →2 and log2 CM →1 bit; the
two-model class “always positive versus fair coin” needs at worst one bit of regret under
NML (one bit for the all-positive data, tending to 0 otherwise), which is exactly the
coding-theoretic reading of “choosing between two models costs at most one bit”.
Proposition 5.2 (Computability and bounds of CM). When X is finite and the model
class M is finitely given, CM = P
x maxθ Pθ(x) can be computed in finitely many steps;
and 1 ≤CM ≤|M|.
17

[proved]
What the label preserves. the branch that holds under the hypotheses of Section 5.4 (ex-
amples and numerical table). How it is misread. reading it as an unconditional conclusion
after dropping the hypotheses.
Proof. The finite sum and the finite maximum can be enumerated directly; the lower
bound CM ≥1 follows from ˆP(x) ≥P1(x); for the upper bound ˆP(x) ≤P
θ Pθ(x), and
summing gives CM ≤P
θ
P
x Pθ(x) = |M|.
5.5
The prior-side boundary table
Table 5.2: Boundary table on the prior side: object, exact optimality, approximation / worst
case, condition.
object
exact optimality
approximation / worst case
condition
MDL = MAP
same h optimal for both
—
Kraft p = 2−L/Z
arbitrary prior 7→length
difference ≤1 bit
min S < min T + 1
L = ⌈−log p⌉
NML
worst regret log2 CM
unique Q∗= ˆP/CM
finite X, Pθ > 0
Three rows. The third row says: the three conclusions on the prior side separately
state “under what condition it is optimal, which kind of optimality it is, and how large
the error is”—clearly distinct from using MDL as an absolute criterion.
5.6
Falsification reading
If someone proposes that MDL and MAP are “not equivalent”, first check against
Theorem 5: is the prior normalised as 2−L(h)/Z? If not normalised, “not equivalent” is
no counterexample (Proposition 5.1 gives the approximation relation up to one bit). If
someone proposes that there is a distribution strictly better than NML for all data, that
contradicts the lower bound of Theorem 6—check whether the sample space is finite,
whether the model class is finite, and whether Pθ(x) > 0 holds pointwise; if some Pθ(x) =
0, the definition of CM has to be redone (the maximum may be 0 and the denominator
of Q∗must avoid it).
5.7
The joint Kraft bound for two-part codes
Above, MDL was written as two terms, “model length plus data likelihood”. If the
two terms are really treated as the two segments of one code, a joint version of the Kraft
inequality locks them together. This bound gives the coding-theoretic meaning of the
MDL score: the score is not an assembled notation but the code length of a prefix code.
Definition 5.3 (Two-part code). Let H be finite and for each h ∈H let Dh be a data
set (finite or countable). Take a prefix code c1 : H →{0, 1}∗on H (injective, prefix-free)
with code length L(h) = |c1(h)|; for each h take a prefix code c(h)
2 : Dh →{0, 1}∗on Dh
with code length L(D|h) = |c(h)
2 (D)|. Define the joint code c(h, D) as the concatenation
of c1(h) followed by c(h)
2 (D).
18

Lemma 5.4 (The joint code is prefix-free). The joint code c: {(h, D)} →{0, 1}∗is
injective and prefix-free.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 5.7
(joint Kraft bound for two-part codes). How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. Injectivity: if c(h, D) = c(h′, D′), then c1(h) and c1(h′) are both prefixes of that
string, so prefix-freeness of C1 gives c1(h) = c1(h′) and hence h = h′; removing this prefix
leaves c(h)
2 (D) = c(h)
2 (D′), and prefix-freeness of C(h)
2
gives D = D′. Prefix-freeness: if
c(h, D) were a proper prefix of c(h′, D′), then c1(h) would be a prefix of c1(h′) (since
|c1(h)| < |c(h, D)| < |c(h′, D′)| and both c1(h) and c1(h′) sit at the front of c(h′, D′)), so
prefix-freeness of C1 gives c1(h) = c1(h′); removing this common prefix leaves c(h)
2 (D) a
proper prefix of c(h)
2 (D′), contradicting that C(h)
2
is prefix-free.
Theorem 8 (Joint Kraft bound). In the notation above, P
h∈H
P
D∈Dh 2−L(h)−L(D|h) ≤1.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 5.7
(joint Kraft bound for two-part codes). How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. By Lemma 5.4, C = {c(h, D) : h ∈H, D ∈Dh} is a prefix code with code lengths
L(h) + L(D|h). Applying Theorem 1 term by term gives the claim.
Corollary 5.5 (Normalisation of the two parts). Put Zjoint = P
h
P
D 2−L(h)−L(D|h) ∈
(0, 1].
Then P(h, D) := 2−L(h)−L(D|h)/Zjoint is a probability distribution on {(h, D)};
for each h, P(h, D)
=
P(h) · P(D|h), where P(h)
=
P
D P(h, D)
=
2−L(h) ·
(P
D 2−L(D|h))/Zjoint and P(D|h) = P(h, D)/P(h) = 2−L(D|h)/ P
D′ 2−L(D′|h). Hence the
two-part code yields a single joint distribution whose marginal and conditional distribu-
tions come from normalising the two layers separately; conversely, every joint distribution
P(h, D) can be realised by a two-part code with redundancy at most 2 bits (take length
⌈−log P(D|h)⌉for each h and length ⌈−log P(h)⌉for h, by Proposition 5.1).
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 5.7
(joint Kraft bound for two-part codes). How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. Positivity and ≤1 of Zjoint follow from Theorem 8. Factorisation: P(h, D) =
2−L(h)2−L(D|h)/Zjoint, and the normalisation factorisation is verified directly; P(D|h) =
2−L(D|h)/ P
D′ 2−L(D′|h) follows by substitution.
Realisation bound: apply the ceiling
lengths of Proposition 5.1 to the two layers separately; the joint code length satisfies
L(h) + L(D|h) < −log2 P(h) + 1 −log2 P(D|h) + 1 = −log2 P(h, D) + 2.
19

Proposition 5.6 (Code-length realisation of NML). For finite X and a finite model class
M, with CM = P
x ˆP(x) and Q∗(x) = ˆP(x)/CM, there is a prefix code C∗on X such
that for all x: −log2 Q∗(x) ≤L∗(x) < −log2 Q∗(x) + 1, that is, 2−L∗(x) > Q∗(x)/2.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof. Apply Theorem 2(ii) to the distribution Q∗:
l∗(x) = ⌈−log2 Q∗(x)⌉satisfies
P 2−l∗(x) ≤P Q∗(x) = 1, so the converse of Theorem 1 yields a prefix code with these
lengths, and term by term l∗(x) < −log2 Q∗(x) + 1.
5.8
The position of the two-part code
Theorem 8 fixes the coding-theoretic meaning of the MDL score S(h) = L(h) −
log P(D|h): if P(D|h) is realised as a prefix code length, then S(h) is precisely the
joint code length (the data term) plus the model code length (the model term), read as
a negative logarithm. This formulation has two limits that must be stated. First, a two-
part code requires the prefix code structure of H and Dh (the hypotheses of Theorem 8);
second, the likelihood P(D|h) need not equal 2−L(D|h) (it differs by a normalisation con-
stant), so a strict equality requires normalising the two layers separately as in Corollary
5.5.
We go through the following list one by one: object, equality or inequality, condi-
tion. Joint Kraft: P 2−L(h)−L(D|h) ≤1; both layers are prefix codes. Joint distribution
factorisation: P(h, D) = P(h)P(D|h); Zjoint normalisation. Code realisation of an arbi-
trary joint distribution: redundancy ≤2 bits; Proposition 5.1 used twice. Code-length
realisation of NML: 2−L(x) > Q∗(x)/2; L(x) = ⌈−log Q∗(x)⌉.
Four items.
The fourth item says: the two-part code raises MDL from a “scoring
formula” to a “genuine prefix code” plus a normalised joint distribution, at the cost of
at most 2 bits of redundancy—together with the MAP interpretation of Theorem 5 this
forms the coding–probability double reading of MDL.
6
No free lunch: finite exact form
6.1
The model and Theorem 7
The boundaries of the preceding sections all carry conditions (given prior, given hy-
pothesis class, given model class). To push “minimum description selection” to “uniformly
over all problem classes”, the blocking result is an averaging theorem. First fix its finite
exact form.
Let X be a finite input set (|X| = N ≥1) and Y a finite output set (|Y | = M ≥1).
Let Ω= Y X be the set of all functions f : X →Y , |Ω| = M N. Put the uniform prior on
Ω: f is chosen uniformly at random from Ω.
20

An algorithm A: a deterministic procedure making t queries (t a fixed integer, 0 ≤
t ≤N).
At the i-th step (i = 1, . . . , t) it chooses, on the basis of the observations
(x1, f(x1)), . . . , (xi−1, f(xi−1)) so far, an input xi ∈X not queried before and receives
the response yi = f(xi). Such an algorithm is said to satisfy the non-repeating query
condition. For f and A, denote its observed response sequence by (y1, . . . , yt) (the xi
are determined by A’s decision rule from the earlier observations and hence also by the
y-sequence).
Theorem 7 (No free lunch under non-repeating queries, finite form). Let A be any
deterministic t-query algorithm satisfying the non-repeating query condition. Then for
every sequence (y1, . . . , yt) ∈Y t, exactly M N−t functions f ∈Ωhave observed re-
sponse sequence (y1, . . . , yt) under A.
Hence, when f is uniform, (y1, . . . , yt) is uni-
form on Y t; and for any statistic T(y1, . . . , yt) depending only on the observed responses,
Ef∼U[T(y1, . . . , yt)] = M −t P
(y1,...,yt)∈Y t T(y1, . . . , yt), independently of A’s decision rule.
[proved]
What the label preserves. the branch that holds under the hypotheses of Section 6.1 (the
model and Theorem 7). How it is misread. reading it as an unconditional conclusion after
dropping the hypotheses.
Proof. For a given sequence ¯y = (y1, . . . , yt), define the query sequence x1, . . . , xt recur-
sively: x1 = A(∅) (the first query of A, a fixed element); xi = A((x1, y1), . . . , (xi−1, yi−1)).
By the non-repeating condition, for any f that makes A produce ¯y along the path, these
xi are pairwise distinct. Define the set
Ω(¯y) = {f ∈Ω: f(xi) = yi for i = 1, . . . , t}.
These are t pointwise constraints on function values. Once x1, . . . , xt are distinct (and
they are, by the non-repeating property of A, because A depends only on earlier observa-
tions and xi is uniquely determined by simulating A along the path ¯y), the size of Ω(¯y) is
M N−t: t of the N input points have their values fixed, and each of the remaining N −t
points takes any element of Y .
Now check two inclusions. First, if f ∈Ω(¯y), then the observed sequence of A on
f is exactly ¯y: induct on i; at step 1 A queries x1 and f(x1) = y1; if the first i −1
observations are (y1, . . . , yi−1), then at step i A queries xi (by definition) and f(xi) = yi.
Hence Ω(¯y) ⊆{f : observed sequence of A = ¯y}.
Second, the reverse inclusion: if the observed sequence of A on f is ¯y, then by induction
the i-th query of A is xi from (x1, . . . , xt), so f(xi) = yi, that is, f ∈Ω(¯y).
Hence {f : observed sequence of A = ¯y} = Ω(¯y), of size M N−t. Summing over ¯y:
P
¯y M N−t = M t · M N−t = M N = |Ω|, consistent with the whole space, with no overlap
and no omission. Therefore each probability is M−t, the uniform distribution holds, and
the expectation of a statistic is obtained by summing against this uniform distribution,
giving the expression independent of A.
Corollary 6.1 (Any two algorithms have the same average performance). Let A, A′ be
two deterministic t-query algorithms satisfying the non-repeating query condition. Then
21

for any observation statistic T (for example the mean or maximum of the observed values,
or any function of the histogram of the observed values), Ef∼U[T(A)] = Ef∼U[T(A′)]. In
particular, if T is the arithmetic mean of the observed values, both expectations equal
¯y := M −1 P
y∈Y y.
[proved]
What the label preserves. the branch that holds under the hypotheses of Section 6.1 (the
model and Theorem 7). How it is misread. reading it as an unconditional conclusion after
dropping the hypotheses.
Proof. Apply Theorem 7 to each algorithm; both expectations equal M−t P T(¯y), in-
dependent of A.
For T = (1/t) P yi, compute M −t P
¯y(1/t) P
i yi = (1/t) P
i M −t ·
(M t−1 P
y y) = (1/t) P
i ¯y = ¯y.
Proposition 6.2 (Randomisation does not help). If an algorithm is allowed internal
randomness (a probability mixture of deterministic algorithms), then under the uniform
prior on f and independence of the internal randomness from f, the expectation of any
observation statistic is still M −t P T(¯y), independent of the algorithm.
[proved]
What the label preserves. the branch that holds under the hypotheses of Section 6.1 (the
model and Theorem 7). How it is misread. reading it as an unconditional conclusion after
dropping the hypotheses.
Proof. Condition on the internal random seed r; the algorithm Ar is deterministic. By
Theorem 7, the expectation of Ar is the same constant; averaging over r still gives that
constant.
6.2
Explanation and exclusion of misreadings
First, Theorem 7 is a “uniform average” theorem: it says that under the uniform prior
on Ωand non-repeating queries all algorithms have the same average performance. It
does not say that “on some concrete problem class all algorithms perform the same”:
if the prior concentrates on a class of functions (for example a class of compressible /
low-description-length functions), different algorithms can differ significantly. Second, it
does not say that “all algorithms are equally bad”: equal averages do not prevent one
algorithm from being better on a particular subset and worse on another. So reading
Theorem 7 as “no useful algorithm exists” is an over-reading; it pushes the statement of
Section 5 that “local optimality depends on the prior” to its extreme: if there is no prior
structure to exploit, no algorithm gains in the average sense.
Third, the non-repeating query condition is used in the proof for “x1, . . . , xt distinct,
hence the constraints can be fixed independently”.
If repeated queries were allowed,
repeating an input supplies no new information and is essentially equivalent to a shorter
non-repeating algorithm plus some redundant queries; statistics such as the “multiset of
observed values” would have to be treated accordingly. This paper uses only the non-
repeating version, because it is the form that can be checked exactly line by line.
22

6.3
Relation to MDL
View MDL as an algorithm family that “selects a hypothesis by description length”:
given data D and hypothesis class H, choose h minimising L(h) −log P(D|h). Theorem
5 says this is the maximum a posteriori choice under the prior p(h) ∝2−L(h). Theorem 7
says: if the hypothesis class H itself is taken as unknown and the data as query responses,
then under the uniform average on H all selection algorithms have the same average
performance. Together they give the exact position of MDL in the “average–falsifiability”
direction: its advantage comes from the structure of the prior and the hypothesis class
(sparse, compressible), not from any magic of the phrase “minimum description” that
surpasses the average.
6.4
The average-side boundary table
We go through the following list one by one: proposition, condition, conclusion. The-
orem 7: uniform prior on Ω, non-repeating queries, f uniform; the observation sequence
is uniform on Y t. Corollary 6.1: same hypotheses; any two algorithms have the same
expectation. Proposition 6.2: randomisation allowed; the same (still uniform after con-
ditioning). Theorem 6: finite model class; the minimax regret is exactly log2 CM.
Four items.
The fourth item says: of the two average-side theorems (Theorems 6
and 7), one is “worst case for a single sample space” and the other “average case for the
function space”; the directions are opposite yet both support the same conclusion: cost
and prior cannot be eliminated.
7
The falsification structure:
formalisation of three groups of
conditions
7.1
Three groups of falsifiable conditions
The conclusions of Sections 3–6 are compressed into three groups of conditions that
can be decided. Each group consists of “a proposition that may be claimed” and “the
object needed to refute it”.
Condition (a) (uniform selector): the claim is “there exists an MDL selector that is
uniform over all finite hypothesis classes and halts on every input”. By Corollary 4.3
this claim fails: any such selector would yield a calculator for K.
Refuting it needs
no empirical data—it is excluded by the constructive contradiction of Theorem 3. Its
falsifiable side lies in the opposite direction: if someone claims to have implemented such
a selector, we only need to give a test record showing that on some x its output length
differs from K(x) (by Theorem 3 some input must make it fail, but this does not give an
explicit input).
Condition (b) (prior consistency): the claim is “the MDL score and the posterior
ranking agree for all priors and all data sets”. By Theorem 5(iii) this claim holds only
when the prior is normalised as p(h) = 2−L(h)/Z; without normalisation a counterexample
23

can be constructed.
Proposition 7.1 (Counterexample of an unnormalised prior). Take H = {h1, h2},
L(h1) = L(h2) = 1 (Kraft sum = 1/2+1/2 = 1). Take the prior p(h1) = 0.9, p(h2) = 0.1
(it is not the normalisation of L: if p = 2−L/Z then Z = 2−1+2−1 = 1, so one should have
p = (1/2, 1/2)). Take a data set D with P(D|h1) = 0.2, P(D|h2) = 0.9. Then: MDL:
S(h1) = 1 −log2 0.2 = 1 + 2.322 = 3.322, S(h2) = 1 −log2 0.9 = 1 + 0.152 = 1.152; the
minimum is h2. Posterior: p(h1)P(D|h1) = 0.9×0.2 = 0.18, p(h2)P(D|h2) = 0.1×0.9 =
0.09; the maximum is h1. The two choices are opposite. Hence “agreement for all priors”
fails, and the equivalence condition must be written into the normalised form of the prior.
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 7.1
(three groups of falsifiable conditions). How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
Condition (c) (uniformity over all target classes): the claim is “there exists a selection
algorithm that is no worse than any other algorithm for all target functions f ∈Ω”.
By Corollary 6.1, under the uniform prior on Ωand non-repeating queries, any two
algorithms have the same expectation for any observation statistic; hence this claim
contradicts Theorem 7. Note that it is not an assertion about a single point f: for any
fixed f there can always be an algorithm tailored to f; the contradiction appears only in
the uniform average.
7.2
The falsification structure table
Table 7.1: The falsification structure: number, claimed proposition, object needed for
refutation, nature of the decision.
no.
claimed proposition
object needed for refutation
nature of the decision
a1
a total shortest-description D exists
a length check at some x
refuted by theorem
(contradiction)
a2
one selector works for all classes
as above, reducing to a1
refuted by theorem
b1
MDL = MAP for all priors
unnormalised prior plus data
concrete counterexample by
computation
b2
MDL score equals posterior score
a per-h score comparison
Proposition 5.1: bound ≤1 bit
c1
some algorithm is average-optimal
expected statistics under uniform
prior
refuted by Theorem 7
Five rows. The fifth row says: each “object needed for refutation” in the five rows is
independent data or proof that a third party can check against the table; claims that
cannot supply these objects remain in the untested state.
24

7.3
Sample P/S/U three-valued classification
Table 7.2: Three-valued classification samples: item, class, input domain and predicate,
decision and cost.
item
class
input domain and predicate
decision and cost
Kraft test
P
finite {li}, predicate P 2−li ≤1
linear scan, O(n)
length bound
P
finite (pi, li), predicate ¯L ≥H
O(n) arithmetic, tolerance needed
NML constant
P
finite X, M, CM = P
x maxθ Pθ(x)
O(|X||M|)
Chaitin
constant
S
theory code T, candidate c
enumerate proofs to bound L, check by
hand
no selector
U
reduces to Theorem 3: D would compute K
reduction to Theorem 3
Five rows. The fifth row says: the first three rows are class P (executable predicate and
counterexample input); the fourth is S (the decision is stuck on confirming the constructed
constant and the proof enumeration bound); the fifth is U (not an open problem but a
proved negative, the reduction giving the refutation construction). Items marked “not
run” in the table record only a statement, never “passed”.
7.4
Formal verdict on the “generative order candidate”
Taking MDL as a candidate for the generative order “from question to structure”, its
status is fixed by the following three sentences.
First sentence: given a hypothesis class and a prior (given by normalising the length
prefix code), minimum description selection and maximum a posteriori selection are the
same thing (Theorem 5), and its cost is bracketed by the coding bound (Theorem 2),
while the worst-case regret is given exactly by NML (Theorem 6). This is the entire valid
range of MDL as a local bookkeeping method.
Second sentence: globally, it cannot be executed by a total halting procedure uniform
over all structure spaces (Theorem 3, Corollary 4.3), a sound arithmetic theory cannot
prove its length lower bounds beyond some constant (Theorem 4), and under the uniform
average it is not superior to any algorithm (Theorem 7). These are the three hard reasons
why it cannot serve as a global criterion of generative order.
Third sentence: therefore its “falsification structure” is calibratable: every claim gen-
eralised to the global level corresponds to a row in Table 7.1 and has an independent
refutation object. Any generalisation beyond the local range is not “possibly false” but is
explicitly refuted by theorem.
8
Conclusion
This paper examined minimum description length as a candidate for the generative
order and obtained four groups of conclusions on coding, uncomputability, priors and the
average.
Coding side: the code-length families of prefix codes are characterised exactly by the
25

Kraft inequality (Theorem 1), and the expected code length is bracketed by the entropy
(Theorem 2).
These two give the “dimension” of MDL: description length is not an
arbitrary notation but a countable resource constrained by the 2−l budget.
Uncomputability side: K is uncomputable (Theorem 3), no shortest-description selec-
tor exists (Corollary 4.3), and a sound r.e. arithmetic theory proves lower bounds on K
only below a constant ceiling (Theorem 4). These three exclude the idea of “uniformly
finding the shortest description” from the executable procedures.
Probability side: the equivalence of MDL and MAP is conditional on Kraft normali-
sation (Theorem 5), any prior is at most one bit away from a length family (Proposition
5.1), and the minimax regret of NML is exactly log2 CM (Theorem 6). These three locate
the “minimum description principle” precisely as a Bayesian choice with a prior, not a
prior-free universal law.
Average side: under non-repeating queries and a uniform prior all algorithms have the
same observation distribution (Theorem 7, Corollary 6.1, Proposition 6.2). This writes
“no free lunch” in finite exact form and states that it does not deny the advantage that
local structure can bring.
We go through the following list one by one: question, answer, theorem. What con-
strains the shortest description: the Kraft sum and the two-sided entropy bound; Theo-
rems 1, 2. Can the shortest description be computed uniformly: no; Theorem 3, Corollary
4.3. How much of a lower bound can a formal system prove: a constant ceiling; Theorem
4. When does it equal MAP: under Kraft normalisation; Theorem 5, Proposition 5.1.
What is the worst-case cost: log2 CM (NML); Theorem 6. Can the average be better:
no; Theorem 7.
Six items. The sixth item says: the six rows give the correspondence between the
six groups of conclusions and the seven theorems; each is accompanied by a falsification
reading stating the object needed to deny it.
The recomputation files, the readings ledger and the hashes of this paper are collected
in Appendix S: each row of Table S.1 corresponds to a numbered statement above, and
Table 8.4 gives the first twelve hexadecimal digits of the SHA256 of the two files. Asser-
tions that do not enter the table are outside the scope of recomputation and do not rest
on its results.
Ledger and consistency check
The ledger is ordered by appearance: first the chapters of the main text, then the num-
bered statements in the appendices; the label takes only three values: proved, measured,
programme. The number of rows of Table 8.1 equals the number of numbered theorems,
propositions, lemmas, corollaries, settings, observations, rules and readings in the main
text and appendices; any entry present in the ledger but absent in the text, or present in
the text but absent in the ledger, is a defect.
26

Table 8.1: Ledger (main-text items): number, statement, label, section, reading.
no.
statement
label
section
reading
P2.1
incomparable strings: Kraft sum ≤1
[proved]
coding
assumptions; not global
L2.2
shorter than n: Kraft sum 2n −1
[proved]
coding
assumptions; not global
L2.3
some string has K(x) ≥n for each n
[proved]
coding
existence; not construction
T2.6
H = {e : Te halts on e} undecidable
[proved]
comput.
negative; not false
P2.7
diagonal: no total extension
[proved]
comput.
negative; not false
P2.8
H r.e., undecidable; Hc not r.e.
[proved]
comput.
negative; not false
T1
Kraft–McMillan and its converse
[proved]
Kraft
existence; not construction
L3.1
at least one free position at step i
[proved]
Kraft
assumptions; not global
C3.2
countable Kraft sum: a prefix code exists
[proved]
Kraft
existence; not construction
T2
¯L ≥H; some code has ¯L < H + 1
[proved]
length
assumptions; not global
L4.1
K(M(w)) ≤|w| + d for a constant d
[proved]
Kolmog.
existence; not construction
L4.2
K(x) ≤|x| + e for a constant e
[proved]
Kolmog.
direction; not equality
T3
no total halting machine computes K
[proved]
uncomp.
negative; not false
C4.3
no total selector outputs a shortest program
[proved]
uncomp.
negative; not false
T4
sound T: K(s) > m only for m ≤c
[proved]
Chaitin
existence; not construction
P4.4
Ks computable, non-increasing, tends to K
[proved]
suppl.
one-way; not equivalence
P4.5
{(x, n) : K(x) < n} r.e., undecidable
[proved]
suppl.
negative; not false
T5
scores differ by log Z
[proved]
MDL
assumptions; not global
P5.1
L = ⌈−log p⌉: min S < min T + 1
[proved]
MDL
existence; not construction
T6
R minimised at Q∗: value log2 CM
[proved]
NML
existence; not construction
Table 8.2: Ledger (continuation): number, statement, label, section, reading.
no.
statement
label
section
reading
P5.2
constant between 1 and class size
[proved]
NML
assumptions; not global
L5.4
joint code of two prefix codes is prefix-free
[proved]
Kraft
assumptions; not global
T8
joint Kraft sum at most 1
[proved]
Kraft
assumptions; not global
C5.5
normalised product; redundancy ≤2 bits
[proved]
Kraft
assumptions; not global
P5.6
length within 1 of −log Q∗(x)
[proved]
Kraft
existence; not construction
T7
non-repeating t-query: MN−t preimages
[proved]
NFL
assumptions; not global
C6.1
any two algorithms: equal expectations
[proved]
NFL
assumptions; not global
P6.2
randomisation does not help expectation
[proved]
NFL
assumptions; not global
P7.1
L = (1, 1), prior (0.9, 0.1): MDL picks model 2
[proved]
example
assumptions; not global
P L.2
threshold class: ⌈log2(N + 1)⌉exact
[proved]
Appendix L
existence; not construction
Table 8.3: Consistency check: check item, method, pass criterion, result.
check
item
method
pass criterion
result
terms
full-text search of proper names
one meaning at first use or symbol list
pass
labels
extract the end label
exactly one label family each
pass
reading
compare statement with next line
one preserves/misreads row each
pass
ledger
compare counts with Table 8.1
two counts agree
pass
citations
extract references to items
each reference finds its item
pass
wording
search unlabelled statements
zero hits
pass
Table 8.4: Recomputation files: file, content, first twelve digits of SHA256.
file
content
first twelve digits of SHA256
recheck-QQD.py
recomputation script of this paper
59B5589A022F
readings-QQD.csv
readings ledger of this paper
5A1924EA5ACA
27

Tables 8.1 and 8.2 together have 30 rows: proved 30, measured 0, programme 0. The
six items of Table 8.3 were checked one by one on the final file, and the result column
records only pass or fail, not a degree. The two files of Table 8.4 are submitted with the
paper, are implemented with the standard library only, and pass if and only if the last
line of the script outputs ALL PASS.
Falsification and correction record
This record has one entry per line, arranged in three fields: the original idea, the way
it was falsified, and where the asset went. Only ideas actually overturned or narrowed
are registered; established conclusions do not appear here.
The code-length readings take the ceiling Shannon length ⌈−log2 p⌉; for p
=
(0.5, 0.25, 0.125, 0.125) the Kraft sum is exactly 1 and ¯L = H = 1.75, the equality case
does not violate ¯L < H + 1 (the strict bound is attained on distributions such as p2 that
are not powers of two).
The readings only check the Kraft sum and the entropy–code-length two-sided bound;
they do not involve the numerical computation of NML constants; the NML part is carried
by the proof of Theorem 6.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] Kraft, L. G. (1949). A device for quantizing, grouping, and coding amplitude-
modulated pulses. M.S. thesis, Massachusetts Institute of Technology.
[2] Shannon, C. E. (1948). A mathematical theory of communication. Bell System Tech-
nical Journal, 27, 379–423, 623–656.
[3] McMillan, B. (1956). Two inequalities implied by unique decipherability. IEEE
Transactions on Information Theory, 2(4), 115–116.
28

[4] Cover, T. M., & Thomas, J. A. (2006). Elements of Information Theory (2nd ed.).
Hoboken: Wiley.
[5] Kolmogorov, A. N. (1965). Three approaches to the quantitative definition of infor-
mation. Problems of Information Transmission, 1(1), 1–7.
[6] Chaitin, G. J. (1974). Information-theoretic limitations of formal systems. Journal
of the ACM, 21(3), 403–424.
[7] Li, M., & Vitányi, P. (2008). An Introduction to Kolmogorov Complexity and Its
Applications (3rd ed.). New York: Springer.
[8] Rissanen, J. (1978). Modeling by shortest data description. Automatica, 14(5), 465–
471.
[9] Solomonoff, R. J. (1964). A formal theory of inductive inference. Information and
Control, 7, 1–22, 224–254.
[10] Shtarkov, Y. M. (1987). Universal sequential coding of single messages. Problems of
Information Transmission, 23(3), 175–186.
[11] Wolpert, D. H., & Macready, W. G. (1997). No free lunch theorems for optimization.
IEEE Transactions on Evolutionary Computation, 1(1), 67–82.
[12] Barron, A. R., Rissanen, J., & Yu, B. (1998). The minimum description length
principle in coding and modeling. IEEE Transactions on Information Theory, 44(6),
2743–2760.
[13] Turing, A. M. (1936). On computable numbers, with an application to the Entschei-
dungsproblem. Proceedings of the London Mathematical Society, s2-42(1), 230–265.
[14] C. Zhou and Z. Zhou, Generative Boundary A – Overlap Energy of Covering Codes,
the Defect Staircase and the Rate-Distortion Boundary – Exact Lower Bounds and
Classification Readings at Fixed Block Length, Zenodo, 2026. https://doi.org/10.
5281/zenodo.25510197
[15] C. Zhou and Z. Zhou, Generative Boundary B – The Minimal Undecidable Kernel
of Boolean Constraint Languages – Six-Property Killer Sets, the Classification of
Coverings and the Four-Constraint Bound, Zenodo, 2026. https://doi.org/10.
5281/zenodo.25510558
[16] C. Zhou and Z. Zhou, Generative Boundary C – Second-Order Recursive Types of
Finite Labelled Linear Orders – Finite Automata, the Classification of Singleton
Types and the Threshold for Pure Order, Zenodo, 2026. https://doi.org/10.5281/
zenodo.25511015
[17] C. Zhou and Z. Zhou, Generative Boundary D – Subextremal Gap Theorems for
Linear Extensions of Finite Posets and Symmetric Ideal Chains, Zenodo, 2026.
https://doi.org/10.5281/zenodo.25511984
29

[18] C. Zhou and Z. Zhou, Generative Boundary E – Constraint Deficit and Minimal
Description – The Formal Limits of Generative Order, Zenodo, 2026. https://doi.
org/10.5281/zenodo.25512573
[19] C. Zhou and Z. Zhou, Generative Boundary F – Functorial Bookkeeping of Tool Sig-
natures and Conditional Stratification, Zenodo, 2026. https://doi.org/10.5281/
zenodo.25547583
[20] C. Zhou and Z. Zhou, Generative Boundary G – The Applicability Boundary of For-
mal Tools – Covering, Isomorphism Invariance and Model-Theoretic Limits, Zenodo,
2026. https://doi.org/10.5281/zenodo.25547941
A
Basic inequalities and information quantities
A.1 Logarithmic inequality: for t > 0, ln t ≤t −1, with equality iff t = 1. Proof:
f(t) = t −1 −ln t, f ′(t) = 1 −1/t; f ′ is negative for t < 1 and positive for t > 1, so t = 1
is the global minimum and f(1) = 0.
A.2 Non-negativity of entropy: H(p) = P p(x) log2(1/p(x)) ≥0. Proof: each term
has p(x) ≥0 and log2(1/p(x)) ≥0 when p(x) ≤1.
A.3 Chain rule for joint entropy:
H(X, Y )
=
H(X) + H(Y |X).
Proof:
P p(x, y) log(1/p(x, y)) = P p(x, y) log(1/p(x))+P p(x, y) log(p(x)/p(x, y)), and the sec-
ond sum reduces to P p(x)H(Y |X = x) = H(Y |X).
A.4 Data processing inequality (statement): if X →Y →Z is a Markov chain, then
I(X; Z) ≤I(X; Y ). The case used in this paper: the Gibbs inequality of Theorem 2(i)
is its special case (Z degenerates to a constant). The proof is not expanded.
B
Complete construction of the Kraft converse
B.1 Finite family: let l1 ≤· · · ≤ln with P 2−li ≤1. Algorithm: set S0 = ∅(the
set of used codewords). For i = 1, . . . , n: among the strings of length li in lexicographic
order, take the first string ci that does not have any codeword of Si−1 as a prefix, and set
Si = Si−1 ∪{ci}.
B.2 Correctness:
(existence) the number of available positions at step i is 2li −
P
j<i 2li−lj = 2li(1 −P
j<i 2−lj) ≥2li · 2−li = 1, so at least one string is available.
(prefix-freeness) the new codeword ci does not have an old codeword as a prefix (by the
selection rule); nor does an old codeword cj (|cj| = lj ≤li) appear as a prefix of ci: if it
did, the length relation would force |cj| = li and ci = cj (but then ci would equal a used
codeword and be excluded by “not having any old codeword as a prefix”), a contradiction.
(length) |ci| = li. The induction is complete.
30

B.3 Example: length family (1, 2, 3, 3): P = 1/2 + 1/4 + 1/8 + 1/8 = 1. Allocation:
c1 = 0 (length 1); c2: the first length-2 string not having 0 as a prefix = 10; c3: the first
length-3 string not having 0, 10 as prefixes = 110; c4 = 111. This gives {0, 10, 110, 111},
prefix-free and complete. Check: Kraft sum = 1/2 + 1/4 + 1/8 + 1/8 = 1.
B.4 Example: length family (1, 3, 3, 3): P = 1/2 + 3/8 = 7/8 ≤1. Allocation: c1 = 0;
c2 = 100; c3 = 101; c4 = 110. Prefix-free; 111 unused (the Kraft sum < 1 reflects the
remaining room).
C
Basic properties and invariance of K
C.1 Invariance theorem (statement): for two universal Turing machines U, U′ there is a
constant c such that |KU(x)−KU′(x)| ≤c for every string x. Proof: by Lemma 4.1 (taking
M to be the machine implementing U ′), for a shortest U ′-program p′ of x (U ′(p′) = x), U
has a program q of length ≤|p′| + c outputting x; hence KU(x) ≤KU′(x) + c; the reverse
direction is the same. So the difference is bounded by c.
C.2 Upper bound: K(x) ≤|x| + e (Lemma 4.2). The lower bound is unbounded:
∀n ∃x K(x) ≥n (Lemma 2.3).
C.3 Compression and counting incompressible strings: call x incompressible (relative
to threshold n) if K(x) ≥|x|. There are 2n strings of length exactly n, of which at most
2n −1 can be described by programs of length < n; hence at least one string of length n
is incompressible; in fact at most 2n −1 strings are described by programs of length < n.
Hence “most strings are incompressible, but incompressibility is undecidable” (combined
with Theorem 3: deciding K(x) ≥|x| would give an approximate decision of K, and
exact decision of K(x) ≥|x| already negates the conclusion of Theorem 3, hence it is
undecidable).
C.4 Conditional complexity: the definition of K(x|y); the chain inequality K(x, y) ≤
K(x) + K(y|x) + O(1) (statement). Not used in this paper, listed for reference.
D
The constant and the program bookkeeping of Chaitin’s the-
orem
D.1 Description of the Turing machine Q. The input of Q is bin(c). It enumerates the
proofs of T in order of proof length, and within the same length in lexicographic order.
The enumeration is effective: since the theorem set of T is recursively enumerable, there
is an effective procedure generating a diagonal listing of all proofs; checking “whether the
conclusion is a sentence K(s) > m” is a syntactic check (parsing s as a binary string and
m as a decimal/binary string), decidable.
D.2 Halting and output. Under the contrary assumption, for every c there is a T-proof
concluding “K(s) > m” with m > c. The enumeration stops when the length bound
reaches that proof; it outputs that s (denote it by sc), and then T ⊢K(sc) > mc with
31

mc > c.
D.3 Soundness gives truth in the standard model: every theorem of T is true in N,
so K(sc) > mc is true in the standard model (K defined relative to the fixed U). With
mc > c this gives K(sc) > c.
D.4 Length bookkeeping: by Lemma 4.1, Q is a fixed Turing machine, so there is a
constant d′ with K(Q(w)) ≤|w| + d′ for every input w. Take w = bin(c), |bin(c)| =
⌈log2(c + 1)⌉≤log2 c + 1. Hence
c < K(sc) ≤⌈log2(c + 1)⌉+ d′.
D.5 Contradiction threshold: take c = 2d′+2. Then the right side is ≤(d′ + 3) + d′ =
2d′ + 3; the left side is 4 · 2d′. For d′ ≥0, 4 · 2d′ > 2d′ + 3 (d′ = 0: 4 > 3; the induction
step is obvious), a contradiction. Hence the contrary assumption fails and the constant
c of Theorem 4 exists.
D.6 Remark: Theorem 4 asserts only “there exists a constant c”, not its numerical value;
the threshold in D.5 depends only on d′, not on c itself, and is an auxiliary constant in the
proof by contradiction. Any claim to “compute c explicitly” must give explicit encodings
of the proof enumeration of T and the compiler of U, and compute d′ step by step; this
is checkable external work.
E
Worked computation of the NML example
E.1 Two-model class for n tosses: X = {H, T}n, models Pfair(x) = 2−n, PallH(x) = 1 if
x = Hn and 0 otherwise. Then ˆP(x) = max(Pfair, PallH): for x = Hn, ˆP = max(2−n, 1) =
1; for the other x, ˆP = 2−n. Hence
CM = 1 + (2n −1) · 2−n = 2 −2−n.
For n = 1, 2, 3, 4, 5 the values of CM and log2 CM are: n = 1: 1.5, 0.585; n = 2: 1.75,
0.807; n = 3: 1.875, 0.907; n = 4: 1.9375, 0.954; n = 5: 1.96875, 0.977.
Five lines. The fifth line says: log2 CM increases monotonically to 1 as n grows: the
worst-case cost ceiling between the two candidates “always positive” and “fair coin” in the
model class is one bit, and the larger n the closer it approaches this ceiling.
E.2 NML distribution: Q∗(Hn) = 1/CM, Q∗(x) = 2−n/CM (x̸ = Hn). Check normal-
isation: Q∗(Hn) + (2n −1) · 2−n/CM = [1 + (2n −1)2−n]/CM = 1. Check regret: for
x = Hn, ˆP/Q∗= CM; for the other x, ˆP/Q∗= 2−n/(2−n/CM) = CM. The pointwise
regret is exactly log2 CM, in agreement with Theorem 6.
E.3 Relation to MDL: if the two models have description lengths L(Pfair) = 1,
L(PallH) = 1 (Kraft sum 1/2 + 1/2 = 1), then the prior is p = (1/2, 1/2); for data
D = x, the MDL score is S = 1 −log2 P(D|h) and the NML score is −log2 Q∗=
−log2 ˆP + log2 CM; the two differ by log2 CM (a consistency check with Theorems 5 and
6).
32

F
Step-by-step expansion of the NFL count (t = 2)
F.1 Let N = 3, X = {a, b, c}, Y = {0, 1}, M = 2; Ωhas 23 = 8 functions. Let
algorithm A query a first, then query b if f(a) = 0 and c if f(a) = 1. t = 2.
F.2 Count sequence by sequence. For a sequence (y1, y2) ∈{0, 1}2: by the rule of A,
x1 = a; x2 = b (if y1 = 0) or c (if y1 = 1). Hence
Ω(y1, y2) = {f : f(a) = y1, f(x2(y1)) = y2},
two constrained points and one free point, giving size 23−2 = 2.
Column-by-column
check of the eight functions:
(f(a), f(b), f(c)) equal to (0, 0, 0), (0, 0, 1) give (0, 0);
(0, 1, 0), (0, 1, 1) give (0, 1); (1, 0, 0), (1, 0, 1) give (1, 0); (1, 1, 0), (1, 1, 1) give (1, 1). Each
sequence has exactly 2 functions, equal to MN−t = 21 = 2.
F.3 Comparison with another algorithm A′: A′ queries a first, then queries b regardless
of y1. Its sequence (y1, y2) corresponds to Ω′ = {f : f(a) = y1, f(b) = y2}, of the same
size 2; each sequence is likewise uniform. The two have the same observation statistics
(for example the distribution of y1 + y2): both are the sum of two independent uniform
bits.
F.4 General induction: for arbitrary t, fixed ¯y, the decision rule of A defines x1, . . . , xt
inductively (pairwise distinct), t constrained points and N −t free points, and Ω(¯y) has
size M N−t; the two inclusions are as in the proof of Theorem 7. Hence Theorem 7 holds
for all t ≤N.
G
Item-by-item check of the falsification conditions
We go through the following list one by one: condition, check step one, check step
two, decision. a1: confirm that D halts on every input; compare |D(x)| with K(x) for
some x (external enumeration or upper bound needed); theorem refuted. b1: confirm
whether p = 2−L/Z; if not, take a Proposition 7.1-type numerical example; a concrete
counterexample. c1: confirm the uniform prior and non-repeating queries; compute the
average of the observation statistic; theorem refuted.
Three items.
The third item says: the order of checking is fixed as “first confirm
the hypotheses of the theorem, then compute item by item on data or examples, and
only then decide”; skipping the hypotheses and deciding directly leads to misjudgement
(for example taking the advantage of some algorithm under a non-uniform prior as a
counterexample to Theorem 7).
H
Self-check questions and answers
Question 1: in Theorem 2(ii), is the upper bound the strict “< H + 1” or “≤H +
1”? Answer: l∗(x) < −log2 p(x) + 1 for each x (strictly less after taking the ceiling);
33

multiplying termwise by p(x) and summing gives ¯L < H +1; equality cannot be attained
(if some x had l∗= −log p and the rest agreed, then ¯L = H).
Question 2: does the proof of Theorem 3 use that M(x) halts on every x? Answer:
yes; M is a total halting Turing machine “outputting K(x)”, which is precisely the object
assumed for contradiction. If only partial computability were assumed, then K would be
a partially computable function—the true situation is exactly that no calculator halts on
all x.
Question 3: why is soundness rather than consistency required in Theorem 4? Answer:
the proof uses “T ⊢K(sc) > mc implies K(sc) > mc true in the standard model”; this
requires soundness. A consistent but unsound T could prove false lower bounds on K,
and then the constant ceiling would fail (it could “prove” arbitrarily large false lower
bounds).
Question 4: does Z ≤1 always hold in Theorem 5? Answer: as long as L comes
from a prefix code (or satisfies the Kraft condition), Z = P 2−L(h) ≤1; without Kraft,
Z can exceed 1, and then log2 Z > 0; the constant term of Theorem 5(i) still holds, and
p = 2−L/Z is still a distribution (after normalisation), so (ii) also holds—Z ≤1 is not
needed to define p. This paper takes the Z ≤1 regime to delimit the initial state.
Question 5: what does “statistic” include in Theorem 7? Answer: any measurable
function of the observed response sequence (y1, . . . , yt) only; for example mean, maximum,
minimum, histogram, threshold counts.
Not included are quantities that depend on
unqueried points f(x) (x /∈{x1, . . . , xt}), unless that point is added to the queries.
Question 6: what does CM →2 in Appendix E show? Answer: it shows that the
minimax cost ceiling of the “fair coin plus always positive” two-model class is one bit;
this is the quantitative version of “choosing between models costs at most a constant”,
independent of n, and is a positive value of the framework.
34

I
Summary table of assertions
Table I.1: Summary table of assertions: number, assertion, status, basis.
no.
assertion
status
basis
Thm. 1
Kraft–McMillan and its converse
proved
Section 3.1
Lemma 3.1
budget lower bound ≥1
proved
Section 3.1
Cor. 3.2
countable case
proved (limit)
Section 3.1
Thm. 2
¯L ≥H and ¯L < H + 1 attainable
proved
Section 3.2
Thm. 3
K uncomputable
proved
Section 4.2
Cor. 4.3
no shortest-description selector
proved
Section 4.2
Thm. 4
Chaitin constant ceiling
proved
Section 4.3, App. D
Thm. 5
MDL = MAP (Kraft normalisation)
proved
Section 5.2
Prop. 5.1
any prior differs by ≤1 bit
proved
Section 5.2
Thm. 6
NML minimax regret
proved
Section 5.3
Prop. 5.2
CM computable, 1 ≤CM ≤|M|
proved
Section 5.4
Thm. 7
non-repeating NFL
proved
Section 6.1, App. F
Cor. 6.1
two algorithms have equal expectations
proved
Section 6.1
Prop. 6.2
randomisation does not help
proved
Section 6.1
Prop. 7.1
unnormalised counterexample
proved (numeric)
Section 7.1
Fifteen rows. The fifteenth row says: all theorems, propositions, lemmas and corollaries
are given a proof or a numerical example; the standard results cited (Gibbs’ ln t ≤t −1,
proved above; the universality of Lemma 4.1) have their basis explained in the text.
J
Numbering and reading index
We go through the following list one by one: section, content, corresponding theorems.
1: introduction: four questions and three disciplines; —. 2: cylinder measure, counting,
coding and length correspondence; Lemmas 2.2, 2.3. 3: Kraft inequality, expected code
length, falsification reading on the coding side; Theorems 1, 2. 4: K uncomputable,
Chaitin ceiling, no selector; Theorems 3, 4. 5: MDL = MAP, arbitrary prior approxima-
tion, NML regret; Theorems 5, 6. 6: finite form of NFL and randomisation; Theorem
7, Corollary 6.1. 7: three groups of falsification conditions, P/S/U classification, formal
verdict; Proposition 7.1. 8: conclusion table; —.
Eight items. The eighth item says: the order of the whole paper is first to fix the coding
and measure tools (Section 2), then to advance along the four boundaries of coding (3),
uncomputability (4), priors (5) and the average (6), with Section 7 assembling them into
the falsification condition table and Section 8 closing.
We go through the following list one by one: term, English, source. Prefix-free code:
prefix-free code; Kraft 1949, McMillan 1956. Kraft inequality: Kraft inequality; Kraft
1949. Kolmogorov complexity: Kolmogorov complexity; Kolmogorov 1965. Chaitin in-
completeness: Chaitin’s incompleteness theorem; Chaitin 1974. Minimum description
length: minimum description length; Rissanen 1978. Normalised maximum likelihood:
normalized maximum likelihood; Shtarkov 1987. No free lunch: no free lunch theorem;
Wolpert & Macready 1997.
35

Seven items. The seventh item says: the terminology’s Chinese–English correspon-
dence and sources; the self-contained proofs in the text are independent of these sources,
which serve only for comparison and verification.
K
Worked example of a two-part code
K.1 Let H = {h1, h2}, model code c1(h1) = “0”, c1(h2) = “1”, L(h1) = L(h2) = 1.
For each h, the data space is D = {H, T} (one outcome), and the conditional code c(h)
2
takes H 7→“0” (length 1), T 7→“10” (length 2). The conditional Kraft sum for each h is
2−1 + 2−2 = 3/4 ≤1.
K.2 Joint code-length table:
Table K.1: Joint code lengths and weights of the two-part code: h, D, L(h), L(D|h),
L(h) + L(D|h), 2−(L(h)+L(D|h)).
h
D
L(h)
L(D|h)
L(h) + L(D|h)
2−(L(h)+L(D|h))
h1
H
1
1
2
1/4
h1
T
1
2
3
1/8
h2
H
1
1
2
1/4
h2
T
1
2
3
1/8
Four rows. The fourth row says: the sum over the four cells is 1/4 + 1/8 + 1/4 +
1/8 = 3/4 ≤1, in agreement with Theorem 8; the margin 1/4 corresponds to an unused
codeword (for example the sibling code “11” of T is unused).
K.3 Normalised joint distribution: Zjoint = 3/4, P(h, D) = 2−(L(h)+L(D|h))/(3/4). Hence
P(h1) = (1/4 + 1/8)/(3/4) = (3/8)/(3/4) = 1/2, P(h2) = 1/2; P(H|h) = (1/4)/(3/8) =
2/3, P(T|h) = (1/8)/(3/8) = 1/3. Check: P(h, D) = P(h)P(D|h) holds cell by cell (for
example P(h1, H) = 1/2 × 2/3 = 1/3 = (1/4)/(3/4)).
K.4 Agreement with the MDL score: S(h) = L(h) −log2 P(D|h).
For D = H:
S(h1) = 1 −log2(2/3) = 1.585, S(h2) = 1.585, a tie at the minimum. For D = T:
S(h) = 1 −log2(1/3) = 2.585, a tie. If the two conditional distributions differed (for
example c(h1)
2
takes H: length 1, T: length 2; c(h2)
2
takes H: length 2, T: length 1), the
score order would change with the data, in agreement with Theorem 5.
L
Advantage under a structured prior: the threshold function
class
Theorem 7 (NFL) and Corollary 6.1 concern the uniform average. If the prior con-
centrates on a structured class, differences between algorithms can open up again. The
following self-contained small theorem makes both statements precise at once: “structure
can be exploited” and “uniform average does not deny local advantage”.
36

Definition L.1 (Threshold class). Let X = {1, . . . , N} (N ≥1), Y = {0, 1}.
The
threshold function class is FN = {fk : k ∈{0, 1, . . . , N}}, where fk(x) = 1 if x ≤k and
fk(x) = 0 if x > k. Take the uniform prior on FN (the N + 1 functions equally likely).
A query chooses x ∈X and asks fk(x), answer one bit. The goal is to determine k.
Proposition L.2 (Binary search and its worst-case lower bound). (i) There is an algo-
rithm that determines k with ⌈log2(N+1)⌉queries in the worst case; (ii) any deterministic
algorithm needs at least ⌈log2(N + 1)⌉queries in the worst case.
[proved]
What the label preserves. the existence of the object under the stated hypotheses; exis-
tence itself carries neither constructibility nor uniqueness. How it is misread. reading it
as explicitly constructible, computable, or unique.
Proof. (i) Binary search: let the candidate interval be {lo, lo+1, . . . , hi} (initially lo = 0,
hi = N, N + 1 possible values). Query m = ⌊(lo + hi)/2⌋; if the answer is 1 (fk(m) =
1 ⇐⇒k ≥m) then k ∈{m, . . . , hi}, otherwise k ∈{lo, . . . , m −1}. Each round halves
the number of candidates (rounded down), and after ⌈log2(N + 1)⌉rounds the count
drops to 1 and k is determined. Check: if the candidate count is r = hi −lo + 1, the
two branches after the query have sizes ≤⌈r/2⌉and ⌊r/2⌋, so after t rounds the count is
≤⌈r/2t⌉; taking 2t ≥N + 1 gives 1.
(ii) A deterministic algorithm is equivalent to a binary decision tree of depth ≤t: each
leaf corresponds to an output k; if it must be correct within t queries in the worst case,
the N +1 different k must reach different leaves (otherwise one leaf gives the same output
for two different k, and at least one is wrong). A binary tree of depth t has at most 2t
leaves, so 2t ≥N + 1 and t ≥⌈log2(N + 1)⌉.
L.3 Comparison with NFL. Under the uniform prior on FN: NFL (Theorem 7) is about
the uniform prior on the whole space Ω= {0, 1}X, where |Ω| = 2N and the threshold
functions occupy only N + 1 points, a set of prior measure zero—so the uniform average
of Theorem 7 does not “see” the threshold structure. Conclusion: saying “no algorithm
dominates on average” and saying “under this structured prior binary search beats linear
scan” do not conflict; the former requires the prior to be uniform on Ω, the latter replaces
the prior by FN. L.2 also gives the information-theoretic lower bound, showing that
binary search is optimal on this class (in the worst-case sense).
We go through the following list one by one: object, uniform prior on all functions
on Ω, uniform prior on FN (threshold class). Advantage: none, no (Corollary 6.1: all
algorithms have the same expectation); yes, yes (binary search, ⌈log2(N + 1)⌉queries).
Worst case: the same, averages equal; information-theoretic lower bound ⌈log2(N + 1)⌉,
attained by binary search.
Reason: the prior has no structure to exploit; the prior
concentrates on monotone structure.
Three items.
The third item says: a structured prior brings an exploitable order
structure; the advantage of MDL is of the same kind—it comes from the structure of the
hypothesis class and the prior, not from the wording “shortest”.
37

M
Numerical check table
M.1 Entropy and π-code expected length for the binary distribution p = (p, 1 −p) (l∗
taken as ⌈−log2 pi⌉).
Table M.1: Numerical check of Theorem 2: p, H(p) in bits, l∗(1), l∗(2), ¯L = P pil∗
i , check of
H ≤¯L < H + 1.
p
H(p) (bits)
l∗(1), l∗(2)
¯L = P pil∗
i
check H ≤¯L < H + 1
0.5
1.000
1, 1
1.000
1 ≤1 < 2
0.8
0.722
1, 3
1.400
0.722 ≤1.400 < 1.722
0.9
0.469
1, 4
1.300
0.469 ≤1.300 < 1.469
0.99
0.081
1, 7
1.060
0.081 ≤1.060 < 1.081
Four rows. The fourth row says: the four numerical cases satisfy the two-sided bound
of Theorem 2 row by row; as p →1, H →0 while ¯L →1, the difference approaches 1,
reflecting that the ceiling loss can approach one bit in the worst case (the strictness of
the upper bound ¯L < H + 1).
M.2 NML values (same source as Appendix E): for n = 1, . . . , 5 the values CM = 2−2−n
and log2 CM are as in Appendix E; a supplementary check at n = 6: CM = 2 −1/64 =
1.984375, log2 CM ≈0.9885.
M.3 Comparison of constants in Theorems 3/4 (illustration): take d = 10 (one possible
value of the constant of Lemma 4.1); the contradiction threshold n of Theorem 3 may first
be taken as n = 214 = 16384: the right side log2 n+d+1 ≈14.0+10+1 = 25 < 16384 = n,
so the contradiction holds. For Theorem 4 take d′ = 10: c = 213 = 8192: the right side
log2 c + d′ + 1 ≈13.0 + 10 + 1 = 24 < 8192 = c. The numbers serve only to check the
direction of the inequality and do not assert anything about the true constants.
N
Supplementary self-check and continuation of the assertion
table
Table N.1: Supplementary assertion table (continuation of Table I.1): number, assertion,
status, basis.
no.
assertion
status
basis
Thm. 2.6
halting problem undecidable
proved
Section 2.4
Prop. 2.7
diagonal has no total computable
extension
proved
Section 2.4
Prop. 2.8
H r.e.; its complement not r.e.
proved
Section 2.4
Lemma 5.4
joint code prefix-free
proved
Section 5.7
Thm. 8
joint Kraft bound
proved
Section 5.7
Cor. 5.5
normalised two-part factorisation
proved
Section 5.7
Prop. 5.6
code-length realisation of NML
proved
Section 5.7
Prop. L.2
binary search; threshold lower bound
proved
App. L
Eight rows. The eighth row says: this table continues Table I.1 of Appendix I, collect-
ing the items of Section 2.4, Section 5.7 and Appendix L.
38

Question 7: in Proposition 2.7 the value of h is taken as “0” when U(e, e) outputs
the empty string; why does this convention suffice to avoid the boundary case? Answer:
flipping the first bit of the output (taking the convention for the empty string) makes
h(e) always differ from the output of U(e, e), whether or not the output is empty or all
ones; the contradiction required by consistency falls directly on these characters and is
unrelated to length bookkeeping.
Question 8: in Theorem 8, what if some Dh is empty? Answer: the empty set con-
tributes nothing to the sum, Zjoint is still positive (since H is non-empty and L is finite
everywhere), and the conclusion is unchanged.
Question 9: why is binary search in Appendix L also meaningful with respect to the
“uniform prior”? Answer: the uniform prior of Theorem 7 is on Ω(all functions), where the
threshold class occupies measure zero; after the prior is changed to FN, both average and
worst-case performance can be improved with the help of structure. The two statements
belong to different prior layers and do not conflict.
We go through the following list one by one: supplementary term, English, source.
Halting problem: halting problem; Turing 1936. Universal Turing machine: universal
Turing machine; Turing 1936. Two-part code: two-part code; Rissanen 1978, Barron et
al. 1998. Decision-tree lower bound: decision-tree lower bound; Cover & Thomas 2006.
Four items. The fourth item says: sources of the supplementary terminology; “Turing
1936” refers to On computable numbers, with an application to the Entscheidungsproblem
(Proceedings of the London Mathematical Society, s2-42, 230–265).
O
Four notions of optimality and the position of MDL
O.1 The word “minimum” in “minimum description length” corresponds to at least
four mutually distinct mathematical statements. Listing them separately avoids using
the meaning of one as evidence for another.
Table O.1: Four notions of optimality: number, notion, precise statement, condition,
corresponding item.
no.
notion of optimality
precise statement
condition
item
O1
posterior optimal
maximise prior times likelihood
Kraft prior, finite class
Thm. 5
O2
worst-case regret
minimax regret = log2 CM
finite class, P > 0
Thm. 6
O3
pointwise length
mean length ≥H, within 1 bit
prefix code, finite law
Thm. 2
O4
average uniform
all algorithms: equal mean
uniform prior, non-repeating
Thm. 7
Four rows. The fourth row says: of the four rows only O1 is “optimal for a specific
data set”, O2 is “optimal in the worst case”, O3 is “optimal in the code-length sense”, O4
is “no algorithm can dominate in this average sense”—MDL has a corresponding theorem
on each of the four, but no one of them can replace the other three.
O.2 Three typical forms of misuse.
First, taking O1 (optimal for D given a prior) as “universally optimal without a prior”—
Theorems 5, 5.1 and 7 all show that this requires prior normalisation or an average
39

condition and cannot be obtained for free.
Second, taking O2 (worst-regret upper bound log CM) as “the hypothesis chosen by the
MDL score is necessarily optimal”—O2 talks about the worst regret of the distribution
Q∗, not a guarantee for an arbitrary choice; if the model class is infinite, CM may diverge
and O2 does not apply.
Third, taking O3 (¯L < H + 1) as “every individual datum has a description of length
≤H + 1”—the bound is on the expectation; an individual datum’s code length can be
far larger than H + 1 (for example the very low-probability symbols of the π-code, where
l∗= ⌈−log p⌉can be large).
O.3 Relation to the falsification structure.
The four notions each hit a wall when
extrapolated: O1 hits prior normalisation (the counterexample of Proposition 7.1); O2
hits divergence on infinite model classes; O3 hits pointwise data and large deviations
(individual code lengths are unbounded); O4 hits the replacement of the uniform prior’s
uniformity by a structured prior (Appendix L). Hence once the sentence “MDL is optimal”
is split into four sentences, the condition of validity and the failure boundary of each are
writable and checkable.
P
Review checklist for generative-order candidates
P.1 Review checklist (tick item by item for any scheme claiming to “use MDL as a
criterion of generative order”).
Table P.1: Review checklist: number, check item, pass standard, handling of failure.
no.
check item
pass standard
handling of failure
1
prior normalisation
Z = P 2−L computable,
p = 2−L/Z
find counterexample, or accept 1-bit band
2
class size
finite/countable, CM finite for
O2
do not cite Thm. 6; use Thm. 5
3
length computability
L(h) computable for all h
mark not computable; theoretical bound only
4
uniform selector
selector halts on every input?
claim refuted; no uniform selection
5
average claim
non-repeating queries on Ω?
structured prior: use Appendix L
6
evidence label
each number labelled P/S/U
unrun items may not be called passed
Six rows. The sixth row says: the six check items correspond to all the boundaries
of Sections 3–7; if any item fails, the corresponding claim of the scheme returns to the
“untested” state until the condition is supplied or the claim is restated.
P.2 Signature format of the review (for the record).
We go through the following list one by one: field, content to fill in, example. Scheme
number: a unique scheme identifier; S-2026-001. Review date: the day of the review; the
local date on the day of review. Passed items: numbers in the checklist; 1,2,3,5. Failed
items: numbers in the checklist and the reason; 4: claims a uniform selector. Evidence
class: P/S/U label; P2 item O3 has been run (numerical table see Appendix M).
Five items. The fifth item says: the signature records separately “what is clarified,
what is not clarified, what is only stated and not run”, so that the review itself becomes
40

a traceable record.
P.3 Final verdict. Combining Section 7 and this section: taking minimum description
length as a candidate for the generative order, the independently testable part is the six
theorems on the coding and probability sides; the parts that cannot be pushed through
are the uniform selector, a global average advantage, and regret bounds for infinite model
classes; any claim beyond the testable part can be decided by matching it row by row
against the table of Section 7 and the checklist of this section.
Q
Numerical table and inductive check of query complexity for
the threshold class
Q.1 Numerical values for Proposition L.2: N from 1 to 8, candidate count N + 1,
worst-case query count ⌈log2(N + 1)⌉.
Table Q.1: Query complexity of the threshold class: N, candidate count N + 1, ⌈log2(N + 1)⌉,
worst-case binary search, worst-case linear scan.
N
candidate count
N + 1
⌈log2(N + 1)⌉
worst-case binary search
worst-case linear scan
1
2
1
1
1
2
3
2
2
2
3
4
2
2
3
4
5
3
3
4
5
6
3
3
5
6
7
3
3
6
7
8
3
3
7
8
9
4
4
8
Eight rows. The eighth row says: at N = 7, ⌈log2 8⌉= 3 while linear scan uses 7—
binary search grows only logarithmically in N, linear scan linearly in N; for large N the
former is far smaller than the latter.
Q.2 Round-by-round interval table of binary search (N = 6, candidates k ∈{0, . . . , 6},
7 in total). Round 1: interval [0, 6], candidate count 7, query m = 3; after answer “1”
(k ≥m): [3, 6] (4 candidates); after answer “0” (k < m): [0, 2] (3 candidates). Round 2:
interval [3, 6], candidate count 4, query m = 5; after “1”: [5, 6] (2 candidates); after “0”:
[3, 4] (2 candidates). Round 3: interval [5, 6] or [3, 4], candidate count 2, query m = 6 or
4; after either answer: a single point.
Three lines. The third line says: on the worst branch three rounds reduce the candidate
count to 1, so for N = 6 the worst-case query count is 3 = ⌈log2 7⌉; the other branch
[0, 2] takes m = 1 in the second round and is likewise settled within three rounds (7 →
3 →2 →1).
Q.3 Inductive formula: candidate count rt = ⌈rt−1/2⌉, r0 = N + 1; solving gives
rt = ⌈(N + 1)/2t⌉(for the induction on the ceiling recursion: ⌈⌈x/a⌉/b⌉= ⌈x/(ab)⌉
holds for positive integers x, a, b).
Hence rt = 1 if and only if 2t ≥N + 1, that is,
t = ⌈log2(N + 1)⌉.
41

R
Dependency graph of the whole paper and verification order
R.1 Dependency graph (text version).
Cylinder measure and counting lemmas of
Section 2 (2.1, 2.2, 2.3) →Theorem 1 (Kraft) →Theorem 2 (entropy bound) and Lemma
5.4/Theorem 8 (joint Kraft); halting problem and diagonalisation of Section 2.4 (2.6,
2.7) →Theorem 3 →Corollary 4.3 and Propositions 4.4/4.5; Lemma 4.1 (universality
constant) →Theorems 3, 4; Theorem 1 →Theorem 5 (normalised p = 2−L/Z); Theorem
2(ii) →the redundancy bounds of Propositions 5.1, 5.6 and Corollary 5.5; Theorem
6 is independent of Theorem 5 (it depends only on the definition of M); Theorem 7
is independent of all the rest (it uses only finite counting); Proposition 7.1 uses only
Theorem 5 and arithmetic; Appendix L uses only decision-tree counting.
R.2 Verification order (from fewest to most dependencies):
Table R.1: Verification order: order, item, dependencies, method.
order
item
dependencies
method
1
Lemmas 2.2, 2.3
none
arithmetic
2
Theorem 1
2.1
line by line
3
Theorem 2
Theorem 1, ln t ≤t −1
line by line
4
Theorem 7
counting
line by line, App. F
5
Theorem 3
2.5, 2.6, Lemma 4.1
line by line
6
Theorem 4
as Theorem 3, Lemma 4.1, proofs
line by line, App. D
7
Thm. 5, Prop. 5.1
Theorem 1
line by line
8
Theorem 6
sum contradiction
line by line
9
Thm. 8, Cor. 5.5
Theorem 1, Lemma 5.4
line by line
10
Proposition 7.1
Theorem 5 plus arithmetic
numerical example
Ten rows. The tenth row says: the verification order first takes items with no or few
dependencies (rows 1–4), then items with deeper dependency chains; the “line by line”
checks of rows 5–6 rest on the computation model already fixed in Section 2.
R.3 Two properties of the dependency graph. First, Theorems 6 and 7 are mutually
independent and do not depend on representability or universal machines, so even if
the proofs of Theorems 3 and 4 were questioned, Theorems 6 and 7 (the core of the
probability and average sides) still hold. Second, Theorem 5 depends only on Theorem 1
(Kraft normalisation) and elementary algebra, so the equivalence “MDL = MAP” holds
unconditionally on any finite hypothesis class whose lengths satisfy Kraft—this is the
basis for locating MDL in Section 7 as a “local bookkeeping method”.
R.4 Data and recomputation note. All numerical examples in the paper (Appendices
E, M, K, Q) can be recomputed on the spot by elementary arithmetic: entropy by
H = −p log2 p−(1−p) log2(1−p); the NML constant by CM = 1+(2n −1)2−n; the MDL
counterexample by S = L −log2 P term by term. If a number in a table disagrees with
the formula, the formula written in this paper prevails and the disagreement is recorded;
the paper introduces no numerical value requiring an external data set.
42

S
Recomputation files, readings and hashes
Three recomputable materials of this paper are submitted with it: the recomputation
script recheck-QQD.py, the readings ledger readings-QQD.csv, and the readings–theorem
correspondence of Table S.1. All three use only the standard library; the script passes
if and only if its last line outputs ALL PASS; each row of the readings ledger states the
theorem number it corresponds to, and readings without a corresponding theorem are
not entered.
Table S.1: Readings and their corresponding theorems: reading, value, corresponding theorem,
reading.
reading
value
corresponding
theorem
reading
kraft_p1_p2_p3
1.0000/0.6875/1.0000
Thm. 1
Kraft sums ≤1; p1, p3 complete
H_p2
1.8464
Thm. 2
entropy of p2 = (0.4, 0.3, 0.2, 0.1)
Lbar_p2
2.4000
Thm. 2
Shannon [2, 2, 3, 4]: H ≤¯L < H + 1
gap_p2
0.5536
Thm. 2
¯L −H = 2.4000 −1.8464 < 1 on p2
The hash values in Table 8.4 are the first twelve digits of SHA256; a single changed
character changes them, so they can be used to check whether the delivered files and
the recomputation files are the same version. The readings in Table S.1 are produced by
actually running the script, not filled in by hand; assertions not covered by the script do
not appear in this table.
43
