We've seen that any $\large m\times n$ matrix can be factored into a Singular Value Decomposition (SVD):

$$\large \begin{split}
 A &= U\Sigma V^T \\
&= \sum_{k=1}^{r}\sigma_k\vec{u}_k\vec{v}_k^T=\sigma_1\vec{u}_1\vec{v}_1^T+\sigma_2\vec{u}_2\vec{v}_2^T+\dots+\sigma_r\vec{u}_r\vec{v}_r^T \\
\end{split}
$$

The pieces and facts of the SVD we discussed in the previous lesson are summarized here:

* $\large \sigma_k$ are the singular values of $\large A$; $\large \sigma_k=\sqrt{\lambda_k}$ where $\large \lambda_k$ are the eigenvalues of $\large A^TA$. These are all nonnegative. We rank them from largest $\large \sigma_1$ to smallest $\large \sigma_r$.
* $\large r$ is the number of nonnegative singular values. It is also the rank of A, the number of linearly independent rows or columns of $\large A$, a measure of how much information in $\large A$ is not redundant.
* $\large U$ and $\large V$ are orthogonal matrices (the columns form an orthonormal set of vectors, $\large U^TU=I$).
* $\large \Sigma$ is a matrix with the singular values along the diagonal. It has $\large m-r$ rows of zeros at the bottom and $\large n-r$ columnns of zeros on the right.
* $\large \vec{u}_k\vec{v}_k^T$ is an $\large m\times n$ matrix with rank 1.
* $\large A$ and $\large \Sigma$ are both $\large m\times n$. 
* The $\large \sigma_k$ are the rectangular analogue of eigenvalues. The SVD is more general version of the orthogonal diagonalization we can do for a symmetric matrix.
