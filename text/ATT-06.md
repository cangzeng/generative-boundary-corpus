Generative Boundary F - Functorial Bookkeeping of
Tool Signatures and Conditional Stratification
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 23, 2026
Abstract
Putting “tools” from different sources and different levels into one ledger requires a
language that can record objects, the maps between objects, and the comparisons
between maps at the same time. This paper uses category theory to build the min-
imal framework of such a ledger and proves ten theorems that support it. Theorem
1 (functors preserve isomorphisms) shows that a functor maps isomorphisms to iso-
morphisms; Theorem 2 (the full-and-faithful reflection theorem) proves that a full
and faithful functor reflects invertibility from the target layer back to the source
layer and gives a bijection between the isomorphism sets. Theorem 3 (the poset
functor theorem) proves that functors between poset categories are exactly order-
preserving maps, and Theorem 4 (the natural transformation theorem) proves that
natural transformations between poset functors are exactly pointwise weak inequal-
ities and are unique. Theorem 5 (the antichain obstruction) proves that there is no
full and faithful functor from a poset category containing an antichain to the cate-
gory of a linear order, and Theorem 6 gives the necessary and sufficient condition: a
full and faithful embedding into a given linear order L exists if and only if P order-
embeds into L (hence P is itself a linear order). Theorem 7 (the Yoneda lemma)
gives the bijection between representable functors and values of objects; Theorem 8
(the Yoneda embedding is full and faithful) deduces from it that the Yoneda embed-
ding is a full and faithful functor. Theorem 9 (adjoints preserve joins and meets)
proves that a left adjoint preserves all joins and a right adjoint preserves all meets;
Theorem 10 (existence and uniqueness of adjoints) proves that on complete lattices
the preservation of joins is already enough to give a unique right adjoint, and gives
an explicit construction.
This paper reads the “tool signature” as a functor from a signature category to
a behaviour category and reads “conditional stratification” as a fibration: the func-
tion layer records how objects are organised by signatures, and the transformation
layer records the consistency between two bookkeeping schemes. The paper does
not claim that the functorial language can replace the concrete theorems of the in-
dividual fields; it claims only that the layers of a ledger have functions that cannot
replace one another, and that this division of labour is given theorem by theorem
by the ten results above.
1

Keywords: category; functor; natural transformation; Yoneda lemma; full and
faithful; Galois connection; conditional stratification
1
Introduction
1.1
What this text owes the reader
“Bookkeeping layer by layer” is a requirement that recurs in engineering, in auditing
and in formal research: objects must be recorded, the maps between objects must be
recorded, and the comparisons between maps must also be recorded.
But what the
relation between the three ledgers is, what can be preserved from one layer to another
and what cannot, is usually given only through diagrams and small examples, and what
is missing is a set of theorems that can be checked line by line. This paper pays that
debt: in the language of categories and functors, the function of the object layer, of the
morphism layer and of the natural transformation layer, together with their boundaries,
is pinned down in ten theorems that can be checked line by line.
Concretely, the paper answers four questions. First: what condition must a bookkeep-
ing map from one layer to another satisfy so that it does not record an invertible object as
a non-invertible one (Theorems 1 and 2). Second: when the object layer itself carries an
order structure, what do functors and natural transformations become, and is pointwise
verification possible (Theorems 3 and 4). Third: can an object be completely determined
by its relations to the other objects, and in what sense is this determination faithful
(Theorems 7 and 8). Fourth: when does a conversion between layers exist, by whom is
it uniquely determined, and what kind of structure cannot be faithfully embedded into
another layer (Theorems 5, 6, 9 and 10).
1.2
Three disciplines
First, every theorem that the paper claims to prove carries a proof complete enough
to be checked line by line; the Yoneda lemma and the Yoneda embedding are given
constructive proofs and not mere citations. Second, quoted background theorems (such
as the completeness theorem for general categories) are marked only where necessary and
are never presented as new results. Third, every abstract conclusion is followed by a
“bookkeeping reading” saying on which kind of record it takes effect and on which kind
of record it fails.
1.3
The list of results
Table 1.2 lists the ten theorems with their names, their one-line conclusions and the
instrument of their proofs. The introductory list of the ten theorems, numbered one to
2

ten in Chinese numerals in the source, is reproduced in Table 1.1; it is the quickest way
to see which layer each theorem serves.
Table 1.1: The ten theorems at a glance: theorem, content, and the layer of the ledger it serves.
theorem
content
bookkeeping layer
1 functor preserves
isomorphism
isomorphisms stay isomorphisms under any functor
morphism layer
2 full–faithful reflection
full and faithful reflects invertibility, bijects iso sets
morphism layer
3 poset functor
functors of posets are the order-preserving maps
object + morphism
layer
4 natural transformation
natural maps of poset functors are pointwise ≤, unique
transformation layer
5 antichain obstruction
an antichain has no full faithful map to a chain
boundary of
bookkeeping
6 embedding criterion
full faithful into a chain iff an order embedding
boundary of
bookkeeping
7 Yoneda lemma
natural maps into a representable are object values
objects by relations
8 Yoneda embedding
Hom(−, A) records the object fully and faithfully
meta-level record
9 adjoints preserve joins
left adjoint preserves ∨, right adjoint preserves ∧
conversion between
layers
10 adjoint existence,
uniqueness
join preservation gives a unique right adjoint
conversion between
layers
Ten rows. The tenth row says that the first four rows handle the legality of maps inside
a layer and between layers, rows five to eight handle the boundary of bookkeeping and
the meta-level record, and the last two rows handle the construction and the uniqueness
of conversions between layers.
Table 1.2: The ten proved theorems: number, name, summary of the conclusion and proof
instrument. The column of proof instruments uses only elementary set theory and the axioms
of a category.
no.
theorem
summary of conclusion
proof instrument
1
functor preserves
isomorphism
F(f) is an isomorphism with inverse F(f −1)
functor axioms
2
full–faithful reflection
the Hom bijection pulls inverses back; iso sets biject
Hom bijection
3
poset functor
functors are exactly the order-preserving maps
thin Hom sets
4
natural transformation
exists iff F(x) ≤G(x) pointwise; then unique
pointwise squares
5
antichain obstruction
no full faithful functor from an antichain to a chain
size of Hom sets
6
embedding criterion
full faithful into L iff P order-embeds into L
Thm. 5, embeddings
7
Yoneda lemma
Nat(Hom(A, −), F) ∼
= F(A)
inverse maps
8
Yoneda embedding
Y : C →[Cop, Set] is full and faithful
apply Thm. 7
9
adjoints preserve joins
f ⊣g: f preserves ∨, g preserves ∧
definition by bounds
10
adjoints: existence
join preservation gives unique g(y) = ∨{x : f(x) ≤y}
joins, upper bounds
Ten rows. The tenth row records that the column “proof instrument” uses only ele-
mentary set theory and the axioms of a category, with no extra assumption beyond these;
the formula of the tenth row is equation (5.2) of the text.
1.4
How the paper is organised
Section 2 fixes categories, functors, natural transformations and the poset category
P ∗, and ends with the reading of a tool signature as a functor. Section 3 proves the
four basic theorems of the functor layer together with their corollaries. Section 4 treats
3

the Yoneda lemma, the Yoneda embedding and their concrete form on posets. Section
5 treats adjoints and Galois connections, including the fibration that carries conditional
stratification. Section 6 assembles the division of labour of the three ledgers and a finite
verification list. Section 7 collects the boundary table of what is preserved, what is re-
flected and where each theorem fails. Section 8 concludes. The ledger of statements and
the consistency check follow the conclusion; the appendices give elementary consequences
of the category axioms, the separation of faithful, full, fully faithful and essentially sur-
jective, the explicit expansion of the Yoneda naturality square, the rounding adjoints,
the counting of functors between antichains and linear orders, a two-fibre example of
stratification, a glossary with ten self-check questions, functor categories and horizontal
composition, closure operators, kernel–image correspondences, functors between chains,
counting tables, five exercises, two natural transformations in Set, interfaces with later
papers, the symbol table and the register of assertions, and the recomputation files with
their hashes.
2
Categories, functors and poset categories
2.1
Basic definitions
A category C consists of three things: a class of objects Ob(C) (the paper works only
with locally small categories, in which every Hom set is a set); for each pair of objects
A, B a set of morphisms HomC(A, B); and for each pair of morphisms f ∈Hom(A, B),
g ∈Hom(B, C) a composite g ◦f ∈Hom(A, C). The three satisfy two axioms: the unit
law, that for each object A there is idA ∈Hom(A, A) with f ◦idA = f and idB ◦f = f
for all f ∈Hom(A, B); and associativity, that h ◦(g ◦f) = (h ◦g) ◦f whenever the
composites are defined.
A morphism f : A →B is called an isomorphism if there is g: B →A with g ◦f = idA
and f ◦g = idB. Then g is uniquely determined by f: if g and g′ are both inverses then
g = g ◦idB = g ◦(f ◦g′) = (g ◦f)◦g′ = idA ◦g′ = g′. Write A ∼= B for isomorphic objects.
A functor F : C →D consists of a map on objects A 7→F(A) and a map on morphisms
f 7→F(f), satisfying F(idA) = idF(A) and F(g ◦f) = F(g) ◦F(f). If the Hom sets of C
and D are all sets, F is called full and faithful if for every pair of objects A, B the map
HomC(A, B) →HomD(F(A), F(B)), f 7→F(f), is a bijection. F is called faithful if this
map is injective and full if it is surjective (note that “full” refers to surjectivity on the
Hom layer, not on the object layer; surjectivity on objects is called essential surjectivity).
A natural transformation η: F ⇒G between two functors F, G: C →D with the
same source and the same target is a family of morphisms ηA : F(A) →G(A) indexed by
A ∈Ob(C), satisfying naturality: for every f : A →B one has G(f) ◦ηA = ηB ◦F(f). If
every ηA is an isomorphism, η is called a natural isomorphism and one writes F ∼= G.
4

2.2
A poset is a category
Let (P, ≤) be a poset. Form the category P ∗: the class of objects is P; for x, y ∈P, if
x ≤y then HomP ∗(x, y) has exactly one element (written ιx,y), and otherwise it is empty.
Composition is given by transitivity, ιy,z ◦ιx,y = ιx,z; the identity is given by reflexivity,
idx = ιx,x; associativity and the unit law hold automatically because of uniqueness. This
is the exact meaning of “a poset is a category”.
Similarly, if (P, ≤) is a preorder (reflexive and transitive, not necessarily antisymmet-
ric), the same construction gives a category, isomorphic to the quotient of the preorder
by the equivalence x ∼= y; the paper uses only posets, so x ∼= y if and only if x = y, that
is, a poset category has no redundant objects up to isomorphism.
One simple fact: in a poset category every Hom set has at most one element. This
“thin” property is the source of the automatic naturality in Theorems 3 and 4 below.
2.3
Common examples
Table 2.1 lists the categories used repeatedly.
Table 2.1: Four categories. The fourth row is an abstract symbol: an argument that uses only
the category axioms is written in Cled, and a concrete check takes one of the first three.
category
objects
morphisms
remark
Set
sets
functions
background category
FinSet
finite sets
functions
base category of finite bookkeeping
P ∗
elements of a poset
a unique arrow when
x ≤y
order structure as a category
Cled
ledger objects
bookkeeping morphisms
abstract locally small category, made concrete on
demand
Four rows. The fourth row records that the first three are the concrete categories used
repeatedly in the text and the fourth is an abstract symbol: whenever an argument uses
only the category axioms it is written in Cled, and a concrete check takes one of the first
three.
2.4
Tool signatures as functors: the bookkeeping reading
Let S be a signature category: objects are tool types, morphisms are legal calls between
types. Let B be a behaviour category: objects are behaviour classes, morphisms are
simulation or preservation relations between behaviours. A “tool” translates calls of the
signature layer into processes of the behaviour layer; if it preserves units and composition
it is a functor T : S →B. This is the exact meaning of “tool signature as functor”: the
signature layer records how a tool may be called, the behaviour layer records what it does
once called, and the functor conditions T(id) = id, T(g ◦f) = T(g) ◦T(f) say that the
empty call does nothing and that calling f and then g equals the composite call.
This reading has three immediate consequences, given by the three theorems of Section
3: isomorphic signatures remain isomorphic in the behaviour layer (Theorem 1); if the
translation from signatures to behaviour is injective and surjective on Hom sets, then
invertibility in the behaviour layer necessarily comes from invertibility in the signature
5

layer (Theorem 2); if both layers are poset structures, a bookkeeping functor is an order-
preserving map (Theorem 3). Sections 4 and 5 push the framework further to “an object
is determined by its relations to the other objects” (Yoneda) and “a conversion between
layers is uniquely determined by an adjoint” (Galois connections).
3
Basic theorems of the functor layer
3.1
A functor preserves isomorphisms
Theorem 3.1 (Functors preserve isomorphisms). Let F : C →D be a functor and let
f : A →B be an isomorphism in C with inverse g: B →A. Then F(f): F(A) →F(B)
is an isomorphism in D with inverse F(g).
[proved]
What the label preserves. an isomorphism of structure: only isomorphism classes are
fixed, not particular maps or representatives. How it is misread. reading it as a layer-by-
layer isomorphism, a natural isomorphism, or an isomorphism that can be written down
explicitly.
Proof. By preservation of composition,
F(f)◦F(g) = F(f ◦g) = F(idB) = idF(B),
F(g)◦F(f) = F(g◦f) = F(idA) = idF(A).
By the definition of an isomorphism, F(g) is the inverse of F(f), hence F(f) is an
isomorphism.
Corollary 3.2. A functor F induces a map between isomorphism classes [A] 7→[F(A)];
and if F satisfies F(A) ∼= F(B) if and only if A ∼= B (for instance if F is full and
faithful), then this map is injective.
Proof. If A ∼= B then F(A) ∼= F(B) by Theorem 3.1, so the map is well defined. If F is
full and faithful and F(A) ∼= F(B), then by Theorem 3.3 below F reflects isomorphisms,
giving A ∼= B, so the map is injective.
Bookkeeping reading. If there is an invertible translation between two signatures A and B,
then after handing them to any functorial bookkeeping scheme, the two resulting books
of behaviour are still connected by an invertible translation. In other words, bookkeeping
does not record equivalent objects as inequivalent. This is a minimum requirement: a
bookkeeping map that fails it is not even a functor.
3.2
A full and faithful functor reflects isomorphisms
Theorem 3.1 says that isomorphisms are preserved. The reverse, that isomorphisms
are reflected, needs a condition: the functor must be a bijection on Hom sets. This is
Theorem 3.3.
6

