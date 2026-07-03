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

This set is linearly independent, so it is a basis for $\large W=\text{Span}\lbrace \vec{x_1},\vec{x_2},\vec{x_3} \rbrace$. But it is not an orthogonal basis. We'll use it in the Gram-Schmidt process to get an orthogonal basis for $\large W$. The steps are as follows, with an explanation after each step.

1. Define $\large \vec{v_1}=\vec{x_1}$ and $\large W_1 = \text{Span}\lbrace \vec{v_1} \rbrace$. 

>We are building a set of vectors, and we have to start somewhere. This just gets us started. Note that $\large W_1$ is a subspace of $\large W$. 

2. Define $\large \vec{v_2}=\vec{x_2}-\text{proj}_{W_1}\vec{x_2}=\vec{x_2}-\frac{\vec{x_2}\cdot\vec{v_1}}{\lVert \vec{v_1} \rVert ^2}$ and $\large W_2=\text{Span}\lbrace \vec{v_1},\vec{v_2} \rbrace$. This is:

$$\large \vec{v_2}=\begin{bmatrix}
0\\
1\\
1\\
1\\
\end{bmatrix}-\frac{3}{4}\begin{bmatrix}
1\\
1\\
1\\
1\\
\end{bmatrix}=\begin{bmatrix}
-3/4\\
1/4\\
1/4\\
1/4\\
\end{bmatrix}
$$

>What have we done? We have removed the portion of $\large x_2$ that lies in $\large W_1$, leaving only a vector orthogonal to $\large W_1$ (and therefore, orthogonal to $\large \vec{v_1}$). We now have two orthogonal vectors in $\large \vec{v_1}$ and $\large \vec{v_2}$, and we defined a subspace that includes both of them. Go ahead and double check that $\large \vec{v_1}$ and $\large  \vec{v_2}$ are orthogonal.

3. (Optional Step). We re-scale $\large \vec{v_2}$. 

$$\large \vec{v_2}\Rightarrow\begin{bmatrix}
-3\\
1\\
1\\
1\\
\end{bmatrix}
$$

>We can scale $\large \vec{v_2}$, and it will still be orthogonal to $\large \vec{v_1}$. Since we're doing this by hand, we'll scale it to get rid of the fractions (when we have the computer do this, we don't scale it since the computer doesn't dislike fractions like we do).

4. 

# Gram Schmidt in General