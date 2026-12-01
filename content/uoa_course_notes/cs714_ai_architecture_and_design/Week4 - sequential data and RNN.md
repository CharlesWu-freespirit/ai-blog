# Week 4 - sequential data and RNN

## MLP doesn't fit for sequences

- number and size of input and output varies from case to case
- does not consider temporal relationship (order of elements in sequence)

## Vanila RNN

At each time stamp, a cell takes in its previous hidden state $a^{<t-1>}$ and current input element $x^{<t>}$ to generate a new state:
$$
a^{<t>}=g1(W_{aa}a^{<t-1>}+W_{xa}x^{<t>}+b_a)
$$
activation function $g1$ can be `Relu`, `tanh`, `sigmoid`

An output is also generated from the current state $a^{<t>}$
$$
\hat{y}^{<t>}=g2(W_{ya}a^{<t>}+b_y)
$$

function $g2$ can be `softmax`, `sigmoid`,`linear`

An RNN cell keeps a hidden state, for a single sample, the state is just a vector, assume such vector has $h$ dimension and the input sequence is of shape (s, d) where s is the sequence length and d is the dimension of an element

We have $W_{aa}$ $(h,h)$ , $W_{xa}$ $(h,d)$ and $b_a$ $(h)$

If the expected output element is of $o$ dimension, we have

$W_{ya}$ $(o,h)$ and $b_y$ $(o)$

**swap if input is a matrix of sequence m * l * d**

The output of a RNN cell can either be get through an argmax function, which picks the class with the highest score, or, use a softmax to convert the logits into probabilities, based on which you select a class. This adds some randomness or stochasticity.

![image-20260415192933475](./pics/cnn_rnn.png)

The RNN can take encoded information as its first hidden state, such as feature extracted by CNN.

### Limitation

- cannot consider future elements in series, solution: bidirectional RNN
- gradient explosion or vanishing problem for long sequence

## Backpropagation through time

Gradient vanishing problem

**(truncated BPTT) truncated backpropagation through time**

In traditional setting, backpropagating through the full sequence is computation expensive, and it also leads to gradient vanishing or exploding problem. 

truncated BPTT only backpropagate through a limited number of recent time steps, namely a segment of the long sequence.

## LSTM

- stands for long short term memory

- the cell state receives more gradients through time in that they are no activation as cell states 
- gates are used to control the information flow

## Transformer

Problems with RNN, LSTM, GRU:

- sequential processing leads to long training time (especially for long sequence) 
- hard to parallelize
- difficult to model long term dependencies as information from earlier steps get diluted 

### Self-attention

Self-attention allows a model to weigh the importance of different parts of the input tokens when making predictions.

Each element in a sequence has some relationship with others. Self-attention creates a richer representation for it by **integrating information** from the elements most relevant to it.

#### some intuition

assume the input sequence has m elements, and each element is a n dimension vector, we can arrange them into a $(m*n)$ matrix
$$
X = \begin{bmatrix}
x_{11} & x_{12} & x_{13} & ... & x_{1n}\\
w_{21} & w_{22} & w_{23} & ... & x_{2n}\\
w_{31} & w_{32} & w_{33} & ... & x_{3n}\\
...&&...&&...\\
w_{m1} & w_{m2} & w_{m3} & ... & x_{mn}\\
\end{bmatrix}
$$
$X^T is$:
$$
X^T = \begin{bmatrix}
x_{11} & x_{21} & x_{31} & ... & x_{m1}\\
w_{12} & w_{22} & w_{32} & ... & x_{m2}\\
w_{13} & w_{23} & w_{33} & ... & x_{m3}\\
...&&...&&...\\
w_{1n} & w_{2n} & w_{3n} & ... & x_{mn}\\
\end{bmatrix}
$$


if we define the element at row i as ri:
$$
ri = [x_{i1}, x_{i2},x_{i3}...x_{in}]
$$
we have $X \cdot X^T$ as:
$$
X\cdot X^T = \begin{bmatrix}
r1\cdot r1 & r1\cdot r2 & r1 \cdot r3 & ... & r1 \cdot rm\\
r2\cdot r1 & r2\cdot r2 & r2 \cdot r3 & ... & r2 \cdot rm\\
r3\cdot r1 & r3\cdot r2 & r3 \cdot r3 & ... & r3 \cdot rm\\
...&&...&&...\\
rm\cdot r1 & rm\cdot r2 & rm \cdot r3 & ... & rm \cdot rm\\
\end{bmatrix}
$$
So in row $i$, we have row $i$'s "similarities score" with other rows. After applying **row-wised softmax**, we convert these similarities into attention weights, aka **attention coefficients**
$$
softmax(X\cdot X^T) = \begin{bmatrix}
w_{11} & w_{12} & w_{13} & ... & w_{1m}\\
w_{21} & w_{22} & w_{23} & ... & w_{2m}\\
w_{31} & w_{32} & w_{33} & ... & w_{3m}\\
...&&...&&...\\
w_{m1} & w_{m2} & w_{m3} & ... & w_{mm}\\
\end{bmatrix}
$$
By multiplying this matrix with the input $X$, we obtain a new representation for each element that integrates information from other elements according to their similarity.
$$
softmax(X\cdot X^T)\cdot X = \begin{bmatrix}
h_{11} & h_{12} & h_{13} & ... & h_{1n}\\
h_{21} & h_{22} & h_{23} & ... & h_{2n}\\
h_{31} & h_{32} & h_{33} & ... & h_{3n}\\
...&&...&&...\\
h_{m1} & h_{m2} & h_{m3} & ... & h_{mn}\\
\end{bmatrix}
$$
where $h_{ij}$ is
$$
h_{ij} = \sum_{k=1}^{m}x_{ik}*w_{kj}
$$
Each row is a **context-aware embedding vector**

#### The real attention mechanism

In the previous part, there are no learnable parameters. 

In the real attention setting, the input gets converted into three different representations by three matrix computations:

query: $Q = XW^q$

Key: $K=XW^k$

value: $V = XW^v$

if the input embedding of an element is $d$ dimentioned, 

then $W^q$ and $W^k$ have the same shape $(d, d_k)$, while $W^v$ can have shape $(d_k, d_v)$

and the **context-aware embedding vectors are**
$$
Attention(Q,K,V) = softmax(\frac{QK^T}{\sqrt{d_k}})V
$$

> We suspect that for large values of $d_k$ , the dot products grow large in magnitude, pushing the softmax function into regions where it has extremely small gradients. To counteract this effect, we scale the dot products by $\frac{1}{\sqrt{d_k}}$

#### Multi-head attention

Like convolution kernels, multi-head attention use multiple groups of conversion matrices to get different Q, K, V

> Multi-head attention is beneficial because it allows the transformer to focus on different aspects of the input sequence.

Assume we have $h$ heads, and each head gives a $(m, d_v)$ matrix, after concatenating all heads, we have a $(m, h*d_v)$ matrix.

An extra weight $(h*d_v, d)$ matrix $W^o$ is used to map the result back into the same dimension as input:
$$
MultiHead(Q,K,V)=Concat(head_1, head_2, ..., head_h)W^o
$$
So after processing, the shape of the input does not change.

in the original paper, $d_k=d_v=d/h=64$

#### Positional encoding

since transformer needs positional encoding to keep track of the relative order the elements in a sequence

#### residual/skip connection

gain more gradients

#### Masked multi-head attention

Masking tokens prevents the model to cheat and look at what is coming next in the sentence at training time, ensuing the model prediction on position i is based on elements before it.

#### Train in parallel

because the training is basically predicting the next word, using mask, we can generate multiple samples from an output sequence, and run in parallel
