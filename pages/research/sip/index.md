# Streaming Interactive Proof for Self-Join Size ($F_2$)

## 1. Problem Statement

We study the **Self-Join Size problem**, also known as the **Second Frequency Moment** problem.

Let the universe be

$$
[u]=\{0,1,\ldots,u-1\}.
$$

The input is a stream of updates. Each update has the form

$$
(i,\delta),
$$

where $i\in[u]$ is an index and $\delta$ is an integer. The update changes the corresponding frequency:

$$
a_i \leftarrow a_i+\delta.
$$

Initially, all frequencies are zero. After processing the entire stream, we obtain the frequency vector

$$
a=(a_0,a_1,\ldots,a_{u-1}).
$$

The objective is to compute

$$
\boxed{
F_2(a)=\sum_{i=0}^{u-1}a_i^2.
}
$$

For example, consider the stream

```text
a, b, a, c, a, b
```

Its frequency vector is

$$
a=(3,2,1),
$$

and therefore

$$
F_2(a)=3^2+2^2+1^2=14.
$$

In the standard streaming model, computing $F_2$ exactly requires linear space in the universe size in general. The objective of a Streaming Interactive Proof (SIP) is to let a resource-limited Verifier check the answer with the help of a more powerful Prover, while making only one pass over the input stream.

The protocol studied here is from:

**Graham Cormode, Justin Thaler, and Ke Yi, "Verifying Computations with Streaming Interactive Proofs," PVLDB, 2012.**

Paper: https://www.vldb.org/pvldb/vol5/p025_grahamcormode_vldb2012.pdf

---

## 2. Streaming Interactive Proof Model

Both the Prover $P$ and the Verifier $V$ observe the input stream.

The Verifier:

- Reads the stream in one pass.
- Uses sublinear working memory.
- Has access to private randomness.
- Interacts with the Prover after observing the stream.

The Prover:

- Observes the same stream.
- Can perform substantially more computation.
- Sends messages intended to convince the Verifier of the claimed result.

The desired properties are:

### Completeness

An honest Prover must always convince the Verifier to accept the correct answer.

### Soundness

A dishonest Prover must have only a small probability of convincing the Verifier to accept an incorrect answer.

The main objective is to minimize:

- Verifier space complexity.
- Communication complexity.
- Number of interaction rounds.
- Verifier processing time.

The paper measures space and communication in **words**, where one word can represent quantities polynomial in the universe size $u$. Thus, its $O(\log u)$-word bound should not automatically be interpreted as an $O(\log u)$-bit bound.

---

## 3. Algebraic Representation of the Frequency Vector

Choose an integer parameter

$$
\ell\geq 2
$$

and assume, for simplicity, that

$$
u=\ell^d.
$$

We reinterpret the frequency vector as a $d$-dimensional array:

$$
a:[\ell]^d\rightarrow\mathbb F_p,
$$

where $\mathbb F_p$ is a finite field of prime order $p$.

Each original index is represented by its base-$\ell$ coordinates.

We define the Lagrange basis polynomial

$$
\chi_k(X)=
\prod_{\substack{j\in[\ell]\\j\neq k}}
\frac{X-j}{k-j}.
$$

It satisfies

$$
\chi_k(j)=
\begin{cases}
1 & j=k,\\
0 & j\neq k,
\end{cases}
\qquad j\in[\ell].
$$

For a multidimensional index

$$
v=(v_1,\ldots,v_d),
$$

define

$$
\chi_v(X_1,\ldots,X_d)
=
\prod_{j=1}^{d}\chi_{v_j}(X_j).
$$

The low-degree extension (LDE) of the frequency vector is

$$
\boxed{
f_a(X_1,\ldots,X_d)
=
\sum_{v\in[\ell]^d}
a_v\chi_v(X_1,\ldots,X_d).
}
$$

By construction,

$$
f_a(v)=a_v
\qquad
\text{for every }v\in[\ell]^d.
$$

The degree of $f_a$ in each variable is at most

$$
\ell-1.
$$

---

## 4. The Streaming Evaluation of the LDE

A direct evaluation of the entire LDE would require access to the full frequency vector. The key observation is that evaluating the LDE at a fixed point is a linear function of the input vector.

Before observing the stream, the Verifier privately chooses

$$
r=(r_1,\ldots,r_d)\in\mathbb F_p^d.
$$

Then

$$
f_a(r)
=
\sum_{v\in[\ell]^d}a_v\chi_v(r).
$$

Suppose an update

$$
(i,\delta)
$$

arrives. Let $v(i)$ denote the multidimensional representation of index $i$.

