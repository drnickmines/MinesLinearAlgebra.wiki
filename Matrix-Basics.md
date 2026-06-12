Linear Algebra deals primarily with <ins>matrices</ins>, which are boxes of numbers. Here's an example of a matrix:

$$
\large A = \begin{bmatrix}
3 & -1 & 4\\
-5 & 0 & 2\\
\end{bmatrix}
$$

We typically use capital letters to denote matrices. The matrix $\large A$ in the example above is a $\large 2\times 3$ matrix, which means it has 2 rows and 3 columns. To pick out an individual element of a matrix (one number in the box), we use a subscript notation. In the example above, we could write $\large A_{1,2}=-1$ because the element in the first row and second column is a $\large -1$.

>[!IMPORTANT]
>By convention, we always use a (row,column) convention when working with matrices.

>[!NOTE]
>Most matrices we encounter in STEM applications are very large, with hundreds or thousands of rows and/or columns. In this class, we'll do all our hand calculations using small matrices with up to 5-6 rows/columns. We'll work with larger matrices in our Python labs.

# Basic Definitions and Calculations

This is a list of some basic matrix operations with examples:

* Addition/subtraction works by corresponding components: 

$$\large \begin{bmatrix}
2 & 3 \\
4 & -1 \\
\end{bmatrix} + 
\begin{bmatrix}
1 & 0 \\
-2 & 6 \\
\end{bmatrix} = 
\begin{bmatrix} 
3 & 3\\
2 & 5 \\
\end{bmatrix}$$

* Scalar multiplication also works by component:

$$\large 3\begin{bmatrix}
6 & -4 \\
2 & 0 \\
3 & 1 \\
\end{bmatrix} = 
\begin{bmatrix} 
18 & -12\\
6 & 0 \\
9 & 3\\
\end{bmatrix}$$

* The <ins>transpose</ins> of a matrix, denoted $\large A^T$, is the matrix we get if we turn the rows of $\large A$ into columnns (or, equivalently, the columns into rows):

$$\large \begin{bmatrix}
6 & -4 \\
2 & 0 \\
3 & 1 \\
\end{bmatrix}^T = 
\begin{bmatrix} 
6 & 2 & 3\\
-4 & 0 & 1 \\
\end{bmatrix}$$

* A <ins>square matrix</ins> is a matrix that has the same number of rows and columns (a $\large 2\times 2$, a $\large 3\times 3$, etc.)

* The identity matrix $\large I$  is a *square* matrix with this form:

