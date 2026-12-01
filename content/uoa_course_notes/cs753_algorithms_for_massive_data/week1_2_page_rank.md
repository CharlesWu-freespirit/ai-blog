# Page Rank

PageRank computes only the authority scores of webpages and does not perform query–document text matching. In a search engine, query matching is implemented as a separate module, while PageRank is used to rank the matched results based on their authority.

## Convergence Proof (Partial)

Theorem: If we left multiply adjacency matrix $M$ infinite times to a vector $r^{(0)}$ summing up to 1, then output converges to the eigenvector with eigenvalue of 1. In mathematics, such theorem can be expressed in:

if:
$$
\sum_ir_i^{(0)}=1 
$$
then:
$$
\lim_{k\rightarrow +\infty}M^kr^{(0)}=r \\
where\ Mr=r
$$


Here is the proof when $M$ has $n$ linear independent eigenvectors $v_1,v_2,v_3,...,v_n$. 

Since these eigenvectors are linear independent, any vector in $\mathbb{R}^n$ can be expressed by a weighted sum of them, including $r^{(0)}$:
$$
r^{(0)}=c_1v_1+c_2v_2+c_3v_3+...+c_nv_n
$$
Recall that $M$ is a column stochastic matrix, meaning:

- each entry is non-negative
- each column sums up to 1

It always has an eigen value equals 1 and other eigen values $\lambda'$ with absolute value less than 1. WLOG, let $v_1$ be the eigenvector corresponding to eigen value = 1 and it sums up to 1:
$$
\sum_iv_{1,i}=1
$$


Subsitute (5) equation (4), we have:
$$
\begin{align*}
\lim_{k\rightarrow +\infty}M^kr^{(0)} 
&= \lim_{k\rightarrow+\infty}M^k(c_1v_1+c_2v_2+c_3v_3+...+c_nv_n)\\
&= \lim_{k\rightarrow+\infty}(c_1M^kv_1+c_2M^kv_2+c_3M^kv_3+...+c_nM^kv_n)
\end{align*}
$$
 According to the definition of eigenvectors and eigenvalues:
$$
Mv_i=\lambda_iv_i
$$
When $k$ is infinitely large and $\lambda_i<1$:
$$
\lim_{k\rightarrow+\infty}M^kv_i=\lim_{k\rightarrow+\infty}M^{k-1}\lambda_iv_i=...=\lim_{k\rightarrow+\infty}\lambda_i^kv_i = 0
$$




Subsitute (5) into the equation above we have (remember that $\lambda_1 = 1$):
$$
\lim_{k\rightarrow +\infty}M^kr^{(0)} 
= \lim_{k\rightarrow+\infty}(c_1\lambda_1^kv_1+c_2\lambda_2^kv_2+c_3\lambda_3^kv_3+...+c_n\lambda_n^kv_n)  =c_1v_1
$$


**Now we only need to prove $c_1 = 1$**:

Let $e^T=[1,1,1,...,1]$, since each column of $M$ sums up to 1, we have:
$$
e^TM=e^T
$$
Left multiply (5) with $e^T$:
$$
e^TMv_i=e^Tv_i=\lambda_ie^Tv_i
$$
Therefore:
$$
(1-\lambda_i)e^Tv_i=0
$$
We already know that for $i\ne1$, $\lambda_i\ne1$, so
$$
e^Tv_i=0\ for\ i\ne1
$$
left multiply (3) with $e^T$ we have:
$$
e^Tr^{(0)}=c_1e^Tv_1+c_2e^Tv_2+c_3e^Tv_3+...+c_ne^Tv_n
$$
substitute (11) into (12):
$$
e^Tr^{(0)}=c_1e^Tv_1
$$
Subsitute (1) and (4) into (13) we have:
$$
1=c_1
$$

## Problems of vanilla PageRank

### Dead ends

If the network contains some pages that have no outbound links, leakage leads rank scores to decay to zero.



**Naive Solution: Node Pruning**

The process can be expressed in:

- Remove all dead-end nodes from the graph G to obtain a subgraph G'. In terms of the adjacency matrix M, dead-end nodes correspond to columns consisting entirely of zeros. After removing the corresponding rows and columns, the remaining edge weights must be re-normalized so that each column of the resulting matrix again sums to 1. Call this new matrix $M'$

