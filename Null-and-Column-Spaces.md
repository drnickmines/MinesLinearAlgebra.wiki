We've seen one important subspace of $\large \mathbb{R}^n$, the span of a set of vectors. There are two more subspaces that play a big role in the applications of linear algebra, and we'll take a look at both of those here.

# Null Space

**Definition:** Let $\large A$ be an $\large m\times n$ matrix. The *null space* of $\large A$ (or $\large \text{Null}(A)$) is the set of all the solutions of $\large A\vec{x}=\vec{0}$. 

Example: Define the matrix $\large A$ and vector $\large \vec{v}$:

$$\large A = \begin{bmatrix} 
1 & -3 & -2 \\
-5 & 9 & 1 \\
\end{bmatrix}, \vec{v} = \begin{bmatrix}
5 \\ 
3 \\ 
-2 \\
\end{bmatrix}
$$

Is $\large \vec{v}\in\text{Null}(A)$? Simple matrix-vector multiplication shows that $\large A\vec{x}$ does equal $\large \vec{0}$, so yes, $\large \vec{v}\in\text{Null}(A)$.

>[!FACT]
>
