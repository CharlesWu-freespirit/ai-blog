# Mining Social Networks 3

## Stubs

Each edge in a graph connects two nodes (can be the same node if it is a self loop), adding one degree to each of them. We call a combination of node and a half edge connecting to it a `stub`. Natrually, a graph with $m$ edges has $2m$ `stubs` in total.



For a node $v$ with degree $d_v$ and another node $w$ with degree $d_w$, the expected number of edges between them can be computed in this way:

Node $v$ has $d_v$ stubs, each of which must connect to one of the other $2m-1$ stubs in the graph. Among these $2m-1$ stubs, only $d_w$ of them leads to node $w$, so the expectation of a stubs from $v$ connecting to $w$ is:
$$
E[X_i]=\frac{d_w}{2m-1}
$$
$v$ has $d_v$ stubs, so the expected number of edges between nodes $v$ and $w$ are:
$$
E\left[\sum_iX_i\right]=\sum_iE[X_i]=\frac{d_vd_w}{2m-1}\approx\frac{d_vd_w}{2m}
$$

## Modularity

Modularity measures how well the graph are seperated into subgroups(communities). Its definition is: 

> the actual fraction of edges that fall within the given groups minus the expected fraction if edges were distributed at random. 

Noted that when we distribute edges randomly, we need to guarantee the degree of every node remains the same in the newly generated random graph.



If we use an ajacency matrix $M$ to express the graph, then the difference between the actual and expected number of edges connecting a single pair of nodes $v,w$ is:
$$
M_{v,w}-\frac{d_vd_w}{2m}
$$
The mathematic equation for **modularity** of a set of communities $C$ is:
$$
Q_C=\frac{1}{2m}\sum_{c_i\in C}\sum_{v,w\in c_i}\left(M_{v,w}-\frac{d_vd_w}{2m}\right)
\\=\sum_{c_i\in C}\left(e_{c_i,c_i}-a_{c_i}^2\right)
$$

- $e_{c_i,c_j}$ denotes the number of `stubs` starting from community $c_i$ and ending at community $c_j$ divided by $2m$. If $i==j$, then each edges is counted twice, in that it brings in two stubs. For instance, in the following graph:



<img src="./pics/week2_3_1.png" alt="week2_3_1" style="zoom:60%;" />
$$
e_{A,A}=\frac{6}{8}\ \ \ e_{B,B}=\frac{0}{8}\ \ \ e_{A,B}=\frac{1}{8}\ \ \ e_{B,A}=\frac{1}{8}
$$

- $a_{c_i}$ denotes the number of `stubs` starting from $c_i$. For instance, in the graph above, we have
  $$
  a_A=\frac{7}{8}\ \ \ a_B=\frac{1}{8}
  $$
  

So:
$$
Q_C=e_{A,A}-a_A^2 + e_{B,B}-a_B^2=\frac{6}{8}-(\frac{7}{8})^2+\frac{0}{8}-(\frac{1}{8})^2=-\frac{1}{32}
$$
A way of connecting adjacency matrix $M$ and $e_{c_i,c_j}$ and $a_{c_i}$ is:



<img src="./pics/week2_3_2.png" alt="week2_3_2" style="zoom:50%;" />

## Modularity maximization

We need to find a community parition such that the modularity is maximized. However, this problem is NP-hard, so we use a greedy algorithm(Newman, 2003) in practice

- similar to uni-find, initially, each node is considered a community

- we try to find a pair of communities $i,j$ connected by at least one edge such that $\Delta Q$ is maximized:
  $$
  \begin{equation}
  \begin{split}
  \Delta Q
  &=Q_{new} - Q_{old}\\
  &=((e_{i,i}+e_{j,j}+e_{i,j}+e_{j,i})-(a_i+a_j)^2+rest) - (e_{i,i}-a_i^2+e_{j,j}-a_j^2+rest)\\
  &=e_{i,j}+e_{j,i}-2a_ia_j\\
  &=2(e_{i,j}-a_{i}a_{j})
  \end{split}
  \end{equation}
  $$

- Merge these two communities

- repeat until the desired number of clusters is reached or $Q_C$ reaches its max(when $\Delta Q$ becomes negative)

