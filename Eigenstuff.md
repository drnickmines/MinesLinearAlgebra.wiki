We've seen that matrices act on vectors with some combination of reflection, shear, and rotation. We think of $\large A$ as a way to transform vectors. For any matrix $\large A$, however, there is a certain direction that is impervious to the transformation! These directions, different for every $\large A$, end up being quite useful in differential equations and other engineering applications.

# Directions that are only Scaled by $\large A$ 

Let's look at a few specific matrices:

* A reflection matrix:

$$\large A=\begin{bmatrix}
-1 & 0 \\
0 & 1\\
\end{bmatrix}
$$

Check your understanding: Does this reflect across the $\large x$ or $\large y$ axis?

<details>
  <summary>Click to see the answer</summary>

<p>&nbsp;</p>

> We see that $\large A$ sends $\large \hat{\imath}$ to $\large \left<-1,0\right>$ and $\large \hat{\jmath}$ to $\large \left<0,1\right>$. This is a reflection across the $\large x$ axis.

<p>&nbsp;</p>
</details>

This matrix reflects vectors. For example, we have 

$$\large A\begin{bmatrix}
2\\
3\\
\end{bmatrix} = \begin{bmatrix}
-2\\
3\\
\end{bmatrix}, \text{ and } A\begin{bmatrix}
-5\\
-1\\
\end{bmatrix} = \begin{bmatrix}
5\\
-1\\
\end{bmatrix}
$$

But notice that it has no effect on vectors in a certain direction:

$$\large A\begin{bmatrix}
0\\
1\\
\end{bmatrix} = \begin{bmatrix}
0\\
1\\
\end{bmatrix}, \text{ and } A\begin{bmatrix}
0\\
-2\\
\end{bmatrix} = \begin{bmatrix}
0\\
-2\\
\end{bmatrix}
$$

It seems anything along the $\large y$ axis doesn't get transformed by $\large A$.

* Now consider a shear matrix:

$$\large A=\begin{bmatrix}
1 & 2 \\
0 & 1\\
\end{bmatrix}
$$

This will stretch things out in the direction of the $\large x$ axis. For example, 

$$\large A\begin{bmatrix}
2\\
3\\
\end{bmatrix} = \begin{bmatrix}
7\\
3\\
\end{bmatrix}
$$

But if we apply this matrix to vectors along the $\large x$ axis, they are unchanged:

$$\large A\begin{bmatrix}
4\\
0\\
\end{bmatrix} = \begin{bmatrix}
4\\
0\\
\end{bmatrix}
$$

* Let's think about a less obvious matrix:

$$\large A=\begin{bmatrix}
2 & -12 \\
1 & -5\\
\end{bmatrix}
$$

Uh...what does this matrix do to vectors? We know it sends $\large \hat{\imath}$ to $\large \left<2,1\right>$ and $\large \hat{\jmath}$ to $\large \left<-12,-5\right>$, so the axes definitely get transformed by $\large A$. But even this matrix has a special direction, as seen here: 

$$\large A\begin{bmatrix}
3\\
1\\
\end{bmatrix} = \begin{bmatrix}
-6\\
-2\\
\end{bmatrix}=-2\begin{bmatrix}
3\\
1\\
\end{bmatrix}, \text{ and } A\begin{bmatrix}
-9\\
-3\\
\end{bmatrix} = \begin{bmatrix}
18\\
6\\
\end{bmatrix}= 3\begin{bmatrix}
3\\
1\\
\end{bmatrix}
$$

It seems anything in the $\large \left<3,1\right>$ direction just gets scaled by $\large A$ but stays along that same line.

>[!NOTE]
>This little game - what vectors just get scaled by $\large A$ instead of transformed more dramatically - ends up leading to a little pot of math gold!

# Eigenvectors and Eigenvalues

We're going to give a name to the special direction that only gets scaled by a matrix:

>**Definition:** If $\large A$ is an $\large n\times n$ matrix, a scalar $\large \lambda$ is an *eigenvalue* of $\large A$ if there is a nonzero vector $\large \vec{v}$ such that 

$$\large A\vec{v}=\lambda\vec{v}$$

> The vector $\large \vec{v}$ in this case is called an *eigenvector* of $\large A$.

We see that eigenvetors are precisely the directions that are only scaled (not rotated, sheared, reflected, etc.) by $\large A$.

>[!NOTE]
>The definition depends on $\large A$, every square $\large A$ has different eigenvectors.

>[!WARNING]
>Remember, the definition specifically mentions that the eigenvector must be nonzero (the eigenvalue, on the other hand, can be 0).

ADD IMAGE?

We can easily check if a given vector is an eigenvector. The video will show that $\large \vec{v}=\left<1,0,0\right>$ is an eigenvector of $\large A$:

$$\large A=\begin{bmatrix}
1 & -2 & 1\\
0 & 0 & 0 \\
0 & 1 & 1 \\
\end{bmatrix}
$$

VIDEO

# Why Eigenstuff?

Turns out, this special direction is useful in many places. 

* In differential equations, eigenstuff is necessary to solve systems of equations. The signs of eigenvalues also indicate stability of solutions.
* In data science, eigenstuff is used to identify important dimensions of datasets, which allows us to reduce data problems to manageable size (we will see some of this when we discuss the SVD later in this class).
* In structural engineering, eigenstuff is used to find the critical levels under which materials will buckle.
* Many Mines students will take a Finite Element Analysis class (required for MechE!). This technique relies heavily on eigenstuff.

# How to Find Eigenstuff?

