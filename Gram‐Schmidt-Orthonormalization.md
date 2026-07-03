In the previous lecture, we saw a few reasons why we would like to work with orthogonal bases:

1. With an orthogonal basis, we can easily write a vector as a linear combination of the basis vectors.
2. With an orthogonal basis, we can find the projection of a vector onto a subspace (which is the vector in the subspace *closest* to our given vector).

What we did not see is any explanation of how we can have an orthogonal basis. The process by which we construct an orthogonal basis for a space is called *Gram-Schmidt Orthogonalization*. 

The key idea of Gram-Schmidt orthogonalization is from the previous lecture: given a vector $\large \vec{u}$ and a subspace $\large W$, we break $\large \vec{u}$ into a sum of vectors: 

$$\large\vec{u}=\hat{u}+\vec{z}\quad \text{ where } \quad \hat{u}\in  W \text{  and  } \vec{z}\in W^\perp$$

We will illustrate this algorithm first with an example, and then we will generalize it.

# A Gram-Schmidt Example

We start with a set of linearly independent vectors:

$$\large \vec{x_1}=\begin{bmatrix}
1\\
1\\
1\\
1\\
\end{bmatrix}, \vec{x_2}=\begin{bmatrix}
0\\
1\\
1\\
1\\
\end{bmatrix}, \vec{x_3}=\begin{bmatrix}
0\\
0\\
1\\
1\\
\end{bmatrix}
$$ 

This set is linearly independent, so it is a basis for $\large W=\text{Span}\lbrace \vec{x_1},\vec{x_2},\vec{x_3} \rbrace$. But it is not an orthogonal basis, so we'll use it in the Gram-Schmidt process to get an orthogonal basis for $\large W$. The steps are as follows, with an explanation after each step.

1. Let $\large \vec{v_1}=\vec{x_1}$ and $\large W_1 = \text{Span}\lbrace \vec{v_1} \rbrace$. 

>We are building a set of vectors, and we have to start somewhere. This just gets us started.Note that $\large W_1$ is a subspace of $\large W$. 

2. Let $\large \vec{v_2}=\vec{x_2}-\text{proj}_{W_1}\vec{x_2}=\vec{x_2}-\frac{\vec{x_2}\cdot\vec{v_1}}{\lVert \vec{v_1} \rVert ^2}$. Let $\large W_2=\text{Span}\lbrace \vec{v_1},\vec{v_2} \rbrace$.

>What have we done? We have removed the portion of $\large x_2$ that lies in $\large W_1$, leaving only a vector orthogonal to $\large W_1$ (and therefore, orthogonal to $\large \vec{v_1}$). 



Next, we need something orthogonal to $\large \vec{v_1}$. In our last lecture, we saw that we can write $\large \vec{x_2}=\hat{x_2}+\vec{v_2}$, where $\large\hat{x_2}\in W_1$ and $\large \vec{v_2} \in W_1^\perp$. This $\large \vec{v_2}$ is just what we want: it's orthogonal to $\large \vec{v_1}$ since it's in $\large W_1^\perp$, and it's still in our big space $\large W$. The formula for $\large \vec{v_2}$ is:


# Gram Schmidt in General