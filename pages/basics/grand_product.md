# Grand Product Arguments

## 1. Introduction: What Is a Grand Product Argument?

A Grand Product Argument is a cryptographic technique used to verify that two sequences contain the same elements, including their multiplicities, without requiring the verifier to check every element individually.

It is particularly useful in Plonkish proof systems, where it helps implement:

- Multiset checks
- Permutation checks
- Copy constraints
- Lookup arguments

The central idea is to transform a comparison between two sequences into an algebraic relation involving products.


## 2. Multiset Check

Suppose we are given two vectors:

$$
a=(a_1,\ldots,a_n), \qquad
b=(b_1,\ldots,b_n)
$$

We want to determine whether they contain exactly the same elements, including the number of occurrences of each element, regardless of their order.

In other words, we want to check whether they represent the same multiset.

### 2.1 The Basic Idea

Choose a random challenge:

$$
\gamma \in \mathbb{F}
$$

Then check whether:

$$
\prod_{i=1}^{n}(a_i+\gamma)=
\prod_{i=1}^{n}(b_i+\gamma)
$$

If the two multisets are equal, this equality always holds.

For example, consider:

$$
A=(2,5,7,9)
$$

$$
B=(9,2,7,5)
$$

For $\gamma=3$:

$$
\prod_i(a_i+\gamma)=
5\cdot8\cdot10\cdot12=
4800
$$

Similarly:

$$
\prod_i(b_i+\gamma)=
12\cdot5\cdot10\cdot8=
4800
$$

The products are equal, even though the elements appear in different orders.

Therefore, the product comparison is independent of the ordering of the elements.

### 2.2 Why Is the Random Challenge Necessary?

Could two different multisets produce the same product for a particular value of $\gamma$?

Yes.

Define the following polynomials:

$$
F_A(X)=\prod_{i=1}^{n}(a_i+X)
$$

$$
F_B(X)=\prod_{i=1}^{n}(b_i+X)
$$

Now define their difference:

$$
D(X)=F_A(X)-F_B(X)
$$

If the multisets are different, these two polynomials are different, so $D(X)$ is a nonzero polynomial.

Since both $F_A$ and $F_B$ are monic polynomials of degree $n$, their leading terms cancel. Consequently:

$$
\deg D\leq n-1
$$

The verifier chooses a random $\gamma$ and checks:

$$
D(\gamma)=0
$$

By the Schwartz-Zippel lemma:

$$
\Pr[D(\gamma)=0]
\leq
\frac{n-1}{|\mathbb{F}|}
$$

Thus, if the multisets are different, the probability that the verifier mistakenly accepts is small when the field is sufficiently large.

**Key insight:** Randomness makes it difficult for a dishonest prover to exploit a special point at which two different multisets happen to produce the same product.


## 3. From Products to Partial Products: The Grand Product Accumulator

The previous method describes the equality we want to verify, but computing the complete products directly may be expensive for the verifier.

Instead, we introduce an accumulator that tracks the ratio of the two products incrementally.

Define:

$$
Z_i=
\prod_{j=1}^{i-1}
\frac{a_j+\gamma}{b_j+\gamma}
$$

The initial value is:

$$
Z_1=1
$$

The accumulator is updated at each step:

$$
Z_{i+1}
\=\
Z_i\frac{a_i+\gamma}{b_i+\gamma}
$$

At the end:

$$
Z_{n+1}
\=\
\prod_{i=1}^{n}
\frac{a_i+\gamma}{b_i+\gamma}
$$

Therefore:

$$
Z_{n+1}=1
$$

if and only if the two products are equal, assuming the denominators are nonzero.

To avoid explicitly using division, we can rewrite the recurrence as:

$$
Z_i(a_i+\gamma)
=
(b_i+\gamma)Z_{i+1}
$$

This is an algebraic relation that can be checked without division.

### 3.1 A Note About Zero Denominators

The challenge $\gamma$ could equal $-b_i$ for some index $i$, making a denominator zero.

Since $\gamma$ is randomly sampled from a sufficiently large field, the probability of this happening is small. A protocol must account for this possibility in its soundness analysis or use an appropriate algebraic formulation.


## 4. Representing the Accumulator as a Polynomial

The accumulator is naturally defined as a sequence of values:

$$
Z_1,Z_2,\ldots,Z_{n+1}
$$

However, in a polynomial-based proof system, it is useful to represent these values using a polynomial.

Let:

$$
D=\langle g\rangle\subseteq\mathbb{F}^{*}\
$$

be a multiplicative subgroup of size $n$, where:

