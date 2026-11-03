---
title: Independent Events
---

# Independent Events

Events $E$ and $F$ are **independent** if

$$
P(EF)=P(E)P(F)
$$

where $EF=E\cap F$.

If $P(F)>0$, independence is equivalent to

$$
P(E\mid F)=P(E)
$$

meaning that knowing $F$ occurred does **not change** the probability of $E$.

---

# Important Notes

- Independent events are not the same as disjoint events.
- If $E$ and $F$ are disjoint and both have positive probability, then they are **not independent**.
- If $E$ and $F$ are independent, then $E$ and $F^c$ are also independent.

---

# Conditional Independence

Events $E$ and $F$ are conditionally independent given $G$ if

$$
P(EF\mid G)
=
P(E\mid G)P(F\mid G)
$$

Equivalently,

$$
P(E\mid FG)=P(E\mid G).
$$

Meaning: once $G$ is known, learning $F$ gives no additional information about $E$.

---

# Independence of Three Events

Three events $E,F,G$ are independent if all pairwise and triple conditions hold:

$$
P(EF)=P(E)P(F)
$$

$$
P(EG)=P(E)P(G)
$$

$$
P(FG)=P(F)P(G)
$$

$$
P(EFG)=P(E)P(F)P(G).
$$

Pairwise independence alone is not enough.

---

# Independence of Many Events

Events $E_1,\dots,E_n$ are independent if for every subset $A$,

$$
P\left(\bigcap_{i\in A}E_i\right)
=
\prod_{i\in A}P(E_i).
$$

---

# Example: System Reliability

Suppose component $i$ works with probability $p_i$, independently.

The system works if at least one component works.

Then

$$
P(\text{system works})
=
1-P(\text{all fail})
$$

so

$$
P(\text{system works})
=
1-\prod_{i=1}^{n}(1-p_i).
$$

---

# Repeated Independent Trials

For repeated independent trials, probabilities multiply across trials.

Example: rolling two fair dice repeatedly.

$$
P(\text{roll a 5})=\frac{4}{36}=\frac19
$$

$$
P(\text{roll a 7})=\frac{6}{36}=\frac16
$$

$$
P(\text{neither 5 nor 7})=1-\frac{10}{36}=\frac{13}{18}.
$$

If $E_n$ is the event that no 5 or 7 occurs in the first $n-1$ rolls and a 5 occurs on roll $n$,

$$
P(E_n)
=
\left(\frac{13}{18}\right)^{n-1}\frac19.
$$

---

# Quick Exam Review

- Independent:
  $$
  P(EF)=P(E)P(F)
  $$

- Equivalent:
  $$
  P(E\mid F)=P(E)
  $$

- Disjoint $\neq$ independent.

- Conditional independence:
  $$
  P(EF\mid G)=P(E\mid G)P(F\mid G)
  $$

- For multiple independent events, multiply probabilities.

- For "at least one succeeds":
  use the complement:
  $$
  1-P(\text{all fail}).
  $$