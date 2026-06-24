We've seen how to solve linear systems using Gaussian Elimination, but we've only seen examples where there is one solution. In this lecture, we will see other cases. 

Let's start with a new term. 

# Reduced Row Echelon Form

In the previous lecture, we solved the system:

$$\large \begin{split}
x+y+2z&=9\\
2x+4y-3z&=1\\
3x+6y-5z&=0\\
\end{split}
$$

From the coefficient matrix, we made an *augmented matrix*, and we used row operations until we reached the form where we could read off the solution:

$$
\large
\begin{bmatrix}
1 & 1 & 2 & : & 9 \\
2 & 4 & -3 & : & 1 \\
3 & 6 & -5 & : & 0
\end{bmatrix} \sim \begin{bmatrix}
1 & 0 & 0 & : & 9 \\
0 & 1 & 0 & : & 1 \\
0 & 0 & 1 & : & 0
\end{bmatrix}
$$

The coefficient matrix is said to be *row equivalent* to $\large \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ \end{bmatrix}$
