*Читать эту статью на русском языке: [Оригинальный авторский текст](README.md)*

---
# Physical Determination of the System Unit for the Annual Interest Rate

## INTRODUCTION AND FORMULATION OF RESULTS

In this paper, within the framework of the theory of multiplicative capital growth, using methods of mathematical analysis and dimensional analysis (in accordance with Buckingham's $\pi$-theorem), a fundamental contradiction regarding the commensurability of continuous models in financial mathematics is resolved.

It is proven that the **Annual Interest Rate** ($r$) is a **fully-fledged physical quantity (acting as an invariant multiplicative constant rather than a kinematic rate of speed)**, the system unit of which is always rigorously determined by a metric scale quantization constant and corresponds to $0.01 \cdot 1^{\frac{1}{\text{year}}}$.

> **Theorem 1.** Let $[t] = \text{year}$ be the fundamental physical unit of time. Then, the dimension of the multiplicative growth basis $R$ and the annual interest rate $r$ **always, under absolutely any financial models and compounding regimes**, is rigorously determined by the following system of predicates:
>
> $$
> \forall t\in \mathbb{R}^{+}\ \exists !R\in \mathbb{R}^{+}:[R]=1^{\frac{1}{t}}\implies [R^{t}]=1
> $$
> 
> $$
> \exists ![r]:[r]=0,01\cdot 1^{\frac{1}{\text{year}}}
> $$

Any attempt to substitute this basis with a conventional division by time ($\frac{1}{\text{time}}$) based on the linguistic misunderstanding of the word "rate" is a gross methodological error. The operation of subtracting unity ($R^t - 1$) can only be performed after exponentiation, which separates the principal debt from the interest strictly at the output of the functional expression, thereby defining the true physical nature of this financial quantity.

### Methodological Background
Traditional economic models commonly replace the dimensional time $t$ with an abstract, dimensionless number of periods $n$. However, within the framework of multiplicative growth theory, the total index of capital change over a time interval must be strictly dimensionless ($[R^t] = 1$). According to the axiomatics of Buckingham's classical $\pi$-theorem, the exponents in final physical equations must be dimensionless dimensional complexes. In the case of multiplicative interaction between quantities, this requirement is fulfilled by expanding the invariant $[R^t] = [R]^t = 1$.

Consequently, extracting the isolated basis $[R]$ requires the operation of raising to the power of $\frac{1}{t}$. Since $t$ possesses physical duration ($[t] = \text{year}$), this procedure represents a dimensional formation operator in the form of a dimensional root of unity ($1^{\frac{1}{\text{year}}}$). This does not violate Buckingham's prohibition against dimensional exponents for physical variables, because during inverse scaling to the interval $t$, the time dimensions mutually annihilate ($\frac{1}{\text{year}} \cdot \text{year} = 1$), forming a strictly dimensionless complex at the output. The annual interest rate $r$ acts here not as a frequency or an additive velocity vector, but as a fundamental physical constant of the dimensional space.

### On the Inseparability of Debt and the Physical Meaning of "% per annum"
For a correct physical understanding of the model, two critical corollaries must be established:

1. **Impossibility of Debt Separation at the Input**: Since the isolated growth basis $R$ has the dimension of a root $[R] = 1^{\frac{1}{\text{year}}}$, it is **mathematically impossible to subtract a dimensionless unity** from it. The operation $R - 1$ is physically incorrect and forbidden by the law of dimensional commensurability ($1^{\frac{1}{\text{year}}} - 1 \neq \text{inv}$). This implies a fundamental **impossibility of splitting capital into principal and interest within the basis itself**. At the input of a financial operation, the body of the debt and its internal growth potential exist as a single, inseparable multiplicative symbiosis. The separation into principal debt and interest income occurs **strictly at the output of the formula**, and only after the exponentiation operation $R^t$ converts the dimensional basis into a dimensionless coefficient.
2. **Physical Status of the "% per annum" Unit (% p.a.)**: The notation "% per annum" (*% p.a.*) familiar to economists, under strict physical analysis, is deciphered not as an abstract textual abbreviation, but as a holistic system unit of measurement. The percent symbol `%` plays the role of a **physical metric prefix "centi-"** (denoting a fixed scale multiplier of $0.01$). Accordingly, when an economist specifies the dimension of the annual interest rate in **% per annum**, from the standpoint of mathematical physics, the predicate for the dimension of this unit of measurement is strictly fixed as:

$$
[r] = 0,01 \cdot 1^{\frac{1}{\text{year}}}
$$

The multiplier $0.01$ is rigidly bound to the dimensional root of the fundamental period of time (year). It normalizes the step and intensity of multiplicative accumulation, converting an abstract dimensionless coefficient into a fully-fledged, measurable physical quantity.

---

## PROOF OF RESULTS

**Proof.** Consider a mathematical model where, at the end of each year, the accrued interest is transferred to a separate account, and the deposit is replenished by a dimensionless share of the accrued interest. The word "annually" in this context fixes the boundaries of the quantization interval but does not annihilate the dimension of the time step itself ($\Delta t = 1 \cdot \text{year}$).

Let us construct the recurrence balance equation of the dynamic system at an arbitrary step $i$. Denote the capital at the previous step as $S_{i-1}$. Over the time interval $t$, the capital tends to grow $R^t$ times. At this stage, the complex $R^t$ is already dimensionless ($[R^t] = 1$), which for the first time opens up the mathematically valid possibility of subtracting the dimensionless body of the debt (unity). Consequently, the net accrued interest income $p_i$ is equal to:

$$
p_i = S_{i-1} R^t - S_{i-1} = S_{i-1}(R^t - 1)
$$

Let $y \in \mathbb{R}$ be a dimensionless control coefficient determining the share of income returned to circulation. Then the replenishment amount of the basis will be $x_i = y \cdot p_i$. The capital at the next step $S_i$ is formed as:

$$
S_i = S_{i-1} - p_i + x_i = S_{i-1} - S_{i-1}(R^t - 1) + y \cdot S_{i-1}(R^t - 1)
$$

Factoring out $S_{i-1}$, we obtain a stable system of recurrence predicates where the physical quantity of the annual interest rate is given by the expression $r = R^t - 1$:

$$
S_i = S_{i-1}\left(1 + (y - 1)(R^t - 1)\right) \implies S_i = S_{i-1}(1 + yr)
$$

Assuming the initial capital is $S_0$, the inductive expansion of the sequence over $n$ years with the number of steps $i = \frac{n}{t}$ defines the general invariant capital function, determined $\forall z \in \mathbb{R}$ through the continuous transition limit:

$$
S_n(z) = \lim_{y \to z} S_0\left(1 + \frac{(1 + yr)^n - 1}{y}\right)
$$

Applying the existential quantifier to the boundary regimes of the system's operation, we examine the behavior of the model at key points of the control space.

**Simple Interest Regime** (a degenerate case, a removable discontinuity):

$$
\exists z=0 \implies \lim_{y \to 0} S_0\left(1 + \frac{(1 + yr)^n - 1}{y}\right) = S_0(1 + nr)
$$

**Mixed Semi-Compounding Regime** (where exactly half of the accrued income is withdrawn, and half is returned to circulation to expand the basis):

$$
\exists z=\frac{1}{2} \implies \lim_{y \to \frac{1}{2}} S_0\left(1 + \frac{(1 + yr)^n - 1}{y}\right) = S_0\left(1 + 2\left[\left(1 + \frac{1}{2}r\right)^n - 1\right]\right)
$$

**Compound Interest Regime** (pure 100% capitalization):

$$
\exists z=1 \implies \lim_{y \to 1} S_0\left(1 + \frac{(1 + yr)^n - 1}{y}\right) = S_0(1 + r)^n
$$

Since the dimension of the capital volume function must satisfy the fundamental commensurability condition $[S_n] = [S_0] = \text{USD}$ across all three states, the multiplicative exponential complexes on the right sides of the equations must remain strictly dimensionless.

In the mixed regime where $z = 1/2$, the quantity $(1 + \frac{1}{2}r)$ is under the exponent. Since the dimension of the physical basis is rigorously determined by the first part of the theorem as a dimensional root $[1+r] = 1^{\frac{1}{\text{year}}}$, the uniqueness predicate of dimensions requires the exponent $n$ to be a dimensional time, ensuring the reduction of the multiplicative complex into a pure number:

$$
\left(1^{\frac{1}{\text{year}}}\right)^{[n]} = 1 \implies [n] = \text{year}
$$

Accordingly, for any financial operation regime (including discrete, continuous, and mixed) unfolding from the invariant limit function, the law of commensurability is satisfied if and only if the argument $r$ retains its determined multiplicative dimension of a physical quantity, accounting for the scale quantum of $0.01$:

$$
\exists ![r] = 0,01 \cdot 1^{\frac{1}{\text{year}}}
$$

*The theorem is proven.* ■

---

## CONCLUSION

The presented proof is comprehensive and universal for the entirety of financial science. The theory of multiplicative capital growth serves here not as a narrow restriction, but as the fundamental bedrock. The constructed invariant limit function $S_n(z)$ via the continuous control parameter $y \to z$ fully encompasses and mathematically unifies absolutely all existing financial scenarios.

Under this paradigm, the "simple interest formula" and the "compound interest formula" can no longer be considered standalone dogmas; they are merely specific, boundary cases of a single unified model (at $z = 0$ and $z = 1$, respectively). Any intermediate states of the dynamic system, such as the mixed semi-compounding regime at $z = 1/2$, cannot be reduced to either of these two traditional formulas, representing independent laws of accumulation.

Since the law of dimensional commensurability for the dollar space $[S_n] = [S_0]$ holds strictly across all limit transitions of this function, the annual interest rate is recognized as a fully-fledged physical quantity, and its nature is proven to be an invariant constant of dimensional space, thoroughly debunking its historical treatment as an additive speed rate. This work shatters the long-standing illusion held by economists regarding the possibility of debt separation prior to the accumulation operation, demonstrating that the principal and interest are inseparable at the level of the basis $R$ due to commensurability constraints ($1^{\frac{1}{\text{year}}} - 1 \neq \text{inv}$). The physical dimension of the annual interest rate always, everywhere, and under any models is rigorously determined by the metric conversion constant and expressed via the physical system unit "% per annum" (% p.a.), equivalent to the dimensional root of unity ($0,01 \cdot 1^{\frac{1}{\text{year}}}$).