The Verifier updates a single accumulator:

$$
\boxed{
z\leftarrow z+\delta\chi_{v(i)}(r).
}
$$

Initially,

$$
z=0.
$$

After processing the entire stream,

$$
\boxed{z=f_a(r).}
$$

Thus, the Verifier does not need to store the frequency vector.

It only needs to retain:

- The random point $r$.
- The accumulator $z=f_a(r)$.

The paper establishes that this computation uses $O(d)$ words of space and $O(\ell d)$ field operations per update.

---

## 5. Why the Natural Polynomial Does Not Work

The target quantity is

$$
F_2(a)=\sum_{v\in[\ell]^d}a_v^2.
$$

A natural idea is to construct the LDE of the entry-wise squared vector:

$$
f_{a^2}(X)
=
\sum_{v\in[\ell]^d}a_v^2\chi_v(X).
$$

Then one could apply Sum-Check to $f_{a^2}$.

However, the Verifier cannot efficiently evaluate $f_{a^2}(r)$ in a streaming fashion.

The reason is that $a_v^2$ is nonlinear in the frequency-vector entries. The streaming update technique above relies on linearity.

The paper's key observation is to use a different polynomial:

$$
\boxed{
g(X_1,\ldots,X_d)=f_a(X_1,\ldots,X_d)^2.
}
$$

This polynomial is not generally equal to $f_{a^2}$ outside the original domain.

Nevertheless, on every original domain point $v\in[\ell]^d$,

$$
g(v)=f_a(v)^2=a_v^2.
$$

Consequently,

$$
\boxed{
F_2(a)=
\sum_{v\in[\ell]^d}g(v).
}
$$

Most importantly, the Verifier can evaluate $g$ at its random point:

$$
\boxed{
g(r)=f_a(r)^2=z^2.
}
$$

The Verifier has already computed $z=f_a(r)$ during the stream.

This is the central algebraic idea that makes the protocol possible.

---

## 6. The Interactive Sum-Check Protocol

The protocol uses the polynomial

$$
g(X_1,\ldots,X_d)=f_a(X_1,\ldots,X_d)^2.
$$

Since $f_a$ has degree at most $\ell-1$ in each variable,

$$
\boxed{
\deg_{X_i}(g)\leq2(\ell-1).
}
$$

The Verifier has already selected

$$
r=(r_1,\ldots,r_d)
$$

before observing the stream and has computed

$$
z=f_a(r).
$$

After the stream, the interaction proceeds in $d$ rounds.

### Round 1

The Prover sends a univariate polynomial $g_1(X_1)$, claiming that

$$
g_1(X_1)
=
\sum_{x_2,\ldots,x_d\in[\ell]}
g(X_1,x_2,\ldots,x_d).
$$

If this claim is correct, then

$$
\boxed{
F_2(a)=\sum_{x_1\in[\ell]}g_1(x_1).
}
$$

The Verifier checks that the sum of the polynomial over the domain equals the claimed result.

### Round $j>1$

The Verifier sends the previously selected challenge $r_{j-1}$.

The Prover responds with a polynomial $g_j(X_j)$, claiming that

$$
g_j(X_j)
=
\sum_{x_{j+1},\ldots,x_d\in[\ell]}
g(r_1,\ldots,r_{j-1},X_j,x_{j+1},\ldots,x_d).
$$

The Verifier checks the consistency relation

$$
\boxed{
g_{j-1}(r_{j-1})
\stackrel{?}{=}
\sum_{x_j\in[\ell]}g_j(x_j).
}
$$

The Verifier also checks that the degree of each message is at most

$$
2(\ell-1).
$$

### Final Round

After receiving $g_d(X_d)$, the Verifier checks

$$
\boxed{
g_d(r_d)\stackrel{?}{=}z^2.
}
$$

Recall that

$$
z=f_a(r),
$$

so

$$
z^2=g(r).
$$

If all checks pass, the Verifier accepts the Prover's claim.

The protocol therefore connects the claimed sum over the original domain to a polynomial evaluation that the Verifier independently computed during the stream.

---

## 7. Soundness Analysis

The Sum-Check protocol is based on the fact that a nonzero polynomial of bounded degree cannot have too many roots.

For a nonzero univariate polynomial $q(X)$ of degree at most $D$, the Schwartz-Zippel bound gives

$$
\Pr_{r\leftarrow\mathbb F_p}[q(r)=0]
\leq\frac{D}{p}.
$$

In Sum-Check, the Verifier checks consistency between successive polynomial messages at random points.

For a $d$-variate polynomial $g$, the standard Sum-Check soundness bound is

