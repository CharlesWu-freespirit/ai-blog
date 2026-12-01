# Bloom Filter

## Intro

A Bloom filter is a space-efficient, probabilistic data structure used to test set membership. While it can produce false positives, it never produces false negatives. Because of its compact size, it commonly resides in main memory as a fast preliminary check to prevent slow, expensive database queries.



## Algorithm

**Insertion**

Given a large bitset of size $n$ and $k$ hash functions, an element is mapped to $k$ bits with the hash functions, which are set to 1. 



**Query**

Given an element, find its $k$ mapped bits, if all of them are 1, then it is probably in the set, otherwise, if there is at least one 0 bit, then this element is DEFINITELY NOT in the set. When the filter give "probably in the set" but it is actually not, it is a **false positive**.

## False Positive Rate Analysis

The aim is to reduce false positive rate.

Suppose there are $n$ bits in the bitset and in total $m$ elements.

First, let us suppose there is only **one hash function**, then the probablity that a bit remains 0 is:
$$
Pr[x_i==0]=\frac{n-1}{n}\times\frac{n-1}{n}\times\frac{n-1}{n}\times\dots\times\frac{n-1}{n}=\left(\frac{n-1}{n}\right)^m
$$



Since 
$$
\left(1-\frac{1}{n}\right)^n\verb|~|\frac{1}{e}
$$
So:
$$
Pr[x_i==0]=\left(\frac{n-1}{n}\right)^m= \left(1-\frac{1}{n}\right)^{n\times\frac{m}{n}}\verb|~|e^{-\frac{m}{n}}
$$
Thus, the probility that at least one element is mapped to this bit is:
$$
Pr[x_i==1]=1-e^{-\frac{m}{n}}
$$


Now, if we have $k$ hash functions, because these functions are independent, the probability of a certain bit being 0 is simply(image it is so luck that misses the $km$ shots):
$$
Pr[x_i==0]=e^{-\frac{km}{n}}
$$
Naturally:
$$
Pr[x_i==1]=1-Pr[x_i==0]=1-e^{-\frac{km}{n}}
$$


According to the definition of the algorithm, we only consider an element possibly in the set when all bits it maps are 1, so for a new element not actually in the set, its false positive probablity is:
$$
Pr[FP]= (1-e^{-\frac{km}{n}})^k
$$


Since in practice, the number of elements $m$ and the size of the bitset $n$ is fixed, we can determine the optimal number of hash functions $k$ to reduce false positive. 



Taking the derivative of (9):

Let
$$
f(k)=(1-e^{-\frac{km}{n}})^k
$$
Since both $k$ is in both the base and the exponent, we take ln to both side:
$$
ln\ f(k)=k\ ln(1-e^{-\frac{km}{n}})
$$
Take the derivative with respect to $k$:
$$
\begin{equation}
\begin{aligned}
\frac{f^{'}(k)}{f(k)}
&=ln(1-e^{-\frac{km}{n}})+k\ \frac{e^{-\frac{km}{n}}(-1)(-\frac{m}{n})}{1-e^{-\frac{km}{n}}}\\
&=ln(1-e^{-\frac{km}{n}})+\frac{kme^{-\frac{km}{n}}}{n(1-e^{-\frac{km}{n}})}
\end{aligned}
\end{equation}
$$
Multiply $f(k)$ to both sides, we have the derivative:
$$
f^{'}(k)=(1-e^{-\frac{km}{n}})^k\left[ln(1-e^{-\frac{km}{n}})+\frac{kme^{-\frac{km}{n}}}{n(1-e^{-\frac{km}{n}})}\right]
$$
Since the first turn is nonnegative, we need to only care about the second term:

Setting the second term of (31) to zero takes some tricks:
$$
\text{Let }u=e^{-\frac{km}{n}}\\
\text{So}, \frac{km}{n}=-ln\ u
$$

$$
\text{second term}=ln\ (1-u)+\frac{-uln\ u}{1-u}=0
$$

Which gives:
$$
(1-u)ln(1-u)=u\ ln\ u
$$
This is the image of $y=xlnx$:

<img src="./pics/y_equals_x_lnx.png" alt="y_equals_x_lnx" style="zoom:33%;" />

Between 0,1 the only solution of (14) is $u=1-u$, which gives $u=\frac{1}{2}$, and we finally have:
$$
\frac{km}{n}=-ln\ \frac{1}{2}
$$
which gives:
$$
k=\frac{|B|}{|S|}ln2
$$
$|B|$ is the size of bitset, $|S|$ is the number of elements
