We've learned the basics of matrices and operations, especially matrix multiplication. Here, we will see a different way to interpret matrix multiplication. This leads to a set of matrices we can use for geometric representations of matrix multiplication. 

The topics in this lesson are particularly useful in fields where we represent images like computer graphics and 3D printing. In these fields, matrix multiplication is used to move, stretch, rotate, and visualize objects.

# Linear Transformations (Functions)

A function is an object that assigns an output for any given input. Here are two quick examples:

* $\large f(x)=3x+2$. This is a linear function that takes a real number as an input and spits out a real number as an output. We say $\large f: \mathbb{R}\rightarrow\mathbb{R}$.
* $\large f(\vec{x}) = \left<x_1+x_2,2x_1,3x_2\right>$, with $f:\mathbb{R}^2\rightarrow\mathbb{R}^3$.

If we think about it, we can consider $\large A\vec{x}$ as a function too:

$$\large f(\vec{x})=A\vec{x}$$

>**Definition:** We call the function $\large A\vec{x}$ a *linear transformation*, and we typically write it as $\large T(\vec{x})$. If $\large A$ is $\large m\times n$, then $\large T:\mathbb{R}^n\rightarrow\mathbb{R}^m$.

As an example, let's define $\large A$ and $\large \vec{u}$ as follows:

$$\large A=\begin{bmatrix}
1 & -3 \\
3 & 5\\
-1 & 7\\
\end{bmatrix}, \vec{u}=\begin{bmatrix}
2\\
-1\\
\end{bmatrix}
$$

Then we can compute $\large T(\vec{u})$:

$$\large T(\vec{u}) = A\vec{u}=\begin{bmatrix}
1 & -3 \\
3 & 5\\
-1 & 7\\
\end{bmatrix}\begin{bmatrix}
2\\
-1\\
\end{bmatrix}=\begin{bmatrix}
5 \\
1 \\
-9\\
\end{bmatrix}
 $$

>[!NOTE]
>Thinking of matrix multiplication as a function let's us think of $\large A$ as something that *acts on* vectors. We can consider the question: what does $\large A$ do to vectors?

# Linear Transformations and Geometry

As mentioned, in fields such as computer graphics, we use linear transformations to manipulate shapes and images. There are a few linear transformations of note that we can visualize geometrically.

* A *shear* transformation: $\large A=\begin{bmatrix} 1 & 2 \\ 0 & 1\end{bmatrix}$


