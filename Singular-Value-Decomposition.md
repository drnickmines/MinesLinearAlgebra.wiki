We have a variety of recent ideas that are limited in scope (to square and/or symmetric matrices): 

* Eigenstuff for square matrices.
* Diagonalization for square matrices.
* Orthogonal diagonalization for symmetric matrices.

We can do quite a lot with these things, but but the matrices we encounter in data are typically not square (let alone symmetric). That makes diagonalization limited in scope. We will see today the antidote: an analogue of eigenvalues and diagonalization that applied to *any* matrix!

# Spectral Decomposition of $\large A$

In Lab 6, we learned about the **Spetral Theorem for Symmetrix Matrices**:

If $\large A$ is symmetric, then:

1. $\large A$ has only real eigenvalues.
2. The eigenvectors for different eigenvalues are orthogonal.
3. $\large A$ is *orthogonally diagonalizable*, meaning $\large A=PDP^T$ for an orthogonal matrix $\large P$.

This orthogonal diagonalization of $\large A$ leads to something called the *spectral decomposition of $\large A$*:

$$\large A=PDP^T, \quad P = \begin{bmatrix}
\vdots & \vdots & \dots & \vdots \\
\vec{u}_1 & \vec{u}_2 & \dots & \vec{u}_n \\
\vdots & \vdots & \dots & \vdots
\end{bmatrix}, \quad D = \begin{bmatrix}
\lambda_1 & 0 & \dots & 0 \\
0 & \lambda_2 & \dots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \dots & \lambda_n
\end{bmatrix}$$



Like eigenstuff and diagonalization, this theorem is limited in scope (to symmetrix matrices). 

We'd like to be more inclusive and get some cool stuff for the non-square, non-symmetric matrices. We

This theorem allows

>[!NOTE]
>This theorem is almost extremely useful! How is 


We've recently learned two things about *square* matrices: eigenstuff and diagonalization. These things have a variety of uses (some of which we've seen already, some of which we won't see until we take other courses), but they leave out every matrix that is not square. This makes the other matrices feel a little bit sad.


