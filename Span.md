In our previous lecture, we said that subspaces of $\large \mathbb{R}^n$ play a large role in linear algebra. Today, we'll introduce one of the most important subspaces.

Recall, a weighted sum of vectors  $\large c_1\vec{v_1}+c_2\vec{v_2}+\dots+c_n\vec{v_n}$ is called a *linear combination*. This definition leads to an interesting question:

> Is a given vector $\large \vec{u}$ equal to some linear combination of $\large \vec{v_1}, \vec{v_2},\dots, \vec{v_n}$? In other words, can we "reach" $\large \vec{u}$ by adding the right amounts of $\large \vec{v_1}, \vec{v_2},\dots, \vec{v_n}$? This is the question that motivates the big definition of this section.

# $\large\text{Span}\lbrace \vec{v_1}, \vec{v_2},\dots, \vec{v_n}\rbrace$

Here's our word of the day:

>**Defition:** The *span* of $\large \vec{v_1}, \vec{v_2},\dots, \vec{v_n}$ is the set of *all* linear combinations of $\large \vec{v_1}, \vec{v_2},\dots,\vec{v_n}$. We write $\large\text{Span}\lbrace \vec{v_1}, \vec{v_2},\dots, \vec{v_n}\rbrace$.

## Examples

Let's look at a few examples. First, let $\large \vec{v_1}=\left< 1 , 3 \right>$. What is $\large \text{Span}\lbrace v_1\rbrace$, the span of a single vector? See the short video:

VIDEO

Next, what is $\large \text{Span}\lbrace\vec{v_1},\vec{v_2}\rbrace$ if $\large \vec{v_1}=\left< 2,-1,1\right>$ and $\large  \vec{v_2}=\left< 1,0,3\right>$? See the video:

VIDEO

# Is $\large  \vec{v}$ in $\large \text{Span}\lbrace \vec{v_1},\vec{v_2},\dots, \vec{v_n}\rbrace$?

One question of interest is whether a certain vector is included in the span of a given set of vectors. This question comes down to solving a linear system of equations, as we'll see in the following example.

VIDEO

# Span is a Subspace

We'll finish with a key fact.

>**Theorem:** If $\large \vec{v_1}, \vec{v_2}, \dots, \vec{v_m}$ are all vectors in $\large \mathbb{R}^n$, then $\large \text{Span}\lbrace \vec{v_1},\vec{v_2}\dots, \vec{v_m} \rbrace$ is a supspace of $\large \mathbb{R}^n$.

To see that this is true, we just need to look at three things. For brevity, let's use $\large H$ for the span.

* Is $\large \vec{0}\in H$? Yes, the span of a set of vectors include all possible linear combinations $\large c_1\vec{v_1}+c2\vec{v_2}+\dots+c_m\vec{v_m}$ of the vectors. If all the constants in the linear combination are zeros, the linear combination will be the zero vector. So, yes, $\large \vec{0}\in H$.
* Is $\large H$ closed under addition? In other words, if $\large \vec{u}\in H$ and $\large \vec{v} \in H$, is $\large \vec{u}+\vec{v}$ also in $\large H$? Yes, and we'll see this in the video below.
* Is $\large H$ closed under scalar multiplication? In other words, if $\large \vec{u}\in H$, is $\large c\vec{u}$ also in $\large H$ for any scalar $\large c$? Yes, and we'll see this in the video below.

VIDEO

# Section Outcomes

I can:
* Recall and use the definition of the span of a set of vectors.
* Determine whether a given vector is part of the span of a set of vectors.
