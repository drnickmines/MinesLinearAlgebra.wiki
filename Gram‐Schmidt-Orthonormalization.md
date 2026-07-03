In the previous lecture, we saw a few reasons why we would like to work with orthogonal bases:

* With an orthogonal basis, we can easily write a vector as a linear combination of the basis vectors.
* With an orthogonal basis, we can find the projection of a vector onto a subspace (which is the vector in the subspace *closest* to our given vector).

What we did not see is any explanation of how we can construct an orthogonal basis. The process by which we construct an orthogonal basis for a space is called *Gram-Schmidt Orthogonalization*. 

The key idea of Gram-Schmidt orthogonalization is from the previous lecture: given a vector $\vec{u}$ and a subspace $W$, we break $\vec{u}$ into a sum of vectors: 

$$\large {\vec{u}=\hat{u}+\vec{z}\quad \text{ where } \quad \hat{u}\in W \text{ and } \vec{z}\in W^\perp}$$



Once we've split $\vec{u}$ in this way, we can isolate and extract $\vec{z}$ to build a brand new vector that is guaranteed to be orthogonal to our existing subspace.

We will illustrate this algorithm first with an example, and then we will generalize it.

# A Gram-Schmidt Example

We start with a set of linearly independent vectors:

$$\large {\vec{x_1}=\begin{bmatrix} 1\\ 1\\ 1\\ 1\\ \end{bmatrix}, \vec{x_2}=\begin{bmatrix} 0\\ 1\\ 1\\ 1\\ \end{bmatrix}, \vec{x_3}=\begin{bmatrix} 0\\ 0\\ 1\\ 1\\ \end{bmatrix}}$$ 

This set is linearly independent, so it is a basis for $\large {W=\text{Span}\{\vec{x_1},\vec{x_2},\vec{x_3}\}}$. But it is not an orthogonal basis. We'll use it in the Gram-Schmidt process to get an orthogonal basis for $\large {W}$. The steps are as follows, with an explanation after each step.

1. $$\large {\vec{v_1}=\vec{x_1}, \quad W_1 = \text{Span}\{\vec{v_1}\}}$$ 

>We are building a set of vectors, and we have to start somewhere. This just gets us started. Note that $\large {W_1}$ is a subspace of $\large {W}$. 

2. $$\large {\vec{v_2}=\vec{x_2}-\text{proj}_{W_1}\vec{x_2}=\vec{x_2}-\frac{\vec{x_2}\cdot\vec{v_1}}{\lVert \vec{v_1} \rVert ^2}\vec{v_1}, \quad W_2=\text{Span}\{\vec{v_1},\vec{v_2}\}}$$ 

This yields:

$$\large {\vec{v_2}=\begin{bmatrix} 0\\ 1\\ 1\\ 1\\ \end{bmatrix}-\frac{3}{4}\begin{bmatrix} 1\\ 1\\ 1\\ 1\\ \end{bmatrix}=\begin{bmatrix} -3/4\\ 1/4\\ 1/4\\ 1/4\\ \end{bmatrix}}$$

>What have we done? We have removed the portion of $\large {\vec{x_2}}$ that lies in $\large {W_1}$, leaving only a vector orthogonal to $\large {W_1}$ (and therefore, orthogonal to $\large {\vec{v_1}}$). We now have two orthogonal vectors in $\large {\vec{v_1}}$ and $\large {\vec{v_2}}$, and we defined a subspace that includes both of them. Go ahead and double-check that $\large {\vec{v_1}}$ and $\large {\vec{v_2}}$ are orthogonal!

3. **(Optional Step)** We re-scale $\large {\vec{v_2}}$. 

$$\large {\vec{v_2}\Rightarrow\begin{bmatrix} -3\\ 1\\ 1\\ 1\\ \end{bmatrix}}$$

>We can scale $\large {\vec{v_2}}$, and it will still be orthogonal to $\large {\vec{v_1}}$. Since we're doing this by hand, we'll scale it to get rid of the fractions (when we have a computer do this, we don't scale it since computers don't dislike fractions like we do).

4. $$\large {\vec{v_3}=\vec{x_3}-\text{proj}_{W_2}\vec{x_3}=\vec{x_3}-\left(\frac{\vec{x_3}\cdot\vec{v_1}}{\lVert \vec{v_1} \rVert ^2}\vec{v_1}+\frac{\vec{x_3}\cdot\vec{v_2}}{\lVert \vec{v_2} \rVert ^2}\vec{v_2}\right)}$$

