Factoring is always fun and sometimes useful. We factor numbers and polynomials:

$$\large 312 = 2^3\cdot 3 \cdot 13 \quad \quad x^5-5x^3+4x=x(x-1)(x+1)(x-2)(x+2)$$

Turns out, we can sometimes factor matrices as well. There are many matrix factorizations serving various purposes. In 2000, the Institute of Electrial and Electronics Engineers (IEEE) made a list of the top 10 algorithms of the 20th century. One of the top 10 is the general idea of Matrix Factorization because of the many applications and advances due to these factorizations.

We will introduce three matrix factorizations today. The algorithm to compute each is different, but they are all built in functions in Python, which is where we'll turn to actually use them.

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