- Compute the rank vector $r'$ of $G'$ using power iteration: 
  $$
  r'^{new}\leftarrow M'r'^{old}
  $$

- apply one more iteration to generate the final rank vector 
  $$
  r=Mr'
  $$

### Spider Trap

A spider trap is a set of nodes(at least two) pointing only to other nodes within the set. Since no rank scores flows outside the clique, this set gradually absorbs all importance.



**Solution: Teleport**



## Teleport

### For matrix without dead-end

For each node, the random surfer follows an outlinks with probability $\beta$ (a.k.a damping factor) and teleport to a random node with probability $1-\beta$. Thus, for each node, it receives importance from both the incoming links and other nodes:
$$
\begin{align*}
r_j&=\sum_{i\rightarrow j}\beta \frac{r_i}{d_i}+\sum_i (1-\beta)\frac{1}{N}r_i\\
&=\sum_{i\rightarrow j}\beta \frac{r_i}{d_i}+\frac{1-\beta}{N}
\end{align*}
$$
In matrix form, the rank vector $r$ is:
$$
\begin{align*}
r &=(\beta M+(1-\beta)[\frac{1}{N}]_{N\times N})r 
\end{align*}
$$

In pratice, the transition matrix $M$ is usually sparse and stored in special data structures to save space. Adding the teleport matrix makes it dense, therefore in practice, we use an  algebra trick:



Recall that 
$$
\sum_i r_i=1
$$
The rank vector $r$ update rule can be written as:
$$
r^{new}\leftarrow\beta Mr^{old} + (1-\beta)\frac{1}{N}\mathbf{1}
$$

### For matrix with dead-end

We add a teleporting matrix $H$ transition matrix $M$ (columns representing dead-end nodes) with $[\frac{1}{N}]_{N\times N}$ to generate $M'$. 
$$
M'=M+H
$$
where $H$ looks like:
$$
\begin{bmatrix}
\frac{1}{N} & \frac{1}{N}& ... &\frac{1}{N}&\frac{1}{N}\\
\frac{1}{N} & \frac{1}{N}& ... &\frac{1}{N}&\frac{1}{N}\\
...\\
\frac{1}{N} & \frac{1}{N}& ... &\frac{1}{N}&\frac{1}{N}\\
\end{bmatrix}
$$




Let's look at update rule for rank vector $r$:
$$
r^{new}=\beta M'r^{old} + \frac{1-\beta}{N}\mathbf{1}
$$
Let $D$ be the set of dead-end nodes, then:
$$
\begin{align*}
M'r^{old}
&=(M+H)r^{old}\\
&=Mr^{old}+\frac{1}{N}(\sum_{i\in D}r_i^{old})\mathbf{1} \\
\end{align*}
$$
Substitute this back into (21):
$$
r^{new}=\beta Mr^{old}+\frac{\beta}{N}(\sum_{i\in D}r_i^{old})\mathbf{1}+\frac{1-\beta}{N}\mathbf{1} \\
= \beta Mr^{old}+\frac{\beta \sum_{i\in D}r_i^{old}+1-\beta}{N}\mathbf{1}
$$
This formula can be interpreted in this way:

Firstly, we ignore the dead-ends and only use $M$ to update vector:
$$
r^{tmp}=\beta Mr^{old}
$$
Then we find out how much weight are retained:
$$
S=\sum_j r_j^{tmp}=\sum_j(\beta \sum_{i\rightarrow j}\frac{r_i^{old}}{d_i})=\beta \sum_{i\notin D}r_i^{old}
$$
Finally we compensate for such leakage by evenly distributing the weight to every node:
$$
r^{new}=r^{tmp}+\frac{1-S}{N}\mathbf{1}
$$
Equation (25) is equivalent to (22): subsitute (23)(24) into (25):
$$
r^{new}=\beta Mr^{old}+\frac{1-\beta \sum_{i\notin D}r_i^{old}}{N}\mathbf{1}
$$
Noted that:
$$
\sum_{i\notin D}r_i^{old}=1-\sum_{i\in D}r_i^{old}
$$
We have:
$$
r^{new}=\beta Mr^{old}+\frac{1-\beta (1-\sum_{i\in D}r_i^{old})}{N}\mathbf{1}\\
=\beta Mr^{old}+\frac{\beta \sum_{i\in D}r_i^{old}+1-\beta}{N}\mathbf{1}
$$