This yields:

$$\large {\vec{v_3}=\begin{bmatrix} 0\\ 0\\ 1\\ 1\\ \end{bmatrix}-\frac{2}{4}\begin{bmatrix} 1\\ 1\\ 1\\ 1\\ \end{bmatrix}-\frac{2}{12}\begin{bmatrix} -3\\ 1\\ 1\\ 1\\ \end{bmatrix} =\begin{bmatrix} 0\\ -2/3\\ 1/3\\ 1/3\\ \end{bmatrix}}$$

>We followed our pattern and removed the part of $\large {\vec{x_3}}$ that is aligned with $\large {\vec{v_1}}$ and $\large {\vec{v_2}}$, leaving a new vector $\large {\vec{v_3}}$ that is orthogonal to both. 

We now have three orthogonal (and, therefore, linearly independent) vectors in a 3-dimensional subspace, so this set $\large {\{\vec{v_1},\vec{v_2},\vec{v_3}\}}$ is an orthogonal basis for $\large {W}$.

# Gram-Schmidt in General

The general algorithm follows the pattern established in the example. At each step, we remove from our target vector any part aligned with the vectors in our growing basis, leaving something completely orthogonal to what we've built so far.

We start with a subspace and a set of linearly independent vectors: $\large {W=\text{Span}\{\vec{x_1},\vec{x_2},\dots,\vec{x_m}\}}$.

* Define $\large {\vec{v_1}}$ and $\large {W_1}$ to get started:

$$\large {\vec{v_1}=\vec{x_1}, \quad W_1=\text{Span}\{\vec{v_1}\}}$$

* Subtract from $\large {\vec{x_2}}$ the component that is in $\large {W_1}$, leaving a vector $\large {\vec{v_2}}$ that is orthogonal to $\large {W_1}$:

$$\large {\vec{v_2}=\vec{x_2}-\text{proj}_{W_1}\vec{x_2}=\vec{x_2}-\frac{\vec{x_2}\cdot\vec{v_1}}{\lVert \vec{v_1} \rVert ^2}\vec{v_1}, \quad W_2=\text{Span}\{\vec{v_1},\vec{v_2}\}}$$

* Subtract from $\large {\vec{x_3}}$ the component that is in $\large {W_2}$, leaving a vector $\large {\vec{v_3}}$ that is orthogonal to everything in $\large {W_2}$:

$$\large {\vec{v_3}=\vec{x_3}-\text{proj}_{W_2}\vec{x_3}=\vec{x_3}-\frac{\vec{x_3}\cdot\vec{v_1}}{\lVert \vec{v_1} \rVert ^2}\vec{v_1}-\frac{\vec{x_3}\cdot\vec{v_2}}{\lVert \vec{v_2} \rVert ^2}\vec{v_2}, \quad W_3=\text{Span}\{\vec{v_1},\vec{v_2},\vec{v_3}\}}$$

$$\large \vdots$$

* Subtract from $\large {\vec{x_m}}$ the component that is in $\large {W_{m-1}}$, leaving a final vector $\large {\vec{v_m}}$ that is orthogonal to everything in $\large {W_{m-1}}$:

$$\large {\vec{v}_{m}=\vec{x}_{m}-\text{proj}_{W_{m-1}}\vec{x}_{m}=\vec{x}_{m}-\frac{\vec{x}_{m}\cdot\vec{v}_{1}}{\|\vec{v}_{1}\|^2}\vec{v}_{1}-\dots-\frac{\vec{x}_{m}\cdot\vec{v}_{m-1}}{\|\vec{v}_{m-1}\|^2}\vec{v}_{m-1}}$$

At the end of this process, we have an orthogonal basis $\large {\{\vec{v}_1,\vec{v}_2,\dots,\vec{v}_m\}}$ of $\large {W}$.

>[!NOTE]
>This is a process that requires immense care and patience if we are doing it by hand. As you can imagine, only students do this by hand on HWs and tests! In practice, this is handled via computers. We will implement this in Python on an upcoming HW assignment.

## Orthonormal

If we need an *orthonormal* basis instead of just an *orthogonal* basis, we simply normalize each vector at the end of the process by dividing each vector by its length:

