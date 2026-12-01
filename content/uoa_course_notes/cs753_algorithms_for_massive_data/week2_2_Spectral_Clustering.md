# Mining Social Networks 2

## Graph paritioning

A cut breaks several edges in a graph, partitioning the graph into isolated clusters.



A bi-partitioning cut leads to two disjoint groups $A$ and $B$. Define $cut(A,B)$ as the weight sum of edges connecting $A$ and $B$. 
$$
Cut(A,B)=\sum_{(u,v)\in E, u\in A, v\in B} w_{u,v}
$$


Specifically, for an unweighted graph, it's the number of edges connecting two clusters.   
$$
Cut(A,B)=|{(u,v)\in E:u\in A, v\in B}|
$$


A good parition (cut) maximize the within-group connections and minimize the between-group connections. There are three partitioning criterion:

- **min-cut**: minimize weight of connections between groups. The drawback is that this approach only minimizes between-group connections, leading to leave-one-out parition.  
  $$
  arg\ \underset{A,B}{min}\ Cut(A,B)
  $$
  
- **ratio-cut**: normalize the value by the size of both $A$ and $B$
  $$
  RatioCut(A,B)=\frac{Cut(A,B)}{|A|}+\frac{Cut(A,B)}{|B|}
  $$

- **normalized-cut(NCut)**: normalize the value by the volumn of both $A$ and $B$
  $$
  NCut(A,B)=\frac{Cut(A,B)}{vol(A)}+\frac{Cut(A,B)}{vol(B)}
  $$
  where
  $$
  vol(S)=\sum_{v\in S}deg(v)
  $$

## Spectral paritioning

Finding the solution of ratio-cut, namely determining which node is allocated to which cluster (node membership), is NP-hard. Luckily, this problem can be relaxed into a quadratic problem.

### membership vector

To convert the set membership into linear algebra, we define an n-dimensional vector $y=[y_1,y_2,...,y_n]^T$ where
$$
y_i =

