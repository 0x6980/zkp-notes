

# Streaming Interactive Proofs for Higher Frequency Moments

## 1. Problem Statement

Let

$$
a=(a_1,a_2,\ldots,a_u)
$$

be a frequency vector over a universe of size $u$.

The $k$-th frequency moment is defined as

$$
\boxed{
F_k(a)=\sum_{i=1}^{u}a_i^k
}
$$

The input vector is presented as a stream of updates. An update $(i,\delta)$ modifies the corresponding frequency:

$$
a_i\leftarrow a_i+\delta.
$$

The goal is to verify a prover's claim about $F_k(a)$ while the verifier:

- Processes the stream in one pass.
- Uses sublinear memory.
- Communicates only a small amount of information with the prover.
- Rejects incorrect claims with high probability.

We will construct a Streaming Interactive Proof by combining Lagrange extensions with the Sum-Check protocol.

## 2. Constructing the Polynomial

Assume that

$$
u=\ell^d.
$$

We identify each index $i\in[u]$ with a point

$$
v(i)\in[\ell]^d.
$$

Let

$$
f_a(X_1,\ldots,X_d)
$$

be the Lagrange extension of the frequency vector $a$. It satisfies

$$
f_a(v)=a_v
\qquad
\text{for every }v\in[\ell]^d.
$$

Define the polynomial

$$
\boxed{
g(X_1,\ldots,X_d)=f_a(X_1,\ldots,X_d)^k.
}
$$

On the original evaluation domain,

$$
g(v)=f_a(v)^k=a_v^k.
$$

Therefore,

$$
\begin{aligned}
\sum_{v\in[\ell]^d}g(v)
&=
\sum_{v\in[\ell]^d}f_a(v)^k\\
&=
\sum_{v\in[\ell]^d}a_v^k\\
&=F_k(a).
\end{aligned}
$$

Thus, verifying the $k$-th frequency moment is equivalent to verifying the sum

$$
\boxed{
F_k(a)=\sum_{v\in[\ell]^d}g(v).
}
$$

This allows us to use Sum-Check.

## 3. The Streaming Phase

Before processing the stream, the verifier samples a random point

$$
r=(r_1,\ldots,r_d)\in\mathbb F_p^d.
$$

It maintains a single field element:

$$
z=f_a(r).
$$

For each update $(i,\delta)$, the verifier performs

$$
z\leftarrow z+\delta\chi_{v(i)}(r),
$$

where $\chi_{v(i)}$ is the corresponding Lagrange basis polynomial.

After processing the entire stream,

$$
\boxed{
z=f_a(r).
}
$$

The verifier does not need to store the complete frequency vector.

Importantly, it maintains $f_a(r)$, not $f_a(r)^k$. The nonlinear operation is deferred until the final verification step.

## 4. The Sum-Check Phase

After the stream ends, the prover claims that

$$
S=F_k(a).
$$

The prover and verifier run Sum-Check on

$$
g(X_1,\ldots,X_d)=f_a(X_1,\ldots,X_d)^k.
$$

The protocol proceeds through $d$ rounds.

In the first round, the prover sends

$$
g_1(X_1)
=
\sum_{x_2,\ldots,x_d\in[\ell]}
g(X_1,x_2,\ldots,x_d).
$$

The verifier checks

$$
\sum_{x_1\in[\ell]}g_1(x_1)=S
$$

and samples a random challenge $r_1$.

In each subsequent round $j$, the prover sends

$$
g_j(X_j)
=
\sum_{x_{j+1},\ldots,x_d\in[\ell]}
g(r_1,\ldots,r_{j-1},X_j,x_{j+1},\ldots,x_d).
$$

The verifier checks the consistency equation

$$
g_{j-1}(r_{j-1})
=
\sum_{x_j\in[\ell]}g_j(x_j)
$$

and samples the next random challenge.

After $d$ rounds, the verifier reaches the final point

$$
r=(r_1,\ldots,r_d).
$$

## 5. Final Verification

The final Sum-Check condition is

$$
g_d(r_d)\stackrel{?}{=}g(r).
$$

By definition,

$$
g(r)=f_a(r)^k.
$$

The verifier has maintained

$$
z=f_a(r)
$$

during the stream.

Therefore, the final check is

$$
\boxed{
g_d(r_d)\stackrel{?}{=}z^k.
}
$$

The verifier can now check the prover's global claim using only its small streaming state.

## 6. Degree Analysis

The Lagrange extension has individual degree at most

$$
\deg_{X_j}(f_a)\leq \ell-1.
$$

Since

$$
g=f_a^k,
$$

we obtain

$$
\boxed{
\deg_{X_j}(g)\leq k(\ell-1).
}
$$

Consequently, each univariate polynomial sent by the prover has degree at most $k(\ell-1)$, and requires $O(k\ell)$ field elements to represent.

There are $d$ rounds, so the total communication is

$$
\boxed{
O(dk\ell)
}
$$

field words.

## 7. Verifier Complexity

The verifier maintains:

- The random point $r$, containing $d$ field elements.
- The streaming accumulator $z=f_a(r)$.
- A constant number of univariate polynomials during Sum-Check.

Thus, its space complexity is

$$
\boxed{
O(d+k\ell)
}
$$

field words.

For the common choice $\ell=2$,

$$
d=\log_2 u.
$$

Hence,

$$
\text{Communication}=O(k\log u)
$$

and

$$
\text{Space}=O(\log u+k).
$$

When $k$ is a fixed constant, both become

$$
\boxed{
O(\log u).
}
$$

These are word-complexity bounds, not bit-complexity bounds.

## 8. Soundness

The individual degree of the polynomial is at most $k(\ell-1)$.

The standard Sum-Check soundness bound therefore gives

$$
\boxed{
\epsilon\leq
\frac{dk(\ell-1)}{p},
}
$$

where $p$ is the field size.

For $\ell=2$,

$$
\epsilon\leq\frac{kd}{p}
=
O\left(\frac{k\log u}{p}\right).
$$

A sufficiently large field makes the soundness error small.

If the desired output is an integer rather than a field element, the field modulus must also be large enough to avoid ambiguity caused by modular reduction. For nonnegative frequencies, a sufficient condition for recovering the exact value is

$$
p>F_k(a).
$$

For signed frequencies, an appropriate bound on the absolute value of the integer result is needed.

## 9. The General Design Pattern

The protocol illustrates a reusable approach:

1. Express the desired statistic as a sum over a structured domain.
2. Construct a low-degree polynomial whose values on that domain encode the desired terms.
3. Maintain a random evaluation of the underlying data polynomial during streaming.
4. Use Sum-Check to reduce the global sum to one random evaluation.
5. Verify the final evaluation using the streaming state.

For frequency moments, the central identity is

$$
F_k(a)=\sum_{v\in[\ell]^d}f_a(v)^k.
$$

The verifier maintains only $f_a(r)$, while the prover uses Sum-Check to establish the claimed sum.

This is why higher frequency moments can be verified without storing the entire frequency vector.

