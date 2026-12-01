# Locality-Sensitive Hashing

## Similarity Search Problem

The general problem definition is to find near-neighbors in high-dimensional space. In real-world, many problems fall into this category:

- duplicate website detection
- customers with similar purchase history
- image with similar features

Formally, this problem can be defined as:

Givne a data set $X$ of $n$ points in some high-dimensional space, a similarity function $sim(\cdot)$ and a threshold $s$. The goal is to find all similar pairs $x_i, x_j$ such that $sim(x_i,x_j)\ge s$.



Naively, the process cost $O(n^2)$ time.



## Jaccard Similarity

The Jaccard Similarity of two sets $S$ and $T$ is the ratio of intersection size to union size. It is like IoU.
$$
J(S,T)=\frac{|S \cap N|}{|S\cup N|}
$$

## Similar Document Search Problem

Given $n$ documents, find all near-duplicate pairs with Jaccard Similarity.



The solution framework can be divided into three parts:

- Shingling: convert documents to sets
- MinHash: convert sets to short signatures, preserving Jaccard Similarity
- Locality-sensitive hashing: focus on candidate pairs which are likely to be similar, while avoding $O(n^2)$ time cost

## Shingling

Directly storing words or phrases in a set is a bad idea in that it loses word temporal relationship. 



Similar to 1-D CNN, we can have a fixed window of size $k$ sliding over the documents. At each time step,  all the words inside the window, which is called a k-shingle, is considered an entity and added to the set. 



Suppose we have a table mapping each shingle to a unique integer id, we can convert the set into a new set of integers. In this way, two similar documents are likely to have highly similar Shingling sets.



The choosing of hyperparameter $k$ is important. Here are some empirical suggestions:

- k=5 for short documents
- k=10 for long documents

## MinHash

### Algorithm details

Turn a interger Shingling sets into a bitset (binary vectors). We can convert each bitset into a column and stack them together into a binary matrix. For instance, suppose we have 4 documents and 7 different shinglings, the binary matrix could look like:
$$
S_1\ S_2\ S_3\ S_4 \\
\begin{bmatrix}
1&1&1&0\\
1&1&0&1\\
0&1&0&1\\
0&0&0&1\\
1&0&0&1\\
1&1&1&0\\
1&0&1&0\\
\end{bmatrix}
$$
A minhash function can be defined as:

- Reorder the matrix row-wisely following some permutation $\pi$. (the relative row order is only related to how we map each shingle to an integer)

- The min hash value of each column is the smallest index $i$ with $S_{\pi}[i]=1$. In other words:
  $$
  minHash(S)=\underset{i}{argmin}\{\ S_{\pi}[i]=1\ \}
  $$
  

Different permutations lead to different the minhash value for a set, for instance, given the original matrix above, if the permutation $\pi$ is:
$$
[4,2,7,1,6,3,5]
$$
which means: 

- row 1 in original matrix becomes row 4 in permutated matrix
- row 2 in original matrix becomes row 2 in permutated matrix
- row 3 in original matrix becomes row 7 in permutated matrix
- ...
- row i in original matrix becomes row $\pi[i]$ in permutated matrix 

In other words, the permutated matrix looks like:
$$
S_1\ S_2\ S_3\ S_4 \\
\begin{bmatrix}
0&0&0&1\\
1&1&0&1\\
1&1&1&0\\
1&1&1&0\\
1&0&1&0\\
1&0&0&1\\
0&1&0&1\\
\end{bmatrix}
$$
Under this setting, the minhash value for $S_1,S_2,S_3,S_4$ are:
$$
[2,2,3,1]
$$
In fact, a faster way of computing minhash value is to treat the vector as a mask and find the smallest number in the masked permutation $\pi\text{ mask } S$ :
$$
minHash(S_i)=min\{\pi\ bitmask\ S_i \}
$$




This tuple make a row in **signature matrix**.

### connection to Jaccard Similarity

The probability of hash collision using minHash is the same as Jaccard Similarity:
$$
Pr[h(S)=h(T)]=J(S,T)
$$
Noted that for the two columns for $S$ and $T$, values for each row can only have 4 cases:

|        |  S   |  T   |
| :----: | :--: | :--: |
| case a |  1   |  1   |
| case b |  1   |  0   |
| case c |  0   |  1   |
| case d |  0   |  0   |