Theorem 3.3 (Full-and-faithful reflection). Let F : C →D be full and faithful and let
f : A →B be a morphism of C. If F(f) is an isomorphism of D, then f is an isomorphism
of C.
[proved]
What the label preserves. an isomorphism of structure: only isomorphism classes are
fixed, not particular maps or representatives. How it is misread. reading it as a layer-by-
layer isomorphism, a natural isomorphism, or an isomorphism that can be written down
explicitly.
Proof. Let u: F(B) →F(A) be the inverse of F(f), so u ◦F(f) = idF(A) and F(f) ◦u =
idF(B). Since F is full on Hom sets there is h ∈HomC(B, A) with F(h) = u.
First, F(f ◦h) = F(f) ◦F(h) = F(f) ◦u = idF(B) = F(idB). Since F is injective on
Hom(B, B) (full and faithful includes faithful), f◦h = idB. Next, F(h◦f) = F(h)◦F(f) =
u ◦F(f) = idF(A) = F(idA), and by injectivity again h ◦f = idA. Hence h is the inverse
of f and f is an isomorphism.
Corollary 3.4. If F is full and faithful then for all A, B the functor F gives a bijection
between the sets of isomorphisms,
{f ∈Hom(A, B) : f an isomorphism} ∼= {u ∈Hom(F(A), F(B)) : u an isomorphism}.
Proof. Theorem 3.1 gives the map; its inverse is given by the proof of Theorem 3.3 (take
for each isomorphism u its unique preimage h and show that h is an isomorphism). The
two composites are the identity because the Hom layer is a bijection.
Corollary 3.5. A full and faithful functor F is faithful, and the structure of every object
in its image is uniquely determined up to isomorphism by the original object: if F(A) ∼=
F(B) then A ∼= B.
Proof. If v: F(A) →F(B) is an isomorphism, then v = F(f) for a unique f : A →B
(fullness); by Theorem 3.3 f is an isomorphism.
Bookkeeping reading. Full and faithful means that the behaviour layer can read out the
information of the signature layer completely. Under such bookkeeping, what is invertible
in the behaviour book is exactly what is invertible in the signature book, no more and no
less. This explains why “tool signature as functor” should be made full and faithful: only
full and faithfulness guarantees that bookkeeping neither distorts (reflection) nor loses
information (Hom bijection). If F is only faithful (Hom injective but not surjective),
the behaviour layer may have symmetries the signature layer lacks; if F is only full, two
different signatures may be recorded as the same behaviour, and Corollary 3.5 fails.
3.3
Functors between poset categories are exactly order-preserving maps
Theorem 3.6 (Poset functor theorem). Let (P, ≤P) and (Q, ≤Q) be posets. Then func-
tors F : P ∗→Q∗correspond one-to-one with order-preserving maps F : P →Q (that is,
x ≤P y implies F(x) ≤Q F(y)).
7

