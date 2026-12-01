# Universal Hashing

## Universal Hashing

Universal hashing is a technique in computer science where a hash function is chosen randomly from a predefined family of hash functions at runtime.



By randomized selection of the hash function, universal hashing prevents an adversary from picking inputs that force worst-case performance (‭$O(n)$‬‭‬‭‬‭‬ collision chains), guaranteeing expected ‭$O(1)$‬‭‬‭‬‭‬ time complexity for hash table operations regardless of the input data.



The general idea is that at runtime, the system picks a hash function from some hash family uniformly. Since the attacker does not know which function is selected, he cannot construct a worst-case key set in advance.



Let ‭$U$‬ be the universe of all possible keys, and let ‭$M = \{0, 1, \dots, n-1\}$‬‭‬‭‬‭‬‭‬ ‭‬‭‬ ‭‬‭‬ ‭‬‭‬‭‬ be the target set of hash table slots. A finite family of hash functions ‭$H = \{h : U \to M\}$‬‭‬‭‬‭‬‭‬ ‭‬‭‬‭‬‭‬ is called **universal** if, for any pair of distinct input $x,y\in U$ such that $x\ne y$, the expectation of collision when choosing an $h$ uniformly at random from $H$ is less than $\frac{1}{n}$



Mathematically:
$$
\forall x,y\in U, x\ne y, Pr_h[h(x)=h(y)]<\frac{1}{n}
$$
where:
$$
Pr_h[h(x)=h(y)]=\frac{1}{|H|}\sum_{h_i\in H}\mathbf{1}[h_i(x)==h_i(y)]
$$
Another way of putting it is: for any $x\ne y$, at most $\frac{|H|}{n}$ hash functions in $H$ maps them to the same value.

## example: universal hash family for integer scalars

To hash an integer $x$ into a single value in $\{0,1,2,...,n-1\}$, we:

- pick a prime number $p$ such that $p>n$

- sample two integers $a,b$ subject to $0<a<p, 0\le b<p$

- the hash function is:
  $$
  h_{a,b}(x)=((ax+b)\ mod\ p)\ mod\ n
  $$

 The universal hashing family is set of $h_{a.b}$ for different $a,b$

## example: universal hash for integer vectors

To hash an array of integers $X=\{x_1,x_2,...,x_d\}$ (consider it a column vector) into a single value in $\{0,1,2,...,n-1\}$, we may:

- randomly pick $d$ hash functions $h_1,h_2,...,h_d$ from some universal hash family

- apply these hash functions to each dimension separately $h_i(x_i)$

- add them up and mod $n$:
  $$
  h(X)=h_1(x_1)+h_2(x_2)+...+h_d(x_d)\ \mod\ n
  $$

Cater-Wegman has proved that $h(X)$ is a valid universal function



In practice, we use another formula to generate hash value:

Practical hash function: For a large prime number $p>n$ and $0 < 𝑎_i < 𝑝$ ($i=1,2,...,d$) , and $0 \le 𝑎_0 < p$
$$
h_{a_0,a_1,a_2,...a_d}(X)=((a_0+a_1x_1+a_2x_2+...+a_dx_d)\ mod\ p)\ mod\ n
$$

## Dictionary operation complexity analysis

Search time complexity: $O(1+|list\ size|)$

The expected size of each list(hash bucket) can be computed in this way:

Suppose there are $|S|<n$ elements in the dictionary

Given an element $x$ in list $L_x$, for another element $y$, we define $X_y$ as:
$$
X_y=\left\{

\begin{array}{ll}

1\ \ y\in L_x \\
0\ \ \text{otherwise}

\end{array}

\right.
$$
Then
$$
E[size\ of\ L_x] = 1+E[\sum_{y\in S-\{x\}}X_y]\\
=1+\sum_{y\in S-\{x\}}E[X_y]\\
\le1+\frac{|S|-1}{n}\le 2
$$
Hence, the expected search time complexity is $O(1)$