$minHash(S)=minHash(T)$ only when the first non-zero (case d) row is case a. Similarly, $minHash(S)\ne minHash(T)$ only when the first non-zero row is either case b or case c. Therefore,
$$
Pr[h(S)=h(T)]=\frac{case\ a}{case\ a+case\ b+case\ c}=JaccardSim(S,T)
$$

### document signatures

Given a document, we can generate its 0-1 vector using the aforementioned approach. Based on that, $d$ random permutations can be sampled, representing $d$ minhash functions. The vector made up of the $d$ hash results is called the vector **signature** of the document.



Theorem:

>  Given two documents, their Jaccard Similarity equals to the expected similarity of their signatures, namely the fraction of collisions $\frac{\text{number of collisions}}{d}$.

Proof:

Let random variable $X_i=1$ if two signatures collide at the i-th dimension
$$
\mathbf{E}[\frac{\text{no.collision}}{d}]=\frac{1}{d}\mathbf{E}[\sum_{i=1}^d X_i]=\frac{1}{d}\sum_{i=1}^d\mathbf{E}[X_i]
$$
 subsitute (18) into (20):
$$
\frac{1}{d}\sum_{i=1}^d\mathbf{E}[X_i]=\frac{1}{d}\cdot d\cdot J(S,T)=J(S,T)
$$


A natural question is: why don't we use the original binary matrix, but to convert it into signature matrix? That is because we need to reduce the row number - the original matrix have the number of rows same as the vocabulary(shingling) size 

### In practice: one-pass minhash

Generating a permutation for large $n$ is time consuming. A shortcut is to sample a random hash function mapping each element in the array $[0,1,2,3,...,n-1]$ to new ones. The generated new array is considered a new permutation. 



Although this approach does not guarantee zero repetitions in new permutations, the the chance is remote since hash collision is real.



In a nutshell, one-pass minHash can be concluded as:

- sample a hash function from a universal hash family
- apply this function to every index $i$ with its element equals to 1 ($S[i]=1$) to generate the mapped index $i'$
- return the smallest mapped index $i'$

## Locality Sensitive Hash

### Algorithm introduction

After applying minHash to generate the signature matrix $M$ of $d$ rows, we may further partition it into $b$ non-overlapping bands, each of which consists of $r$ rows. Naturally we have:
$$
d=b\cdot r
$$
<img src="./pics/week5_1.png" alt="week5_1" style="zoom:50%;" />

Within each band, we may further compress the columns into scalars - imaging using some general hash function to map each column into a bucket number. The intuition is that if two columns are identical, they should be allocated to the same buckets. Recall that a universal hash function looks like: 
$$
hash([x_1,x_2,x_3,\dots,x_k])=(a_0+a_1x_1+a_2x_2+a_3x_3+\dots+a_dx_d)\text{ mod p mod n}
$$
To reduce hash collision, we usually pick a very large $n$.



We consider two documents a candidate similar pair if they have the same hash value in at least one band.

### analysis of hyperparameters b and r

Suppose two documents $S,T$ have $J(S,T)=s$, then the probability of they having the same value in one dimension is also $s$.



For a single band consisting of $r$ rows, 

- the probability of $S,T$ having the same hash value is: $s^r$
- the probability of they having different hash value is: $1-s^r$

From a global scope, 

- the probability of $S,T$ having different hash values in all $b$ bands is: $(1-s^r)^b$
- the probability of they having the same hash value in at least one band is: $1-(1-s^r)^b$

 In other words, the probability of $S,T$ being considered a candidate pair is:
$$
Pr[candidate(S,T)]=1-(1-s^r)^b
$$
Fixing $r,b$, we can plot a curve with $s$ being the independent variable:

<img src="./pics/week5_2.png" alt="image-20260822113343516" style="zoom:70%;" />Given a threshold $\lambda$, the orange region is false negative and yellow region is false positive. 



## SimHash

Given two documents' vector representations $x, y$, we can sample a same-lengthed vector $r$ from Gaussian distribution, and map these documents into $\{+1,-1\}$:
$$
h_r(x)=\left\{

\begin{array}{ll}
1\text{ if }cos(x, r)\ge 0
\\
0 \text{ if }cos(x,r)< 0

\end{array}

\right.
$$
simHash is a binary hash function. 



We can have multiple such simhash functions just like in locality sensitive hashiing. In other words, a norm vector here is like a permutation in minHash, both map a document into a scalar.