\left\{

\begin{array}{ll}

+\alpha, & \text{if } v_i \in A,\\

-\beta, & \text{if } v_i \in B\\

\end{array}

\right.
$$
If we enforce the two following constraints on $y_i$:
$$
\left\{

\begin{array}{ll}

\sum_{i=1}^n y_i=0 \\
\sum_{i=1}^{n} y_i^2=n

\end{array}

\right.
$$
we have:
$$
\left\{

\begin{array}{ll}

|A|\alpha-|B|\beta=0\\
|A|\alpha^2+|B|\beta^2=n

\end{array}

\right.
$$
Solving equation (9) we have:
$$
\left\{

\begin{array}{ll}

\alpha=\sqrt{\frac{|B|}{|A|}}\\
\beta=\sqrt{\frac{|B|}{|A|}}

\end{array}

\right.
$$
Hence, 
$$
y_i=
\left\{

\begin{array}{ll}

+\sqrt{\frac{|B|}{|A|}},& \text{if } v_i\in A\\
-\sqrt{\frac{|B|}{|A|}},& \text{if } v_i\in B\\

\end{array}

\right.
$$

### edge differences

Consider the squared difference $(y_i-y_j)^2$

- if node i and node j are in the same cluster, then $y_i=y_j$, so $(y_i-y_j)^2=0$

- else, then one of them is $\alpha$ and the other is $-\beta$. Thus, 
  $$
  \begin{align*}
  (y_i-y_j)^2
  &=(\alpha+\beta)^2\\
  &=\left(\sqrt{\frac{|B|}{|A|}}+\sqrt{\frac{|A|}{|B|}}\right)^2\\
  &= \frac{|B|}{|A|}+\frac{|A|}{|B|}+2 \\
  &=\left(\frac{|B|}{|A|}+1 \right) + \left(\frac{|A|}{|B|}+1 \right)\\
  &=n\left(\frac{1}{|A|}+\frac{1}{|B|}\right)
  ‬‭‬‭\end{align*}
  $$



Thus, summing $(y_i-y_j)^2$ across all edges in the graph $G$, we have:
$$
\begin{align*}
\sum_{(u,v)\in E}w_{u,v}(y_u-y_j)^2
&=\sum_{u\in A, v\in B}w_{u,v}\cdot (\alpha + \beta)^2 \\
&=Cut(A,B)\cdot n\left(\frac{1}{|A|}+\frac{1}{|B|}\right) \\
&= n \cdot RatioCut(A,B)
\end{align*}
$$

### matrix definition

In fact, the sum of edge differences can be expressed in matrix form:



We define:

- Adjacency matrix $W$: a square matrix with $a_{i,j}$ set to $w_{i,j}$ if there is an edge connection node $i$ and $j$ and 0 otherwise. Noted that the diagonal elements are all 0.
- Degree matrix $D$: a square matrix with $a_{i,i}=\sum_{(i,j)\in E}w_{i,j}$ and $a_{i,j}=0$. 

Then:
$$
\begin{align*}
y^T(D-W)y&=y^TDy-y^TWy\\
&=\sum_{i=1}^n d_{i,i}y_i^2-\sum_{i,j=1}^n w_{i,j}y_iy_j
\end{align*}
$$
Noted that 
$$
d_{i,i}=\sum_{j=1}^nw_{i,j}=\sum_{i=1}^nw_{j,i}=\frac{1}{2}\sum_{j=1}^nw_{i,j}+\frac{1}{2}\sum_{i=1}^nw_{j,i}
$$
So
$$
\begin{align*}
y^TDy&=\sum_{i=1}^n\sum_{j=1}^nw_{i,j}y_i^2=\sum_{i,j=1}^nw_{i,j}y_i^2
\end{align*}
$$
Consider matrix $W$ is symmetric, $w_{i,j}=w_{j,i}$, therefore
$$
\begin{align*}
y^TDy=\sum_{i,j=1}^nw_{j,i}y_i^2&=\sum_{i,j=1}^n w_{i,j}y_j^2\\
&=\frac{1}{2}\sum_{i,j=1}^nw_{j,i}y_i^2+\frac{1}{2}\sum_{i,j=1}^n w_{i,j}y_j^2
\end{align*}
$$
Subsitute it back into $y^T(D-W)y$ we have:
$$
\begin{align*}
y^T(D-W)y&=\frac{1}{2}\sum_{i,j=1}^nw_{i,j}\left(y_i^2-2y_iy_j+y_j^2\right) \\
&=\frac{1}{2}\sum_{i,j=1}^nw_{i,j}\left(y_i-y_j\right)^2\\
&=\frac{n}{2}\cdot RatioCut(A,B)
\end{align*}
$$
$(D-W)$ is called **Laplacian matrix**.

### problem conversion

So far, the problem of minimizing ratio cut gets converted to:
$$
\underset{y}{argmin}\ y^T(D-W)y \\
\text{s.t. } y\in \{\sqrt{\frac{|B|}{|A|}}, -\sqrt{\frac{|A|}{|B|}}\}
$$


Unfortunately, this problem is still NP-hard. But if we relax the constraint on $y$ into the condition in (8) 
$$
\sum_iy_i=1\\
\|y\|=n
$$
namely 
$$
y\perp \mathbf{1}\\
\|y\|=n
$$
then the problem reduces to a quadratic optimization problem.



Let $L=D - W$, $L$ is called `Laplacian matrix`, the formal definition of this problem becomes:
$$
\underset{y}{argmin}\ y^TLy\\
\text{s.t. } y\perp \mathbf{1},\ \|y\|=n
$$

### Features of Laplacian Matrix

As a symmetric matrix, 

- $L$ is guaranteed to have $n$ linear independent eigenvectors: $v_1,v_2,...,v_n$
- These eigenvectors are perpendicular to each other

Since the sum of each rown is zero, namely:
$$
L\mathbf{1}=\mathbf{0}
$$
The smallest eigenvalue of $L$ is 0 and its corresponding eigenvector is $\mathbf{1}$

### Solution to the relaxed problem

The solution to the relaxed problem is:
$$
y=\sqrt{2}\ v_2\\
v_2\text{ is the second smallest eigenvector of }L
$$
Proof:

$L$ has $n$ linear independent eigenvector $v_1,v_2,v_3...v_n$, WLOG, let $v_i$ be the eigenvector corresponding to the i-th smallest eigenvalue, and their size is 1:
$$
\|v_i\|=1
$$
Any $y$ can be written as a combination of them:
$$
y=c_1v_1+c_2v_2+c_3v_3+...+c_nv_n
$$
Recall the two constraints on $y$:

1. $y\perp1$

   Since $v_1=\mathbf{1}$, then
   $$
   y\cdot \mathbf{1}=c_1v_1^2+c_2v_2v_1+c_3v_3v_1+...+c_nv_nv_1=0
   $$
   Any two eigenvectors are orthogonal:
   $$
   y\cdot \mathbf{1}=c_1v_1^2=0
   $$
   Since $v_1^2=1$, $c_1$ has to be 0.

2. $\|y\|=n$, we have:
   $$
   \|y\|=\sum_{i,j=1}^n{c_ic_j(v_i\cdot v_j)}\\
   =\sum_{i=1}^nc_i^2\|v_i\| \\
   =\sum_{i=2}^nc_i^2\|v_i\| \\
   =\sum_{i=2}^nc_i^2 \\
   =n
   $$

Applying the definition of eigenvector:
$$
Ly=c_1\lambda_1v_1+c_2\lambda_2v_2+...+c_n\lambda_nv_n
$$
Knowing that $c_1=0$, 
$$
Ly=\sum_{i=2}^n c_i\lambda_iv_i
$$
So
$$
y^TLy=\sum_{i=2}^n c_i^2\lambda_iv_i^2=\sum_{i=2}^n c_i^2\lambda_i
$$
Noticed that:
$$
\lambda_2<\lambda_3<...<\lambda_n
$$
The strategy of makeing equation (26) as small as possible is to give all the weights to $\lambda_2$

Finally we have:
$$
c_2=\sqrt{n}
$$
which makes:
$$
y=c_2v_2=\sqrt{n}\ v_2
$$


## K-way graph paritioning

- compute the eigenvectors for Laplacian matrix

- choose the eigenvectors corresponding to the smallest (k-1) **non-zero** eigenvalues: $v_2, v_3,v_4,...,v_k$

- arrange these vectors as columns in a matrix (shape: $n\times k$):
  $$
  Y=
  \begin{bmatrix}
  |&|&&|\\
  v_2&v_3&...&v_k\\
  |&|&&|\\
  \end{bmatrix}
  $$
  
- each row in the matrix $Y$ is the vector representation of each node

- use k-means to find the k clusters

  
