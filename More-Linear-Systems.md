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
1 & 0 & 0 & : & 1 \\
0 & 1 & 0 & : & 2 \\
0 & 0 & 1 & : & 3
\end{bmatrix}
$$

The coefficient matrix is said to be *row equivalent* to 

$$\large \begin{bmatrix}
1 & 0 & 0 \\ 
0 & 1 & 0 \\ 
0 & 0 & 1 \\
\end{bmatrix}$$

This matrix is in *reduced row echelon form* or *rref*. This form is characterized by four requirements:

1. If there are any rows of all zeros, they occur at the bottom of the matrix.
2. The first non-zero entry in any row is a 1 (called a *leading one* or a *pivot*).
3. Each leading one is to the right of the leading one in the row above it.
4. Every other entry in the column of a leading one is a zero.

Here are a few examples of matrices in rref:

$$\large \begin{bmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}, \hspace{.2in} \begin{bmatrix}
1 & 0 & 4 & 0 \\
0 & 1 & 5 & 0 \\
0 & 0 & 0 & 1 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 \\
\end{bmatrix}, \hspace{.2in} \begin{bmatrix}
1 & 2 & 0 & 0  & 2  & 0 \\
0 & 0 & 1 & 0  & 5  & 0 \\
0 & 0 & 0 & 1  & -3 & 0 \\
0 & 0 & 0 & 0  & 0  & 1 \\
\end{bmatrix}, \hspace{.2in} \begin{bmatrix}
0 & 1 \\
0 & 0 \\
\end{bmatrix}
$$

Every matrix is row equivalent to a matrix in rref, and the process of Gaussian Elimination always ends with a matrix in rref.

## Solutions of $\large A\vec{x}=\vec{b}$

We can now describe the solution process as:

* Get the augmented matrix.
* Use Gaussian Elimination to put the matrix in rref.
* Read off the solution.

Armed with this new terminology, we can now discuss different scenarios.

# Solution Scenarios for $\large A \vec{x}=\vec{b}$

## $\large A$ is square ($\large n$ equations and $\large n$ unknowns), $\large A\vec{x}=\vec{b}$ has one solution

This is the scenario we've already seen. If $\large A$ is row equivalent to the identity matrix, then $\large A \vec{x}=\vec{b}$ is consistent and has one solution. As an example:

$$\large \begin{bmatrix}
2 & 1 & -1 & : &-1\\
-1 & 2 & 1 & : &-1\\
3& -1 & 2 & : & 15\\
\end{bmatrix}\sim \begin{bmatrix}
1 & 0 & 0 & : &2\\
0 & 1 & 0 & : &-1\\
0& 0 & 1 & : & 4\\
\end{bmatrix}
$$

In this case, we see easily that $\large x=2$, $\large y=-1$, and $\large z=4$. 


## $\large A$ is square, $\large A\vec{x}=\vec{b}$ has no solution

If $\large A$ is row equivalent to a matrix with a row of zeros, we could end up in the following scenario:

$$\large \begin{bmatrix}
1 & 2 & -1 & : &4\\
2 & 4 & 1 & : &5\\
3& 6 & -2 & : & 10\\
\end{bmatrix}\sim \begin{bmatrix}
1 & 2 & -1 & : &4\\
0 & 0 & 1 & : &-1\\
0& 0 & 0 & : & -1\\
\end{bmatrix}
$$

In this case, that last row represents the equation $\large 0x+0y+0z=-1$, which is nonsense! Arriving at an equation like this is an indication that the system has no solution.

## $\large A$ is square, $\large A\vec{x}=\vec{b}$ has infinitely many solutions

There's another possibilitey if $\large A$ is row equivalent to a matrix with a row of zeros. The following can happen:

$$\large \begin{bmatrix}
1 & 2 & -1 & : &3\\
2 & 5 & 1 & : &10\\
3& 7 & 0 & : & 13\\
\end{bmatrix}\sim \begin{bmatrix}
1 & 0 & -7 & : &-5 \\
0 & 1 & 3 & : & 4\\
0& 0 & 0 & : & 0\\
\end{bmatrix}
$$

That last equation now represents $\large 0x+0y+0z=0$, which is trivially true! What does this mean? Let's see a short video on how to interpret this scenario:

VIDEO HERE

We that when we have infinitely many solutions, we still want to describe the *solution set*. Is it every point on a line? A plane? How many free variables are there in the solution set? The answer to all these questions comes from the rref form and the process outlined in the video.


## Overdetermined System (more equations than unknowns)

If we have more equations that uknowns, the system is known as *overdetermined* or *overconstrained*. We are attempting to place too many constraints on too few variables. In this case, the matrix $\large A$ is tall and skinny. This scenario *usually*, but not always, leads to an inconsistent system.

Let's take the following system as an example:

$$\large \begin{split}
x+y+z &= 3\\
x-y+z&=1\\
x+y-z&=1\\
2x+y+z&=4\\
x+2y+2z&=9\\
\end{split}
$$

This turns into an augmented matrix, which we put into rref. We have:

$$\large \begin{bmatrix}
1 & 1 & 1 & : &3\\
1 & -1 & 1 & : &1\\
1& 1 & -1 & : & 1\\
2& 1 & 1 & : & 4\\
1& 2 & 2 & : & 9\\
\end{bmatrix}\sim \begin{bmatrix}
1 & 1 & 1 & : &3 \\
0 & 1 & 0 & : & 1\\
0& 0 & 1 & : & 1\\
0 & 0 & 0 & : & 0 \\
0 & 0 & 0 & : & 4 \\
\end{bmatrix}
$$

The last row of the augmented system in rref gives us the contradiction to know this system is inconsistent.

>[!NOTE]
>It is possible for an overdetermined system to be consistent if some of the equations are redundant. If this happens, there will be a row (or rows) of zeros at the bottom of the augmented matrix in rref.

## Underdetermined System (more unknowns than equations)

# More on Solution Sets

conclusions on what rref forms mean and how to get solution sets

what we can tell from rref form of a matrix

thm: rref is identity, then ax=b has a unique sol

# Rank

relates to solutions but also to data

# Section Outcomes

I can:
* Recognize if a matrix is in rref.
* Put any matrix into rref using Gaussian elimination.
* Solve any system of equations using Gaussian elimination.
* Parametrically describe the solution set when there are infinitely many solutions.