## Biased PageRank

Instead of teleport to any random webpage, biased PageRank restricts teleportation to a predefined subset of webpages $S$.
$$
r\leftarrow \beta Mr+(1-\beta)\frac{e_s}{|S|}
$$
Here $e_s$ is a vector with its i-th dimension set to 1 if node $i$ is in $S$. $\frac{e_s}{|S|}$ is called **preference vector**. 



In practice, a more generalized **preference vector** does not necessarily have equal weights for non-zero dimensions. 
$$
p_u=\begin{bmatrix}w_1\\w_2\\w_3\\...\\w_n\end{bmatrix}\\s.t.\ 0\le|w_i|\le1,\ \sum_iw_i=1
$$
Now, let's prove that for any preference vector $v_p$, the rank vector for iteration equation is:
$$
r^{new}\leftarrow \beta Mr^{old}+(1-\beta)p_u
$$
**Proof**:

The original update rules is:
$$
r^{new}\leftarrow (\beta M+(1-\beta)P)r^{old}
$$
where $P$ is the teleport matrix:
$$
P=\begin{bmatrix}
w_1&w_1&...&w_1\\
w_2&w_2&...&w_2\\
&...&...&\\
w_n & w_n & ...&w_n
\end{bmatrix}
$$
$P$ can be written as:
$$
P=p_ue^T\ where\ e^T=[1\ 1\ 1\ ...\ 1]
$$
Thus, 
$$
Pr^{old}=p_ue^Tr^{old}=p_u(e^Tr^{old})=p_u
$$
So:
$$
r^{new}=(\beta M + (1-\beta)P)r^{old}=\beta Mr^{old}+(1-\beta)p_u
$$

### application of biased page rank

#### topic-specific ranking

For a topic $t$, select a subset of webpages $S_t$ and compute its rank vector 
$$
r_t \leftarrow \beta Mr+\frac{1-\beta}{|S|}e_t
$$
Given a user query $q$, a classifier is used to predict its related topic $p(t|q)$ distribution. Based on this probability distribution, the final authority score $r$ can be expressed in:
$$
r=\sum_t p(t|q)r_t
$$

#### personalized PageRank

Each person has his own preference vector $p_u$ so they have different personalized rank vector $r_u$
$$
r_u^{new}\leftarrow \beta Mr_u^{old}+(1-\beta)p_u
$$
If a company has too many users, computing rank vector for each of them is computational expensive. Luckily, we can pre-compute rank vector for each basis vector and sum them up later on:



**A basis vector $e_i$** denotes an one-hot vector with 1 set to dimension i. It's similar to a unit vector for this dimension. Noted that any preference vector can be expressed as a weighted sum of several basis vectors:
$$
p_u=\sum_i w_ie_i
$$
Let $r_i$ be the rank vector with preference vector = $e_i$, then according to Linearity Theorem, rank vector can be expressed by:
$$
r_u=\sum_iw_ir_i\
$$

#### trust rank

trust rank is used to solve the problem of link spam: 



**Link Spam**

A spammer tries to maximize the PageRank of a target page. There are three kinds of we b pages for a spammer:

- inaccessible pages: the content of the pages cannot be modified by him
- accessible pages: spammers can put links in them
- owned pages: webpages owned and fully controlled by spammers.

Link spam make uses of the random teleport mechanism, using owned pages to collect weights and send it to the target, in a way accumulate importance score.



TrustRank is a biased PageRAnk with a teleport set containing only trustworthy web pages, avoding teleporting to owned pages.



**Spam Mass**

Spam mass measures the proportion of a webpage's total PageRank that originates from spam pages.
$$
SpamMass=\frac{r_p-r_p^+}{r_p}
$$
$r_p$ is the normal page rank score, namely pageRank with random teleport; $r_p^+$ represents the trust rank score - pageRank output with teleport leading to only trusted web pages. The larger this value, the more likely the page's rank score comes from suspicious link farms or spam networks, indicating a spam page.