$$\large I = \begin{bmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1 \\
\end{bmatrix}
$$

* A zero matrix can be any size and consists only of 0's.

* Vectors can be considered 1-dimensional matrices. So, 

$$\large \vec{x} = \begin{bmatrix}
3 \\
-2 \\
1\\
\end{bmatrix} \text{, a column vector is a  } 3\times 1 \text{  matrix  }
$$

$$\large \vec{y} = \begin{bmatrix}
4 & 1 & -1 & 5\\
\end{bmatrix} \text{, a row vector is a  } 1\times 4 \text{  matrix  }
$$

* The <ins>diagonal</ins> of a *square* matrix is the line of elements connecting the upper left element to the bottom right element. 

* The <ins>trace</ins> of a square matrix is the sum of the elements along the diagonal. 

# Determinants

Every *square* matrix is associated with a number called a <ins>determinant</ins>. For larger matrices, computing a determinant can be difficult. But we will only need to compute determinants for $\large 2\times 2$ matrices, and that computation is straightforward:

$$\large \det\begin{bmatrix}
3 & 8 \\
-1 & 6\\
\end{bmatrix} = (3)(6)-(-1)(8)=26
$$

The determinant is the difference of the product of the diagonal elements times the off-diagonal elements of the matrix.

# Matrix Multiplication

The product of two matrices has a trickier definition than addition or subtraction. The product $\large C=AB$ is defined as follows:

$$\large C_{i,j}=\text{ the dot product of the ith row of A with the jth column of B}$$

Here's a video example of how this works:

<div align="center">
      <a href="https://youtu.be/cXi0OSak530">
     <img 
      src="https://img.youtube.com/vi/cXi0OSak530/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

Because of this definition, matrix multiplication is not always defined. For $\large C=AB$ to exist, the number of columns of $\large A$ must equal the number of rows of $\large B$. 

The video shows a larger example, but we will primarily see matrix multiplication between a $\large 2\times 2$ matrix and a column vector in the following way:

$$\large \begin{bmatrix}
2 & -1 \\
4 & 1 \\
\end{bmatrix}\begin{bmatrix}
v_1 \\
v_2 \\
\end{bmatrix}=\begin{bmatrix}
2v_1-v_2 \\
4v_1+v_2 \\
\end{bmatrix}
$$

# Linear Systems of Equations

One reason matrix multiplication has such a funny definition is because it allows us to take a linear system like this:

$$\large 
\begin{align}
3x-4y&=7\\
-x+2y&=4\\
\end{align}
$$

and write it as a matrix vector equation like this:

$$\large A\vec{x} = \vec{b} \text{ with } A=\begin{bmatrix}
3 & -4 \\
-1 & 2 \\
\end{bmatrix}, \vec{x} = \begin{bmatrix}
x \\
y \\
\end{bmatrix}, \text{ and } \vec{b}=\begin{bmatrix}
7 \\
4 \\
\end{bmatrix}
$$

If we perform the matrix multiplication in $\large A\vec{x}=\vec{b}$, we see that the matrix vector equation really does represent the linear system of equations. The matrix $\large A$ is called the <ins>coefficient matrix</ins>.

Any time we see something like $\large A\vec{x}=\vec{b}$, we should recognize that we are dealing with a system of equations and unknowns. 

# Eigenvalues and Eigenvectors

For a *square* matrix $\large A$, we are interested in *nonzero* vectors $\large \vec{v}$ and corresponding scalars $\large \lambda$ such that

$$\large A\vec{v}=\lambda \vec{v} \text{ or, rearranging, } \left(A-\lambda I\right)\vec{v} = \vec{0}$$

Such vectors are called <ins>eigenvectors</ins>, and the corresponding scalars are called <ins>eigenvalues</ins>. **All our solution techniques for systems of DEs will depend on finding eigenvalues and eigenvectors for a matrix.** 

>[!NOTE]
>From linear algebra, we know the eigenvector equation $\large \left(A-\lambda I\right)\vec{v} = \vec{0}$ has a nonzero solution $\large \vec{v}$ if and only if $\large \det(A-\lambda I)=0$. This leads to a two step process for solving the *eigenproblem* for $\large A$:

1. Set $\large \det(A-\lambda I)=0$. This will be a polynomial, known as the *characteristic polynomial*, whose roots are the eigenvalues.
2. For each eigenvalue, solve the system of equations $\large (A-\lambda I)\vec{v}=\vec{0}$ for the corresponding eigenvector.

>[!NOTE]
>In step 2, we always get a system of equations that is *underdetermined*, meaning the two equations are redundant. This means there are actually infinitely many eigenvectors, all constant nonzero multiples of each other. This is normal and should not be surprising. We try to choose an eigenvector that is simple (we choose integers if we can). 

Let's see how this is done:

<div align="center">
      <a href="https://youtu.be/NWvxbvJ7154">
     <img 
      src="https://img.youtube.com/vi/NWvxbvJ7154/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

This video shows how to handle complex eigenvalues/vectors.

<div align="center">
      <a href="https://youtu.be/26V11lxE_Kk">
     <img 
      src="https://img.youtube.com/vi/26V11lxE_Kk/0.jpg" 
      alt="Directional Derivative" 
      style="width:100%;">
      </a>
    </div>

# Section Outcomes

I can:
* Use linear algebra terminology and notation.
* Perform basic matrix computations.
* Multiply matrices together (or recognize when the matrix product does not exist).
* Compute determinants for $\large 2\times 2$ matrices.
* Find eigenvalues and eigenvectors for $\large 2 \times 2$  matrices.
