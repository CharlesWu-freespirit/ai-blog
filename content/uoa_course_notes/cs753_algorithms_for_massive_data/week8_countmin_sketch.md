# CountMin Sketch

## Intro

Misra Gries algorithm hunts for the heavy hitters, yet fails to gives a frequency estimation. CountMin sketch gives an estimation to all. This algorithm uses mulitple hash functions and hash tables, mapping an element to serveral slots and increment the count by 1 for each of them.



## Algorithm

There is an input stream of $m$ elements $a_1,a_2,a_3,\dots,a_m$, $d$ hash functions, $d$ hash tables; each hash table has $w$ slots storing frequencies.



### Insertion

Given an element $a_i$, each hash function maps it to a slot in a hash table, increase the frequency of that slot by 1.



### Query

Given an element $a_i$, each hash function maps it to a slot in a hash table. Take the minimum of these slots as the output.



## Analysis

Due to hash collision, a slot's read is actually the frequency sum of all elements mapped to it. In other words, each frequency is an overestimation of the actual frequency. 



Given a threshold of heavy hitters, for an element, if the minimal of its mapped slots reaches this threshold, we consider it a heavy hitter.



Similar to bloom filter, this algorithm does not have false negative - if an element does appear more times than the threshold, then all its corresponding slots must be at least as large as its true frequency, so the minimal is larger than the threshold. However, it does have false positives, which we talk about in the remaining content.



### Best parameter setup

We use $f_x$ to denote the real frequency of the element $x$, and $\tilde{f_x}$ to represent the estimation of the frequency (using countMin Sketch algorithm, which takes the minimum of several slots). Our goal is to reduce the error $|\tilde{f_x}-f_x|$. As said above, the algorithm is always overestimating the frequency, the error can in fact be expressed as $\tilde{f_x}-f_x$.



Assume we have $d$ hash tables, each of which has $w$ slots, and $m$ elements in the stream.



#### Formal Metrics of Error

We usually use two parameters to measure the performance:

- $\epsilon$: the error tolerance. If $\tilde{f_x}-f\le\epsilon m$, we consider the result a sucess, as it does not deviate too far from the truth, otherwise it is a failure.
- $\delta$: the probability to fail. It denotes the probabilty of "the estimation deviates too far from the truth".



#### Parameter Setup

Claim: setting 
$$
w=\frac{2}{\epsilon}\text{ and } d=log_2\frac{1}{\delta}
$$

#### Proof

**one hash table**

Let us consider only one hash table, which has $w$ bins.

Consider given a particular item $x_1$, how many different items $x_i\ne x_1$ are mapped to the $x_1$'s bucket $h(x_1)$. 



Let $c_2,c_3,c_4,c_5\dots c_n$ be increment brought by $x_2,x_3,x_4,x_5,\dots x_n$ to bucket $h(x_1)$.

Since the expectation of hash collision rate is $\frac{1}{w}$, the expectation of sum of deviation $Z=c2+c3+\dots+c_n$ is:
$$
\begin{equation}
\begin{aligned}
E[Z]=E[\sum_{i=2}^n c_i]&=\sum_{i=2}^nE[c_i]\\
&=\sum_{i=2}^n \frac{c_i}{w}\\
&=\frac{1}{w}\sum_{i=2}^nc_i\\
&\le\frac{1}{w}\sum_{i=1}^nc_i=\frac{m}{w}
\end{aligned}
\end{equation}
$$
According to Markov's inequality:
$$
Pr[Z\ge a]\le\frac{E[Z]}{a}
$$
Let $a=\epsilon m$ and subsitute (2) into (3) we have:
$$
Pr[Z\ge \epsilon m]\le\frac{E[Z]}{\epsilon m}\le \frac{1}{\epsilon w}
$$
Recall that $Z$ means the deviation from truth, namely $Z=\tilde{f_x}-f_x$ so:
$$
Pr[Z\ge \epsilon m]=Pr[\tilde{f_x}\ge f_x+\epsilon m]\le \frac{1}{\epsilon w}
$$
Let the right side be $\frac{1}{2}$, we have
$$
w=\frac{2}{\epsilon}
$$
**multiple hash tables**

Since under our setting, a single table has $\frac{1}{2}$ probability of offering a seriously deviated estimation, we use multiple such tables and take the minimal to suppress such joint probability. So now, the probability that the minimal is also bad is equivalent to "all hash tables give results significantly deviating from the truth", which is:
$$
Pr[\text{minimal deviates}]=\left(\frac{1}{2}\right)^d
$$
Let this value equal to $\delta$,  we have:
$$
d=log_2\frac{1}{\delta}
$$