[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 3.3
(functors between poset categories are order-preserving maps). How it is misread. reading
it as an unconditional conclusion after dropping the hypotheses.
Proof. First let F : P ∗→Q∗be a functor.
On objects it is a map F : P →Q.
If
x ≤P y then HomP ∗(x, y) is nonempty and contains the unique arrow ι; the functor
gives F(ι) ∈HomQ∗(F(x), F(y)), hence F(x) ≤Q F(y) by the definition of Q∗; so F is
order-preserving.
Conversely, let F : P →Q be order-preserving. Define the object layer to be F itself;
for each x ≤P y define F(ιx,y) = ιF(x),F(y). Check the functor axioms: the unit law,
F(ιx,x) = ιF(x),F(x) = idF(x); composition, for x ≤P y ≤P z, F(ιy,z ◦ιx,y) = F(ιx,z) =
ιF(x),F(z), while F(ιy,z) ◦F(ιx,y) = ιF(y),F(z) ◦ιF(x),F(y) = ιF(x),F(z), equal. The two assign-
ments are mutually inverse: starting from a functor, taking the object layer and returning
gives the same object layer, and the value on each arrow is uniquely determined because
the Hom set has at most one element; starting from an order-preserving map and taking
the object layer back gives the map itself.
Corollary 3.7. A functor F : P ∗→Q∗is full and faithful if and only if for all x, y ∈P,
x ≤P y if and only if F(x) ≤Q F(y), that is, F is an order embedding.
Proof. For each pair x, y, HomP ∗(x, y) and HomQ∗(F(x), F(y)) are each a singleton or
empty. The map between them is a bijection if and only if the two are nonempty simulta-
neously, and they are nonempty simultaneously exactly when x ≤P y and F(x) ≤Q F(y)
have the same truth value.
3.4
Natural transformations between poset functors
Theorem 3.8 (Natural transformation theorem). Let F, G: P ∗→Q∗be functors (that
is, order-preserving maps). A natural transformation η: F ⇒G exists if and only if
F(x) ≤Q G(x) for all x ∈P. When it exists, it is unique.
[proved]
What the label preserves. the two-way equivalence stated in the natural transformation
theorem: both directions hold on the given class, and dropping either direction leaves a
one-sided implication. How it is misread. using one direction as a sufficient condition on
its own.
Proof. Necessity: if η is a natural transformation, then at the object x it gives a morphism
ηx : F(x) →G(x), which requires HomQ∗(F(x), G(x)) nonempty, that is, F(x) ≤Q G(x).
Sufficiency: suppose F(x) ≤Q G(x) pointwise. For each x put ηx = ιF(x),G(x), the
unique arrow. Check naturality: for each morphism ιx,y : x →y (x ≤P y) one needs
G(ιx,y) ◦ηx = ηy ◦F(ιx,y). Both sides are elements of HomQ∗(F(x), G(y)), which has
at most one element, so the two sides are automatically equal. Hence η is a natural
transformation.
8

Uniqueness: the component of any natural transformation at an object x must belong
to HomQ∗(F(x), G(x)), a set with at most one element, so ηx is unique; uniqueness of all
components means uniqueness of η.
Corollary 3.9. Let F, G: P ∗→Q∗be functors with F ≤G pointwise. Then there is a
unique natural transformation η: F ⇒G, and η is a natural isomorphism if and only if
F = G.
Proof. Existence and uniqueness are Theorem 3.8.
That η is a natural isomorphism
requires every ηx to be an isomorphism; Q∗is a poset category, in which a morphism ιa,b
is an isomorphism if and only if a = b (an isomorphism requires a ≤b and b ≤a in Q∗).
Pointwise F(x) = G(x) for all x is exactly F = G.
This theorem turns the abstract object “natural transformation” in the poset case
into a pointwise inequality: comparing two bookkeeping schemes does not require check-
ing commutative diagrams, only comparing at each object. Conversely, the strength of
poset bookkeeping is exactly pointwise verifiability, and its weakness is that when two
schemes are comparable at some objects and incomparable at others, no uniform natural
transformation exists and one can only record pointwise.
3.5
Antichain obstruction and the criterion for full and faithful embedding
Theorem 3.10 (Antichain obstruction). Let P be an antichain with at least two elements
(any two distinct elements are incomparable) and let L be a linear order (any two elements
are comparable). Then there is no full and faithful functor P ∗→L∗.
[proved]
What the label preserves. a negative conclusion: under the stated hypotheses the map
or the program does not exist; it is not an assertion about the existence of objects. How
it is misread. reading it as the statement being false, or as the object in question not
existing.
Proof. Take two distinct elements x, y of P. The antichain condition gives HomP ∗(x, y) =
∅and HomP ∗(y, x) = ∅. Let F : P ∗→L∗be a functor; since L is linear, F(x) and
F(y) are comparable, so at least one of HomL∗(F(x), F(y)) and HomL∗(F(y), F(x)) is
nonempty. Full and faithfulness requires HomP ∗(x, y) and HomL∗(F(x), F(y)) to have
the same cardinality, and likewise for the reverse pair; one side is 0 and the other 1, a
contradiction.
Theorem 3.11 (Criterion for full and faithful embedding). Let P be a poset and L a
linear order. A full and faithful functor P ∗→L∗exists if and only if there is an injective
map j : P →L that preserves and reflects order (that is, P order-embeds into L as a
suborder); in that case P is necessarily a linear order with |P| ≤|L|. Every such j gives
a full and faithful functor, and conversely every full and faithful functor is given by such
an order embedding. If P is not linearly ordered or no such order embedding exists, then
no functor P ∗→L∗is full and faithful.
9

[proved]
What the label preserves. the two-way equivalence stated in the criterion for full and
faithful embedding: both directions hold on the given class, and dropping either direction
leaves a one-sided implication. How it is misread.
using one direction as a sufficient
condition on its own.
Proof. Sufficiency: if there is an order embedding j : P →L, then by Corollary 3.7
(order embeddings correspond to full and faithful functors) j itself gives a full and faithful
functor; directly, HomP ∗(x, y) is nonempty if and only if x ≤P y, if and only if j(x) ≤L
j(y), if and only if HomL∗(j(x), j(y)) is nonempty.
Necessity: let F : P ∗→L∗be full and faithful. For any x, y ∈P, full and faithfulness
gives that HomP ∗(x, y) is nonempty if and only if HomL∗(F(x), F(y)) is nonempty, that is,
x ≤P y if and only if F(x) ≤L F(y). Hence F preserves and reflects order; if F(x) = F(y)
then mutual ≤L gives x ≤P y and y ≤P x, so x = y, and F is injective. Thus F is an
order embedding of P into L, P is a linear order and |P| ≤|L|.
Corollary 3.12. If Q is a linear order and F : P ∗→Q∗is a functor, then F is full and
faithful if and only if F is an order embedding; if P contains an antichain then no such
F exists.
Proof. Combine Corollary 3.7 with Theorem 3.11 directly.
At this point the basic logic of the functor layer is clear: functors preserve invertibility
(Theorem 1), full and faithfulness at the same time reflects it (Theorem 2); in the poset
case functors become order-preserving maps (Theorem 3) and natural transformations
become pointwise inequalities (Theorem 4); and the faithful recording of an incomparable
structure in a linear ledger is blocked completely by the two theorems of Section 3.5. The
next section changes direction: instead of asking what a structure becomes when mapped
over, it asks whether an object can be uniquely determined by its images at all other
objects.
4
The Yoneda lemma and the Yoneda embedding
4.1
Representable functors in two directions
Let C be a locally small category and A an object of C. Define Hom(A, −): C →Set:
an object B is sent to the set of morphisms Hom(A, B); a morphism g: B →C is
sent to the function Hom(A, g): Hom(A, B) →Hom(A, C), f 7→g ◦f. Functoriality
check: Hom(A, idB)(f) = idB ◦f = f; Hom(A, g ◦h)(f) = (g ◦h) ◦f = g ◦(h ◦f) =
Hom(A, g)(Hom(A, h)(f)). For every A the functor Hom(A, −) is covariant; it is called
the covariant representable functor of A.
Symmetrically define Hom(−, A): Cop →Set: an object B is sent to Hom(B, A);
a morphism gop : C →B of Cop (that is, g: B →C of C) is sent to the function
Hom(g, A): Hom(C, A) →Hom(B, A), f 7→f◦g. Functoriality follows from associativity.
10

Hom(−, A) is a functor from Cop to Set, called the contravariant representable functor
of A, also written hA.
The protagonist of this chapter is hA = Hom(−, A).
Its object-layer data are all
morphisms from each B into A; its morphism-layer data are precomposition on the other
side of the arrow. Saying that the object A is determined by its Hom sets at all objects
means that after replacing A by the whole functor hA, morphisms between A’s correspond
one-to-one with natural transformations between functors.
4.2
The Yoneda lemma
Theorem 4.1 (Yoneda lemma). Let C be a locally small category, A an object of C
and F : Cop →Set any functor. Then there is a bijection Nat(hA, F) ∼= F(A), given by
η 7→ηA(idA).
[proved]
What the label preserves. the existence of the stated object under the given hypothe-
ses; existence by itself does not include constructivity or uniqueness. How it is misread.
reading it as explicitly constructible, computable, or unique.
Proof. Three steps: define the maps in both directions and verify that they are mutually
inverse.
Step one (forward map). Let η: hA ⇒F be a natural transformation. At the object A,
hA(A) = Hom(A, A) and ηA is a function Hom(A, A) →F(A). Define Φ(η) = ηA(idA) ∈
F(A).
Step two (backward map).
Given a ∈F(A), construct a natural transformation
Ψ(a): hA ⇒F. For each object B, define (Ψ(a))B : hA(B) = HomC(B, A) →F(B)
by
(Ψ(a))B(f) = F(f op)(a),
f ∈HomC(B, A).
Here f : B →A is a morphism of C and also a morphism fop : A →B of Cop; F is a
functor Cop →Set, so F(f op): F(A) →F(B) and the definition makes sense.
First check naturality.
For any gop : C →B (that is, g: B →C in C) one
needs (Ψ(a))C ◦hA(gop) = F(gop) ◦(Ψ(a))B.
Take f
∈HomC(B, A).
The left
side is (Ψ(a))C(hA(gop)(f)) = (Ψ(a))C(f ◦g) = F((f ◦g)op)(a).
The right side is
F(gop)((Ψ(a))B(f)) = F(gop)(F(f op)(a)) = F(gop ◦f op)(a). In Cop one has (f ◦g)op =
gop ◦f op (g first and then f in C), so the two sides are equal and Ψ(a) is a natural
transformation.
Step three (mutual inverses). First Φ ◦Ψ: Φ(Ψ(a)) = (Ψ(a))A(idA) = F(idop
A )(a) =
idF(A)(a) = a.
Next Ψ ◦Φ: take any η: hA ⇒F; we show Ψ(Φ(η)) = η. For any object B and
any f ∈HomC(B, A), naturality of η for the morphism f op : A →B of Cop gives
ηB(hA(f op)(idA)) = F(f op)(ηA(idA)).
On the left hA(f op)(idA) = f ◦idA = f, so
ηB(f) = F(f op)(ηA(idA)) = (Ψ(ηA(idA)))B(f) = (Ψ(Φ(η)))B(f). The two sides agree
for all B and f, so η = Ψ(Φ(η)).
The two maps are mutually inverse and Φ is a bijection.
11

Using the statement of Theorem 4.1 at B = A gives the following frequently used
corollary.
Corollary
4.2.
For
any
objects
A, B
there
is
a
natural
bijection
Nat(hom(−, A), hom(−, B))
∼=
HomC(A, B).
Concretely, every natural transfor-
mation η: hA ⇒hB has the form ηX(f) = u ◦f, where u = ηA(idA) ∈Hom(A, B), and
u is uniquely determined by this formula.
Proof. Take F = hB = Hom(−, B) in Theorem 4.1: Nat(hA, hB) ∼= hB(A) = Hom(A, B).
From the construction, Φ(η) = ηA(idA) = u, and Ψ(u)X(f) = hB(f)(u) = u ◦f.
4.3
The Yoneda embedding is full and faithful
Definition 4.3 (Yoneda embedding). Define the functor Y : C →[Cop, Set] as follows.
On objects: Y (A) = hA = Hom(−, A). On morphisms: for u: A →B, Y (u): hA ⇒hB is
the natural transformation whose component at an object X is the function Hom(X, A) →
Hom(X, B), f 7→u ◦f.
First check that Y (u) is a natural transformation: for g: X′ →X (that is, X →X′ in
Cop) one has Y (u)X′(f ◦g) = u ◦(f ◦g) = (u ◦f) ◦g = hB(g)(Y (u)X(f)), so naturality
holds. Next check that Y is a functor: the components of Y (idA) are f 7→idA◦f = f, the
identity transformation; and Y (v ◦u)X(f) = (v ◦u)◦f = v ◦(u◦f) = (Y (v)◦Y (u))X(f).
So Y is a functor.
Theorem 4.4 (The Yoneda embedding is full and faithful). Y : C →[Cop, Set] is full
and faithful.
[proved]
What the label preserves. the branch that holds under the hypotheses of Section 4.3 (the
Yoneda embedding is full and faithful). How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. We must show that for all A, B ∈C the map u 7→Y (u) is a bijection from
HomC(A, B) to Nat(hA, hB). By Corollary 4.2, the map θ: Nat(hA, hB) →HomC(A, B),
η 7→ηA(idA), is a bijection whose inverse is Ψ: u 7→(X 7→(f 7→u ◦f)). For u ∈
Hom(A, B) the component of Y (u) is exactly Y (u)X(f) = u ◦f, so Y (u) = Ψ(u). Thus
u 7→Y (u) is exactly the inverse of the bijection θ, hence a bijection.
Corollary 4.5 (Isomorphism criterion). For A, B ∈C, A ∼= B if and only if hA ∼= hB
(that is, they are naturally isomorphic in [Cop, Set]).
[proved]
What the label preserves. the two-way equivalence stated in the isomorphism criterion:
both directions hold on the given class, and dropping either direction leaves a one-sided
implication. How it is misread. using one direction as a sufficient condition on its own.
Proof. If A ∼= B, take an isomorphism u; by Theorem 3.1 Y (u) is a natural isomorphism,
so hA ∼= hB. Conversely, if Y (u) is a natural isomorphism, then by Theorem 3.3 (full–
faithful reflection) u is an isomorphism.
12

4.4
The concrete form in poset categories
Apply Theorem 4.4 to a poset category P ∗; all the abstract content becomes elementary
set theory. For a ∈P, the functor ha : (P ∗)op →Set takes the value HomP ∗(x, a) at the
object x; by the thinness of poset categories this set is a singleton (when x ≤a) or empty.
Reading the singleton and the empty set as truth values, ha is the indicator function of
the principal down-set ↓a = {x : x ≤a}, and functoriality of ha says that x′ ≤x ≤a
implies x′ ≤a (a down-set is closed under going down).
Theorem 4.4 reads here as: a 7→↓a embeds P fully and faithfully into all down-sets
ordered by inclusion. Pointwise check: a ≤b if and only if ↓a ⊆↓b; injectivity follows
because a ∈↓a and a ∈↓b give a ≤b. Here “an object is determined by its relations to
all objects” becomes “an element is determined by its principal down-set”, which is the
most basic fact of order theory, and the Yoneda lemma is its generalisation to arbitrary
categories.
4.5
Bookkeeping reading: the meta-level cannot be fully expressed at the
object level
The Yoneda lemma and Theorem 4.4 give one boundary statement about “bookkeeping
layer by layer”. First, the information of an object A is equivalent to that of the whole
functor hA: from the object to the family of all Hom sets the information neither increases
nor decreases (Theorem 4.4, full and faithful). Second, hA itself is not an element of the
object layer: it is an object of the functor category [Cop, Set], one layer higher than
the objects. Hence “recording the object A completely by data of the object layer” and
“recording A completely by its Hom relations at all objects” are not the same thing:
the former is in general impossible (otherwise the Yoneda embedding would not need a
functor category), the latter is possible (Theorem 4.4).
In bookkeeping language: the entry of an object in the ledger cannot be written in
isolation at the object layer; it must carry its reference relations to all other entries, and
only when this whole table of references is written out is the information of the object
completely recorded. This is the exact meaning of “meta-level record”: hA is the meta-
level record of A; it is an object at the level of the functor category, not an object of C.
Mistaking a meta-level record for an ordinary entry of the object layer is to confuse the
two levels.
4.6
Two small examples
Example 1 (the category of sets).
Take C = Set and A a singleton ∗.
Then
Hom(∗, X) ∼= X, so h∗agrees with the identity functor (strictly, is isomorphic to the
forgetful functor). The Yoneda lemma reads here as Nat(Hom(∗, −), F) ∼= F(∗): natural
transformations from the singleton are classified exactly by the elements of F(∗), which
explains the common saying that an “element” is a morphism from the singleton.
Example 2 (a poset category). Take P the three-element chain 0 < 1 < 2. Compute
h1: h1(0) = Hom(0, 1) is a singleton, h1(1) is a singleton, h1(2) = ∅; that is, ↓1 = {0, 1}.
Similarly ↓0 = {0} and ↓2 = {0, 1, 2}. Theorem 4.4 asserts that a 7→↓a is full and
13

faithful: the three principal down-sets are pairwise distinct and their inclusions agree
with the original order (↓0 ⊂↓1 ⊂↓2). If P is the two-element antichain {a, b}, then the
principal down-sets ↓a = {a} and ↓b = {b} are incomparable, and their inclusion structure
is a diamond rather than a chain, consistent with Theorem 3.10 that an antichain cannot
be embedded fully and faithfully into a linear order.
5
Adjoints and Galois connections
5.1
Definition
Let P, Q be posets and f : P →Q, g: Q →P maps. We say that f and g form
an adjoint pair (equivalently, a Galois connection), written f ⊣g, if f and g are both
order-preserving and for all x ∈P and y ∈Q,
f(x) ≤y
⇐⇒
x ≤g(y).
(1)
f is called the left adjoint and g the right adjoint.
The reader may read (1) as “moving f from the left side of the inequality to the right
side replaces it by g”.
It gives two immediate consequences: taking y = f(x), from
f(x) ≤f(x) one gets x ≤g(f(x)) (the unit inequality, or closure property); taking
x = g(y), from g(y) ≤g(y) one gets f(g(y)) ≤y (the counit inequality). Both recur in
the proofs of Theorems 5.1 and 5.2.
source layer P
target layer Q
x
∨S
g(y)
y
f(x)
f(∨S)
y
f(g(y))
f(x) ≤y ⇐⇒x ≤g(y)
f
g
unit x ≤g(f(x)) and counit f(g(y)) ≤y; at S the join ∨S is sent to ∨f(S) (Thm. 5.1)
Figure 5.1: The adjunction square f ⊣g on two layers. Moving f across the inequality replaces
it by g; the unit and counit inequalities locate the two fixed-point sets Fix(g ◦f) and Fix(f ◦g)
used in Appendix J.
5.2
Adjoints preserve all joins and meets
Theorem 5.1 (Adjoints preserve joins). Let f ⊣g be an adjoint pair between posets.
If S ⊆P has a supremum ∨S, then f(S) has a supremum in Q and f(∨S) = ∨f(S).
14

Dually, if T ⊆Q has an infimum ∧T, then g(∧T) = ∧g(T).
[proved]
What the label preserves.
the branch that holds under the hypotheses of Section 5.2
(adjoints preserve all joins and meets). How it is misread. reading it as an unconditional
conclusion after dropping the hypotheses.
Proof. Only the join side is proved; the meet side is dual (reverse the inequalities and
replace suprema by infima).
First, ∨f(S) exists and equals f(∨S). Write a = ∨S. Since f is order-preserving,
s ≤a implies f(s) ≤f(a) for every s ∈S, so f(a) is an upper bound of f(S).
Conversely, let y ∈Q be any upper bound of f(S), that is, f(s) ≤y for all s ∈S. By
the adjunction (1), f(s) ≤y is equivalent to s ≤g(y). So g(y) is an upper bound of S,
and a = ∨S ≤g(y). By (1) again, a ≤g(y) is equivalent to f(a) ≤y.
Together: f(a) is an upper bound of f(S), and f(a) is below every upper bound y of
f(S). This is exactly the definition of f(a) being the least upper bound, so ∨f(S) exists
and equals f(a) = f(∨S).
Take S = ∅: Theorem 5.1 says that the left adjoint sends the least element of P (if
it exists) to the least element of Q, f(∨∅) = f(⊥P) = ∨∅= ⊥Q. Thus the left adjoint
preserves the empty join, that is, the bottom element; dually the right adjoint preserves
the empty meet, that is, the top element.
5.3
Constructing an adjoint from join preservation
Theorem 5.1 gives a necessary condition. Theorem 5.2 below says that on complete
lattices it is also sufficient, and that the right adjoint is uniquely determined by the left
adjoint.
Theorem 5.2 (Existence and uniqueness of adjoints). Let P, Q be complete lattices (every
subset has a supremum and an infimum) and let f : P →Q be order-preserving. Then
f is the left adjoint of some g: Q →P (that is, there is g with f ⊣g) if and only if f
preserves all joins, that is, f(∨S) = ∨f(S) for every S ⊆P. In that case g is uniquely
determined by
g(y) = ∨{x ∈P : f(x) ≤y},
(2)
and g is order-preserving.
[proved]
What the label preserves. the two-way equivalence stated in the theorem on existence
and uniqueness of adjoints: both directions hold on the given class, and dropping either
direction leaves a one-sided implication. How it is misread.
using one direction as a
sufficient condition on its own.
Proof. (Necessity) If f ⊣g, then f preserves all joins by Theorem 5.1.
15

(Sufficiency) Suppose f preserves all joins. First, (2) is well defined: for each y ∈Q the
set {x : f(x) ≤y} is nonempty (it contains ⊥P, since f(⊥P) = f(∨∅) = ∨∅= ⊥Q ≤y),
and since P is a complete lattice its supremum exists. Define g(y) as the right-hand side
of (2).
First g is order-preserving: if y ≤y′ then {x : f(x) ≤y} ⊆{x : f(x) ≤y′}, and taking
suprema gives g(y) ≤g(y′).
Next check (1). Let x ∈P and y ∈Q.
If f(x) ≤y, then x ∈{x′ : f(x′) ≤y}, so x ≤g(y).
Conversely, if x ≤g(y), then by order preservation of f, f(x) ≤f(g(y)). By the
definition of g and the assumption that f preserves joins,
f(g(y)) = f(∨{z : f(z) ≤y}) = ∨{f(z) : f(z) ≤y} ≤y,
where the last step uses that every f(z) is a lower bound of y. Hence f(x) ≤y.
The two directions together give (1), so f ⊣g.
Finally, uniqueness: if g′ is also a right adjoint of f, then for any y, g′(y) satisfies
f(g′(y)) ≤y by the counit inequality, so g′(y) ∈{x : f(x) ≤y} and g′(y) ≤g(y).
Conversely, for any x ∈{x : f(x) ≤y} the adjunction gives x ≤g′(y); taking the
supremum over all such x gives g(y) ≤g′(y). Hence g(y) = g′(y) for all y.
Corollary 5.3. Between complete lattices, left adjoints correspond one-to-one with order-
preserving maps that preserve all joins; right adjoints correspond one-to-one with order-
preserving maps that preserve all meets. In particular, if f ⊣g then g also preserves all
meets, which was already given by Theorem 5.1.
5.4
Two checks
Example 1 (the integers inside the reals). Let i: Z →R be the inclusion, ⌊·⌋: R →Z
the floor and ⌈·⌉: R →Z the ceiling. All three are order-preserving. Check the following
three adjunctions.
(i) i ⊣⌊·⌋: for n ∈Z and r ∈R, n = i(n) ≤r if and only if n ≤⌊r⌋. Indeed, if n ≤r
and n is an integer then n ≤⌊r⌋(as ⌊r⌋is the greatest integer ≤r); conversely ⌊r⌋≤r,
so n ≤⌊r⌋implies n ≤r.
(ii) ⌈·⌉⊣i: for r ∈R and n ∈Z, ⌈r⌉≤n if and only if r ≤n. Indeed r ≤n implies
⌈r⌉≤n (as n is an integer ≥r); conversely ⌈r⌉≥r, so ⌈r⌉≤n implies r ≤n.
(iii) ⌊·⌋is not a left adjoint of i (that is, ⌊·⌋⊣i fails): take r = 1.2, n = 1. Then
⌊1.2⌋= 1 ≤1 is true while r = 1.2 ≤1 is false, violating (1). This shows that both
directions of (1) must be checked.
Table 5.1: The adjunction directions between rounding and inclusion. Only one chain,
⌈·⌉⊣i ⊣⌊·⌋, holds; reversed directions fail at once, with the numerical counterexamples shown.
adjoint pair
left side
right side
holds
i ⊣⌊·⌋
n ≤r
n ≤⌊r⌋
yes
⌈·⌉⊣i
⌈r⌉≤n
r ≤n
yes
i ⊣⌈·⌉
n ≤r
n ≤⌈r⌉
no, r = 1.2, n = 2
⌊·⌋⊣i
⌊r⌋≤n
r ≤n
no, r = 1.2, n = 1
16

Four rows. The fourth row records that the adjunction directions between the rounding
maps and the inclusion form only the single chain ⌈·⌉⊣i ⊣⌊·⌋; reversing a direction makes
(1) fail at once, and the table gives the numerical counterexamples.
Example 2 (image and preimage on power sets). Let f : X →Y be a map of sets and
define the direct image f! : 2X →2Y , A 7→f(A), and the inverse image f ∗: 2Y →2X,
B 7→f −1(B). Under the inclusion order, f! ⊣f ∗: for A ⊆X and B ⊆Y , f(A) ⊆B
if and only if A ⊆f −1(B). This adjunction is an example of Theorem 5.2 (f! preserves
all unions, f ∗preserves all unions and intersections). It shows that “direct image and
preimage” is not an arbitrary pairing but a uniquely determined adjoint pair: given the
direct image, the right adjoint can only be the preimage.
5.5
Conditional stratification: fibrations and the total category
Finally, place “conditional stratification” in the same language. Let B be a base poset
(the index of conditions). For each b ∈B let (Pb, ≤b) be a poset (the ledger of layer b),
and for each pair b ≤b′ let a transition map rb≤b′ : Pb′ →Pb be given, subject to two
compatibility conditions:
rb≤b = idPb;
rb≤b′′ = rb≤b′ ◦rb′≤b′′
for b ≤b′ ≤b′′.
Together these say that b 7→Pb, b ≤b′ 7→rb≤b′ is a functor from Bop to Poset (the
category of posets with order-preserving maps). This is the category-theoretic form of
“conditional stratification”: layers vary with the condition, and the transition maps are
order-preserving and compatible.
Proposition 5.4 (Total category construction). Let (Pb, rb≤b′) be as above. On the set
E = {(b, x) : b ∈B, x ∈Pb} define the relation
(b, x) ≤E (b′, x′)
⇐⇒
b ≤B b′ and x ≤Pb rb≤b′(x′).
(3)
Then (E, ≤E) is a poset, the projection p: E →B, (b, x) 7→b, is order-preserving, and
every fibre p−1(b) is isomorphic to Pb. Moreover, for each b ≤b′ and each x′ ∈Pb′, the
element (b, rb≤b′(x′)) is the best consolidation of (b′, x′) into p−1(b): for every x ∈Pb,
(b, x) ≤E (b′, x′) if and only if x ≤Pb rb≤b′(x′).
[proved]
What the label preserves. the two-way equivalence stated in the total category construc-
tion: both directions hold on the given class, and dropping either direction leaves a
one-sided implication. How it is misread. using one direction as a sufficient condition on
its own.
Proof. First check that ≤E is a partial order. Reflexivity: (b, x) ≤(b, x) needs b ≤b and
x ≤rb≤b(x) = x, which holds. Antisymmetry: if (b, x) ≤(b′, x′) and (b′, x′) ≤(b, x), then
b ≤b′ and b′ ≤b give b = b′, and x ≤x′ and x′ ≤x give x = x′. Transitivity: suppose
(b, x) ≤(b′, x′) ≤(b′′, x′′). By (3), b ≤b′ ≤b′′ and x ≤rb≤b′(x′), x′ ≤rb′≤b′′(x′′). Since r
is order-preserving, rb≤b′(x′) ≤rb≤b′(rb′≤b′′(x′′)) = rb≤b′′(x′′) (composition compatibility),
and with x ≤rb≤b′(x′) this gives x ≤rb≤b′′(x′′), so (b, x) ≤(b′′, x′′).
17

The projection is order-preserving: by the definition (3), (b, x) ≤E (b′, x′) directly
gives b ≤B b′. Fibres: two elements (b, x), (b, x′) of p−1(b) are comparable if and only if
x ≤rb≤b(x′) = x′, so the fibre with the induced order is isomorphic to Pb.
Last sentence: for x ∈Pb, (b, x) ≤E (b′, x′) ⇔x ≤Pb rb≤b′(x′) is a verbatim unfolding
of (3) for b ≤b′. Taking x = rb≤b′(x′) gives (b, rb≤b′(x′)) ≤E (b′, x′), and every x with
(b, x) ≤E (b′, x′) is below rb≤b′(x′); hence this element collects faithfully in the fibre the
largest information visible at layer b.
Proposition 5.4 is the junction of conditional stratification and the functorial language:
compatibility (functoriality) of the transition maps exactly guarantees that the relation
defined by (3) is transitive, so that the total ledger is itself a poset; conversely, if the total
ledger is a poset, composition compatibility can also be read off from transitivity. This
unifies “stratify first, then reconcile” and “build the total ledger first, then cut fibres” in
one construction.
6
The division of labour among the layers and its verification
6.1
The table of functions of the layers
Put the theorems of the first five sections back into their layers; Table 6.1 results. Each
row gives what the layer records, what question the layer can answer, the corresponding
theorem, and the question the layer cannot answer.
Table 6.1: The five layers: what each records, what it can answer, its theorems, and what it
cannot answer. The last column is not a list of defects but the boundary between layers: a
conclusion holds only within its own layer.
layer
records
can answer
theorems
cannot answer
object
objects, iso classes
which objects are
equivalent
3.1, 3.2
how objects are determined
morphism
functors, composition
is structure preserved?
3.3, 3.6
which scheme is coarser
transformation
natural maps, Yoneda
when two schemes agree
3.8, 4.1,
4.4
how layers are converted
conversion
adjoints, Galois links
is a conversion unique?
5.1, 5.2
is the whole comparable?
condition
fibrations, total category
how the ledger moves
5.4
repair a non-monotone step
Five rows. The fifth row records that the column “cannot answer” is not a list of defects
but the boundary between the layers: the conclusion of each layer holds only inside its
own range and fails beyond it.
The use of the column “cannot answer” is this: whenever a question crosses columns,
one must ascend or descend to the corresponding layer, not answer it by force in the
same layer. For instance “which of two bookkeeping schemes is finer” is a question of the
transformation layer, reduced by Theorem 3.8 in the poset case to a pointwise comparison;
“by what relations an object is determined” is a reflection from the transformation layer
back to the object layer, answered by the Yoneda embedding (Theorem 4.4); “how to
convert between layers” belongs to the conversion layer, answered by Galois connections
18

(Theorems 5.1 and 5.2); “how the ledger migrates when conditions change” belongs to the
condition layer, answered by Proposition 5.4. The typical mistake of answering across
layers is to identify an adjoint with a natural isomorphism: an adjunction f ⊣g is in
general not an isomorphism (for example, in i ⊣⌊·⌋one has ⌊i(n)⌋= n but i(⌊r⌋) ≤r
need not be an equality); only when it is also an equivalence is it an isomorphism.
object layer
objects, isomorphism classes
morphism layer
functors, preservation
transformation layer
natural transformations
conversion layer
adjoints f ⊣g
condition layer
fibration over B
meta level
[Cop, Set]
ten theorems
one boundary table
Thm. 3.6
Thm. 3.8
Thm. 5.1
Prop. 5.4
Thm. 4.4
Thm. 5.2
Thm. 3.11
solid arrows: the theorem that turns one layer into the next
dashed arrows: the same result read from the other side
Figure 6.1: The five layers of the ledger and the theorems that connect them. The object and
morphism layers sit side by side at the top because a poset functor merges them (Theorem
3.6); the meta level [Cop, Set] lies strictly one storey above the object layer, which is the
formal content of Section 4.5.
6.2
A concrete bookkeeping of tool signatures
Let the signature poset be P = {call, comp, sys} with the chain call < comp < sys,
meaning single calls, composite calls and system calls, the arrow meaning “may be en-
capsulated as”. Let the behaviour poset be Q = {base, read, write, admin} with the chain
base < read < write < admin, meaning levels of behavioural capability, the arrow mean-
ing “capability containment”.
Consider a bookkeeping scheme T : P ∗→Q∗given by the order-preserving map
T(call) = read, T(comp) = write, T(sys) = admin. By Theorem 3.6, an order-preserving
map gives a functor and no arrow needs to be checked separately: ιcall,comp maps to
ιread,write, ιcomp,sys to ιwrite,admin, ιcall,sys to ιread,admin, and composition and units hold au-
tomatically.
Now compare two schemes. To get an example of a genuine upgrade, take Q′ the
five-element chain base < read < write < store < admin, and put T(call) = read,
T(comp) = write, T(sys) = admin; T +(call) = read, T +(comp) = store, T +(sys) =
admin. Pointwise T(x) ≤T +(x), with at least one strict inequality (at comp: write <
store), so by Theorem 3.8 there is a unique natural transformation T ⇒T +, which is not
an isomorphism. This unique non-invertible natural transformation is the formal record
that “scheme T is dominated by T +”: at every signature object the new scheme is at least
as capable as the old one, and strictly more capable at least once.
19

Table 6.2: Pointwise comparison of T and T + on the three signature objects. The comparison
is needed only at the three objects, and naturality holds automatically (Theorem 3.8).
x
T(x)
T +(x)
pointwise comparison
call
read
read
equal
comp
write
store
T < T +
sys
admin
admin
equal
Three rows. The third row records that the pointwise comparison needs to be checked
only at the three objects, and naturality holds automatically, which is precisely the op-
erational advantage of Theorem 3.8 in poset bookkeeping.
By contrast, if T + is replaced by T −with T −(call) = read, T −(comp) = write,
T −(sys) = store (lowering the system level from admin to store), then the pointwise
comparison at x = sys gives T(sys) = admin > store = T −(sys); the hypothesis of Theo-
rem 3.8 fails and no natural transformation T ⇒T −exists. The three comparisons are:
at call, read = read; at comp, write = write; at sys, admin > store. The comparison
in the downgrade direction fails at “sys”, and no natural transformation exists; this step
used only the pointwise comparison and required no commutative diagram.
6.3
A finite verification list for the functor axioms
For a candidate bookkeeping map T between finite categories, the functor axioms can
be verified item by item with Table 6.3; the remarks after the table say which axiom each
item corresponds to.
Table 6.3: Five verification items for a candidate bookkeeping map on finite categories: object
layer, morphism layer, unit law, composition law and full and faithfulness when claimed.
check
no.
check
criterion of passing
shape of a counterexample
1
object layer defined
each object has a unique image
some object has no or two images
2
morphism layer defined
one image, matching ends
mismatch of source or target
3
unit law
T(idA) = idT (A)
a unit is sent to a non-unit
4
composition law
T(g ◦f) = T(g) ◦T(f)
the two composition routes differ
5
full faithfulness claim
the map on Hom pairs is bijective
injective, not surjective
Five rows. The fifth row records that the first four items are the functor axioms and
the fifth is an extra claim: if only a functor is claimed, items 1 to 4 suffice; if full and
faithfulness is claimed, item 5 must be added, otherwise Theorem 3.3 does not apply.
Among these five items, item 4 on a finite category need only be verified on generators
of the composition table. If the category is generated by a few morphisms and all other
composites are words in the generators, then the composition law holding on generators
implies it holds everywhere (by induction on the length of the composite). This is the
key step that reduces the abstract axioms to a finite table check.
6.4
Three operational criteria for conditional stratification
Proposition 5.4 and the compatibility conditions of Section 5.5 can be arranged into
three operational criteria for deciding whether a bookkeeping scheme that stratifies by
20

condition is legitimate.
Criterion one: every layer is itself a poset (reflexive, antisymmetric, transitive). It
excludes cycles inside a layer or unregistered incomparabilities.
Criterion two: each transition map rb≤b′ : Pb′ →Pb is order-preserving and rb≤b = id.
Order preservation guarantees that entries taken back from a stronger condition layer
remain ordered in a weaker condition layer; the unit guarantees that the transition is the
identity when the condition does not change.
Criterion three: for b ≤b′ ≤b′′, composition compatibility rb≤b′′ = rb≤b′ ◦rb′≤b′′.
This makes the transition system a functor Bop →Poset, and is the exact source of
transitivity in Proposition 5.4.
The three criteria and their consequences: (i) order inside a layer is violated ⇒com-
parisons in a layer have no transitivity ⇒blocked by the antisymmetry and transitivity
checks in Proposition 5.4; (ii) the transition is not order-preserving ⇒the weakened con-
dition layer shows reversed order ⇒blocked by Theorem 3.6 (order preservation equals
functoriality); (iii) composition compatibility fails ⇒the total ledger contains a chain
that is not transitive ⇒blocked by the transitivity proof of Proposition 5.4. None of the
three criteria is a stylistic suggestion: violating any one of them makes the corresponding
step of the verification in Proposition 5.4 fail directly.
7
Summary of boundaries: preservation, reflection and failure
The preservation and reflection properties of the theorems are collected in Table 7.1.
Table 7.1: The boundary table: what each theorem preserves, what it reflects, its hypotheses,
and an example where it fails.
theorem
preserves
reflects
hypotheses
failure example
1 isomorphism
isomorphism
no reflection
functor axioms
constant functor merges objects
2 full–faithful
iso, iso sets
iso, iso classes
Hom bijection
full not faithful: objects merge
3 poset functor
order preservation
order map = functor
two posets
a functor needs objects and arrows
4 natural map
pointwise order
exists iff pointwise
poset source
non-thin source: check squares
5 antichain
none
no full embedding
has antichain
a linear order embeds into itself
7 Yoneda lemma
Hom and value
match
bijection
locally small
non-locally small: no Hom set
8 Yoneda
embedding
full and faithful
isomorphism
locally small
–
9 adjoints
joins, meets
–
joins, meets
joins alone give no adjoint
10 adjoint exists
join preservation
unique right adjoint
complete
half-lattice: suprema may fail
Nine rows. The ninth row records that the column “hypotheses” is the domain of effect
of each theorem; whenever a theorem is quoted outside its hypotheses, the column of
failure examples gives the mechanism that fails first.
21

8
Conclusion
This paper pins the three-layer structure of “bookkeeping layer by layer” (objects,
morphisms, natural transformations), together with the two further layers of conversion
between layers and of conditional stratification, five layers in all, on ten theorems. The
conclusion has four parts.
First, the minimum requirement on a bookkeeping map is preservation of isomorphisms
(Theorem 3.1); if the behaviour layer is required to reflect the signature layer completely,
the requirement is full and faithfulness, from which Theorem 3.3 gives reflection of iso-
morphisms and a bijection of isomorphism sets. Full and faithfulness is not an ornament
but the precise form of “bookkeeping loses no information”.
Second, bookkeeping of poset structures has a pointwise advantage: functors are ex-
actly order-preserving maps (Theorem 3.6) and natural transformations are exactly point-
wise weak inequalities, and unique (Theorem 3.8). But this advantage fails when the
source or the target is not a poset, and then the naturality squares must be checked
block by block. In the poset case the correct record of a “scheme upgrade” is a family of
pointwise comparisons, not a single global scalar.
Third, the object layer cannot record objects in isolation: the Yoneda lemma (Theorem
4.1) gives the bijection between values of objects and representable functors, and the
Yoneda embedding (Theorem 4.4) shows that A 7→Hom(−, A) is full and faithful, so
that “an object is determined by its relations to all other objects” is a theorem and not
a metaphor; at the same time hA lives one layer higher in the functor category, which
shows that meta-level records cannot be pushed back into the object layer.
Fourth, the legitimate form of a conversion between layers is an adjoint (Theorems
5.1 and 5.2): the left adjoint preserves all joins, the right adjoint preserves all meets,
and on complete lattices preservation of joins is enough to give a unique right adjoint.
Conditional stratification is a fibration indexed by a poset (Proposition 5.4), and the
three compatibility criteria are the exact source of the transitivity of the total ledger.
The paper does not claim that the categorical language can replace the concrete the-
orems of the individual fields; it claims only that every demand of “bookkeeping layer
by layer” cannot avoid the three kinds of conditions above, namely preservation, reflec-
tion and conversion, and that when any one of them is avoided the ledger fails at the
corresponding smallest example.
The recomputation files, the readings ledger and the hashes of this paper are collected
in Appendix P: each row of Table P.1 corresponds to a numbered statement above, and
the SHA256 prefixes of the two files are recorded there. Assertions that do not enter a
table are outside the recomputation scope and do not rely on recomputation.
Ledger and consistency check
The ledger lists statements in order of appearance: first the chapters of the text, then
the numbered statements of the appendices; the label takes only the three values proved,
measured, programme. The number of rows of Table 8.1 equals the number of numbered
theorems, propositions, lemmas, corollaries, and readings in the text and the appendices;
22

a statement present in the ledger but not in the text, or present in the text but not in
the ledger, counts as a defect.
Table 8.1: The ledger: label and reading of each numbered statement.
item
statement
label
section
reading
Thm. 3.1
a functor sends isomorphisms to isomorphisms
proved
Sec. 3.1
structure preserved; iso classes
Thm. 3.3
full and faithful functor reflects isomorphism
proved
Sec. 3.2
structure preserved; iso classes
Thm. 3.6
poset functors are order-preserving maps
proved
Sec. 3.3
the hypotheses of Sec. 3.3 hold
Thm. 3.8
poset natural maps exist iff pointwise ≤
proved
Sec. 3.4
equivalence of the theorem
Thm. 3.10
no full faithful map from antichain to chain
proved
Sec. 3.5
a negative conclusion on the
map
Thm. 3.11
full faithful into L iff order-embedding
proved
Sec. 3.5
equivalence of the criterion
Thm. 4.1
Nat(hA, F) ∼
= F(A), η 7→ηA(idA)
proved
Sec. 4.2
existence under the hypotheses
Thm. 4.4
the Yoneda embedding is full and faithful
proved
Sec. 4.3
the hypotheses of Sec. 4.3 hold
Cor. 4.5
A ∼
= B iff hA ∼
= hB
proved
Sec. 4.3
equivalence of the criterion
Thm. 5.1
left adjoints preserve ∨, right adjoints ∧
proved
Sec. 5.2
the hypotheses of Sec. 5.2 hold
Thm. 5.2
join preservation iff a unique right adjoint
proved
Sec. 5.3
equivalence of the theorem
Prop. 5.4
total category of a stratified family is a poset
proved
Sec. 5.5
equivalence of the construction
Prop. A.1
the inverse of a morphism is unique
proved
App. A
the hypotheses of App. A hold
Prop. A.2
a composite of isomorphisms is an isomorphism
proved
App. A
structure preserved; iso classes
Prop. A.3
A ∼
= B is an equivalence relation
proved
App. A
structure preserved; iso classes
Prop. A.4
functors preserve units and inverses
proved
App. A
the hypotheses of App. A hold
Prop. A.5
isomorphisms cancel on the left and right
proved
App. A
structure preserved; iso classes
Prop. H.2
horizontal composition of natural maps
proved
App. H
the hypotheses of App. H hold
Prop. I.3
closure operators are left adjoints of inclusions
proved
App. I
the hypotheses of App. I hold
Thm. J.1
kernel–image correspondence of an adjoint pair
proved
App. J
the hypotheses of App. J hold
Twenty rows: proved 20, measured 0, programme 0. The six items of Table 8.2 were
checked item by item on the final file; the result column writes only pass or fail, never a
degree. The two files of Appendix P are submitted with the paper, are pure standard-
library implementations, and pass when the last line printed is ALL PASS.
Table 8.2: Consistency check: six items checked on the final manuscript.
item
method
criterion
result
terminology
search the special names
each name defined once, at first use
pass
labels
extract the final labels
exactly one label family per statement
pass
readings
compare each statement with the next line
one preservation/misreading line per
statement
pass
ledger
compare counts with Table 8.1
the two counts are equal
pass
references
extract references to items
each reference finds its item
pass
phrasing
search unlabelled theorem statements
zero hits
pass
Refutation and correction record
This record has one line per item, arranged as original idea, way of refutation, and
where the asset went. Only ideas that were actually refuted or narrowed are recorded;
established conclusions are not listed here.
The finite recomputation covers only labelled posets with n ≤3 (1/3/19) and 2954
pairs of monotone self-maps among them; poset categories with n ≥4 were not enumer-
ated one by one, and no claim of global verification is made.
23

The “full and faithful embedding into a given linear order L” of Theorem 3.11 is tested
in poset categories by the two conditions of order preservation and order reflection, and
is equivalent to P order-embedding into L (so P is a linear order with |P| ≤|L|); the
script checks against linear orders Ln of the same size, in agreement with the text.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger ,
https://github.com/cangzeng/agent-physics-ledger ,
https://github.com/cangzeng/falsification-ledger,
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] S. Mac Lane, Categories for the Working Mathematician, 2nd ed., Springer, 1998.
[2] N. Yoneda, On the homology theory of modules, Journal of the Faculty of Science,
University of Tokyo, Section I 7 (1954), 193–227.
[3] S. Eilenberg and S. Mac Lane, General theory of natural equivalences, Transactions
of the American Mathematical Society 58 (1945), 231–294.
[4] S. Awodey, Category Theory, 2nd ed., Oxford University Press, 2010.
[5] T. Leinster, Basic Category Theory, Cambridge University Press, 2014.
[6] E. Riehl, Category Theory in Context, Dover, 2017.
[7] G. Birkhoff, Lattice Theory, American Mathematical Society Colloquium Publica-
tions 25, 1940.
[8] B. A. Davey and H. A. Priestley, Introduction to Lattices and Order, 2nd ed., Cam-
bridge University Press, 2002.
[9] O. Ore, Galois connections, Transactions of the American Mathematical Society 55
(1944), 493–513.
[10] J. Adámek, H. Herrlich and G. E. Strecker, Abstract and Concrete Categories, Wiley,
1990.
24

