One of the great uses of matrices is representing and solving linear systems of algebraic equations. Here's an example of a system of two equations and two unknowns:

$$\large \begin{split}
x-y&=1\\
2x+y&=6\\
\end{split}
$$

In general, a linear system could have any number of unknowns and any number of equations. Here's a general system with $\large m$ unknowns and $\large n$ equations:

$$\large \begin{split}
a_{11}x_1+a_{12}x_2+\dots+a_{1m}x_m&=b_1\\
a_{21}x_1+a_{22}x_2+\dots+a_{2m}x_m&=b_2\\
\quad \vdots \quad\quad \vdots \quad\quad\quad\quad \vdots \quad \vdots \\
a_{n1}x_1+a_{n2}x_2+\dots+a_{nm}x_m&=b_n\\
\end{split}
$$

# Solutions

We will look at what types of solutions we can get from an linear system of equations.

## Two Lines

Let's return to the system of two equations and two unknowns:

$$\large \begin{split}
x-y&=1\\
2x+y&=6\\
\end{split}
$$

These are equations of lines. A solution is the intersection of the two lines. There are three possibilities; we either have a single solution, no solution, or infinitely many solutions, as illustrated below:

<table align="center">
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/cc86d744-f025-4630-ab1e-07a5ab9ac635"
           alt="One Solution"
           width="300">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/bb1faae6-88d6-410d-af75-5c8e8892e229"
           alt="No Solution"
           width="300">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/500297a0-69d6-425c-9433-037061b13392"
           alt="Infinite Solutions"
           width="300">
    </td>
  </tr>
</table>

<br>
<br>

A solution is any $\large(x,y)$ point where both equations are satisfied simultaneously. We see that there is no solution if the lines are parallel, and there are infinitely many solutions if the two lines are really the same line (if the two equations are equivalent).

## Three Planes

What if we have 3 equations and 3 unknowns?

$$\large \begin{split}
2x+y+z&=-2\\
-x+4y-3z&=8\\
x+y-z&=1\\
\end{split}
$$

These are now equations of planes. We are now looking for points of intersection of three planes. We end up with the same result: there is either one solution, no solution, or infinitely many solutions. Here's an image of the three planes above, and we can see there is a single point of intersection:

<p align="center"
<div style="display: flex; justify-content: center; gap: 20px;">
<img src="https://github.com/user-attachments/assets/2c56452d-a633-44ec-8c65-46c566b76a0e" alt="Plane Intersect" width="400">
</div>

## Larger Systems

Most systems of linear equations in STEM applications are *much* larger than $\large 2\times 2$ or $\large 3 \times 3$. It is common to have millions of equations and unknowns in big problems in data science or differential equations. But we can no longer visualize things once we get past planes! 

The good news is that our result still holds:

>[!IMPORTANT]
> Any linear system of *any size* can have either one solution, no solution, or infinitely many solutions.

