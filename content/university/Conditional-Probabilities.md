---
title: Conditional Probabilities
---

# Conditional Probability

If event $F$ is known to have occurred, then $F$ becomes the **reduced sample space**.

$$
P(E\mid F)=\frac{P(EF)}{P(F)}, \qquad P(F)>0
$$

where $EF=E\cap F$.

## Example

Two dice are rolled. Given the first die is 4,

$$
F=\{(4,1),(4,2),\dots,(4,6)\}.
$$

For the sum to be 9, only $(4,5)$ works, so

$$
P(\text{sum}=9\mid \text{first die}=4)=\frac16.
$$

---

# Multiplication Rule

From conditional probability,

$$
P(EF)=P(E)P(F\mid E).
$$

For several events,

$$
P(E_1E_2\cdots E_n)
=
P(E_1)
P(E_2\mid E_1)
P(E_3\mid E_1E_2)
\cdots
$$

Use this for sequential events where later probabilities depend on earlier outcomes.

---

# Key Ideas

- “Given $F$” → restrict the sample space to $F$.
- Denominator in $P(E\mid F)$ is always $P(F)$.
- Do not confuse $P(E\mid F)$ with $P(F\mid E)$.
- For multiple dependent events, use the multiplication rule.