[11] F. Borceux, Handbook of Categorical Algebra 1: Basic Category Theory, Cambridge
University Press, 1994.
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
A
Elementary consequences of the category axioms
This appendix proves one by one the elementary facts used in the text.
Proposition A.1 (Uniqueness of inverses). Let f : A →B have inverses g and g′. Then
g = g′.
[proved]
What the label preserves. the branch that holds under the hypotheses of Appendix A
(elementary consequences of the category axioms). How it is misread. reading it as an
unconditional conclusion after dropping the hypotheses.
Proof. g = g ◦idB = g ◦(f ◦g′) = (g ◦f) ◦g′ = idA ◦g′ = g′.
Proposition A.2 (Composite of isomorphisms). If f : A →B and h: B →C are
isomorphisms, then h ◦f : A →C is an isomorphism with inverse f −1 ◦h−1.
25

[proved]
What the label preserves. an isomorphism of structure: only isomorphism classes are
fixed, not particular maps or representatives. How it is misread. reading it as a layer-by-
layer isomorphism, a natural isomorphism, or an isomorphism that can be written down
explicitly.
Proof. (h ◦f) ◦(f −1 ◦h−1) = h ◦(f ◦f −1) ◦h−1 = h ◦idB ◦h−1 = idC; the other side is
the same.
Proposition A.3 (Isomorphism classes). The relation A ∼= B is an equivalence relation
on the class of objects (reflexive, symmetric, transitive).
[proved]
What the label preserves. an isomorphism of structure: only isomorphism classes are
fixed, not particular maps or representatives. How it is misread. reading it as a layer-by-
layer isomorphism, a natural isomorphism, or an isomorphism that can be written down
explicitly.
Proof. Reflexive: idA is an isomorphism (its own inverse). Symmetric: the definition of
an isomorphism is symmetric. Transitive: Proposition A.2.
Proposition A.4 (Functors preserve units and inverses). A functor F satisfies F(idA) =
idF(A), and if g is the inverse of f then F(g) is the inverse of F(f).
[proved]
What the label preserves. the branch that holds under the hypotheses of Appendix A
(elementary consequences of the category axioms). How it is misread. reading it as an
unconditional conclusion after dropping the hypotheses.
Proof. The first sentence is a functor axiom. For the second: F(f) ◦F(g) = F(f ◦g) =
F(idB) = idF(B), and the other side is the same.
Proposition A.5 (Cancellation of composites). If f : A →B is an isomorphism, then
for all u, v: B →C, u ◦f = v ◦f implies u = v; and for all u, v: C →A, f ◦u = f ◦v
implies u = v.
[proved]
What the label preserves. an isomorphism of structure: only isomorphism classes are
fixed, not particular maps or representatives. How it is misread. reading it as a layer-by-
layer isomorphism, a natural isomorphism, or an isomorphism that can be written down
explicitly.
Proof. For the first, compose on the right with f −1: u = (u ◦f) ◦f −1 = (v ◦f) ◦f −1 = v.
For the second, compose on the left with f −1.
26