$$\large {\vec{u}_{i} = \frac{\vec{v}_{i}}{\|\vec{v}_{i}\|}}$$

# Section Outcomes

I can:
* Use the Gram-Schmidt algorithm to generate an orthogonal/orthonormal basis.








In the previous lecture, we saw a few reasons why we would like to work with orthogonal bases:

* With an orthogonal basis, we can easily write a vector as a linear combination of the basis vectors.
* With an orthogonal basis, we can find the projection of a vector onto a subspace (which is the vector in the subspace *closest* to our given vector).

What we did not see is any explanation of how we can have an orthogonal basis. The process by which we construct an orthogonal basis for a space is called *Gram-Schmidt Orthogonalization*. 

The key idea of Gram-Schmidt orthogonalization is from the previous lecture: given a vector $\large \vec{u}$ and a subspace $\large W$, we break $\large \vec{u}$ into a sum of vectors: 

$$\large\vec{u}=\hat{u}+\vec{z}\quad \text{ where } \quad \hat{u}\in  W \text{  and  } \vec{z}\in W^\perp$$

Once we've split $\large \vec{u}$ in this way, we can remove the part of the vector that is not orthogonal to a subspace.

We will illustrate this algorithm first with an example, and then we will generalize it.

# A Gram-Schmidt Example

We start with a set of linearly independent vectors:

$$\large \vec{x_1}=\begin{bmatrix}
1\\
1\\
1\\
1\\
\end{bmatrix}, \vec{x_2}=\begin{bmatrix}
0\\
1\\
1\\
1\\
\end{bmatrix}, \vec{x_3}=\begin{bmatrix}
0\\
0\\
1\\
1\\
\end{bmatrix}
$$ 

This set is linearly independent, so it is a basis for $\large W=\text{Span}\lbrace \vec{x_1},\vec{x_2},\vec{x_3} \rbrace$. But it is not an orthogonal basis. We'll use it in the Gram-Schmidt process to get an orthogonal basis for $\large W$. The steps are as follows, with an explanation after each step.

1. $$\large \vec{v_1}=\vec{x_1}, \quad \large W_1 = \text{Span}\lbrace \vec{v_1} \rbrace$$ 

>We are building a set of vectors, and we have to start somewhere. This just gets us started. Note that $\large W_1$ is a subspace of $\large W$. 

2. $$\large\displaystyle \vec{v_2}=\vec{x_2}-\text{proj}_{W_1}\vec{x}_2=\vec{x}_2-\frac{\vec{x_2}\cdot\vec{v_1}}{\lVert \vec{v_1} \rVert ^2}\vec{v}_1, \quad  W_2=\text{Span}\lbrace \vec{v_1},\vec{v_2} \rbrace$$ 

This is:

$$\large \vec{v_2}=\begin{bmatrix}
0\\
1\\
1\\
1\\
\end{bmatrix}-\frac{3}{4}\begin{bmatrix}
1\\
1\\
1\\
1\\
\end{bmatrix}=\begin{bmatrix}
-3/4\\
1/4\\
1/4\\
1/4\\
\end{bmatrix}
$$

>What have we done? We have removed the portion of $\large x_2$ that lies in $\large W_1$, leaving only a vector orthogonal to $\large W_1$ (and therefore, orthogonal to $\large \vec{v_1}$). We now have two orthogonal vectors in $\large \vec{v_1}$ and $\large \vec{v_2}$, and we defined a subspace that includes both of them. Go ahead and double check that $\large \vec{v_1}$ and $\large  \vec{v_2}$ are orthogonal.

3. (Optional Step). We re-scale $\large \vec{v_2}$. 

$$\large \vec{v_2}\Rightarrow\begin{bmatrix}
-3\\
1\\
1\\
1\\
\end{bmatrix}
$$

>We can scale $\large \vec{v_2}$, and it will still be orthogonal to $\large \vec{v_1}$. Since we're doing this by hand, we'll scale it to get rid of the fractions (when we have the computer do this, we don't scale it since the computer doesn't dislike fractions like we do).

4. $$\large\displaystyle \vec{v_3}=\vec{x_3}-\text{proj}_{W_2}\vec{x_3}=\vec{x_3}-\left(\frac{\vec{x_3}\cdot\vec{v_1}}{\lVert \vec{v_1} \rVert ^2}\vec{v_1}-\frac{\vec{x_3}\cdot\vec{v_2}}{\lVert \vec{v_2} \rVert ^2}\vec{v_2}\right)$$

