Now that we have some basics with vectors, matrices, and linear systems, we need to build up the theoretical machinery of linear algebra that will allow us to do the cool stuff. We have about a week of theory ahead of us. It's good stuff: logical, useful, and interesting. It's also full of new defintions we need to remember and use, starting with a big generalization of what it means to be a vector.

# Vector Spaces

We know vectors as lists of numbers or objects with magnitude and direction. If we look more closely, we see a long list of properties satisfied by vectors. We will list these properties. Once we do, any object that also satisfies the same properties can be treated as a vector. Then everything we know about vectors can apply to this new object. It ends up being a hugely useful abstraction!

Let's get to that list of properties with the major definition of this section. So, what makes a vector a vector? Here are some of the things we have when we talk about vectors:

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
7. Scalar multiplication is distributive: $\large c\left(\vec{u}+\vec{v}\right)=c\vec{u}+c\vec{v}$.
8. Scalar multiplication is distributive in the other possible meaning of the word: $\large \left(c+d\right)\vec{v}=c\vec{v}+d\vec{v}$.
9. Scalar multiplication is associative: $\large c\left(d\vec{v}\right)=(cd)\vec{v}$.
10. There is a scalar identity 1 such that $\large 1(\vec{v})=\vec{v}$.

There it is. Ten things that are properties of $\large \mathbb{R}^n$ and the vectors of length $\large n$. None of them are suprising or new. It seems silly to list them all out. But by carefully listing out what makes a vector a vector, we can see if other things work like vectors. If other things work like vectors, we can use all we know about linear algebra - distance, orthogonality, systems of equations, optimization, geometry, etc. - on those things! 

We listed the properties we knew for $\large \mathbb{R}^n$ and vectors. We can now generalize to any set:

>**Definition:** Let $\large V$ be a set on which two operations are defined. If the 10 properties listed above hold for all elements in $\large V$, then $\large V$ is called a *vector space*. 

##  Why make this definition?

* Subspaces are useful
* Functions as vectors is useful

