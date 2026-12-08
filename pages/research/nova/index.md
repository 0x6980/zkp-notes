# Nova Paper: Research Summary Table

**Source:** [Nova: Recursive Zero-Knowledge Arguments from Folding Schemes](https://eprint.iacr.org/2021/370).

**Interpretation note:** Items below summarize claims and definitions in Nova article. The **My Research Ideas** row is my own analysis and is not presented as an explicit claim by the authors. Where the paper gives several complexity layers, they are kept separate rather than collapsed into one number.

| Item | Summary from the article |
|---|---|
| **Paper Title** | **Nova: Recursive Zero-Knowledge Arguments from Folding Schemes**. |
| **Year / Venue** | **2021.** |
| **Research Problem** | The paper addresses efficient **incrementally verifiable computation (IVC)**: enabling a prover to produce proofs that a long-running computation has been executed correctly, step by step, while allowing efficient verification of any prefix. The motivation is that prior SNARK-based IVC approaches require a SNARK at each incremental step and require the verifier circuit to perform expensive or partial SNARK verification. Nova instead seeks to defer and accumulate the underlying NP instances through a simpler folding primitive. [Paper pp. 0–3] |
| **Main Contribution** | The authors introduce **folding schemes**, a weaker primitive than an argument of knowledge that reduces checking two related instances to checking one folded instance. They construct a folding scheme for relaxed R1CS, derive an IVC scheme from it, and give succinct zero-knowledge proofs of knowledge of a valid IVC proof. The paper claims constant recursion overhead, a prover dominated by two multiexponentiations per step, no trusted setup, and no FFT requirement. [Paper pp. 0–4, 13–16, 20–27] |
| **Mathematical Technique** | The core relation is **relaxed R1CS** over a finite field $\mathbb{F}$. For sparse matrices $A,B,C\in\mathbb{F}^{m\times m}$, an instance $(E,u,x)$ and witness $W$ satisfy: $(A Z)\circ(B Z)=u(C Z)+E,$ where $Z=(W,x,u)$ and $\circ$ is the Hadamard product. Two instances are folded using a random challenge $r\in\mathbb{F}$:$u=u_1+r u_2,\qquad x=x_1+r x_2,\qquad W=W_1+rW_2,$ and $E=E_1+rT+r^2E_2,$ where $T=AZ_1\circ BZ_2+AZ_2\circ BZ_1-u_1CZ_2-u_2CZ_1.$ To avoid revealing witnesses, the protocol uses hiding, additively homomorphic commitments to $W$ and $E$. The construction is completed with vector/polynomial commitments and inner-product arguments: Pedersen commitments with Bulletproofs (**PC_BP**) under DLOG, or a two-tier matrix commitment with Dory (**PC_Dory**) under SXDH. Public-coin interaction can be made non-interactive using Fiat–Shamir in the random-oracle model. [Paper pp. 13–15, 25–27] |
| **Security Model** | The folding protocol is described as **public-coin**, constant-round, perfectly complete, knowledge-sound, and zero-knowledge. Non-interactive security is obtained through the Fiat–Shamir transform and is analyzed in the **random oracle model (ROM)**. The paper says that replacing the random oracle with a concrete hash function gives only a heuristic standard-model security argument. The auxiliary zkSNARK’s zero-knowledge guarantee has an additional restriction: the IVC proof $\Pi$ must be honestly randomized, formalized through a restriction on how the adversary samples the instance–witness pair. [Paper pp. 2, 8–11, 15–16, 20–21] |
| **Assumptions** | 1. A finite field $\mathbb{F}$ with $|\mathbb{F}|=2^{\Theta(\lambda)}$. 2. A hiding, binding, succinct, additively homomorphic vector-commitment scheme with constant-size commitments to vectors of the relevant dimension. 3. **DLOG hardness** for the Pedersen/Bulletproofs instantiation (**PC_BP**). 4. Alternatively, **SXDH hardness** for the Dory-based instantiation (**PC_Dory**). 5. The random-oracle assumption for the non-interactive Fiat–Shamir version; concrete-hash-function instantiation is only heuristic in the standard model. 6. The relaxed-R1CS instances being folded have the same R1CS structure, i.e., the same coefficient matrices. [Paper pp. 2, 6–8, 13–15, 26–27] |
| **Prover Complexity** | **Folding scheme:** $O_\lambda(N)$ work for $N$-sized relaxed-R1CS instances. **IVC step:** dominated by two multiexponentiations of size approximately $|F|$. **Polynomial/zkSNARK layer:** generally $O_\lambda(n)$ for the prover, where $n$ is the number of nonzero matrix entries; the optimized non-interactive zero-knowledge argument in Corollary 2 is stated as $O(n)+O_\lambda(m)$. The paper also states that producing the succinct zero-knowledge proof of a valid IVC proof costs $O_\lambda(|F|)$. [Paper pp. 2–4, 26–27, 45] |
| **Verifier Complexity** | **Folding scheme:** $O_\lambda(1)$ work. **IVC proof verification:** $O_\lambda(|F|)$. **Succinct proof layer:** verification is either $O_\lambda(\log |F|)$ or $O_\lambda(|F|)$ depending on the commitment scheme. For the zkSNARK built from PC_BP, the stated verifier cost is $O_\lambda(n)$; for PC_Dory, the paper states $O_\lambda(\log n)$ in Corollary 1. Corollary 2 states verifier time $n+O_\lambda(m)$. [Paper pp. 2–4, 26–27, 45] |
| **Limitations** | **Author-stated limitations/caveats:** (1) Nova’s base IVC proof is not itself zero-knowledge and does not hide witnesses associated with individual computation steps. (2) The standard-model instantiation obtained by replacing the random oracle with a concrete hash function is supported only heuristically. (3) Zero-knowledge for the auxiliary zkSNARK requires the IVC proof $\Pi$ to be honestly randomized, expressed as an adversary restriction. (4) Proof compression adds prover overhead; the paper gives an example of up to approximately $2\times$ overhead when compressing every roughly 24 steps, while less frequent compression lowers the overhead. (5) Verifying a compressed proof is reported as approximately $2\times$ more costly than verifying a significantly longer uncompressed IVC proof. [Paper pp. 3–4, 15–16, 20–21] |
| **Open Questions** | **Explicitly stated by the authors:** construct a genuinely **zero-knowledge IVC scheme**, rather than relying on an auxiliary zkSNARK to prove knowledge of a valid non-zero-knowledge IVC proof. The article does not, in the extracted conclusion, present a longer enumerated list of open problems. The heuristic standard-model security and the honest-randomization qualification are important unresolved concerns, but they are listed here as technical gaps/caveats rather than being attributed as explicit author-stated open questions unless the paper says so. [Paper p. 16; caveats pp. 15, 20–21] |
| **My Research Ideas** | **These are proposed directions, not claims made by the authors:** (1) Design a native zero-knowledge IVC whose recursively maintained state hides step witnesses without requiring an auxiliary zkSNARK wrapper. (2) Develop a standard-model non-interactive folding scheme with a reduction that avoids treating the hash function as an ideal random oracle. (3) Remove or weaken the honest-randomization requirement for zero-knowledge of the compressed proof, possibly by designing simulatable proof randomization that remains secure for adversarially generated IVC proofs. (4) Optimize the compression schedule and commitment choice jointly to minimize total prover time, verifier time, and proof size under realistic circuit and field parameters. (5) Analyze multi-prover, adaptive, and maliciously coordinated settings rather than focusing only on the single-prover use case emphasized by the paper. (6) Provide tighter concrete security and implementation analyses for the DLOG- and SXDH-based instantiations, including group-operation counts, memory use, and recursion depth limits. |


# Nova: Architecture Overview and a Complete Fibonacci Example

## 1. What Problem Does Nova Solve?

Suppose we have a long computation consisting of many sequential steps.

Examples include:

- A virtual machine executing millions of instructions.
- A financial application processing thousands of transactions.
- An iterative computation repeatedly applying the same function.

We want to prove that all computation steps were executed correctly without requiring the verifier to re-execute the entire computation.

We can model the computation as:

$$
z_{i+1}=F(z_i,w_i)
$$

where:

- $z_i$ is the state at step $i$.
- $w_i$ is the auxiliary input or witness required for that step.
- $F$ is the state-transition function, also called the step function.

At the end, we want to establish that:

$$
z_n=F(F(\cdots F(z_0,w_0),w_1)\cdots,w_{n-1})
$$

without making the verifier execute every step again.

The central idea behind Nova is:

**Instead of generating a new SNARK at every step and verifying the previous proof inside the next step, Nova uses folding to incrementally combine multiple R1CS instances into a single running instance.**

---

## 2. The Main Components of Nova

### 2.1. Step Circuit

The Step Circuit defines the computation performed at one step.

For example, consider Fibonacci:

$$
(a_{i+1},b_{i+1})=(b_i,a_i+b_i)
$$

The Step Circuit must enforce:

$$
a_{i+1}=b_i
$$

$$
b_{i+1}=a_i+b_i
$$

These relations are represented as R1CS constraints.

An important point is that the Step Circuit describes only one computation step, not the entire multi-step computation.

### 2.2. R1CS and Relaxed R1CS

A standard R1CS instance satisfies:

$$
(AZ)\circ(BZ)=CZ
$$

However, folding two ordinary R1CS instances does not directly produce another ordinary R1CS instance because cross terms appear when combining their assignments.

Nova therefore uses Relaxed R1CS:

$$
\boxed{
(AZ)\circ(BZ)=u(CZ)+E
}
$$

where:

- $u$ is a scalar.
- $E$ is a slack or error vector.

Standard R1CS is a special case:

$$
u=1,\qquad E=0
$$

Relaxed R1CS provides the algebraic structure needed for folding.

### 2.3. Folding Scheme (NIFS)

Suppose we have two instances:

$$
U_1=(u_1,Z_1,E_1,\ldots)
$$

$$
U_2=(u_2,Z_2,E_2,\ldots)
$$

Nova combines them using a random challenge $r$.

At the level of the main vectors:

$$
Z=Z_1+rZ_2
$$

$$
u=u_1+ru_2
$$

The folded slack vector is:

$$
E=E_1+rT+r^2E_2
$$

where $T$ is the appropriate cross-term vector:

$$
T=
AZ_1\circ BZ_2+
AZ_2\circ BZ_1
-u_1CZ_2-u_2CZ_1
$$

The result is:

$$
\boxed{
U=\operatorname{Fold}(U_1,U_2;r)
}
$$

In the actual Nova construction, instances are committed, and NIFS also handles the relevant commitments and cross-term messages.

An essential distinction:

**Nova does not fold the computation states themselves. It folds the algebraic instances associated with the computations.**

### 2.4. Augmented Circuit

The Augmented Circuit plays an important role in connecting consecutive steps.

It is more than just the Step Circuit. In addition to executing one computation step, it enforces the connection with the previous step and checks the relevant folding update.

Conceptually, it performs the following tasks:

1. Receives the previous state.
2. Executes the Step Circuit to produce the next state.
3. Checks the connection with the previous running instance.
4. Constrains the verifier-side computation of NIFS.
5. Produces new public information used to connect the next iteration.

A hash of important step information is also used for chaining. Conceptually, one can write:

$$
x_{i+1}
=
H(vk,i+1,z_0,z_{i+1},U_{i+1})
$$

The hash alone does not establish computational correctness. Algebraic correctness comes from folding and the constraints enforced by the Augmented Circuit.

### 2.5. IVC and Repeated Folding

At each step, we obtain a new instance corresponding to the current computation step.

We fold it with the previous running instance:

$$
U_{i+1}=\operatorname{Fold}(U_i,u_i;r_i)
$$

where:

- $U_i$ is the running relaxed instance obtained from previous steps.
- $u_i$ is the new instance corresponding to the current step.
- $r_i$ is the random folding challenge.

After repeating this process, we have a running instance that carries an algebraically aggregated representation of the previous computation steps.

### 2.6. Decider

At the end, we still need a final proof that can be presented to a verifier.

This is the role of the Decider.

In the original Nova construction, the last instance associated with the current step is also folded with the running instance. Spartan is then used to prove the validity of the final relaxed R1CS instance:

$$
\pi_{\mathrm{dec}}
=
\operatorname{Spartan.Prove}(U',W')
$$

The verifier checks the final proof to establish the validity of the aggregated computation.

The roles can be summarized as follows:

| Component | Responsibility |
|---|---|
| Step Circuit | Defines one computation step |
| R1CS | Expresses the computation as algebraic constraints |
| Relaxed R1CS | Provides the algebraic structure needed for folding |
| NIFS | Combines two instances |
| Augmented Circuit | Executes a step and constrains chaining and folding |
| IVC | Repeats folding across sequential steps |
| Decider | Produces the final verifiable proof |

---

## 3. A Complete Fibonacci Example

Now let's follow a small computation step by step.

### 3.1. Define the Computation

Consider the Fibonacci sequence:

$$
1,1,2,3,5,8,13,\ldots
$$

We represent the state as a pair:

$$
z_i=(a_i,b_i)
$$

The transition function is:

$$
\boxed{
F((a_i,b_i))=(b_i,a_i+b_i)
}
$$

The initial state is:

$$
z_0=(1,1)
$$

Therefore:

$$
\begin{aligned}
z_1&=(1,2)\\
z_2&=(2,3)\\
z_3&=(3,5)\\
z_4&=(5,8)\\
z_5&=(8,13)
\end{aligned}
$$

So far, we have only performed an ordinary Fibonacci computation.

Nova must prove that all five transitions were executed correctly.

### 3.2. Construct the Step Circuit

For each execution, consider the circuit inputs:

$$
(a,b,a',b')
$$

where:

- $a,b$ are the previous state.
- $a',b'$ are the new state.

The circuit enforces two constraints:

$$
\boxed{a'=b}
$$

$$
\boxed{b'=a+b}
$$

For the first step:

$$
(a,b)=(1,1)
$$

$$
(a',b')=(1,2)
$$

The constraints hold:

$$
1=1
$$

$$
2=1+1
$$

For the second step:

$$
(a,b)=(1,2)
$$

$$
(a',b')=(2,3)
$$

Again:

$$
2=2
$$

$$
3=1+2
$$

The same Step Circuit is used at every iteration. Only its input and output values change.

### 3.3. Each Step Has a Witness

To execute the Step Circuit, the prover supplies the required variable assignments.

For example, the witness for the first step contains the values needed for the corresponding R1CS assignment:

$$
W_0=(1,1,1,2,\ldots)
$$

The witness for the second step is:

$$
W_1=(1,2,2,3,\ldots)
$$

The ellipsis represents any additional auxiliary variables required by the R1CS representation.

Thus, each step is a separate execution of the Step Circuit, with its corresponding instance and witness.

### 3.4. The First Folding Operation

Now we reach the central part of Nova.

Let $u_0$ denote the first instance corresponding to the Step Circuit execution.

This is a valid standard R1CS instance:

$$
u_0:\quad (AZ_0)\circ(BZ_0)=CZ_0
$$

At the beginning, Nova has a simple valid initial running instance:

$$
U_0=U_\perp
$$

This serves as the base instance for the relaxed R1CS folding process.

NIFS receives:

$$
U_0,\quad u_0
$$

and folds them:

$$
\boxed{
U_1=\operatorname{Fold}(U_0,u_0;r_0)
}
$$

The result is a new running relaxed instance.

Notice that $U_1$ is not merely the instance for the first computation step. It is the result of folding the base instance with the first step instance.

### 3.5. The Second Step

Now execute the Step Circuit for the next state:

$$
(1,2)\longrightarrow(2,3)
$$

This execution produces a new instance:

$$
u_1
$$

We fold it with the previous running instance:

$$
\boxed{
U_2=\operatorname{Fold}(U_1,u_1;r_1)
}
$$

At this point, $U_2$ represents the aggregation of the first and second step instances.

### 3.6. Continue the Process

The same procedure is repeated:

| Step | State transition | Running instance update |
|---|---|---|
| 1 | $(1,1)\rightarrow(1,2)$ | $U_1=\operatorname{Fold}(U_0,u_0;r_0)$ |
| 2 | $(1,2)\rightarrow(2,3)$ | $U_2=\operatorname{Fold}(U_1,u_1;r_1)$ |
| 3 | $(2,3)\rightarrow(3,5)$ | $U_3=\operatorname{Fold}(U_2,u_2;r_2)$ |
| 4 | $(3,5)\rightarrow(5,8)$ | $U_4=\operatorname{Fold}(U_3,u_3;r_3)$ |
| 5 | $(5,8)\rightarrow(8,13)$ | $U_5=\operatorname{Fold}(U_4,u_4;r_4)$ |

After five iterations, we have a running instance:

$$
\boxed{U_5}
$$

This is the running relaxed instance obtained by aggregating the five Step Circuit executions, together with the initial base instance.

The table is a conceptual representation. In the actual implementation, every iteration also manages witnesses, commitments, folding messages, and the computations enforced by the Augmented Circuit.

### 3.7. What Does the Augmented Circuit Do in This Example?

A natural question arises:

**What guarantees that the second step actually starts from the output of the first step?**

For example, what prevents the prover from doing this?

First step:

$$
(1,1)\rightarrow(1,2)
$$

But instead of using $(1,2)$, the prover supplies a different input for the next step:

$$
(100,200)\rightarrow(200,300)
$$

If we verify each step independently, both executions might satisfy the Step Circuit. However, they do not form one continuous computation.

This is where the Augmented Circuit becomes important.

In addition to executing the Step Function, it checks the connection between consecutive states and the update of the running instance.

Conceptually:

$$
z_{i+1}=F(z_i,w_i)
$$

and simultaneously:

$$
U_{i+1}=\operatorname{NIFS.V}(vk,U_i,u_i,\bar T_i)
$$

where:

- $\bar T_i$ is the folding message constructed by the prover.
- $\operatorname{NIFS.V}$ represents the verifier-side folding computation.
- $U_{i+1}$ is the updated running instance.

The verifier-side folding computation is constrained inside the Augmented Circuit. Therefore, the prover cannot simply introduce an arbitrary running instance.

The hash output of each step also helps connect and bind the relevant public information across iterations.

There are therefore two distinct kinds of chaining:

1. **State chaining:** The next step must use the output of the previous step.
2. **Instance chaining:** The new running instance must result from a valid folding operation.

These two mechanisms should not be confused.

### 3.8. What Happens at the End? The Decider

After five steps, we have:

$$
z_5=(8,13)
$$

and the running instance:

$$
U_5
$$

In Nova, the final instance associated with the last Augmented Circuit execution must also be incorporated into the finalization process.

Conceptually, the final folding operation is:

$$
(U',W',\bar T_5)
=
\operatorname{NIFS.P}
\left(
(U_5,W_5),(u_5,w_5)
\right)
$$

The Decider then uses Spartan to prove the validity of the final instance:

$$
\pi_{\mathrm{dec}}
=
\operatorname{Spartan.Prove}(U',W')
$$

The prover produces the final proof.

The verifier does not need to execute the five Fibonacci transitions again. Instead, it performs the final checks concerning the public output and chaining, and verifies the Decider proof.

The five-step example is intentionally small. The real advantage of IVC becomes apparent when the number of steps is very large.

---

## 4. Important Takeaways

**1. Nova does not fold the sequence of computation states.**  
It folds the algebraic instances associated with the Step Circuit executions.

**2. Every step is a new execution of the Step Circuit.**  
However, the circuit itself does not need to be redesigned for every iteration.

**3. The running instance is a Relaxed R1CS instance.**  
It is not simply a list of the results of previous steps.

**4. The Augmented Circuit enforces both the new computation step and the consistency of the folding update.**

**5. The Decider produces the final proof.**  
Folding alone is not the same as the final succinct proof presented to the verifier.

**6. Original Nova should not be confused with a standalone zero-knowledge SNARK.**  
The role of the Decider and the final proof system is an important part of its architecture.

## References

- Kothapalli, A., Setty, S., & Tzialla, I. (2021). *Nova: Recursive Zero-Knowledge Arguments from Folding Schemes*. Especially pp. 0–4, 8–16, 20–27, and 45.