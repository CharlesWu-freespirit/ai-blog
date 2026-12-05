---
title: Next Token Generation & KV Caching
---

## Causal Transformer Block Revisited

Given an input sequence $X = (x_1, x_2, ..., x_n)$, where $x_i$ is the embedding of a token after positional embedding, a causal transformer block converts it into three matrices $K, Q, V$ via matrix multiplication:
$$
K=XW_k,\ Q=XW_q,\ V=XW_v
$$
Multiplying $Q$ and $K^\top$ roughly gives a "relevance score" between every pair of tokens:
$$
QK^\top=
\begin{bmatrix}
q_1k_1^\top & q_1k_2^\top & q_1k_3^\top & ... & q_1k_n^\top \\
q_2k_1^\top & q_2k_2^\top & q_2k_3^\top & ... & q_2k_n^\top \\
...\\
q_{n-1}k_1^\top & q_{n-1}k_2^\top & q_{n-1}k_3^\top & ... & q_{n-1}k_n^\top \\
q_nk_1^\top & q_nk_2^\top & q_nk_3^\top & ... & q_nk_n^\top \\
\end{bmatrix}
$$


However, in the decoder structure, a token can only attend to itself and its previous tokens, which means $q_i$ should never take a dot product with $k_j$ when $j>i$. In practice, a causal masking matrix $M$ (a matrix with all elements above the diagonal set to $-\infty$ and $0$ elsewhere) is used to turn these "invalid scores" into $-\infty$:
$$
QK^\top + M =
\begin{bmatrix}
q_1k_1^\top & -\infty & -\infty & ... & -\infty \\
q_2k_1^\top & q_2k_2^\top & -\infty & ... & -\infty \\
...\\
q_{n-1}k_1^\top & q_{n-1}k_2^\top & q_{n-1}k_3^\top & ... & -\infty \\
q_nk_1^\top & q_nk_2^\top & q_nk_3^\top & ... & q_nk_n^\top \\
\end{bmatrix}
$$


After rescaling and applying row-wise softmax, these "relevance scores" turn into weights that add up to 1:
$$
S = \text{softmax}\left(\frac{QK^\top}{\sqrt{d}}+M\right)=\begin{bmatrix}
1 & 0 & 0 & ... & 0 \\
s_{2,1} & s_{2,2} & 0 & ... & 0 \\
...\\
s_{n-1,1} & s_{n-1,2} & s_{n-1,3} & ... & 0 \\
s_{n,1} & s_{n,2} & s_{n,3} & ... & s_{n,n} \\
\end{bmatrix}
$$
Multiplying this by $V$ gives the contextualized embeddings for all tokens for a single head:
$$
h=SV=
\begin{bmatrix}
v_1\\
s_{2,1}v_1 + s_{2,2}v_2 \\
s_{3,1}v_1 + s_{3,2}v_2 + s_{3,3}v_3 \\
...\\
\sum_{i=1}^k s_{k,i}v_i\\
...\\
\sum_{i=1}^n s_{n,i}v_i
\end{bmatrix}
$$
So in general, the contextualized representation for each token is just a weighted sum of $v_i$ — itself and its previous tokens projected by matrix $W_v$.

<img src="./pics/causal_transformer_block.png" alt="causal_transformer_block" style="zoom:50%;" />

