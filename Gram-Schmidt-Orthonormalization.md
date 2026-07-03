In the previous lecture, we saw a few reasons why we would like to work with orthogonal bases:

1. With an orthogonal basis, we can easily write a vector as a linear combination of the basis vectors.
2. With an orthogonal basis, we can find the projection of a vector onto a subspace (which is the vector in the subspace *closest* to our given vector).

What we did not see is any explanation of how we can have an orthogonal basis. The process by which we construct an orthogonal basis for a space is called *Gram Schmidt Orthogonalization*. 

We will illustrate this algorithm first with an example, and then we will generalize it.

# A Gram Schmidt Example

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

This set is linearly independent, so it is a basis for $\large W=\text{Span}\lbrace \vec{x_1},\vec{x_2},\vec{x_3} \rbrace$. But it is not an orthogonal basis, and we'd to have one of those. 

We start by defining a vector and a small subspace: $\large \vec{v_1}=\vec{x_1}$ and $\large W_1 = \text{Span}\lbrace \vec{v_1} \rbrace$. This will be the first of our orthogonal basis vectors. Note that our smaller subspace $\large W_1$ is a subspace of $\large W$. 

Next, we need something orthogonal to $\large \vec{v_1}$. In our last lecture, we saw that we can write $\large \vec{x_2}=\hat{x_2}+\vec{v_2}$, where $\large\hat{x_2}\in W_1$ and $\large \vec{v_2} \in W_1^\perp$. This $\large \vec{v_2}$ is just what we want: it's orthogonal to $\large \vec{v_1}$ since it's in $\large W_1^\perp$, and it's still in our big space $\large W$. The formula for $\large \vec{v_2}$ is:

$$\large \vec{v_2}=\vec{x_2}-\text{proj}_{W_1}\vec{x_2}=\vec{x_2_-\frac{\vec{x_2}\cdot\vec{v_1}}{\lVert \vec{v_1} \rVert ^2}$$

# Gram Schmidt in General