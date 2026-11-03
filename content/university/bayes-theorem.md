---
title: Bayes Theorem
---

# Law of Total Probability

If $F_1,\dots,F_n$ partition the sample space $S$, then

$$
P(E)=\sum_{i=1}^{n}P(E\mid F_i)P(F_i)
$$

For two cases $F$ and $F^c$,

$$
P(E)=P(E\mid F)P(F)+P(E\mid F^c)P(F^c)
$$

Use this when an event $E$ can happen through several different cases.

## Example

If:

- $30\%$ are type 1 with claim probability $0.4$
- $70\%$ are type 2 with claim probability $0.5$

then

$$
P(\text{claim})
=
0.4(0.3)+0.5(0.7)
=
0.47
$$

---

# Bayes' Theorem

Bayes' theorem reverses a conditional probability.

If $F_1,\dots,F_n$ partition $S$,

$$
P(F_j\mid E)
=
\frac{P(E\mid F_j)P(F_j)}
{\sum_{i=1}^{n}P(E\mid F_i)P(F_i)}
$$

For two cases,

$$
P(F\mid E)
=
\frac{P(E\mid F)P(F)}
{P(E\mid F)P(F)+P(E\mid F^c)P(F^c)}
$$

---

# Prior vs. Posterior

Before observing $E$:

$$
P(F_i)
$$

are the **prior probabilities**.

After observing $E$:

$$
P(F_i\mid E)
$$

are the **posterior probabilities**.

> Bayes' theorem updates prior probabilities using new evidence.

---

# Example: Medical Test

Let

$$
F=\{\text{disease present}\}
$$

and

$$
E=\{\text{positive test}\}.
$$

Given:

$$
P(F)=0.005
$$

$$
P(E\mid F)=0.95
$$

$$
P(E\mid F^c)=0.01
$$

Then

$$
P(F\mid E)
=
\frac{0.95(0.005)}
{0.95(0.005)+0.01(0.995)}
\approx0.323
$$

So even with a positive result, the probability of disease is about $32.3\%$ because the disease itself is rare.

---

# Key Exam Ideas

- **Law of Total Probability:** find the overall probability of an event by splitting into cases.
- **Bayes' Theorem:** find the probability of a cause given an observed result.
- Denominator in Bayes is usually found using the **law of total probability**.
- Prior = before evidence.
- Posterior = after evidence.