B
Faithful, full, fully faithful and essentially surjective
This appendix separates the four notions by four small examples and checks their
relation to Theorems 3.1 and 3.3.
Example 1 (constant functor: preserves isomorphisms but is not faithful). Let C be
the discrete category with two objects A, B and two identity morphisms, and let D be
the terminal category with one object and one morphism. The constant functor F sends
A, B to the unique object and both identities to the identity. F preserves isomorphisms
(the only isomorphisms are identities, and they remain identities), but F acts in the same
way on Hom(A, A) and Hom(B, B); if C had further morphisms injectivity would fail; on
the discrete C it is faithful. To see a non-faithful constant functor, take C the monoid
category with one object and one non-identity endomorphism; F sends it to the identity
of the terminal category, the Hom map is not injective, so F is not faithful; at the same
time two non-isomorphic objects are sent to the same object.
Example 2 (the forgetful functor U : Grp →Set: faithful, not full). U sends a group
to its underlying set and a homomorphism to a function. U is injective on Hom sets: two
group homomorphisms that agree as functions are equal, so U is faithful; it is not full: an
arbitrary function between underlying sets need not be a homomorphism. By Corollary
3.5 of the text, U does not satisfy the hypothesis of Theorem 3.3, and hence cannot reflect
“isomorphism of groups” from “isomorphism of underlying sets” (an example: the Klein
four-group and the cyclic group of order four have equinumerous underlying sets but are
not isomorphic).
Example 3 (full and faithful, not essentially surjective). Take the inclusion functor
FinSet ,→Set: it is a bijection on Hom sets (full and faithful), but not essentially
surjective on objects (infinite sets are not in its image).
Theorem 3.3 uses only full
and faithfulness, not essential surjectivity, so Theorem 3.3 applies here as usual: a map
between finite sets is an isomorphism in FinSet if and only if it is an isomorphism in
Set.
Example 4 (full but not faithful). Let C have objects A, B with Hom(A, B) = {f},
Hom(B, A) = {g}, Hom(A, A) = {idA, e} (e a non-identity idempotent, e ◦e = e),
Hom(B, B) = {idB}, and require g ◦f = e, f ◦g = idB, with composition compatible
with e (for instance e ◦f = f, g ◦e = g). Let F : C →∗be the constant functor to
the terminal category. Each Hom set is nonempty, so F is surjective onto the singleton
{id} on every Hom set; but Hom(A, A) has two elements and the map is not injective,
so F is not faithful. Now A and B are not isomorphic (if f were an isomorphism then
g ◦f = idA, contradicting g ◦f = e̸ = idA), while F(A) = F(B) is the same object and
certainly isomorphic. This shows that fullness does not guarantee the reflection conclusion
of Theorem 3.3; what reflection needs is a Hom bijection (full and faithfulness).
27