$$
\epsilon
\leq
\frac{\sum_{i=1}^{d}\deg_{X_i}(g)}{p}.
$$

Here,

$$
\deg_{X_i}(g)\leq2(\ell-1).
$$

Therefore,

$$
\epsilon
\leq
\frac{2d(\ell-1)}{p}.
$$

In particular, the paper states the simpler upper bound

$$
\boxed{
\epsilon\leq\frac{2\ell d}{p}.
}
$$

This is the error bound reported in Lemma 1 of the paper.

The analysis assumes the prescribed degree bounds and the protocol's randomness model.

---

## 8. Space and Communication Complexity

Each Prover message is a univariate polynomial of degree at most

$$
2(\ell-1).
$$

It can therefore be represented using

$$
2(\ell-1)+1=O(\ell)
$$

field elements.

There are $d$ rounds, so total communication is

$$
\boxed{
O(d\ell)\text{ field words}.
}
$$

The Verifier needs to retain:

- The random vector $r$, containing $d$ field elements.
- The value $f_a(r)$.
- A constant number of polynomial messages during verification.

Therefore, the Verifier's working space is

$$
\boxed{
O(d+\ell)\text{ words}.
}
$$

### Choosing $\ell=2$

If

$$
\ell=2,
$$

then

$$
u=2^d
$$

and

$$
d=\log_2u.
$$

Consequently,

$$
\text{Communication}=O(\log u)
$$

and

$$
\text{Verifier Space}=O(\log u)
$$

in the paper's word-based model.

The failure probability becomes

$$
\epsilon\leq\frac{4d}{p}
=
\frac{4\log_2u}{p}.
$$

The paper chooses a prime $p$ satisfying

$$
u\leq p\leq2u
$$

and assumes $F_2=O(p)$ for its stated analysis.

The field size can also be increased to reduce the failure probability while preserving the asymptotic space and communication bounds in the paper's model.

---

## 9. Parameter Trade-Off

The relation

$$
u=\ell^d
$$

implies

$$
d=\log_\ell u.
$$

Increasing $\ell$:

- Decreases the number of rounds.
- Increases the degree of the messages.
- Increases the communication per round.
- Increases the Verifier's polynomial-storage requirement.

For example, with $u=2^{20}$:

| Parameter | $\ell=2$ | $\ell=4$ |
|---|---:|---:|
| Universe size | $2^{20}$ | $2^{20}$ |
| Number of variables $d$ | 20 | 10 |
| Degree bound per variable | 2 | 6 |
| Number of rounds | 20 | 10 |
| Approximate prover polynomial coefficients | 40 | 60 |
| Simplified error bound | $80/p$ | $80/p$ |

The coefficient counts above use $d\cdot 2(\ell-1)$ as an illustrative communication measure; exact message encoding conventions may count the constant coefficient separately.

This example illustrates the trade-off between round complexity and communication.

---

## 10. Summary of the Protocol

| Component | Result |
|---|---|
| Problem | Self-Join Size / $F_2$ |
| Input representation | Frequency vector |
| Algebraic representation | Low-degree extension |
| Target polynomial | $g=f_a^2$ |
| Degree per variable | At most $2(\ell-1)$ |
| Streaming computation | $f_a(r)$ |
| Final verification value | $f_a(r)^2$ |
| Sum-Check rounds | $d=\log_\ell u$ |
| Communication | $O(d\ell)$ words |
| Verifier space | $O(d+\ell)$ words |
| Soundness error | At most $2\ell d/p$ |
| Setting $\ell=2$ | $O(\log u)$ space and communication |

## 11. Main Research Insight

The central insight is not merely the application of Sum-Check.

It is the careful choice of an algebraic representation that satisfies two requirements simultaneously:

1. On the original domain, it represents the desired computation.
2. At a random point, it can be evaluated by the Verifier during a single streaming pass.

The identity

$$
F_2(a)
=
\sum_{v\in[\ell]^d}f_a(v)^2
$$

provides the first property, while

$$
f_a(r)^2
$$

provides the second.

This gives a general design principle for Streaming Interactive Proofs:

> Find an algebraic representation of the target computation whose evaluation at a random point can be maintained incrementally while processing the input stream.

This principle will reappear in protocols for inner products, higher frequency moments, range-sum queries, and other streaming computations.

---

## Reference

Cormode, Graham, Justin Thaler, and Ke Yi.  
"Verifying Computations with Streaming Interactive Proofs."  
Proceedings of the VLDB Endowment, 2012.

PDF: https://www.vldb.org/pvldb/vol5/p025_grahamcormode_vldb2012.pdf