# Misra-Gries Algorithm

## Intro

Given a long stream of elements, find the heavy hitters without recording the exact frequency of each element due to the memory limit.



## Algorithm

- Initialize an empty list $L$ which can store at most $k$ $<element, frequency>$ pair. 
- Iterate through the stream, for each element $a_i$, 
  - if it is currently in $L$, add its frequency
  - if it is not in $L$, 
    - if $L$'s capacity is not reached (size < $k$), add a pair $<a_i, 1>$ to the $L$
    - otherwise, ignore $a_i$, reduce the frequency for all pairs in $L$, remove the pair with zero frequency after the deduction
- After iterate through the stream, the elements in the $L$ are heavy hitters

## Analysis

Observation: we always understimate the frequency due to the decrements. 



Assume:

- there are $m$ elements in stream
- list $L$ can hold $k$ pairs
- there are $m'$ elements in the final list (sum of the frequency of all pairs)

Whenever an element $a_i$ fail to enter the list, the frequencies of all elements in $L$ decrease by 1. Because the list is full, such decrement leads to $k$ deduction. Remember that we also discard $a_i$, so an insertion failure causes the loss of $k+1$ elements. With $m$, $m'$, and $k+1$, we can easily compute the times of failure:
$$
\text{insertion failure count}=\frac{m-m'}{k+1}
$$
Also, noticed that **a single insertion failure reduce at most 1 frequency** for each element: if the element is indeed in list, then this failure reduce its frequency once, otherwise it does not affect the frequency, we may say:



*If the true frequency of an element is strictly larger than this failure count, then it is guaranteed to appear in the final list (call it summary).*



## Observation

In practice, due to the long tail effect specified by the Zipf's Law, heavy hitters usually have a frequency significantly larger than failure count:
$$
f_{heavy\_hitter}>>\frac{m}{k+1}>\frac{m-m'}{k+1}
$$
this algorithm works well. 

Besides, we can increase k to low the hard requirement for heavy hitters.


$$
\text{failure count} = \frac{\text{total element} - \text{elment in summary}}{\text{summary capacity} + 1}
$$
