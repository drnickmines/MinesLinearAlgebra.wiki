The primary vector spaces in this course are $\large \mathbb{R}^n$, but we do want to take a day to point out that the idea extends to other settings. And one of those settings is actually useful! When we introduced vector spaces, this is what we said:

>...by carefully listing out what makes a vector a vector, we can see if other things work like vectors. If other things work like vectors, we can use all we know about linear algebra - distance, orthogonality, systems of equations, optimization, geometry, etc. - on those things!

As a reminder, here's the definition of vector space:

A *vector space* is a set of objects (called vectors) on which the operations of vector addition and scalar multiplication are defined. The following 10 properties (the first 5 deal with vector addition, and the second 5 deal with scalar multiplication) hold:

1. $\large V$ is *closed* under addition. In other words, the sum of two vectors in $\large V$ is a vector in $\large V$. 
2. Vector addition is commutative: $\large \vec{v}+\vec{u}=\vec{u}+\vec{v}$.
3. Vector addition is associative: $\large \vec{u}+\left(\vec{v}+\vec{w}\right) = \left(\vec{u}+\vec{v}\right)+\vec{w}$.
4. $\large V$ has an *additive identity*, a vector $\large \vec{0}$ such that $\large \vec{v}+\vec{0}=\vec{v}$.
5. Every vector $\large \vec{v}$ in $\large V$ has an *additive inverse*, a vector $\large -\vec{v}$ such that $\large \vec{v}+(-\vec{v})=\vec{0}$.
6. $\large V$ is *closed* under scalar multiplication. In other words, $\large c\vec{v}$ is in $\large \mathbb{R}^n$ for any $\large c$ and any $\large \vec{v}$.
7. Scalar multiplication is distributive over vector addition: $\large c\left(\vec{u}+\vec{v}\right)=c\vec{u}+c\vec{v}$.
8. Scalar multiplication is distributive over scalar addition: $\large \left(c+d\right)\vec{v}=c\vec{v}+d\vec{v}$.
9. Scalar multiplication is associative: $\large c\left(d\vec{v}\right)=(cd)\vec{v}$.
10. There is a scalar identity 1 such that $\large 1(\vec{v})=\vec{v}$.

Let's look at some other things that meet the criteria to be a vector space.

