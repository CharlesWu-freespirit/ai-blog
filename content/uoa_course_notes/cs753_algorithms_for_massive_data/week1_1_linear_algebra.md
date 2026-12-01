# Linear Algebra Recap

## Matrix Inversion

The inversion $A^{-1}$ of a matrix $A$ only exists if:

- $A$ is a square matrix
- $det(A)\ne 0$, that is, all its rows and columns are independent

### Compute inversion

For a $2\ * \ 2$ matrix $A$,
$$
‭A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}‬‭‬
$$
Its inversion can be quickly computed by:

1. find the determinant $det(A)=ad-cb$

2. swap diagonal and flip sign for others:
   $$
   ‭A = \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}‬‭‬
   $$

3. scale by $\frac{1}{det(A)}$:

$$
A^{-1}=\frac{1}{det(A)}\begin{bmatrix} d & -b \\ -c & a \end{bmatrix}‬‭‬
$$

For more complicated matrix, we can follow this process:

1. set up an augmented matrix by putting $A$ on the left and the identity matrix $I$ on the right

$$
A | I=\begin{bmatrix} 
a_{11} & a_{12} & a_{13} & ... & a_{1n} & 1 & 0 & 0 & ... & 0\\ 
a_{21} & a_{22} & a_{23} & ... & a_{2n} & 0 & 1 & 0 & ... & 0\\
&&&&...  \\
a_{n1} & a_{n2} & a_{n3} & ... & a_{nn} & 0 & 0 & 0 & ... & 1\\ 
\end{bmatrix}
$$

2. perform row-wise operations (scaling, swapping, subtractions) to convert the left side into identity matrix, what is left on the right side is the inverse matrix $A^{-1}$
   $$
   I | A^{-1}=\begin{bmatrix} 
   1 & 0 & 0 & ... & 0 & b_{11} & b_{12} & b_{13} & ... & b_{1n}\\ 
   0 & 1 & 0 & ... & 0 & b_{21} & b_{22} & b_{23} & ... & b_{2n}\\
   &&&&...  \\
   0 & 0 & 0 & ... & 1 & b_{n1} & b_{n2} & b_{n3} & ... & b_{nn}\\ 
   \end{bmatrix}
   $$

## Orthogonal Matrix

A marix $A$ is orthogonal iff. $AA^T=I$, in other words, $A^{-1}=A^T$

**Properties**:

- Rows are perpendicular to each other, so are columns: $\forall i, j \in \{0,1,2,...,n\} \ (i \neq j), <r_i,r_j>=0, <c_i, c_j> = 0$
- Norm of any row or column is 1: $\forall i\in \{0,1,2,...,n\}, ||r_i||=1, ||c_i||=1$

**Proof**:

$\forall i, j \in \{0,1,2,...,n\} \ (i \neq j)$, after transpose, $r_i$ becomes $c_i$ and $r_j$ becomes $c_j$, according to the definition of orthogonal matrix: $AA^T=I$, the element at position $(i,i)$ is 1, so $<r_i, c_i>=1$, which indicates $||r_i||=1$. Similarly, the element at position $(i,j)$ is 0, so $<r_i, c_j>=0$, therefore $<r_i,r_j>=0$

## Determinant 

Determinant of a square matrix is a scalar describing how much a matrix transformation scales space or volume when it transpose spaces, namely the ratio of the area of transformed space to original space.



The universal computation method is **row reduction (Gaussian elimination)** - convert the matrix into a up triangluar matrix using row operation, then the product of diagonal elements is the determinant.



An important conclusion:



$A$ is invertible iff. $det(A)\neq 0$.



## Eigenvalues and Eigenvectors

Matrix usually stretches, shrinks, rotates space when multiplying a vector. An eigenvector of a matrix is a **non-zero** vector that does not change its direction when being multiplied by such matrix, in mathematics:
$$
Av=\lambda v
$$
Here, $\lambda$ is the eigenvalue and $v$ is the eigenvector.

### Find eigenvalue

$$
Av=\lambda v
$$

so
$$
(A-\lambda I)v=0
$$
let $M = A-\lambda I$, then $M$ must not be invertible, proof by contradition:

suppose $M$ is invertible, then after left mulitiply $M^{-1}$ to equation (13), we have:
$$
v=0
$$
But we know eigenvector is nonzero, so the assumption is incorrect, $M$ is not invertible.



Since $A-\lambda I$ is invertible, 
$$
det(A-\lambda I)=0
$$
Solving this equation we can get the eigenvalue.



### Find eigenvector

Once the eigenvalue is know, we can plug back $\lambda$ to solve the equation:
$$
(A-\lambda I)v=0
$$
 Remember that $det(A-\lambda I)=0$, equation must have infinite number of solutions, so we usaully find the unit eigenvector by adding another constrain $||v||=1$