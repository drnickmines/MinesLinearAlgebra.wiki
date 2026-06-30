
Remember, we are in the middle of our theoretical module. It's a lot of definitions, theorems, and proofs. As mentioned, we are building a foundation to get to the useful applications of linear algebra. Much of what makes linear algebra useful is based on the ideas of linear independence, the span of vectors, and on various subspaces.

We've seen a few important subspaces of $\large \mathbb{R}^n$ - the span of a set of vectors, and the null and column spaces of a given matrix. There are two important concept that allow us to more precisely define a subspace, and we'll look at those ideas today.

# Basis

A basis of a subspace is a collection of vectors that allows us to fully understand the space. The definition:

>**Definition:** A set of vectors $\large \lbrace \vec{v_1},\vec{v_2},...\vec{v_m}\rbrace$ in a subspace $\large H$ is called a *basis* of $\large H$ if:
>1. $\large \text{Span}\lbrace\vec{v_1},\vec{v_2},...\vec{v_m}\rbrace=H$
>2. $\large \vec{v_1},\vec{v_2},...\vec{v_m}\rbrace$ is a linearly independent set of vectors.

As a quick example, the standard unit basis vectors $\large \hat{i}, \hat{j}, \hat{k}$ are indeed a basis for $\large \mathbb{R}^3$. They do span $\large \mathbb{R}^3$ (any vector can be written in terms of $\large \hat{i}, \hat{j}, \hat{k}$, and they do make up a linearly independent set). This example also illustrated the value of a basis. A basis of $\large H$ allows us to write any vector in $\large H$ in terms of the basis vectors, just like we can write any vector in $\large \mathbb{R}^3$ as $\large \left<a\hat{i}+b\hat{j}+c\hat{k}\right>$.

Let's look at an example. Is the set

$$\large \lbrace \begin{bmatrix}
3 \\
0 \\
-6 \\
\end{bmatrix}
\rbrace
$$

