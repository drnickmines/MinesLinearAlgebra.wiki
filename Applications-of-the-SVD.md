We've seen that any $\large m\times n$ matrix can be factored into a Singular Value Decomposition (SVD):

$$\large \begin{split}
 A &= U\Sigma V^T \\
&= \sum_{i=1}^{r}\sigma_i\vec{u}_i\vec{v}_i^T=\sigma_1\vec{u}_1\vec{v}_1^T+\sigma_2\vec{u}_2\vec{v}_2^T+\dots+\sigma_r\vec{u}_r\vec{v}_r^T \\
\end{split}
$$

The pieces and facts of the SVD we discussed in the previous lesson are summarized here:

* $\large \sigma_i$ are the singular values of $\large A$; $\large \sigma_i=\sqrt{\lambda_i}$ where $\large \lambda_i$ are the eigenvalues of $\large A^TA$. These are all nonnegative. We rank them from largest $\large \sigma_1$ to smallest $\large \sigma_r$.
* $\large r$ is the number of nonnegative singular values. It is also the rank of A, the number of linearly independent rows or columns of $\large A$, a measure of how much information in $\large A$ is not redundant.
* $\large U$ and $\large V$ are orthogonal matrices (the columns form an orthonormal set of vectors, $\large U^TU=I$).
* $\large \Sigma$ is a matrix with the singular values along the diagonal. It has $\large m-r$ rows of zeros at the bottom and $\large n-r$ columnns of zeros on the right.
* $\large \vec{u}_i\vec{v}_i^T$ is an $\large m\times n$ matrix with rank 1.
* $\large A$ and $\large \Sigma$ are both $\large m\times n$. 
* The $\large \sigma_i$ are the rectangular analogue of eigenvalues. The SVD is more general version of the orthogonal diagonalization we can do for a symmetric matrix.

Let's look more closely at the following form of the SVD:

$$\large A=\sigma_1\vec{u}_1\vec{v}_1^T+\sigma_2\vec{u}_2\vec{v}_2^T+\dots+\sigma_r\vec{u}_r\vec{v}_r^T $$

In the equation above, we have a rank $\large r$ matrix $\large A$. On the right, we have the sum of $\large r$ rank 1 matrices, arranged in an order from largest coefficient $\large \sigma_1$ to smallest coefficient $\large \sigma_r$. 

From a data perspective, what does it mean for $\large A$ to have rank $\large r$? It means, in all the rows of our data, we have just $\large r$ rows of nonredundant information. The breakdown in the SVD splits those $\large r$ rows up in distinct directions and prioritizes them in importance.

# The key fact for the SVD:

Here's the fact that will make the SVD useful for us:

>**Theorem:** The best rank $\large k$ approximation to $\large A$ is $\large \displaystyle \sum_{i=0}^k \sigma_i\vec{u}_i\vec{v}_i^T$. 

* $\large \sigma_1\vec{u}_1\vec{v}_1^T$ is the best possible rank 1 approximation to $\large A$.
* $\large \sigma_1\vec{u}_1\vec{v}_1^T+\sigma_2\vec{u}_2\vec{v}_2^T$ is the best possible rank 2 approximation to $\large A$.

This is about dimension reduction in our data. Our dataset, $\large A$, is large (has rank $\large M$), but we can approximate it well with a lower rank dataset.

>[!NOTE]
>The idea is that we can approximate features of a large dataset well with a can use a smaller matrix capture the main features of the data 