Table B.1: The four examples and the four conditions. Each example fails exactly one
condition, and Theorem 3.3 reads only the column “full and faithful”.
functor
faithful
full
full and
faithful
essentially
surjective
applies
constant (Example 1)
no
yes (to a
point)
no
yes
no
forgetful U (Example 2)
yes
no
no
yes
no
FinSet ,→Set (Example 3)
yes
yes
yes
no
yes
constant to ∗(Example 4)
no
yes
no
yes
no
Four rows. The fourth row records that each of the four examples has one “no”, which
separates exactly the four conditions faithful, full, full and faithful, essentially surjective;
Theorem 3.3 looks only at the column “full and faithful”.
C
Line-by-line expansion of the Yoneda naturality square
This appendix expands the naturality check of Step two of Theorem 4.1 into a square
of composites, so that the reader does not go wrong on the order of composition.
Setting: morphisms f : B →A and g: C →B of C (hence fop : A →B and gop : B →
C in Cop). F : Cop →Set is a functor. Given a ∈F(A), define η = Ψ(a) with components
ηB : HomC(B, A) →F(B), ηB(f) = F(f op)(a).
Naturality requires, for each gop : C →B (that is, g: B →C in C), that the following
square commutes:
HomC(C, A)
ηC
−−→
F(C)
xhA(gop)=−◦g
xF(gop)
HomC(B, A)
ηB
−−→
F(B)
Concretely, start from an arbitrary element f ∈HomC(B, A) (a morphism f : B →A of
C).
Along “right first, then up”: f 7→ηB(f) = F(f op)(a) 7→F(gop)(F(f op)(a)).
Along “up first, then right”: f 7→hA(gop)(f) = f ◦g 7→ηC(f ◦g) = F((f ◦g)op)(a).
Comparing the two routes: F(gop)(F(f op)(a)) = F(gop ◦f op)(a) = F((f ◦g)op)(a),
equal because F preserves composition.
Since F preserves composition, the two paths agree, the square commutes, and Ψ(a)
is a natural transformation.
Expansion of Step three (mutual inverses): Φ(Ψ(a)) = (Ψ(a))A(idA) = F(idop
A )(a) =
idF(A)(a) = a, using idop
A = idA and F(idA) is the identity function on F(A).
One
side of Ψ(Φ(η)): for f ∈HomC(B, A), naturality of η (objects A, B and the morphism
f op : A →B of Cop) gives
ηB(hA(f op)(idA)) = F(f op)(ηA(idA)).
Here hA(f op): HomC(A, A) →HomC(B, A) is precomposition with f, since f ◦idA = f.
28

Hence the left side is ηB(f) and the right side is F(f op)(Φ(η)) = (Ψ(Φ(η)))B(f). The
two sides agree for all f, so the two families of components agree.
D
Line-by-line check of the rounding adjoints
This appendix writes the check of Example 1 of Section 5.4 as a table and adds one
reminder.
Table D.1: The rounding adjoints: four numerical pairs, both sides of (1) for i ⊣⌊·⌋and for
⌈·⌉⊣i, with the truth values.
n or r
i(n) = n
⌊r⌋
⌈r⌉
i ⊣⌊·⌋
⌈·⌉⊣i
n=1, r=1.2
1
1
2
1 ≤1.2 and 1 ≤1, both true
2 ≤1 false and 1.2 ≤1 false, both false
n=1, r=1.8
1
1
2
1 ≤1.8 and 1 ≤1, both true
2 ≤1 false and 1.8 ≤1 false, both false
n=2, r=1.2
2
1
2
2 ≤1.2 false and 2 ≤1 false,
both false
2 ≤2 true and 1.2 ≤2 true, both true
n=2, r=1.8
2
1
2
2 ≤1.8 false and 2 ≤1 false,
both false
2 ≤2 true and 1.8 ≤2 true, both true
Four rows. The fourth row records that all four numerical pairs satisfy the equivalence
“same truth value” for the two adjunction columns; this is a numerical witness refuting
i ⊣⌈·⌉and ⌊·⌋⊣i (for instance at n = 2, r = 1.2, the two sides of i ⊣⌈·⌉are false and
true).
One reminder: the two sides of the adjunction condition (1) are not “exponentially
additive”; it requires the same truth value, not separate implications. The simplest check
is to list truth values group by group as in the table above and not to check a single
direction.
E
Counting functors between antichains and linear orders
This appendix gives a counting check of Theorem 3.10: the total number of functors
from the category A∗
m of the m-element antichain Am to the category L∗
n of the n-element
linear order Ln is nm (any map on an antichain preserves order: the premise x ≤y holds
only when x = y, and then F(x) = F(y) holds trivially). Among them the number of
full and faithful functors is 0 for m ≥2.
Table E.1: Functors from the antichain Am to the linear order Ln: all functors, injective
functors, and full and faithful functors.
m
n
functors nm
injective functors
n!/(n −m)!
full and faithful functors
2
2
4
2
0
2
3
9
6
0
3
3
27
6
0
3
4
64
24
0
29

Four rows. The fourth row records that injective functors exist (the last column, which
is 0, counts full and faithful functors), but by Theorem 3.10, when m ≥2 any two distinct
elements of an antichain have empty Hom in A∗
m while at least one of the two Hom sets
is nonempty in a linear order, so no functor can be a bijection on every pair of Hom sets.
Explicitly, for m = 2, n = 3: of the four pairs of Hom sets there are two diagonal pairs
(x, x) where both sides contain only the identity, and two off-diagonal pairs where the
left side is empty and the right side contains one arrow, so the number of pairs satisfying
the bijection condition is 2 out of 4, the failing pairs are 2, and the conclusion is 0 full
and faithful functors; for m = 3, n = 4 the nine pairs split into 3 diagonal and 6 failing,
again 0 full and faithful functors.
F
A small example of conditional stratification: two fibres
Take the base poset B = {0 < 1}. The fibre P0 is the two-element chain a0 < a1; the
fibre P1 is the three-element chain c0 < c1 < c2. The transition map r = r0≤1 : P1 →P0
is defined by r(c0) = a0, r(c1) = a1, r(c2) = a1. The three compatibility conditions hold
(the two units are trivial, and the only composite cases 0 ≤0 ≤1 and 0 ≤1 ≤1 are
trivial by the unit law), so this is a functor Bop →Poset.
Define the order on the total ledger E = {(0, a0), (0, a1), (1, c0), (1, c1), (1, c2)} by (3)
of Proposition 5.4. Since 0 ≤1 and not conversely, cross-fibre comparisons can only
go from layer 0 to layer 1. The cross-layer relation (0, x) ≤(1, y) holds if and only if
x ≤P0 r(y); item by item: for a0 against c0, c1, c2 one gets ≤, ≤, ≤(since r(c0) = a0 ≥a0
and r(c1) = r(c2) = a1 ≥a0); for a1 one gets incomparable, ≤, ≤(since a1̸ ≤a0 = r(c0),
while r(c1) = r(c2) = a1 ≥a1). In particular (0, a1) and (1, c0) are incomparable, and all
other cross-layer pairs are comparable by (3).
Inside the layers the relations are a0 < a1 and c0 < c1 < c2. The full list of comparable
pairs of the total ledger is: (0, a0) < (0, a1) (fibre P0); (1, c0) < (1, c1), (1, c1) < (1, c2)
and (1, c0) < (1, c2) (fibre P1 and transitivity); (0, a0) < (1, c0) (r(c0) = a0 ≥a0);
(0, a0) < (1, c1) and (0, a0) < (1, c2) (r(c1) = r(c2) = a1 ≥a0); (0, a1) < (1, c1) and
(0, a1) < (1, c2) (r(c1) = r(c2) = a1 ≥a1). Transitivity check: (0, a1) ≤(1, c1) ≤(1, c2)
gives (0, a1) ≤(1, c2), which is in the list and agrees with the direct computation a1 ≤
r(c2) = a1.
Counterexample check: if r is changed so as to reverse order on c1, c2 (for instance
r(c1) = a1 and r(c2) = a0 while c1 < c2), then transitivity of the total ledger fails:
(0, a1) ≤(1, c1) (since r(c1) = a1) and (1, c1) ≤(1, c2), but (0, a1) ≤(1, c2) would require
a1 ≤a0, which is false. This shows that composition compatibility and order preservation
are not decoration; they are the actual dependence of the transitivity proof of Proposition
5.4.
30

G
Glossary, ten self-check questions and the register of assertions
G.1 Glossary and sources
The glossary lists term, meaning and source: category (objects, morphisms, compo-
sition, unit axiom; references [1], [4]); functor (a layer map preserving units and com-
position; [1], [4]); full and faithful (the Hom map is a bijection; [1], [4]); poset cate-
gory P ∗(Hom(x, y) is a singleton iff x ≤y; [7], [8]); natural transformation (a family
of morphisms whose components satisfy the naturality square; [1], [2]); Yoneda lemma
(Nat(Hom(A, −), F) ∼= F(A); [2], [5]); Yoneda embedding (A 7→Hom(−, A) is full and
faithful; [2], [6]); representable functor (a functor isomorphic to some Hom(A, −); [5],
[6]); adjunction f ⊣g (f(x) ≤y ⇔x ≤g(y); [3], [9]); Galois connection (an adjoint
pair between posets; [9], [10]); fibration (a family of layers indexed by a base poset, with
transition maps; [11]). Eleven entries; each entry can be checked at the section of its first
appearance in the text, and the reference numbers are at the end of the paper.
G.2 Ten self-check questions
Question 1: Does Theorem 3.1 need any condition beyond “functor”? Answer: no. As
long as F preserves units and composition, the image of an isomorphism is an isomorphism
with inverse the image of the inverse. See Proposition A.4 in Appendix A.
Question 2: Why does Theorem 3.3 need “full and faithful” and not only “faithful”?
Answer: reflection needs the existence of a preimage (fullness) plus uniqueness (faithful-
ness). In the proof one first takes h with F(h) = u by fullness, then gets h ◦f = id
and f ◦h = id by faithfulness. Faithfulness alone lacks the existence of h; Example 4
of Appendix B gives a counterexample where fullness without faithfulness also fails to
reflect.
Question 3: What exactly is the correspondence in Theorem 3.6?
Answer: both
directions have the same object layer and an automatically determined morphism layer:
a functor maps to its object-layer map, a bijection whose inverse sends an order-preserving
map to the functor taking ιx,y to ιF(x),F(y) on the unique arrows.
Question 4: Why is naturality automatic in Theorem 3.8? Answer: naturality requires
two morphisms to be equal, and they belong to the same Hom set, which has at most one
element, so they are equal. This is not an accident but a property of thin categories; for
a category with large Hom sets such as Set, the commutative squares must be checked
block by block.
Question 5: Theorem 3.10 says no full and faithful functor exists; but does a functor
exist? Answer: yes. Any map on an antichain preserves order and hence gives a functor;
the counting table of Appendix E gives nm in total. Only “full and faithful” is forbidden.
Question 6: Does the bijection of the Yoneda lemma depend on the choice of A?
Answer: A is an arbitrary object of C; for every A and every F there is such a bijec-
tion, given by η 7→ηA(idA). Replacing A by another object A′ gives another bijection
Nat(hA′, F) ∼= F(A′).
Question 7: Why is Theorem 4.4 called an embedding? Answer: because it is full and
31

faithful (a Hom bijection), hence maps distinct isomorphism classes to distinct isomor-
phism classes (Corollary 4.5), faithfully reproducing the whole Hom structure of C inside
the functor category.
Question 8: What does it mean that the left adjoint preserves the empty join in
Theorem 5.1? Answer: take S = ∅; ∨∅is the bottom of P (if it exists) and f(⊥P) =
∨∅= ⊥Q, so the left adjoint preserves the bottom; dually the right adjoint preserves the
top. This is the first quick refutation when deciding whether a map can be a left adjoint:
one that fails to preserve the bottom cannot be a left adjoint.
Question 9: Theorem 5.2 requires complete lattices; what if the poset is not a lattice?
Answer: then the supremum in (2) must be replaced by the condition “the set {x : f(x) ≤
y} has a greatest element”; the proof of Theorem 5.2 is then verbatim the same. The text
states only the complete-lattice version, to avoid a discussion of existence.
Question 10: How does the total-ledger construction of Proposition 5.4 differ from
simply saying “a family of posets indexed by B”? Answer: (3) writes cross-layer com-
parison as a single inequality through the transition maps and merges all layers into one
poset; the advantage is that transitivity is guaranteed automatically by functoriality, the
disadvantage is that the transition maps must be given beforehand and be compatible. If
transitions are given only on some pairs, the total-ledger relation is in general no longer
transitive, and one must return to the hypotheses of Proposition 5.4.
G.3 Register of the status of all assertions
Table G.1: Register of assertions: number, assertion, status and place.
no.
assertion
status
place
1
uniqueness of inverses, composite of isomorphisms, cancellation
proved prop.
App. A
2
a functor preserves isomorphisms
proved thm.
Sec. 3.1
3
a full and faithful functor reflects isomorphisms
proved thm.
Sec. 3.2
4
poset functors are exactly order-preserving maps
proved thm.
Sec. 3.3
5
natural transformations between poset functors are pointwise and unique
proved thm.
Sec. 3.4
6
no full and faithful functor from an antichain to a linear order
proved thm.
Sec. 3.5
7
full and faithful embedding into L exists iff P order-embeds into L
proved thm.
Sec. 3.5
8
Yoneda lemma
proved thm.
Sec. 4.2
9
the Yoneda embedding is full and faithful
proved thm.
Sec. 4.3
10
A ∼
= B iff hA ∼
= hB
proved cor.
Sec. 4.3
11
adjoints preserve all joins and meets
proved thm.
Sec. 5.2
12
join preservation on complete lattices iff a unique right adjoint
proved thm.
Sec. 5.3
13
the rounding adjoint chain ⌈·⌉⊣i ⊣⌊·⌋
proved check
Sec. 5.4
14
the total ledger of conditional stratification is a poset
proved prop.
Sec. 5.5
Fourteen rows. The fourteenth row records that the first thirteen rows are three kinds
of results (elementary propositions, the main items among the ten theorems, and a check
example), and the last row is the composition proposition of conditional stratification;
all proofs are in the text or the appendices and none relies on a machine check that was
not run.
32