This is:

$$\large \vec{v_3}=\begin{bmatrix}
0\\
0\\
1\\
1\\
\end{bmatrix}-\frac{2}{4}\begin{bmatrix}
1\\
1\\
1\\
1\\
\end{bmatrix}+\frac{2}{12}\begin{bmatrix}
-3\\
1\\
1\\
1\\
\end{bmatrix}
=\begin{bmatrix}
0\\
-2/3\\
1/3\\
1/3\\
\end{bmatrix}
$$

>We followed our pattern and removed the part of $\large\vec{x_3}$ that is aligned with $\large\vec{v_1}$ and $\large \vec{v_2}$, leaving a $\large \vec{v_3}$ that is orthogonal to both. 

We now have three orthogonal (and, therefore, linearly independent) vectors in a 3 dimensional subspace, so this set $\large \lbrace \vec{v_1},\vec{v_2},\vec{v_3}\rbrace$ is an orthogonal basis for $\large W$.

# Gram Schmidt in General

The general algorithm follows the pattern established in the example. At each step, we remove from our vector any part aligned with the vectors in our growing basis, leaving something completely orthogonal to what we've built so far.

We start with a subspace and a set of linearly independent vectors: $\large W=\text{Span}\lbrace \vec{x_1},\vec{x_2},\dots,\vec{x_m}\rbrace$.

* Define $\large \vec{v_1}$ and $\large W_1$ to get started:

$$\large\displaystyle \vec{v_1}=\vec{x_1}, \quad \large W=\text{Span}\lbrace \vec{v_1}\rbrace $$

* Subtract off of $\large \vec{x_2}$ the component that is in $\large W_1$, leaving a $\large \vec{v_2}$ that is orthogonal to $\large W_1$:

$$\large\displaystyle \vec{v_2}=\vec{x_2}-\text{proj}_{W_1}\vec{x_2}=\vec{x_2}-\frac{\vec{x_2}\cdot\vec{v_1}}{\lVert \vec{v_1} \rVert ^2}\vec{v_1}, \quad W_2=\text{Span}\lbrace \vec{v_1},\vec{v_2} \rbrace $$

* Subtract off of $\large \vec{x_3}$ the component that is in $\large W_2$, leaving a $\large \vec{v_3}$ that is orthogonal to everything in $\large W_2$:

$$\large\displaystyle \vec{v_3}=\vec{x_3}-\text{proj}_{W_2}\vec{x_3}=\vec{x_3}-\frac{\vec{x_3}\cdot\vec{v_1}}{\lVert \vec{v_1} \rVert ^2}\vec{v_1}-\frac{\vec{x_3}\cdot\vec{v_2}}{\lVert \vec{v_2} \rVert ^2}\vec{v_2}, \quad W_3=\text{Span}\lbrace \vec{v_1},\vec{v_2},\vec{v_3} \rbrace $$

$$\vdots$$

* Subtract off of $\large \vec{x_m}$ the component that is in $\large W_{m-1}$, leaving a $\large \vec{v_m}$ that is orthogonal to everything in $\large W_{m-1}$:

$$\large \vec{v}_{m}=\vec{x_m}-\text{proj}_{W_{m-1}}\vec{x_m}=\vec{x}_{m}-\frac{\vec{x}_{m}\cdot\vec{v}_{1}}{\|\vec{v}_{1}\|^2}\vec{v}_{1}-\dots-\frac{\vec{x}_{m}\cdot\vec{v}_{m-1}}{\|\vec{v}_{m-1}\|^2}\vec{v}_{m-1}$$

At the end of this process, we have an orthogonal basis $\large \text{Span}\lbrace \vec{v}_1,\vec{v}_2,\dots,\vec{v}_m\rbrace$ of $\large W$.

>[!NOTE]
>This is a process that requires care and patience if we are doing it by hand. As you can imagine, only students do this by hand on HWs and tests! This is usually done via a computer. We will implement this in Python on a HW assignment

## Orthonormal

If we need an *orthonormal* basis instead of just an *orthogonal* basis, we simply normalize each vector at the end (divide each vector by its length). 

# Section Outcomes

I can:
* Use Gram-Schmidt algorithm to generate an orthogonal/orthonormal basis. 
