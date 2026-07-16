Factoring is always fun and sometimes useful. We factor numbers and polynomials:

$$\large 312 = 2^3\cdot 3 \cdot 13 \quad \quad x^5-5x^3+4x=x(x-1)(x+1)(x-2)(x+2)$$

Turns out, we can sometimes factor matrices as well. There are many matrix factorizations serving various purposes. In 2000, the Institute of Electrial and Electronics Engineers (IEEE) made a list of the top 10 algorithms of the 20th century. One of the top 10 is the general idea of Matrix Factorization because of the many applications and advances due to these factorizations.

We will introduce three matrix factorizations today. The algorithm to compute each is different, but they are all built-in functions in Python, which is where we'll turn to actually use them.

# LU Factorization

Many square matrices can be factored into the product of a lower triangular matrix times and upper triangular matrix: $\large A=LU$. For example:

$$\large \begin{bmatrix}
2 & 1 & -1 & 3 \\
-2 & 0 & 0 & 0 \\
4 & 1 & -2 & 6 \\
-6 & -1 & 2 & -3
\end{bmatrix} = 
\begin{bmatrix}
1 & 0 & 0 & 0 \\
-1 & 1 & 0 & 0 \\
2 & -1 & 1 & 0 \\
-3 & 2 & -1 & 1
\end{bmatrix}
\begin{bmatrix}
2 & 1 & -1 & 3 \\
0 & 1 & -1 & 3 \\
0 & 0 & -1 & 3 \\
0 & 0 & 0 & 3
\end{bmatrix}
$$

$\large LU$ factorization is primarily used to speed up the process of using Gaussian elimination to solve $\large A\vec{x}=\vec{b}$. If we have the $\large LU$ factorization of $\large A$, then we can write $\large A\vec{x}=\vec{b}$ as:

$$\large LU\vec{x}=\vec{b}$$

We can quickly solve this system in two steps:

1. Solve $\large L\vec{y}=\vec{b}$ for $\large \vec{y}$. The lower triangular structure makes this quick and easy.
2. Solve $\large U\vec{x}=\vec{y}$ for our solution $\large \vec{x}$.

Here's an example. Let's solve

$$\large \begin{bmatrix}
3 & -1 & 2 \\
6 & -1 & 1 \\
-9 & 5 & -2
\end{bmatrix}\begin{bmatrix}
1 &  \\
2 &  \\
-3 & \\
\end{bmatrix}
=\begin{bmatrix}
-2 \\
1 \\
4 \\
\end{bmatrix}
$$

Using the factorization 

$$\large \begin{bmatrix}
3 & -1 & 2 \\
6 & -1 & 1 \\
-9 & 5 & -2
\end{bmatrix} = 
\begin{bmatrix}
1 & 0 & 0 \\
2 & 1 & 0 \\
-3 & 2 & 1
\end{bmatrix}
\begin{bmatrix}
3 & -1 & 2 \\
0 & 1 & -3 \\
0 & 0 & 1
\end{bmatrix}
$$

The process is illustrated in the video:

VIDEO

# QR Factorization

To find the eigenvalues of an $\large n\times n$ matrix, we must find the roots of an $\large n^{th}$ degree polynomial. This is not hard if $\large n$ is small, but it's a mess if $\large n$ is large! Methods for finding roots of polynomials are slow and inaccurate. 

So how does Python quickly give us the eigenvalues and eigenvectors for large matrices? Every square matrix $\large A$ can be factored into the product of an orthogonal matrix $\large Q$ and an upper triangular matrix $\large R$. Here is an example of a $\large QR$ factorization:

$$\large A=QR \quad \rightarrow \quad
\begin{bmatrix}
1 & \frac{3}{2} & \frac{1}{2} & \frac{7}{2} \\
1 & -\frac{1}{2} & \frac{3}{2} & \frac{1}{2} \\
1 & \frac{3}{2} & -\frac{3}{2} & -\frac{3}{2} \\
1 & -\frac{1}{2} & -\frac{1}{2} & -\frac{1}{2}
\end{bmatrix} = 
\begin{bmatrix}
\frac{1}{2} & \frac{1}{2} & \frac{1}{2} & \frac{1}{2} \\
\frac{1}{2} & -\frac{1}{2} & \frac{1}{2} & -\frac{1}{2} \\
\frac{1}{2} & \frac{1}{2} & -\frac{1}{2} & -\frac{1}{2} \\
\frac{1}{2} & -\frac{1}{2} & -\frac{1}{2} & \frac{1}{2}
\end{bmatrix}
\begin{bmatrix}
2 & 1 & 0 & 1 \\
0 & 2 & -1 & 1 \\
0 & 0 & 2 & 3 \\
0 & 0 & 0 & 2
\end{bmatrix}
$$