H
Functor categories and composition of natural transformations
Theorems 4.1 and 4.4 call the target of the Yoneda embedding the functor category
[Cop, Set]. This appendix completes the definition of this category and checks the two
compositions of natural transformations.
Definition H.1 (Functor category). Let C be a small category and D any category.
The category [C, D] is defined as follows: objects are functors F : C →D; morphisms
F →G are natural transformations η: F ⇒G; the identity of F is the identity natural
transformation with components idF(A); composition is componentwise, (ν ◦η)A = νA ◦ηA
for η: F ⇒G and ν : G ⇒H.
Check that identity and composition are natural transformations. For composition:
given g: A →B one needs H(g) ◦(ν ◦η)A = (ν ◦η)B ◦F(g). Compute
H(g) ◦νA ◦ηA = νB ◦G(g) ◦ηA = νB ◦ηB ◦F(g).
The first step uses naturality of ν (H(g) ◦νA = νB ◦G(g)), the second naturality of η
(G(g)◦ηA = ηB◦F(g)). The two sides are equal. Naturality of the identity transformation
is evident. Associativity is inherited componentwise from associativity in D. Hence [C, D]
is a category. Taking D = Set gives [C, Set]; replacing C by Cop gives [Cop, Set] of the
text.
Proposition
H.2
(Horizontal
composition
of
natural
transformations).
Let
F, G, H : C →D and F ′, G′, H′ : D →E be functors, and η: F ⇒G, ν : G ⇒H
and η′ : F ′ ⇒G′, ν′ : G′ ⇒H′ natural transformations.
With the notation: vertical
composition (ν ◦η)A = νA ◦ηA; for η: F ⇒G and η′ : F ′ ⇒G′ the horizontal composite
η′ ∗η: F ′ ◦F ⇒G′ ◦G has components (η′ ∗η)A = η′
G(A) ◦F ′(ηA). Then (i) vertical
composition is associative and unital: for η: F ⇒G, ν : G ⇒H, ξ : H ⇒K one has
(ξ ◦ν) ◦η = ξ ◦(ν ◦η); (ii) the horizontal composite η′ ∗η is a natural transformation;
and for any functor J : D →E the components (Jη)A = J(ηA) define a natural transfor-
mation Jη: JF ⇒JG, and for any functor L: B →C the components (ηL)B = ηL(B)
define a natural transformation ηL: FL ⇒GL.
[proved]
What the label preserves. the branch that holds under the hypotheses of Appendix H
(functor categories and composition of natural transformations). How it is misread. read-
ing it as an unconditional conclusion after dropping the hypotheses.
Proof. (i) Componentwise: ((ξ◦ν)◦η)A = (ξ◦ν)A◦ηA = ξA◦νA◦ηA = (ξ◦(ν ◦η))A, using
associativity in E. (ii) Naturality of the horizontal composite: for g: A →B, expand by
the component definition; the left side is (η′ ∗η)B ◦F ′F(g) = η′
G(B) ◦F ′(ηB) ◦F ′F(g), the
right side is G′G(g) ◦(η′ ∗η)A = G′G(g) ◦η′
G(A) ◦F ′(ηA). By naturality of η, F ′G(g) ◦
F ′(ηA) = F ′(ηB) ◦F ′F(g), and then by naturality of η′, G′G(g) ◦η′
G(A) = η′
G(B) ◦F ′G(g);
the two sides are equal. For a functor J : D →E, the components of Jη are J(ηA); since
J preserves composition and identities, the naturality square is mapped pointwise to a
naturality square. For a functor L: B →C, the components are (ηL)B = ηL(B), whose
33

naturality is obtained by substituting the morphisms of L directly into the naturality of
η.
These two statements show that [Cop, Set] is not merely a collection of objects and
morphisms but a category with a full composition operation; the reason why the Yoneda
embedding Y : C →[Cop, Set] can compare morphisms of the object layer with mor-
phisms of the functor layer is precisely that it lands in the Hom sets of this category.
I
Closure operators and adjunctions
This appendix proves that a closure operator on a poset is exactly the left adjoint
of the inclusion map. It is a concrete source of Theorem 5.2 and gives the categorical
position of the “take the closure” operation common in conditional stratification.
Definition I.1 (Closure operator). Let P be a poset and c: P →P a map. c is a closure
operator if for all x, y ∈P: (monotonicity) x ≤y implies c(x) ≤c(y); (extensivity)
x ≤c(x); (idempotence) c(c(x)) = c(x). Write Fix(c) = {x ∈P : c(x) = x} with the
induced order.
Proposition I.2. Let P be a complete lattice, c a closure operator on P and i: Fix(c) →
P the inclusion. Then Fix(c) is a complete lattice; restricting the range of c to ¯c: P →
Fix(c), ¯c(y) = c(y) (idempotence ensures c(y) ∈Fix(c)), one has ¯c ⊣i, that is, for all
x ∈Fix(c) and y ∈P,
¯c(y) ≤x
⇐⇒
y ≤x.
(4)
Proof. First (4). If ¯c(y) ≤x then by extensivity y ≤c(y) = ¯c(y) ≤x. Conversely if
y ≤x, by monotonicity c(y) ≤c(x) = x (since x ∈Fix(c)), that is ¯c(y) ≤x. So (4) holds
and ¯c ⊣i follows from (4) with i(x) = x (compare (1)).
Next Fix(c) is a complete lattice. Let S ⊆Fix(c) be any subset. Take ∨PS in P
and put σ = c(∨PS). Then σ ∈Fix(c) (idempotence). For each s ∈S, s ≤∨PS ≤σ,
so σ is an upper bound. If x ∈Fix(c) is any upper bound of S, then ∨PS ≤x, hence
σ = c(∨PS) ≤c(x) = x. So σ is the supremum of S in Fix(c). For the infimum take
directly ∧PS in P: it is a fixed point (since c(∧S) ≤c(s) = s for all s gives c(∧S) ≤∧S,
and extensivity gives equality), and it is the infimum in Fix(c). Fix(c) contains the top
of P (c(⊤) = ⊤by extensivity and maximality of ⊤) and the bottom c(⊥), so it is a
complete lattice.
Proposition I.3 (Converse construction). Let P be a poset, Q ⊆P a subset and i: Q →
P the inclusion. If i has a left adjoint c: P →Q (for y ∈P, x ∈Q, c(y) ≤Q x if and
only if y ≤P x), then c′ = i ◦c: P →P is a closure operator on P with Fix(c′) = Q.
[proved]
What the label preserves. the two-way equivalence stated in the converse construction:
both directions hold on the given class, and dropping either direction leaves a one-sided
implication. How it is misread. using one direction as a sufficient condition on its own.
34

Proof. Check the three properties of a closure operator one by one.
Extensivity: taking x = c(y) in the adjunction gives y ≤P i(c(y)) = c′(y).
Monotonicity: by the adjunction, c(y) is the least element of {x ∈Q : y ≤P x}: taking
x = c(y) and using c(y) ≤c(y) gives y ≤P i(c(y)), so the set is nonempty; if x ∈Q
and y ≤P x, then c(y) ≤Q x by adjunction, so c(y) is the least element. If y ≤y′ then
{x ∈Q : y′ ≤P x} ⊆{x ∈Q : y ≤P x}, and taking least elements gives c(y) ≤c(y′).
Hence c′ = i ◦c is order-preserving.
Identity on Q: for x ∈Q, take y = i(x) = x in the adjunction: c(x) ≤Q x if and only
if x ≤P x; the right side is true, so c(x) ≤Q x. Extensivity gives x ≤P i(c(x)) = c(x)
(compared in P). By antisymmetry in Q, c(x) = x, so c′(x) = i(c(x)) = x, that is
Q ⊆Fix(c′).
Idempotence: for any y ∈P, c′(y) = i(c(y)); write q = c(y) ∈Q. By the previous
paragraph c′(q) = q. Direct computation: c′(c′(y)) = c′(i(q)) = i(c(i(q))) = i(c(q)) =
i(q) = c′(y), where the third equality uses c(q) = q on Q. Hence idempotence.
Finally Fix(c′) ⊆Q: if c′(y) = y then y = i(c(y)) ∈Q. Together Fix(c′) = Q.
Proposition I.3 says that a closure operator and “a left adjoint of an inclusion” are
two sides of the same thing: given a closure operator, the fixed-point set gives the right-
adjoint side of an inclusion (Proposition I.2); given an inclusion with a left adjoint, the
composite gives a closure operator (Proposition I.3). Together, the operation “take the
closure as canonical representative” in conditional stratification aligns completely with
the adjoint construction of Theorem 5.2.
J
Kernel–image correspondence of adjoints
An adjoint is not only “moving inequalities back and forth between the two sides”; it
induces a bijection between kernels and images. In bookkeeping language this reads: a
conversion between layers pairs the closed objects on one side with the interior objects
on the other.
Theorem J.1 (Kernel–image correspondence). Let f : P →Q and g: Q →P form an
adjoint pair f ⊣g (P, Q posets). Then: (i) cl = g ◦f : P →P is a closure operator; (ii)
int = f ◦g: Q →Q is an interior operator (the dual of a closure operator: monotone,
contractive int(y) ≤y, idempotent); (iii) f puts Fix(cl) and Fix(int) into a unique bi-
jection: for x ∈Fix(cl), f(x) ∈Fix(int); for y ∈Fix(int), g(y) ∈Fix(cl); and the two
restricted maps are mutually inverse.
[proved]
What the label preserves. the branch that holds under the hypotheses of Appendix J
(kernel–image correspondence of adjoints). How it is misread. reading it as an uncondi-
tional conclusion after dropping the hypotheses.
Proof. (i) Monotonicity follows from f, g both order-preserving. Extensivity: x ≤g(f(x))
35

is the unit inequality. Idempotence: the counit gives f(g(f(x))) ≤f(x), and applying
the order-preserving g gives g(f(g(f(x)))) ≤g(f(x)); on the other hand z ≤g(f(z)) for
every z, and taking z = g(f(x)) gives g(f(x)) ≤g(f(g(f(x)))). Hence g ◦f ◦g ◦f = g ◦f.
(ii) Dual: f(g(y)) ≤y is the counit; the rest is analogous (or reverse the orders of
P, Q, so that the adjunction becomes gop ⊣f op and apply (i)).
(iii) First f(x) ∈Fix(int) for x ∈Fix(cl): int(f(x)) = f(g(f(x))) = f(cl(x)) = f(x).
Next g(y) ∈Fix(cl) for y ∈Fix(int): cl(g(y)) = g(f(g(y))) = g(int(y)) = g(y). Finally,
mutual inverses: for x ∈Fix(cl), g(f(x)) = cl(x) = x; for y ∈Fix(int), f(g(y)) = int(y) =
y. Hence the restrictions of f and g to the fixed-point sets are mutually inverse bijections;
since f, g are order-preserving, the bijection is an order isomorphism.
Three instances of Theorem J.1: the first is ⌈·⌉⊣i (reals to integers), where i ◦⌈·⌉
rounds up and embeds, ⌈·⌉◦i = idZ, and Fix(cl) = Fix(int) = Z with the identity
bijection. The second is i ⊣⌊·⌋(integers to reals), where ⌊·⌋◦i = idZ, i ◦⌊·⌋rounds
down, and both fixed-point sets are Z. The third is existential quantifier ⊣universal
quantifier (on 2X and 2Y ), where cl(A) = f −1(f(A)) and int(B) = f(f −1(B)), so closure
and interior are paired.
The bookkeeping reading of Theorem J.1: under a conversion f ⊣g between layers,
all objects of the source layer that are already closed under the conversion (cl(x) = x)
correspond one-to-one with all objects of the target layer that are already saturated under
the conversion (int(y) = y), and the correspondence is given by f and g themselves. This
turns “pairing of objects across layers” from intuition into a checkable bijection, and
is also a basis for choosing canonical representatives in conditional stratification: each
equivalence class of objects takes its closure point, and the closure point corresponds to
an interior point on the other side under the conversion.
K
Functors and natural transformations between chains
This appendix gives for chain categories a counting table that can be computed by
hand, to check Theorems 3.6 and 3.8: the number of functors from the poset chain
Cm = {0 < 1 < · · · < m −1} to Cn is the number of monotone maps, namely
 m+n−1
m

; a
natural transformation between two functors F, G exists if and only if F ≤G pointwise,
so the number of “pairs of functors with a natural transformation” is the number of pairs
of monotone maps with F ≤G pointwise.
First the formula for the number of monotone maps.
An order-preserving map F
from Cm to Cn is equivalent to a weakly increasing sequence 0 ≤F(0) ≤F(1) ≤· · · ≤
F(m−1) ≤n−1. Adding i to the i-th term turns it into the strictly increasing sequence
0 ≤F(0) ≤F(1) + 1 ≤· · · ≤F(m −1) + m −1 ≤n + m −2; choosing m of n + m −1
integers gives
 n+m−1
m

. For instance m = 3, n = 4 gives
 6
3

= 20.
Next the number of pairs. Fixing two monotone maps F, G, Theorem 3.8 says a natural
transformation F ⇒G exists if and only if F(i) ≤G(i) for every i. Hence the number
of pairs N(m, n) = |{(F, G) : F ≤G pointwise}|, enumerated pair by pair for small
36

