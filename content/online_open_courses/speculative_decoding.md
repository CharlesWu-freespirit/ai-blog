---
title: Speculative Decoding
---

For an LLM, prefilling is much faster than decoding. During prefilling, the causal mask enables us to process each token in parallel, while at decoding time, tokens must be generated sequentially - the second token can only be generated after the first token, the third must wait for the second, etc. This leads to slow generation, especially for an LLM with many parameters.

![Gemini_Generated_Image_xtnh9kxtnh9kxtnh](./pics/Gemini_Generated_Image_xtnh9kxtnh9kxtnh.png)

Speculative decoding is the approach used to accelerate the decoding process. The core idea is to use a smaller LLM - call it a "draft model" - to propose a possible answer and then ask the bigger LLM, namely "target model", to evaluate the response and trigger regeneration if needed. The whole process is:

1. Given a prompt, the draft model processes it and fills its KV cache

2. The draft model autoregressively proposes $k$ response tokens $(o_{j+1}, o_{j+2}, o_{j+3}, ..., o_{j+k})$. Record each token's probability distribution $f_d(T_i)$ for $i \in \{j+1, \dots, j+k\}$ and update its KV cache.

3. The target model evaluates these $k$ tokens, generating a probability distribution  $f_t(T_i)$ for each of them in parallel.

4. Iterate from left to right to determine whether to accept the proposed token $T_i$:

   1. a. Accept the token with probability
      $$
      \text{min}\left(1, \frac{f_t(T_i=o_i)}{f_d(T_i=o_i)}\right)
      $$
      

      b. Reject the token with probability
      $$
      1- \text{min}\left(1, \frac{f_t(T_i=o_i)}{f_d(T_i=o_i)}\right)
      $$
      
   2. a. If a token is rejected, all the subsequent tokens, including itself, are discarded and the KV cache is truncated up to the token before the current one. Resample a token from the residual probability distribution:
      $$
      \frac{\max(0, f_t(T_i=o) - f_d(T_i=o))}{\sum_{o'\in V}\max(0,f_t(T=o')-f_d(T=o'))}
      $$
      
   
      Go to step 2.
   
      
   
      b. If all $k$ tokens are accepted, we get a free next token from the target model. Process it with the draft model, update its KV cache, then go to step 2. 
   
5. Repeat until EOS is generated (either by acceptance or resampling)



What makes this approach so effective is that **it is mathematically equivalent to sampling directly from the target model’s probability distribution.** In math, it can be expressed as:
$$
\forall o\in V, P_{spec}(T=o)=f_t(T=o)
$$
where $V$ stands for the vocabulary.



Proof:

At each position, there are only two ways a token $o$ can be chosen:

- case 1: It is proposed by the draft model and then accepted by the target model
- case 2: It is resampled after the target model rejects a proposal

So 
$$
P_{spec}(T=o) = P(case1) + P(case2)
$$


Let's first look at case 1:
$$
\begin{aligned}
P(\text{case1})
&=P(\text{o is proposed} \land \text{accept}) \\
&=P(\text{accept}|\text{o is proposed})P(\text{o is proposed}) \\
&=\text{min}\left(1, \frac{f_t(o)}{f_d(o)}\right)*f_d(o) \\
&=\text{min}(f_d(o),f_t(o))
\end{aligned}
$$


From this, we can compute the marginal probability of acceptance:
$$
P(\text{accept}) = \sum_{o'\in V} P(\text{o' is proposed} \land \text{accept})=\sum_{o'\in V}\text{min}(f_d(o'),f_t(o'))
$$
Note that:
$$
\min(a, b) = b - \max(0, b - a)
$$
We have:
$$
\begin{aligned}
P(\text{accept})
&=\sum_{o'\in V} [f_t(o') - \max(0,f_t(o')-f_d(o'))]\\
&=\sum_{o'\in V}f_t(o') - \sum_{o'\in V}\max(0,f_t(o')-f_d(o'))\\
&=1-\sum_{o'\in V}\max(0,f_t(o')-f_d(o'))
\end{aligned}
$$
Thus:
$$
P(\text{reject})=1-P(\text{accept})=\sum_{o'\in V}\max(0,f_t(o')-f_d(o'))
$$
So for case 2:
$$
\begin{aligned}
P(\text{case2})
&=P(\text{o is resampled}\land\text{rejected})\\
&=P(\text{o is resampled}|\text{reject})*P(\text{reject})\\
&=\frac{\max(0, f_t(o) - f_d(o))}{\sum_{o'\in V}\max(0,f_t(o')-f_d(o'))}*\sum_{o'\in V}\max(0,f_t(o')-f_d(o'))\\
&=\text{max}(0, f_t(o)-f_d(o))
\end{aligned}
$$
Finally we have:
$$
\begin{aligned}
P(\text{case1}) + P(\text{case2}) 
&=\text{min}(f_d(o),f_t(o))+\text{max}(0, f_t(o)-f_d(o))\\
&=f_t(o) - \text{max}(0, f_t(o)-f_d(o)) + \text{max}(0, f_t(o)-f_d(o)) \\
&=f_t(o)
\end{aligned}
$$
