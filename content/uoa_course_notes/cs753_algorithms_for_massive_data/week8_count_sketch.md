# Count Sketch

## Algorithm

### Insertion

In CountMin sketch, we map each element to different slots in multiple hash tables, and increment their count by 1. Here in Count Sketch, we have another binary function per hash table mapping an element to $\{+1, -1\}$, based on which we add 1 to or minus 1 from the slot. In other words, each hash table has a pair of $<h_i, s_i>$, with the former maps to a position(slot), and the later maps to +1 or -1.

### Query

Given an element $a_i$, each hash function maps it to a slot in a hash table. Take the median of these slots as the output.

## Analysis

#### Formal Metrics of Error

We usually use two parameters to measure the performance:

- $\epsilon$: the error tolerance. If $|\tilde{f_x}-f|\le\epsilon m$, we consider the result a sucess, as it does not deviate too far from the truth, otherwise it is a failure.
- $\delta$: the probability to fail. It denotes the probabilty of "the estimation deviates too far from the truth".



#### Parameter Setup

Claim: setting 
$$
w=\frac{4}{\epsilon^2}\text{ and } d=8ln\frac{1}{\delta}
$$

#### Proof

##### One hash table

Considering a single hash table. Given a particular item $x_1$, suppose other elements' contribution to the bucket $h(x_1)$ are: $c_2,c_3,\dots,c_n$. 

For $c_i$, it can be either:

- $0$ if it maps to a different slot: prob = $1-\frac{1}{w}$
- $f_i$ if it maps to the same slot and $s(x_i)=1$: prob = $\frac{1}{2w}$
- $-f_i$ if it maps to the same slot and $s(x_i)=-1$: prob = $\frac{1}{2w}$

In other words, 
$$
E[c_i]=(1-\frac{1}{w})*0 +\frac{1}{2w}*1+\frac{1}{2w}*(-1)=0 
$$
We cannot use Markov inequality:
$$
Pr(Z\ge a)\le \frac{E[Z]}{a}
$$
Because it requires $Z$ to be non-negative. In CountMin Sketch, the estimation is always larger than the ground truth, so $Z=\tilde{f_x}-f_x$ is guaranteed to be positive. But here, there is no such guarantee, so we set $Z=(X-E[X])^2$ and $a=b$:
$$
Pr((Z-E[Z])^2\ge b^2)\le\frac{Var[Z]}{b^2}
$$
The left hand side is exactly $|Z-\mu|\ge b$, and (7) becomes:
$$
Pr(|Z-E[Z]|\ge b)\le\frac{Var[Z]}{b^2}
$$
This is **Chebyshev's inequality**

In this case, $E[Z]=0$
$$
Pr(|Z|\ge b)\le\frac{Var[Z]}{b^2}
$$


Since $Var[Z]=(Z-E[Z])^2=E[Z^2]-(E[Z])^2$, we substitute (5) into it:
$$
Var[Z]=E[Z^2]=\frac{1}{2w}f_i^2+\frac{1}{2w}(-f_i)^2=\frac{f_i^2}{w}
$$
Variance of total miscounts:
$$
Var[Z]=Var[c_2]+Var[c_3]+\dots+Var[c_n]\le \frac{\sum_{i=2}^n f_i^2}{w}\le\frac{\sum_{i=1}^n f_i^2}{w}=\frac{\|f\|_2^2}{w}
$$
Let $b=\epsilon \| f_2\|$, we also know that substitute (15) into (13), we have:
$$
Pr(|Z|\ge \epsilon \|f\|_2^2)\le \frac{\|f\|_2^2}{w \|f\|_2^2 \epsilon^2}=\frac{1}{w\epsilon^2}
$$
Let the right handside equal to $\frac{1}{4}$, we have
$$
w=\frac{4}{\epsilon}
$$

##### Multiple hash table

We are taking medium of multiple hash tables' read as the result. According to 



**Chemoff bound**:

> If $X \sim Binomial(n,p)$ and $p<\frac{1}{2}$, then $Pr(X\ge \frac{n}{2})\le e^{-n(1/2-p)^2/2p}$



In our case, let $Y$ be the number of bad estimators (deviates too much: $\epsilon \|f\|_2^2$), and $p=\frac{1}{4}$.
$$
Pr(Y\ge \frac{d}{2})\le e^{-\frac{d}{8}}
$$
Let the right hand (failing rate) side be $\delta$:
$$
d=8ln \frac{1}{\delta}
$$