(pic src: https://cme295.stanford.edu/slides/fall26-cme295-lecture2.pdf)



We concatenate the outputs of $m$ attention heads row-wise (along the feature dimension) to generate the multi-head attention output:
$$
H  = \begin{bmatrix}
h_{1,1} \| h_{2,1} \|h_{3,1}\|,...,\|h_{m,1} \\
h_{1,2} \| h_{2,2} \|h_{3,2}\|,...,\|h_{m,2} \\
...\\
h_{1,n} \| h_{2,n} \|h_{3,n}\|,...,\|h_{m,n}
\end{bmatrix}
$$


We add the input token representations to $H$ (skip connection) and pass the result through feed-forward and add & norm layers to produce the encoded output of this attention block. For input $x_i$, we have (omitting the output projection $W_o$, LayerNorm, and the second residual connection around the FFN for simplicity):
$$
o_i = \text{FFN}(H_i+x_i) = \text{FFN}(\text{concat}(h_{1,i},h_{2,i}, h_{3,i}, ..., h_{m,i})+x_i)
$$
In other words,

**The output embedding at position $i$ is determined by $H_i$ and $x_i$.**

## Only the last contextualized token is needed to predict the next token

A transformer decoder usually consists of multiple transformer blocks stacked together and a prediction head. The prediction head takes in each token's final encoding $o_i$, projects it with a matrix, and outputs the next token's probability distribution $p_i(\cdot)$ using softmax.



<img src="./pics/decoder_output.png" alt="decoder_output" style="zoom:40%;" />



In order to predict a token at position $i+1$, we only need to provide the final encoding at position $i$, namely $o_i$. Another way of viewing the process is to consider all the transformer layers as an encoder converting tokens in the original sequence into context-aware embeddings. In other words, the last token's encoding is like a summary containing the information needed to predict the next token (kind of like [CLS] in BERT).

## KV Caching

Suppose we have a decoder made up of only one transformer block with a single attention head. It receives an input sequence $X=(x_1,x_2,x_3,...,x_n)$ and computes $Q$, $K$, and $V$. It generates a new token $x_{n+1}$, which is then appended to the input sequence to generate $x_{n+2}$. Now let's look at the new input $X_{new}$ and its corresponding $Q_{new}$, $K_{new}$, and $V_{new}$.
$$
X_{new} = 
\begin{bmatrix}
X\\
x_{n+1}
\end{bmatrix}
$$

$$
Q_{new}=X_{new}W_q=
\begin{bmatrix}
X\\
x_{n+1}
\end{bmatrix}W_q=
\begin{bmatrix}
Q\\
q_{n+1}
\end{bmatrix}
$$

Similarly:
$$
K_{new} = \begin{bmatrix}
K\\
k_{n+1}
\end{bmatrix}
$$

$$
V_{new} = \begin{bmatrix}
V\\
v_{n+1}
\end{bmatrix}
$$

Hence:


$$
\begin{aligned}
S_{new}
&= \text{softmax}\left(\frac{Q_{new}K_{new}^\top}{\sqrt{d}} + M_{n+1}\right) \\
&=\text{softmax}\left(\frac{1}{\sqrt{d}}\begin{bmatrix}
QK^\top & Qk_{n+1}^\top\\
q_{n+1}K^\top & q_{n+1}k_{n+1}^\top\\
\end{bmatrix}
+ M_{n+1}\right)\\
&=
\text{softmax}\left(\frac{1}{\sqrt{d}}
\begin{bmatrix}
&QK^\top + M_n &&& -\infty \\
q_{n+1}k_1^\top & q_{n+1}k_2^\top & q_{n+1}k_3^\top & ... & q_{n+1}k_{n+1}^\top 
\end{bmatrix}
\right)\\
&=
\begin{bmatrix}
&S &&& 0 \\
s_{n+1,1} & s_{n+1,2} & s_{n+1,3}& ... & s_{n+1,n+1} 
\end{bmatrix}
\end{aligned}
$$

$$
H_{new}=S_{new}V_{new}=
\begin{bmatrix}
v_1\\
s_{2,1}v_1 + s_{2,2}v_2 \\
s_{3,1}v_1 + s_{3,2}v_2 + s_{3,3}v_3 \\
...\\
\sum_{i=1}^k s_{k,i}v_i\\
...\\
\sum_{i=1}^n s_{n,i}v_i \\
\sum_{i=1}^{n+1} s_{n+1,i}v_i 
\end{bmatrix}=\begin{bmatrix}H\\\sum_{i=1}^{n+1} s_{n+1,i}v_i\end{bmatrix}
$$

Recall that the only thing required to generate $x_{n+2}$ is $o_{n+1}$, which is determined by $H_{n+1}$ and $x_{n+1}$. We can see that $H_{n+1}$ depends on:

- $v_i$ for $i=1,2,...,n+1$, namely, matrix $V$ and $v_{n+1}$
- $s_{n+1,i}$ for $i=1,2,...,n+1$, which is further determined by
  - $q_{n+1}$ and
  - $k_i$ for $i = 1,2,...,n+1$, namely, matrix $K$ and $k_{n+1}$

So if we store $K$ and $V$ in a cache, we don't need to recompute them all over again when a new token is added to the input. Notice that we never need $q_1, ..., q_n$ again - only $q_{n+1}$ - which is why we cache $K$ and $V$, not $Q$. This strategy is called **KV caching**.



The inference process can be described as:

1. When a new token $x_i$ is added to the input, compute $q_i, k_i, v_i$.
2. Append $k_i$ to $K$ and $v_i$ to $V$.
3. Compute the final representation $o_i$.
4. Feed $o_i$ into the prediction head to generate the next token's probability distribution.



In fact, this proof generalizes to multi-head attention and multiple stacked transformer layers, where each layer maintains its own KV cache.

## Opimization for the Last Transformer Layer

As specified above, only $o_n$ is required to predict $p_n$ - the probaility distribution of $\hat{x_{n+1}}$. Since we don't care about the output of $p_1,p_2,...,p_{n-1}$, there is no need to compute $o_1,o_2,...,o_n$! So in the last layer, only $K, V$ and $q_n$ are necessary, and that  reduces the burden from computing the whole $Q=XW^q$ into $q_n=W^qx_n$. 



This optimization is used across virtually every modern LLM inference engine and deep learning framework (including Hugging Face Transformers, vLLM, TensorRT-LLM, llama.cpp, SGLang, and PyTorch's native inference pipelines).



(Cautious, it does not apply to middle layers since the next layer requires the encodings of all tokens for attention). 