$$
g^n=1
$$

We interpolate the vectors $a$ and $b$ over this domain:

$$
\mathbf{a}(g^i)=a_i
$$

$$
\mathbf{b}(g^i)=b_i
$$

The prover constructs a polynomial $Z(X)$ whose evaluations represent the accumulator values.

In particular:

$$
Z(g)=1
$$

and:

$$
Z(g^i)=
\prod_{1\leq j<i}
\frac{a_j+\gamma}{b_j+\gamma}
$$

The accumulator recurrence can now be expressed as a polynomial identity:

$$
Z(X)(\mathbf{a}(X)+\gamma)=
(\mathbf{b}(X)+\gamma)Z(gX)
$$

### 4.1 Understanding the Polynomial Recurrence

Each component has a specific meaning:

- $Z(X)$: the accumulator at the current position.
- $Z(gX)$: the accumulator at the next position.
- $\mathbf{a}(X)+\gamma$: the next factor in the numerator.
- $\mathbf{b}(X)+\gamma$: the next factor in the denominator.

The recurrence ensures that the prover cannot choose arbitrary accumulator values. The values must follow the correct multiplicative update rule.

The protocol also enforces boundary conditions:

1. The accumulator must start at the correct initial value.
2. The accumulator must satisfy the required final condition.

Together, these conditions ensure that the complete product relation holds.

### 4.2 The Polynomial Constraints Used in the Paper

The paper expresses the initial condition using:

$$
L_1(X)(Z(X)-1)
\equiv 0
\pmod{Z_D(X)}
$$

It expresses the recurrence using:

$$
Z(X)(\mathbf{a}(X)+\gamma)
-
(\mathbf{b}(X)+\gamma)Z(gX)
\equiv 0
\pmod{Z_D(X)}
$$

Here:

- $L_1(X)$ is the Lagrange basis polynomial associated with the first domain element $g$.
- $Z_D(X)$ is the vanishing polynomial of the domain:

$$
Z_D(X)=\prod_{x\in D}(X-x)
$$

These congruences enforce the corresponding conditions over the evaluation domain.

At the final domain position, the cyclic shift wraps around because:

$$
g^n=1
$$

Consequently, the recurrence also connects the final position back to the initial position. This is how the terminal product condition is enforced.

The verifier does not need to evaluate every domain point individually. In the complete STARK-based protocol, polynomial consistency and degree constraints are checked through the polynomial IOP and FRI machinery.


## 5. Permutation Check

A multiset check alone is not sufficient to enforce Plonkish copy constraints.

Consider:

$$
f=(10,20,30)
$$

$$
h=(30,10,20)
$$

These vectors contain the same multiset of values, but their elements are arranged differently.

A basic multiset check cannot determine whether each value appears in the correct position.

However, copy constraints are about relationships between specific positions.

### 5.1 Adding Position Labels

To solve this problem, we attach a position-dependent random label to each value.

For the first vector, use:

$$
f_i+\beta i
$$

For the second vector, use:

$$
h_i+\beta\sigma(i)
$$

where:

- $\beta$ is a random challenge.
- $\sigma$ is the permutation that specifies the expected correspondence between positions.

For example, suppose:

$$
\sigma=(3,1,2)
$$

Then the intended permutation relationship is:

$$
h_1=f_3
$$

$$
h_2=f_1
$$

$$
h_3=f_2
$$

By combining values with their position labels, we make the multiset check sensitive to positional relationships.

The random challenge $\beta$ makes it unlikely that an incorrect value-position pairing will accidentally produce the same tagged multiset.

We can then apply the Grand Product Argument to the two tagged vectors.

**Key insight:** A plain multiset check verifies equality of values without considering their positions. Random position labels allow us to turn a positional permutation condition into a multiset equality check.

## 6. Summary

We have connected three important concepts:

### 6.1 Multiset Check

Checks whether two collections contain the same elements with the same multiplicities, regardless of ordering.

### 6.2 Grand Product Argument

Transforms the multiset comparison into a multiplicative relation, then expresses it as a recurrence involving an accumulator.

### 6.3 Permutation Check

Adds random position labels to the values so that the multiset check can enforce positional relationships.

These techniques are fundamental in Plonkish proof systems because they provide an algebraic way to enforce copy constraints and support lookup arguments.


## 7. What Comes Next?

The next topic is **Plookup**.

Plookup uses Grand Product techniques to prove that values in a witness column belong to an allowed lookup table.

This will show how the same algebraic machinery can be used not only for permutation checks, but also for lookup arguments.