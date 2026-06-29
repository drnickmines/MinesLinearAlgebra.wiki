In an earlier section, we read "Essentially, the rank of a matrix is an indicator of how much of the information in the matrix is unique and how much is redundant." We are now in a position to make the idea of "redundant" rows in a matrix more explicit. 

A set of vectors is called *linearly independent* if the set contains no redundant information. Mathematically, this leads to the following equivalent definitions:

>**Definition:** A set of vectors $\large \vec{v_1},\vec{v_2},\dots,\vec{v_m}$ is *linearly independent* if none of the vectors can be written as a linear comination of the others.

This, of course, leads to another definition:

>**Definition:** A set of vectors $\large \vec{v_1},\vec{v_2},\dots,\vec{v_m}$ is *linearly dependent* if at least one of the vectors can be written as a linear combination of the others. 

Linear independence is how we measure the amount of redundancy in a dataset or a system of equations. It's how we quantify the amount of "unique" information in a matrix. With this idea, we can update our definition of the rank of a matrix. 

>**Old definition:** The *rank* of a matrix $\large A$ is the number of leading ones in rref of $\large A$.

>**New definition:** The *rank* of a matrix $\large A$ is the number of linearly independent rows (or columns, it turns out this number is always the same for all matrices) of $\large A$.


# Alternate Definition

The definitions above are the most intuitive definitions for linear independence/dependence, but there is an alternate, equivalent definition that is often useful in proving things:

>**Definition:** A set of vectors $\large \vec{v_1},\vec{v_2},\dots,\vec{v_m}$ is *linearly independent* if the system of linear equations:

$$\large c_1\vec{v_1}+c_2\vec{v_2}+\dots+c_m\vec{v_m}=0$$

> has only one solution, $\large c_1=c_2=\dots=c_m=0$, known as the *trivial solution*. Otherwise, it is *linearly dependent*.  

Let's see how this is an equivalent definition: 

>Consider the system of equations in this definition: $\large c_1\vec{v_1}+c_2\vec{v_2}+\dots+c_m\vec{v_m}=0$. Let's say there's a solution with $\large c_1\ne 0$. Then we can write $\large c_1\vec{v_1}=-c_2\vec{v_2}-\dots-c_m\vec{v_m}$, so we can write $\vec{v_1}$ as a linear comingation of the others, and the set of vectors is linearly dependent.
