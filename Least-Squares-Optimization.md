Consider the following simple question: are the points $\large (1,2), (2,4), \text{ and } (3,5)$ colinear? How can we tell? If $\large (1,2)$ is on the line $\large y=mx+b$, then the equation $\large b+m(1)=2$ holds.

If $\large y=mb+b$ is a line containing all three points, then we'll be able to solve the three following equations for $\large m$ and $\large b$:

$$\large \begin{split}
b+m = 2\\
b+2m = 4\\
b+3m = 5\\
\end{split}
$$

Can we solve this system of 3 linear equations? It is overdetermined, so it's likely there is no solution. Let's take a look at the augmented matrix:

$$\large \begin{bmatrix}
1 & 1 & : & 2\\
1 & 2 & : & 4\\
1 & 3 & : & 5\\
\end{bamtrix}\sim\begin{bmatrix}
1 & 0 & : & 0\\
0 & 1 & : & 0\\
0 & 0 & : & 1\\
\end{bamtrix}
$$

There is no solution, so these three points are *not* colinear. We can verify this with a plot of the three points:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/94cc71b8-b558-4cb7-80b6-3a8722adc73f" alt="not Colinear" width="200">
</div>

# Least Squares

The example above shows one scenario where we end up with an inconsistent system. It's a fairly common predicament. We want a solution, but there isn't one! 

Here's what we do. There is no $\large \vec{x}$ such that $\large A\vec{x}=\vec{b}$, but...is there an $\large \vec{x}$ that gets close? Maybe close is good enough. Of all the possible vectors $\large \vec{x}$ is there one that minimizes the distance between $\large A\vec{x}$ and $\large \vec{b}$? 

>**Definition:** The $\vec{x}$ that minimizes the distance $\large \lVert A\vec{x}-\vec{b} \rVert$ is called the *Least Squares* solution to $\large A\vec{x}=\vec{b}$. The problem of minimizing this distance is called a *Least Squares Problem*. 

>[!NOTE]
>If $\large A\vec{x}=\vec{b}$ is inconsistent, the solution of the least squares problem gives us the "closest thing" to a solution of $\large A\vec{x}=\vec{b}$.

## Least Squares Solutions

Our goal is to minimize $\large \lVert A\vec{x}-\vec{b} \rVert$ when $\large A\vec{x}=\vec{b}$ is inconsistent. Since the system is inconsistent, we know $\large \vec{b}$ is *not* in $\large \text{Col}(A)$.

What we want is the vector in $\large \text{Col}(A)$ that is closest to $\large \vec{b}$. We have a name for this! What we want is the projection of $\large \vec{b}$ onto $\large \text{Col}(A)$. We want to solve this system instead:

$$\large A\vec{x}=\hat{b}=\text{proj}_{\text{Col}(A)}\vec{b}$$

This system is guaranteed to be consistent, because $\large \hat{b}$ is in the column space of $\large A$. Wooo! We have a consistent system! But how do we solve it? There is a slick way to do it without calculating $\large \hat{b}$ or worrying about $\large \text{Col}(A)$. The video shows this slick approach:

VIDEO

## Summary

Let's summarize what we derived in the video with a theorem:

>**Theorem:** Let $\large A$ be an $\large m\times n$ matrix, and let $\large \vec{b}$ be $\large m\times 1$. Then the least squares solution of $\large A\vec{x}=\vec{b}$ is found by solving the *normal equations*:

$$\large A^TA\vec{x}=\vec{b}$$

>As long as the columns of $\large A$ are linearly independent, the normal equations are consistent.

>[!NOTE]
>Notice that $\large A^T$ is an $\large n\times m$ matrix, so $\large A^TA$ is $\large n\times n$. 


