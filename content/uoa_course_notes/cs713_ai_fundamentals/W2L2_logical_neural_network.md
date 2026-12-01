# Logical Neural Network

We cannot directly use logic in neueral network because logic is discrete (True, False), while neural networks work with continous values. So we convert logic into differentiable operations, treating neuron as opeators.

## soft logic rules

| logical operation | soft logic |
| ----------------- | ---------- |
| $\land$           | $A*B$      |
| $\lor$            | $A+B-A*B$  |
| $\lnot$           | $1-A$      |

## logic formula and sytax tree

A formula can be converted to a syntax tree, where the leaf nodes are terms and non-leaf nodes are neurons representing logic connectives such as $\land, \lor, \rightarrow$ 

Each leaf node gives a pair (or range) $(L, U)$ as input, and the neuron may take in several such pairs and output a new pair. The formula for a single operator can vary in different cases, but the general rule is the same: taking the lower bounds, namely $L_1,L_2,...,L_n$, from $n$ ranges and output a single $L_{out}$, and the same for $U_{out}$. The process can be expressed as:
$$
L_{out}=f(L_1, L_2,...,L_n)\\
U_{out}=f(U_1,U_2,...,U_n)
$$
In practice, the formula $f$ is always predefined. For instance, in addition to the **soft logic rules** mentioned above, an alternative approach of computing $\land$ and $\lor$ is utilizing **Łukasiewicz-like** logic:

- **And**

$$
\bigwedge_{i \in I} x_i = f(1 - \sum_{i \in I} (1 - x_i))
$$
which can be simplified to:
$$
\bigwedge_{i \in I} x_i = f(\sum_{i \in I}x_i - (|I|-1))
$$

- **Or**

$$
\bigvee_{i \in I} x_i = f(\sum_{i \in I} x_i)
$$
Where $f$ is a cropped version of $y = x$:
$$
f(x) = max(0, min(1,x))
$$
<img src="./pics/luka_activation.png" alt="luka_activation" style="zoom:35%;" />

## logic interpretation of truth bounds

After computation over the syntax tree, we can get a new pair of $(L,U)$ as output. Given a threshold $\alpha$, we may convert the continous figure back to discrete logic value

- $L\le \alpha \le U$: uncertain
- $L\le U\le \alpha$: false
- $\alpha\le L\le U$: true
- $L>U$: contradiction