parameters in Table K.1.
Table K.1: Functors between chains: number of functors
 m+n−1
m

, number of pairs with a
natural transformation N(m, n), and number of isomorphic pairs (F = G).
m
n
functors
 m+n−1
m

pairs with a natural
transformation N(m, n)
isomorphic pairs (F = G)
2
2
3
6
3
2
3
6
20
6
3
3
10
50
10
3
4
20
175
20
4
4
35
490
35
Five rows. The fifth row records that the last column, the number of isomorphic pairs,
is exactly the number of functors (F = G is a natural isomorphism, Corollary 3.9), and
the middle column is never smaller than the last; for example at m = 2, n = 3 the
six functors form 20 pairs with a natural transformation, of which only 6 are natural
isomorphisms.
Take m = 2, n = 3 and decompose the 20 pairs one by one, for checking: the monotone
maps are 00, 01, 02, 11, 12, 22 (writing F(0)F(1)). For each G count the number of F
below it: G = 00 has 1 (00); G = 01 has 2 (00, 01); G = 02 has 3 (00, 01, 02); G = 11
has 3 (00, 01, 11); G = 12 has 5 (00, 01, 02, 11, 12); G = 22 has 6 (all). The total is
1 + 2 + 3 + 3 + 5 + 6 = 20, in agreement with the table. For G = 00, 01, 02, 11, 12, 22 the
numbers of F below are respectively 1, 2, 3, 3, 5, 6, summing to 20; each of the 20 pairs
can be checked term by term for F(i) ≤G(i).
L
Five exercises with solutions
Exercise 1: verify Theorem 3.3 on the identity functor and explain its triviality. So-
lution: the identity functor idC : C →C is the identity bijection on Hom sets and is
full and faithful; the conclusion of Theorem 3.3, “if id(f) is an isomorphism then f is an
isomorphism”, is the same statement and holds trivially. What is non-trivial in Theorem
3.3 is that it holds for every full and faithful functor, including embeddings that are not
surjective on the object layer (Example 3 of Appendix B).
Exercise 2: let C be the one-object category (object ∗, endomorphisms the additive
monoid N, composition addition, id∗= 0).
What data does a functor F : C →Set
correspond to? Solution: the object layer gives a set X = F(∗); the morphism layer
gives functions fn = F(n): X →X with f0 = idX (F(id∗) = id) and fm+n = fm ◦fn
(F(g ◦f) = F(g) ◦F(f) with monoid composition addition). Thus F corresponds to
a set with an action of N, the fn forming the action. This shows that a “functor” can
be different familiar objects for different source categories: a poset source gives order-
preserving maps, a one-object source gives monoid actions.
Exercise 3: prove in a category C: if F : C →D is full and faithful and F(A) = F(B)
(the same object), then A ∼= B. Solution: take u = idF(A) : F(A) →F(B) = F(A) (the
same object by F(A) = F(B)). By fullness there is f : A →B with F(f) = u = idF(A);
37

from F(idA) = idF(A) = F(f) and injectivity, f = idA. Similarly there is g: B →A
with F(g) = id = F(idB), giving g = idB. Hence f is an isomorphism from A to B with
inverse g. In fact this is the special case of Theorem 3.3 with u = id an isomorphism.
Exercise 4: verify for ⌈·⌉⊣i the “preservation of joins” of Theorem 5.1 on the set
S = {1.2, 1.8}. Solution: the supremum in R is ∨S = 1.8, and the left adjoint ⌈·⌉: R →Z
maps it to ⌈1.8⌉= 2. On the other side ⌈S⌉= {⌈1.2⌉, ⌈1.8⌉} = {2, 2} = {2}, whose
supremum in Z is ∨⌈S⌉= 2. The two sides are equal, so the identity f(∨S) = ∨f(S) of
Theorem 5.1 holds. The example also shows that preservation of joins does not require
injectivity: 1.2 and 1.8 are sent to the same point 2 while f(∨S) = ∨f(S) still holds.
Exercise 5: with the notation of Proposition 5.4, verify that the ledger E of Appendix
F satisfies “the projection p is order-preserving” and “the fibres equal Pb”.
Solution:
the elements of E are (0, a0), (0, a1), (1, c0), (1, c1), (1, c2). By (3), (b, x) ≤E (b′, x′)
implies b ≤b′, so the projection is order-preserving; p−1(0) = {(0, a0), (0, a1)} with
(0, a0) ≤(0, a1) if and only if a0 ≤r0≤0(a1) = a1, isomorphic to P0; p−1(1) is similarly
isomorphic to P1. Comparing with the comparability table of Appendix F, the relations
inside the layers are exactly a0 < a1 and c0 < c1 < c2.
M
Two natural transformations in the category of sets
This appendix checks two concrete natural transformations on Set, to turn the Yoneda
lemma’s phrase “natural transformations are classified by elements” into examples that
can be computed by hand.
Example 1 (singleton map). Let Id: Set →Set be the identity functor and P : Set →
Set the power-set functor: an object X is sent to 2X and a function f : X →Y to the
direct image f! : 2X →2Y , A 7→f(A). Define the natural transformation s: Id ⇒P with
components sX : X →2X, sX(x) = {x}. Check naturality: for f : X →Y and x ∈X,
P(f)(sX(x)) = f!({x}) = {f(x)} = sY (f(x)) = sY (Id(f)(x)).
So s is a natural transformation. Similarly the empty-set map eX(x) = ∅is a natural
transformation Id ⇒P: P(f)(∅) = ∅= eY (f(x)).
Read at A = a singleton ∗by the Yoneda lemma: Hom(∗, −) is isomorphic to Id
(since Hom(∗, X) ∼= X, naturally in f), so Nat(Id, P) ∼= P(∗) = 2∗. The set 2∗has two
elements, ∅and {∗}, exactly corresponding to the two natural transformations e and s
above. This is no coincidence: the Yoneda lemma says that all natural transformations
Id ⇒P are enumerated completely by the two elements of P(∗), and the count comes
out at exactly two.
Example 2 (precomposition). Let f : X →Y be a fixed function. For any set Z define
ηZ : Hom(Y, Z) →Hom(X, Z), g 7→g ◦f. This is a family of components indexed by
Z and forms a natural transformation η: Hom(Y, −) ⇒Hom(X, −) (both are covariant
representable functors Set →Set). Check naturality: for h: Z →Z′ and g ∈Hom(Y, Z),
ηZ′(h ◦g) = (h ◦g) ◦f = h ◦(g ◦f) = h ◦ηZ(g), exactly the naturality requirement.
By Theorem 4.1 (with A = Y , F = Hom(X, −)), η at Y applied to idY gives ηY (idY ) =
38

idY ◦f = f ∈Hom(X, Y ), so η is completely determined by the element f; conversely,
any f ∈Hom(X, Y ) expands by (Ψ(f))Z(g) = g ◦f to this natural transformation.
Three cases: the empty-set transformation e: Id →P, corresponding to ∅∈P(∗); the
singleton transformation s: Id →P, corresponding to {∗} ∈P(∗); the precomposition
η (given f : X →Y ): Hom(Y, −) →Hom(X, −), corresponding to f ∈Hom(X, Y ),
the direction of precomposition being that a natural transformation from Hom(Y, −)
to Hom(X, −) corresponds to an element of Hom(X, Y ), the correspondence given by
evaluating at idY .
Together, the three cases give an operational fact: in Set, a family of operations
given naturally in the object is not an infinitely free object; it is completely determined
by a single element, and the number of natural transformations equals the number of
elements.
This is both the conclusion of the Yoneda lemma and its way of use: to
show two natural transformations are equal, substitute idA at the domain object A and
compare elements; to construct a natural transformation, give one element and expand
by (Ψ(a))B(f) = F(f)(a).
N
Interfaces with later papers and open problems
The five layers of this paper, the object layer, the morphism layer, the transforma-
tion layer, the conversion layer and the condition layer, appear in different forms in the
remaining papers of the series.
The interfaces and open problems are listed here for
checking consistency inside the series.
Paper by paper: “Constraint Deficit and Minimal Description” takes the homomor-
phisms and injective accounting of constraint systems, using Theorem 3.1, Theorem 3.6
and Proposition I.2; “The Applicability Boundary of Formal Tools” takes isomorphism
invariance and model-theoretic limits, using Theorem 3.1, Theorem 4.4 and Theorem
J.1; “MDL as a Candidate for Generative Order” takes the comparison of scoring objects,
using Theorem 3.8 (pointwise comparison) and Theorem 5.1; “Five Breaks and Closure
Criteria” takes incomparability and aggregation obstructions, using Theorems 3.10, 3.11
and 3.8; “Three-Layer Convergence” takes the non-composability of the three layers, us-
ing Theorems 4.1, 4.4 and 5.2. Each of the five later papers takes a different layer of the
theorems of this paper: isomorphism accounting takes Theorem 3.1, meta-level recording
takes Theorems 4.1 and 4.4, and conversion between layers takes Theorems 5.1 and 5.2.
Three open problems are listed below; none affects the validity of the proved conclu-
sions.
First, automatic naturality in non-thin categories. The “automatic naturality” of The-
orem 3.8 relies entirely on the source being a poset (at most one element per Hom set).
For categories with larger Hom sets the naturality squares must be checked one by one;
whether there is a class of “half-thin” categories in between (for instance where each Hom
set is a preorder or an equivalence relation) for which naturality can still be decided
pointwise is not discussed here.
Second, two-dimensionalisation. All theorems here are at the level of ordinary (one-
39

dimensional) categories; once “transformations between natural transformations” (2-
morphisms) are admitted, the two-dimensional versions of adjunctions and of the Yoneda
lemma require softification (pseudo-functors, bicategories). Whether that layer offers new
checkable criteria for “bookkeeping layer by layer” is open.
Third, reverse recovery of conditional stratification. Proposition 5.4 gives only the
one-way construction from consistent transition maps to the total poset. Conversely,
given a total poset E and an order-preserving projection p: E →B, when do compatible
transition maps exist such that (3) recovers exactly the order of E (as a cleavage of a
fibration)? In the poset case, if every fibre has a least element, that element can serve as
section; the general case needs a choice principle. A precise statement and proof exceed
the scope of this paper and are left open.
O
Symbol table and register of additional assertions
The symbol table lists symbol, meaning and first appearance: Hom(A, B), the set of
morphisms, Sec. 2.1; idA, the identity of A, Sec. 2.1; P ∗, the category of the poset P, Sec.
2.2; [Cop, Set], the functor category, Sec. 4.1 and Appendix H; hA, Hom(−, A): Cop →
Set, Sec. 4.1; Y , the Yoneda embedding A 7→hA, Sec. 4.3; Nat(F, G), the set of natural
transformations from F to G, Sec. 4.2; f ⊣g, f is the left adjoint of g, Sec. 5.1; ¯c,
a closure operator restricted to its fixed points, Appendix I; cl, int, g ◦f closure and
f ◦g interior, Appendix J; rb≤b′, the transition map of conditional stratification, Sec. 5.5.
Eleven entries; each can be checked at the section of first appearance.
Register of additional assertions (propositions and corollaries used for checking, not
among the ten main theorems):
Table O.1: Register of additional assertions: number, assertion, status and place.
no.
assertion
status
place
1
the induced map on iso classes is injective for full faithful F
proved cor.
Sec. 3.1
2
full and faithful functor bijects iso sets, reflects classes
proved cor.
Sec. 3.2
3
a poset functor is full and faithful if and only if it is an order
embedding
proved cor.
Sec. 3.3
4
pointwise F ≤G: unique natural map; iso iff F = G
proved cor.
Sec. 3.4
5
Nat(hA, hB) is in bijection with Hom(A, B)
proved cor.
Sec. 4.2
6
A ∼
= B if and only if hA ∼
= hB
proved cor.
Sec. 4.3
7
⌈·⌉⊣i ⊣⌊·⌋, and the reverse directions fail
proved check
Sec. 5.4
8
direct image of power sets ⊣preimage
proved example
Sec. 5.4
9
closure operators correspond to left adjoints of inclusions
proved prop.
App. I
10
an adjoint gives an order isomorphism on kernel–image
proved thm.
App. J
Ten rows. The tenth row records that this table registers only corollaries and proposi-
tions; the ten main theorems are registered in Table G.1 of Appendix G. The two tables
together cover all citable assertions of the paper.
40

P
Recomputation files, readings and hashes
Three recomputable items are submitted with the paper: the recomputation script
recheck-QQB.py, the readings ledger readings-QQB.csv, and the correspondence be-
tween readings and theorems of Table P.1. All three are pure standard-library implemen-
tations, and the last line printed by the script is ALL PASS when the check passes; every
row of the readings ledger names the theorem number it corresponds to, and readings
without a corresponding theorem are not entered.
Table P.1: Correspondence between readings and theorems. The values are output by actually
running the script, not entered by hand.
reading
value
theorem
reading of the value
n1_n3_posets
1/3/19
Thm. 3.11
labelled posets for n = 1, 2, 3; domain of the linearisation criterion
n1_n3_chains
1/2/6
Thm. 3.11
number of linear posets (chains) for n = 1, 2, 3
embed_mismatch
0
Thm. 3.11
targets Ln of size n; embedding exists iff P is a chain; 0 mismatches
nt_pairs
2954
Thm. 3.8
naturality checks, posets and monotone pairs (n ≤3: 1/34/2919)
The SHA256 prefixes (first twelve digits) of the two files are:
recheck-QQB.py
= 93C4B7BCDFFC (the recomputation script of the paper); readings-QQB.csv =
A50D75097AC1 (the readings ledger of the paper). A hash changes at the change of
a single character, so the prefixes can be used to check that the delivered files and the
recomputation files are the same version. The values of Table P.1 are produced by run-
ning the script, not filled in by hand; assertions not covered by the script never appear
in this table.
41
