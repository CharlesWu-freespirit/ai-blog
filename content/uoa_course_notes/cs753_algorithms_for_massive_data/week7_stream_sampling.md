# Reservoir Sampling

## Intro

**algorithm guarantee**

Given a data stream of unknown length and a fixed-size buffer (reservoir), reservoir sampling is an algorithm that dynamically adds and replaces elements so that every item seen so far has an equal probability of being in the buffer.



**A formal description**:

Assume the size of the reservoir is $s$, and so far we have processed $L$ elements, then each element in series $a_1,a_2,a_3,...,a_L$ has equal possiblility $\frac{s}{L}$ to remain in the reservoir.

## Algorithm

- Initially, the reservoir is empty, and its capacity is $s$.
- Process each element one by one, assume we are processing the $L-th$(starting from 1) element.
  - if the current reservoir is not full, namely $L<=s$, add it to the reservoir
  - otherwise, we give it $\frac{s}{L}$ probability of replacing an random element in the reservior. Each element has the same possibility of being replace, which is $\frac{1}{s}$.



## Proof of the guarantee

prove: for a reservoir of size $s$, after $L$ elemements,
$$
Pr[a_i\in\text{reservoir}]=\frac{s}{L}
$$
holds for any $0\le i \le L$



We use mathematic induction, assume at time i, this holds.

- Base case: when $i\in\{1,2,3,...,s\}$, all elements can be put into the reservior, $Pr[a_i\in \text{reservoir}]=1$ 

- Assume when $i=k$, the theorem holds

- When $i=k+1$:
  - the $i-th$ element has $\frac{s}{k+1}$ probability to replace an element in reservior, therefore
    $$
    Pr[a_i\in \text{reservoir}]=\frac{s}{k+1}
    $$
  
  - an element $a_j$ before $a_i$ has $\frac{s}{k}$ possibility of being in the reservoir in last round. After this round, the condition that $a_j$ remains in reservior is either
  
    - the $i-th$ element is not chosen: 
      $$
      Pr[a_i\text{ is not chosen}]=1-Pr[a_i\in \text{reservoir}]=\frac{k+1-s}{k+1}
      $$
    
  - or, the $i-th$ element is chosen but it replace an element other than $a_j$ in reservoir:
      $$
      Pr[a_i\in\text{reservoir}]\times Pr[a_i\text{ replace other element}]=\frac{s}{k+1}\times (1-\frac{1}{s})=\frac{s-1}{k+1}
      $$
  
  Add them up we have:
  $$
    Pr[a_j \text{ remains in reservoir}| a_j \in\text{reservior by i=k}]=\frac{k+1-s}{k+1}+\frac{s-1}{k+1}=\frac{k}{k+1}
  $$
    So, the probability of $a_j$ of appearing in reservoir is that it appears in it by $i=k$ and it survive this round:
  $$
  \begin{equation}
  \begin{aligned}
    Pr[a_j\in\text{reservoir after k+1}]&=Pr[a_j\in\text{reservoir by k}]\times Pr[a_j \text{ reamins in reservoir}]\\
    &=\frac{s}{k}\times \frac{k}{k+1}=\frac{s}{k+1}
   \end{aligned}
   \end{equation}
  $$
  
    
  



