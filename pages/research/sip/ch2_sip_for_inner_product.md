

# Streaming Interactive Proof for Inner Product

## 1. Problem Statement

Let

$$
a=(a_1,\ldots,a_u),\qquad b=(b_1,\ldots,b_u)
$$

be two frequency vectors over a finite field $\mathbb F_p$, where $u$ is the size of the universe.

The goal is to verify the inner product

$$
\operatorname{IP}(a,b)
=
\sum_{i=1}^{u}a_i b_i.
$$

The vectors are presented as streams of updates. An update to coordinate $i$ changes its frequency by some value $\delta$:

$$
a_i\leftarrow a_i+\delta.
$$

The verifier must process the streams in one pass using sublinear space. After the streams have been processed, it interacts with an all-powerful prover to verify the claimed inner product.

We want a protocol with:

- One-pass streaming access for the verifier.
- Small verifier space.
- Small communication between prover and verifier.
- Completeness for an honest prover.
- Soundness against a malicious prover.

## 2. Multilinear-Style Extension Through Lagrange Interpolation

Assume that

$$
u=\ell^d.
$$

We identify each index $i\in [u]$ with a point

$$
v(i)=(v_1,\ldots,v_d)\in[\ell]^d,
$$

using its base-$\ell$ representation.

For a frequency vector $a$, define its Lagrange extension:

$$
f_a(X_1,\ldots,X_d)
=
\sum_{v\in[\ell]^d}
a_v\chi_v(X_1,\ldots,X_d),
$$

where

$$
\chi_v(X_1,\ldots,X_d)
=
\prod_{j=1}^{d}\chi_{v_j}(X_j)
$$

and

$$
\chi_t(X)
=
\prod_{\substack{s\in[\ell]\\s\neq t}}
\frac{X-s}{t-s}.
$$

The key property is that, on the original evaluation domain,

$$
f_a(v)=a_v
\qquad
\text{for every }v\in[\ell]^d.
$$

We define $f_b$ in exactly the same way.

Consequently,

$$
\begin{aligned}
\operatorname{IP}(a,b)
&=\sum_{v\in[\ell]^d}a_vb_v\\
&=\sum_{v\in[\ell]^d}f_a(v)f_b(v).
\end{aligned}
$$

Thus, the inner product can be expressed as a sum of evaluations of the polynomial

$$
g(X_1,\ldots,X_d)=f_a(X_1,\ldots,X_d)f_b(X_1,\ldots,X_d).
$$

This is the crucial algebraic transformation.

## 3. Streaming Computation

The verifier chooses a random point

$$
r=(r_1,\ldots,r_d)\in\mathbb F_p^d
$$

before processing the streams.

It maintains two field elements:

$$
z_a=f_a(r),
\qquad
z_b=f_b(r).
$$

Suppose an update $(i,\delta)$ arrives in the stream for vector $a$. The verifier updates

$$
z_a
\leftarrow
z_a+\delta\chi_{v(i)}(r).
$$

Similarly, for an update to coordinate $i$ of vector $b$,

$$
z_b
\leftarrow
z_b+\delta\chi_{v(i)}(r).
$$

These updates are possible because the Lagrange extension is linear in the frequency values.

At the end of the streams, the verifier knows

$$
f_a(r)=z_a,
\qquad
f_b(r)=z_b,
$$

without storing either complete vector.

The verifier stores only the random point and the two evaluation accumulators, requiring $O(d)$ field words, apart from temporary computation.

## 4. Sum-Check Protocol

The prover claims that

$$
S=
\sum_{v\in[\ell]^d}
f_a(v)f_b(v)
$$

is the desired inner product.

The prover and verifier execute the Sum-Check protocol on

$$
g(X_1,\ldots,X_d)=f_a(X_1,\ldots,X_d)f_b(X_1,\ldots,X_d).
$$

The protocol has $d$ rounds.

### Round 1

The prover sends a univariate polynomial

$$
g_1(X_1)
=
\sum_{x_2,\ldots,x_d\in[\ell]}
g(X_1,x_2,\ldots,x_d).
$$

The verifier checks that

$$
\sum_{x_1\in[\ell]}g_1(x_1)=S.
$$

It then samples a random challenge $r_1\in\mathbb F_p$.

### Round $j$

For $j>1$, after receiving the previous challenge values

$$
r_1,\ldots,r_{j-1},
$$

the prover sends

$$
g_j(X_j)
=
\sum_{x_{j+1},\ldots,x_d\in[\ell]}
g(r_1,\ldots,r_{j-1},X_j,x_{j+1},\ldots,x_d).
$$

The verifier checks the consistency condition

$$
g_{j-1}(r_{j-1})
=
\sum_{x_j\in[\ell]}g_j(x_j),
$$

and samples a new random challenge $r_j$.

### Final Check

After the last round, the verifier checks

$$
g_d(r_d)
\stackrel{?}{=}
g(r_1,\ldots,r_d).
$$

Since

$$
g(r)=f_a(r)f_b(r),
$$

and the verifier computed both evaluations during streaming, the final check becomes

$$
\boxed{
g_d(r_d)\stackrel{?}{=}z_a z_b.
}
$$

The verifier can therefore check the prover's claim without storing the input vectors.

## 5. Degree and Complexity

Each Lagrange basis polynomial has degree at most $\ell-1$ in each variable.

Therefore,

$$
\deg_{X_j}(f_a)\leq \ell-1,
\qquad
\deg_{X_j}(f_b)\leq \ell-1.
$$

Since $g=f_af_b$,

$$
\boxed{
\deg_{X_j}(g)\leq 2(\ell-1).
}
$$

Each univariate message in the Sum-Check protocol therefore has degree at most $2(\ell-1)$, requiring $O(\ell)$ field elements to represent.

There are $d$ rounds, so the total communication is

$$
O(d\ell)
$$

field words.

The verifier stores:

- The random point $r$, consisting of $d$ field elements.
- The two streaming accumulators $z_a,z_b$.
- A constant number of univariate polynomials of degree $O(\ell)$.

Thus, its space complexity is

$$
O(d+\ell)
$$

field words.

Since $u=\ell^d$, choosing $\ell=2$ gives

$$
d=\log_2 u.
$$

Hence, for this choice,

$$
\boxed{
\text{Verifier space}=O(\log u)
}
$$

and

$$
\boxed{
\text{Communication}=O(\log u).
}
$$

These are word-complexity bounds. A field word may itself require $O(\log p)$ bits.

## 6. Soundness

The protocol relies on the soundness of Sum-Check.

If the prover's claimed sum is incorrect, then at some point it must provide a polynomial inconsistent with the true partial sum.

A random challenge detects such an inconsistency with probability controlled by the degree of the relevant polynomial.

For a polynomial of individual degree at most $2(\ell-1)$, the standard Sum-Check error bound is at most

$$
\frac{2d(\ell-1)}{p},
$$

under the usual assumptions of the protocol.

Thus, choosing a sufficiently large field makes the probability that a dishonest prover convinces the verifier small.

## 7. Why This Generalization Matters

The important idea is that the verifier does not need to compute the inner product directly while processing the stream.

Instead, it maintains evaluations of two extensions:

$$
f_a(r),\qquad f_b(r).
$$

The prover then uses Sum-Check to reduce a global sum over the entire universe