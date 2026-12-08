

# General Polynomial Functions of Frequency Vectors in Streaming Interactive Proofs

## 1. From Frequency Moments to General Polynomial Functions

Let

$$
a=(a_1,\ldots,a_u)
$$

be a frequency vector over a universe of size $u$.

Previously, we considered the $k$-th frequency moment:

$$
F_k(a)=\sum_{i=1}^{u}a_i^k.
$$

We can generalize this problem by considering an arbitrary univariate polynomial

$$
P(X)=c_0+c_1X+\cdots+c_kX^k.
$$

Our goal is to verify

$$
\boxed{
Q(a)=\sum_{i=1}^{u}P(a_i).
}
$$

Expanding the expression gives

$$
Q(a)
=
uc_0+c_1F_1(a)+c_2F_2(a)+\cdots+c_kF_k(a).
$$

Thus, this problem includes arbitrary linear combinations of frequency moments.

## 2. Constructing the Target Polynomial

Assume that

$$
u=\ell^d.
$$

Let

$$
f_a(X_1,\ldots,X_d)
$$

be the Lagrange extension of the frequency vector, satisfying

$$
f_a(v)=a_v
\qquad
\text{for every }v\in[\ell]^d.
$$

Define

$$
\boxed{
g(X_1,\ldots,X_d)=P(f_a(X_1,\ldots,X_d)).
}
$$

On the original evaluation domain,

$$
g(v)=P(f_a(v))=P(a_v).
$$

Therefore,

$$
\boxed{
Q(a)=\sum_{v\in[\ell]^d}g(v).
}
$$

The original problem has now been transformed into a polynomial summation problem, which can be verified using Sum-Check.

### Example

Consider

$$
P(X)=X^3+2X^2+5X.
$$

The target quantity is

$$
Q(a)=\sum_{i=1}^{u}(a_i^3+2a_i^2+5a_i).
$$

The corresponding multivariate polynomial is

$$
g(X_1,\ldots,X_d)
=
f_a(X_1,\ldots,X_d)^3
+
2f_a(X_1,\ldots,X_d)^2
+
5f_a(X_1,\ldots,X_d).
$$

Hence,

$$
Q(a)=\sum_{v\in[\ell]^d}g(v).
$$

## 3. Streaming Phase

Before processing the stream, the verifier samples

$$
r=(r_1,\ldots,r_d)\in\mathbb F_p^d.
$$

It maintains

$$
z=f_a(r).
$$

For every update $(i,\delta)$, it performs

$$
z\leftarrow z+\delta\chi_{v(i)}(r).
$$

At the end of the stream,

$$
z=f_a(r).
$$

Consequently, the verifier can compute

$$
P(z)=P(f_a(r))=g(r).
$$

The final Sum-Check verification condition is therefore

$$
\boxed{
g_d(r_d)\stackrel{?}{=}P(z).
}
$$

The verifier does not need to store the complete frequency vector.

## 4. Degree and Complexity

Suppose

$$
\deg(P)=k.
$$

Since

$$
\deg_{X_j}(f_a)\leq\ell-1,
$$

we have

$$
\boxed{
\deg_{X_j}(g)\leq k(\ell-1).
}
$$

Thus, each Sum-Check message has $O(k\ell)$ field elements, and there are $d$ rounds.

The total communication is

$$
\boxed{
O(dk\ell)
}
$$

field words.

The verifier stores the random point, the streaming evaluation, and a constant number of univariate polynomials. Its space complexity is

$$
\boxed{
O(d+k\ell)
}
$$

field words.

For $\ell=2$, we have $d=\log_2u$, giving

$$
\text{Communication}=O(k\log u)
$$

and

$$
\text{Space}=O(\log u+k).
$$

For constant $k$, both are logarithmic in the universe size.

## 5. Polynomial Functions of Multiple Frequency Vectors

The same construction works for multiple frequency vectors.

Let

$$
a^{(1)},a^{(2)},\ldots,a^{(m)}
$$

