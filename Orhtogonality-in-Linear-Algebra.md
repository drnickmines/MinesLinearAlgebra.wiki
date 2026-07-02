The final piece in our theoretical module deals with orthogonality. Orthogonal vectors are our preferred vectors for most uses, so we need to look more closely at them. Everything in here is about orthogonality and how we can get it or use it. It's not just a random list of facts about orthogonality, though. The ideas hopefully build on each other in a logical way.

As a reminder, our key fact about orthogonality is:

>Two vectors are orthogonal if their dot product is 0.

# Orthogonal Subspaces

We'll start with a definition:

>**Definition:** Let $\large W$ be a subspace of $\large \mathbb{R}^n$. The set of all vectors orthogonal to $\large W$ is called the *orthogonal complement* of $\large W$, and we write $\large W^\perp$. 

As an example, let $\large W$ be a plane in $\large \mathbb{R}^3$ (we've seen that a plane is a subspace of $\large \mathbb{R}^3$). What is $\large W^\perp$? What vectors are orthogonal to the plane? The image reminds us that there is a single direction perpendicular to a plane:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/7b543478-0e02-497e-86f9-b0317d67a5f9" alt="ortho subspace" width="400">
</div>

There is a single basis vector orthogonal to the plane (the blue vector). The subspace is the set of all linear combinations of that basis vector. In other words, $\large W^\perp$ is a line in $\large\mathbb{R}^3$ (the red line).

>[!NOTE]
>The intuition here is that a vector space can be broken up into two independent or separate subpaces, $\large W$ and $\large W^\perp$. In data, this breaks the data into two uncorrelated bunches, two nonoverlapping sets of information. 

## The Four Subspace Theorem

There is a theorem that we will use in optimization problems in our next module:

>**Theorem:** Let $\large A$ be an $\large m\times n$ matrix. Then 
> $\large \left( \text{Row}(A)\right)^\perp=\text{Null}(A)$ and $\large \left( \text{Row}(A)\right)^\perp=\text{Null}(A^T)$.

# Orthogonal Vectors

# Orthogonal Projections

# Gram Schmidt

# Section Outcomes