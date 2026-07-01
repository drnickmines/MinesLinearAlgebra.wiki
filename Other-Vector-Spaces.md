The primary vector spaces in this course are $\large \mathbb{R}^n$, but we do want to take a day to point out that the idea extends to other settings. And one of those settings is actually useful! When we introduced vector spaces, this is what we said:

>...by carefully listing out what makes a vector a vector, we can see if other things work like vectors. If other things work like vectors, we can use all we know about linear algebra - distance, orthogonality, systems of equations, optimization, geometry, etc. - on those things!

As a reminder, here's the definition of vector space:

A *vector space* is a set of objects (called vectors) on which the operations of vector addition and scalar multiplication are defined. The following 10 properties (the first 5 deal with vector addition, and the second 5 deal with scalar multiplication) hold:

1. $\large V$ is *closed* under addition. In other words, the sum of two vectors in $\large V$ is a vector in $\large V$. 
2. Vector addition is commutative: $\large \vec{v}+\vec{u}=\vec{u}+\vec{v}$.
3. Vector addition is associative: $\large \vec{u}+\left(\vec{v}+\vec{w}\right) = \left(\vec{u}+\vec{v}\right)+\vec{w}$.
4. $\large V$ has an *additive identity*, a vector $\large \vec{0}$ such that $\large \vec{v}+\vec{0}=\vec{v}$.
5. Every vector $\large \vec{v}$ in $\large V$ has an *additive inverse*, a vector $\large -\vec{v}$ such that $\large \vec{v}+(-\vec{v})=\vec{0}$.
6. $\large V$ is *closed* under scalar multiplication. In other words, $\large c\vec{v}$ is in $\large Let's get to that list of properties with the major definition of this section. So, what makes a vector a vector? Here are some of the things we have when we talk about vectors:

* A space containing the vectors, $\large \mathbb{R}^n$.
* Vector addition.
* Scalar multiplication.

And with these things, we have the following 10 properties (the first 5 deal with vector addition, and the second 5 deal with scalar multiplication):

1. $\large \mathbb{R}^n$ is *closed* under addition. In other words, the sum of two vectors in $\large \mathbb{R}^n$ is a vector in $\large \mathbb{R}^n$.
2. Vector addition is commutative: $\large \vec{v}+\vec{u}=\vec{u}+\vec{v}$.
3. Vector addition is associative: $\large \vec{u}+\left(\vec{v}+\vec{w}\right) = \left(\vec{u}+\vec{v}\right)+\vec{w}$.
4. $\large \mathbb{R}^n$ has an *additive identity*, a vector $\large \vec{0}$ such that $\large \vec{v}+\vec{0}=\vec{v}$.
5. Every vector $\large \vec{v}$ in $\large \mathbb{R}^n$ has an *additive inverse*, a vector $\large -\vec{v}$ such that $\large \vec{v}+(-\vec{v})=\vec{0}$.
6. $\large \mathbb{R}^n$ is *closed* under scalar multiplication. In other words, $\large c\vec{v}$ is in $\large \mathbb{R}^n$ for any $\large c$ and any $\large \vec{v}$.
7. Scalar multiplication is distributive over vector addition: $\large c\left(\vec{u}+\vec{v}\right)=c\vec{u}+c\vec{v}$.
8. Scalar multiplication is distributive over scalar addition: $\large \left(c+d\right)\vec{v}=c\vec{v}+d\vec{v}$.
9. Scalar multiplication is associative: $\large c\left(d\vec{v}\right)=(cd)\vec{v}$.
10. There is a scalar identity 1 such that $\large 1(\vec{v})=\vec{v}$.
$ for any $\large c$ and any $\large \vec{v}$.
7. Scalar multiplication is distributive over vector addition: $\large c\left(\vec{u}+\vec{v}\right)=c\vec{u}+c\vec{v}$.
8. Scalar multiplication is distributive over scalar addition: $\large \left(c+d\right)\vec{v}=c\vec{v}+d\vec{v}$.
9. Scalar multiplication is associative: $\large c\left(d\vec{v}\right)=(cd)\vec{v}$.
10. There is a scalar identity 1 such that $\large 1(\vec{v})=\vec{v}$.

Let's look at some other things that meet the criteria to be a vector space. We'll start with some warm up examples to gain familiarity with the definition, and then we'll introduce that actually useful example of a vector space.

# Some Warm Up Examples

## A Vector Space of Matrices

Let $\large M_{2,3}$ be the set of all $\large 2 \times 3$ matrices. Addition of matrices is defined, as is scalar multiplication. Do the 10 properties hold? Let's look at one of them. If $\large A$ and $\large B$ are both $\large 2 times 3$ matrices, is $\large A+B$ also in $\large M_{2,3}$? Yes, so this set is closed under addition. The other 9 properties all hold, so this is a vector space.

What is the dimension of $\large M_{2,3}$? The following matrices make up a basis:

$$\large \begin{bmatrix}
1 & 0 & 0 \\
0 & 0 & 0 \\
\end{bmatrix} \quad
\begin{bmatrix}
0 & 1 & 0 \\
0 & 0 & 0 \\
\end{bmatrix} \quad
\begin{bmatrix}
0 & 0 & 1 \\
0 & 0 & 0 \\
\end{bmatrix} \quad
\begin{bmatrix}
0 & 0 & 0 \\
1 & 0 & 0 \\
\end{bmatrix} \quad
\begin{bmatrix}
0 & 0 & 0 \\
0 & 1 & 0 \\
\end{bmatrix}\quad
\begin{bmatrix}
0 & 0 & 0 \\
0 & 0 & 1 \\
\end{bmatrix} \quad


$$


## Polynomial Spaces

## Not A Space! 

# Function Spaces

## Fourier Series

# Function Spaces
