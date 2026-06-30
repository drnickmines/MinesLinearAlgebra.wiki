
Remember, we are in the middle of our theoretical module. It's a lot of definitions, theorems, and proofs. We are building a foundation to get to the applications of linear algebra. Much of what makes linear algebra useful is based on the ideas of linear independence, the span of vectors, and on various subspaces.

We've seen a few important subspaces of $\large \mathbb{R}^n$ - the span of a set of vectors, and the null and column spaces of a given matrix. There are two important concepts that allow us to more precisely describe and use a subspace, and we'll look at those ideas today.

# Basis

A basis of a subspace is a collection of vectors that allows us to fully understand the space. The definition:

>**Definition:** A set of vectors $\large \lbrace \vec{v_1},\vec{v_2},...\vec{v_m}\rbrace$ in a subspace $\large H$ is called a *basis* of $\large H$ if:
>1. $\large \text{Span}\lbrace\vec{v_1},\vec{v_2},...\vec{v_m}\rbrace=H$
>2. $\large \lbrace\vec{v_1},\vec{v_2},...\vec{v_m}\rbrace$ is a linearly independent set of vectors.

As a quick example, the standard unit basis vectors $\large \hat{i}, \hat{j}, \hat{k}$ are indeed a basis for $\large \mathbb{R}^3$. They do span $\large \mathbb{R}^3$ (any vector can be written in terms of $\large \hat{i}, \hat{j}, \hat{k}$, and they do make up a linearly independent set). This example also illustrated the value of a basis. A basis of $\large H$ allows us to write any vector in $\large H$ in terms of the basis vectors, just like we can write any vector in $\large \mathbb{R}^3$ as $\large a\hat{i}+b\hat{j}+c\hat{k}$.

Let's look at an few example. Is the following set a basis for $\large \mathbb{R}^3$?

$$\large \begin{bmatrix}
3 \\
0 \\
-6 \\
\end{bmatrix},\begin{bmatrix}
-4 \\
1 \\
7 \\
\end{bmatrix},\begin{bmatrix}
-2 \\
1 \\
5 \\
\end{bmatrix}
$$

The solution is worked out in the following video:

VIDEO

If we take the approach of the video on the following sets, we can determine which are bases of $\large \mathbb{R}^3$:

$$\large \begin{bmatrix}
1 \\
0 \\
0 \\
\end{bmatrix},\begin{bmatrix}
2 \\
3 \\
0 \\
\end{bmatrix}
\quad\quad\quad\quad\begin{bmatrix}
1 \\
0 \\
0 \\
\end{bmatrix},\begin{bmatrix}
2 \\
3 \\
0 \\
\end{bmatrix},\begin{bmatrix}
4 \\
5 \\
6 \\
\end{bmatrix},\begin{bmatrix}
7 \\
8 \\
9 \\
\end{bmatrix}
\quad\quad\quad\quad\begin{bmatrix}
1 \\
0 \\
0 \\
\end{bmatrix},\begin{bmatrix}
2 \\
3 \\
0 \\
\end{bmatrix},\begin{bmatrix}
4 \\
5 \\
6 \\
\end{bmatrix}
$$

* The set on the left is not a basis. The vectors are linearly independent, but they don't span $\large \mathbb{R}^3$! (It's too small to be a basis.)
* The set in the middle is not a basis. The vectors span $\large \mathbb{R}^3$, but they aren't linearly independent! (It's too big to be a basis.)
* The set on the right is a basis. It's just right! The vectors are linearly independent and they span $\large \mathbb{R}^3$.

>[!NOTE]
>We can characterize a basis as the *smallest possible spanning set* of a subspace or as the *largest possible linearly independent* set in a subspace. It is neither too hot nor too cold...it's just right.

Here's an example where the subspace is not all of $\large \mathbb{R}^n$. Find a basis for the column space of $\large A$:

$$\large A=\begin{bmatrix}
1 & 4 & 0 & 2 & -1 \\
3 & 12 & 1 & 5 & 5 \\
2 & 8 & 1 & 3 & 2 \\
5 & 20 & 2 & 8 & 8 \\
\end{bmatrix}
$$

First of all, we know $\large \text{Col}(A)$ is a subspace of $\large \mathbb{R}^4$ since $\large A$ is $\large 4\times 5$ matrix. We also know $\large \text{Col}(A)$ is the span of the column vectors of $\large A$. So maybe the column vectors form a basis for $\large \text{Col}(A)$. How can we see that this is not the case without doing any work?

<details>
  <summary>Click to see the answer</summary>

<p>&nbsp;</p>

> Five vectors in $\large \mathbb{R}^4$ cannot be linearly independent! This set is too big. We need to trim it.

<p>&nbsp;</p>
</details>
 
So how do we find the basis? Let's see in the video:

VIDEO

# Dimension

Remember, any set $\large B$ of vectors in a subspace $\large H$ is either too big, too little, or just right to be a basis:

* If $\large B$ spans $\large H$ but is not a basis, we can get a basis by removing appropriate vectors from $\large B$.
* If $\large B$ is linearly independent but is not a basis, we can get a basis by adding appropriate vectors to $\large B$.

All bases of $\large H$ will contain the same number of vectors, which leads to our second big definition today:

>**Definition:** The *dimension* of a vector space $\large V$ (or subspace) is the number of vectors in a basis for $\large V$.




