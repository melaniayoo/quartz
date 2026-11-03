---
title: Random Variables
---

# Random Variables

A **random variable** is a function that maps each outcome $s\in S$ to a real number.

$$
X:S\to\mathbb{R}
$$

Examples:
- sum of two dice rolls
- number of heads in several coin flips

---

# Example: Sum of Two Dice

If

$$
S=\{(1,1),(1,2),\dots,(6,6)\},
$$

then

$$
X(a,b)=a+b
$$

is a random variable.

Usually we write simply $X$ instead of $X(s)$.

---

# Example: Number of Heads

Flip 3 coins and let

$$
X=\text{number of heads}.
$$

Possible values are

$$
X\in\{0,1,2,3\}.
$$

For fair coins,

$$
P(X=0)=\frac18
$$

$$
P(X=1)=\frac38
$$

$$
P(X=2)=\frac38
$$

$$
P(X=3)=\frac18
$$

The probabilities must satisfy

$$
\sum_x P(X=x)=1.
$$

---

# Example: First Head

A coin has

$$
P(H)=p.
$$

Flip until a head occurs, up to a maximum of $n$ flips.

Let

$$
Z=\text{number of flips}.
$$

Then

$$
P(Z=1)=p
$$

$$
P(Z=2)=(1-p)p
$$

$$
P(Z=3)=(1-p)^2p
$$

and in general,

$$
P(Z=k)=(1-p)^{k-1}p,
\qquad 1\le k<n.
$$

For the last possible value,

$$
P(Z=n)=(1-p)^{n-1},
$$

because after $n-1$ tails, the experiment stops on the $n$th flip regardless of its outcome.

---

# Key Ideas

- A random variable assigns a number to each experimental outcome.
- Different outcomes can give the same value of $X$.
- For a discrete random variable,

$$
P(X=x)\ge0
$$

and

$$
\sum_x P(X=x)=1.
$$