be $m$ frequency vectors, and let

$$
P(X_1,\ldots,X_m)
$$

be a multivariate polynomial.

Consider the query

$$
\boxed{
Q(a^{(1)},\ldots,a^{(m)})
=
\sum_{i=1}^{u}
P(a_i^{(1)},\ldots,a_i^{(m)}).
}
$$

For each vector, construct its Lagrange extension:

$$
f_1(X),f_2(X),\ldots,f_m(X).
$$

Define the target polynomial

$$
\boxed{
g(X)=P(f_1(X),\ldots,f_m(X)).
}
$$

On the evaluation domain,

$$
g(v)=P(a_v^{(1)},\ldots,a_v^{(m)}).
$$

Therefore,

$$
Q(a^{(1)},\ldots,a^{(m)})
=
\sum_{v\in[\ell]^d}g(v).
$$

### Streaming State

The verifier samples a random point $r$ and maintains

$$
z_j=f_j(r)
\qquad
1\leq j\leq m.
$$

Each update to vector $a^{(j)}$ updates only its corresponding accumulator.

At the end of the streams, the verifier knows

$$
z_j=f_j(r).
$$

The final check becomes

$$
\boxed{
g_d(r_d)\stackrel{?}{=}P(z_1,\ldots,z_m).
}
$$

If the total degree of $P$ is $k$, then the individual degree of $g$ is at most $k(\ell-1)$.

For fixed $m$ and $k$, the verifier retains logarithmic space when $\ell=2$.

## 6. An Important Limitation

The construction above directly handles queries of the form

$$
Q(a^{(1)},\ldots,a^{(m)})
=
\sum_{i=1}^{u}
P(a_i^{(1)},\ldots,a_i^{(m)}).
$$

The polynomial $P$ is applied independently at each coordinate, and the results are then summed.

Not every polynomial function of the entire frequency vector has this form.

For example,

$$
R(a)=\sum_{i\neq j}a_i a_j
$$

contains interactions between different coordinates.

However, this particular expression can be rewritten as

$$
R(a)=
\left(\sum_i a_i\right)^2-\sum_i a_i^2.
$$

This illustrates an important point: before designing a SIP, we should examine whether the desired query can be algebraically decomposed into statistics that admit efficient streaming verification.

The existence of a polynomial expression alone does not guarantee that the simple construction above is sufficient.

## 7. Range-Sum as an Inner Product

Consider the range-sum query

$$
\operatorname{RangeSum}(L,R)
=
\sum_{i=L}^{R}a_i.
$$

Define an indicator vector

$$
b_i=
\begin{cases}
1 & \text{if }L\leq i\leq R,\\
0 & \text{otherwise}.
\end{cases}
$$

Then

$$
\begin{aligned}
\operatorname{IP}(a,b)
&=\sum_{i=1}^{u}a_ib_i\\
&=\sum_{i=L}^{R}a_i.
\end{aligned}
$$

Therefore,

$$
\boxed{
\operatorname{RangeSum}(L,R)=\operatorname{IP}(a,b).
}
$$

A range-sum query can consequently be verified using the inner-product SIP.

### Example

Let

$$
a=(3,2,5,1,4,2)
$$

and consider the range $[2,4]$.

The indicator vector is

$$
b=(0,1,1,1,0,0).
$$

Thus,

$$
\begin{aligned}
\operatorname{RangeSum}(2,4)
&=3(0)+2(1)+5(1)+1(1)+4(0)+2(0)\\
&=8.
\end{aligned}
$$

The indicator vector is determined by the query itself, so the verifier does not need to store it as a separate input stream. Its required extension evaluation can be computed from the range description.

## 8. The General Design Pattern

The constructions in this chapter share a common structure:

1. Express the target query as a sum over a structured domain.
2. Construct a low-degree polynomial whose evaluations encode the terms of the sum.
3. Maintain random evaluations of the underlying data extensions during streaming.
4. Use Sum-Check to reduce the global