# Large Language Model

The goal is to predict the next token



Large: number of parameters, massive datasets, require enormous computational resources.



**emergent behavior**

In AI, an ability is considered emergent if it is not present in smaller models but suddenly appears in larger models.



If you plot a model's performance on these tasks against its size, you don't see a smooth, linear improvement. Instead, the performance stays near zero for a long time, and then suddenly shoots upward in a sharp, discontinuous spike once a critical scale threshold is reached.



The emergent abilities of LLMs can be defined as "the abilities that are not present in small models but arise in large models". Even though much of the technical machinery is the same, the surprising thing is that "just scaling up" these models produces new emergent behavior, such as reasoning and instructing following. 



## Open-source LLMs - LLaMA

LLaMA: Large Language Model Meta AI



## Prompt Engineering

### Zero-shot prompting

The model predicts the answer given only a natural language description of the task. No gradient updates are performed.



Instance:

> Translation English to French:
>
> cheese =>

### Few-shot prompting

In addition to the instruction, few-shot prompting include several demonstrations to steer the model to better performance. The demonstrations serve as conditioning for subsequent examples where we would like the model to generate a response.



One-shot prompting:

> Translate English to French:
>
> sea otter => loutre de mer
>
> cheese =>

Few-shot prompting:

> Translate English to French:
>
> sea otter => loutre de mer
>
> peppermint => menthe poivree
>
> plush girafe => girafe peluche
>
> cheese =>

The examples given should be balanced on different labels, otherwise the model is likely to favor a certain class.



### Chain-of-Thought Prompting

Based on few-shot prompting, CoT also incorporates intermediate resoning steps.



An example of prompt:



Zero-shot CoT

>Q: A juggler can juggle 16 balls. Half of the balls are golf balls, and half of the golf balls are blue. How many blue golf balls are there?
>
>A: Let's think step by step.

One-shot CoT

> Q: Roger has 5 tennis balls. He buys 2 more cans of tennis balls. Each can *has* 3 tennis balls. How many tennis balls does he have now?
>
> A: Roger started with 5 balls. 2 cans of 3 tennis balls each is 6 tennis balls. 5 + 6 = 11. The answer is 11.
>
> Q: A juggler can juggle 16 balls. Half of the balls are golf balls, and half of the golf balls are blue. How many blue golf balls are there?
>
> A:

### Self-consistency CoT

This is not a prompting style.



The model generates several CoT reasoning path and votes for the final answer. This encourage diverse thinking, leading to most robust and accurate conclusions. It is helpful in multi-step reasoning tasks.



**naive greedy decoding**

always choose the top-1 word

### Tree-of-Thought

The model evaluate its reasoning steps and backtrack when  it thinks the process leads nowhere. 



## Two important parameters

**1. Temperature (Flattening vs. Sharpening)**
Before a model picks the next token, it calculates a raw score (called a logit) for every word in its vocabulary. Normally, these logits are passed through a Softmax function to turn them into clean percentages that add up to ‭$100\%$‬‭‬.
Temperature (‭$T$‬) is a scaling factor applied to those logits *before* the Softmax step:
‭

$$\text{Modified Logit} = \frac{\text{Original Logit}}{T}$$

‬‭‬

- **Low Temperature (**‭$T \to 0$): Dividing logits by a tiny number blows up the differences between them. The highest score becomes massively dominant, while lower scores drop to nearly $0\%$.
- Result: The model becomes highly predictable, safe, and deterministic. If $T=0$, it always picks the single highest-probability token (Greedy Decoding).
- High Temperature ($T > 1$): Dividing logits by a larger number squishes them closer together, flattening the distribution curve.
- Result: The gap between the "most likely" word and "unlikely" words shrinks. The model becomes highly creative, unpredictable, and potentially chaotic or nonsensical.

**2. Top-p (Nucleus Sampling)**
While Temperature scales the probabilities of *all* words globally, Top-p sets a dynamic cutoff pool based on a cumulative probability threshold (‭$p$‬).
Instead of looking at the entire vocabulary, the model sorts all tokens from highest probability to lowest, and keeps adding them to a "selection pool" until the sum of their probabilities reaches the value of ‭$p$‬ (e.g., ‭$0.90$‬ for ‭$90\%$‬‭‬). Any token left outside that top ‭$90\%$‬‭‬ pool is completely eliminated from the running.

- **Dynamic Pool Size:** The magic of Top-p is that the number of words in the pool changes dynamically with every single token generation step.
- **Confident Step:** If the model is highly certain about the next word (e.g., "The prime minister gave a..."), the top token "speech" might have a probability of ‭$92\%$. If Top-p is set to $0.90$, the pool instantly shrinks to just that one word.
- Uncertain Step: If the text is broad (e.g., "Suddenly, she saw a..."), there might be fifty different nouns that each have a $1\%$ to $2\%$ chance. The selection pool automatically expands to include all fifty words until the $90\%$ threshold is crossed.

