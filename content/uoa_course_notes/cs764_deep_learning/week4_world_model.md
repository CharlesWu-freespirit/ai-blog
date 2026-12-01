# Evolving Agent - The World Model

## What is a world model

The world model provides a simulated environment for planner and controller to emulate execution so that they can have feedback before physically executing it in real life. In short, a world model takes in a state $s$ and an action $a$, outputing the next state $\hat{s}^{'}$and a reward $\hat{r}$. 



multimodality: Because there are always many feasible futures, and there is no single golden answer, the world model needs to hold many possible futures at once. 



The benefits of using a world model are obvious:

- efficiency: learn in simulated environment at higher rate
- planning: enable the agent to look ahead before execution
- safety: failing in simulated environment does not cause such severe consequences as in real life
- data & simulation: generate exprience and whole worlds



Predicting "what happens next" is difficult, for there are so many possibilities. The world model therefore needs to hold many possible futures. But this leads to averaging effect, causing a blurry future. Luckily, this can be solved by diffusion.



## Four types of world model

- model-based latent: loss on reward, designed for control. Example: Dreamer, MuZero
- predicative (JEPA): loss on feature, designed for understanding. Example: V-JEPA
- generative (video generation): loss on pixels, designed for generation and simulation. Example: Sora, Genie, UniSim, Cosmos
- LLM (symbolic): no loss. LLM-as-world-model



The world model usually has the same skeleton:

- an encoder to compress the observation
- a predictor to step it forward
- a decoder to turn the prediction back into pixels

Based on the model, either the encoder or the decoder can be omitted. For example:

Dreamer has all three, being able to render the world back into pixels using decoder; MuZero and JEPA does not have a decoder; Sora has decoder and can turn the prediction back into images.



## Model-based(loss on reward)

### World Models 2018

Consist of three components: VMC

- V (Vision Model): A Variational Autoencoder (VAE) that compresses high-dimensional camera frames into a compact latent vector $z$. It is trained unsupervised purely on image reconstruction, without receiving any reward signals.
- M (Memory RNN): A Recurrent Neural Network (specifically an MDN-RNN) that predicts the next latent state $z$ given the current latent state and the agent's action. Like the vision model, it receives no reward and is trained strictly to model environment dynamics.
- C (Controller): A tiny linear network with only 867 parameters that maps the current latent state $z$ and the hidden state $h$ of the RNN to an action. Because it is so small, it does not need standard reinforcement learning backpropagation; instead, its weights are directly evolved using CMA-ES (Covariance Matrix Adaptation Evolution Strategy) to maximize cumulative reward.

### DreamerV3(controller)

Learn a world model from real world, then train the actor-critic in the imagination.

- Interaction with real world only to improve world model: The agent interacts with the real world solely to collect transition data for training the world model—no direct policy optimization occurs during real execution.
- policy only improves through interacting with world model: All policy improvement happens inside the model via imagined rollouts. This mechanism prevents costly trial-and-error in reality and is the primary driver of sample efficiency.

**retry the option not taken**

Beyond predicting forward into the future, a world model can branch backward from a past state to evaluate alternative decisions ("What if I had turned left instead of right?"). Planning is defined as simulating multiple candidate action sequences (Plan A, Plan B, Plan C) forward through the world model, scoring the outcomes, and executing the highest-scoring plan. 

### MuZero

The search can be down using Monte Carlo Tree Search, as done by MuZero. 

AlphaZero is given human defined rules explicitly, which serves like a perfect world model. MuZero, on the contrary, need to build the rule model itself by learning.



### DayDreamer

learn in real life.



## Predictive (loss on feature)

### JEPA

Learn the feature, rather than pixels. Becasue it is impossible and unnecessary to predict every pixels of the future, we only care about the gist, not the details. So in this case, we do not need a decoder.



The architecture is as follows:

```
context input -> context encoder -> predictor -> predicted feature
	                    |                                |
		              slow copy                         compare
											↓                                |
target input -> target encoder  ---------------> target feature
```

The target input is the ground truth input after taking actions to context input, we can consider it the next observation. Only the context encoder and predictor receives gradients. 



V-JEPA is just using JEPA in video.



## Generative (loss on pixels)

Genie and UniSim learn to build an engine from videos, different from classic approaches where human hand-code physics and rules. 



Sora use diffusion to avoid average over every future that could follow: each run of the denoiser samples one future, rerun gives you a different future, equally sharp. Sora show emergent 3D consistency, object permanence, but lacks clean action interface and reliable physics.

